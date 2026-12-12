# Automated / Remote LUKS Disk Unlock Options for `avo`

## Acceptance Criteria

- The same disks remain LUKS-encrypted.
- Protected against random thieves (if someone steals the hardware and sells it, nobody can decrypt the data).
- No manual passphrase entry with physical access during boot (reboots from updates or power loss can happen automatically or remotely).

## Current `avo` Setup

- **OS & Boot:** Debian 13 (trixie), UEFI with GRUB (`grub-efi-amd64`), `initramfs-tools`.
- **Encrypted disks (`/etc/crypttab`):**
  - `luks_ssd` (`nvme0n1p3`, 1.9 TB, LVM `ubuntu_vg_crypt`: root, swap, home) — currently requires manual passphrase at boot.
  - `storage` (`sda1`, 1.8 TB) — already auto-unlocks via `/root/luks-keys/storage.key` once `luks_ssd` is decrypted.
- **Hardware:** TPM 2.0 is available (`/dev/tpm0`, `/dev/tpmrm0`).

Because `storage` chains off `luks_ssd`, every option below only needs to unlock `luks_ssd`. Your existing passphrase should be kept in LUKS keyslot 0 as a local emergency fallback.

---

## Options

### 1. Remote SSH Unlock in Initramfs (`dropbear-initramfs`)

Embeds a lightweight SSH server (Dropbear) into Debian's initramfs. On boot, `avo` brings up networking and waits at the LUKS prompt; you SSH in (key-only auth) and run `cryptroot-unlock` with your passphrase.

- **Automation:** Manual unlock, but 100% remote (no physical access required).
- **Theft protection:** **Strongest.** No decryption key material is stored on or auto-released by the hardware. Survives disk theft, whole-server theft, and even all-home-hardware theft.
- **Fit for `avo`:** Native Debian 13 package (`dropbear-initramfs`), works directly with `initramfs-tools`. Reach it via your home VPN (WireGuard/Tailscale on router) when away from home rather than exposing Dropbear directly to the internet.
- **Trade-off:** Services remain offline after an unexpected power outage until you SSH in.

---

### 2. Network-Bound Disk Encryption (`clevis` + `tang`) — Local LAN Device

Adds a LUKS keyslot bound via **Clevis** to a stateless **Tang** server running on a second device on your LAN (e.g., Raspberry Pi Zero, OpenWrt/MikroTik router, NAS).

**How Tang works:**
- Runs over plain **HTTP** with two stateless endpoints: `GET /adv` (public keys) and `POST /rec/<kid>` (recovery).
- Uses the **McCallum-Relyea** elliptic-curve exchange: Clevis sends a blinded value, Tang applies its private key, and Clevis unblinds it locally to recover the LUKS key. The LUKS key never crosses the network and Tang never stores it.
- Plain HTTP avoids TLS cert expiration and clock-sync failures in initramfs while remaining safe against passive eavesdropping.

- **Automation:** **Fully automatic** (zero-touch updates and power-loss recovery).
- **Theft protection:** **Strong against single-box theft, weak if all home hardware is stolen.** If a thief steals only `avo`, it can no longer reach Tang and cannot decrypt. However, if a thief steals *both* `avo` and the local Tang device/router and plugs them together, it will auto-unlock.
- **Fit for `avo`:** Native Debian 13 packages (`clevis-luks`, `clevis-initramfs`). Works with `initramfs-tools` and both LUKS1 and LUKS2.
- **Cost:** $0/month (if reusing a router/device) or ~$15 one-time (Pi Zero).

---

### 3. Network-Bound Disk Encryption (`clevis` + `tang`) — Serverless (AWS Lambda / Cloud Run) + Home IP Allowlist

Hosts the stateless Tang endpoints on a scale-to-zero serverless platform (AWS Lambda + API Gateway, Google Cloud Run, or Cloudflare Workers) with Tang's JWK keypair stored in Secrets Manager / SSM Parameter Store.

