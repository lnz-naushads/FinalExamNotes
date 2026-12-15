╔══════════════════════════════════════════════════════════════════════╗
║  LINUX ACL CHEAT SHEET                                               ║
║  mylinux.work                                                        ║
╚══════════════════════════════════════════════════════════════════════╝

## Overview

POSIX access ACLs extend owner/group/other permissions with entries for additional users and groups. They do not replace ownership, mode bits, SELinux/AppArmor, mount policy, or application authorization.

| Entry | Meaning |
|-------|---------|
| `user::rwx` | File owner's permissions |
| `user:alice:r-x` | Named user entry |
| `group::r-x` | Owning group's entry |
| `group:developers:rwx` | Named group entry |
| `mask::r-x` | Maximum effective rights for named users, named groups, and owning group |
| `other::---` | Everyone else |
| `default:*` | ACL inherited by new children of a directory |


---

## Prerequisites and Filesystem Support

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install -y acl

# RHEL/Fedora
sudo dnf install -y acl

# confirm tools
getfacl --version
setfacl --version
```

ACL support depends on the filesystem and mount. ext4, XFS, and Btrfs normally support POSIX ACLs; tmpfs supports them when configured by the kernel. Verify the actual target mount rather than assuming.

```bash
findmnt -T /srv/app -o TARGET,SOURCE,FSTYPE,OPTIONS
touch /srv/app/.acl-test
setfacl -m u:"$(id -un)":rw /srv/app/.acl-test
getfacl /srv/app/.acl-test
rm -f /srv/app/.acl-test
```

An `acl` mount option may be required on older filesystems/configurations. A `noacl` option disables ACLs. Remount only during an approved change window.

---

## Reading ACLs with getfacl

```bash
getfacl /srv/app/config.yml             # full ACL and header
getfacl -c /srv/app/config.yml          # omit comments/header
getfacl -e /srv/app/config.yml          # always show effective rights
getfacl -t /srv/app/config.yml          # tabular output
getfacl -p /srv/app/config.yml          # absolute path; useful for backup
getfacl -R /srv/app                     # recursive; can cross mounts
getfacl -R -P /srv/app                  # do not follow symlinks (default, explicit)
```

`ls -l` shows `+` after mode bits when an extended ACL exists. Use `getfacl`; `ls` does not show individual entries.

```text
-rw-r-x---+ 1 root app 1234 Jul 19 10:00 config.yml
```

---

## Setting Access ACLs

Use user/group names for readability and stable numeric IDs when identities differ between systems.

```bash
# add or replace one entry
sudo setfacl -m u:alice:r-- /srv/app/config.yml
sudo setfacl -m g:developers:rw- /srv/app/config.yml

# multiple entries in one operation
sudo setfacl -m u:alice:rw-,u:bob:r--,g:auditors:r-- /srv/app/report.csv

# numeric user and group IDs
sudo setfacl -m u:1050:r--,g:2050:r-x /srv/app/report.csv

# copy one object's access ACL to another
getfacl -c /srv/app/source | sudo setfacl --set-file=- /srv/app/destination
```

`setfacl -m` modifies listed entries and retains the rest. `--set`/`--set-file` replace the ACL; inspect input first.

### ACL Input File

```text
user::rw-
user:alice:r--
group::r--
group:auditors:r--
mask::r--
other::---
```

```bash
sudo setfacl --set-file=/root/report.acl /srv/app/report.csv
```

---

## Masks and Effective Permissions

The mask limits `group::`, every named user, and every named group. It does **not** limit the owner or `other::`. Effective rights are the entry permissions intersected with the mask.

```text
user:alice:rwx                 #effective:r-x
mask::r-x
```

By default, `setfacl` recalculates the mask after changes. Control this deliberately:

```bash
# set entry and explicit maximum effective rights
sudo setfacl -m u:alice:rwx,m::r-x /srv/app/tool

# preserve the existing mask; new rights may be masked
sudo setfacl -n -m u:alice:rwx /srv/app/tool

# recalculate mask from owning-group and named entries
sudo setfacl --mask -m u:alice:rwx /srv/app/tool
getfacl -e /srv/app/tool
```

The group mode bits displayed by `ls -l` represent the ACL mask when an extended ACL exists, not necessarily `group::`. Some `chmod` operations change that mask; inspect ACLs after mode changes or deployments.

---

## Default and Inherited ACLs

Only directories have default ACLs. New children inherit them; existing children are unchanged. A default ACL must contain owner, group, mask, and other base entries (missing entries may be derived automatically).

```bash
# collaborative tree: owner and developers get rwX; no access for others
sudo setfacl -m u::rwx,g::r-x,g:developers:rwx,m::rwx,o::--- /srv/projects
sudo setfacl -m d:u::rwx,d:g::r-x,d:g:developers:rwx,d:m::rwx,d:o::--- /srv/projects

