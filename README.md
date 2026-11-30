# Lenovo V310-14ISK Hackintosh (OpenCore) — macOS Sequoia

![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.8.1-blue?logo=apple)
![Bootloader](https://img.shields.io/badge/OpenCore-1.0.x-brightgreen)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro15,2-orange)
![BIOS](https://img.shields.io/badge/BIOS-0ZCN52WW-lightgrey)

**Language / Bahasa:** [🇮🇩 Bahasa Indonesia](#indonesia) • [🇬🇧 English](#english)

![About This Mac — Lenovo V310-14ISK macOS Sequoia 15.8.1](assets/about-this-mac.jpg)

---

<a id="indonesia"></a>
## 🇮🇩 Bahasa Indonesia

Konfigurasi **OpenCore EFI** siap pakai untuk **Lenovo V310-14ISK (Model `80SX`)** menjalankan **macOS Sequoia 15.8.1** (dual-boot lancar dengan Windows di SSD internal).

> [!IMPORTANT]
> **WAJIB generate SMBIOS sendiri sebelum dipakai!**
> `SystemSerialNumber`, `MLB`, `SystemUUID`, dan `ROM` di `EFI/OC/config.plist` repo ini sengaja diisi **placeholder** demi keamanan. Jangan pernah login Apple ID / iCloud sebelum mengisi serial unik milik sendiri menggunakan [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).

### Spesifikasi Hardware

| Komponen | Spesifikasi | Catatan |
| :--- | :--- | :--- |
| **Laptop** | Lenovo V310-14ISK (`80SX`) | BIOS `0ZCN52WW` (InsydeH2O) |
| **CPU** | Intel Core i5-6200U (Skylake, 2.4 GHz, 2C/4T) | Power Management aktif & di-tuning (`SSDT-PLUG` + `CpuTscSync` + `CPUFriend` LFM 800 MHz / EPP `0x40` / Perf-Bias `0x03`) |
| **RAM** | 8 GB (2×4 GB Dual-Channel) 2133 MHz DDR4 | Terdeteksi normal |
| **iGPU** | Intel HD Graphics 520 (`8086:1916`) | Spoof Kaby Lake (`0x5916` / `0x591B0000`), Metal 3, 1536 MB VRAM + `rps-control`, HW Decode H.264/HEVC |
| **dGPU** | AMD Radeon R5 M330 (`1002:6660`) | Dimatikan di macOS via `SSDT-dGPU-Off.aml` + `-wegnoegpu` (normal di Windows) |
| **Audio** | Realtek ALC236 (`8086:9D70`) | `AppleALC.kext` dengan `layout-id = 3` |
| **Wi-Fi** | Intel Dual Band Wireless-AC 3165 (`8086:3166`) | `AirportItlwm.kext` v2.4.0 (Sequoia) |
| **Bluetooth** | Intel Wireless Bluetooth (`8087:0A2A`) | `IntelBluetoothFirmware` + `IntelBTPatcher` + `BlueToolFixup` |
| **Ethernet** | Realtek PCIe GBE RTL8168/8111 (`10EC:8168`) | `RealtekRTL8111.kext` |
| **Trackpad & Keyboard** | Synaptics PS/2 (`SYN2B6E`) + PS/2 Keyboard | `VoodooPS2Controller.kext` |
| **Storage** | Samsung SSD 860 EVO 500GB (SATA AHCI) | Dual-boot macOS Sequoia + Windows (`SetApfsTrimTimeout = 0` siap TRIM) |

### Status Fitur

#### ✅ Berjalan Lancar (Working)
- **Grafis Intel HD 520 Full QE/CI & Metal 3** (akselerasi penuh, 1536 MB VRAM, `rps-control` aktif untuk scaling clock 300–1000 MHz, Hardware Video Decode H.264 & HEVC via VideoToolbox)
- **External Display via HDMI** (output layar eksternal HDMI berjalan normal)
- **Brightness Control** (tombol naik/turun kecerahan & slider via `SSDT-PNLF.aml` Acidanthera + `BrightnessKeys.kext`)
- **Audio** (speaker internal, mikrofon, headphone jack via `AppleALC`, `layout-id = 3`)
- **Wi-Fi** (Intel AC 3165 via `AirportItlwm.kext` 2.4.0 native menu Wi-Fi macOS)
- **Bluetooth** (pairing & perangkat Bluetooth berjalan normal)
- **Ethernet LAN** (Realtek RTL8111/8168)
- **Trackpad & Keyboard** (tap-to-click, scroll 2 jari, tombol fungsi kecerahan)
- **Sleep & Wake** (tidak instant wake lagi berkat `SSDT-GPRW.aml` + patch `GPRW → XPRW` + `acpi-wake-type` + `CpuTscSync.kext`)
- **Indikator Baterai & CPU Power Management Optimal** (`SMCBatteryManager` + `ECEnabler` + `SSDT-PLUG` + **`CPUFriend` & `CPUFriendDataProvider`** custom untuk i5-6200U: LFM `800 MHz`, EPP `0x40` *Balanced Performance*, Perf-Bias `0x03`, Turbo penuh 2.8 GHz)
- **Penghematan Daya dGPU** (`SSDT-dGPU-Off.aml` memutus daya AMD Radeon R5 M330 khusus di macOS via `\_SB.PCI0.RP01.PEGP._OFF`; di Windows tetap aktif normal)
- **Dual-Boot Windows + macOS** dengan tampilan GUI OpenCanopy (`Acidanthera\GoldenGate`) ber-background **hitam pekat (`#000000`)** dan booting bersih tanpa verbose (`-wegnoegpu TSC_sync_margin=0`)

#### ⚠️ Catatan / Tidak Didukung
- **AMD Radeon R5 M330 (dGPU)** — tidak didukung macOS; sengaja dinonaktifkan lewat ACPI agar baterai awet dan suhu tetap adem.
- **AirDrop / Continuity / Handoff / Sidecar / Wi-Fi Hotspot (Internet Sharing via Wi-Fi)** — keterbatasan kartu Wi-Fi Intel (`AirportItlwm`).
- **Fingerprint Sensor (`Synaptics 138A:0011`)** — tidak didukung macOS.
- **USB Port Mapping** — masih memakai `UTBDefault.kext`; untuk hasil paling optimal disarankan membuat `UTBMap.kext` khusus sesuai port fisik laptop masing-masing dengan [USBToolBox](https://github.com/USBToolBox/tool).
- **SD Card Reader (`Realtek 0BDA:0129`)** — belum diuji penuh.

### Isi EFI

#### ACPI (`EFI/OC/ACPI/`)
| File | Fungsi |
| :--- | :--- |
| `SSDT-EC.aml` | Embedded Controller fix untuk macOS |
| `SSDT-PLUG.aml` | Native Intel XCPM CPU Power Management |
| `SSDT-PNLF.aml` | Kontrol kecerahan layar (Acidanthera Skylake PWM) |
| `SSDT-HPET.aml` | Fix konflik IRQ (`HPET _CRS → XCRS`, `RTC IRQ 8`, `TIMR IRQ 0`) |
| `SSDT-GPRW.aml` | Fix Sleep Instant Wake (`GPRW → XPRW` untuk `XHC_`/`GLAN`/`XDCI`/`HDAS`) |
| `SSDT-dGPU-Off.aml` | Mematikan dGPU AMD R5 M330 di ACPI (`\_SB.PCI0.RP01.PEGP._OFF`, hanya macOS) |
| `SSDT-SBUS.aml` & `SSDT-MCHC.aml` | Dukungan SMBus & Memory Controller |
| `SSDT-USBX.aml` | Properti daya USB untuk laptop |
| `SSDT-XOSI.aml` | Simulasi `_OSI` Windows untuk kompatibilitas perangkat ACPI (`_OSI → XOSI`) |

#### Kexts (`EFI/OC/Kexts/`)
`Lilu` (1.7.3), `CPUFriend` (1.3.0), `CPUFriendDataProvider` (custom i5-6200U: LFM 800 MHz, EPP `0x40`, Perf-Bias `0x03`), `CpuTscSync` (1.1.2 — fix kernel panic *Non-monotonic time* di Skylake/Sequoia), `VirtualSMC` (1.3.9), `SMCProcessor` (1.3.9), `SMCBatteryManager` (1.3.9), `ECEnabler` (1.0.6), `WhateverGreen` (1.7.2), `AppleALC` (1.9.9), `BrightnessKeys` (1.0.4), `RealtekRTL8111` (2.4.2), `VoodooPS2Controller` (2.3.8), `USBToolBox` (1.2.0), `UTBDefault` (1.0), `AirportItlwm` (2.4.0), `BlueToolFixup` (2.7.3), `IntelBTPatcher` (2.5.0), `IntelBluetoothFirmware` (2.5.0).

### Pengaturan BIOS

Masuk BIOS (tekan `F2` / tombol Novo saat menyala) dan pastikan pengaturan berikut:
- **Boot Mode**: `UEFI` (bukan Legacy)
- **Secure Boot**: `Disabled`
- **Fast Boot**: `Disabled`
- **SATA Controller Mode**: `AHCI`
- **Intel Virtualization Technology**: `Enabled`

### Cara Pakai

#### 1. Generate SMBIOS Unik (Wajib)
1. Download [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) dan buka `EFI/OC/config.plist` menggunakan [ProperTree](https://github.com/corpnewt/ProperTree).
2. Generate SMBIOS untuk model **`MacBookPro15,2`**, lalu isi nilai berikut di `PlatformInfo → Generic`:
   - `SystemSerialNumber`
   - `MLB`
   - `SystemUUID`
   - `ROM` *(isi dengan 6-byte MAC address Ethernet laptop Anda, tanpa titik dua)*

#### 2. Boot dari USB Installer
1. Buat USB installer macOS Sequoia (Recovery atau Full Installer).
2. Salin seluruh folder **`EFI/`** dari repo ini ke partisi EFI (FAT32) di flashdisk.
3. Boot dari flashdisk.
   > **Tips Boot Picker:** `HideAuxiliary` aktif (`true`) supaya tampilan picker rapi. Tekan tombol **`Spasi`** di menu OpenCore untuk memunculkan **Recovery**, **Installer**, dan **Reset NVRAM**.
4. Lakukan instalasi macOS Sequoia ke partisi APFS di SSD seperti biasa.

> **Tips Mode Verbose (`-v`) & Boot Bersih:**
> `boot-args` bawaan sudah dibersihkan menjadi `-wegnoegpu TSC_sync_margin=0` (tanpa `-v debug=0x100 keepsyms=1`) agar tampil logo Apple bersih saat boot dan menghemat Wired RAM. Jika sedang troubleshooting, tambahkan kembali `-v debug=0x100 keepsyms=1` di `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`.

### Langkah Post-Install (Setelah Masuk macOS)

1. **Optimasi Sleep (`pmset`)** — Buka **Terminal** di macOS dan jalankan sekali agar fitur sleep bawaan Mac tidak menyebabkan instant wake:
   ```bash
   sudo pmset -a hibernatemode 0
   sudo pmset -a standby 0
   sudo pmset -a autopoweroff 0
   sudo pmset -a powernap 0
   sudo pmset -a proximitywake 0
   sudo pmset -a tcpkeepalive 0
   ```
   Cek juga **System Settings → Battery → Options** → ubah **Wake for network access** ke **Never** (jika tersedia).
2. **Aktifkan TRIM SSD *(Opsional)*** — `Kernel → Quirks → SetApfsTrimTimeout` sudah disetel ke `0` di `config.plist` (aman untuk Samsung SSD 860 EVO agar tidak memperlambat boot APFS), jadi TRIM dapat diaktifkan dengan `sudo trimforce enable`.
3. **Aktifkan Tap-to-Click Trackpad** — Buka **System Settings → Trackpad → Point & Click**, lalu aktifkan **Tap to click**.
4. **Jika Wi-Fi Gagal Konek ke Router dengan MAC Filter** — macOS Sequoia mengaktifkan **Private Wi-Fi Address** (MAC acak) secara default. Buka **System Settings → Wi-Fi** → klik **Details...** di jaringan Wi-Fi Anda → ubah **Private Wi-Fi Address** ke **Off**.
5. **Pindahkan EFI ke SSD Internal (Boot Tanpa Flashdisk)**:
   - Mount partisi EFI SSD internal *(jangan hapus folder `EFI/Microsoft` jika dual-boot Windows!)*.
   - Salin folder `EFI/OC` ke partisi EFI SSD, dan ganti `EFI/BOOT/BOOTx64.efi` *(backup file lama jika perlu)*.
   - Buka `config.plist` di SSD dan ubah `Misc → Boot → LauncherOption` dari `Disabled` menjadi **`Full`** agar BIOS Lenovo otomatis mendaftarkan entri boot **OpenCore**.
   - Restart, tekan **`Spasi`** di menu OpenCore → pilih **Reset NVRAM**, lalu boot macOS.

---

<a id="english"></a>
## 🇬🇧 English

Ready-to-use **OpenCore EFI** configuration for the **Lenovo V310-14ISK (Model `80SX`)** running **macOS Sequoia 15.8.1** (smooth dual-boot with Windows on internal SSD).

> [!IMPORTANT]
> **You MUST generate your own SMBIOS before using this EFI!**
> `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` in `EFI/OC/config.plist` are intentionally replaced with **placeholders** for security. Never sign in to Apple ID / iCloud without generating your own unique values using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).

### Hardware Specifications

| Component | Specification | Notes |
| :--- | :--- | :--- |
| **Laptop** | Lenovo V310-14ISK (`80SX`) | BIOS `0ZCN52WW` (InsydeH2O) |
| **CPU** | Intel Core i5-6200U (Skylake, 2.4 GHz, 2C/4T) | Tuned Native Power Management (`SSDT-PLUG` + `CpuTscSync` + `CPUFriend` LFM 800 MHz / EPP `0x40` / Perf-Bias `0x03`) |
| **RAM** | 8 GB (2×4 GB Dual-Channel) 2133 MHz DDR4 | Detected properly |
| **iGPU** | Intel HD Graphics 520 (`8086:1916`) | Kaby Lake spoof (`0x5916` / `0x591B0000`), Metal 3, 1536 MB VRAM + `rps-control`, H.264/HEVC HW Decode |
| **dGPU** | AMD Radeon R5 M330 (`1002:6660`) | Disabled in macOS via `SSDT-dGPU-Off.aml` + `-wegnoegpu` (works normally in Windows) |
| **Audio** | Realtek ALC236 (`8086:9D70`) | `AppleALC.kext` with `layout-id = 3` |
| **Wi-Fi** | Intel Dual Band Wireless-AC 3165 (`8086:3166`) | `AirportItlwm.kext` v2.4.0 (Sequoia) |
| **Bluetooth** | Intel Wireless Bluetooth (`8087:0A2A`) | `IntelBluetoothFirmware` + `IntelBTPatcher` + `BlueToolFixup` |
| **Ethernet** | Realtek PCIe GBE RTL8168/8111 (`10EC:8168`) | `RealtekRTL8111.kext` |
| **Trackpad & Keyboard** | Synaptics PS/2 (`SYN2B6E`) + PS/2 Keyboard | `VoodooPS2Controller.kext` |
| **Storage** | Samsung SSD 860 EVO 500GB (SATA AHCI) | Dual-boot macOS Sequoia + Windows (`SetApfsTrimTimeout = 0` TRIM-ready) |

### Feature Status

#### ✅ What Works
- **Intel HD Graphics 520 Full QE/CI & Metal 3** (full hardware acceleration, 1536 MB VRAM, `rps-control` enabled for 300–1000 MHz GPU scaling, H.264 & HEVC Hardware Video Decode via VideoToolbox)
- **External Display via HDMI** (external HDMI monitor output works properly)
- **Brightness Control** (brightness keys & slider via Acidanthera `SSDT-PNLF.aml` + `BrightnessKeys.kext`)
- **Audio** (internal speakers, microphone, 3.5mm headphone jack via `AppleALC`, `layout-id = 3`)
- **Wi-Fi** (Intel AC 3165 via `AirportItlwm.kext` 2.4.0 with native macOS Wi-Fi menu)
- **Bluetooth** (pairing & Bluetooth devices work normally)
- **Ethernet LAN** (Realtek RTL8111/8168)
- **Trackpad & Keyboard** (tap-to-click, 2-finger scroll, brightness function keys)
- **Sleep & Wake** (no instant wake thanks to `SSDT-GPRW.aml` + `GPRW → XPRW` patch + `acpi-wake-type` + `CpuTscSync.kext`)
- **Battery Indicator & Tuned CPU Power Management** (`SMCBatteryManager` + `ECEnabler` + `SSDT-PLUG` + custom **`CPUFriend` & `CPUFriendDataProvider`** for i5-6200U: LFM `800 MHz`, EPP `0x40` *Balanced Performance*, Perf-Bias `0x03`, full 2.8 GHz Turbo)
- **dGPU Power-Off in ACPI** (`SSDT-dGPU-Off.aml` cuts physical power to the AMD Radeon R5 M330 in macOS via `\_SB.PCI0.RP01.PEGP._OFF` for better battery life & lower temperatures; remains fully functional in Windows)
- **Dual-Boot Windows + macOS** with OpenCanopy GUI (`Acidanthera\GoldenGate`) on a **pure black (`#000000`) background** and clean non-verbose boot (`-wegnoegpu TSC_sync_margin=0`)

#### ⚠️ Notes / Not Working
- **AMD Radeon R5 M330 (dGPU)** — unsupported in macOS; intentionally powered off via ACPI to save battery and reduce heat.
- **AirDrop / Continuity / Handoff / Sidecar / Wi-Fi Hotspot (Internet Sharing over Wi-Fi)** — Intel Wi-Fi (`AirportItlwm`) limitation.
- **Fingerprint Sensor (`Synaptics 138A:0011`)** — unsupported in macOS.
- **USB Port Mapping** — currently uses `UTBDefault.kext`; creating a custom `UTBMap.kext` tailored to your physical ports using [USBToolBox](https://github.com/USBToolBox/tool) is recommended for optimal reliability.
- **SD Card Reader (`Realtek 0BDA:0129`)** — not fully tested.

### EFI Contents

#### ACPI (`EFI/OC/ACPI/`)
| File | Purpose |
| :--- | :--- |
| `SSDT-EC.aml` | Embedded Controller fix for macOS |
| `SSDT-PLUG.aml` | Native Intel XCPM CPU Power Management |
| `SSDT-PNLF.aml` | Backlight / brightness control (Acidanthera Skylake PWM) |
| `SSDT-HPET.aml` | IRQ conflict fix (`HPET _CRS → XCRS`, `RTC IRQ 8`, `TIMR IRQ 0`) |
| `SSDT-GPRW.aml` | Sleep Instant Wake fix (`GPRW → XPRW` for `XHC_`/`GLAN`/`XDCI`/`HDAS`) |
| `SSDT-dGPU-Off.aml` | Powers off AMD R5 M330 dGPU in ACPI (`\_SB.PCI0.RP01.PEGP._OFF`, macOS only) |
| `SSDT-SBUS.aml` & `SSDT-MCHC.aml` | SMBus & Memory Controller support |
| `SSDT-USBX.aml` | Laptop USB power properties |
| `SSDT-XOSI.aml` | Simulates Windows `_OSI` for ACPI device compatibility (`_OSI → XOSI`) |

#### Kexts (`EFI/OC/Kexts/`)
`Lilu` (1.7.3), `CPUFriend` (1.3.0), `CPUFriendDataProvider` (custom i5-6200U: LFM 800 MHz, EPP `0x40`, Perf-Bias `0x03`), `CpuTscSync` (1.1.2 — fixes Skylake/Sequoia *Non-monotonic time* kernel panic), `VirtualSMC` (1.3.9), `SMCProcessor` (1.3.9), `SMCBatteryManager` (1.3.9), `ECEnabler` (1.0.6), `WhateverGreen` (1.7.2), `AppleALC` (1.9.9), `BrightnessKeys` (1.0.4), `RealtekRTL8111` (2.4.2), `VoodooPS2Controller` (2.3.8), `USBToolBox` (1.2.0), `UTBDefault` (1.0), `AirportItlwm` (2.4.0), `BlueToolFixup` (2.7.3), `IntelBTPatcher` (2.5.0), `IntelBluetoothFirmware` (2.5.0).

### Recommended BIOS Settings

Enter BIOS (`F2` / Novo button on power-on) and make sure these options are set:
- **Boot Mode**: `UEFI` (not Legacy)
- **Secure Boot**: `Disabled`
- **Fast Boot**: `Disabled`
- **SATA Controller Mode**: `AHCI`
- **Intel Virtualization Technology**: `Enabled`

### How to Use

#### 1. Generate Unique SMBIOS (Required)
1. Download [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and open `EFI/OC/config.plist` with [ProperTree](https://github.com/corpnewt/ProperTree).
2. Generate SMBIOS values for **`MacBookPro15,2`**, then fill in `PlatformInfo → Generic`:
   - `SystemSerialNumber`
   - `MLB`
   - `SystemUUID`
   - `ROM` *(your laptop's 6-byte Ethernet MAC address without colons)*

#### 2. Boot from USB Installer
1. Create a macOS Sequoia USB installer (Recovery or Full Installer).
2. Copy the entire **`EFI/`** folder from this repository to your USB's FAT32 EFI partition.
3. Boot from the USB drive.
   > **Boot Picker Tip:** `HideAuxiliary` is set to `true` for a clean boot menu. Press **`Spacebar`** in the OpenCore picker to reveal **Recovery**, **Installer**, and **Reset NVRAM**.
4. Install macOS Sequoia onto an APFS partition on your SSD as usual.

> **Clean Boot / Verbose (`-v`) Tip:**
> `boot-args` is cleaned up to `-wegnoegpu TSC_sync_margin=0` (removing `-v debug=0x100 keepsyms=1`) for a clean Apple logo boot and lower Wired RAM usage. If you need to troubleshoot boot issues, add `-v debug=0x100 keepsyms=1` back to `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`.

### Post-Install Steps (Inside macOS)

1. **Sleep Optimization (`pmset`)** — Open **Terminal** in macOS and run once to disable macOS sleep modes that cause instant wake on Hackintosh:
   ```bash
   sudo pmset -a hibernatemode 0
   sudo pmset -a standby 0
   sudo pmset -a autopoweroff 0
   sudo pmset -a powernap 0
   sudo pmset -a proximitywake 0
   sudo pmset -a tcpkeepalive 0
   ```
   Also check **System Settings → Battery → Options** and set **Wake for network access** to **Never** (if available).
2. **Enable SSD TRIM *(Optional)*** — `Kernel → Quirks → SetApfsTrimTimeout` is preconfigured to `0` in `config.plist` (safe for Samsung SSD 860 EVO to prevent APFS boot delays), so you can safely enable TRIM with `sudo trimforce enable`.
3. **Enable Trackpad Tap-to-Click** — Go to **System Settings → Trackpad → Point & Click** and turn on **Tap to click**.
4. **Wi-Fi Router with MAC Address Filtering** — macOS Sequoia enables **Private Wi-Fi Address** (randomized MAC) by default. If your router rejects the connection, go to **System Settings → Wi-Fi** → click **Details...** on your network → set **Private Wi-Fi Address** to **Off**.
5. **Move EFI to Internal SSD (Boot Without USB)**:
   - Mount your internal SSD's EFI System Partition *(do NOT delete `EFI/Microsoft` if dual-booting Windows!)*.
   - Copy `EFI/OC` to the SSD EFI partition, and replace `EFI/BOOT/BOOTx64.efi` *(back up the old file if needed)*.
   - Open `config.plist` on the SSD and change `Misc → Boot → LauncherOption` from `Disabled` to **`Full`** so the Lenovo UEFI BIOS automatically registers the **OpenCore** boot entry.
   - Reboot, press **`Spacebar`** at the OpenCore picker → select **Reset NVRAM**, then boot macOS.

---

## Credits
- [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, CPUFriend, VirtualSMC, WhateverGreen, AppleALC, CpuTscSync, VoodooPS2, and BrightnessKeys.
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install & Post-Install Guides, `SSDT-GPRW`, and `SSDT-dGPU-Off`.
- [OpenIntelWireless](https://github.com/OpenIntelWireless) & the Sequoia `AirportItlwm` community for Intel Wi-Fi & Bluetooth support.
- [Mieze](https://github.com/Mieze) for `RealtekRTL8111`.
- [1Revenger1](https://github.com/1Revenger1/ECEnabler) for `ECEnabler`.
- [USBToolBox](https://github.com/USBToolBox) for `USBToolBox`.
