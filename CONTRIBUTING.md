# Contributing to Project Solstice

## Stack Boundaries

Route changes to the repository that owns them:

- **`mercury`**: Base OS (kernel, drivers, hardware, boot/Secure Boot, systemd units, portals, PAM/D-Bus/polkit).
- **`triton`**: Graphical desktop UI (shell, panel, launcher, notifications, greeter, lock screen, settings, and system monitor).
- **`kuiper`**: Unprivileged user CLI tools and dev libraries (`kpx add <pkg>`).

## Workflow

1. **Feature branches**: Open pull requests targeting `main`. Do not push directly to `main`.
2. **Conventional commits**: Use `<type>(<scope>): <description>` (e.g., `feat(desktop): ...`, `fix(ci): ...`).
3. **CI & security**: Pin third-party GitHub Actions to full 40-char commit SHAs with an exact release comment (e.g., `# v7.0.1`). Workflows are linted with `zizmor`.
4. **Verification**: Run the repository's local checks before opening a PR and report only checks you actually ran.
5. **Issues**: Reference `Closes #<n>` in PRs so linked project boards update automatically.
