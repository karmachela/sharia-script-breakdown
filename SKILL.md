---
name: sharia-script-breakdown
description: Menganalisis naskah cerita atau video dan menyusun breakdown produksi animasi lengkap beserta kalkulasi estimasi durasi dan jumlah klip video AI (standar klip 8 detik seperti Google Flow, pemecahan scene ke shot dan sub-shot), panduan storyboard visual dengan 10 pilihan gaya visual animasi tren 2027, pembuatan visual/gambar storyboard sesuai rasio pilihan pengguna (16:9 atau 9:16), serta ekspor format spreadsheets siap pakai (16 kolom termasuk kolom Final Prompt Google Flow yang sepenuhnya berbahasa positif: visual, gestur, audio, dan kontinuitas). Menerapkan aturan syariat dari sharia-basic-project (tanpa makhluk bernyawa dan tanpa musik) dengan dua pilihan pemeran tokoh: objek simbolis atau figur karakter syariat sesuai sharia-character-creator (kepala melayang, wajah polos sepenuhnya, ekspresi lewat gestur gerak). Gunakan saat pengguna meminta breakdown naskah animasi, bedah skrip, pembuatan storyboard visual, atau estimasi jumlah klip video dari sebuah naskah.
---

# Sharia Script Breakdown v3 (Animasi, Storyboard Visual 16:9 / 9:16, Kalkulasi Klip 8 Detik, Figur Karakter Syariat, dan Spreadsheets)

Skill ini (versi 3) mengubah naskah cerita atau skrip video menjadi lembar breakdown produksi animasi dan storyboard visual yang terperinci, sinematik, terukur sesuai kapasitas durasi video AI (maksimal 8 detik per klip seperti Google Flow), mendukung pembuatan visual/gambar storyboard dalam rasio pilihan pengguna (16:9 atau 9:16), dan menyediakan format spreadsheets siap pakai lengkap dengan Final Prompt Google Flow yang sepenuhnya berbahasa positif. Tokoh dalam naskah dapat diperankan oleh objek simbolis atau oleh figur karakter syariat, sehingga produksi lebih leluasa tanpa keluar dari batasan syariat.

## Hubungan dengan Skill Lain

Skill ini bekerja bersama dua skill lain dengan urutan kewenangan berikut:

