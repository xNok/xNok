---
title: "From Google Jules to KubeOpenCode: Self-Hosting Autonomous AI Agents on k3s with GitOps"
date: 2026-11-12
draft: false
categories: ["Kubernetes", "DevOps"]
tags: ["KubeOpenCode", "K3s", "GitOps", "Flux", "AI Agents", "Task as Code", "Kubernetes"]
images:
  - "images/ac-website-og.png"
---

> Original Article: [From Google Jules to KubeOpenCode: Self-Hosting Autonomous AI Agents on k3s with GitOps | CNCF Landscape A to Z](https://cncf-landscape-a-to-z.com/posts/migrating-from-jules-to-kubeopencode/)

## Summary

In this article, I walk through migrating our **Task as Code** workflow from **Google Jules** to **KubeOpenCode** running on a self-hosted **k3s** cluster. While asynchronous SaaS coding agents demonstrated the value of shifting engineers from active typists to reviewers, relying on an external managed service introduced lock-in, GitHub Actions runner overhead, limited toolchain customization, and service deprecation risk.

By deploying the **KubeOpenCode** operator (`kubeopencode.io/v1alpha1`), autonomous agents become declarative Kubernetes primitives managed through GitOps with **Flux** and **Kustomize**. Each repository defines its own `.kubeopencode/` manifests—an `AgentTemplate`, standby `Agent`, and purpose-named `CronTask` schedules—while preserving accumulated domain learnings directly inside the repository under `docs/domain-memory/`.

## Key Takeaways

*   **Kubernetes-Native Agent Primitives:** Replace SaaS agent setups and GitHub Actions cron workflows with declarative `AgentTemplate`, `Agent`, and `CronTask` custom resources on k3s.
*   **Self-Syncing Git Contexts & Secrets:** `AgentTemplate` mounts target repositories via hot-reloading Git contexts (`sync.policy: HotReload`) while cluster owners inject credentials cleanly through Kustomize overlays.
*   **Purpose-Driven CronTasks:** Splitting scheduled work into dedicated manifests named by intent (e.g., `cncf-project-research`, `cncf-compass-audit`, `cncf-palette-review`) keeps schedules flexible and easy to reconcile via `kubectl apply -k` or Flux `Kustomization`.
*   **Cost & Resource Efficiency:** Combining `standby.idleTimeout` scale-down with floating lightweight models (`google/gemini-flash-lite-latest`) and preserved `docs/domain-memory/` files delivers fast, deterministic GitOps automation with zero SaaS lock-in.
