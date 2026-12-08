---
title: "Intentional Releases: Why I Chose Changesets over Semantic-Release"
date: 2026-04-12
draft: false
categories: ["DevOps", "Development Tools"]
tags: ["Changesets", "Semantic Versioning", "CI/CD", "GitHub Actions", "Monorepo", "Release Management"]
images:
  - "https://xnok.github.io/infra-bootstrap-tools/infra-bootstrap-tools.webp"
---

> Original Article: [Intentional Releases: Why I Chose Changesets over Semantic-Release | Infra Bootstrap Tools](https://xnok.github.io/infra-bootstrap-tools/blog/intentional-releases-changesets/)

## Summary

In this article, I explain why I moved away from commit-driven automation like `semantic-release` and adopted **Changesets** to manage versioning and releases across `infra-bootstrap-tools`—a polyglot monorepo containing Ansible collections, Python packages, Terraform modules, and Docker Swarm stacks with no Node.js application code. While conventional commits help developers communicate on pull requests, turning raw commit histories directly into changelogs creates noisy release notes that miss operator intent.

By placing lightweight `package.json` manifests across non-Node directories and separating versioning from publishing, **Changesets** introduces an explicit review pause via a "Version Packages" pull request. Once merged, generated `<package>@<version>` Git tags trigger a central GitHub Actions dispatcher (`.github/workflows/release.yml`) that routes each artifact to its native publishing pipeline.

## Key Takeaways

*   **Human Intent Over Commit Noise:** Commit messages are written for code reviewers, whereas `.changeset/` summaries are written for end users and operators to explain value, upgrade paths, and breaking changes.
*   **Polyglot Monorepo Versioning:** Adding private `package.json` workspaces lets Changesets track dependencies and cascade version bumps across Ansible roles, Python packages, and Docker stacks.
*   **Gateway "Version Packages" PR:** `changesets/action@v1` aggregates pending changesets into a single reviewable release PR that updates `CHANGELOG.md` files before any tag is cut.
*   **Central Tag-Based Publish Dispatcher:** Pushing `<package>@<version>` tags triggers reusable GitHub Actions workflows (`release-ansible.yml`, `release-python.yml`, `release-stacks.yml`) to publish to Ansible Galaxy, PyPI, or container registries.
