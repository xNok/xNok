---
title: "The Holy Grail of Development Environments: My Journey to Nix"
date: 2026-05-02
draft: false
categories: ["Development Tools", "DevOps"]
tags: ["Nix", "Nix Flakes", "Home Manager", "direnv", "GitHub Actions", "DevExp"]
images:
  - "https://xnok.github.io/infra-bootstrap-tools/infra-bootstrap-tools.webp"
---

> Original Article: [The Holy Grail of Development Environments: My Journey to Nix | Infra Bootstrap Tools](https://xnok.github.io/infra-bootstrap-tools/blog/journey-to-nix/)

## Summary

In this article, I trace my multi-year search for a single, reproducible development environment across my Ubuntu laptop, cloud workspaces (Gitpod and GitHub Codespaces), and CI/CD pipelines. After outgrowing bloated toolchain Docker containers (`docker_tools_alias`) and a custom Bash installer CLI (`ibt`), I found the missing piece in **Nix**.

By combining modular `common.nix` shell profiles with **Nix Flakes** (`flake.nix` + `flake.lock`), **direnv** for automatic IDE activation, **Home Manager** for personal dotfiles, and `DeterminateSystems/nix-installer-action` in GitHub Actions, `infra-bootstrap-tools` now achieves complete parity across local machines, cloud workspaces, and CI runners without lengthy setup docs.

## Key Takeaways

*   **Outgrowing Docker & Custom Bash Scripts:** Containerized toolchains suffered from startup lag and Docker-in-Docker friction, while custom Bash scripts (`ibt`) created OS-specific maintenance overhead.
*   **Modular Nix Profiles (`common.nix`):** Splitting tools into targeted shells (such as `default`, `ansible`, and `python`) avoids monolithic environments while letting Python and Ansible keep their native `pyproject.toml`/`requirements.yml` dependency workflows.
*   **Nix Flakes & `direnv`:** `flake.lock` pins immutable package versions, `nix develop .#<profile>` exposes clean entrypoints, and `.envrc` with `use flake` automatically loads the right toolchain in the terminal and VS Code.
*   **100% Local-to-CI Parity:** Running `nix develop .#default --command make test` in GitHub Actions guarantees that CI executes against the exact same tool versions used locally.
