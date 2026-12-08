---
title: "My Personal Nix Configuration: Discoveries and Learnings"
date: 2026-06-26
draft: false
categories: ["Development Tools", "Developer Experience"]
tags: ["Nix", "Home Manager", "Nix Flakes", "1Password", "AppArmor", "Linux", "DevExp"]
images:
  - "https://xnok.github.io/infra-bootstrap-tools/infra-bootstrap-tools.webp"
---

> Original Article: [My Personal Nix Configuration: Discoveries and Learnings | Infra Bootstrap Tools](https://xnok.github.io/infra-bootstrap-tools/blog/home-manager-article/)

## Summary

In this article, I share the unvarnished, behind-the-scenes lessons from running **Home Manager** on a generic Ubuntu Linux laptop rather than pure NixOS. While declarative dotfiles and rollback-safe `/nix/store/` isolation make managing CLI tools effortless, straddling user-space Nix profiles and a host Linux desktop introduces subtle friction around package boundaries, desktop integration, sandboxing, and hardware biometrics.

I walk through practical rules for separating global Home Manager tools from project-level `direnv` + Nix shells, fixing missing application launcher icons, resolving Electron sandbox crashes cleanly via a targeted host AppArmor profile instead of `--no-sandbox`, wiring **1Password** SSH/Git commit signing, and organizing the setup with **Nix Flakes**.

## Key Takeaways

*   **Global vs. Project Boundaries:** Keep universal tools (`git`, `gh`, `zsh`, `just`, `uv`) in `home.nix` and isolate language runtimes or CI-shared tools in project-level `shell.nix`/`flake.nix` files with `direnv`.
*   **Generic Linux Desktop Integration:** Enabling `targets.genericLinux.enable = true` and `xdg.enable = true` exports `XDG_DATA_DIRS` so GNOME and desktop launchers index `.desktop` files and icons from `~/.nix-profile/share`.
*   **Safe Electron Sandboxing:** Instead of disabling security with `--no-sandbox`, a targeted host AppArmor profile (`/etc/apparmor.d/nix-packages`) grants `userns` permissions to `/nix/store/**` binaries so VS Code and Electron apps run sandboxed.
*   **1Password Integration & Flakes:** Symlinking the Nix-managed Polkit policy to the host and configuring `~/.1password/agent.sock` enables SSH authentication and Git commit signing via `op-ssh-sign`, while transitioning to `flake.nix` locks dependencies reproducibly.
