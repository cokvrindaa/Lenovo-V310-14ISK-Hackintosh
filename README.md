# Lenovo V310-14ISK Hackintosh (OpenCore) — macOS Sequoia

![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.6-blue?logo=apple)
![Bootloader](https://img.shields.io/badge/OpenCore-1.0.x-brightgreen)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro15,2-orange)
![BIOS](https://img.shields.io/badge/BIOS-0ZCN52WW-lightgrey)

Konfigurasi **OpenCore EFI** siap pakai untuk **Lenovo V310-14ISK (Model `80SX`)** menjalankan **macOS Sequoia 15.6** (dual-boot lancar dengan Windows di SSD internal).

> [!IMPORTANT]
> **WAJIB generate SMBIOS sendiri sebelum dipakai!**
> `SystemSerialNumber`, `MLB`, `SystemUUID`, dan `ROM` di `EFI/OC/config.plist` repo ini sengaja diisi **placeholder** demi keamanan. Jangan pernah login Apple ID / iCloud sebelum mengisi serial unik milik sendiri menggunakan [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).

---

## Spesifikasi Hardware

| Komponen | Spesifikasi | Catatan |
| :--- | :--- | :--- |
| **Laptop** | Lenovo V310-14ISK (`80SX`) | BIOS `0ZCN52WW` (InsydeH2O) |
| **CPU** | Intel Core i5-6200U (Skylake, 2C/4T) | Power Management aktif (`SSDT-PLUG` + `CpuTscSync`) |
| **iGPU** | Intel HD Graphics 520 (`8086:1916`) | Spoof Kaby Lake (`0x5916` / `0x591B0000`), 2048 MB VRAM |
| **dGPU** | AMD Radeon R5 M330 (`1002:6660`) | Dimatikan di macOS via `SSDT-dGPU-Off.aml` + `-wegnoegpu` (normal di Windows) |
| **Audio** | Realtek ALC236 (`8086:9D70`) | `AppleALC.kext` dengan `layout-id = 3` |
| **Wi-Fi** | Intel Dual Band Wireless-AC 3165 (`8086:3166`) | `AirportItlwm.kext` v2.4.0 (Sequoia) |
| **Bluetooth** | Intel Wireless Bluetooth (`8087:0A2A`) | `IntelBluetoothFirmware` + `IntelBTPatcher` + `BlueToolFixup` |
| **Ethernet** | Realtek PCIe GBE RTL8168/8111 (`10EC:8168`) | `RealtekRTL8111.kext` |
| **Trackpad & Keyboard** | Synaptics PS/2 (`SYN2B6E`) + PS/2 Keyboard | `VoodooPS2Controller.kext` |
| **Storage** | Samsung SSD 860 EVO 500GB (SATA AHCI) | Dual-boot macOS Sequoia + Windows |

---

## Status Fitur

### ✅ Berjalan Lancar (Working)
- **Grafis Intel HD 520 Full QE/CI** (akselerasi penuh, 2048 MB VRAM, UI mulus)
- **Brightness Control** (tombol naik/turun kecerahan & slider via `SSDT-PNLF.aml` Acidanthera + `BrightnessKeys.kext`)
- **Audio** (speaker internal, mikrofon, headphone jack via `AppleALC`, `layout-id = 3`)
- **Wi-Fi** (Intel AC 3165 via `AirportItlwm.kext` 2.4.0 native menu Wi-Fi macOS)
- **Bluetooth** (pairing & perangkat Bluetooth berjalan normal)
- **Ethernet LAN** (Realtek RTL8111/8168)
- **Trackpad & Keyboard** (tap-to-click, scroll 2 jari, tombol fungsi kecerahan)
- **Sleep & Wake** (tidak instant wake lagi berkat `SSDT-GPRW.aml` + patch `GPRW → XPRW` + `acpi-wake-type` + `CpuTscSync.kext`)
- **Indikator Baterai & Power Management** (`SMCBatteryManager` + `ECEnabler` + `SSDT-PLUG`)
- **Penghematan Daya dGPU** (`SSDT-dGPU-Off.aml` memutus daya AMD Radeon R5 M330 khusus di macOS via `\_SB.PCI0.RP01.PEGP._OFF`; di Windows tetap aktif normal)
- **Dual-Boot Windows + macOS** dengan tampilan GUI OpenCanopy (`GoldenGate`)

### ⚠️ Catatan / Tidak Didukung
- **AMD Radeon R5 M330 (dGPU)** — tidak didukung macOS; sengaja dinonaktifkan lewat ACPI agar baterai awet dan suhu tetap adem.
- **AirDrop / Continuity / Handoff / Sidecar** — keterbatasan kartu Wi-Fi Intel (`AirportItlwm`).
- **Fingerprint Sensor (`Synaptics 138A:0011`)** — tidak didukung macOS.
- **USB Port Mapping** — masih memakai `UTBDefault.kext`; untuk hasil paling optimal disarankan membuat `UTBMap.kext` khusus sesuai port fisik laptop masing-masing dengan [USBToolBox](https://github.com/USBToolBox/tool).
- **SD Card Reader (`Realtek 0BDA:0129`) & HDMI Output** — belum diuji penuh.

---

## Isi EFI

### ACPI (`EFI/OC/ACPI/`)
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

### Kexts (`EFI/OC/Kexts/`)
`Lilu` (1.7.3), `CpuTscSync` (1.1.2 — fix kernel panic *Non-monotonic time* di Skylake/Sequoia), `VirtualSMC` (1.3.9), `SMCProcessor` (1.3.9), `SMCBatteryManager` (1.3.9), `ECEnabler` (1.0.6), `WhateverGreen` (1.7.2), `AppleALC` (1.9.9), `BrightnessKeys` (1.0.4), `RealtekRTL8111` (2.4.2), `VoodooPS2Controller` (2.3.8), `USBToolBox` (1.2.0), `UTBDefault` (1.0), `AirportItlwm` (2.4.0), `BlueToolFixup` (2.7.3), `IntelBTPatcher` (2.5.0), `IntelBluetoothFirmware` (2.5.0).

---

## Pengaturan BIOS

Masuk BIOS (tekan `F2` / tombol Novo saat menyala) dan pastikan pengaturan berikut:
- **Boot Mode**: `UEFI` (bukan Legacy)
- **Secure Boot**: `Disabled`
- **Fast Boot**: `Disabled`
- **SATA Controller Mode**: `AHCI`
- **Intel Virtualization Technology**: `Enabled`

---

## Cara Pakai

### 1. Generate SMBIOS Unik (Wajib)
1. Download [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) dan buka `EFI/OC/config.plist` menggunakan [ProperTree](https://github.com/corpnewt/ProperTree).
2. Generate SMBIOS untuk model **`MacBookPro15,2`**, lalu isi nilai berikut di `PlatformInfo → Generic`:
   - `SystemSerialNumber`
   - `MLB`
   - `SystemUUID`
   - `ROM` *(isi dengan 6-byte MAC address Ethernet laptop Anda, tanpa titik dua)*

### 2. Boot dari USB Installer
1. Buat USB installer macOS Sequoia (Recovery atau Full Installer).
2. Salin seluruh folder **`EFI/`** dari repo ini ke partisi EFI (FAT32) di flashdisk.
3. Boot dari flashdisk.
   > **Tips Boot Picker:** `HideAuxiliary` aktif (`true`) supaya tampilan picker rapi. Tekan tombol **`Spasi`** di menu OpenCore untuk memunculkan **Recovery**, **Installer**, dan **Reset NVRAM**.
4. Lakukan instalasi macOS Sequoia ke partisi APFS di SSD seperti biasa.

> **Tips Mode Verbose (`-v`):**
> `boot-args` bawaan masih menyertakan `-v` (menampilkan log teks saat boot). Jika ingin langsung tampil logo Apple bersih tanpa teks, hapus `-v` dari `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`.

---

## Langkah Post-Install (Setelah Masuk macOS)

### 1. Optimasi Sleep (`pmset`)
Buka **Terminal** di macOS dan jalankan sekali agar fitur sleep bawaan Mac tidak menyebabkan instant wake:
```bash
sudo pmset -a hibernatemode 0
sudo pmset -a standby 0
sudo pmset -a autopoweroff 0
sudo pmset -a powernap 0
sudo pmset -a proximitywake 0
sudo pmset -a tcpkeepalive 0
```
Cek juga **System Settings → Battery → Options** → ubah **Wake for network access** ke **Never** (jika tersedia).

### 2. Aktifkan Tap-to-Click Trackpad
Buka **System Settings → Trackpad → Point & Click**, lalu aktifkan **Tap to click**.

### 3. Jika Wi-Fi Gagal Konek ke Router dengan MAC Filter
macOS Sequoia mengaktifkan **Private Wi-Fi Address** (MAC acak) secara default. Jika router menggunakan MAC Address Filtering:
- Buka **System Settings → Wi-Fi** → klik **Details...** di jaringan Wi-Fi Anda → ubah **Private Wi-Fi Address** ke **Off**.

### 4. Pindahkan EFI ke SSD Internal (Boot Tanpa Flashdisk)
1. Mount partisi EFI SSD internal (jangan hapus folder `EFI/Microsoft` jika dual-boot Windows!).
2. Salin folder `EFI/OC` ke partisi EFI SSD, dan ganti `EFI/BOOT/BOOTx64.efi` (backup file lama jika perlu).
3. Buka `config.plist` di SSD dan ubah `Misc → Boot → LauncherOption` dari `Disabled` menjadi **`Full`** agar BIOS Lenovo otomatis mendeteksi dan menyimpan entri boot **OpenCore**.
4. Restart, tekan **`Spasi`** di menu OpenCore → pilih **Reset NVRAM**, lalu boot macOS.

---

## Credits
- [Acidanthera](https://github.com/acidanthera) untuk OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, CpuTscSync, VoodooPS2, dan BrightnessKeys.
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) untuk OpenCore Install & Post-Install Guide serta `SSDT-GPRW` / `SSDT-dGPU-Off`.
- [OpenIntelWireless](https://github.com/OpenIntelWireless) & komunitas Sequoia `AirportItlwm` untuk dukungan Intel Wi-Fi & Bluetooth.
- [Mieze](https://github.com/Mieze) untuk `RealtekRTL8111`.
- [1Revenger1](https://github.com/1Revenger1/ECEnabler) untuk `ECEnabler`.
- [USBToolBox](https://github.com/USBToolBox) untuk `USBToolBox`.
