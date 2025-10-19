# 📝 Animasi Lampu Login Web

**Animasi Lampu Login Menggunakan HTML, CSS, dan GSAP**  
Proyek web yang mendemonstrasikan pembuatan animasi lampu interaktif dengan efek on/off, drag-and-drop, dan form login menggunakan HTML untuk struktur, CSS untuk styling, dan GSAP untuk animasi.

---

## 📖 Deskripsi Proyek

Proyek berbasis web yang menunjukkan cara membuat animasi lampu interaktif dengan desain unik dan fungsi login.  
Program ini menggunakan HTML untuk tata letak lampu dan form login, CSS untuk efek visual seperti gradient dan transisi warna, serta **GSAP** untuk animasi dinamis termasuk perubahan warna saat on/off, drag kabel, dan interaksi login.

### Fokus Utama:
- 📊 **Struktur HTML:** Membuat elemen lampu (base, post, cord) dan form login dengan input username dan password.  
- 🔍 **Styling CSS:** Menerapkan desain lampu lucu dengan variabel CSS (`hsl`) untuk warna dinamis berdasarkan status on/off.  
- 🔍 **Animasi GSAP:** Menambahkan animasi untuk toggle lampu, drag kabel dengan `Draggable`, dan transisi morphing SVG.

---

## 🧠 Teknologi
- HTML  
- CSS  
- JavaScript (GSAP)

---

## 📂 Struktur File

```
Animasi_Lampu_Interaktif_dengan_Login_Web/
├── index.html                 # 📄 File HTML untuk struktur dan animasi
├── README.md                  # 📖 Dokumentasi proyek
```
---

## 🟢 Catatan

- Pastikan koneksi internet aktif untuk memuat GSAP dari CDN  
  (`https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js`).
- Animasi menggunakan variabel CSS `--on` untuk mengubah warna lampu (misalnya, dari 40% ke 90% brightness).
- Drag-and-drop kabel menggunakan `Draggable.create` dengan logika jarak (`TRAVELLED > 50`) untuk memicu animasi ulang.
- Form login muncul saat lampu menyala dan disembunyikan saat mati, dengan efek transisi halus.

---

## 📈 Contoh Output

### index.html (di browser)

**Tampilan Awal:**
Lampu dengan desain lucu (base-top, base-side, post) dan kabel yang dapat diseret.  
Sakelar on/off di samping lampu.

**Interaksi:**
- Klik **ON** mengubah warna lampu (misalnya, `--cord` dari 40% ke 90%) dan menampilkan form login.  
- Seret kabel lebih dari 50 piksel memicu animasi morphing SVG.  
- Klik **OFF** mematikan lampu dan menyembunyikan form login.

---

## 👨‍💻 Pengembang

**MBAHSINGO22**  
🔗 GitHub: [https://github.com/MBAHSINGO22](https://github.com/MBAHSINGO22)
