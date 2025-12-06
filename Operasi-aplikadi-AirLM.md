---

# ⚙️ Operasi Aplikasi AirLM

## 📂 Daftar Isi
- [[Dashboard](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#-dashboard)](#-dashboard)  
- [[Main Menu](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#-main-menu)](#-main-menu)  
  - [[File](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#file)](#file)  
  - [[View](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#view)](#view)  
  - [[Tools](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#tools)](#tools)
  - [[Help](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#help)](#help) 
- [[Config Manager](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#-config-manager)](#-config-manager)  
- [[Add New Sensor](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#-add-new-sensor)](#-add-new-sensor)
- [[Create Recording](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#-create-recording)](#-add-new-record)  
- [[Detail Record](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#-detail-record)](#-detail-record)  
- [[Log System](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#-log-system)](#-log-system)  
  - [[Debug](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#debug)](#debug)  
  - [[Warning](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#warning)](#warning)  
- [[Catatan](https://github.com/agustriadji/upcuaclient-vbnet/wiki/_new#-catatan)](#-catatan)

---

## 🖥️ Dashboard
Tampilan awal aplikasi yang menyediakan informasi:  
- **List sensor** yang sudah terhubung.  
- **List recording** hasil pengujian.  

---

## 📂 Main Menu

### File
- **Config Manager** → Pengaturan aplikasi.  
- **Import** → Import file setting ke aplikasi.  
- **Export** → Export setting ke file.  
- **Exit** → Keluar aplikasi (tray icon tetap aktif).

### View
- **Log** → Menampilkan log Debug dan Warning leaking.

### Tools
- **Add Sensor** → Mengatur sensor yang akan dipakai.  
- **New Record** → Membuat metadata rekaman pengujian.

---

## 🔧 Config Manager
Halaman pengaturan utama aplikasi:  
- Koneksi OPC (alamat host, node sensor).  
- Koneksi Database (URL DB, test koneksi).  
- Pemilihan node sensor untuk pengujian.  
- Timer interval pembacaan data.  
- Threshold leaking (ambang batas kebocoran).  
- Semua pengaturan bisa diuji dengan tombol **Test** sebelum disimpan.

---

## Add New Sensor
Halaman pengaturan sensor:  
- Pemilihan node sensor untuk pengujian.  

## Add New Recording
Halaman pembuatan recording pengujian:  
- Input metadata recording 
- Tekan New untuk simpan metadata recording

## Detail Recording
Halaman untuk monitoring detail pengujian:  
- Tekan tombol Start untuk memulai pengujian .
- Data sensor data di monitor pada table watch atau Chart realtime.
- Akhiri sesi recording dengan tekan tombol "End Record" untuk menyimpan log pengujian.
- Export record untuk melakukan audit.

---

## 📑 Log System

### Debug
Memberikan log detail terkait:  
- Status koneksi OPC.  
- End of recording.  
- Kegagalan sistem.  

### Warning
Memberikan informasi terkait:  
- Threshold leaking di tiap rekaman.  
- Sensor yang melewati ambang batas.  

---

## 📌 Catatan
- Gunakan **Config Manager** sebelum memulai pengujian untuk memastikan koneksi OPC dan DB valid.  
- Biasakan operator membuka **View → Log** setelah setiap batch uji.  
- Semua menu bisa diakses dari toolbar utama, sehingga operator tidak perlu masuk ke folder konfigurasi manual.  

