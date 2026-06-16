# Linux Permissions, Users, Services, and Session Management

## Linux as a Multi-User Operating System

Linux inherits its security and process model from Unix, which was designed as a multi-user time-sharing system. Multiple users could simultaneously access the same machine, requiring the operating system to answer a fundamental question:

> Can this process perform this operation on this resource?

Most Linux security mechanisms are layers added to answer increasingly complex variants of that question.

---

# Linux Permission Model

## Basic Permissions

Every file exposes three fundamental permissions:

|Permission|Symbol|Meaning|
|---|---|---|
|Read|r|Read file contents|
|Write|w|Modify file contents|
|Execute|x|Execute file as a program|

Permissions are defined independently for:

|Category|Meaning|
|---|---|
|Owner|File owner|
|Group|Members of file's group|
|Others|Everyone else|

Example:

```text
-rwxr-x---
```

Meaning:

```text
Owner  : rwx
Group  : r-x
Others : ---
```

---

## Why Execute Exists

Read permission allows reading bytes from a file.

Execute permission allows the kernel to treat a file as a program.

Example:

```bash
chmod -x program
```

Even if the file remains readable, the kernel refuses to execute it.

The execute bit acts as an explicit authorization to launch code.

---

# Limitations of Basic Permissions

The owner/group/others model cannot express arbitrary user-specific rules.

Example requirement:

```text
john  -> read only
alice -> read/write
bob   -> no access
```

Traditional permissions only support:

```text
owner
group
others
```

and therefore cannot represent these rules directly.

---

# Access Control Lists (ACLs)

ACLs extend the permission model by attaching additional access rules to a file.

Example:

```bash
setfacl -m u:john:r file.txt
setfacl -m u:alice:rw file.txt
```

View ACLs:

```bash
getfacl file.txt
```

Example output:

```text
user::rw-
user:john:r--
user:alice:rw-
group::r--
other::---
```

ACLs solve the problem of granting exceptions without restructuring ownership or groups.

---

# Special Permission Bits

Linux provides three additional permission mechanisms.

## setuid

Allows an executable to run with the privileges of the file owner.

Example:

```text
-rwsr-xr-x
```

Common usage:

```bash
/usr/bin/passwd
```

Password hashes are stored in:

```text
/etc/shadow
```

which is writable only by root.

The setuid bit allows ordinary users to execute `passwd`, while the process temporarily runs with root privileges and updates the password database.

Process flow:

```text
User executes passwd
      ↓
Kernel elevates process to file owner's privileges
      ↓
Program performs privileged operation
      ↓
Process exits
```

Privileges do not persist after program termination.

---

## setgid

### On Executables

Runs the process using the file's group privileges.

### On Directories

Forces newly created files and directories to inherit the parent directory's group.

Useful for shared team directories:

```text
/project
```

where all created files should belong to a common group.

---

## Sticky Bit

Commonly used on:

```text
/tmp
```

Example:

```text
drwxrwxrwt
```

Without the sticky bit:

```text
Any user with write access to the directory
can delete any file inside it.
```

With the sticky bit:

```text
Only the file owner, directory owner,
or root may delete the file.
```

This enables shared writable directories while preventing users from removing each other's files.

---

# File Attributes

Filesystem attributes provide controls beyond permissions.

View attributes:

```bash
lsattr file.txt
```

Example:

```text
----i-------- file.txt
```

The `i` attribute means immutable.

Effects:

```text
Cannot modify
Cannot delete
Cannot rename
```

even for privileged users unless the attribute is removed.

Modify attributes:

```bash
chattr +i file.txt
chattr -i file.txt
```

Common attributes:

|Attribute|Meaning|
|---|---|
|i|Immutable|
|a|Append only|
|d|Exclude from backups|
|A|Do not update access time|

Attributes protect against accidental modification rather than ordinary access violations.

---

# Layers of Linux Access Control

A file may be governed simultaneously by:

```text
1. rwx permissions
2. Special bits (setuid/setgid/sticky)
3. ACLs
4. Filesystem attributes
5. Security frameworks (SELinux/AppArmor)
```

Each layer addresses limitations of the previous one.

---

# Users vs Processes

Linux fundamentally authorizes processes, not humans.

Every running process possesses:

```text
UID (user id)
GID (group id)
```

The kernel evaluates permissions against the process identity.

Examples:

```text
chrome
kitty
spotify
```

typically run as the logged-in user.

System services often run under dedicated accounts:

```text
postgres
nginx
mysql
nobody
```

These accounts may never be used for interactive login.

---

# Principle of Least Privilege

Services are commonly assigned dedicated users to reduce damage from bugs or compromises.

Example:

```text
postgres user
```

Needs access to:

