# Product Requirements Document — TepatWaktu

## 1. Product Overview
TepatWaktu adalah web pemantau deadline tugas kuliah yang membantu mahasiswa
mencatat tugas, melihat jadwal deadline dalam satu dashboard, dan menerima
pengingat otomatis sebelum tenggat waktu tiba — sehingga mengurangi risiko
tugas terlewat atau dikerjakan mendadak.

**Masalah yang dipecahkan:** Mahasiswa sering kehilangan jejak deadline
karena tersebar di banyak platform (WhatsApp grup, Google Classroom, catatan
manual), menyebabkan tugas terlewat atau dikerjakan di menit-menit akhir.

**Target pengguna:** Mahasiswa aktif S1, khususnya yang mengambil banyak
mata kuliah dengan deadline tugas yang sering tumpang tindih.

## 2. User Flow
1. Pengguna membuka web → login / mendaftar.
2. Pengguna masuk ke Dashboard, melihat daftar tugas terurut berdasarkan deadline terdekat.
3. Pengguna menambah tugas baru lewat form (nama tugas, mata kuliah, deadline).
4. Sistem menyimpan tugas dan menampilkannya di Dashboard dengan kode warna urgensi.
5. Sistem mengirim pengingat otomatis H-3, H-1, dan hari-H.
6. Pengguna dapat menandai tugas sebagai selesai.

## 3. Feature Breakdown (mengacu ke section Figma Modul 5)
| Fitur | Deskripsi | Referensi Figma |

| Login & Validasi | Autentikasi pengguna + pesan error | Layar 1-2 |
| Dashboard Tugas | List tugas dengan filter & status warna | Layar 3 |
| Detail Tugas | Lihat rincian & jadwal pengerjaan | Layar 4 |
| Tambah Tugas | Form bertahap (2 step) + konfirmasi | Layar 5-7 |
| Notifikasi Sukses | Konfirmasi tugas tersimpan | Layar 8 |

## 4. Tech Stack Plan
- Frontend: HTML, CSS (atau Tailwind CSS), JavaScript
- Struktur komponen: mengikuti Design Tokens (Figma Variables) dari Modul 5
- Version control: Git + GitHub, workflow branch-per-fitur + Pull Request
- Rencana lanjutan (Modul 7): mulai coding berdasarkan breakdown fitur di atas