# inspect access and default ACLs
getfacl /srv/projects

# copy a directory's default ACL to another directory
getfacl -d -c /srv/projects | sudo setfacl -d --set-file=- /srv/archive
```

When a default ACL exists, inherited permissions are limited by the mode requested by the creating application; default-ACL inheritance replaces the usual `umask` filtering. Test with the real service account and application.

---

## Recursive Changes Safely

Prefer `find -xdev` to avoid crossing into mounted filesystems. Use `-type d` and `-type f` separately because directories require search (`x`) permission. Quote paths and use `{} +`; do not parse `find` output with a shell loop.

```bash
# preview the exact scope first
sudo find /srv/projects -xdev -type d -print
sudo find /srv/projects -xdev -type f -print

# grant developers traversal/write on directories and read/write on files
sudo find /srv/projects -xdev -type d -exec setfacl -m g:developers:rwx,m::rwx {} +
sudo find /srv/projects -xdev -type f -exec setfacl -m g:developers:rw-,m::rw- {} +

# add defaults to every directory so future children inherit
sudo find /srv/projects -xdev -type d -exec setfacl -m d:g:developers:rwx,d:m::rwx {} +

# limit by subtree, owner, or name before applying
sudo find /srv/projects/releases -xdev -type f -user deploy -name '*.log' -print
```

Avoid `setfacl -R` when a tree may contain mount points or when files and directories need different permissions. `setfacl -R -P` does not follow symlinks, but it still descends into mounted directories.

---

## Removal and Reset

```bash
# remove one named entry
sudo setfacl -x u:alice /srv/app/config.yml
sudo setfacl -x g:auditors /srv/app/config.yml

# remove every named access entry and mask; retain base mode ACL
sudo setfacl -b /srv/app/config.yml

# remove only a directory's default ACL
sudo setfacl -k /srv/projects

# recursively remove extended access ACLs and defaults, staying on one filesystem
sudo find /srv/projects -xdev -exec setfacl -b -k {} +
```

Back up first. `-b` is destructive and does not restore a previous ACL. After removing an extended ACL, normal mode bits remain.

---

## Backup and Restore

Run backup and restore as root to capture all paths. GNU `getfacl -R` output includes owner, group, flags, access ACLs, and defaults; `setfacl --restore` consumes that format.

```bash
# remain in a stable parent so stored paths are relative
sudo sh -c 'umask 077; cd /srv && getfacl -R -P -p projects > /root/projects-acl-20260719.txt'

# inspect and protect the backup
sudo less /root/projects-acl-20260719.txt

# restore to the same paths; review errors, ownership IDs, and scope first
cd /srv
sudo setfacl --test --restore=/root/projects-acl-20260719.txt
sudo setfacl --restore=/root/projects-acl-20260719.txt
```

`--restore` also attempts to restore owner/group and special mode bits from comments when run as root. It does not recreate missing files. Backups with absolute paths restore to absolute paths; do not edit path headers casually.

---

## Copy, Archive, and Sync Preservation

| Tool | ACL-preserving form | Notes |
|------|---------------------|-------|
| `cp` | `cp -a SOURCE DEST` | Archive mode preserves ACLs where supported |
| `mv` | `mv SOURCE DEST` | Same-filesystem rename retains inode ACL; cross-filesystem move depends on copy support |
| GNU `tar` | `tar --acls --xattrs -cpf archive.tar TREE` | Use `--acls --xattrs` on create **and** extract |
| `rsync` | `rsync -aA --numeric-ids SOURCE/ DEST/` | `-A` preserves ACLs; `-a` alone does not |

```bash
sudo cp -a /srv/projects /backup/

sudo tar --acls --xattrs -cpf /backup/projects.tar -C /srv projects
sudo tar --acls --xattrs -xpf /backup/projects.tar -C /restore

