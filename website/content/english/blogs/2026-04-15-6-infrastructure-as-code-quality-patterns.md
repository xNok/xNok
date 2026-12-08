---
title: "6 Infrastructure as Code Quality Patterns for Production-Grade Repositories"
date: 2026-04-15
draft: false
categories: ["DevOps", "Security"]
tags: ["Infrastructure as Code", "OPA", "Conftest", "BATS", "Nix Flakes", "Changesets", "1Password", "CI/CD"]
images:
  - "https://xnok.github.io/infra-bootstrap-tools/infra-bootstrap-tools.webp"
---

> Original Article: [6 Infrastructure as Code Quality Patterns for Production-Grade Repositories | Infra Bootstrap Tools](https://xnok.github.io/infra-bootstrap-tools/blog/2026-04-15-7-iac-quality-patterns/)

## Summary

In this article, I reflect on a decade of evolving `infra-bootstrap-tools` from a simple personal server playground into a production-grade Infrastructure as Code (IaC) engineering lab, distilling **six core quality patterns** that bring application-level rigor to infrastructure repositories. Rather than relying on tribal knowledge or fragile glue scripts, every convention is codified, tested, and enforced automatically.

The six patterns span **OPA/Conftest** CI policy enforcement, decoupled shell scripts tested with **BATS**, hermetic **Nix Flakes** and **Flox** environments, layered Terraform/Ansible/workload idempotency, **Changesets** multi-granular Bill of Materials (BOM) releases, and **1Password** + `direnv` secret hygiene.

## Key Takeaways

*   **Policy-as-Code CI Hardening (OPA/Conftest):** Rego rules under `policies/ci/` enforce SHA-pinned GitHub Actions, least-privilege job permissions, explicit timeouts, and zero multiline inline scripts.
*   **Decoupled CI Scripts & BATS Testing:** Extracting pipeline logic into standalone `bin/ci/` scripts verified by BATS tests eliminates "commit-and-pray" debugging and ensures every CI step runs identically locally.
*   **Hermetic Environments & Layered Idempotency:** Nix Flakes (`nix develop .#<profile>`) and Flox guarantee identical toolchains, while strict separation across Terraform (provisioning), Ansible (OS bootstrap), and Swarm/Kubernetes (workloads) prevents half-broken "God Playbooks."
*   **Intentional BOM Releases & Secret Hygiene:** Hierarchical `package.json` BOMs with Changesets drive tag-routed GitHub Actions releases, while `direnv`, `op run`, hardware-backed SSH signing, and runtime secret lookups keep plaintext secrets off disk.
