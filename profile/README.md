# Project Solstice

An immutable, source-built Linux desktop stack.

## Repositories

- **[mercury](https://github.com/projectsolstice/mercury)** — Immutable bootc OCI desktop OS built from source with BuildStream 2 on top of `gnome-build-meta` and `freedesktop-sdk`. Owns the kernel, drivers, hardware support, Secure Boot, systemd services, portals, and core desktop/container plumbing.
- **[triton](https://github.com/projectsolstice/triton)** — Graphical desktop and UI layer: shell, panel, launcher, notifications, greeter, lock screen, settings, and system monitor.
- **[nx](https://github.com/projectsolstice/nx)** — Unprivileged user package layer backed by `nixpkgs-unstable` (`cache.nixos.org`) for daily CLI tools and development libraries.

## Contributing

See our org-wide [CONTRIBUTING.md](../CONTRIBUTING.md) and [SECURITY.md](../SECURITY.md).