# dry-run before syncing; destination filesystem must support compatible ACLs
sudo rsync -aAni --numeric-ids /srv/projects/ /backup/projects/
sudo rsync -aA --numeric-ids /srv/projects/ /backup/projects/
```

Verify a representative sample with `getfacl`. Cross-platform archives and filesystems may not represent Linux POSIX ACLs.

---

## NFS, CIFS, and Containers

- **NFS:** NFSv3 POSIX ACL behavior depends on server export/filesystem support. NFSv4 uses a richer NFSv4 ACL model; `nfs4_getfacl`/`nfs4_setfacl` may be required. Client-side POSIX ACL output can be translated or incomplete. Apply authoritative ACLs on the server and test from the client.
- **CIFS/SMB:** `getfacl` may show mount-synthesized permissions. Server ACLs, `cifsacl`, `modefromsid`, `uid`/`gid`, and `file_mode`/`dir_mode` affect behavior. Manage Windows/Samba ACLs with server-native tools when fidelity matters.
- **Containers:** IDs are numeric on disk. User namespaces/rootless containers remap IDs; a host ACL for UID 1000 may not grant container UID 1000. Check `/proc/PID/uid_map` and `/proc/PID/gid_map`. Bind mounts retain host ACLs, but container capabilities and SELinux labels can still deny access.
- **Overlay filesystems/volumes:** ACL and xattr support depends on the storage driver and backing filesystem. Validate on the final volume, not the image layer.

---

## Troubleshooting

| Symptom | Check / action |
|---------|----------------|
| `Operation not supported` | `findmnt -T PATH -o FSTYPE,OPTIONS`; check `noacl`, remote protocol, and backing filesystem |
| Entry says `#effective:---` | Increase `mask::` deliberately, then recheck with `getfacl -e` |
| Named user still denied | Confirm identity with `id USER`; verify parent-directory `x`, mask, mount flags, SELinux/AppArmor, and service sandboxing |
| New files do not inherit | Default ACL belongs on the parent directory; verify application creation mode and actual write path |
| ACL disappeared after deploy | Copy/deployment tool omitted ACL preservation or replaced the inode; use `cp -a`, tar `--acls`, or rsync `-A` |
| Names show as numeric IDs | NSS cannot resolve IDs; compare `getent passwd ID` / `getent group ID` and preserve numeric IDs during transfer |
| Root cannot access remote file | NFS root squashing or server-side policy applies; diagnose on the server |
| Access differs in container | Compare mapped IDs and SELinux labels; inspect the host path's ACL |

```bash
namei -l /srv/projects/team/file       # permissions on every path component
id alice
getent group developers
getfacl -e /srv/projects/team/file
findmnt -T /srv/projects/team/file
ls -Zd /srv/projects/team/file         # SELinux context, where available
sudo -u alice test -r /srv/projects/team/file && echo readable || echo denied
```

---

## Practical Recipes

### Read-only Auditor

```bash
# file plus traversal of its parent path (adjust each restricted parent)
sudo setfacl -m u:auditor:r-- /srv/app/reports/q2.csv
sudo setfacl -m u:auditor:--x /srv /srv/app /srv/app/reports
```

### Shared Project Directory

```bash
sudo install -d -o root -g developers -m 2770 /srv/projects/app
sudo setfacl -m g:developers:rwx,m::rwx,o::--- /srv/projects/app
sudo setfacl -m d:u::rwx,d:g::rwx,d:g:developers:rwx,d:m::rwx,d:o::--- /srv/projects/app
getfacl /srv/projects/app
```

The setgid bit keeps the owning group consistent; the default ACL controls inherited access.

### Service Account Upload/Read Split

```bash
# uploader can create/traverse; processor can consume existing and future content
sudo setfacl -m u:uploader:rwx,u:processor:r-x,m::rwx /srv/dropbox
sudo setfacl -m d:u:uploader:rwx,d:u:processor:r-x,d:m::rwx /srv/dropbox
```

Directory write allows deletion/rename regardless of file ACL. Use separate directories or an application workflow when uploaders must not remove entries.

### Time-boxed Access with Rollback

```bash
sudo sh -c 'umask 077; getfacl -p /srv/app/report.csv > /root/report.csv.acl.before'
sudo setfacl -m u:contractor:r-- /srv/app/report.csv
# later: restore exactly the captured ACL
sudo setfacl --set-file=/root/report.csv.acl.before /srv/app/report.csv
```

## Download

────────────────────────────────────────────────────────────────────────

────────────────────────────────────────────────────────────────────
Source: https://mylinux.work/cheat-sheets/acl-cheat-sheet/
License: Free to use and share
────────────────────────────────────────────────────────────────────
