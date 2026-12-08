---
title: "How to Run an Ansible Playbook using GitHub Actions"
date: 2024-01-05
draft: false
categories: ["DevOps"]
tags: ["Ansible", "GitHub Actions", "CI/CD", "Automation", "ansible-lint"]
images:
  - "https://xnok.github.io/infra-bootstrap-tools/infra-bootstrap-tools.webp"
---

> Original Article: [How to Run an Ansible Playbook using GitHub Actions | Infra Bootstrap Tools](https://xnok.github.io/infra-bootstrap-tools/blog/ansible-github-actions/)

## Summary

In this article, I show how to move from running **Ansible** playbooks manually on your laptop to executing them automatically in a **GitHub Actions** CI/CD pipeline. Starting with a minimal `hello-world.yaml` playbook, the tutorial builds a two-stage workflow that validates code quality before applying changes to target servers.

The first job enforces best practices using `ansible-lint` with inline pull-request annotations, while the dependent `run-playbook` job sets up a pinned Python environment, injects encrypted inventory and SSH credentials from GitHub Secrets, and runs `ansible-playbook` on push, pull request, or manual dispatch.

## Key Takeaways

*   **Automated Linting Gate (`validate`):** Running `ansible-community/ansible-lint-action` catches syntax and style issues early and surfaces annotations directly on pull requests, customizable via `.ansible-lint` `skip_list`.
*   **Reproducible Python Environment:** Installing pinned versions of `ansible`, `ansible-lint`, and dependencies from `requirements.txt` ensures consistent runner behavior.
*   **Secret-Backed Inventory & SSH:** Writing the `INVENTORY` secret to a runner file and loading `SSH_KEY` and `KNOWN_HOSTS` via `shimataro/ssh-key-action` keeps host credentials out of Git.
*   **Foundation for Full IaC Pipelines:** Pairs naturally with Terraform-generated inventories, SSH keys, and GitHub Environments for end-to-end automated provisioning.