- **Automation:** **Fully automatic** (zero-touch).
- **Theft protection:** **Very strong — survives all-home-hardware theft.** Even if a thief steals every device in your house (including your router), they cannot take your ISP's public IP address. Restricting the serverless endpoint to your **home public IP** ensures requests from any other internet connection return `403`. You can also immediately delete the Tang key / disable the function from your phone if a break-in occurs.
- **Key implementation notes:**
  - **IP allowlist is mandatory:** Tang has no client authentication; an unrestricted public Tang URL would let a thief auto-decrypt `avo` from their own internet connection.
  - **HTTPS in `initramfs`:** Serverless endpoints require HTTPS. `clevis` uses `curl` under the hood, so `https://` works, but you must add an `initramfs-tools` hook to bundle `/etc/ssl/certs/ca-certificates.crt` (and keep the motherboard RTC reasonably accurate).
  - **Dynamic ISP IP caveat:** If your ISP changes your public IP, auto-unlock will fail until the allowlist is updated (pair with Option 1 as fallback).
  - **WireGuard caveat:** Do not rely on a WireGuard tunnel from `avo`'s initramfs as the *only* access control — the WireGuard private key lives unencrypted in initramfs, so a stolen `avo` could still connect from the thief's network unless also restricted by source IP.
- **Cost:** Effectively **$0/month** on serverless free tiers.

---

### 4. Hardware TPM 2.0 Auto-Unlock (`clevis-tpm2` or `systemd-cryptenroll`)

Seals a LUKS keyslot into `avo`'s existing TPM 2.0 (`/dev/tpm0`), bound to boot-integrity PCRs (e.g., PCR 7 for Secure Boot state + firmware config).

- **Automation:** **Fully automatic** (zero-touch, no external device or internet required).
- **Theft protection:** **Moderate (with caveats).**
  - Fully protects against someone pulling the NVMe/HDD and moving it to another PC.
  - Protects against boot tampering (`init=/bin/sh`, live USB) *only if* Secure Boot is enabled, UEFI/BIOS is password-locked, and GRUB/recovery modes are locked down.
  - **Caveat:** If a thief steals the *entire server* and powers it on, it **will** auto-decrypt and boot to the OS login prompt (protected only by Linux/SSH passwords, and weaker against advanced physical attacks like TPM bus sniffing or DMA).
- **Fit for `avo`:** `clevis-tpm2` + `clevis-initramfs` works directly with `initramfs-tools` + GRUB. (`systemd-cryptenroll` requires switching to `dracut`/systemd-initramfs and LUKS2.)
- **Trade-off:** BIOS/UEFI or Secure Boot updates can change PCR values and temporarily fall back to manual passphrase entry until re-bound.

---

### 5. Hybrid: Serverless Tang (IP-Restricted) + `dropbear-initramfs` Fallback (Recommended for Zero-Touch)

Combines **Option 3** and **Option 1**:
- **Normal boots / power outages:** Serverless Tang unlocks `luks_ssd` automatically when `avo` is at your home public IP.
- **Fallback:** If your ISP changes your IP, internet is down, or the serverless endpoint is unreachable, `dropbear-initramfs` lets you SSH in remotely and unlock with your passphrase.
- *(Optional hardening)* Use Clevis Shamir Secret Sharing (`sss`) to require **both** `tpm2` + `tang`, preventing decryption even if someone copies your disk header onto another machine on your home network.

---

## Comparison

| Option | Zero-touch reboot? | Remote unlock? | Safe if *disk* stolen? | Safe if *whole server* stolen? | Safe if *all home HW* stolen? | Works without internet? | Ongoing cost | Setup complexity |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. `dropbear-initramfs`** | No | **Yes** (SSH) | Yes | **Yes** | **Yes** | Yes (on LAN) | $0 | Low |
| **2. Local LAN Tang (`clevis` + `tang`)** | **Yes** | N/A (auto) | Yes | **Yes** (if Tang stays) | **No** (if both stolen) | **Yes** | $0–$15 one-time | Low |
| **3. Serverless Tang + IP Allowlist** | **Yes** | N/A (auto) | Yes | **Yes** | **Yes** | No | ~$0 (free tier) | Medium–High |
| **4. TPM 2.0 (`clevis-tpm2`)** | **Yes** | N/A (auto) | Yes | Partial (boots to OS login) | Partial (boots to OS login) | **Yes** | $0 | Medium |
| **5. Hybrid (Serverless Tang + Dropbear)** | **Yes** | **Yes** (fallback) | Yes | **Yes** | **Yes** | Fallback via LAN SSH | ~$0 (free tier) | Medium–High |

---

## Threat Analysis: What Can an Attacker Do If `avo` Auto-Unlocks?

If an attacker steals the hardware and `avo` is able to auto-unlock `luks_ssd`, they automatically get `storage` as well (since it chains off `/root/luks-keys/storage.key`). Whether they can extract your data depends on the unlock method and their skill level:

### 1. Local Tang (`clevis` + `tang`) — Both `avo` and the Tang Device Stolen

**Attacker difficulty: Trivial (minutes, basic Linux skills).**

