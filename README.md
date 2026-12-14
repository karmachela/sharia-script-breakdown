# Sharia Script Breakdown

Claude Skill untuk mengubah naskah cerita atau skrip video menjadi breakdown produksi animasi yang patuh syariat:

- Kalkulasi durasi dan jumlah klip video AI (patokan 8 detik per klip, seperti Google Flow), dengan pemecahan scene, shot, dan sub-shot.
- Panduan storyboard visual dengan 10 gaya visual animasi tren 2027, dalam rasio 16:9 atau 9:16.
- Dua mode pemeran tokoh: objek simbolis, atau figur karakter syariat (kepala melayang, wajah polos sepenuhnya, ekspresi lewat gestur gerak).
- Ekspor spreadsheet 16 kolom, termasuk kolom Final Prompt Google Flow yang sepenuhnya berbahasa positif dan siap tempel.
- Tanpa visual makhluk bernyawa di luar figur karakter syariat, dan tanpa musik: audio hanya ambient, foley, dan voice-over.

## Skill Pendamping

Skill ini dirancang untuk dipakai bersama:

- [sharia-basic-project](https://github.com/karmachela/sharia-basic-project): fondasi aturan syariat untuk semua proyek visual dan audio.
- [sharia-character-creator](https://github.com/karmachela/sharia-character-creator): standar desain figur karakter syariat yang dipakai di Mode B.

## Cara Pakai

1. Unduh atau clone repo ini.
2. Salin folder ini (berisi `SKILL.md`) ke folder skill Claude Anda, atau unggah sebagai skill di pengaturan Claude.
3. Minta Claude membuat breakdown naskah animasi, storyboard, atau estimasi jumlah klip dari naskah Anda.

Isi lengkap instruksi skill ada di [SKILL.md](SKILL.md).