```text
/var/lib/postgres
/run/postgresql
```

It does not need access to:

```text
/home/user
~/.ssh
Documents
```

Running the service under a dedicated account limits the resources it can access.

---

# systemd and Service Management

## PID 1

On most modern Linux systems:

```text
systemd
```

runs as process ID 1.

It is the root of the process tree and manages long-running services.

Verify:

```bash
ps -p 1 -o comm=
```

---

## What is a Service?

A service is a process that requires lifecycle management.

Typical requirements:

```text
Start during boot
Run without user interaction
Restart after crashes
Run under specific credentials
Manage logs
Handle dependencies
```

Examples:

```text
postgresql
nginx
docker
sshd
NetworkManager
sddm
```

---

## Service Unit Files

systemd uses unit files to define services.

Example:

```ini
[Service]
User=postgres
Group=postgres
ExecStart=/usr/bin/postgres -D /var/lib/postgres/data
Restart=on-failure
```

Key fields:

|Field|Purpose|
|---|---|
|User|User account to run as|
|Group|Group identity|
|ExecStart|Startup command|
|Restart|Restart policy|

---

## Starting vs Enabling

Start immediately:

```bash
systemctl start postgresql
```

Enable on boot:

```bash
systemctl enable postgresql
```

Both:

```bash
systemctl enable --now postgresql
```

Meaning:

```text
Start now
Start automatically on future boots
```

---

## How systemd Launches a Service

Conceptually:

```text
systemctl
      ↓
systemd
      ↓
Read service definition
      ↓
Create process
      ↓
Switch identity (if configured)
      ↓
Execute target binary
```

Example:

```text
systemd
└── postgres
    ├── checkpointer
    ├── walwriter
    └── autovacuum
```

---

# Why Not Everything Is a Service

Not all software benefits from systemd management.

## System Services

Provide infrastructure for the operating system.

Examples:

```text
postgres
nginx
docker
sshd
NetworkManager
```

Characteristics:

```text
Run in background
May start before login
Often survive user logout
Provide shared functionality
```

---

## Desktop Applications

Operate on behalf of a specific user.

Examples:

```text
chrome
kitty
spotify
obsidian
```

Characteristics:

```text
Launched on demand
Run under user account
Access user's files
Terminate with session
```

Running such applications under separate Linux accounts would complicate access to:

```text
Home directory
Configuration files
Clipboard
Audio session
Graphical session
Downloads
```

Therefore they usually run directly as the logged-in user.

---

# Display Managers

A display manager provides graphical login functionality.

Examples:

|Display Manager|Common Environment|
|---|---|
|SDDM|KDE, Hyprland|
|GDM|GNOME|
|LightDM|XFCE and lightweight desktops|

Responsibilities:

```text
Show login screen
Authenticate users
Create sessions
Launch desktop environments
```

---

# Authentication with PAM

Linux authentication is commonly delegated to PAM.

PAM:

```text
Pluggable Authentication Modules
```

Used by:

```text
login
sudo
ssh
sddm
gdm
```

Authentication flow:

```text
Application
      ↓
PAM
      ↓
Credential verification
      ↓
Authentication result
```

Password hashes are stored in:

```text
/etc/shadow
```

Authentication typically involves:

```text
Read stored hash
Hash supplied password
Compare hashes
```

The plaintext password is never stored.

---

# SDDM Architecture

SDDM is a graphical front-end for authentication and session creation.

Boot sequence:

```text
systemd
    ↓
sddm
    ↓
PAM authentication
    ↓
Session creation
    ↓
Desktop environment/window manager
```

SDDM usually runs as root because it must interact with authentication infrastructure.

After successful authentication:

```text
Create session
Switch identity to authenticated user
Launch desktop environment
```

Example:

```text
root (sddm)
    ↓
user (Hyprland)
        ├── kitty
        ├── chrome
        └── spotify
```

---

# Hyprland and Session Startup

Hyprland is typically not a systemd service.

Instead:

```text
systemd
    ↓
sddm
    ↓
Hyprland
```

SDDM launches Hyprland after successful authentication.

Session definitions are usually stored in:

```text
/usr/share/wayland-sessions/
```

Example:

```ini
[Desktop Entry]
Name=Hyprland
Exec=Hyprland
```

SDDM reads these definitions and executes the selected environment.

---

# Process Tree Model

A Linux system can be viewed as a hierarchy of processes.

Example:

```text
systemd (PID 1)
└── sddm
    └── Hyprland
        ├── waybar
        ├── kitty
        ├── chrome
        └── spotify
```

Every process has:

```text
Parent process
User identity
Permission set
Resource ownership
```

Understanding Linux largely reduces to understanding how processes are created, which user they run as, and what resources the kernel allows them to access.