# 🖥️ Getting Started

## 🎯 Tujuan
Panduan ini membantu pengguna baru memahami cara instalasi, konfigurasi awal, dan menjalankan aplikasi **AirLM (“Pressure Tire”)** untuk pertama kali. Dengan mengikuti langkah-langkah ini, operator dapat segera melakukan pengujian tekanan ban secara konsisten dan terdokumentasi.

---

## 📦 Instalasi Aplikasi

### 1. Download & Install
- Unduh installer AirLM dari repo GitHub resmi.  
- Jalankan file installer (`AirLM_Setup.exe`).  
- Ikuti wizard instalasi hingga selesai.  
- Pastikan aplikasi terpasang di folder default:  
  `C:\Program Files\AirLM`.

### 2. Persyaratan Sistem
- **OS:** Windows 10/11 (64-bit).  
- **RAM:** Minimal 4 GB.  
- **Storage:** 500 MB kosong.  
- **Port:** RS232/USB tersedia.  
- **Software:** OPC Server (misalnya Kepware) sudah terpasang.

---

# ⚙️ Konfigurasi Awal

## 1. **Koneksi Hardware**
- Hubungkan sensor tekanan ke board (FX1N / ESP8266 / PLC / dll).  
- Pastikan kabel RS232 atau Modbus tersambung ke PC dengan baik.  
- Nyalakan perangkat dan cek indikator lampu sensor.

---

## 2. **OPC Server**
- Jalankan OPC Server (misalnya Kepware).  
- Buat **Group object** baru, misalnya: `PLCSensor`.  
- Di dalam `PLCSensor`, buat sub-group:  
  - `PressureTire`  
  - `PressureLeak`  
- Tambahkan **Node sensor** ke dalam object `PressureTire` dan `PressureLeak`.  
- Pastikan node sudah aktif dan terbaca di OPC Client.

---

## 3. **Aplikasi AirLM**
1. Buka aplikasi **AirLM**.  
2. Masuk ke menu **Config Manager**.  
3. Masukkan alamat host OPC, contoh:  
   ```
   opc.tcp://127.0.0.1:4840/PLCSensor
   ```  
   Tekan tombol **Test** → pastikan koneksi berhasil.  
4. Pilih object yang akan dipakai untuk pengujian, misalnya `PressureTire`, lalu tekan **Add**.  
5. Masukkan alamat **URL Database**, tekan **Test** → pastikan koneksi berhasil.  
6. Atur parameter:  
   - Waktu interval pembacaan data.  
   - Threshold leaking (ambang batas kebocoran).  
7. Masuk ke menu **Tools → Add Sensor**.  
8. Hidupkan sensor yang akan digunakan, lalu tekan **Simpan**.  

---

## 📌 Catatan Penting
- Pastikan OPC Server sudah berjalan sebelum membuka aplikasi AirLM.  
- Gunakan alamat host OPC yang sesuai dengan konfigurasi server.  
- Lakukan uji koneksi (**Test**) setiap kali menambahkan host atau database.  
- Simpan konfigurasi agar tidak perlu diulang saat aplikasi dijalankan kembali.  

---
