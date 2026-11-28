# Disk quotas per user on Ubuntu Server

Author: Muhammad Maqsosa

Limit how much disk space and how many files each user (or group) can use on a filesystem, with a soft limit, a hard limit and a grace period.

Status: written from the official documentation, not yet reproduced step by step in a lab. See Verification.

## Steps
1. Install tools (and the kernel module package if the `quota` module is missing):
   ```bash
   sudo apt install quota
   ```
   On some minimal or cloud kernels you also need `sudo apt install linux-modules-extra-$(uname -r)`.
2. Mount the filesystem with quota options. In `/etc/fstab`, add `usrquota,grpquota` to the options of the target mount (example `/home`):
   ```
   UUID=xxxx-xxxx  /home  ext4  defaults,usrquota,grpquota  0  2
   ```
   Then: `sudo mount -o remount /home`
3. Create and enable quota files:
   ```bash
   sudo quotacheck -cugm /home
   sudo quotaon -v /home
   ```
   (Newer kernels with ext4 can also use the internal `quota` feature: `tune2fs -O quota`, with the filesystem unmounted. Not covered here.)
4. Set limits for user `alice`: soft 5 GiB, hard 6 GiB, no inode limit:
   ```bash
   sudo setquota -u alice 5G 6G 0 0 /home
   ```
   Block limits default to KiB, suffixes K, M, G, T are accepted (setquota man page). Setting a value to `0` disables that limit.
5. Set the grace period (seconds): 7 days for blocks and inodes:
   ```bash
   sudo setquota -t -u 604800 604800 /home
   ```
6. Copy the same limits to another user: `sudo setquota -u -p alice bob /home`.

## Verification
```bash
sudo repquota -s /home      # report for all users
sudo quota -s -u alice      # one user
```
As `alice`, fill the limit (`fallocate -l 7G ~/big`) and confirm the write stops at the hard limit with "Disk quota exceeded". Over the soft limit, the report shows a grace countdown.

Lab run: pending (add date and result here after running it).

## Troubleshooting
| Symptom | Fix |
|---|---|
| `quotaon: cannot find ... quota` | Missing mount options or `quotacheck` not run. |
| `quotacheck` complains about a mounted fs | Use `-m`, or remount read-only first. |
| Quota is ignored | The user's files are on another mount point than the one you configured. |
| XFS | Uses different mount options and `xfs_quota`, not this guide. |

## Sources
- `setquota(8)`: https://manpages.ubuntu.com/manpages/noble/man8/setquota.8.html
- `quota(1)`: https://manpages.ubuntu.com/manpages/noble/man1/quota.1.html
