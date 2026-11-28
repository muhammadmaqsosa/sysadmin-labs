# DHCP server on Ubuntu Server with ISC Kea

Author: Muhammad Maqsosa

A DHCP server that hands out addresses from a pool on one LAN interface, with a default gateway and DNS servers.

Basis: official Ubuntu Server documentation (Ubuntu 23.04 and later, Kea 2.4 on 24.04 LTS).

## Why Kea and not isc-dhcp-server
ISC has discontinued ISC DHCP. Ubuntu now ships Kea as the supported DHCP server (24.04 release notes). Old tutorials with `isc-dhcp-server` and `dhcpd.conf` still work on older releases but are end of life upstream. To convert an old config, Ubuntu ships the `keama` package.

## Requirements
- Ubuntu Server 24.04 LTS or newer, with a static IP on the LAN interface (example: `192.168.1.254/24` on `eth1`).
- No other DHCP server on that LAN.

## Steps
1. Install:
   ```bash
   sudo apt update && sudo apt install kea
   ```
   The installer asks about a password for the `kea-api` user (Kea control agent). Pick "random" or set one. Without it `kea-ctrl-agent` does not start. The server itself (`kea-dhcp4-server`) runs without it.
2. Edit `/etc/kea/kea-dhcp4.conf`:
   ```json
   {
   "Dhcp4": {
     "interfaces-config": { "interfaces": ["eth1"] },
     "control-socket": { "socket-type": "unix", "socket-name": "/run/kea/kea4-ctrl-socket" },
     "lease-database": { "type": "memfile", "lfc-interval": 3600 },
     "valid-lifetime": 600,
     "max-valid-lifetime": 7200,
     "subnet4": [{
       "id": 1,
       "subnet": "192.168.1.0/24",
       "pools": [{ "pool": "192.168.1.150 - 192.168.1.200" }],
       "option-data": [
         { "name": "routers", "data": "192.168.1.254" },
         { "name": "domain-name-servers", "data": "192.168.1.1, 192.168.1.2" },
         { "name": "domain-name", "data": "lab.example" }
       ],
       "reservations": [
         { "hw-address": "aa:bb:cc:dd:ee:ff", "ip-address": "192.168.1.20" }
       ]
     }]
   }
   }
   ```
   Replace the interface, subnet, pool, DNS and the example MAC. The `reservations` block (fixed address per MAC) is an addition to the official example. Keep the reserved address outside the pool.
3. Apply:
   ```bash
   sudo systemctl restart kea-dhcp4-server
   sudo systemctl status kea-dhcp4-server
   ```
   Or reload without restart through the control agent (needs the API password):
   ```bash
   kea-shell --host 127.0.0.1 --port 8000 --auth-user kea-api \
     --auth-password "$(sudo cat /etc/kea/kea-api-password)" --service dhcp4 config-reload
   ```
   then press Ctrl-D. Expected answer: `Configuration successful.`
4. Open UDP port 67 if `ufw` is on: `sudo ufw allow 67/udp`.

## Verification
- Server: `journalctl -u kea-dhcp4-server -f` shows `DHCP4_LEASE_ALLOC` lines when a client connects.
- Config check before applying: `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`.
- Client: Linux `sudo dhclient -v eth0`, Windows `ipconfig /renew`. Expect an address in the pool, the gateway and DNS from the config.
- Leases file: `/var/lib/kea/kea-leases4.csv`.

Lab run: pending (add date and result here after running it).

## Troubleshooting
| Symptom | Cause / fix |
|---|---|
| Service fails at start | JSON error (trailing comma). Run the `-t` check. |
| No lease for clients | Wrong interface name, or the server NIC has no IP inside the subnet. |
| Clients on other VLANs get nothing | Needs a DHCP relay on the router; Kea needs a subnet for the relay's network. |
| Two servers answer | Another DHCP server (router) on the same LAN. Disable one. |

## Sources
- Ubuntu Server docs: How to install and configure isc-kea, https://documentation.ubuntu.com/server/how-to/networking/install-isc-kea/
- Ubuntu 24.04 release notes (Kea replaces ISC DHCP), https://documentation.ubuntu.com/release-notes/24.04/
