---
title: "Mac Imaging Made Easy with Fuji: Modern macOS DFIR Acquisition Deep Dive"
date: 2026-03-18
categories: [Cybersecurity, DFIR]
tags: [DFIR, Forensics, CyberSecurity, macOS, Fuji, APFS, Apple Silicon, Logical Acquisition, Unified Logs, Open Source]
mermaid: true
image:
  path: /assets/img/posts/fuji-mac-imaging/banner.jpg
  alt: Mac Imaging Made Easy with Fuji — Logical Forensic Acquisition on Modern macOS
---

If you walk up to a modern M-series MacBook during an incident response engagement expecting to pull a drive and take a raw `dd` image through a hardware write blocker, you are going to hit a wall immediately. The NVMe storage is soldered to the logic board, every block is encrypted at rest by the Secure Enclave's hardware UID, and the operating system itself lives on a cryptographically sealed APFS snapshot.

**Fuji** (*Forensic Unattended Juicy Imaging*) solves this problem by flipping the acquisition model: instead of fighting Apple's hardware encryption at the sector level, it orchestrates **trusted native macOS utilities** to capture verifiable, Full File System (FFS) logical images and triage packages—both on live systems and in Recovery Mode.

| Specification | Details |
|:---|:---|
| **Tool** | **Fuji** (*Forensic Unattended Juicy Imaging*) |
| **Author** | Andrea Lazzarotto (`Lazza`) |
| **Repository & Docs** | [`github.com/Lazza/Fuji`](https://github.com/Lazza/Fuji) · [`fujiapp.top`](https://fujiapp.top/) |
| **License** | GNU General Public License v3.0 (`GPL-3.0`) |
| **Supported Hardware** | Intel Macs (including T2) & Apple Silicon (`M1`–`M4+`) |
| **Native Engines** | `ditto`, `rsync`, `asr`, `sysdiagnose` |
| **Outputs** | Read-only `.dmg` (staged via `.sparseimage`), `.zip` + `JSONL` (triage), SHA-256 hashes & logs |

---

## 1. Why Traditional Physical Imaging Fails on Modern Macs

To understand why Fuji exists, you first need to see why classic Windows/Linux imaging habits break down on modern macOS hardware.

![Traditional Physical Imaging vs Fuji Logical Acquisition](/assets/img/posts/fuji-mac-imaging/physical-vs-logical.jpg)
*Why sector-level `dd` hits Apple's hardware encryption wall—and how Fuji extracts usable evidence at the unlocked APFS volume layer.*

Three architectural guardrails stand between an examiner and raw disk sectors:

1. **Hardware-Bound Encryption (T2 & Apple Silicon):** On T2-equipped Intel Macs and all Apple Silicon Macs, storage encryption keys are bound to a unique hardware key (UID) fused inside the **Secure Enclave**. Even if FileVault is turned off, raw blocks on the NAND flash are still hardware-encrypted—meaning you cannot simply remove storage or dump raw sectors offline and decrypt them later.
2. **APFS Volume Groups & Signed System Volume (SSV):** Since macOS Catalina/Big Sur, macOS separates the OS into two distinct volumes inside the APFS container: a read-only, cryptographically sealed **System volume** (containing immutable Apple OS binaries) and a writable **Data volume** mounted at `/System/Volumes/Data` (where user profiles, apps, logs, and attacker persistence actually live).
3. **TCC (Transparency, Consent, and Control) & SIP:** Even on a live, unlocked Mac running as `root`, macOS enforces strict privacy boundaries. Running a naive `cp` or `tar` from Terminal without **Full Disk Access (FDA)** will silently fail or produce incomplete copies of `Mail`, `Messages`, `Safari`, `TCC.db`, and `knowledgeC.db`.

> Attempting a raw physical dump on an Apple Silicon Mac without unlocking the APFS container yields unusable ciphertext, while an unprivileged live copy silently drops high-value user artifacts due to TCC restrictions.
{: .prompt-danger }

---

## 2. How Fuji Works Under the Hood

Instead of relying on fragile third-party kernel extensions (which Apple aggressively restricts), Fuji provides a clean, forensic GUI wrapper around **Apple's own signed, built-in binaries**. Because those utilities run natively on macOS, the workflow stays transparent, repeatable, and easy to explain in an incident report or courtroom.

### Decision Flow: Choosing Mode & Engine

```mermaid
flowchart TD
    A["Target Mac Endpoint<br>(Intel / T2 / Apple Silicon)"] --> B{"Can you boot into<br>Recovery Mode?"}
    B -- "Yes (Offline / Unattended)" --> C["Boot Recovery +<br>Fuji Cartridge USB"]
    C --> D["Unlock Data Volume<br>(if FileVault enabled)"]
    D --> E["Fuji copies itself to RAM-Disk<br>& frees USB port"]
    E --> F["Recommended Engine: ditto<br>(preserves xattr & metadata)"]

    B -- "No (Live IR / Volatile State)" --> G["Run Fuji on Live macOS<br>(Grant Full Disk Access!)"]
    G --> H{"Need full filesystem<br>or rapid triage?"}
    H -- "Rapid Triage / Logs" --> I["sysdiagnose Engine<br>(ZIP + JSONL Unified Logs)"]
    H -- "Targeted / Damaged Disk" --> J["rsync Engine<br>(graceful error skipping)"]
    H -- "Legacy Volume Clone" --> K["asr Engine<br>(situational on older macOS)"]
```

### The `.sparseimage` → `.dmg` Staging Pipeline

When performing a file-system acquisition, Fuji does not write loosely into an exposed folder on your evidence drive (which can scramble macOS permissions, case sensitivity, and extended attributes). Instead, it uses `hdiutil` to orchestrate a two-stage forensic container:

1. **Stage in `.sparseimage`:** Fuji creates a dynamically expanding APFS/HFS+ `.sparseimage` container on the destination drive and streams files, resource forks, and metadata into it.
2. **Finalize to Read-Only `.dmg`:** Once copying finishes, the sparse image is converted into a compressed, read-only `.dmg` container alongside an execution log and cryptographic integrity hashes (SHA-256).
3. **Tool Interoperability:** Because `.dmg` is an industry-standard container, the resulting image drops directly into **Autopsy**, **FTK Imager**, **Magnet AXIOM**, **`mac_apt`**, or native macOS `hdiutil` for read-only analysis.

> Format your external destination SSD as **APFS** or **ExFAT**—never **FAT32**. A single logical `.dmg` from a modern Mac routinely exceeds 50–250 GB, and FAT32's 4 GB file limit will abort the acquisition mid-run.
{: .prompt-info }

---

## 3. Inside Fuji's Four Acquisition Engines

Choosing the right backend engine inside Fuji depends on whether the Mac is live, in Recovery Mode, healthy, or actively under triage.

| Engine | Best Mode | Primary Use Case | Strengths | Key Caveats |
|:---|:---|:---|:---|:---|
| **`ditto`** | Recovery Mode | Full Data volume & folder acquisition | Preserves resource forks, `xattr`, ACLs, and permissions cleanly | Recommended specifically inside Recovery Mode / Fuji Cartridge |
| **`rsync`** | Live or Recovery | Targeted folders & failing/damaged disks | Gracefully skips unreadable files; flexible include/exclude | Live mode blocked by TCC without Full Disk Access; edge cases on Mail |
| **`asr`** | Live (Legacy) | Block/volume-level APFS `.dmg` cloning | Fast native volume restoration engine | Newer macOS versions (Ventura+) introduced `asr` bugs on live volumes |
| **`sysdiagnose`** | Live Triage | Rapid IR log & telemetry capture | Fast (~minutes vs. hours); exports Unified Logs as **JSONL** | Not a full filesystem image—captures logs & diagnostic state only |

### Engine Breakdown

#### 1. `ditto` — The Recovery Mode Workhorse
Introduced in **Fuji v1.2.0** alongside official Recovery Mode support, `ditto` is Apple's native archiving and directory-copy tool. Unlike generic POSIX copy utilities, `ditto` natively understands macOS **extended attributes (`xattr`)**, **resource forks**, **quarantine flags** (`com.apple.quarantine`), and **symbolic links**—all of which carry critical forensic context during malware investigations.

#### 2. `rsync` — Targeted Collection & Damaged Filesystems
When you only need `/Users/<suspect>` or `/private/var/db`—or when a failing SSD throws I/O errors that crash volume-level tools—`rsync` shines because it continues past unreadable blocks and logs what was skipped. Keep in mind that on a **live** system, `rsync` is bound by TCC privacy rules unless the parent runner holds Full Disk Access.

#### 3. `asr` (*Apple Software Restore*) — Legacy Volume Cloning
Early versions of Fuji leaned heavily on `asr` to clone volumes into `.dmg` containers. While fast when it works, macOS updates from Ventura onward introduced annoying `asr` bugs on live mounted APFS volumes. Today, DFIR practitioners generally prefer `ditto` (in Recovery Mode) or `rsync` for predictable, error-free runs.

#### 4. `sysdiagnose` — Rapid Triage & the `SQLite` → `JSONL` Shift
During active incident response, waiting three hours for a 400 GB disk image isn't always practical—especially when **Apple Unified Logs** (`.tracev3`) roll over aggressively based on disk pressure. Fuji's `sysdiagnose` mode triggers native system diagnostic collection and captures Unified Logs before they age out.

> **Architecture Evolution (v1.2.0+):** Earlier builds of Fuji converted parsed Unified Logs into an intermediate **SQLite** database (`system_logs.db`), which created noticeable processing delays on busy endpoints. Newer versions package `sysdiagnose` output into a **`.zip` archive** and stream parsed logs directly into **JSONL** (Newline-Delimited JSON)—cutting conversion overhead dramatically and making the output natively ingestible by timeline platforms like **Timesketch**.
{: .prompt-tip }

---

## 4. The "Fuji Cartridge" — Recovery Mode & RAM-Disk Self-Replication

One of Fuji's smartest operational features—introduced in **v1.2.0**—is the **Fuji Cartridge** workflow. Modern MacBooks often ship with only two USB-C/Thunderbolt ports (one of which may already be occupied by power or an evidence SSD). Plugging in both a bootable tool USB and an external destination SSD used to create a physical bottleneck.

![Fuji Cartridge Recovery Mode and RAM-Disk Workflow](/assets/img/posts/fuji-mac-imaging/fuji-cartridge-flow.jpg)
*How Fuji self-replicates into volatile RAM during Recovery Mode so a single USB cartridge can image multiple Macs in sequence.*

Here is how the Cartridge workflow solves both port limits and multi-endpoint scaling:

1. **Prepare the Cartridge:** Flash the Fuji `.dmg` onto a dedicated USB flash drive (using a utility like `balenaEtcher`).
2. **Boot into Recovery Mode:**
   - **Apple Silicon:** Shut down, then press and hold the **Power button** until *Loading startup options* appears → select **Options**.
   - **Intel Macs:** Power on and hold **`Cmd + R`** until the recovery environment loads.
3. **Authenticate (Only if Needed):** If FileVault is disabled, Recovery Mode often lets Fuji access `/System/Volumes/Data` without user login credentials. If FileVault is enabled, unlock the Data volume with a local user password or the institutional **FileVault Recovery Key**.
4. **RAM-Disk Self-Replication:** Upon launch from the USB drive in Recovery Mode, Fuji automatically copies its runtime environment into a **volatile RAM-disk** on the target Mac.
5. **Unplug & Reuse:** Once running from RAM, you can **physically unplug the Fuji Cartridge USB**—freeing that USB-C port for your destination drive or letting you walk straight over to the next suspect Mac and kick off another acquisition in parallel.
6. **Acquire & Auto-Clean:** Fuji writes the logical image (typically using `ditto`), hashes, and audit logs to your evidence drive and cleans up temporary footprints automatically upon completion.

---

## 5. Field Checklist: Forensic Gotchas Before You Click Start

Before imaging a Mac in a real investigation, run through these four checks so you don't end up with an incomplete collection:

- **Grant Full Disk Access (Live Mode Only):** Open *System Settings → Privacy & Security → Full Disk Access* and authorize Fuji (and Terminal if launching manually). Without FDA, macOS TCC will silently block access to Mail, Messages, Safari history, `TCC.db`, and `knowledgeC.db`.
- **Assess Volatility First:** Rebooting to Recovery Mode gives you a cleaner, quieter filesystem with `ditto`—but **kills volatile RAM and active C2 network sockets**. If malware is actively running in memory, capture `sysdiagnose` (and volatile network/process state) live *before* rebooting into Recovery.
- **Check Destination Space Overhead:** Because Fuji stages inside a `.sparseimage` before converting to a final compressed `.dmg`, ensure your destination SSD has comfortable free-space headroom above the used capacity of `/System/Volumes/Data`.
- **Disable Sleep During Long Acquisitions:** On live MacBooks running on battery or default power profiles, prevent display/system sleep (`caffeinate -d`) or plug in AC power so a multi-hundred-gigabyte copy doesn't stall mid-stream.

> **Chain-of-Custody Reminder:** Live acquisitions always interact with the running OS (modifying at least the OS logs and Fuji's own execution footprint). Document the exact time, mode (Live vs. Recovery), engine selected, and SHA-256 hash in your case notes.
{: .prompt-warning }

---

## 6. Post-Acquisition: Verification & Analysis

Once Fuji finishes writing to your evidence drive, verify the container integrity and inspect it **read-only** on your macOS analysis workstation before feeding it into your forensic suite:

```bash
# 1. Verify the SHA-256 hash matches Fuji's acquisition log
shasum -a 256 /Volumes/EvidenceDrive/MacBook_Acquisition.dmg

# 2. Attach the DMG strictly read-only without verifying/modifying metadata
hdiutil attach -readonly -noverify -noautoopen /Volumes/EvidenceDrive/MacBook_Acquisition.dmg
```

From there, mount the image in **Autopsy**, **Magnet AXIOM**, **FTK Imager**, or parse it with **`mac_apt`**, and hunt through the core artifacts (`knowledgeC.db`, `QuarantineEventsV2`, `.fseventsd`, `TCC.db`, `LaunchAgents`, and Unified Logs). For a complete walkthrough of what to pull from that DMG once you have it, check out our companion reference: [macOS Artifact Forensics: What the Mac Leaves Behind](/posts/mac-artifact-forensics/).

---

## Resources

- [`Lazza/Fuji` — Official GitHub Repository & Releases](https://github.com/Lazza/Fuji)
- [Fuji Official Website & Documentation (`fujiapp.top`)](https://fujiapp.top/)
- [Exploring the macOS Native Commands Behind Fuji — mr. eerie](https://mreerie.com)
- [Mac Imaging Made Easy with Fuji — 13Cubed (YouTube)](https://www.youtube.com/watch?v=9ZkLdFodhzM)
- [macOS Artifact Forensics: What the Mac Leaves Behind](/posts/mac-artifact-forensics/)
