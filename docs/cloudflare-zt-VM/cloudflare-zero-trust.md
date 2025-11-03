# Cloudflare Zero Trust & Tunnel Setup

This document explains how **Cloudflare Zero Trust (ZT)** and **Cloudflare Tunnel** were configured to securely access internal homelab services running on **Proxmox** — without exposing open ports to the internet.

---

## Overview

The goal is to provide **secure, identity-based access** to internal dashboards (like Proxmox or development tools) over HTTPS, while keeping all network traffic **outbound-only** from the homelab.

### Key Benefits
- No exposed public IPs or port forwarding  
- All access encrypted through Cloudflare’s edge network  
- Identity-based login and MFA enforced by Cloudflare Zero Trust  
- Managed DNS and SSL certificates automatically via Cloudflare  
