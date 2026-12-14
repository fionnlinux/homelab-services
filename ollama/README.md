# Ollama

Ollama in a rootless Podman container, for trying out local AI models
now and then. It uses the laptop's NVIDIA GPU, and systemd manages it
through a Quadlet.

## Why Podman and Quadlet

Rootless means nothing runs as root, and there's no Docker daemon to
keep running. Quadlet lets systemd start it, restart it if it stops,
and handle it like any other service.

## What it does

- Serves the Ollama API on 127.0.0.1:11434
- Keeps downloaded models in `~/.ollama` on the laptop

## Why localhost only

Ollama's API has no login, so anything that can reach the port can
use the models and the GPU. Binding it to 127.0.0.1 means only this
laptop can reach it, not other devices on the home network.

## Setup

Clone the repo and move into this service's folder:

```bash
git clone https://github.com/fionnlinux/homelab-services.git
cd homelab-services/ollama
```

Check the NVIDIA driver is installed and working:

```bash
nvidia-smi
```

If that fails, see "Older NVIDIA cards" below before going further.

Install the NVIDIA Container Toolkit:

```bash
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo | sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo dnf install nvidia-container-toolkit
```

Generate the CDI spec, which tells Podman how to hand the GPU to a
container, then check your GPU is listed:

```bash
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
nvidia-ctk cdi list
```

Let containers use host devices under SELinux:

```bash
sudo setsebool -P container_use_devices on
```

Then set up the Quadlet:

```bash
mkdir -p ~/.config/containers/systemd
cp ollama.container ~/.config/containers/systemd/
mkdir -p ~/.ollama
systemctl --user daemon-reload
systemctl --user enable --now ollama.service
systemctl --user status ollama.service
```

Once it shows active (running), pull a small model and try it:

```bash
podman exec -it systemd-ollama ollama pull phi4-mini
podman exec -it systemd-ollama ollama run phi4-mini "hello"
```

To check it's using the GPU, run this in another terminal while the
model answers. GPU memory and usage should go up:

```bash
watch -n 1 nvidia-smi
```

## Running without the GPU

The `AddDevice=nvidia.com/gpu=all` line in `ollama.container` asks
Podman for the GPU. If Podman can't find it, for example because the
toolkit or CDI spec is missing, the container won't start at all.

To run on the CPU only, remove that line before copying the file into
place. It still works, just slower, especially with bigger models.
It's worth getting it running on the CPU first, then adding the GPU.

If the GPU stops showing up after a driver update, run the
`nvidia-ctk cdi generate` command again.

## Older NVIDIA cards

NVIDIA's default driver now uses its "open" kernel module, which
doesn't support Pascal cards or older. On my laptop the driver
installed, but `nvidia-smi` failed with a GSP error. `lspci -k` shows
which driver is in use. Switching to the legacy branch fixed it, which
on Fedora with RPM Fusion is `akmod-nvidia-580xx`.

Driver setup varies a lot between GPUs and distros, so check your
distro's NVIDIA docs (RPM Fusion's, on Fedora) first.

## What I learned

- Quadlet names the container `systemd-<filename>`, so it's
  `systemd-ollama`, not `ollama`, when using `podman exec`.
- The volume folder has to exist on the laptop before the container
  starts. Podman won't create it.
- `TimeoutStartSec=900` in the Quadlet gives systemd time to download
  the image on first start, which is large.
- My GTX 1050 only has 3 GB of video memory, so small models like
  phi4-mini are about the limit. Bigger models spill over onto the
  CPU and slow down a lot.