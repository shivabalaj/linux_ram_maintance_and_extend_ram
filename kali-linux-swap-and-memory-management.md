# Kali Linux: Swap (Virtual Memory), Cache, and RAM Management

This guide covers checking memory, adding/removing a swap file, tuning swap behavior, clearing filesystem caches when you have a specific reason, and basic troubleshooting. Commands assume a normal Kali installation using `systemd` and a filesystem that supports Linux swap files.

> **Important:** Swap is disk space used as overflow for memory. It is much slower than physical RAM and does not make the computer equivalent to having more RAM. A full swap file can help avoid out-of-memory failures, but it will not make a memory-starved system fast. Avoid running “RAM cleaner” commands routinely.

Commands marked with `sudo` need administrator privileges. Replace example sizes and paths only after checking your disk space.

## 1. Inspect memory and storage first

```bash
free -h
swapon --show
cat /proc/meminfo | head -20
df -h /
lsblk -f
```

- `free -h` shows RAM and swap. Linux uses otherwise-idle RAM for cache; `available` is generally a better estimate of memory available to applications than `free`.
- `swapon --show` lists active swap devices/files.
- `df -h /` checks free space on the root filesystem, where the example swap file will live.
- `lsblk -f` shows filesystems. **Do not use the generic swap-file procedure below on Btrfs**; see the Btrfs note in the creation section.

To watch memory pressure and activity live:

```bash
vmstat 1
```

In `vmstat`, `si` and `so` are swap-in and swap-out rates. Press `Ctrl+C` to stop. A nonzero value now and then is not necessarily a problem; sustained swapping alongside sluggishness suggests memory pressure.

## 2. Add a swap file (ext4/XFS and other supported filesystems)

The example creates a 4 GiB file at `/swapfile`. Pick a size based on your workload and available disk space. Hibernation generally needs separate sizing considerations and is not configured by this guide.

### 2.1 Make sure the path is unused and space is available

```bash
sudo test ! -e /swapfile && echo 'Path is available' || echo 'STOP: /swapfile already exists; inspect it first'
df -h /
```

Do not overwrite or delete an existing `/swapfile` until you know what it is and whether it is active.

### 2.2 Create and enable the file

Preferred allocation method:

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

If `fallocate` reports an unsupported operation or `swapon` rejects the file, turn off/remove the newly created file only if it is not active, then use the slower zero-filled allocation method:

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=4096 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

For the `dd` method, `count=4096` creates about 4 GiB. Do **not** run both allocation methods on an existing file.

Verify that it is active:

```bash
swapon --show
free -h
```

### Btrfs note

Do not use `fallocate` or the generic commands above on Btrfs. Btrfs swap files have special requirements and support depends on kernel and `btrfs-progs` versions. Check `btrfs filesystem mkswapfile --help`; on a supported system, the supported flow is generally:

```bash
sudo btrfs filesystem mkswapfile --size 4G /swapfile
sudo swapon /swapfile
```

If that subcommand is unavailable or reports an error, do not force a generic swap file onto Btrfs. Use a properly configured swap partition or consult the documentation for your installed Btrfs/kernel version.

## 3. Enable the swap file at boot

`swapon /swapfile` only enables it for the current boot. Add one entry to `/etc/fstab` so it is enabled on future boots:

```bash
grep -nE '^[[:space:]]*/swapfile[[:space:]]' /etc/fstab
```

If that prints nothing, append the entry:

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

If an entry already exists, **do not add a duplicate**. Validate the file and activate configured swap:

```bash
sudo findmnt --verify --verbose
sudo swapon --all
swapon --show
```

If validation reports an error, correct the `/etc/fstab` entry before rebooting. You can edit it with `sudoedit /etc/fstab`.

## 4. Change swap preference (swappiness)

`vm.swappiness` is a kernel preference, not a percentage of RAM to swap and not a guarantee that swapping will or will not occur. The default is commonly 60. A lower value can make the kernel less eager to swap anonymous memory, but a value that is too low can contribute to memory pressure.

Check the current value and set a temporary value (example: 10):

```bash
sysctl vm.swappiness
sudo sysctl vm.swappiness=10
```

To persist the setting, create a dedicated sysctl file:

```bash
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-local-swappiness.conf
sudo sysctl --system
```

To revert the custom setting, remove that file and reload sysctl configuration:

