---
title: "Cloud Exit: 70% Savings, Zero Downtime"
description: "How a location-agnostic compute abstraction let MerchantWords leave hyperscale cloud for bare metal without sacrificing uptime."
date: 2025-12-10
preview: ""
draft: false
tags:
    - resume
    - cloud
    - infrastructure
    - terraform
    - ansible
    - incus
    - tailscale
    - cloudflare
categories:
    - Career Stories
authors: Ivan Lawrence
author: Ivan Lawrence
externalLink: ""
series:
    - Career Stories
slug: cloud-exit-70-percent-savings-zero-downtime
---

# Hook

We moved a live production platform off hyperscale cloud and cut infrastructure spend by 70%. The platform stayed up through every migration and hardware swap — no customer downtime, no lost requests.

# Evidence

At MerchantWords, we set out to dramatically cut infrastructure burn and boost margins by migrating off hyperscale cloud for terrestrial bare metal without sacrificing deployment repeatability or uptime. To avoid binding workloads to static IPs, fragile ISP links, or bespoke host setups, I built a location-agnostic compute abstraction with the entire stack managed as infrastructure as code. Every physical host ran Debian, and Ansible configured the OS and Incus identically across the fleet. Terraform managed the hypervisor layer and declaratively provisioned guest VMs and containers, with Terraform, Ansible, and shell scripts handling their configuration. To the application layer, physical hardware behaved like an elastic, code-defined pool of cloud instances.

The non-obvious piece was decoupling networking from physical location using two outbound-initiated planes: a Tailscale mesh for internal management and load-balanced Cloudflare Tunnels for customer ingress. Because both planes dialed out from behind NAT rather than relying on static IPs, BGP, or perimeter firewalls, workloads became completely topology-independent. I joked you could run a production node from a coffee shop, and in practice we failed sites over to Starlink during local ISP outages with zero reconfiguration.

# Result

When surging database writes exposed storage I/O bottlenecks on the initial disk layout, that abstraction paid off directly. We drained workloads to peer nodes across the mesh, installed redundant internal NVMe drives on each server, and re-balanced stateful database guests back onto the upgraded storage with zero customer downtime.

# Outcome

Monthly infrastructure spend dropped by 70% while uptime held at 99.999%.
