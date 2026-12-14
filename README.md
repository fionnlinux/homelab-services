# homelab-services

A few services I run in rootless Podman containers on my Fedora KDE
laptop, mostly to learn how containers, systemd and SELinux fit
together. There's no server yet, so think of this as the small start
of a homelab.

## Services

| Service | What it does |
|---------|--------------|
| [adguard-home](./adguard-home) | Blocks ads and trackers at the DNS level, for my laptop only for now |
| [ollama](./ollama) | Runs local AI models on the laptop's NVIDIA GPU, for trying them out now and then |

## How these run

- Each service is a Podman Quadlet, so systemd starts and manages it
- Rootless, so nothing runs as root
- Localhost only, until there's a reason to open a service up to the network

## Environment

- Fedora KDE
- Podman (rootless) with Quadlet and systemd

## Usage

Each service folder has its own README with how I set it up, plus
notes on what went wrong along the way, such as rootless port binding
with Podman's pasta networking and SELinux container labelling.

## Mirror

This repository is mirrored to
[Codeberg](https://codeberg.org/fionnlinux/homelab-services).