---
title: "How to Provision VMs on DigitalOcean with Terraform"
date: 2024-01-28
draft: false
categories: ["DevOps"]
tags: ["Terraform", "DigitalOcean", "Infrastructure as Code", "Terraform Cloud", "Cloud"]
images:
  - "https://xnok.github.io/infra-bootstrap-tools/infra-bootstrap-tools.webp"
---

> Original Article: [How to Provision VMs on DigitalOcean with Terraform | Infra Bootstrap Tools](https://xnok.github.io/infra-bootstrap-tools/blog/digitalocean-vms-terraform/)

## Summary

In this article, I walk through provisioning virtual machines (Droplets) on **DigitalOcean** using **Terraform** so you can spin up, organize, and tear down self-hosted infrastructure reproducibly instead of clicking through the web UI. Using a clean, standard project layout (`backend.tf`, `versions.tf`, `main.tf`, `variables.tf`), the guide sets up remote state management and automated VM creation from scratch.

You will learn how to store state remotely in **Terraform Cloud**, pin the `digitalocean/digitalocean` provider, attach an existing SSH key, group Droplets inside a `digitalocean_project`, and output node IPv4 addresses after running `terraform plan` and `terraform apply`.

## Key Takeaways

*   **Standard Terraform File Layout:** Separate remote state (`backend.tf`), provider constraints (`versions.tf`), resource definitions (`main.tf`), and configurable parameters (`variables.tf`) for maintainable IaC.
*   **Remote State with Terraform Cloud:** Configuring the `remote` backend on `app.terraform.io` and storing `DIGITALOCEAN_ACCESS_TOKEN` in variable sets keeps state and credentials centralized.
*   **Organized Droplet Provisioning:** Use `count = var.worker_count`, a `data "digitalocean_ssh_key"` lookup, and a `digitalocean_project` resource to group Droplets cleanly and expose `nodes_ip` outputs.
*   **Reproducible Lifecycle:** Validate changes with `terraform plan` and apply them with `terraform apply` to keep self-hosted environments easy to rebuild or destroy.
