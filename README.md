# BAB 1 — Setup & Installation
## Mixed Reality Development Environment
**Beginning Windows Mixed Reality Programming — Sean Ong & Varun Kumar Siddaraju (2nd Ed.)**

---

## Identitas

| | |
|---|---|
| **Nama** | Erlangga Rahmansyah |
| **NRP** | 5324600019 |
| **Kelas** | Teknologi Rekayasa Multimedia A |
| **Institusi** | Politeknik Elektronika Negeri Surabaya (PENS) |

---

## Spesifikasi Sistem

| Komponen | Spesifikasi |
|---|---|
| **OS** | Windows 11 (64-bit) |
| **RAM** | Minimal 8 GB (rekomendasi 16 GB) |
| **GPU** | Mendukung DirectX 11 |
| **CPU** | Intel Core i5 / AMD Ryzen 5 ke atas |

> Pastikan **Hyper-V** dan **Developer Mode** sudah diaktifkan di Windows sebelum memulai instalasi.

---

## Software yang Diinstall

| Software | Versi | Fungsi |
|---|---|---|
| **Unity Hub** | Terbaru | Manager instalasi Unity |
| **Unity Editor** | 2022.3.62f1 LTS | Game engine utama MR development |
| **Visual Studio** | 2022 (Community) | Build dan deploy ke HoloLens 2 |
| **Windows 10/11 SDK** | 10.0.19041.0+ | Diperlukan untuk UWP build |
| **Mixed Reality Feature Tool** | Terbaru | Install MRTK ke Unity project |

---

## Langkah Instalasi

### Step 1 — Install Unity Hub

1. Download Unity Hub dari [unity.com/download](https://unity.com/download)
2. Jalankan installer dan ikuti proses instalasi
3. Login dengan Unity ID (buat akun gratis jika belum ada)

---

### Step 2 — Install Unity Editor 2022.3 LTS

1. Buka Unity Hub → klik **Installs** → **Install Editor**
2. Pilih **Unity 2022.3.x LTS**
3. Pada halaman modules, centang:
   - ✅ **Universal Windows Platform Build Support**
   - ✅ **Windows Build Support (IL2CPP)**
   - ✅ **Documentation** (opsional)
4. Klik **Install** dan tunggu proses selesai

> **Penting:** Pastikan memilih versi **LTS (Long Term Support)**, bukan versi Tech Stream. LTS lebih stabil untuk project MR.

---

### Step 3 — Install Visual Studio 2022

1. Download dari [visualstudio.microsoft.com](https://visualstudio.microsoft.com)
2. Pilih **Visual Studio 2022 Community** (gratis)
3. Saat installer muncul, centang workloads berikut:
   - ✅ **Universal Windows Platform development**
   - ✅ **Game development with Unity**
   - ✅ **Desktop development with C++**
4. Di tab **Individual Components**, pastikan ada:
   - ✅ Windows 10/11 SDK (10.0.19041.0 atau lebih baru)
   - ✅ USB Device Connectivity
5. Klik **Install**

---

### Step 4 — Aktifkan Developer Mode di Windows

1. Buka **Settings** → **Privacy & Security** → **For Developers**
2. Aktifkan **Developer Mode** → klik **Yes** saat konfirmasi
3. Aktifkan juga **Device Portal** jika tersedia

---

### Step 5 — Aktifkan Hyper-V (untuk emulator HoloLens)

1. Buka **Control Panel** → **Programs** → **Turn Windows features on or off**
2. Centang:
   - ✅ **Hyper-V**
   - ✅ **Windows Hypervisor Platform**
3. Klik **OK** dan restart komputer

---

### Step 6 — Install Mixed Reality Feature Tool

1. Download dari [Microsoft Mixed Reality Feature Tool](https://aka.ms/MRFeatureTool)
2. Jalankan `MixedRealityFeatureTool.exe`
3. Klik **Start** → arahkan ke folder Unity project
4. Pilih package yang diperlukan:
   - ✅ **Mixed Reality Toolkit Foundation** 2.8.x
   - ✅ **Mixed Reality Toolkit Examples** 2.8.x
   - ✅ **Mixed Reality Toolkit Standard Assets** 2.8.x
5. Klik **Get Features** → **Import** → **Approve**

---

### Step 7 — Verifikasi di Unity

1. Buat project Unity baru (3D Core)
2. Buka **Window** → **Package Manager**
3. Pastikan MRTK sudah muncul di **In Project**
4. Buka **Mixed Reality** → **Toolkit** → **Utilities** → **Configure Unity Project**
5. Klik **Apply All** → konfirmasi restart

> Jika semua langkah berhasil, menu **Mixed Reality** akan muncul di toolbar Unity.

---

## Hardware — HoloLens 2

| Spesifikasi | Detail |
|---|---|
| **Display** | Holographic, 2 HD 16:9 light engines |
| **Sensor** | Depth camera, accelerometer, gyroscope, magnetometer |
| **CPU/GPU** | Qualcomm Snapdragon 850 + HPU 2.0 |
| **RAM** | 4 GB LPDDR4x |
| **Storage** | 64 GB UFS 2.1 |
| **OS** | Windows Holographic OS |
| **Koneksi** | WiFi 802.11ac, Bluetooth 5.0, USB-C |

### Pairing HoloLens 2 ke PC

1. Nyalakan HoloLens 2 — tunggu hingga boot selesai
2. Hubungkan ke PC via **USB-C**
3. Di PC, buka **Device Portal**: `https://[IP-HoloLens]` atau via USB: `https://127.0.0.1:10080`
4. Masukkan credentials pairing (setup pertama kali di HoloLens)
5. Di Visual Studio: pilih **Device** sebagai deployment target

---

## Checklist Verifikasi Instalasi

- [ ] Unity Hub terinstall dan login
- [ ] Unity 2022.3 LTS terinstall dengan UWP module
- [ ] Visual Studio 2022 dengan UWP workload
- [ ] Windows SDK 10.0.19041.0+
- [ ] Developer Mode aktif
- [ ] Hyper-V aktif
- [ ] MRTK 2.8.x berhasil diimport ke Unity project
- [ ] Menu "Mixed Reality" muncul di Unity toolbar
- [ ] HoloLens 2 berhasil ter-detect di Visual Studio

---

## Referensi

- [Beginning Windows Mixed Reality Programming, 2nd Ed. — Sean Ong & Varun Kumar Siddaraju](https://link.springer.com/book/10.1007/978-1-4842-7104-9)
- [Microsoft HoloLens 2 Documentation](https://docs.microsoft.com/en-us/hololens/)
- [MRTK Getting Started](https://docs.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/)
- [Unity for HoloLens](https://docs.unity3d.com/Manual/windows-holographic-getting-started.html)

---

*Dokumen ini merupakan bagian dari laporan assignment matakuliah Teknologi Rekayasa Multimedia Lanjut (TRMA24), PENS 2026.*
