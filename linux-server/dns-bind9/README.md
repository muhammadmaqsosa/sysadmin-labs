# DNS server with BIND9 (Ubuntu Server)

Basis: official Ubuntu Server documentation. Status: not yet reproduced in a lab. Lab run: pending.

Source: https://documentation.ubuntu.com/server/how-to/networking/install-dns/

## Goal
A BIND9 server that caches and forwards queries, and is authoritative for one internal zone (forward and reverse).

## Steps
1. Install: `sudo apt install bind9`
2. Files live in `/etc/bind`: `named.conf.options` (global options), `named.conf.local` (your zones), `named.conf.default-zones`.
3. Caching and forwarding: add a `forwarders { ... };` block inside `options` in `named.conf.options`, then `sudo systemctl restart bind9.service`.
4. Forward zone: declare it in `named.conf.local`:
```
zone "example.com" {
    type master;
    file "/etc/bind/db.example.com";
};
```
5. Zone file `/etc/bind/db.example.com` (SOA, NS, A records; increment Serial on every change):
```
$TTL    604800
@       IN      SOA     example.com. root.example.com. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
@       IN      NS      ns.example.com.
@       IN      A       192.168.1.10
ns      IN      A       192.168.1.10
```
6. Reverse zone `1.168.192.in-addr.arpa` in `named.conf.local`, with a `db.192` file holding PTR records.
7. Restart and test: `sudo systemctl restart bind9.service`, then `dig @127.0.0.1 example.com`.

## Notes
- `example.com` and the 192.168.x addresses are documentation placeholders.
- Use `named-checkconf` and `named-checkzone` before restarting.
