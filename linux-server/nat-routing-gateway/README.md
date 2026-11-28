# Ubuntu Server as a router and NAT gateway

Author: Muhammad Maqsosa

One Ubuntu machine with two NICs shares its internet connection with a private LAN: IP forwarding plus masquerading (source NAT).

Status: written from the official documentation, not yet reproduced step by step in a lab. See Verification.

## Layout (example, change to yours)
- `eth0`: uplink to the internet (DHCP or static from the ISP router).
- `eth1`: LAN, `192.168.0.1/24`. LAN clients use `192.168.0.1` as gateway (hand it out with the [DHCP guide](../dhcp-kea/README.md)).

## 1. Static IP on the LAN side (Netplan)
File `/etc/netplan/60-lan.yaml` (Netplan files are YAML and must end in `.yaml` and use `600` permissions, per https://github.com/canonical/netplan/blob/main/doc/reference.md; Ubuntu's own examples use `/etc/netplan/99_config.yaml`, see https://documentation.ubuntu.com/server/explanation/networking/configuring-networks/):
```yaml
network:
  version: 2
  ethernets:
    eth1:
      addresses: [192.168.0.1/24]
```
```bash
sudo chmod 600 /etc/netplan/60-lan.yaml
sudo netplan try
```
`eth0` and `eth1` are examples. Apply with `sudo netplan try` (rolls back unless you confirm, https://netplan.readthedocs.io/en/stable/netplan-try/) and use `sudo netplan apply` once confirmed. Check real names with `ip -br link`.

## 2. Enable forwarding
```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/70-routing.conf
sudo sysctl -p /etc/sysctl.d/70-routing.conf
```

## 3a. NAT with ufw (Ubuntu's default firewall)
1. In `/etc/default/ufw` set `DEFAULT_FORWARD_POLICY="ACCEPT"`.
2. In `/etc/ufw/sysctl.conf` uncomment `net/ipv4/ip_forward=1`.
3. At the top of `/etc/ufw/before.rules`, after the header comments, add:
   ```
   *nat
   :POSTROUTING ACCEPT [0:0]
   -A POSTROUTING -s 192.168.0.0/24 -o eth0 -j MASQUERADE
   COMMIT
   ```
4. Apply: `sudo ufw disable && sudo ufw enable`.
   Do not delete the `COMMIT` line. Allow SSH first (`sudo ufw allow OpenSSH`) so you don't lock yourself out.

## 3b. NAT with plain iptables
```bash
sudo iptables -t nat -A POSTROUTING -s 192.168.0.0/24 -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o eth1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```
These are lost on reboot. Persist with `sudo apt install iptables-persistent` and `sudo netfilter-persistent save` (the official page suggests `/etc/rc.local`; the package is the cleaner way and is an addition here).

## Verification
- On the gateway: `sysctl net.ipv4.ip_forward` returns `1`.
- On a LAN client: `ping 192.168.0.1`, then `ping 1.1.1.1`, then `ping example.com` (the last one tests DNS).
- On the gateway: `sudo conntrack -L` (package `conntrack`) lists translated connections, or `sudo iptables -t nat -L -n -v` shows rising packet counters on the MASQUERADE rule.
- Trace from the client: `traceroute 1.1.1.1`, first hop must be `192.168.0.1`.

Lab run: pending (add date and result here after running it).

## Troubleshooting
| Symptom | Fix |
|---|---|
| Client pings gateway but not the internet | Forwarding off, or MASQUERADE `-o` names the wrong interface. |
| IPs work, names don't | Client has no DNS server; set it in DHCP. |
| Works until reboot | Rules or sysctl not persisted. |
| Locked out after `ufw enable` | Allow SSH before enabling. |

## Notes
Ubuntu's docs also describe nftables as the modern backend (`masquerade` in a `nat` chain with hook `postrouting`). On current Ubuntu `iptables` commands run through the nft compatibility layer, so the above works either way.

## Sources
- Ubuntu Server docs: Firewall, IP masquerading, https://ubuntu.com/server/docs/how-to/security/firewalls/
- Ubuntu security docs, nftables, https://documentation.ubuntu.com/security/security-features/network/firewall/nftables/
