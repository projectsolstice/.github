# Project Solstice

An immutable, source-built Linux desktop stack.

## Stack

| Repository | Role |
|---|---|
| **[mercury](https://github.com/projectsolstice/mercury)** | Immutable `bootc` OCI desktop OS built from source with BuildStream 2 on `gnome-build-meta` and `freedesktop-sdk`. Owns the kernel, drivers, Secure Boot, systemd services, portals, and core desktop/container plumbing. |
| **[triton](https://github.com/projectsolstice/triton)** | Wayland desktop layer for `niri`: shell, panel, launcher, notifications, greeter, lock screen, settings, and system monitor. |
| **[kuiper](https://github.com/projectsolstice/kuiper)** | Unprivileged user package manager (`kpx`) backed by `nixpkgs-unstable` for daily CLI tools and development libraries. |

## Roadmap & Contributing

- **Roadmap**: tracked on the [Project Solstice](https://github.com/orgs/projectsolstice/projects/1) board
- **Contributing**: see [CONTRIBUTING.md](../CONTRIBUTING.md)
- **Security**: see [SECURITY.md](../SECURITY.md)
