A useful way to think about the root filesystem (`/`) is:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── srv
├── sys
├── tmp
├── usr
└── var
```

Modern Linux follows the **Filesystem Hierarchy Standard (FHS)**, though distributions may vary slightly.

---

# 1. `/bin`

Essential user commands.

Examples:

```text
/bin/ls
/bin/cp
/bin/mv
```

On modern systems:

```text
/bin -> /usr/bin
```

So it is usually just a symlink.

---

# 2. `/boot`

Files needed to boot Linux.

Examples:

```text
/boot/vmlinuz-linux
/boot/initramfs-linux.img
/boot/grub/
```

Contains:

- Kernel image
    
- Initramfs
    
- Bootloader files
    

Without `/boot`, Linux cannot start.

---

# 3. `/dev`

Special device files.

Everything is treated as a file.

Examples:

```text
/dev/sda
/dev/nvme0n1
/dev/null
/dev/random
/dev/tty
```

Examples:

```bash
echo hello > /dev/null
```

throws away output.

```bash
cat /dev/random
```

reads random bytes.

These are not normal files; the kernel creates them dynamically.

---

# 4. `/etc`

System configuration.

Examples:

```text
/etc/passwd
/etc/shadow
/etc/hosts
/etc/fstab
/etc/ssh/
```

If you are configuring Linux, you are often editing files in `/etc`.

Think:

```text
/etc = configuration
```

---

# 5. `/home`

User data.

Example:

```text
/home/arpan
/home/john
/home/alice
```

Contains:

```text
Documents
Downloads
Pictures
.config
```

This is where your personal files live.

---

# 6. `/lib`

Shared libraries.

Examples:

```text
libc.so
libm.so
libstdc++.so
```

When a program runs:

```bash
ls
```

it loads libraries from here.

Modern systems often have:

```text
/lib -> /usr/lib
```

---

# 7. `/media`

Automatic mount point for removable devices.

Examples:

```text
/media/usb
/media/cdrom
```

Plug in a USB drive and desktop environments often mount it here.

---

# 8. `/mnt`

Temporary mount location.

Example:

```bash
sudo mount /dev/sdb1 /mnt
```

Traditionally used by admins.

---

# 9. `/opt`

Optional third-party software.

Examples:

```text
/opt/google
/opt/android-studio
```

Used by software that wants its own isolated directory.

---

# 10. `/proc`

Virtual filesystem exposing kernel information.

Generated entirely by the kernel.

Examples:

```text
/proc/cpuinfo
/proc/meminfo
/proc/uptime
```

Try:

```bash
cat /proc/cpuinfo
```

or

```bash
cat /proc/meminfo
```

No actual files exist on disk.

The kernel generates them on demand.

---

# 11. `/root`

Home directory of the root user.

Compare:

```text
/home/arpan
/root
```

Root's files go here.

Not the same as `/`.

---

# 12. `/run`

Runtime state.

Examples:

```text
/run/systemd/
/run/user/
/run/lock/
```

Stores temporary information needed while the system is running.

Usually backed by RAM.

Cleared on reboot.

---

# 13. `/srv`

Server data.

Examples:

```text
/srv/www
/srv/ftp
```

Used by services serving data.

Not heavily used on many desktops.

---

# 14. `/sys`

Another virtual filesystem.

Exposes hardware and kernel internals.

Examples:

```text
/sys/class/
/sys/block/
/sys/devices/
```

You can inspect hardware directly:

```bash
ls /sys/class/net
```

Network interfaces appear there.

---

# 15. `/tmp`

Temporary files.

Anyone can write here.

Examples:

```text
/tmp/build.log
/tmp/cache.tmp
```

Usually cleared periodically or on reboot.

---

# 16. `/usr`

The largest directory.

Contains most installed software.

```text
/usr/bin
/usr/lib
/usr/share
```

Examples:

```text
/usr/bin/git
/usr/bin/python
/usr/bin/java
```

Think:

```text
/usr = operating system software
```

Most packages install files here.

---

## Important `/usr` subdirectories

### `/usr/bin`

Programs.

```text
git
java
python
node
vim
```

### `/usr/lib`

Libraries.

```text
libssl.so
libcrypto.so
```

### `/usr/share`

Architecture-independent data.

Examples:

```text
icons
man pages
themes
fonts
```

---

# 17. `/var`

Variable data.

Files that change frequently.

Examples:

```text
/var/log
/var/cache
/var/tmp
/var/spool
```

---

## Important `/var` subdirectories

### `/var/log`

Logs.

```text
/var/log/pacman.log
/var/log/syslog
```

Useful for debugging.

---

### `/var/cache`

Caches.

```text
/var/cache/pacman/pkg
```

Downloaded packages often live here.

---

### `/var/tmp`

Temporary files that survive reboot.

Compare:

```text
/tmp      -> often cleared
/var/tmp  -> kept longer
```

---

# Mental Model

The directories you'll use most as a developer are:

|Directory|Purpose|
|---|---|
|`/home`|Your files|
|`/etc`|Configuration|
|`/usr/bin`|Programs|
|`/usr/lib`|Libraries|
|`/var/log`|Logs|
|`/tmp`|Temporary files|
|`/proc`|Process/kernel info|
|`/sys`|Hardware/kernel interfaces|
|`/dev`|Devices|

A good rule of thumb:

```text
/home  -> your stuff
/etc   -> configuration
/usr   -> installed software
/var   -> changing data
/dev   -> devices
/proc  -> process/kernel information
/sys   -> hardware/kernel controls
```