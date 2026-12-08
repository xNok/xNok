---
title: "Building a Dark K3s Cluster: Hiding the Kubernetes API Server Behind OpenZiti"
date: 2026-11-22
draft: false
categories: ["Kubernetes", "Security"]
tags: ["K3s", "OpenZiti", "Zero Trust", "GitOps", "Flux", "Kubernetes", "Infrastructure as Code"]
images:
  - "https://xnok.github.io/infra-bootstrap-tools/infra-bootstrap-tools.webp"
---

> Original Article: [Building a Dark K3s Cluster: Hiding the Kubernetes API Server Behind OpenZiti | Infra Bootstrap Tools](https://xnok.github.io/infra-bootstrap-tools/blog/dark-k3s-zero-trust/)

## Summary

In this article, I explain how we built **Dark K3s** in `infra-bootstrap-tools` to eliminate public exposure of the Kubernetes API server (port `6443`) without taking on the operational complexity of traditional VPNs like WireGuard or OpenVPN. Instead of relying on perimeter networking or subnet-wide VPN access, we bind the K3s control plane strictly to `127.0.0.1`, enforce a default-deny firewall, and expose cluster administration exclusively over an **OpenZiti** zero-trust overlay mesh.

To manage workloads declaratively without opening inbound CI/CD ports, the architecture pairs the dark cluster with a **Monorepo Flux D2** GitOps pipeline using branchless OCI artifacts on GHCR, layered `valuesFrom` ConfigMaps, and a local Kind test harness (`make test-flux-d2`). Along the way, I share practical gotchas around Flux watch annotations, `postBuild` variable escaping, and `trust-manager` namespace alignment.

## Key Takeaways

*   **Zero Public API Surface:** Binding K3s to `127.0.0.1` (`tls-san: k3s.ziti`) leaves only OpenZiti's mTLS-protected overlay ports (`8441`, `8442`) exposed, making the API server invisible to port scanners.
*   **OpenZiti In-Cluster Routing:** An in-cluster OpenZiti Edge Router pod bridges `k3s.ziti:6443` to `127.0.0.1:6443`, allowing workstation `kubectl` traffic via `ziti-edge-tunnel` with identity-based least privilege.
*   **Branchless Flux D2 GitOps:** GitHub Actions packages manifests as OCI artifacts in GHCR, separating cluster-specific `fleet/<cluster>` bootstraps from shared `infra-addons` Kustomize components.
*   **Hard-Earned Production Gotchas:** Enabling `reconcile.fluxcd.io/watch: Enabled` on `valuesFrom` ConfigMaps, escaping shell variables as `$${TOKEN}` during Flux `postBuild` substitution, aligning `trust-manager`'s `--trust-namespace` with OpenZiti, and validating changes locally on Kind prevent hours of debugging.
