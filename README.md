# TP-Link ER605 v2 → OpenWrt

**From stock firmware to a hardened OpenWrt router — flashing, plus a minimal configuration done entirely through the LuCI web GUI.**

![Hardware](https://img.shields.io/badge/hardware-TP--Link%20ER605%20v2-0ea5e9?style=flat-square)
![OpenWrt](https://img.shields.io/badge/OpenWrt-25.12.4-00b5e2?style=flat-square)
![Target](https://img.shields.io/badge/target-ramips%2Fmt7621-2dd4bf?style=flat-square)
[![License](https://img.shields.io/badge/license-GPL--2.0-64748b?style=flat-square)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)

> **Interactive guide:** <https://nicobm.github.io/er605-v2-openwrt>
>
> The web version includes the password generator (runs 100% in your browser) and the full, step-by-step GUI configuration. It is bilingual: English by default, with a Spanish toggle.
>
> This README is the condensed version.

This repository is intentionally minimalist: **only the settings that change are documented. Everything not mentioned is fine on its defaults.**

| Part | What it covers | SSH required |
|---|---|---|
| **1. Flashing** | Replace the stock TP-Link firmware with OpenWrt. Specific to the ER605 v2 hardware. | Yes, once |
| **2. GUI configuration** | Closed firewall, encrypted DNS (DoH), AdBlock, WireGuard, and NTP with NTS. | No |

---

## Contents

- [Part 1 — Flashing OpenWrt](#part-1--flashing-openwrt)
  - [Requirements](#requirements)
  - [Before you start](#before-you-start)
  - [Firmware compatibility](#firmware-compatibility)
  - [Password generation](#password-generation)
  - [Flash steps](#flash-steps)
  - [Back to stock](#back-to-stock)
- [Part 2 — Minimal GUI configuration](#part-2--minimal-gui-configuration)
  - [1. Password](#1-password)
  - [2. Firmware online checking](#2-firmware-online-checking)
  - [3. Firewall: WAN → DROP](#3-firewall-wan--drop)
  - [4. Disable ping](#4-disable-ping)
  - [5. Hardware flow offloading](#5-hardware-flow-offloading)
  - [6. Disable IPv6](#6-disable-ipv6)
  - [7. DNS over HTTPS](#7-dns-over-https)
  - [8. AdBlock](#8-adblock)
  - [9. DDNS](#9-ddns)
  - [10. WireGuard](#10-wireguard)
  - [11. NTP with NTS](#11-ntp-with-nts)
- [Credits and license](#credits-and-license)

---

## Part 1 — Flashing OpenWrt

> This is the only part that needs a PC and SSH, and only once. The whole configuration in Part 2 is done through the LuCI web GUI.

### Requirements

- ER605 v2 running firmware **≤ 2.2.5** (2.2.6+ is locked; downgrade is not possible).
- A Linux PC, an ethernet cable, and `ssh`, `curl`, `python3`, `md5sum`.

### Before you start

> [!WARNING]
> **Keep the WAN disconnected the whole time.** If the router reaches the internet, TP-Link requires an online-signed token and the locally generated password stops working.

> [!CAUTION]
> **There is no factory recovery after flashing.** Back up the MTD partitions first (see the full guide). Without that backup, restoring stock requires soldering a UART serial console.

> [!CAUTION]
> **A power loss can brick the router.** Use a stable power source (a UPS if you have one) and do not unplug anything during the process.

### Firmware compatibility

The hardware revision (V2.0, V2.20, etc.) does **not** matter; only the firmware version does.

| Firmware | Status | Root access |
|---|---|---|
| ≤ 2.0.1 | ✅ Works | Direct root login with the "root password" |
| 2.1.1 – 2.2.5 | ✅ Works | GUI login + `enable` + `debug` + CLI debug password |
| 2.2.6 | ❌ Locked | Local password generator patched out |
| 2.3.0 – 2.3.3 | ❌ Locked | RSA-signed tokens + anti-rollback |

### Password generation

Passwords are derived from the router's MAC address (format `AA:BB:CC:DD:EE:FF`, uppercase). The generator in the HTML computes them in your browser; nothing is sent anywhere.

| Password | Formula |
|---|---|
| Root | `md5(MAC + username)` → first 16 chars |
| CLI debug (fw ≤ 2.1.2) | `md5(MAC + "admin")` → first 16 chars |
| CLI debug (fw 2.2.x) | `md5(MAC + "admin" + MAC + "admin")` → first 16 chars |

### Flash steps

#### 1. Download everything (with internet)

```bash
mkdir -p ~/er605_flash && cd ~/er605_flash
curl -o openwrt-initramfs-compact.bin https://raw.githubusercontent.com/chill1Penguin/er605v2_openwrt_install/main/openwrt-initramfs-compact.bin
curl -LO https://downloads.openwrt.org/releases/25.12.4/targets/ramips/mt7621/openwrt-25.12.4-ramips-mt7621-tplink_er605-v2-squashfs-sysupgrade.bin
```

For the flash script, the full guide ships a safer POSIX rewrite (validates the image, verifies every write byte by byte, and asks for confirmation). As an alternative, you can use the original script:

```bash
curl -o er605v2_write_initramfs.sh https://raw.githubusercontent.com/chill1Penguin/er605v2_openwrt_install/main/er605v2_write_initramfs.sh
chmod +x er605v2_write_initramfs.sh
```

Verify the initramfs:

```bash
md5sum openwrt-initramfs-compact.bin
# expected: e06dd6da68b739b2544931a0203292db
```

#### 2. Disconnect WAN and verify the firmware

Connect the PC to a LAN port and confirm firmware ≤ 2.2.5 at <http://192.168.0.1>.

#### 3. Enable SSH

**System Tools → Diagnostics → Remote Assistance**.

#### 4. Connect over SSH

The ER605's SSH server uses legacy algorithms that modern distributions block by default:

```bash
ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 -o HostKeyAlgorithms=+ssh-rsa -c aes128-ctr admin@192.168.0.1
```

Then run `enable`, then `debug`, and paste the CLI debug password to get a root shell.

#### 5. Back up the MTD partitions

**Strongly recommended.** Network methods (netcat) are documented in the full guide.

#### 6. Serve the files and flash

From your PC, serve the downloaded files:

```bash
cd ~/er605_flash && python3 -m http.server 8080
```

On the router, pull the files and flash:

```bash
cd /tmp
wget http://YOUR_PC_IP:8080/er605v2_write_initramfs.sh
wget http://YOUR_PC_IP:8080/openwrt-initramfs-compact.bin
chmod +x er605v2_write_initramfs.sh
./er605v2_write_initramfs.sh openwrt-initramfs-compact.bin
reboot
```

> [!CAUTION]
> This is the point of no return. Do not cut the power during the flash.

#### 7. OpenWrt installer

Open <http://192.168.1.1> (the IP changed from `192.168.0.1`), click **Adjust UBI Layout** if needed, upload the **25.12.4** sysupgrade with **"Keep settings" unchecked**, and flash.

After the reboot, LuCI is available at <http://192.168.1.1>. Log in as `root`.

### Back to stock

The restore command depends on **how the backup was made** (`ubiformat` vs `mtd write`). Using the wrong one can destroy the NAND bad-block table and brick the router. Check the [MTD backup documentation](https://github.com/chill1Penguin/er605v2_openwrt_install/blob/main/MTD_backup/README.md) before restoring.

---

## Part 2 — Minimal GUI configuration

With OpenWrt running and LuCI at <http://192.168.1.1>, these are the only settings to change. **Everything here is done in the web GUI — no SSH, no CLI.**

### 1. Password

Log in as `root` and change the router password.

### 2. Firmware online checking

Turn off the online firmware check.

### 3. Firewall: WAN → DROP

**Network → Firewall → Zones** → the `wan` zone → **Input: drop** (it ships as `reject`).

### 4. Disable ping

**Network → Firewall → Traffic Rules** → **Allow-Ping** → disable.

### 5. Hardware flow offloading

This is **not** a traffic rule, it is a single checkbox: **Network → Firewall → General Settings** → under **Routing/NAT Offloading**, tick **Software flow offloading** and then **Hardware flow offloading** (the hardware option only unlocks once software is on).

Software offloading puts established connections on a kernel fastpath, but the CPU still moves the packets. Hardware offloading hands them to the MT7621's packet engine (PPE) instead — same throughput, far less CPU. On this router both reach ~600 Mbps (vs ~100 Mbps with no offloading), so hardware wins on efficiency.

Neither caveat applies here: it does not accelerate WireGuard (the CPU still encrypts the tunnel), and it is incompatible with SQM/QoS.

### 6. Disable IPv6

IPv6 is not used, so remove it in two places:

- **Network → Interfaces** → delete the `wan6` interface (the IPv6 interface on WAN).
- **Network → Interfaces → LAN → Edit → DHCP Server → IPv6 Settings**: set `RA-Service` to `disabled` and `DHCPv6-Service` to `disabled`.

The LAN stops handing out IPv6 addresses and the router runs IPv4-only.

### 7. DNS over HTTPS

In **System → Software**, install `luci-app-https-dns-proxy`. It ships with two instances, **Cloudflare** and **Google**; we delete both and use **AdGuard DNS** instead.

**Replace the default instances with AdGuard DNS:**

1. **Services → HTTPS DNS Proxy** → in **Instances**, click **Delete** on the `Cloudflare (Standard)` row, then on the `Google (Standard)` row (if present).
2. Click **Add** and set:

```text
Provider        AdGuard
Variant         Default (Blocks ads and trackers)
Bootstrap DNS   94.140.14.140, 94.140.14.141, 2a10:50c0::1:ff, 2a10:50c0::2:ff
Listen Address  127.0.0.1
Listen Port     5053
```

3. **Save & Apply**. The router's DNS now leaves encrypted to AdGuard.

> **Add autofills; Edit does not.** Clicking **Add** and picking `AdGuard` makes LuCI fill the AdGuard IPs automatically — the values above are there so you can verify them. But if you *edit* an existing Cloudflare/Google instance and just switch the **Provider** dropdown, only the resolver URL changes and **Bootstrap DNS** keeps the old IPs; replace them by hand.

The four bootstrap IPs are AdGuard's **non-filtering** pair on purpose: `https-dns-proxy` only uses them for the plaintext lookup of `dns.adguard-dns.com`. Your clients' queries never go there — they go through DoH to the endpoint selected by the variant:

| Variant | DoH endpoint | Filters |
|---|---|---|
| Default | `https://dns.adguard-dns.com/dns-query` | Ads + trackers |
| Unfiltered | `https://unfiltered.adguard-dns.com/dns-query` | Nothing |
| Family | `https://family.adguard-dns.com/dns-query` | Ads + trackers + adult content + Safe Search |

> The **Default** variant already blocks ads and trackers in AdGuard's cloud with zero RAM cost. If you keep `adblock-fast` with Hagezi Pro (section 8), pick **Unfiltered** so all filtering lives in one place — or skip section 8 and let AdGuard do the filtering. **Family** adds parental filtering.

**Configure the service, not the instance.** Stay on **Services → HTTPS DNS Proxy** and open the **Service Options** tab. **Global Instance Options** only holds per-instance defaults (listen address, user, timeouts, HTTP/3) — the DNS hijacking switch is not there. Set:

```text
Update DNSMASQ Config on Start/Stop   Update all configs
Force Router DNS                      Force Router DNS server to all local devices
Canary Domains iCloud                 Force Router DNS server to all local devices
Canary Domains Mozilla                Force Router DNS server to all local devices
```

**Save & Apply**. `Force Router DNS` closes the hardcoded-DNS hole: a LAN client that ignores DHCP and uses `8.8.8.8` is redirected to the router instead of bypassing the filter. It only applies to the `lan` interface by default.

> If you only see HTTP/3, resolver IP family, Run As User and timeouts, you are in **Global Instance Options**. Go back to the **Service Options** tab.

**Remove the stale DNS forward (`127.0.0.1#5054`).** OpenWrt 25.12 split the old **DHCP and DNS** page: DHCP now lives under **Network → DHCP**, and the resolver under **Network → DNS**. Go to **Network → DNS** → the dnsmasq **Default instance** → **Forwards** tab. Under **DNS Forwards**, keep only:

```text
127.0.0.1#5053
/mask.icloud.com/
/mask-h2.icloud.com/
/use-application-dns.net/
```

The three `/domain/` entries are the canary domains you just enabled; keep them. If `127.0.0.1#5054` is still listed, delete it — that was Google's port. With the Google instance gone, nothing listens on 5054, so dnsmasq waits for a timeout before falling back to 5053: DNS feels slow and fails intermittently. **Save & Apply**.

> **A dead forward is worse than no forward.** Deleting a DoH instance does not remove its dnsmasq forward. Check **Network → DNS → Forwards** every time you delete one. Verify with `uci show dhcp | grep server`: only `127.0.0.1#5053` and the canary domains should remain.

**Then make it exclusive.** By default the WAN still injects the ISP's plaintext DNS, so some queries leak unencrypted. Go to **Network → Interfaces → WAN → Edit → Advanced Settings** and untick **Use DNS servers advertised by peer**. The router now only forwards to the encrypted proxy.

### 8. AdBlock

Install `luci-app-adblock-fast` → enable the service → pick **Hagezi Pro**.

To make it run faster, also install these packages from **System → Software**: `gawk`, `grep`, `sed`, and `coreutils-sort`.

### 9. DDNS

Needed by WireGuard. Install `luci-app-ddns` and configure it under **Services → Dynamic DNS**:

```text
name              myddns
service provider  duckdns.org   (from the list, not custom)
lookup hostname   YOURNAME.duckdns.org
domain            YOURNAME       (just the subdomain)
username          YOURNAME.duckdns.org   (LuCI won't accept empty; duckdns ignores it)
password          <your duckdns token>
HTTPS             on
```

### 10. WireGuard

Install `luci-proto-wireguard` and add an interface under **Network → Interfaces → Add**:

```text
Name wg0 · Protocol WireGuard VPN · Generate a new key pair (only this once)
Listen Port 53320 · IP address 10.8.0.1/24
```

#### The `vpn` zone

**Firewall → Zones**:

```text
input                      drop
output                     accept
intra-zone forward         reject
masquerading               on
MSS clamping               on
covered networks           wg0
allow forward to dest      wan
```

Peers reach the internet but cannot see the LAN.

If you delete the WireGuard interface you must add wg0 again to the covered networks.

#### Firewall rules

- **Traffic Rule — DNS for the peers:** `Allow-VPN-DNS`, source `vpn`, destination zone Device (input), protocol TCP+UDP, destination port `53`.
- **Traffic Rule — open the WG port:** `Allow-WireGuard`, source `wan`, destination Device (input), protocol only UDP, destination port `53320`.

#### Peers

One peer per device:

- Generate a key pair + preshared key **for the peer only**.
- Allowed IPs: `10.8.0.2/32`, then `10.8.0.3/32`, and so on — always `/32`.
- **Generate configuration → QR.** In the phone app, set **DNS Servers** to `10.8.0.1` (the tunnel IP, **not** `192.168.1.1`).

Restart wg0 interface after adding peers

### 11. NTP with NTS

Install `luci-app-chrony` and `chrony-nts`. Create a server for `time.cloudflare.com` with `iburst` and `nts` enabled, delete the default `pool`, and in **System → Startup** disable `sysntpd`.

---

## Credits and license

Flashing part based on [chill1Penguin/er605v2_openwrt_install](https://github.com/chill1Penguin/er605v2_openwrt_install). Licensed under [GPL-2.0](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).