```bash
sudo rm /etc/sysctl.d/99-local-swappiness.conf
sudo sysctl --system
```

## 5. Turn off and remove a swap file

First inspect active swap and memory usage:

```bash
swapon --show
free -h
```

If RAM cannot hold the data currently in swap, `swapoff` can fail or create severe pressure. Close memory-heavy applications or add/enable another suitable swap area first. Do not blindly run `swapoff -a` on a low-memory system.

Disable just this file:

```bash
sudo swapoff /swapfile
swapon --show
```

Then remove its boot-time entry. Edit the file and delete only the line for `/swapfile`:

```bash
sudoedit /etc/fstab
```

After saving, check the fstab syntax and remove the now-inactive file:

```bash
sudo findmnt --verify --verbose
sudo rm /swapfile
```

Confirm the result:

```bash
swapon --show
free -h
```

If `swapoff` failed, stop here: do not remove the file while it is active. Check with `swapon --show` and resolve memory pressure first.

## 6. Clear filesystem buffers and caches (only when needed)

Linux keeps recently used file data and filesystem metadata in RAM to speed up access. This memory is usually reclaimable automatically. Clearing it does **not** free memory used by applications, and the next access to those files will be slower.

If you specifically need to drop clean caches for a controlled benchmark or troubleshooting, flush pending writes and then drop page cache, dentries, and inode caches:

```bash
sudo sh -c 'sync; echo 3 > /proc/sys/vm/drop_caches'
```

Values are `1` for page cache, `2` for dentries and inodes, and `3` for both. This is temporary, and caches will build up again. **Do not schedule this as routine maintenance or use it as a substitute for diagnosing memory use.**

Check before and after with:

```bash
free -h
grep -E '^(MemAvailable|Cached|Buffers|SReclaimable):' /proc/meminfo
```

## 7. Find processes using memory

```bash
ps -eo pid,comm,%mem,rss --sort=-rss | head -20
top
```

`rss` is resident memory in KiB. In `top`, press `M` to sort by memory and `q` to quit. Review what a process does before stopping it. To request a normal termination, replace `PID` with the process ID you identified:

```bash
kill PID
```

Use `kill -9 PID` only as a last resort because it prevents cleanup and can lose unsaved work. Do not kill system processes just because they appear near the top.

## 8. Optional: zram compressed swap in RAM

zram creates a compressed block device in RAM, often useful on low-memory machines. It trades some CPU time for more effective memory capacity; it is **not** extra physical RAM and is different from a disk-backed swap file. Package and service names/configuration can vary by Kali release.

Check whether zram is already configured before installing anything:

```bash
swapon --show
systemctl list-unit-files '*zram*'
```

If you choose to try the Debian/Kali `zram-tools` package and it is available for your release:

```bash
sudo apt update
sudo apt install zram-tools
```

Inspect the installed package's service and configuration before enabling it:

```bash
dpkg -L zram-tools | less
systemctl list-unit-files '*zram*'
```

Use the service/configuration documented by the installed version; do not enable multiple zram managers at once. After configuration, verify with `swapon --show` and `zramctl`.

## 9. Quick troubleshooting

- **`swapon: ... insecure permissions`** — ensure a swap file is restricted: `sudo chmod 600 /swapfile`.
- **`swapon: ... invalid argument` or “has holes”** — the filesystem or allocation method may not support that file as swap. Check filesystem type (`findmnt -no FSTYPE /`) and use the filesystem-specific instructions; Btrfs is special.
- **`swapon: ... Device or resource busy`** — it may already be enabled. Check `swapon --show` before retrying.
- **No swap after reboot** — check for exactly one valid `/swapfile none swap sw 0 0` entry with `sudoedit /etc/fstab`, then run `sudo findmnt --verify --verbose`.
- **`swapoff` cannot complete** — free memory by closing applications or provide another active swap area; do not delete the active swap file.
- **System still slow** — inspect `free -h`, `vmstat 1`, and the largest processes. Sustained swap I/O may require reducing workload or adding physical RAM; dropping caches is not a durable fix.

## 10. Useful command summary

```bash
free -h                 # RAM and swap overview
swapon --show           # Active swap areas
vmstat 1                # Memory and swap activity each second
zramctl                 # zram status, if available
df -h /                 # Root filesystem free space
```