Tang has **no client authentication** and **no boot-integrity verification** — it answers recovery requests from any machine on the network:

- **Live USB or moving the disk:** The attacker can boot a live Linux USB on `avo` (or pull the NVMe and plug it into their own laptop), connect it to the stolen Tang device/router, and run `clevis luks unlock`. Tang happily completes the recovery exchange and decrypts the disk.
- **OS passwords, UEFI passwords, and Secure Boot do not help here**, because moving the disk to another machine bypasses `avo`'s firmware and OS entirely.
- *(Mitigation: Binding `tang` + `tpm2` via Clevis `sss` prevents moving the disk to another machine, reducing this scenario to the TPM 2.0 case below.)*

### 2. TPM 2.0 Auto-Unlock (`clevis-tpm2`) — Whole Server Stolen

**Attacker difficulty: Easy to Hard, depending on boot-chain hardening.**

- **Easy attacks (default Debian GRUB + `initramfs-tools` with only PCR 7 bound):**
  - PCR 7 only verifies Secure Boot state and keys — it does **not** measure the kernel command line or the unencrypted `/boot/initrd.img-*`.
  - **GRUB boot edit:** Pressing `e` in GRUB and appending `init=/bin/sh` or `break=bottom` boots the same signed kernel (PCR 7 unchanged), the TPM unseals `luks_ssd`, and the attacker lands in a **root shell** with all data decrypted.
  - **`/boot` tampering:** Pulling the NVMe, modifying the unencrypted initramfs to dump the LUKS key or drop to a shell after `clevis` runs, and booting again leaves PCR 7 unchanged and exposes the data.
  - *Mitigation:* Password-lock UEFI and GRUB, disable initramfs debug shells, and bind additional PCRs covering the kernel command line and initramfs (or use signed Unified Kernel Images / UKIs — though this is harder to maintain with `initramfs-tools` + GRUB).
- **Intermediate attacks (even with Secure Boot + UEFI/GRUB locked down):**
  - **Live OS attack surface:** `avo` boots all the way to the OS with both disks decrypted and mounted, exposing any running services (SSH, Docker containers, Samba, web UIs) on the attacker's network to weak passwords or unpatched vulnerabilities.
  - **Rootfs / disk-swap attacks:** Without tying the TPM policy to the root filesystem identity (e.g., `systemd-cryptsetup` PCR 15 / `systemd-pcrphase`), initramfs can sometimes be tricked into unsealing the key before handing control to an attacker-controlled rootfs.
- **Hardware attacks (skilled attacker, ~$15–$200 in hardware):**
  - **TPM bus sniffing:** If `avo` uses a **discrete** motherboard TPM chip (as opposed to an in-CPU Intel PTT / AMD fTPM), `clevis-tpm2` sends the unsealed key in plaintext over the SPI/LPC bus unless salted/encrypted TPM sessions are used. A ~$15 logic analyzer clipped to the TPM pins captures the key during boot.
  - **RAM / DMA extraction:** Once `avo` auto-unlocks, the LUKS master key sits in RAM and can be extracted via PCIe/M.2 DMA (if IOMMU/DMA protection isn't enforced) or a cold-boot attack.

### Key Takeaway

- **Against a casual thief** who steals the server to wipe and resell it (or steals only the drives): **hardened TPM 2.0** (Secure Boot + locked UEFI/GRUB + initramfs/cmdline PCRs) is generally sufficient — they hit a login prompt and move on.
- **Against an attacker who actively tries to read your data:** any setup that can auto-unlock using only the stolen hardware can be bypassed. To ensure the disks **never unlock at all** once stolen, use **Option 1 (`dropbear-initramfs`)** or **Option 5 (Serverless Tang locked to your home public IP + `dropbear-initramfs` fallback)**.

---

## Summary / Decision Guide

- **Want zero-touch reboots + protection even if all home hardware is stolen** → **Option 5** (Serverless Tang locked to your home public IP + `dropbear-initramfs` fallback). Best when your ISP provides a static or rarely changing public IP.
- **Want maximum security and lowest complexity** (and don't mind SSHing in after a reboot/power outage) → **Option 1** (`dropbear-initramfs`).
- **Want zero-touch reboots with no internet dependency** and accept the lower-probability risk of both devices being stolen together → **Option 2** (Local LAN Tang, e.g., on a hidden/separate device + `dropbear-initramfs` fallback).
- **Want zero extra hardware/cloud and zero-touch reboots**, where OS login protection is sufficient against casual theft → **Option 4** (TPM 2.0 with Secure Boot + UEFI/GRUB lockdown).
