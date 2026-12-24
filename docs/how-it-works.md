---
title: How it works
category: design
status: active
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-19
updated: 2026-12-19
tags: [encryption, partitions, boot, security, desktop-31]
related: [docs/improvements.md, docs/how-i-did-it.md, proposals/README.md, docs/tpm-explained.md]
depends_on: []
reading_time: 7 min
---

# How it works

## Purpose

Explain the core idea of Desktop 31: why full-disk encryption makes Omarchy wait at the password box, how I split the disk so the system can start while you type, what is still encrypted, and how safe that is.

## Table of Contents

- [The problem: one password in front of everything](#the-problem-one-password-in-front-of-everything)
- [The split](#the-split)
- [What stays encrypted](#what-stays-encrypted)
- [A boot, step by step](#a-boot-step-by-step)
- [How safe is it?](#how-safe-is-it)
- [What changes for the user](#what-changes-for-the-user)
- [Results](#results)
- [FAQ](#faq)
- [Related Documents](#related-documents)

---

## The problem: one password in front of everything

Omarchy encrypts the whole system partition with LUKS2. Only the small EFI partition, with the boot loader and the boot image, is readable before you type the password. So the boot has to stop there:

1. The firmware, the boot loader and the boot image run, and the boot image shows the splash and the password box.
2. **Everything else waits.** systemd, the drivers it loads, the network, audio and the login manager are all on the encrypted partition, so not one of them can start.
3. You type the password. The disk key is derived from it on purpose slowly (argon2id, 1 GiB of memory, about 2 s), so guessing is expensive for a thief.
4. Only now does the real system start, from zero: system services, then the login, Hyprland, the shell and the desktop.

![Animation, shown 4× faster: firmware 6.5 s, boot loader 4.7 s, boot image and splash 8.2 s, then the password box. System services, the login, Hyprland, the shell and the desktop all wait until the password is typed and the disk unlocked. Full desktop at 35.3 s.](../images/boot-stock.gif)

On my laptop, **11.4 s of work happened after the unlock** that had nothing to do with your data.

## The split

Most of what's on the encrypted partition isn't secret at all: it's the programs, drivers and default settings that every Omarchy user downloads from the same packages. Only a small part is personal.

So Desktop 31 splits the disk:

| Partition | Omarchy as installed | Desktop 31 |
|---|---|---|
| EFI | Boot loader and boot image (not encrypted) | The same |
| System | Inside the encrypted partition | **Its own partition, not encrypted** (btrfs) |
| Your data | Inside the encrypted partition | **Its own encrypted partition** (LUKS2, same password cost) |

The system partition holds empty folders where your data belongs. After the unlock, the folders from the encrypted partition are mounted on top of them, so every program finds your files at the usual paths.

## What stays encrypted

![Encrypted: your home folder, system logs, login password hashes, Wi-Fi passwords and network state, Bluetooth pairings, containers and Docker, crash dumps and temp files, login records and the file-name index. Not encrypted: Omarchy's programs, drivers and default settings.](../images/what-is-encrypted.svg)

Everything stock Omarchy keeps on its encrypted partition that is personal or secret:

| Path | What's there |
|---|---|
| `/home` | Your files, settings, browser profile, SSH and GPG keys |
| `/root` | The administrator's home |
| `/var/log` | System logs. They stay in memory until the unlock, then move to the encrypted partition |
| `/run/userdb` | Your login password hash. The system partition only has a locked placeholder |
| `/etc/NetworkManager/system-connections`, `/var/lib/NetworkManager` | Wi-Fi passwords and network state |
| `/var/lib/bluetooth` | Bluetooth pairings and their keys |
| `/var/lib/containers`, `/var/lib/docker` | Containers and their data |
| `/var/lib/systemd/coredump` | Crash dumps (they can contain memory contents) |
| `/var/tmp`, `/var/spool` | Temporary files and print queues |
| `/var/lib/lastlog`, `/var/lib/plocate`, `/var/lib/upower` | Login records, the file-name index, battery history |

## A boot, step by step

```mermaid
sequenceDiagram
    autonumber
    participant F as Firmware and boot loader
    participant B as Boot image
    participant S as System (not encrypted)
    participant P as Password box
    actor U as You
    participant D as Your data (encrypted)
    participant L as Login, Hyprland, shell
    F->>B: 7.5 s after the power button
    B->>S: hands over at 9.4 s, nothing to unlock
    S->>P: splash and password box at 10.1 s
    par While you type
        S->>S: system services start (network, audio, login manager)
        S->>S: warm-up reads the files the login will need
    and
        U->>P: type the password, press Enter
    end
    P->>D: unlock (argon2id, same cost as stock)
    D->>S: home, logs, password hash and the rest are mounted
    S->>L: login starts 0.25 s after the unlock
    L->>U: wallpaper, bar and dock at 19.7 s
```

![Animation, shown 4× faster: firmware 6.7 s, boot loader 0.8 s, boot image 1.9 s, then the password box at 10.1 s, with system services and warm-up running while you type. After the unlock: login to shell 1.7 s and the desktop 2.4 s. Full desktop at 19.7 s.](../images/boot-desktop31.gif)

The boot image and the splash also got faster (see [improvements](improvements.md)), but the big change is the overlap: by the time you press Enter, the system is already up.

## How safe is it?

**If the laptop is lost or stolen while it's off, your data is as safe as on stock Omarchy.**
- Your data is encrypted with the same LUKS2 and the same key-derivation cost (argon2id, 1 GiB, 4 threads, 7 passes), so each password guess costs a thief the same.
- What a thief can read is the system partition: the installed programs and the system's default settings. No files, keys, passwords or logs.
- I checked that nothing personal reaches the system partition: I listed every file one boot changed there, and searched the raw bytes of the unencrypted partitions for the password hash. The file listing also caught my own early bug (the early boot logs were being written to the system partition) in the VM, before it reached the laptop. See [F131](investigation.md#f131-december-16--desktop-31-built-and-working-in-the-vm) and [F132](investigation.md#f132-december-17--desktop-31-laptop-installer-rehearsed).

**Nothing runs as you before the password is accepted.** The splash and password box run as a system service. Your session, Hyprland, the shell and your apps start only after the unlock and the login, as on stock.

**The weak point is tampering.** Someone with physical access to the laptop could change the unencrypted system files, for example to record the password the next time you type it (an "evil maid" attack).

**Two ways to fix it are proposed, not built yet:** a verified read-only system (option A), or a system partition locked by the TPM (option B). Both add Secure Boot with your own keys, one signed boot file, and a code from the TPM on the splash that shows the boot is genuine before you type. Astra's Desktop 1–30 already booted from a verified read-only image (EROFS + dm-verity); [Neon's proposal](../proposals/README.md#p05-neon-immutable-ab-secure-boot-and-fast-startup) and [Fable's audit](../proposals/README.md#r01-fable-52-independent-audit) describe more of the design. Desktop 31 left this out to measure the idea on a complete Omarchy first. That's why Desktop 31 is a proposal for discussion, not a drop-in change.

**Small known gaps:** the system's random seed file stays on the system partition (low risk), and the list of installed programs and the machine's name are readable.

**The private paths are a fixed list.** Anything outside it is written to the unencrypted system partition. A package installed later that keeps secrets somewhere else under `/etc` or `/var` (a VPN client's keys or a database, for example) would store them there unencrypted. The safer rule is the reverse: `/etc` and `/var` are private by default, and only a short list of known-public files stays outside.

Both options with their pros and cons, compared attack by attack, and the security choices along the way: [README, Security](../README.md#security).

## What changes for the user

- **One password, as before.** The same password unlocks your data and logs you in.
- **Changing the password:** `passwd` refuses, because it would write the new hash to the system partition. A Desktop 31 tool changes the login password, and optionally the disk password, at the same cost. Omarchy's menu entry for it doesn't work yet.
- **No root password:** `su` and a root login at the emergency shell don't work. `sudo` does.
- **Updates** write to the system partition as usual. I didn't test months of updates.
- **Size:** the encrypted partition has a fixed size (6 GiB on my test laptop), so a real install would need to size it for the user's files.

## Results

| On my laptop | Omarchy as installed | Desktop 31 |
|---|---:|---:|
| Power button → password box | 19.3 s | **10.1 s** |
| Unlock → login starts | 3.1 s | **0.25 s** |
| Unlock → wallpaper, bar and dock | 11.4 s | **4.4 s** |
| Power button → full desktop, typing included | 35.3 s | **19.7 s** |

Not all of it comes from the split: the boot loader, boot image, Hyprland and shell changes add their part. The [improvements](improvements.md) document has each one. The first Desktop 31 build, with only the split and none of the other changes, took about 33 s, because its password box came late ([F134](investigation.md#f134-december-17--desktop-31-02-our-improvements)).

## FAQ

### Does the password cost change?

No. Both use argon2id with 1 GiB of memory, 4 threads and 7 passes, the cost the original install chose for this laptop. In Desktop 31 the unlock took about 2.9 s instead of about 2.1 s; finding out why is on the [open list](../README.md#still-open).

### Why not unlock with the TPM chip instead?

A TPM could unlock the disk without a password, but I decided against TPM + PIN for this project. [TPM unlock explained](tpm-explained.md) has the background.

### Why not hibernate, like Windows Fast Startup?

Neon's proposal did that. The Omarchy kernel blocks hibernation when Secure Boot is on, and turning that protection off is a security regression, as Fable's audit showed. See [the proposals](../proposals/README.md).

### Why isn't the system partition read-only and verified already?

Astra's Desktop 1–30 were, but they weren't complete Omarchy systems, so their times couldn't be compared fairly with the original. Desktop 31 measures the idea on a complete Omarchy first; verification is the hardening step that comes next.

### Can I install it?

Not yet. This repository is the research. Everything needed to rebuild it is in [improvements](improvements.md).

---

## Related Documents

- [Desktop 31 improvements](improvements.md) — every change in detail
- [How I did it](how-i-did-it.md) — the laptop, the partitions, the test method
- [Proposals and reviews](../proposals/README.md) — how I got to this design
- [TPM unlock explained](tpm-explained.md) — why I didn't use the TPM to unlock your data
- [Documentation index](index.md) — every document and the reading order
