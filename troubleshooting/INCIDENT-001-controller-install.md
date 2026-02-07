# INCIDENT-001 — Omada Controller install failure on bare Arch (resolved via Docker)

## Summary
After reinstalling my workstation, my Omada Controller was missing. I attempted to reinstall via AUR on a fresh Arch environment.
The install was slow and required repeated privilege prompts, and I did not want to babysit it.
I pivoted to running the controller from a Docker container, which was faster and reproducible.

## Impact
- Unable to manage Omada switch/AP from controller until restored
- Delayed VLAN/SSID recovery for Wi-Fi and IoT devices

## Environment
- Host OS: Arch Linux (fresh install)
- Network: OPNsense firewall + Omada switch + Omada AP
- Controller: Omada SDN Controller (Docker)

## Timeline (approx)
- Reinstalled Arch / workstation reset
- Attempted AUR controller install → slow + interactive prompts
- Cancelled/failed install
- Switched approach → Docker controller container
- Controller UI became accessible and ready for adoption

## Root cause
AUR-based install is not ideal in a fresh environment when:
- packages take a long time to compile/install
- install requires repeated sudo/password prompts
- reproducibility matters after rebuilds

## Resolution
Deployed Omada Controller via Docker container.
- Restored controller access through web UI
- Prepared to re-adopt devices and rebuild VLANs/SSIDs

## Prevention / Improvements
- Prefer Docker for controller services
- Store controller deployment steps + compose file in git
- Maintain backups/exports of controller config
- Document device inventory and management IPs in `inventory/`


