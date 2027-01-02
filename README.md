![Neutrino OS Banner](neutrinobanner.jpg)

# Neutrino OS (`v0.1.5`)

**Neutrino OS** is an ultra-lightweight, reproducible Linux userland distribution built declaratively on Alpine Linux (`musl` + BusyBox) using [`apko`](https://github.com). Designed for both ARM64 (`aarch64`) and AMD64 (`x86_64`), it combines the speed and tiny footprint of Alpine with a modern interactive shell, local AI inference tools, and seamless `glibc` binary compatibility.

<p align="center">
  <img src="neofetch.png" alt="Neutrino OS Neofetch" width="650">
</p>

## Why Neutrino OS?

Most minimal Linux distributions force a trade-off between tiny image sizes and software compatibility. Neutrino OS bridges that gap out of the box:

* **Declarative & Reproducible (`apko`):** Built directly from `apko.yaml` via GitHub Actions—no opaque build scripts or manual rootfs mutations.
* **Fast, Modern Shell (`fish`):** Pre-configured with `fish` as the default interactive shell for instant syntax highlighting and autosuggestions without heavy dotfiles.
* **Local AI Ready (`llama.cpp`):** Ships with `llama.cpp` pre-installed (without bloated bundled weights) so you can run local LLM inference immediately on mobile or desktop hardware.
* **Built-in `glibc` Compatibility (`/opt/glibc` + `gexec`):** Run standard Debian/Ubuntu `glibc`-linked binaries on a `musl` system without heavy containers or `gcompat` headaches—just prefix any `glibc` binary with `gexec`.
* **Zero Bloat:** No Python runtime or unnecessary background daemons baked into the base image, keeping storage and RAM usage minimal.

## What's Included

| Component | Details |
| :--- | :--- |
| **Base System** | Alpine Linux (`musl` libc, BusyBox, `apk` package manager) |
| **Architectures** | `aarch64` (ARM64) & `x86_64` (AMD64) |
| **Default Shell** | `fish` (`/usr/bin/fish`) |
| **Local AI** | `llama.cpp` (bring your own `.gguf` model weights) |
| **Compatibility Layer** | Debian `glibc` runtime in `/opt/glibc` + `/usr/local/bin/gexec` wrapper |
| **Core Utilities** | `bubblewrap` (`bwrap`), `curl`, `git` |

---

# Installing Neutrino OS (`v0.1.5`)

Neutrino OS is a lightweight Alpine-based (`musl`) distribution built with `apko`, preloaded with `fish`, `llama.cpp`, and a built-in Debian `glibc` compatibility layer (`/opt/glibc` + `gexec`).

Prebuilt rootfs tarballs are available on the [GitHub Releases](https://github.com/ankaarasm-tech/NeutrinoOS/releases) page for both **`aarch64`** (ARM64) and **`x86_64`** (AMD64).

---

## 1. Android (Termux via `proot-distro`)

Run Neutrino OS directly on Android without root using Termux and `proot-distro`.

### Prerequisites
Install **Termux** (from F-Droid or GitHub Releases) and update your packages:

```bash
pkg update && pkg upgrade -y
pkg install -y proot-distro curl
```

### Install Neutrino OS
1. **Create the custom distro plugin** (`$PREFIX/etc/proot-distro/neutrino.sh`):

```bash
cat << 'EOF' > $PREFIX/etc/proot-distro/neutrino.sh
DISTRO_NAME="Neutrino OS"
TARBALL_URL['aarch64']="https://github.com/ankaarasm-tech/NeutrinoOS/releases/download/v0.1.5/neutrino-cli-aarch64.tar.gz"
TARBALL_URL['x86_64']="https://github.com/ankaarasm-tech/NeutrinoOS/releases/download/v0.1.5/neutrino-cli-x86_64.tar.gz"
EOF
```

2. **Install and launch Neutrino OS:**

```bash
proot-distro install neutrino
proot-distro login neutrino -- /usr/bin/fish
```

---

## 2. Linux Desktop / Server

You can run Neutrino OS as an isolated userspace container on any standard Linux machine using **Docker / Podman** or **Bubblewrap (`bwrap`) / `chroot`**.

### Option A: Docker or Podman (Recommended)
Import the release tarball directly as a container image:

```bash
# Detect architecture (x86_64 or aarch64)
ARCH=$(uname -m)
URL="https://github.com/ankaarasm-tech/NeutrinoOS/releases/download/v0.1.5/neutrino-cli-${ARCH}.tar.gz"

# Import into Docker (replace 'docker' with 'podman' if using Podman)
curl -L "$URL" | docker import - neutrino-os:0.1.5

# Start an interactive fish shell
docker run -it --rm neutrino-os:0.1.5 /usr/bin/fish
```

### Option B: Unprivileged `bwrap` (Bubblewrap)
If you prefer a lightweight, daemonless sandbox without Docker:

```bash
ARCH=$(uname -m)
mkdir -p ~/neutrino-os
curl -L "https://github.com/ankaarasm-tech/NeutrinoOS/releases/download/v0.1.5/neutrino-cli-${ARCH}.tar.gz" | tar -xz -C ~/neutrino-os

bwrap \
  --bind ~/neutrino-os / \
  --dev /dev \
  --proc /proc \
  --tmpfs /tmp \
  --ro-bind /etc/resolv.conf /etc/resolv.conf \
  --unshare-pid \
  /usr/bin/fish
```

---

## 3. Windows (WSL2)

Import Neutrino OS as a standalone Windows Subsystem for Linux (WSL2) distribution.

1. **Download the tarball** in PowerShell:

```powershell
mkdir C:\NeutrinoOS
curl.exe -L "https://github.com/ankaarasm-tech/NeutrinoOS/releases/download/v0.1.5/neutrino-cli-x86_64.tar.gz" -o C:\NeutrinoOS\neutrino-cli-x86_64.tar.gz
```
*(Note: If you are on a Windows on ARM device, replace `x86_64` with `aarch64`.)*

2. **Import into WSL2:**

```powershell
wsl --import NeutrinoOS C:\NeutrinoOS\rootfs C:\NeutrinoOS\neutrino-cli-x86_64.tar.gz --version 2
```

3. **Launch Neutrino OS:**

```powershell
wsl -d NeutrinoOS /usr/bin/fish
```

---

## 4. macOS (via Podman or Lima)

Because Neutrino OS is a Linux rootfs, run it on macOS using **Podman** (Apple Silicon `aarch64` or Intel `x86_64`):

```bash
# Install and initialize Podman if not already set up
brew install podman
podman machine init
podman machine start

# Import and run Neutrino OS (use 'x86_64' on Intel Macs)
ARCH=$(uname -m | sed 's/arm64/aarch64/')
curl -L "https://github.com/ankaarasm-tech/NeutrinoOS/releases/download/v0.1.5/neutrino-cli-${ARCH}.tar.gz" | podman import - neutrino-os:0.1.5
podman run -it --rm neutrino-os:0.1.5 /usr/bin/fish
```

---

## Post-Install Quick Checks

Once inside Neutrino OS, verify your environment:

- **Run standard `glibc` binaries on `musl`:**
  ```fish
  gexec /path/to/glibc-binary
  ```
- **Run local LLMs with `llama.cpp`:**
  ```fish
  llama-cli -m /path/to/model.gguf -p "Hello from Neutrino OS!"
  ```
- **Check system info with custom ASCII branding:**
  ```fish
  neofetch --ascii /path/to/neutrino_ascii.txt
  ```
