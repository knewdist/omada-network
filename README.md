# Omada Controller on Arch (Docker) — Homelab Network Management

This repo documents how I restored and rebuilt my TP-Link Omada network management stack after a workstation reinstall.

## Goals
- Run Omada Controller reliably on Arch Linux
- Avoid long AUR installs and password-prompt babysitting
- Manage TP-Link Omada switch + AP from a local controller
- Keep configuration and recovery steps documented like an internal IT/MSP runbook

## Why Docker
I originally attempted an AUR install on a fresh Arch system. The install was slow and required repeated privilege prompts, making it error-prone and hard to reproduce.

Docker provides:
- Reproducibility (same container = same behavior)
- Faster recovery after OS reinstall
- Easy upgrades/rollbacks
- Clean separation from the host OS

## What’s in here
- `docker/` — controller container setup
- `inventory/` — devices, IP plan, VLAN notes
- `operations/` — day-to-day tasks (adopt, firmware, backups)
- `troubleshooting/` — fixes and failure modes I hit
- `security/` — hardening notes and access patterns

## Quick start (high level)
1. Install Docker
2. Start controller via docker-compose
3. Access the controller web UI
4. Adopt switch/AP
5. Rebuild VLAN + SSID config

## Status
Working: Controller runs in Docker and is accessible via web UI.  
Next: Adopt devices, rebuild VLAN/SSID config, and export backups.
