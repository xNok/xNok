---
title: "Experimenting with Docker Swarm using Vagrant and Ansible"
date: 2023-12-10
draft: false
categories: ["DevOps"]
tags: ["Docker Swarm", "Vagrant", "Ansible", "Homelab", "VirtualBox", "Infrastructure as Code"]
images:
  - "https://xnok.github.io/infra-bootstrap-tools/infra-bootstrap-tools.webp"
---

> Original Article: [Experimenting with Docker Swarm using Vagrant and Ansible | Infra Bootstrap Tools](https://xnok.github.io/infra-bootstrap-tools/blog/homelab-docker-swarm/)

## Summary

In this article, I build a multi-node **Docker Swarm** test lab locally using **Vagrant**, VirtualBox, and **Ansible**—providing a realistic, zero-cost sandbox for experimenting with container orchestration before deploying to cloud servers. Expanding on a single-VM setup, the `Vagrantfile` provisions two worker nodes alongside a dedicated controller VM that runs `ansible_local` to mirror real CI/CD execution.

I walk through organizing minimal Ansible roles to install Docker and initialize the swarm (`docker-swarm-controller`, `docker-swarm-manager`, and `docker-swarm-node`), sharing join tokens safely via Ansible facts, verifying cluster readiness with `docker node ls`, and recovering from provisioning hiccups without rebuilding from scratch.

## Key Takeaways

*   **Multi-VM Vagrant Topology:** Provisions three VirtualBox VMs using `linked_clone` for speed, static private IPs, synced playbook folders, and an `ansible_local` controller node.
*   **Modular Ansible Swarm Roles:** Separates Docker installation from Swarm control (`docker-swarm-controller`, `docker-swarm-manager`, `docker-swarm-node`), passing manager and worker join tokens via `hostvars` facts.
*   **Non-Interactive SSH Tuning:** Configuring `ansible.cfg` with `UserKnownHostsFile=/dev/null` and `IdentitiesOnly=yes` ensures smooth headless provisioning both locally and in CI/CD.
*   **Fast Failure Recovery:** Use `vagrant provision controller` or `vagrant reload <node>` to resume failed runs cleanly rather than destroying the entire lab.
