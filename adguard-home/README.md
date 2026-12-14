# AdGuard Home

AdGuard Home in a rootless Podman container, blocking ads and trackers
at the DNS level. For now it only filters DNS for this laptop.

## Why Podman and Quadlet

This service sees every DNS lookup the laptop makes, so I wanted it
running rootless. Quadlet lets systemd start and manage it, so I'm not
running the container by hand.

## What it does

- Serves DNS on 127.0.0.1:53 and the web admin page on 127.0.0.1:3000
- Keeps blocklists and settings in `~/.adguardhome`

## Why localhost only

I only use it for this laptop, so the published ports are bound to
127.0.0.1 rather than every network interface. Nothing in this repo is
open to the rest of the home network. If that ever changes, it'll be
on purpose.

## Setup

Clone the repo and move into this service's folder:

```bash
git clone https://github.com/fionnlinux/homelab-services.git
cd homelab-services/adguard-home
```

Fedora's systemd-resolved uses port 53 by default, which clashes with
AdGuard Home. Turn off its stub listener first:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/adguardhome.conf << 'RESOLVED'
[Resolve]
DNS=127.0.0.1
DNSStubListener=no
RESOLVED
sudo mv /etc/resolv.conf /etc/resolv.conf.backup
sudo ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl reload-or-restart systemd-resolved
```

Rootless Podman can't bind port 53 by default either (see "Binding
port 53 rootless" below), so allow it:

```bash
sudo sysctl -w net.ipv4.ip_unprivileged_port_start=53
echo "net.ipv4.ip_unprivileged_port_start=53" | sudo tee /etc/sysctl.d/99-rootless-ports.conf
```

Then set up the Quadlet:

```bash
mkdir -p ~/.config/containers/systemd
cp adguardhome.container ~/.config/containers/systemd/
mkdir -p ~/.adguardhome/work ~/.adguardhome/conf
systemctl --user daemon-reload
systemctl --user enable --now adguardhome.service
```

Finish the setup at http://localhost:3000, then point your system's
DNS at 127.0.0.1:

```bash
nmcli connection show
nmcli connection modify "<connection-name>" ipv4.dns "127.0.0.1"
nmcli connection modify "<connection-name>" ipv4.ignore-auto-dns yes
nmcli connection up "<connection-name>"
```

Check it works with `dig` (from the `bind-utils` package if it's
missing):

```bash
dig google.com
```

The query should then show up in the query log at http://localhost:3000.

## What I learned

- Fedora's systemd-resolved listens on port 53 through its stub
  listener, so nothing else can bind that port. Turning off
  `DNSStubListener` in a drop-in config fixed it.
- The volume folders have to exist on the host before the container
  starts.
- With SELinux enforcing on Fedora, the volume mounts need the `:Z`
  option. It gives the folders the right SELinux label so the
  container can read and write them.

## Binding port 53 rootless

On Linux, only root can open ports below 1024 by default. That stops
a normal user from pretending to be a system service, such as DNS on
port 53.

This container is rootless, so it runs as me, not root. Inside the
container AdGuard Home thinks it's root, but that only counts inside
the container. The port it needs is port 53 on the laptop itself,
which Podman's networking helper, pasta, opens as my normal user. My
user isn't root, so Linux refuses.

My first guess was to add `AddCapability=NET_BIND_SERVICE` to the
Quadlet. That only gives the container more permission inside itself,
which doesn't help pasta outside it. Podman gives containers that
permission by default anyway, so I took the line out.

The fix is the sysctl in the Setup section. It moves the start of the
root-only range from 1024 down to 53, so normal users can open port 53
and above. That applies to every user on the laptop, not only Podman.
It's fine on a single-user laptop, but it's worth knowing before you
copy it.