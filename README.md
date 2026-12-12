# VOLTA AI Automation Kit: Content Repurposer

Satu tulisan jadi empat konten, otomatis. Tempel artikel atau ide ke satu formulir, lalu AI menyusun:

- caption Instagram
- thread X (5 post)
- ringkasan 3 kalimat
- 3 pilihan hook

Kit ini dibuat oleh **VOLTA Corporation**. Gratis untuk dipakai dan dipelajari.

## Halaman panduan

Panduan lengkap, workflow siap salin, dan prompt ada di halaman kit:

**https://adeliovaroawari2010-beep.github.io/Kit-Content-Repurposer/**

> Ganti `USERNAME` dengan username GitHub kamu setelah GitHub Pages aktif.

## Isi repository

| File | Fungsi |
|---|---|
| `index.html` | Halaman kit: panduan pasang, workflow n8n (JSON), prompt, dan contoh hasil |
| `README.md` | Penjelasan singkat ini |

## Yang dibutuhkan

- **n8n**, bisa dijalankan sendiri di komputer atau lewat akun cloud-nya.
- **API key Gemini** dari [aistudio.google.com](https://aistudio.google.com). Free tier tersedia untuk akun di negara yang memenuhi syarat, dan batasnya berbeda tiap model, jadi cek dulu di akunmu.
- Opsional: **API key Claude** dari [platform.claude.com](https://platform.claude.com). Ini prabayar dan berbayar, terpisah dari langganan Claude di aplikasi.
- Waktu sekitar 15 menit.

## Cara pakai singkat

1. Buka halaman kit di atas.
2. Pilih tab **Gemini** atau **Claude**, lalu klik **Salin JSON**.
3. Di n8n, buat workflow kosong, klik area kosong di canvas, dan tempel dengan `Ctrl+V`.
4. Buka node **AI**, lalu ganti `ISI_API_KEY_KAMU` dengan API key milikmu.
5. Sesuaikan nama model di URL (Gemini) atau di body (Claude) dengan model yang tersedia di akunmu.
6. Klik **Execute workflow**, isi formulirnya, dan tunggu hasilnya.

## Catatan penting

- **Jangan pernah mengunggah API key** ke repository, issue, atau screenshot. Siapa pun yang memegang key bisa memakai kuotamu.
- Untuk pemakaian serius, simpan key di menu **Credentials** n8n, bukan langsung di header node.
- Teks yang kamu kirim lewat workflow diteruskan ke penyedia AI yang kamu pilih (Google atau Anthropic). Jangan memasukkan data rahasia.
- Workflow ini disusun untuk n8n versi terbaru. Kalau ada node yang bermasalah di versimu, perbarui n8n lalu impor ulang.

## Kalau macet

- **Error 400, 401, atau 403:** API key salah, belum diganti, atau ada spasi ikut tersalin.
- **Error 404 soal model:** ganti nama model dengan yang tersedia di akunmu.
- **Error 429:** batas free tier sedang habis, tunggu sebentar lalu coba lagi.
- **Hasil terpotong:** naikkan `maxOutputTokens` (Gemini) atau `max_tokens` (Claude).

## Mau dipasangin?

Kalau tidak mau repot memasang sendiri, VOLTA bisa membantu: setup, penyesuaian gaya bahasa atau integrasi, dan dukungan bulanan (tanyakan ketersediaannya). API key tetap milikmu sendiri.

- WhatsApp: [wa.me/6283866877733](https://wa.me/6283866877733)
- Instagram: [@vcr_teamc](https://instagram.com/vcr_teamc)
