# 🔄 Workflow Pengujian

## 🎯 Tujuan
Bab ini menjelaskan alur lengkap pengujian tekanan ban menggunakan aplikasi **AirLM (“Pressure Tire”)**, termasuk contoh kasus nyata dan praktik terbaik agar hasil uji konsisten.

---

## 🛠 Langkah-Langkah Pengujian

### 1. **Persiapan**
- Pastikan sensor tekanan terpasang dengan benar pada ban.  
- Periksa koneksi hardware (RS232/Modbus → OPC Server → aplikasi).  
- Buka aplikasi AirLM.  
- Lakukan checklist hardware sebelum mulai.

### 2. **Inisialisasi**
- Pilih menu Tools -> **New Record**.  
- Masukkan metadata: nomor batch, size ban, nama operator dan pilih sensor.  
- Pastikan grafik tekanan mulai menampilkan data real-time di bagian Detail Record.  

### 3. **Monitoring**
- Amati grafik tekanan selama periode uji (misalnya 60 detik).  
- Catat perubahan tekanan: stabil, menurun, atau fluktuatif.  
- Gunakan indikator **Pass/Fail** otomatis bila tersedia.  

### 4. **Pencatatan Hasil**
- Klik **End Record** untuk menyimpan dan mengakhiri pengujian.  
- Export hasil ke CSV/Excel bila diperlukan untuk audit.  
- Tandai ban yang gagal uji untuk tindakan lanjutan.  

### 5. **Penutupan**
- Lepaskan sensor dengan hati-hati.  
- Kembali ke menu utama untuk memulai batch berikutnya.  
- Pastikan semua data tersimpan di folder log.  

---

## 📊 Diagram Alur
```
[Persiapan] → [Inisialisasi Test] → [Monitoring Tekanan] → [Pencatatan Hasil] → [Penutupan]
```

---

## 🧪 Contoh Kasus

### Kasus 1: Ban Normal
- Grafik tekanan stabil sepanjang periode uji.  
- Indikator menunjukkan **Pass**.  
- Hasil disimpan dan ban siap digunakan.

### Kasus 2: Ban Bocor
- Grafik tekanan menurun signifikan dalam waktu singkat.  
- Periksa log warning untuk mengetahui informasi kebocoran lebih detail.  
- Ban ditandai untuk perbaikan atau penggantian.

### Kasus 3: Fluktuasi / Noise
- Grafik tekanan naik-turun tidak stabil.  
- Bisa disebabkan oleh sensor tidak terpasang sempurna atau gangguan komunikasi.  
- Lakukan pengecekan ulang sensor dan ulangi pengujian.

---

## 🌟 Best Practices
- Gunakan durasi uji standar (misalnya 60 detik) agar hasil konsisten.  
- Atur threshold leaking sesuai standar pabrik.  
- Lakukan kalibrasi sensor secara berkala.  
- Simpan hasil uji di folder log khusus dengan backup otomatis.  

---
