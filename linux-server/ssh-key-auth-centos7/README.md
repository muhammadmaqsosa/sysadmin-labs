# SSH key authentication on CentOS 7

Basis: official Red Hat Enterprise Linux 7 documentation (CentOS 7 is rebuilt from RHEL 7). Status: not yet reproduced in a lab. Lab run: pending.

Sources:
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/system_administrators_guide/ch-openssh
- https://documentation.ubuntu.com/server/how-to/security/openssh-server/

## Steps
1. On the client, create a key pair: `ssh-keygen -t rsa` (ECDSA: `ssh-keygen -t ecdsa`). Set a passphrase.
2. Copy the public key to the server: `ssh-copy-id -i ~/.ssh/id_rsa.pub user@hostname`. It is appended to `~/.ssh/authorized_keys`.
3. Test the key login in a second session.
4. Only then, in `/etc/ssh/sshd_config` set `PasswordAuthentication no` (check that `PubkeyAuthentication no` is not set) and restart `sshd`.
5. Verify a server fingerprint with `ssh-keygen -l -f /etc/ssh/ssh_host_ecdsa_key.pub`.

## Lifecycle note
CentOS Linux 7 reached end of life on June 30, 2024 (https://www.redhat.com/en/topics/linux/centos-linux-eol). Do not run it on exposed systems. The SSH key steps are the same on current distributions.
