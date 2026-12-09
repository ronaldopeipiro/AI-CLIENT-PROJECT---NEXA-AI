# Nexa AI Chat

Aplikasi chat AI ringan berbasis Vue 3 dan Vite. Tidak memerlukan akun Nexa atau backend. Chat dan pengaturan disimpan di browser; percakapan dikirim langsung ke endpoint OpenAI-compatible yang kamu pilih.

Tema terang/gelap dapat diganti langsung dari tombol tema di top bar dan tersimpan di browser ini.

Sidebar desktop dapat diciutkan menjadi ikon saja atau diubah lebarnya dengan menyeret batas di sebelah kanan sidebar. Preferensi lebar dan mode ciut disimpan di browser.

Blok kode pada jawaban diberi syntax highlighting dan tombol untuk menyalin kode saja.

Pemilih OpenRouter memuat katalog model chat langsung dari API publik OpenRouter, termasuk model open-weight dan proprietary seperti Claude, GPT, Qwen, dan DeepSeek. Cari berdasarkan nama atau ID, atau isi ID model secara manual. Katalog menandai model gratis dan model yang menerima gambar; ketersediaan dan batas gratis dapat berubah mengikuti provider.

Composer mendukung foto (JPEG, PNG, WebP, GIF), PDF yang memiliki teks, dan file teks/kode umum lewat tombol lampiran, drag-and-drop ke kolom chat, atau paste gambar dari clipboard (Ctrl+V). File diproses di browser; gambar dikirim ke model vision, sedangkan teks/PDF diekstrak lokal lalu dikirim ke provider terpilih. Blob lampiran disimpan di IndexedDB dan informasi chat di localStorage.

## Menjalankan

```bash
npm install
npm run dev
```

Buka URL yang ditampilkan Vite (biasanya `http://localhost:5173`). Untuk membuat versi produksi, jalankan `npm run build`, lalu sajikan folder `dist` di static hosting.

## Menghubungkan model

Klik **Atur koneksi** atau ikon pengaturan untuk membuka halaman pengaturan provider. Pilih OpenRouter, Groq, ModelScope, Hugging Face, Cerebras, NVIDIA NIM, Ollama lokal, atau endpoint kustom, lalu isi base URL dan API key jika diperlukan. Pilih model terpisah dari tombol model di top bar atau composer; popup model hanya berisi pilihan model. Pesan dikirim ke endpoint `/chat/completions` dengan streaming. Tombol **Uji koneksi** memeriksa `/models` pada provider yang mendukungnya; beberapa provider diuji saat chat pertama.

- **Model gratis saja:** pemilih model hanya menampilkan model yang harganya terkonfirmasi $0 atau model pada free tier provider. Model berbayar dan harga yang tidak diketahui disembunyikan. Katalog online OpenRouter memakai harga input/output; provider lain memakai daftar gratis yang dikurasi karena tidak semuanya menyediakan harga model lewat API. Free tier dapat memiliki kuota/rate limit dan berubah sewaktu-waktu.
- **OpenRouter / Groq:** masukkan API key milikmu. OpenRouter hanya menampilkan model dengan harga input dan output $0. Pilihan Groq mencakup GPT-OSS 120B/20B, Qwen 3.8 27B (vision), dan Llama pada free tier dengan batas pemakaian; default Groq adalah `openai/gpt-oss-120b`.
- **Model coding alternatif Copilot:** cari lencana **Coding** atau kata `coding` di pemilih model. Model coding berbayar seperti Qwen3 Coder 480B A35B (`qwen/qwen3-coder`), Qwen3 Coder Next, dan Qwen3 Coder 30B A3B Instruct disembunyikan sampai provider menawarkannya secara gratis. Badge **Coding** hanya menandai fokus model, bukan lisensinya—periksa status **Open-weight/Proprietary** terpisah. GitHub Copilot sendiri adalah layanan proprietary, bukan model/API open-source; Nexa menyediakan chat, bukan integrasi IDE/inline completion Copilot.
- **OpenRouter paling praktis:** buat satu key di [OpenRouter Keys](https://openrouter.ai/settings/keys), tempel di halaman pengaturan provider, lalu pilih model gratis dari tombol model. Tautan resmi untuk membuat key juga tersedia di halaman pengaturan.
- **ModelScope API-Inference:** base URL default `https://api-inference.modelscope.ai/v1`. Buat token di [ModelScope Access Tokens](https://modelscope.ai/my/myaccesstoken), lalu [hubungkan akun Alibaba Cloud](https://modelscope.ai/my/settings/account) sebelum memakai API. Pilih contoh model seperti `Qwen/Qwen3.5-35B-A3B` atau `Qwen/Qwen2.5-Coder-32B-Instruct`. Hanya model yang menampilkan dukungan API-Inference yang dapat dipanggil; akses dan kuota mengikuti akun ModelScope.
- **Hugging Face Inference Providers:** base URL `https://router.huggingface.co/v1`; buat token di [Hugging Face settings](https://huggingface.co/settings/tokens). Contoh model vision: `zai-org/GLM-4.5V`. Provider/model, kuota, dan biaya yang tersedia mengikuti akun Hugging Face.
- **Cerebras:** base URL `https://api.cerebras.ai/v1`; buat key di [Cerebras Cloud](https://cloud.cerebras.ai/platform/). Model berbayar/trial tidak ditampilkan dalam pemilih gratis; masukkan ID manual jika ingin menggunakan endpoint berbayar.
- **NVIDIA NIM:** base URL `https://integrate.api.nvidia.com/v1`; pilih **Get API Key** dari [katalog NVIDIA](https://build.nvidia.com/). Katalog, akses gratis, dan biaya bergantung pada kebijakan model/akun.
- **Ollama:** install Ollama, unduh dan jalankan model di perangkatmu, lalu aktifkan akses browser/CORS untuk origin aplikasi. Tidak memerlukan API key. Base URL default adalah `http://localhost:11434/v1`.
- **Endpoint kustom:** gunakan provider yang mendukung format OpenAI Chat Completions dan streaming SSE.

API key disimpan terpisah untuk setiap provider di localStorage browser ini dan dikirim langsung ke provider yang dipilih. Key dari versi sebelumnya otomatis dikaitkan dengan provider yang sedang aktif. Jangan gunakan pendekatan ini untuk aplikasi publik multi-pengguna dengan API key bersama; gunakan backend/proxy milikmu untuk itu.

Menu **Monitoring usage** di menu profil kanan atas mengambil total, usage harian/mingguan/bulanan, dan sisa limit OpenRouter lewat endpoint resmi `GET https://openrouter.ai/api/v1/key`. Key hanya dikirim langsung ke OpenRouter untuk permintaan ini. Provider lain ditautkan ke dashboard resminya karena tidak menyediakan endpoint usage yang seragam untuk integrasi browser; Nexa tidak menampilkan angka perkiraan.

Untuk foto, gunakan model gratis bertanda **Vision**; model teks biasa mungkin menolak gambar. ID model tetap dapat dimasukkan manual, tetapi Nexa tidak dapat memastikan biayanya—periksa tarif provider sebelum mengirim chat. Batas lampiran: maksimal 4 file per pesan, gambar 8 MB, PDF 10 MB/30 halaman, dan file teks 2 MB. PDF scan tanpa layer teks tidak dapat diekstrak; file teks/PDF dibatasi 100.000 karakter hasil ekstraksi. File disimpan lokal di browser dan isinya dikirim langsung ke provider saat chat.
