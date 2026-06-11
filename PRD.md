# PRD: Landing Page Bengkel Mobil

## 1. Latar Belakang & Tujuan

Landing page ini bertujuan memperkenalkan bengkel mobil secara online, membangun kepercayaan calon pelanggan, dan mendorong konversi (booking servis, telepon, atau kunjungan). Target utama adalah pemilik kendaraan yang mencari layanan servis terpercaya di sekitar lokasi bengkel.

## 2. Target Pengguna

- Pemilik mobil pribadi yang butuh servis rutin atau perbaikan
- Calon pelanggan yang membandingkan bengkel sebelum memutuskan
- Pengguna mobile-first (mayoritas mengakses lewat smartphone)

## 3. Tujuan / Metrik Keberhasilan

- Jumlah booking online per bulan
- Jumlah klik tombol "Hubungi" / WhatsApp / telepon
- Bounce rate < 50%
- Waktu muat halaman < 3 detik

## 4. Fitur & Bagian Halaman (Sections)

| # | Bagian | Deskripsi | Prioritas |
|---|--------|-----------|-----------|
| 1 | Hero Section | Judul utama, tagline, foto bengkel/mobil, CTA "Booking Servis" & "Hubungi Kami" | Must |
| 2 | Layanan | Daftar layanan (servis berkala, ganti oli, tune-up, kaki-kaki, AC, body repair) dengan ikon | Must |
| 3 | Keunggulan / Why Us | Mekanik bersertifikat, garansi, harga transparan, sparepart asli | Must |
| 4 | Galeri / Hasil Kerja | Foto before-after, kondisi bengkel | Should |
| 5 | Testimoni | Ulasan pelanggan + rating | Should |
| 6 | Harga / Paket | Estimasi harga layanan populer | Could |
| 7 | Booking / Kontak | Form booking (nama, no HP, jenis mobil, keluhan, tanggal) + WhatsApp & telepon | Must |
| 8 | Lokasi | Peta (Google Maps embed), alamat, jam buka | Must |
| 9 | Footer | Sosial media, kontak, copyright | Must |

## 5. Persyaratan Non-Fungsional

- **Responsif**: tampil optimal di mobile, tablet, desktop
- **Performa**: gambar teroptimasi, lazy loading
- **SEO**: meta title/description, structured data untuk bisnis lokal (LocalBusiness schema)
- **Aksesibilitas**: kontras warna memadai, teks alternatif gambar
- **Integrasi**: tombol WhatsApp (klik-to-chat), Google Maps, opsional Google Analytics

## 6. Persyaratan Teknis (saran)

- HTML, CSS, JavaScript
- Form dapat terhubung ke WhatsApp atau email/backend sederhana
- Tanpa framework berat agar ringan, atau gunakan framework ringan jika diperlukan

## 7. Di Luar Lingkup (Out of Scope)

- Sistem manajemen bengkel / inventory
- Pembayaran online
- Akun login pelanggan
