# MikroTik RouterOS Upgrade Guide (v6.49.x → v7)

Guide for upgrading a MikroTik router from RouterOS **v6.49.x** to the latest **RouterOS v7**, updating companion firmware, and automating future updates.

> **Tip:** Perform major upgrades over a wired **Ethernet** connection rather than Wi-Fi so you don't lose access mid-upgrade.

---

## Connecting to the Terminal

All RouterOS management interfaces (WebFig, SSH, WinBox, and the built-in Terminal) use the **same username and password** (managed under **System → Users**).

1. **WebFig built-in Terminal (no extra tools):** Click **Terminal** in the top-right bar of WebFig (next to **Quick Set** and **WebFig**).
2. **SSH from your computer:**
   ```bash
   ssh admin@<router-ip>
   ```
   *(Replace `<router-ip>` with your router's IP, e.g. `192.168.88.1`, and `admin` with your username. SSH is enabled by default under **IP → Services**. You can also add SSH public keys under **System → Users → SSH Keys**.)*
3. **WinBox:** Connect by IP or **MAC address** (useful if IP networking breaks), then click **New Terminal** in the left menu.
4. **Serial console / MAC-Telnet** *(fallback if IP/SSH isn't reachable)*: Use a serial console cable (on models with a console port) or `mactelnet` on Linux / WinBox MAC connection.

---

## 1. Check Hardware Resources (RAM & Storage)

RouterOS v7 requires **at least 64 MB of RAM** (and be cautious on older 16 MB flash devices with tight free space).

- **WebFig:** Go to **System → Resources** and check **Total Memory** (RAM) and **Total HDD Size** (flash storage).
- **Terminal:**
  ```routeros
  /system resource print
  ```
  Look at `total-memory` and `total-hdd-space` (and `free-hdd-space`).

---

## 2. Back Up Before Upgrading

Create both a binary backup and a plaintext configuration export:

```routeros
/system backup save name=v6-backup
/export file=v6-config
```

Then open **Files** in WebFig and **download both files to your computer**.

---

## 3. Upgrade RouterOS (Two-Hop Path)

Upgrading from v6 to the latest v7 goes through **v7.12.1** as a bridge release so MikroTik can convert your v6 configuration and handle the v7.13+ wireless package split cleanly.

### Step A: Jump from v6.49.x to v7.12.1 (`upgrade` channel)

On v6, the `stable` channel stays on v6. Switch to the `upgrade` channel to move to v7.12.1.

- **WebFig:** **System → Packages → Check For Updates** → set **Channel** to `upgrade` → click **Check For Updates** → **Download&Install**.
- **Terminal:**
  ```routeros
  /system package update set channel=upgrade
  /system package update check-for-updates
  /system package update install
  ```

The router downloads v7.12.1, reboots, and runs a one-time v6 → v7 configuration conversion.

### Step B: Upgrade from v7.12.1 to Latest v7 (`stable` or `long-term`)

Once back online on v7.12.1, switch back to `stable` (or `long-term`) and update again:

- **WebFig:** **System → Packages → Check For Updates** → set **Channel** to `stable` → click **Check For Updates** → **Download&Install**.
- **Terminal:**
  ```routeros
  /system package update set channel=stable
  /system package update check-for-updates
  /system package update install
  ```

---

## 4. Update RouterBOOT (Bootloader Firmware)

After upgrading RouterOS, update the RouterBOARD firmware to match:

- **WebFig:** **System → RouterBOARD → Upgrade**, then **System → Reboot**.
- **Terminal:**
  ```routeros
  /system/routerboard/print
  /system/routerboard/upgrade
  /system/reboot
  ```

---

## 5. What Else to Update Besides RouterOS

- **Extra packages** (`wireless` / `wifi-qcom`, `container`, `zerotier`, `user-manager`, etc.) — updated automatically alongside RouterOS via `/system/package/update`.
- **PoE-out controller firmware** *(only on devices with PoE-out ports, e.g. hEX PoE, RB5009UPr, PoE switches)*:
  ```routeros
  /interface/ethernet/poe/settings/print
  /interface/ethernet/poe/settings/upgrade
  ```
- **LTE/5G modem firmware** *(only on cellular models like Chateau, SXT LTE, LHG LTE)*:
  ```routeros
  /interface/lte/firmware-upgrade lte1 upgrade=yes
  ```
- **Root CA certificates** *(only if using DNS-over-HTTPS, HTTPS `/tool/fetch` with certificate checks, or container registries)* — periodically re-import the Mozilla CA bundle (`cacert.pem`).

---

## 6. Automating Updates

### A. Auto-Upgrade RouterBOOT (Built-in)

Enable automatic bootloader upgrades so RouterBOOT always stays in sync after a RouterOS update (triggers one extra reboot after an OS update):

```routeros
/system/routerboard/settings/set auto-upgrade=yes
```

### B. Auto-Update RouterOS (via Scheduler)

RouterOS doesn't have a built-in auto-update toggle, but you can schedule it with **System → Scheduler** (example: every Sunday at 03:00):

```routeros
/system/package/update/set channel=stable

/system/scheduler/add name="auto-update-routeros" \
    start-time=03:00:00 interval=7d \
    on-event=":delay 10s; \
      /system/package/update/check-for-updates; \
      :delay 5s; \
      :if ([/system/package/update/get status] = \"New version is available\") do={ \
        /system/backup/save name=pre-auto-update; \
        /system/package/update/install; \
      }"
```

### Caveats for Unattended Updates

- Unattended upgrades on your main router carry a small risk (an unexpected reboot or a buggy release breaking WAN/Wi-Fi).
- Safer alternatives:
  1. Track the `long-term` channel on a weekly off-hours schedule.
  2. **Auto-notify only:** Keep the scheduler checking for updates and send an email/Telegram/ntfy notification instead of running `install`, then trigger the update manually when you're at home.

---

## 7. Post-Upgrade Checks & Rollback

- Standard LAN setups (DHCP, NAT, firewall, bridges, VLANs) convert automatically.
- Verify **OSPF, BGP, routing filters, policy-based routing, and custom scripts** if you use them, as v7 changed routing syntax.
- Verify **Wi-Fi interfaces** are active after upgrading past v7.13 (where wireless drivers were split into separate packages).
- If a major upgrade fails to boot, you can recover or roll back to v6 using **Netinstall** and your downloaded `v6-backup` / `v6-config` files.
