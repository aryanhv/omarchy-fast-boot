# omarchy-fast-boot

How I took [Omarchy](https://omarchy.org) from **35.3 s to 19.7 s**, power button to a full desktop with typing the password included, on a 2016 laptop with a **SATA SSD**. This repository is the research: findings, measurements and design notes for anyone, or their AI agent, who wants to build on it.

*Updated December 19, 2026 · Omarchy dev `02e76235` · research only, no code*

![Boot race: Omarchy as installed reaches the desktop at 35.3 s, Desktop 31 at 19.7 s](images/boot-race.gif)

## The test machine

Everything here was measured on one laptop, ten years older than the software it runs:

| Part | ASUS GL752VW (2016) |
|---|---|
| CPU | Intel Core i7-6700HQ (Skylake, 2015): 4 cores, 8 threads, 2.6–3.5 GHz |
| Memory | 16 GB |
| System disk | **128 GB SATA SSD** (Kingston M.2, 6 Gb/s, about 550 MB/s at best). **Not NVMe.** |
| Graphics | Intel HD 530 drives the screens; NVIDIA GTX 960M for offload |
| Screens | The laptop screen + one HDMI monitor |
| Firmware | ASUS BIOS 303 (2019); 6.5 s of every boot is the firmware's own logo |

**Under 20 seconds on a SATA SSD.** An NVMe disk reads several times faster, so most newer machines should start from a better place.

- **Omarchy version:** dev branch, commit `02e76235` (December 13, 2026). The release at the time was 4.6.1.
- **Desktop 31** is my test build: a complete Omarchy dev with every change below, default look, same apps, same disk-encryption cost.

## Results

| | Omarchy as installed | Desktop 31 |
|---|---:|---:|
| Power button → password box | 19.3 s | **10.1 s** |
| Disk unlocked → wallpaper, bar and dock | 11.4 s | **4.4 s** |
| Power button → full desktop, typing included | 35.3 s | **19.7 s** |

![Stage by stage: firmware 6.5 vs 6.7 s, boot loader 4.7 vs 0.75 s, to the password box 8.2 vs 2.7 s, typing and unlock 4.6 vs 5.3 s, unlock to login 3.1 vs 0.25 s, login to shell 4.2 vs 1.7 s, shell to desktop 4.1 vs 2.4 s](images/boot-comparison.svg)

"Omarchy as installed" is the December 4 run on the same laptop with stock settings: Omarchy's default bar and no extra plugins. Its laptop screen was rotated, which slowed Hyprland's start by about 1 s ([what differs](docs/how-i-did-it.md#how-fair-the-comparison-is)). Both sides keep the same encryption cost, default look and apps ([how I did it](docs/how-i-did-it.md)). Desktop 31's first build, stock Omarchy dev with only the big idea below, took about 33 s.

**Part of the gain doesn't need the split.** With the whole system still encrypted, tuning alone took the same laptop from 32.8 s to about 24.7 s, typing excluded ([timings, section A](docs/timings.md#a-stock-baseline-stock-shelljson-stock-folio-file-chooser-and-the-stock-ab-tests): stock baseline 2 on December 4, and the two A22 cold boots on December 6, from the boot logs). Desktop 31 is at about 17.3 s on the same basis: 19.7 s minus about 2.4 s of typing, taking 2.86 s of its 5.25 s "box → unlocked" as key derivation. The stock rows end when the startup cover is gone and Desktop 31's at the reveal, so read the last step as approximate.

## The big idea: start the system while you type

**Omarchy as installed:** the whole system is encrypted, so the boot waits at the password box.

![Omarchy as installed: firmware, boot loader and boot image run, then everything else waits until the password is typed and the disk unlocked. Full desktop at 35.3 s.](images/boot-stock.gif)

**Desktop 31:** only your data is encrypted, so the system starts behind the password box while you type.

![Desktop 31: the system starts at 9.4 s, the password box shows at 10.1 s, and services run while you type. After the unlock, the desktop is up at 19.7 s.](images/boot-desktop31.gif)

- **The limit today:** Omarchy encrypts the whole system partition. Until you type the password, systemd, the drivers, the network and the login manager are locked away, so the boot just waits. On my laptop, 11.4 s of work started only after the unlock.
- **The split:** the programs, drivers and default settings are the same for every Omarchy user, so Desktop 31 leaves them unencrypted. Your personal data stays encrypted, on its own partition, with the same password cost: home, logs, password hashes, Wi-Fi passwords, Bluetooth pairings, containers.
- **The boot:** the system starts at once, shows the password box, and starts its services and warms its caches while you type. After Enter, only your data is unlocked and you're logged in: 0.25 s later, against 3.1 s on stock.
- **The trade-off:** someone with physical access could change the unencrypted system files. Two ways to protect them, a verified read-only system or a system locked by the TPM, are proposed under [Security](#two-ways-to-protect-the-system). Until one is built, this is a design proposal for discussion, not a drop-in change.

The full explanation, with what's encrypted and how safe it is: **[docs/how-it-works.md](docs/how-it-works.md)**.

## The improvements

Each change below was measured on my laptop only. **Works on** says what to expect elsewhere from how the change works; [docs/hardware.md](docs/hardware.md) has the details per machine type (Intel or AMD, laptop or desktop, NVIDIA or not). Every change is written up in full (what, why, evidence, files) in [docs/improvements.md](docs/improvements.md). PR links are added here as each pull request opens.

### 1. Omarchy

#### Shell

Shell start → wallpaper, bar and dock: **4.1 s on stock, 2.4 s on Desktop 31.**

| Change | Result on my laptop | Works on | PR |
|---|---|---|---|
| The shell's QML and JavaScript are compiled once at install time, not at every start (Quickshell) | The bar's widgets are ready when the wallpaper is; about 1.5 s sooner in the VM | All | — |
| The startup cover waits up to 2 s for Hyprland, not 250 ms (a bug in stock dev) | The finished desktop no longer stays hidden behind the splash for 3.3 s | All | — |
| The wallpaper decodes at once, from screen-sized copies, and only once | −0.72 s on stock; one decode 0.29 → 0.065 s | All | — |
| The lock screen no longer decodes the wallpaper a second time | 140–190 ms less work per login | All | — |
| The bar is built first, the dock with it, and all three appear in one frame | Wallpaper, bar and dock appear together, no staggering | All | — |
| Background helpers (browser prewarm, drive automount, post-boot hooks) wait for the shell instead of a fixed 2 s timer | They no longer compete with the bar | All | — |

#### Hyprland

Login → shell started: **4.2 s on stock, 1.7 s on Desktop 31.**

| Change | Result on my laptop | Works on | PR |
|---|---|---|---|
| Hyprland uses Mesa's graphics library on hybrid laptops instead of waking the NVIDIA GPU | −0.24 s | Hybrid laptops (skipped when NVIDIA drives a screen) | — |
| Hyprland's display library (aquamarine) reuses the screen state the kernel already has instead of probing every port again | The shell launches 0.25 s sooner; a fix for a 0.64 s freeze on monitor hotplug (VM-tested) | All, most with empty ports | — |

#### Splash and password box

| Change | Result on my laptop | Works on | PR |
|---|---|---|---|
| The splash reuses the kernel's screen state at start | First frame 0.7 s sooner | All | — |
| The splash starts with the system and draws before setting up input | Up 0.45 s after the system starts, instead of 1.4 s | All, with the big idea | — |
| The laptop screen is drawn first, and the password box appears before the external monitor's first frame | Password box about 1 s sooner | Laptops | — |
| The splash's last frame stays on screen through the hand-over to Hyprland | No black screen after the password (proven in the VM) | All | — |
| The splash sets the HDMI "content type" the way Hyprland will | No HDMI monitor reset at the reveal; Hyprland answers 0.1 s sooner | HDMI monitors | — |

### 2. Boot image

Power button → password box: **19.3 s on stock, 10.1 s on Desktop 31.**

| Change | Result on my laptop | Works on | PR |
|---|---|---|---|
| NVIDIA's driver stays out of the boot image when NVIDIA drives no screen | Image 212 → 40 MB; boot loader 2.58 → 0.73 s | Hybrid laptops ⚠️ | — |
| The Intel display driver loads early and in parallel | Mixed on my laptop: usually earlier, sometimes later | Intel graphics | — |
| The boot image loads no driver modules of its own | The system started 0.9 s sooner | ⚠️ see below | — |
| The device wait skips USB devices and handles disks first | Device wait 1.17 → 0.81 s | ⚠️ see below | — |
| Keyboards found in the boot image are remembered after the hand-over | The password box doesn't wait 0.36 s to find the keyboard again (VM-tested) | All, with the big idea | — |
| The system's log moves to disk beside the login instead of before it | The login no longer waits for it (it once stalled 0.55 s) | All, with the big idea | — |
| Files the login needs are read into memory while you type | e.g. NVIDIA's graphics library loads in 9 ms instead of 110 ms | All, with the big idea | — |

⚠️ **Before you copy these:**
- **NVIDIA drives your screens** (most desktops with an NVIDIA card)? NVIDIA must stay in the boot image. My change keeps it there automatically in that case, but Desktop 31's own checks assume it's out.
- **No driver modules in the boot image** only works when every driver needed to reach your system disk and keyboard is built into the kernel. Check NVMe, RAID/VMD controllers and your file system.
- **Skipping USB in the device wait** is only safe when the password is asked by the main system (the big idea), or when USB keyboard drivers are built into the kernel.

### 3. Kernel: Intel display driver (i915)

| Change                                                                   | Result on my laptop                                  | Works on                               | PR  |
| ------------------------------------------------------------------------ | ---------------------------------------------------- | -------------------------------------- | --- |
| A change of color depth alone no longer forces a full screen reset       | The splash's laptop-screen step 1.16 → 0.03 s        | Intel graphics                         | —   |
| The boot logo stays on screen when the driver needs a bigger framebuffer | No black screen between the ASUS logo and the splash | Intel graphics, mostly with 2+ screens | —   |
| An empty DisplayPort connector is probed once instead of three times     | The driver is ready 1.2 s sooner                     | Intel graphics with an empty DP port   | —   |

### 4. Firmware: CSM off

This one is a setting, not software. CSM (legacy BIOS support) was on in the laptop's firmware. Turning it off took the firmware stage from 11–12 s to 6.3 s and fixed a blurry boot logo. Every number above is with CSM off. If your boot logo looks blurry or low-resolution, CSM is probably on. How it got switched on: [F153](docs/investigation.md#f153-december-18--how-csm-got-turned-on-owners-question).

## Security

> **Before you read this section:** I'm not a security expert, and I'm still learning. The two options below are **not built and not tested yet**. I'm sharing every way I found to protect Desktop 31, so the Omarchy team and the community can check them, pick one, or suggest something better. Your help is very welcome.

Taking the system out of the encryption is the riskiest part of this work, so every design step was checked against how it could be attacked.

### How Omarchy protects the disk

Omarchy as installed uses two partitions:

| Partition | Encrypted | What's inside |
|---|---|---|
| EFI boot partition (2 GiB) | No: the firmware has to read it first | The boot loader (Limine), the kernel and the boot image |
| Everything else | Yes: LUKS2 with your password (argon2id: 1 GiB of memory, 4 threads, 7 passes) | The whole system and your data, in one btrfs file system |

The boot image shows the splash, asks for your password and unlocks the big partition. Only then does the system start. Omarchy also offers opt-in Secure Boot (Setup > Security > Secure Boot). It moves the boot to systemd-boot and makes the firmware check the boot loader and the kernel against the Omacom Foundation's signing key.

### How Desktop 31 splits the disk

Desktop 31 uses three partitions on the same SSD ([how I made room](docs/how-i-did-it.md)):

| Partition | Encrypted | What's inside |
|---|---|---|
| EFI boot files (2 GiB) | No | systemd-boot, the kernel and the boot image |
| System (12 GiB) | No | Omarchy's programs, drivers and default settings: the same on every Omarchy install |
| Private data (6.1 GiB) | Yes: LUKS2 with your password, the same cost as stock | Home, logs, password hashes, Wi-Fi passwords, Bluetooth pairings, containers, crash dumps |

- **The system starts behind the password box** while you type. No account can log in before the password is accepted: root is locked, and your password record only appears after the unlock. Your session, Hyprland and the shell start after it.
- **Against theft and password guessing it's as strong as stock:** the same LUKS2 and the same cost. I listed every file one boot changed on the system partition and searched its raw bytes: nothing personal, and no password hash.
- **Not protected yet:** the system partition isn't encrypted or checked. Someone with the laptop in their hands for a few minutes could change it, for example to record your password the next time you type it. This is called an "evil maid" attack. The two options below are about closing it.

### Two ways to protect the system

![Desktop 31 today: EFI boot files not checked, system not encrypted, private data encrypted with your password. Option A: signed boot files, two read-only system images checked block by block, private data. Option B: signed boot files, a system encrypted with a key kept in the TPM, private data. Both add Secure Boot with your own keys and a TPM code on the splash.](images/security-options.svg)

**Both options share the same base:**
- **Secure Boot with your own keys:** the firmware only starts boot files you signed.
- **One signed boot file** (a unified kernel image, UKI): the kernel, the boot image and the settings in one signed file, so none of them can be swapped on its own.
- **A code from the TPM on the splash.** The TPM is a small security chip; on my laptop it's built into the CPU. It records a fingerprint of each boot step, and gives a stored secret only to a boot whose fingerprints match the genuine one. The splash turns that secret into a 6-digit code that matches an authenticator app on your phone, so you can check the boot is genuine before you type. No code: don't type.
  - **Known gap:** an authenticator code depends only on the secret and the time, and the time comes from the laptop's own clock. Someone who can set that clock forward could start the genuine system, record the codes for a later time, and show them on a fake splash then. A fresh challenge from the phone on every boot, answered with the TPM's secret, would close this. Not tested on hardware.
- **Your password stays the only key to your data.** The TPM never unlocks it.
- **Optional: a BIOS setup password,** so nobody can switch Secure Boot off. It costs no boot time.

#### Option A: a verified read-only system

The system is a sealed image (EROFS), and every block is checked against a fingerprint (dm-verity) stored inside the signed boot file. An update is built as a new image in a second slot. The laptop reboots into it, and falls back to the old image if it fails. ChromeOS and Android work this way. Astra 6.3's Desktop 30 prototype already booted a verified system like this on my laptop, without Secure Boot.

- **Pros:**
  - any change to the system is caught, even if someone takes the SSD out, or puts an old copy back on a second visit;
  - malware with admin rights can't change the system for good, as long as the signing key isn't kept on the laptop;
  - updates are safe: a failed one falls back to the previous image.
- **Cons:**
  - pacman, yay and `omarchy update` can't change the system directly: every change means building a new image and rebooting;
  - it needs a second system partition and an image builder;
  - checking blocks costs some boot time, though most reads happen while you type (VM on my laptop: reading 1 GiB took 2.80 s checked against 2.18 s unchecked);
  - the list of installed programs stays readable.

#### Option B: a locked system partition

The system stays a normal writable partition, encrypted with a key kept in the TPM. The TPM gives the key only to the genuine, signed boot, so the partition opens by itself without typing, and the system still starts while you type. It stays read-only until your password is accepted. Windows' BitLocker protects its system disk in a similar way, but here your data keeps its own password.

- **Pros:**
  - pacman, yay and `omarchy update` work exactly as today;
  - someone who takes the SSD out, or starts a USB stick, sees only scrambled data;
  - the list of installed programs is hidden too;
  - one system partition, no image builder.
- **Cons:**
  - it relies on the TPM and on strict signing rules: sign only complete boot files, and check that the private data partition is really yours;
  - the TPM gives out the system key without a PIN. [Fable 5.2's audit](proposals/R01-fable-5.2/fable-5.2-audit.md) rated a similar PIN-less policy in Neon's design critical (S-02, theoretical, not tested), so option B needs its own answer to that finding. Adding a PIN would answer it, but the system could then no longer start while you type;
  - someone with two visits could put back an older copy of parts of the encrypted disk, for example to undo an update. They can't read it or choose what's in it;
  - malware with admin rights while you're logged in can change the system, as on most Linux systems;
  - unlocking with the TPM adds a little time before the system starts (not measured yet);
  - if the TPM refuses, for example after a BIOS update resets Secure Boot, the system needs a recovery key.

### Comparing the options

| | Desktop 31 today | Option A | Option B |
|---|---|---|---|
| Laptop stolen while off | ✅ Your data encrypted | ✅ The same | ✅ The same, and the system encrypted too |
| Guess the password offline | ✅ Same cost as stock | ✅ The same | ✅ The same |
| Log in before the password | ✅ No account works | ✅ The same | ✅ The same |
| Change the boot files | ❌ Not checked | ✅ Secure Boot refuses them | ✅ Secure Boot refuses them |
| Change the system from a USB stick or another computer | ❌ Possible | ✅ Every block is checked | ✅ They only see scrambled data |
| Switch Secure Boot off, then start something else | — Not used yet | ✅ No TPM code on the splash | ✅ No TPM code, and the system doesn't open |
| Second visit: put back an old copy of the disk | ❌ Possible | ✅ Caught by the check | ⚠️ Possible, but they can't read or choose what's in it |
| Start an older signed boot file | — Not used yet | ⚠️ Until old versions are retired | ⚠️ The same |
| Malware with admin rights changes the system | ❌ Possible | ✅ Blocked, if the signing key isn't on the laptop; it could still hide in your own files | ❌ Possible |
| See what's installed | ⚠️ Readable | ⚠️ Readable | ✅ Hidden |
| A laptop that's running or asleep | Unlocked while running | The same | The same |
| Hardware attacks: a keylogger inside the keyboard, rewriting the firmware chip | ❌ Not covered | ❌ Not covered | ❌ Not covered |
| Installing packages and updating | ✅ As today | ⚠️ A new image and a reboot | ✅ As today |
| Extra boot time (estimated, not measured) | — | Block checks while reading, mostly while you type | The TPM unlock, before the system starts |
| Built so far | ✅ On my laptop | ⚠️ Astra's prototype: verified system, no Secure Boot | ❌ Nothing yet |

**I currently lean towards option B,** because it keeps Omarchy working the way it does today, updates and packages included. Option A is stronger, and could suit an image-based edition of Omarchy. Which one fits Omarchy, or something better, is exactly the question for the Omarchy team. If you know this area, I'd love your review.

### The journey

1. **A cheaper password (December 4).** Making the key derivation cheaper would have saved about 1 s per boot ([P02](proposals/README.md#p02-unlock-in-one-second)). Rejected: it would make every password guess cheaper for a thief too.
2. **Unlocking with the TPM chip.** No password to type, but without a PIN, anyone who powers the laptop on gets past the encryption. Dropped, with or without a PIN: the password stays the only key, as on stock. (Option B above uses the TPM only for the system partition, never for your data.)
3. **Fast Startup by hibernation (December 10–13).** [Neon's design](proposals/README.md#p05-neon-immutable-ab-secure-boot-and-fast-startup) resumed from hibernation, which meant turning the kernel's lockdown off, and unlocked by TPM without a PIN. [Fable 5.2's audit](proposals/README.md#r01-fable-52-independent-audit) rated that critical: lockdown off removes far more protection than hibernation needs, and the resume image isn't authenticated. Astra's VM then showed the kernel refuses hibernation under lockdown. Hibernation was dropped.
4. **A verified system, but a weaker password (December 13–16).** Astra's prototypes booted a read-only system checked block by block (EROFS + dm-verity), the first half of the answer to tampering. Their test volume, though, had a cheaper password cost than the original (1.5 s against 2.1 s). [Opus 5.5's audit](proposals/README.md#r02-opus-55-project-audit) caught it, and Desktop 31 uses the original's cost.
5. **Keeping secrets off the public disk (December 16–17).** Desktop 31 moved everything personal or secret to the encrypted volume, password hashes included. Checks caught two of my own leaks before they reached the laptop:
   - the early boot logs were being written to the system partition;
   - the first conversion left deleted private files behind on it.

   Both are fixed. I then listed every file one boot changed on the public disk and searched its raw bytes for the password hash: nothing personal, and no hash.
6. **Protecting the system partition (December 19).** Desktop 31's system files aren't checked yet. I found two ways to protect them, [options A and B](#two-ways-to-protect-the-system) above, and I'm sharing them for review before building either.

### Weaknesses I found in Omarchy

Along the way I found some security weaknesses in how Omarchy sets up a system. I'm reporting them to the Omarchy team privately first, and will publish the details here afterwards.

## Documents

| Document | What's in it |
|---|---|
| [how-it-works.md](docs/how-it-works.md) | The encryption split: what's encrypted, how a boot works, how safe it is |
| [improvements.md](docs/improvements.md) | Every Desktop 31 change: what, why, evidence, files, upstream target |
| [hardware.md](docs/hardware.md) | Which change helps which machine |
| [how-i-did-it.md](docs/how-i-did-it.md) | The laptop, the partitions, the test method |
| [proposals/](proposals/README.md) | Every proposal and review (Neon, Fable 5.2, Astra 6.3, Opus 5.5) and the final decisions |
| [investigation.md](docs/investigation.md) | The full research log, findings F1–F153 |
| [timings.md](docs/timings.md) | Every measured boot |
| [pr-candidates.md](docs/pr-candidates.md) | Where each change could go upstream |
| [docs/index.md](docs/index.md) | Every document, the reading order and a glossary |
| [AGENTS.md](AGENTS.md) | **AI agents, start here:** reading order and rules |

## Still open

- The password check runs slower in Desktop 31 than on stock, and login → shell can still get shorter.
- Protecting the system partition: [options A and B](#two-ways-to-protect-the-system) need review, then a build and tests.
- A side-by-side video against stock Omarchy 4.6.1 on the same laptop.

## Feedback

Found a mistake, measured your own machine, or know Secure Boot and TPMs? See [CONTRIBUTING.md](CONTRIBUTING.md). Security problems: [SECURITY.md](SECURITY.md).

## Credits

- **Me:** the laptop, every hardware boot and stopwatch run, and the decisions.
- **Claude Opus 5.5** (Anthropic), in Claude Code: the first investigation and the changes to the installed Omarchy (December 3–6), proposals P01–P04, the project audit and Desktop 31 (December 16–18).
- **Astra 6.3**, an AI agent in Codex: proposal P06, the reviews of Neon and Fable, and the Desktop 1–30 prototypes (December 13–16).
- **Neon** (Gemini): the immutable A/B design that gave me the split ([P05](proposals/README.md#p05-neon-immutable-ab-secure-boot-and-fast-startup)).
- **Fable 5.2** (Anthropic): the independent audit of Neon's design ([R01](proposals/README.md#r01-fable-52-independent-audit)).
- **Outside reviewers:** a separate Claude Code session and Gemini reviewed the method on December 4 ([R00](proposals/README.md#r00-outside-review)).

Most of the research and code was done by AI agents; I directed them and tested everything on my laptop. Work by others that I built on is credited in [docs/credits-and-links.md](docs/credits-and-links.md).

## License

[CC BY 4.0](LICENSE): share and adapt freely, with credit.
