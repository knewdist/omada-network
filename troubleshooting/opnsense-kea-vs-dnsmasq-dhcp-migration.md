# DHCP + Management Network Fix (OPNsense Kea vs dnsmasq) + Proxmox Host IP Migration

## Goal
- Make **OPNsense** the single source of truth for DHCP on LAN
- Ensure Omada switch/AP + clients get predictable IPs (leases + reservations)
- Remove “ghost” DHCP behavior caused by multiple DHCP servers
- Bring **Proxmox host** back onto the main LAN (no longer trapped behind VLAN/WireGuard-only access)

## Symptoms
- LAN clients received IPs, but **leases were missing** in the expected UI
- Confusing DHCP behavior / inconsistent visibility
- Proxmox host stayed on an old subnet (previous VLAN/WireGuard design), so it didn’t appear where expected

## Environment
- OPNsense as gateway/router
- TP-Link Omada switch + AP
- Linux workstation (systemd-networkd / systemd-resolved)
- Proxmox VE host (bridge `vmbr0`)

---

## Root Cause
Two DHCP stacks were effectively in play:
- **Kea DHCPv4** was enabled/configured
- **dnsmasq DNS & DHCP** was also serving DHCP leases

This caused:
- Clients to get addresses, but leases to appear under the “other” service
- Confusing lease tables and difficulty creating accurate reservations

---

## Fix Summary (High-Level)
1. Pick **ONE** DHCP authority on LAN (Kea or dnsmasq — not both)
2. Ensure the chosen DHCP server has a defined subnet + pool
3. Restart DHCP service and renew client leases
4. Confirm leases show up in the correct lease table
5. Create reservations after leases are visible
6. Fix Proxmox host IP + gateway so it’s on the correct LAN subnet

---

## Step-by-Step

### 1) Verify which DHCP server is actually issuing leases
- If leases don’t show under `Services > Kea DHCP > Leases DHCPv4`,
  check `Services > Dnsmasq DNS & DHCP > Leases`.

If leases are showing under dnsmasq, then dnsmasq is the active DHCP server.

---

### 2) Choose ONE DHCP server for LAN
**Recommended:** Use **Kea DHCPv4** for DHCP, and disable DHCP in dnsmasq.

Options:
- **Option A (Preferred):** Kea DHCPv4 = DHCP server, dnsmasq DHCP disabled
- **Option B:** dnsmasq = DHCP server, Kea DHCPv4 disabled

> Do not run both DHCP servers on the same broadcast domain.

---

### 3) If using Kea: disable DHCP in dnsmasq
- Go to: `Services > Dnsmasq DNS & DHCP`
- Remove/disable any DHCP ranges
- Apply changes
- Restart dnsmasq service

---

### 4) Ensure Kea has an active subnet + pool
- Go to: `Services > Kea DHCPv4 > Subnets`
- Confirm LAN subnet exists (ex: `192.168.1.0/24`)
- Confirm DHCP pool exists (ex: `192.168.1.100 - 192.168.1.199`)
- Apply changes
- Restart Kea DHCP service

---

### 5) Force a client to renew DHCP and confirm lease visibility
On Linux workstation with systemd-networkd:
- Restart network services
- Confirm interface received DHCP lease (IP/gateway/DNS)
- Verify the lease now appears under the correct OPNsense lease page

Result:
- Workstation lease appears under `Kea DHCPv4 > Leases DHCPv4`

---

### 6) Create DHCP reservations (static mappings)
Once the device shows in the lease table:
- Copy MAC address
- Create a reservation for:
  - Omada switch
  - AP
  - Linux workstation (optional)
  - Proxmox host (optional, host is usually static on the host config)

---

## Proxmox Host: Fix Old VLAN/WireGuard-only IP

### Symptoms
- Proxmox host still had an old IP/subnet (previous VLAN design)
- Host did not show up in LAN lease tables / expected subnet

### Fix
- Update `/etc/network/interfaces` so `vmbr0` is on the correct LAN subnet
- Set gateway to OPNsense (ex: `192.168.1.1`)
- Reload networking safely
- Validate routing + DNS

Validation checklist from console:
- `ip a` shows LAN IP on `vmbr0`
- `ip route` default route points to OPNsense
- `ping 192.168.1.1` works
- `ping 8.8.8.8` works
- `ping google.com` works

Result:
- Proxmox web UI reachable on the new LAN IP
- No WireGuard dependency to manage the host

---

## Final Verification
- Only one DHCP server active on LAN
- Lease visibility matches the selected DHCP server
- Reservations stable
- Proxmox host reachable on LAN with correct gateway/DNS
- Workstation confirms routing + DNS

---

## Lessons Learned
- DHCP should have **one** authoritative server per L2 segment
- “Missing leases” often means you’re looking at the wrong DHCP service
- Always validate:
  - gateway reachability
  - raw internet routing
  - DNS resolution
  before assuming firewall/VLAN issues
- Keep Proxmox management reachable on a predictable management network (LAN or mgmt VLAN), not trapped behind special paths