1. sharia-basic-project adalah fondasi. Larangan makhluk bernyawa (tashwir) dan larangan alat musik (ma'azif) beserta aturan penulisan prompt positif berasal dari skill ini dan berlaku di seluruh breakdown.
2. sharia-character-creator adalah satu-satunya pengecualian yang diizinkan untuk menampilkan figur tokoh. Figur hanya boleh tampil jika memenuhi seluruh standarnya: kepala terpisah melayang di atas kerah dengan sambungan rapi dan tidak menyeramkan, wajah polos sepenuhnya tanpa mata, alis, hidung, telinga, dan mulut, serta emosi yang ditunjukkan hanya melalui gestur gerak tubuh.
3. sharia-script-breakdown (skill ini) mengatur struktur produksi: kalkulasi durasi, pemecahan klip, storyboard, spreadsheets, dan Final Prompt.

Jika ada aturan di skill ini yang tampak berbeda dari kedua skill di atas, ikuti sharia-basic-project untuk hal umum dan sharia-character-creator untuk desain figur tokoh.

## Kapan Menggunakan Skill Ini

Gunakan skill ini saat pengguna:

- Meminta analisis atau breakdown produksi dari sebuah naskah cerita animasi, skrip video, atau konsep adegan.
- Membutuhkan estimasi jumlah scene, shot, sub-shot, serta total kebutuhan klip video 8 detik untuk produksi video AI (seperti Google Flow).
- Membutuhkan panduan storyboard visual lengkap dengan prompt gambar/video serta pembuatan gambar referensi storyboard per shot atau sub-shot.
- Membutuhkan hasil breakdown naskah dalam format spreadsheets (Google Sheets atau file XLSX/CSV) dengan kolom Final Prompt siap tempel untuk Google Flow.

## Landasan Syariat dan Penerapannya

Setiap kali skill ini berjalan, terapkan aturan kepatuhan berikut sebagai filter utama:

1. Larangan Menggambar Makhluk Bernyawa (Tashwir)
   - Landasan Hadits: HR. Bukhari no. 5950, 5951, 5953 dan HR. Muslim no. 2108, 2109, 2111 (larangan keras menggambar makhluk bernyawa dan perintah menggambar benda mati atau tumbuhan/biji-bijian sebagai gantinya).
   - Hewan, serangga, burung, dan makhluk mitologi tidak pernah ditampilkan. Wakili kehadirannya dengan benda mati, jejak, bayangan benda, suara foley, atau elemen alam (misalnya daun bergoyang, riak air, bulu yang tertiup angin, jejak di tanah).
   - Tokoh manusia diperankan dengan salah satu dari dua mode di bawah ini (lihat bagian Mode Pemeran Tokoh).
   - Tidak ada benda mati yang diberi mata, mulut, atau ekspresi wajah (antropomorfik), dan tidak ada siluet manusia utuh di luar standar figur karakter syariat.

2. Larangan Alat Musik (Ma'azif)
   - Landasan Hadits: HR. Bukhari no. 5590 dan HR. Abu Dawud no. 3696 (pengharaman alat-alat musik dan tabuhan).
   - Seluruh audio dibangun dari suara lingkungan (ambient), foley benda mati dan gestur (langkah kaki di lantai kayu, gesekan kain, detak jam, angin berhembus, gemericik air, ketukan pintu, goresan pena di kertas), serta narasi atau dialog vokal (voice-over) tanpa iringan musik.

3. Prompt Selalu Berbahasa Positif
   - Sesuai sharia-basic-project dan sharia-character-creator, prompt untuk generator AI tidak memuat kata larangan apa pun (misalnya "no", "without", "negative", atau nama hal yang dilarang), karena model AI cenderung justru memunculkan kata yang disebut.
   - Kepatuhan dicapai dengan mendeskripsikan secara spesifik apa yang ingin terlihat dan terdengar: benda mati, arsitektur, tumbuhan, elemen alam, figur karakter syariat, suasana sunyi, ambient, dan foley.
   - Daftar hal yang dilarang hanya dipakai sebagai daftar periksa internal (Kolom 15), tidak pernah ditempel ke dalam prompt.

## Mode Pemeran Tokoh

Saat naskah memiliki tokoh manusia, pilih salah satu mode berikut untuk setiap tokoh. Satu produksi boleh memakai keduanya (misalnya tokoh utama sebagai figur karakter, tokoh latar sebagai objek simbolis).

1. Mode A: Objek Simbolis
   - Tokoh diwakili benda yang melekat pada identitasnya (topi, kacamata, pena, cangkir, sepatu, tas, lentera, sajadah, kendaraan), bayangan benda, atau elemen alam (angin, hujan, dedaunan, cahaya).
   - Interaksi ditampilkan melalui benda yang bergerak sendiri, perubahan cahaya, atau sudut pandang orang pertama tanpa tangan dan tubuh.
   - Cocok untuk naskah reflektif, puitis, atau minim aksi fisik.

2. Mode B: Figur Karakter Syariat (sesuai sharia-character-creator)
   - Tokoh tampil sebagai figur bergaya artistik dengan kepala terpisah yang melayang di atas kerah pakaian, sambungan bawah kepala dan kerah tertutup rapi, mulus, dan ramah (tidak menyeramkan).
   - Wajah polos sepenuhnya: tanpa mata, alis, hidung, telinga, dan mulut, tanpa garis atau tanda apa pun yang menyerupai fitur wajah. Rambut, kerudung, peci, topi, atau sorban boleh digambarkan sebagai penanda identitas.
   - Emosi hanya ditunjukkan melalui gestur gerak: kemiringan dan anggukan kepala, posisi bahu, postur badan, gerak tangan dan lengan, langkah kaki, serta ritme gerak. Gunakan kamus gestur emosi dari sharia-character-creator.
   - Tekstur figur wajib selaras dengan gaya visual terpilih dari katalog di bawah.
   - Cocok untuk naskah dengan dialog, interaksi antartokoh, atau aksi fisik yang jelas.

3. Penentuan Mode
   - Jika pengguna belum menentukan, tawarkan kedua mode beserta rekomendasi singkat berdasarkan isi naskah, lalu catat mode setiap tokoh di Kolom 8.

## Pemeriksaan Parameter Wajib Sebelum Produksi Visual dan Spreadsheets

Sebelum menyusun prompt akhir, membuat gambar storyboard, atau mengekspor spreadsheets:

1. Tanyakan Rasio Aspek Video/Gambar Terlebih Dahulu
   - Jika pengguna belum menyebutkan kebutuhan rasio layar, wajib tanyakan terlebih dahulu pilihan rasio yang diinginkan:
     - 16:9 (Landscape / Layar Lebar, cocok untuk YouTube reguler dan tayangan sinematik horizontal).
     - 9:16 (Portrait / Vertikal, cocok untuk YouTube Shorts, Reels, atau TikTok).
   - Terapkan rasio pilihan pengguna tersebut secara konsisten ke dalam parameter setiap Storyboard Visual Prompt, Final Prompt Google Flow, serta pada ukuran pembuatan gambar referensi storyboard.

2. Tentukan Mode Pemeran Tokoh
   - Jika naskah memiliki tokoh manusia dan pengguna belum memilih, tanyakan atau rekomendasikan Mode A (Objek Simbolis) atau Mode B (Figur Karakter Syariat) untuk setiap tokoh.
   - Untuk tokoh Mode B, susun lembar identitas singkat per tokoh: pakaian, warna dominan, penutup kepala atau gaya rambut, bentuk alas kepala, dan gestur khas. Lembar ini menjadi kunci konsistensi di seluruh klip.

3. Pembuatan Visual/Gambar Storyboard
   - Setelah rasio, gaya visual, dan mode pemeran dikonfirmasi, bantu pengguna membuat visual/gambar referensi untuk shot atau sub-shot yang diminta menggunakan alat pembuat gambar. Gambar hanya berisi benda mati, arsitektur, tumbuhan, elemen alam, dan figur karakter syariat yang memenuhi standar sharia-character-creator.

4. Format Spreadsheets Siap Pakai (16 Kolom Baku)
   - Sediakan struktur breakdown produksi dalam bentuk spreadsheets (baik melalui pembuatan Google Sheets menggunakan sheets_agent maupun file Excel/CSV menggunakan file_gen sesuai permintaan pengguna).
   - Struktur kolom baku spreadsheets produksi animasi meliputi 16 kolom:
     1. No. Urut Klip
     2. Scene
     3. Shot / Sub-Shot
     4. Estimasi Durasi (Detik)
     5. Timecode (Mulai - Selesai)
     6. Teks Narasi / Dialog
     7. Kebutuhan Set & Properti
     8. Pemeran Tokoh (Mode A Objek Simbolis / Mode B Figur Karakter Syariat) & Gestur
     9. Type of Shot (Size, Angle, Movement)
     10. Rasio Layar (16:9 atau 9:16)
     11. Storyboard Visual Prompt (Siap Pakai AI, Berbahasa Positif)
     12. Efek Suara (Ambient, Foley & Voice-Over)
     13. Pencahayaan & Mood
     14. Grafis & Teks Layar
     15. Daftar Periksa Kepatuhan (Catatan Internal, Tidak Ditempel ke Prompt)
     16. Final Prompt Google Flow (Positif: Gaya, Kontinuitas, Visual, Gestur, Audio)

## Standar Penyusunan Kolom 16: Final Prompt Google Flow (Positif, Kontinyu, Audio-Visual Terpadu)

Kolom ke-16 (terakhir) pada spreadsheets wajib berisi satu paket prompt tunggal yang ringkas, padat, efisien token, dan langsung siap tempel (copy-paste) ke Google Flow. Aturan penyusunannya:

1. Struktur Terpadu Berbahasa Positif
   - Kolom 16 tidak memuat kata larangan apa pun: tidak ada label "Negative", tidak ada frasa "no ...", "without ...", maupun penyebutan hal yang dilarang.
   - Gabungkan gaya visual terpilih, rasio aspek, jangkar kontinuitas, kunci tokoh (jika Mode B), aksi visual, gestur, pencahayaan, pergerakan kamera, dan tata suara dalam satu blok teks yang mengalir.
   - Format baku per baris sel di Kolom 16: `[Style & Aspect Ratio]. [Continuity Anchor dari klip sebelumnya]. [Character Lock jika Mode B]. [Visual Action, Symbolic Objects atau Character Gesture, Lighting & Camera Movement]. Audio: [Ambient, Foley & Voice-Over], quiet natural soundscape.`

2. Kunci Kepatuhan Positif
   - Selalu tutup deskripsi visual dengan frasa positif yang menegaskan isi adegan sesuai mode:
     - Mode A: `scene composed entirely of inanimate objects, architecture, plants and natural elements`.
     - Mode B: `stylized character with a perfectly smooth featureless mannequin-like face, floating head hovering cleanly above a neat closed collar, emotion conveyed entirely through body language and gestures`.
   - Selalu tutup bagian audio dengan frasa positif: `natural ambient sound and foley only, calm quiet soundscape` (tambahkan `clear spoken voice-over` bila ada narasi).

3. Aturan Kontinuitas Antar-Klip (Visual & Narrative Continuity)
   - Agar Google Flow menghasilkan rangkaian video 8 detik yang konsisten dan menyambung mulus dari awal hingga akhir cerita, setiap Final Prompt wajib mempertahankan:
     - Style & Palette Lock: Mengunci kata kunci gaya visual (dari 10 katalog tren 2027), palet warna dominan, dan kondisi pencahayaan yang seragam di seluruh klip dalam satu scene.
     - Symbolic Object Consistency: Menyebutkan ciri fisik spesifik benda simbolis secara konsisten dari klip ke klip (misalnya "the same weathered wooden desk", "the same blue glass marble", "the exact warm amber window light").
     - Character Lock (Mode B): Menyebutkan ulang identitas visual tokoh dengan kalimat yang sama persis di setiap klip (misalnya "the same young traveler in a cream linen tunic and green woven scarf, smooth porcelain-like floating head with a rounded wooden base").
     - Seamless Motion Handoff: Menjelaskan titik awal dan arah gerak kamera, elemen alam, atau gestur tokoh yang melanjutkan momentum klip sebelumnya (misalnya pada Sub-Shot 1B mencantumkan "Continuing seamlessly from the previous wide view, camera pushes in closer as the traveler slowly lowers both hands").

## Standar Kalkulasi Durasi dan Pemecahan Klip Video AI (Patokan 8 Detik)

Karena generator video AI seperti Google Flow memiliki batas durasi maksimal 8 detik per sekali render (klip), lakukan perhitungan dan pemecahan struktur adegan secara matematis sebelum menyusun storyboard:

1. Estimasi Durasi Naskah dan Narasi
   - Hitung total kata pada dialog, narasi (voice-over), atau deskripsi aksi per adegan.
   - Gunakan patokan kecepatan baca narasi tenang/bercerita sekitar 2 hingga 2,5 kata per detik (atau sekitar 16 hingga 20 kata untuk satu klip penuh berdurasi 8 detik), ditambah jeda napas dan jeda visual (silent beat) sekitar 1 hingga 2 detik antar kalimat.
   - Untuk tokoh Mode B, beri ruang waktu bagi gestur emosi agar terbaca (umumnya 2 sampai 3 detik per perubahan gestur utama).

2. Aturan Hirarki Scene, Shot, dan Sub-Shot
   - 1 Klip Render AI = Maksimal 8 detik (disarankan menargetkan 5 sampai 8 detik per klip agar gerakan kamera dan transisi tetap stabil dan tidak rusak).
   - Shot Tunggal (Single Shot): Digunakan jika satu aksi atau penggalan narasi selesai dalam waktu kurang dari atau sama dengan 8 detik (1 shot = 1 klip video).
   - Pemecahan ke Sub-Shot (Sub-Shot Splitting): Jika sebuah shot atau aksi utama membutuhkan waktu lebih dari 8 detik (misalnya 12 hingga 24 detik), atau memiliki perubahan fokus detail yang kompleks dalam satu adegan, wajib pecah shot tersebut menjadi beberapa Sub-Shot (contoh: Shot 1A, Shot 1B, Shot 1C) di mana masing-masing sub-shot berdurasi maksimal 8 detik (1 sub-shot = 1 klip video).
   - Perubahan Komposisi Antar Sub-Shot: Saat memecah satu shot panjang menjadi beberapa sub-shot, ubah sudut pandang atau ukuran bingkai secara sinematik (misalnya Shot 1A menggunakan Medium Shot Eye-Level selama 8 detik, lalu disambung Shot 1B menggunakan Close-Up High Angle selama 6 detik) agar sambungan antar-klip terasa seperti penyuntingan film profesional dan menghindari artefak morfing AI.

3. Ringkasan Kalkulasi Produksi di Awal Dokumen
   - Wajib tampilkan daftar ringkasan angka pasti sebelum masuk ke detail adegan:
     - Estimasi Total Durasi Video (dalam detik dan menit).
     - Total Jumlah Scene.
     - Total Jumlah Shot Utama.
     - Total Jumlah Sub-Shot (Unit Klip Final).
     - Total File Video 8 Detik yang Harus Digenerate di Google Flow (sama dengan jumlah total unit shot tunggal + seluruh sub-shot).
     - Daftar Tokoh beserta Mode Pemerannya (Mode A atau Mode B).

## Katalog 10 Gaya Visual Animasi Potensial Viral Tahun 2027

Sebelum atau saat menyusun storyboard visual, tawarkan atau terapkan salah satu dari 10 gaya visual animasi berdaya tarik tinggi tahun 2027 berikut. Kata kunci gaya dioptimalkan untuk benda mati, arsitektur, dan alam. Bila memakai figur karakter (Mode B), tambahkan tekstur figur yang selaras sesuai panduan adaptasi gaya di sharia-character-creator (misalnya sapuan gouache untuk gaya lukis tangan, tanah liat matte untuk claymation, kertas bertekstur untuk paper cutout, porselen atau kayu halus untuk 3D).

1. Hand-Painted 2D Ghibli-Inspired Scenic Anime
   - Karakteristik: Lukisan latar cat air dan gouache yang lembut, pencahayaan alami atmosferik, awan berarak, tekstur kertas halus, nuansa hangat dan nostalgia.
   - Keyword Prompt: `2D hand-painted anime background style, lush gouache and watercolor textures, soft natural sunlight, nostalgic scenic atmosphere, intricate inanimate details, Studio Ghibli inspired environment art`.

2. Hybrid 2D/3D Painterly NPR (Non-Photorealistic Rendering)
   - Karakteristik: Ruang 3D dengan pergerakan kamera dinamis namun bertekstur sapuan kuas 2D artistik ala film animasi modern, bayangan bergaya ilustrasi, dan pencahayaan dramatis.
   - Keyword Prompt: `hybrid 2D/3D painterly animation, stylized non-photorealistic rendering, visible expressive brush strokes, dramatic rim lighting, rich color palette, cinematic depth of field`.

3. Tactile Stop-Motion Claymation & Felt Craft
   - Karakteristik: Tampilan miniatur buatan tangan dari tanah liat (clay), kain flanel (felt), dan kayu dengan tekstur sidik jari halus, pencahayaan studio miniatur hangat, dan kesan fisik yang nyata.
   - Keyword Prompt: `tactile stop-motion animation, handcrafted clay and felt textures, miniature diorama set, soft warm studio lighting, visible handmade imperfections, macro photography feel`.

4. Cutout Paper Diorama & Layered Shadowbox
   - Karakteristik: Lapisan kertas bertekstur tebal yang disusun bertingkat seperti panggung boneka kertas 3D dengan bayangan lembut di antara tiap lapisan dan cahaya hangat dari belakang.
   - Keyword Prompt: `layered paper cutout diorama, 3D shadowbox craft aesthetic, textured heavy cardstock paper, soft depth shadows between layers, warm backlit glow, storybook miniature scene`.

5. Retro 90s Cel-Shaded Anime with Warm VHS Grain
   - Karakteristik: Estetika anime klasik era 1990-an dengan pewarnaan seluloid, garis tinta sedikit tidak sempurna, pendar cahaya lembut (halasi), dan butiran film analog yang memicu nostalgia tinggi.
   - Keyword Prompt: `retro 90s cel-shaded anime aesthetic, subtle film grain, soft lens bloom, hand-inked outlines, warm nostalgic color grading, vintage OVA background art`.

6. Cozy Isometric Miniature 3D World (Tilt-Shift)
   - Karakteristik: Sudut pandang isometrik dari atas yang menampilkan potongan ruangan atau bangunan mungil yang sangat detail, material realistis namun imut, dengan efek blur tilt-shift.
   - Keyword Prompt: `cozy isometric 3D miniature diorama, tilt-shift photography effect, highly detailed tiny furniture and props, soft ambient occlusion, warm pastel and earthy tones, clean render`.

7. Retro Low-Poly PS1/N64 Nostalgic 3D
   - Karakteristik: Geometri 3D bersudut (low-poly) dengan tekstur piksel retro ala gim konsol akhir 90-an yang sedang naik daun untuk konten misteri, refleksi, dan cerita pendek vertikal.
   - Keyword Prompt: `retro low-poly 3D aesthetic, PS1 era nostalgic graphics, crisp pixelated textures, angular geometry, atmospheric fog, moody retro lighting`.

8. Tactile Glass, Ceramic & Translucent Material 3D
   - Karakteristik: Fokus pada keindahan pantulan cahaya pada benda-benda fisik seperti kaca bening, keramik glasir, air, kain tenun, dan logam dengan fisika material yang memanjakan mata (sensory animation).
   - Keyword Prompt: `tactile sensory 3D animation, translucent frosted glass and glazed ceramic textures, realistic light refraction, caustics, macro close-up, serene minimalist composition`.

9. Sketchbook Pencil & Watercolor Wash Motion
   - Karakteristik: Goresan pensil grafit dan tinta di atas kertas sketsa kasar yang dipadukan dengan sapuan cat air lembut, memperlihatkan kesan karya seni buatan tangan yang autentik.
   - Keyword Prompt: `hand-drawn sketchbook animation, graphite pencil line art on textured cold-press paper, soft translucent watercolor wash, visible artistic sketch lines, organic motion feel`.

10. Liminal Cozy Solitude & Atmospheric Realism 3D
    - Karakteristik: Ruangan sunyi yang estetis (seperti beranda saat hujan, ruang baca senja, atau stasiun kosong) dengan pencahayaan sinematik ultra-halus yang kuat membangun perenungan.
    - Keyword Prompt: `atmospheric stylized 3D environment, liminal cozy solitude aesthetic, volumetric sunbeams through window, dust motes in air, hyper-detailed inanimate objects, cinematic color grading`.

## Standar Referensi Sinematografi (Type of Shot)

Gunakan kombinasi ketiga dimensi sinematografi berikut pada setiap shot maupun sub-shot untuk membangun dinamika visual tanpa bergantung pada ekspresi wajah:

1. Ukuran Bingkai (Shot Size)
   - Extreme Wide Shot (EWS) / Establishing Shot: Memperkenalkan lokasi, lanskap, waktu, dan cuaca secara sangat luas.
   - Wide Shot (WS) / Full Shot: Menampilkan keseluruhan objek utama dan ruang sekitarnya secara utuh. Pilihan utama untuk memperlihatkan gestur seluruh tubuh tokoh Mode B.
   - Medium Shot (MS): Menampilkan jarak menengah untuk memperlihatkan interaksi antar-benda di atas meja atau ruangan, atau gestur tangan dan bahu tokoh Mode B.
   - Medium Close-Up (MCU): Memfokuskan perhatian pada detail spesifik satu objek sambil menyisakan sedikit ruang di sekelilingnya.
   - Close-Up (CU): Memenuhi sebagian besar bingkai dengan satu objek utama untuk penekanan dramatis atau emosional. Untuk tokoh Mode B, arahkan close-up ke tangan, benda yang dipegang, atau langkah kaki, bukan ke bidang wajah.
   - Extreme Close-Up (ECU): Menyorot detail mikroskopis atau bagian terkecil benda (tetesan air, ujung pena, jarum jam).

2. Sudut Kamera (Camera Angle)
   - Eye-Level Angle: Kamera sejajar posisi normal objek; kesan netral, alami, tenang.
   - High Angle: Kamera menyorot dari atas ke bawah; kesan objek tampak kecil, rapuh, atau kesepian.
   - Low Angle: Kamera menyorot dari bawah ke atas; kesan megah, kokoh, atau berwibawa.
   - Top-Down / Bird's-Eye View (Overhead Shot): Kamera lurus 90 derajat dari atas; efektif untuk tata letak benda (flat lay).
   - Dutch Angle (Tilted Shot): Kamera dimiringkan; membangun ketegangan atau situasi tidak stabil.

3. Pergerakan Kamera (Camera Movement)
   - Static Shot (Locked-Off): Kamera diam, membiarkan gerakan alami atau gestur tokoh di dalam bingkai bercerita sendiri.
   - Pan (Panning): Kamera menoleh horizontal dari poros tetap untuk menyusuri ruangan.
   - Tilt (Tilting): Kamera mendongak atau menunduk vertikal dari poros tetap.
   - Push-In (Dolly In / Zoom In): Kamera bergerak maju mendekati objek untuk membangun fokus atau ketegangan.
   - Pull-Out (Dolly Out / Zoom Out): Kamera bergerak mundur untuk pengungkapan ruang yang lebih luas atau rasa kehilangan.
   - Tracking Shot / Trucking: Kamera bergerak menyamping mengikuti pergerakan objek, elemen alam, atau langkah tokoh.

## Alur Kerja Breakdown, Kalkulasi Klip, dan Storyboard Visual

Ikuti langkah-langkah berikut saat memproses naskah animasi dari pengguna:

1. Konfirmasi Rasio Layar, Gaya Visual, dan Mode Pemeran
   - Pastikan rasio aspek (16:9 atau 9:16) ditanyakan terlebih dahulu jika pengguna belum menentukannya, karena rasio ini menentukan komposisi framing seluruh prompt, pembuatan gambar referensi storyboard, serta kolom data di dalam spreadsheets.
   - Tawarkan atau terapkan salah satu dari 10 Pilihan Gaya Visual Animasi Tren 2027.
   - Tentukan Mode A atau Mode B untuk setiap tokoh, dan susun lembar identitas untuk tokoh Mode B.

2. Kalkulasi Kebutuhan Klip AI (Patokan 8 Detik)
   - Hitung estimasi durasi tiap bagian naskah berdasarkan jumlah kata narasi, durasi aksi visual, dan waktu baca gestur tokoh.
   - Tentukan pembagian Scene, Shot, dan pemecahan Sub-Shot (masing-masing maksimal 8 detik).
   - Tampilkan rekapitulasi angka jumlah klip video 8 detik yang harus dibuat di Google Flow pada bagian awal dokumen.

3. Audit Syariat dan Transformasi
   - Tokoh manusia: ubah menjadi objek simbolis (Mode A) atau figur karakter syariat (Mode B) sesuai pilihan.
   - Ekspresi wajah dalam naskah (tersenyum, menangis, mengerutkan dahi): terjemahkan menjadi gestur tubuh (Mode B) atau perubahan cahaya dan gerak benda (Mode A).
   - Hewan dan makhluk bernyawa lain: ubah menjadi benda mati, jejak, bayangan benda, foley, atau elemen alam.
   - Musik dan nyanyian: ubah menjadi ambient, foley, atau voice-over tanpa iringan.

4. Susun Rincian Teknis, Visual Storyboard, dan Ekspor Spreadsheets
   - Jabarkan setiap unit klip (Shot atau Sub-Shot 8 detik) dengan 8 elemen lengkap: Identitas Klip & Target Durasi, Kebutuhan Set, Pemeran Tokoh & Gestur, Type of Shot & Pergerakan Kamera, Storyboard Visual Prompt (menyertakan rasio 16:9 atau 9:16), Efek Suara (Ambient, Foley & Voice-Over), Pencahayaan & Mood, serta Grafis & Teks.
   - Buat gambar referensi visual storyboard untuk adegan yang diminta pengguna sesuai rasio pilihan.
   - Sajikan atau ekspor seluruh data breakdown ke dalam format spreadsheets (16 kolom baku, termasuk kolom ke-16 Final Prompt Google Flow yang sepenuhnya berbahasa positif) agar rapi dan siap dipakai dalam alur produksi.

5. Paket Kunci Positif dan Daftar Periksa Kepatuhan
   - Di akhir dokumen, cantumkan frasa kunci positif (Mode A, Mode B, dan audio) agar siap disalin.
   - Cantumkan daftar periksa kepatuhan berikut sebagai pemeriksaan internal sebelum klip dirender (tidak ditempel ke prompt):
     - Tidak ada manusia utuh, wajah, mata, hewan, atau makhluk bernyawa lain di luar figur karakter syariat.
     - Figur Mode B: kepala terpisah melayang di atas kerah, sambungan rapi dan tidak menyeramkan, wajah polos sepenuhnya tanpa mata, alis, hidung, telinga, dan mulut.
     - Emosi tokoh terbaca hanya melalui gestur, pose, dan gerak tubuh.
     - Tidak ada benda mati yang diberi wajah atau ekspresi makhluk hidup.
     - Tidak ada musik, instrumen, melodi, atau nyanyian; audio hanya ambient, foley, dan voice-over.
     - Final Prompt di Kolom 16 tidak memuat kata larangan apa pun.

## Aturan Format Output

- Gunakan Teks Polos Tanpa Simbol Markdown Bintang: Jangan gunakan tanda bintang (`*` atau `**`) untuk menebalkan atau membuat daftar saat menulis teks penjelasan.
