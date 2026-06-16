# Hard Links and Symbolic Links in Linux

## Files, Filenames, and Inodes

In Unix-like filesystems, a filename is not the file itself.

A directory stores mappings from names to inode numbers:

```text
Directory Entry
┌────────────┬─────────┐
│ report.txt │ inode 42│
└────────────┴─────────┘
```

The inode represents the filesystem object and contains metadata such as:

- Owner and group
    
- Permissions
    
- Timestamps
    
- File size
    
- References to data blocks
    

Conceptually:

```text
Filename ──► Inode ──► Data Blocks
```

Multiple directory entries may reference the same inode.

---

# Hard Links

A hard link is an additional directory entry pointing directly to the same inode.

```bash
ln file.txt hard.txt
```

Filesystem structure:

```text
file.txt ──┐
           ├── inode 42 ──► data
hard.txt ──┘
```

Both names reference the same inode and therefore the same file object.

Properties:

- Same inode number.
    
- Same permissions, ownership, timestamps, and data.
    
- Changes through either name affect the same file.
    
- No notion of an "original" file once the hard link exists.
    

Example:

```bash
echo "hello" > file.txt
ln file.txt hard.txt

echo "world" >> hard.txt
```

Both names now expose:

```text
hello
world
```

because both resolve to the same inode.

---

## Link Count

Each inode maintains a link count representing how many directory entries reference it.

Example:

```bash
ls -li
```

```text
12345 file.txt
12345 hard.txt
```

The identical inode number indicates both names reference the same inode.

The inode remains allocated while:

```text
link_count > 0
```

Deletion removes only a directory entry:

```bash
rm file.txt
```

Result:

```text
hard.txt ──► inode 42
```

The file continues to exist because the inode still has a reference.

Actual inode removal occurs only when:

```text
link_count == 0
AND
no process has the inode open
```

---

# Symbolic Links

A symbolic link (symlink) is a separate filesystem object that stores a pathname.

```bash
ln -s file.txt sym.txt
```

Structure:

```text
file.txt ──► inode 42 ──► data

sym.txt ──► inode 77
              │
              └── "file.txt"
```

The symlink has its own inode.

Its contents are simply a path string:

```text
file.txt
```

When a process opens the symlink:

1. The kernel reads the symlink inode.
    
2. Retrieves the stored path.
    
3. Resolves that path.
    
4. Opens the resulting target.
    

Conceptually:

```text
sym.txt ──► "file.txt" ──► inode 42 ──► data
```

Unlike hard links, the symlink does not reference the target inode directly.

---

# Behavior During Deletion

## Hard Link

Initial state:

```text
file.txt ──┐
           ├── inode 42
hard.txt ──┘
```

After:

```bash
rm file.txt
```

```text
hard.txt ──► inode 42
```

The file remains accessible.

---

## Symbolic Link

Initial state:

```text
sym.txt ──► "file.txt"
```

After:

```bash
rm file.txt
```

```text
sym.txt ──► "file.txt"
```

The stored path no longer resolves.

Accessing the symlink fails:

```text
No such file or directory
```

This is known as a **dangling symlink**.

---

# Cross-Filesystem Behavior

Hard links reference inode numbers directly.

Inodes are local to a filesystem.

Example:

```text
Filesystem A
  inode 42

Filesystem B
  inode 42
```

These inode numbers are unrelated.

Therefore hard links cannot cross filesystem boundaries:

```bash
ln /mnt/fs1/file /mnt/fs2/link
```

fails.

---

Symlinks store only a pathname:

```text
"/mnt/fs1/file"
```

Since no inode reference is stored, symlinks may cross filesystems freely:

```bash
ln -s /mnt/fs1/file /mnt/fs2/link
```

works.

---

# Directory Hard Links

Most filesystems restrict creation of hard links to directories.

Allowing arbitrary directory hard links would transform the filesystem hierarchy from a tree into a graph.

Example:

```text
dirA
└── dirB

alias ──► dirA
```

Potential consequences:

- Cyclic directory structures
    
- Infinite traversal loops
    
- Complexity in recursive operations
    

Affected utilities include:

```bash
find
du
rm -r
backup tools
filesystem checkers
```

For this reason, user-created hard links to directories are generally prohibited.

---

# Resolution Model

## Hard Link Resolution

```text
Directory Entry
      │
      ▼
    Inode
      │
      ▼
     Data
```

A hard link is simply another directory entry referencing the same inode.

---

## Symbolic Link Resolution

```text
Directory Entry
      │
      ▼
 Symlink Inode
      │
      ▼
 Stored Path
      │
      ▼
 Target Inode
      │
      ▼
     Data
```

An additional pathname lookup occurs during resolution.

---

# Practical Characteristics

|Property|Hard Link|Symbolic Link|
|---|---|---|
|References inode directly|Yes|No|
|References pathname|No|Yes|
|Has separate inode|No|Yes|
|Survives deletion of target name|Yes|No|
|Can cross filesystems|No|Yes|
|Can target directories|Generally restricted|Yes|
|Shares metadata with target|Yes|No|
|Same inode number as target|Yes|No|
|Can become dangling|No|Yes|

---

# Mental Model

A hard link is another name for the same filesystem object:

```text
nameA ──┐
         ├── inode ──► data
nameB ──┘
```

A symbolic link is a filesystem object containing a reference path:

```text
shortcut ──► "nameA"
                 │
                 ▼
               inode
                 │
                 ▼
                data
```

The essential distinction is that a hard link references the target inode directly, while a symbolic link references the target by pathname and requires a subsequent filesystem lookup.