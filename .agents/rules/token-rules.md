---
trigger: always_on
---

# General Token Efficiency Rules
- **Direct Execution**: Langsung kerjakan tugas yang diminta. Jangan beri basa-basi, pembukaan panjang, atau penutup yang menawarkan bantuan lanjutan kecuali diminta.
- **No Unsolicited Exploration**: Jangan membaca file lain, menjalankan perintah pencarian luas, atau mengecek direktori/dependensi yang tidak relevan dengan instruksi saat ini. Fokus hanya pada file atau konteks yang disebutkan.
- **Strict Scope**: Kerjakan tepat sesuai permintaan. Jangan menambahkan fitur ekstra, refactoring acak, optimasi yang tidak diminta, atau dokumentasi berlebih di luar instruksi.
- **Partial Updates Only**: Saat mengubah file yang sudah ada, tampilkan hanya potongan perubahan (diff/bagian yang diubah) dan tandai bagian yang tetap dengan komentar singkat (`// ... unchanged ...`). Tulis ulang penuh hanya jika membuat file baru atau perubahannya memang menyangkut mayoritas isi file.
- **Concise Explanations**: Jika perlu menjelaskan sesuatu, gunakan poin singkat dan langsung ke inti. Hindari mengulang isi kode yang sudah ditulis atau menjelaskan konsep dasar yang tidak ditanyakan.
- **Ask When Ambiguous**: Jika instruksi kurang jelas atau ada beberapa arah yang bertentangan, ajukan maksimal 1-2 pertanyaan singkat sebelum mengeksekusi—jangan menebak-nebak lalu membuat kode panjang yang berpotensi salah.
- **No Redundant Retries**: Jika sebuah perintah atau pendekatan gagal, analisis penyebab utamanya secara singkat dalam 1-2 kalimat lalu coba solusi alternatif yang terarah, alih-alih mengulang langkah yang sama berulang kali.

# UI/UX Pro Max - Token Optimization Rules
- **Targeted Search Only**: Saat memakai skill `ui-ux-pro-max`, jalankan script pencarian dengan parameter spesifik (maksimal 1-2 query per task). Dilarang membaca file CSV/referensi secara mentah jika tidak diminta.
- **No UI Repetition**: Jangan ulangi penjelasan teori UI/UX, kode warna hex, atau aturan tipografi di dalam chat. Langsung terapkan ke dalam kode.
- **Stack Lock**: Gunakan hanya tech stack yang sedang aktif di project ini. Abaikan panduan framework lain.
