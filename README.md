```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>didiloka.com | Didiloka Tour &amp; Travel — Katalog Paket Wisata Batam &amp; Pulau Penyengat</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Lora & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            serif: ['"Lora"', 'serif'],
          },
          colors: {
            ocean: {
              950: '#071E22',
              900: '#0B3138',
              800: '#0F5257',
              700: '#166B72',
              50: '#F0F7F7',
            },
            kunyit: {
              500: '#D97724',
              600: '#B85D14',
              400: '#F59E0B',
              50: '#FFFBEB',
            },
            sand: {
              50: '#FAF8F5',
              100: '#F2EFE9',
              200: '#E5E0D8',
            }
          }
        }
      }
    }
  </script>
  <style>
    @media print {
      body > *:not(#invoice-modal) {
        display: none !important;
      }
      #invoice-modal {
        position: static !important;
        display: block !important;
        background: #ffffff !important;
        padding: 0 !important;
      }
      #invoice-modal .no-print {
        display: none !important;
      }
      #invoice-printable-card {
        box-shadow: none !important;
        border: 1px solid #cbd5e1 !important;
        max-width: 100% !important;
      }
    }
  </style>
</head>
<body class="bg-sand-50 text-slate-800 antialiased selection:bg-kunyit-500 selection:text-white">

  <!-- ==================== 1. HEADER & NAVIGATION ==================== -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-sand-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-20">
        <!-- Brand Logo -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-11 h-11 rounded-xl bg-ocean-800 text-kunyit-400 flex items-center justify-center text-xl shadow-md group-hover:scale-105 transition">
            <i class="fa-solid fa-compass"></i>
          </div>
          <div>
            <span class="font-serif font-bold text-lg sm:text-xl text-ocean-900 block leading-tight">didiloka.com</span>
            <span class="text-xs font-semibold tracking-wider uppercase text-kunyit-600 block">Didiloka Tour &amp; Travel</span>
          </div>
        </a>

        <!-- Desktop Nav Links -->
        <nav class="hidden md:flex items-center gap-7 text-sm font-semibold text-slate-600">
          <a href="#keunggulan" class="hover:text-ocean-800 transition">Keunggulan</a>
          <a href="#katalog" class="hover:text-ocean-800 transition">Paket Wisata</a>
          <a href="#layanan-tambahan" class="hover:text-ocean-800 transition">Add-ons</a>
          <a href="#kalkulator" class="hover:text-ocean-800 transition">Kalkulator</a>
          <a href="#bmc-usaha" class="hover:text-ocean-800 transition">Profil BMC</a>
          <a href="#ulasan" class="hover:text-ocean-800 transition">Ulasan &amp; FAQ</a>
        </nav>

        <!-- Action CTA & Mobile Toggle -->
        <div class="flex items-center gap-3">
          <a href="#kalkulator" class="hidden sm:inline-flex items-center gap-2 bg-kunyit-500 hover:bg-kunyit-600 text-white text-sm font-bold px-5 py-2.5 rounded-xl shadow-sm transition">
            <i class="fa-solid fa-calculator"></i> Hitung Paket
          </a>
          <button id="mobile-menu-btn" aria-label="Buka Menu" class="md:hidden p-2.5 rounded-xl bg-sand-100 text-ocean-900 hover:bg-sand-200 transition">
            <i class="fa-solid fa-bars text-lg"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Top Office & Contact Strip -->
    <div class="bg-sand-100 border-t border-sand-200 text-xs text-slate-700">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2">
        <div class="flex items-center gap-2 font-medium text-ocean-900">
          <i class="fa-solid fa-location-dot text-kunyit-600"></i>
          <span>Kantor Resmi: <strong>Komplek Rumah Marchelia Blok B 35, Batam Center, Batam, Kepulauan Riau</strong></span>
        </div>
        <div class="flex flex-wrap items-center gap-4 text-slate-600">
          <span><i class="fa-solid fa-envelope text-ocean-800 mr-1"></i>halo@didiloka.com</span>
          <a href="tel:+628218080245" class="hover:text-ocean-800 transition"><i class="fa-solid fa-headset text-kunyit-600 mr-1"></i>Hotline 24 Jam: 0821-8080-245 (08218080245)</a>
        </div>
      </div>
    </div>

    <!-- Mobile Dropdown Menu -->
    <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-sand-200 px-4 pt-3 pb-5 space-y-2 shadow-lg">
      <a href="#keunggulan" class="mobile-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-ocean-50 hover:text-ocean-800">Keunggulan &amp; Proposisi Nilai</a>
      <a href="#katalog" class="mobile-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-ocean-50 hover:text-ocean-800">Katalog Paket Wisata</a>
      <a href="#layanan-tambahan" class="mobile-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-ocean-50 hover:text-ocean-800">Sewa, Ferry &amp; Merchandise</a>
      <a href="#kalkulator" class="mobile-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-ocean-50 hover:text-ocean-800">Kalkulator Estimasi Harga</a>
      <a href="#bmc-usaha" class="mobile-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-ocean-50 hover:text-ocean-800">Model Bisnis, Mitra &amp; Lisensi</a>
      <a href="#ulasan" class="mobile-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-ocean-50 hover:text-ocean-800">Ulasan Pelanggan &amp; FAQ</a>
    </div>
  </header>

  <!-- ==================== HERO SECTION ==================== -->
  <section class="relative bg-ocean-950 text-white overflow-hidden">
    <!-- Background Decorative Pattern & Overlay -->
    <div class="absolute inset-0 opacity-25">
      <img src="https://images.unsplash.com/photo-1518509562904-e7ef99cdcc86?auto=format&fit=crop&w=1600&q=80" 
           onerror="this.src='https://placehold.co/1600x900/0B3138/FFFFFF?text=didiloka.com+%7C+Batam+%26+Pulau+Penyengat'"
           alt="Pemandangan Laut Tropis Kepulauan Riau" 
           class="w-full h-full object-cover">
    </div>
    <div class="absolute inset-0 bg-gradient-to-r from-ocean-950 via-ocean-950/90 to-ocean-900/70"></div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-28">
      <div class="grid lg:grid-cols-12 gap-12 items-center">
        <!-- Left Content -->
        <div class="lg:col-span-7 space-y-6">
          <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-ocean-800/80 border border-ocean-700 text-kunyit-400 text-xs sm:text-sm font-bold tracking-wide uppercase">
            <i class="fa-solid fa-award"></i> didiloka.com • Destinasi Unggulan Kepulauan Riau
          </div>
          <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold leading-tight text-sand-50">
            Pengalaman Wisata Budaya &amp; Alam yang <span class="text-kunyit-400">Otentik, Aman,</span> dan <span class="text-kunyit-400">Terjangkau</span>
          </h1>
          <p class="text-base sm:text-lg text-slate-300 max-w-2xl leading-relaxed">
            Bersama <strong class="text-white">Didiloka Tour &amp; Travel (didiloka.com)</strong>, jelajahi kemegahan Jembatan Barelang di Batam, jejak sejarah Kesultanan Melayu di Pulau Penyengat, hingga paket eksplorasi budaya &amp; alam bersama pemandu berlisensi.
          </p>
          <div class="flex flex-wrap gap-4 pt-2">
            <a href="#katalog" class="inline-flex items-center justify-center gap-2.5 bg-kunyit-500 hover:bg-kunyit-600 text-white font-bold px-7 py-4 rounded-xl shadow-lg shadow-kunyit-500/20 transition transform hover:-translate-y-0.5">
              <span>Lihat Katalog Paket</span>
              <i class="fa-solid fa-arrow-right"></i>
            </a>
            <a href="#kalkulator" class="inline-flex items-center justify-center gap-2.5 bg-white/10 hover:bg-white/20 border border-white/25 text-white font-bold px-7 py-4 rounded-xl backdrop-blur-sm transition">
              <i class="fa-solid fa-calculator text-kunyit-400"></i>
              <span>Simulasi &amp; Hitung Harga</span>
            </a>
          </div>
          <!-- Trust Indicators -->
          <div class="grid grid-cols-3 gap-4 pt-6 border-t border-white/10 max-w-lg">
            <div>
              <p class="text-2xl font-extrabold text-kunyit-400">100%</p>
              <p class="text-xs text-slate-300">Asuransi Perjalanan</p>
            </div>
            <div>
              <p class="text-2xl font-extrabold text-kunyit-400">4.9/5</p>
              <p class="text-xs text-slate-300">Rating di didiloka.com</p>
            </div>
            <div>
              <p class="text-2xl font-extrabold text-kunyit-400">ASITA</p>
              <p class="text-xs text-slate-300">Biro Resmi Berlisensi</p>
            </div>
          </div>
        </div>

        <!-- Right Highlight Card -->
        <div class="lg:col-span-5">
          <div class="bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-6 sm:p-8 shadow-2xl">
            <div class="relative rounded-xl overflow-hidden h-56 mb-6">
              <img src="https://images.unsplash.com/photo-1596402184320-417e7178b2cd?auto=format&fit=crop&w=900&q=80" 
                   onerror="this.src='https://placehold.co/800x500/0F5257/FFFFFF?text=didiloka.com+%7C+Pulau+Penyengat'"
                   alt="Arsitektur Budaya Melayu & Pulau Penyengat" 
                   class="w-full h-full object-cover">
              <span class="absolute top-3 left-3 bg-ocean-900/90 text-kunyit-400 text-xs font-bold px-3 py-1.5 rounded-lg">
                Unggulan didiloka.com • 3H2M
              </span>
            </div>
            <h2 class="font-serif text-2xl font-bold text-white mb-2">Eksplorasi Batam – Pulau Penyengat</h2>
            <p class="text-sm text-slate-300 mb-5">Termasuk penyeberangan kapal pompong tradisional, wisata sejarah Masjid Raya Sultan Riau, kuliner Melayu, dan asuransi perjalanan resmi.</p>
            <div class="flex items-center justify-between pt-4 border-t border-white/15">
              <div>
                <span class="text-xs text-slate-400 block">Mulai dari</span>
                <span class="text-2xl font-extrabold text-kunyit-400">Rp 1.150.000<span class="text-xs font-normal text-slate-300">/orang</span></span>
              </div>
              <a href="#katalog" class="bg-white text-ocean-900 hover:bg-sand-100 font-bold text-sm px-4 py-2.5 rounded-xl transition">
                Pilih Segmen
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 2. KEUNGGULAN / PROPOSISI NILAI ==================== -->
  <section id="keunggulan" class="py-16 lg:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center max-w-3xl mx-auto mb-14">
      <span class="text-xs font-bold uppercase tracking-widest text-kunyit-600">Proposisi Nilai Kami</span>
      <h2 class="font-serif text-3xl sm:text-4xl font-bold text-ocean-900 mt-2">Mengapa Memilih Nusantara Otentik?</h2>
      <p class="text-slate-600 mt-3 text-base">Kami merancang setiap perjalanan untuk memberdayakan masyarakat lokal sekaligus memberikan kenyamanan terbaik bagi Anda.</p>
    </div>

    <div class="grid md:grid-cols-3 gap-8">
      <!-- Pilar 1 -->
      <div class="bg-white rounded-2xl p-8 border border-sand-200 shadow-sm hover:shadow-md transition">
        <div class="w-14 h-14 rounded-2xl bg-ocean-50 text-ocean-800 flex items-center justify-center text-2xl mb-6">
          <i class="fa-solid fa-landmark-dome"></i>
        </div>
        <h3 class="font-serif text-xl font-bold text-ocean-900 mb-3">Pengalaman Otentik</h3>
        <p class="text-slate-600 text-sm leading-relaxed">
          Interaksi langsung dengan budaya Melayu Pulau Penyengat, menginap di homestay pilihan warga lokal, workshop tanjak, serta menikmati kuliner otentik resep turun-temurun.
        </p>
      </div>

      <!-- Pilar 2 -->
      <div class="bg-white rounded-2xl p-8 border border-sand-200 shadow-sm hover:shadow-md transition">
        <div class="w-14 h-14 rounded-2xl bg-kunyit-50 text-kunyit-600 flex items-center justify-center text-2xl mb-6">
          <i class="fa-solid fa-shield-halved"></i>
        </div>
        <h3 class="font-serif text-xl font-bold text-ocean-900 mb-3">Perjalanan Aman</h3>
        <p class="text-slate-600 text-sm leading-relaxed">
          Setiap peserta dilindungi asuransi perjalanan penuh, didampingi pemandu wisata berlisensi resmi HPI, armada transportasi terawat, serta layanan bantuan darurat 24 jam.
        </p>
      </div>

      <!-- Pilar 3 -->
      <div class="bg-white rounded-2xl p-8 border border-sand-200 shadow-sm hover:shadow-md transition">
        <div class="w-14 h-14 rounded-2xl bg-ocean-50 text-ocean-800 flex items-center justify-center text-2xl mb-6">
          <i class="fa-solid fa-tags"></i>
        </div>
        <h3 class="font-serif text-xl font-bold text-ocean-900 mb-3">Harga Terjangkau &amp; Transparan</h3>
        <p class="text-slate-600 text-sm leading-relaxed">
          Pilihan paket fleksibel sesuai segmen anggaran—mulai dari Open Trip Backpacker hemat hingga fasilitas Privat &amp; Korporat—tanpa biaya tersembunyi di lokasi wisata.
        </p>
      </div>
    </div>
  </section>

  <!-- ==================== 3. KATALOG PAKET WISATA INTERAKTIF ==================== -->
  <section id="katalog" class="py-16 lg:py-24 bg-sand-100 border-y border-sand-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-6">
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-kunyit-600">Katalog Paket Wisata didiloka.com</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-ocean-900 mt-2">Pilih Paket Sesuai Segmen Pelanggan</h2>
          <p class="text-slate-600 text-sm mt-2">Filter berdasarkan segmen BMC atau lihat detail jadwal Hari ke-1, ke-2, dan ke-3 serta fasilitas termasuk/tidak termasuk.</p>
        </div>

        <!-- Filter Buttons (Segmen Pelanggan BMC) -->
        <div id="filter-buttons" class="flex flex-wrap gap-2" role="tablist" aria-label="Filter Segmen Pelanggan">
          <button data-filter="all" class="filter-btn active px-4 py-2.5 rounded-xl text-sm font-bold transition bg-ocean-800 text-white shadow-sm">
            Semua
          </button>
          <button data-filter="backpacker" class="filter-btn px-4 py-2.5 rounded-xl text-sm font-bold transition bg-white text-slate-700 hover:bg-ocean-50 border border-sand-200">
            <i class="fa-solid fa-person-hiking mr-1.5"></i>Backpacker
          </button>
          <button data-filter="keluarga" class="filter-btn px-4 py-2.5 rounded-xl text-sm font-bold transition bg-white text-slate-700 hover:bg-ocean-50 border border-sand-200">
            <i class="fa-solid fa-people-roof mr-1.5"></i>Keluarga
          </button>
          <button data-filter="wisman" class="filter-btn px-4 py-2.5 rounded-xl text-sm font-bold transition bg-white text-slate-700 hover:bg-ocean-50 border border-sand-200">
            <i class="fa-solid fa-earth-asia mr-1.5"></i>Wisman
          </button>
          <button data-filter="korporat" class="filter-btn px-4 py-2.5 rounded-xl text-sm font-bold transition bg-white text-slate-700 hover:bg-ocean-50 border border-sand-200">
            <i class="fa-solid fa-building mr-1.5"></i>Korporat
          </button>
        </div>
      </div>

      <!-- Cards Container (Populated by JS) -->
      <div id="packages-grid" class="grid md:grid-cols-2 gap-8">
        <!-- Rendered dynamically -->
      </div>
    </div>
  </section>

  <!-- ==================== 4. KATALOG LAYANAN TAMBAHAN (ARUS PENDAPATAN SEKUNDER) ==================== -->
  <section id="layanan-tambahan" class="py-16 lg:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center max-w-3xl mx-auto mb-14">
      <span class="text-xs font-bold uppercase tracking-widest text-kunyit-600">Layanan Pendukung &amp; Suvenir</span>
      <h2 class="font-serif text-3xl sm:text-4xl font-bold text-ocean-900 mt-2">Sewa Kendaraan, Tiket Ferry &amp; Merchandise</h2>
      <p class="text-slate-600 mt-3 text-base">Lengkapi kebutuhan perjalanan mandiri Anda dengan layanan sewa resmi, tiket penyeberangan lintas negara, dan kerajinan tangan asli Melayu.</p>
    </div>

    <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
      <!-- Addon 1 -->
      <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm flex flex-col justify-between hover:border-ocean-700 transition">
        <div>
          <div class="w-12 h-12 rounded-xl bg-ocean-50 text-ocean-800 flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-car-side"></i>
          </div>
          <span class="text-xs font-bold text-ocean-700 uppercase">Transportasi</span>
          <h3 class="font-serif text-lg font-bold text-ocean-900 mt-1 mb-2">Sewa Mobil Batam</h3>
          <p class="text-xs text-slate-600 leading-relaxed mb-4">Pilihan unit Avanza / Innova terawat. Tersedia opsi lepas kunci atau termasuk supir lokal ramah + BBM.</p>
        </div>
        <div class="pt-4 border-t border-sand-200">
          <span class="text-xs text-slate-500 block">Mulai dari</span>
          <span class="text-lg font-extrabold text-kunyit-600">Rp 350.000 <span class="text-xs font-normal text-slate-500">/ hari</span></span>
          <button onclick="quickSelectAddon('car')" class="mt-3 w-full py-2 px-3 rounded-xl bg-ocean-50 hover:bg-ocean-800 text-ocean-800 hover:text-white text-xs font-bold transition">
            + Tambahkan ke Kalkulator
          </button>
        </div>
      </div>

      <!-- Addon 2 -->
      <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm flex flex-col justify-between hover:border-ocean-700 transition">
        <div>
          <div class="w-12 h-12 rounded-xl bg-kunyit-50 text-kunyit-600 flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-camera-retro"></i>
          </div>
          <span class="text-xs font-bold text-kunyit-600 uppercase">Perlengkapan Wisata</span>
          <h3 class="font-serif text-lg font-bold text-ocean-900 mt-1 mb-2">Kamera Aksi &amp; Snorkeling</h3>
          <p class="text-xs text-slate-600 leading-relaxed mb-4">Sewa GoPro waterproof beserta aksesori atau set alat snorkeling lengkap untuk eksplorasi pulau sekitar Batam.</p>
        </div>
        <div class="pt-4 border-t border-sand-200">
          <span class="text-xs text-slate-500 block">Tarif sewa</span>
          <span class="text-lg font-extrabold text-kunyit-600">Rp 100.000 <span class="text-xs font-normal text-slate-500">/ hari</span></span>
          <button onclick="quickSelectAddon('gear')" class="mt-3 w-full py-2 px-3 rounded-xl bg-ocean-50 hover:bg-ocean-800 text-ocean-800 hover:text-white text-xs font-bold transition">
            + Tambahkan ke Kalkulator
          </button>
        </div>
      </div>

      <!-- Addon 3 -->
      <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm flex flex-col justify-between hover:border-ocean-700 transition">
        <div>
          <div class="w-12 h-12 rounded-xl bg-ocean-50 text-ocean-800 flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-ferry"></i>
          </div>
          <span class="text-xs font-bold text-ocean-700 uppercase">Tiket Lintas Batas</span>
          <h3 class="font-serif text-lg font-bold text-ocean-900 mt-1 mb-2">Ferry Batam – SG / MY (PP)</h3>
          <p class="text-xs text-slate-600 leading-relaxed mb-4">Tiket pulang-pergi rute Batam Centre / Harbour Bay menuju HarbourFront Singapura atau Stulang Laut Malaysia.</p>
        </div>
        <div class="pt-4 border-t border-sand-200">
          <span class="text-xs text-slate-500 block">Harga tiket PP</span>
          <span class="text-lg font-extrabold text-kunyit-600">Rp 750.000 <span class="text-xs font-normal text-slate-500">/ orang</span></span>
          <button onclick="quickSelectAddon('ferry')" class="mt-3 w-full py-2 px-3 rounded-xl bg-ocean-50 hover:bg-ocean-800 text-ocean-800 hover:text-white text-xs font-bold transition">
            + Tambahkan ke Kalkulator
          </button>
        </div>
      </div>

      <!-- Addon 4 -->
      <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm flex flex-col justify-between hover:border-ocean-700 transition">
        <div>
          <div class="w-12 h-12 rounded-xl bg-kunyit-50 text-kunyit-600 flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-gift"></i>
          </div>
          <span class="text-xs font-bold text-kunyit-600 uppercase">Karya UMKM Lokal</span>
          <h3 class="font-serif text-lg font-bold text-ocean-900 mt-1 mb-2">Merchandise Khas Melayu</h3>
          <p class="text-xs text-slate-600 leading-relaxed mb-4">Tanjak Melayu tenun tradisional, kaos eksklusif didiloka.com, dan kerajinan kerang khas Pulau Penyengat.</p>
        </div>
        <div class="pt-4 border-t border-sand-200">
          <span class="text-xs text-slate-500 block">Mulai dari</span>
          <span class="text-lg font-extrabold text-kunyit-600">Rp 85.000 <span class="text-xs font-normal text-slate-500">/ orang</span></span>
          <button onclick="quickSelectAddon('merch')" class="mt-3 w-full py-2 px-3 rounded-xl bg-ocean-50 hover:bg-ocean-800 text-ocean-800 hover:text-white text-xs font-bold transition">
            + Tambahkan ke Kalkulator
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 5. KALKULATOR ESTIMASI HARGA & BOOKING SIMULATOR ==================== -->
  <section id="kalkulator" class="py-16 lg:py-24 bg-ocean-900 text-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-12">
        <span class="text-xs font-bold uppercase tracking-widest text-kunyit-400">Kalkulator didiloka.com • Transparan &amp; Instan</span>
        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-2">Kalkulator Estimasi Harga &amp; Simulasi Pemesanan</h2>
        <p class="text-slate-300 mt-3 text-base">Pilih paket wisata, atur jumlah peserta, centang layanan tambahan, serta pantau diskon grup, pajak &amp; asuransi, dan total biaya dalam Rupiah.</p>
      </div>

      <div class="grid lg:grid-cols-12 gap-8 items-start">
        <!-- Form Konfigurasi (Left 7 Cols) -->
        <div class="lg:col-span-7 bg-white text-slate-800 rounded-2xl p-6 sm:p-8 shadow-xl">
          <h3 class="font-serif text-xl font-bold text-ocean-900 mb-6 pb-3 border-b border-sand-200">
            1. Atur Paket, Peserta &amp; Add-ons
          </h3>

          <form id="booking-form" class="space-y-6">
            <!-- Data Pemesan -->
            <div class="grid sm:grid-cols-2 gap-4">
              <div>
                <label for="customer-name" class="block text-xs font-bold uppercase text-slate-600 mb-1.5">Nama Lengkap Pemesan</label>
                <input type="text" id="customer-name" placeholder="Contoh: Rina Wijaya" required
                  class="w-full px-4 py-3 rounded-xl border border-sand-200 bg-sand-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-ocean-800 text-sm">
              </div>
              <div>
                <label for="travel-date" class="block text-xs font-bold uppercase text-slate-600 mb-1.5">Rencana Tanggal Keberangkatan</label>
                <input type="date" id="travel-date" required
                  class="w-full px-4 py-3 rounded-xl border border-sand-200 bg-sand-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-ocean-800 text-sm">
              </div>
            </div>

            <!-- Pilih Paket -->
            <div>
              <label for="package-select" class="block text-xs font-bold uppercase text-slate-600 mb-1.5">Pilih Paket Wisata</label>
              <select id="package-select" class="w-full px-4 py-3 rounded-xl border border-sand-200 bg-sand-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-ocean-800 text-sm font-semibold text-ocean-900">
                <option value="backpacker">Paket Backpacker (Open Trip Batam &amp; Penyengat 3H2M) — Rp 1.150.000 / orang</option>
                <option value="keluarga" selected>Paket Keluarga (Private Trip Batam &amp; Penyengat 3H2M) — Rp 2.450.000 / orang</option>
                <option value="wisman">Paket Wisman (Cultural &amp; Heritage Explorer 3H2M) — Rp 2.650.000 / orang</option>
                <option value="korporat">Paket Korporat (Outing &amp; Team Building 3H2M) — Rp 2.850.000 / orang</option>
                <option value="budaya_alam">Paket Eksplorasi Budaya &amp; Alam Kepri (3H2M) — Rp 1.750.000 / orang</option>
              </select>
              <p id="package-hint" class="text-xs text-kunyit-600 font-medium mt-1.5">Rekomendasi peserta: 4–6 orang (Private Trip).</p>
            </div>

            <!-- Jumlah Peserta -->
            <div>
              <label for="participant-count" class="block text-xs font-bold uppercase text-slate-600 mb-1.5">Jumlah Peserta (Orang)</label>
              <div class="flex flex-wrap items-center gap-3">
                <button type="button" id="btn-minus-pax" class="w-11 h-11 rounded-xl bg-sand-100 hover:bg-sand-200 font-bold text-lg text-ocean-900 transition">-</button>
                <input type="number" id="participant-count" value="4" min="1" max="300"
                  class="w-24 text-center px-3 py-2.5 rounded-xl border border-sand-200 font-bold text-base text-ocean-900">
                <button type="button" id="btn-plus-pax" class="w-11 h-11 rounded-xl bg-sand-100 hover:bg-sand-200 font-bold text-lg text-ocean-900 transition">+</button>
                <span class="text-xs text-emerald-700 font-semibold bg-emerald-50 border border-emerald-200 px-3 py-1.5 rounded-lg">
                  <i class="fa-solid fa-users mr-1"></i>Diskon Grup Otomatis: ≥10 pax (-5%) • ≥25 pax (-10%)
                </span>
              </div>
            </div>

            <!-- Layanan Tambahan (Add-ons) -->
            <div>
              <span class="block text-xs font-bold uppercase text-slate-600 mb-2.5">Layanan Tambahan (Add-ons — Dapat Dicentang)</span>
              <div class="grid sm:grid-cols-2 gap-3">
                <label class="flex items-start gap-3 p-3.5 rounded-xl border border-sand-200 hover:bg-ocean-50/50 cursor-pointer transition">
                  <input type="checkbox" id="addon-car" class="addon-check mt-1 w-4 h-4 accent-ocean-800 rounded">
                  <div class="text-xs">
                    <span class="font-bold text-ocean-900 block">Sewa Mobil + Driver (3 Hari)</span>
                    <span class="text-slate-500">Rp 350.000/hari × 3 hari = Rp 1.050.000</span>
                  </div>
                </label>

                <label class="flex items-start gap-3 p-3.5 rounded-xl border border-sand-200 hover:bg-ocean-50/50 cursor-pointer transition">
                  <input type="checkbox" id="addon-gear" class="addon-check mt-1 w-4 h-4 accent-ocean-800 rounded">
                  <div class="text-xs">
                    <span class="font-bold text-ocean-900 block">Sewa Kamera Aksi &amp; Alat Snorkeling</span>
                    <span class="text-slate-500">Rp 100.000/hari × 3 hari = Rp 300.000</span>
                  </div>
                </label>

                <label class="flex items-start gap-3 p-3.5 rounded-xl border border-sand-200 hover:bg-ocean-50/50 cursor-pointer transition">
                  <input type="checkbox" id="addon-ferry" class="addon-check mt-1 w-4 h-4 accent-ocean-800 rounded">
                  <div class="text-xs">
                    <span class="font-bold text-ocean-900 block">Tiket Ferry Internasional (PP)</span>
                    <span class="text-slate-500">Rp 750.000 × jumlah peserta</span>
                  </div>
                </label>

                <label class="flex items-start gap-3 p-3.5 rounded-xl border border-sand-200 hover:bg-ocean-50/50 cursor-pointer transition">
                  <input type="checkbox" id="addon-merch" class="addon-check mt-1 w-4 h-4 accent-ocean-800 rounded">
                  <div class="text-xs">
                    <span class="font-bold text-ocean-900 block">Merchandise Khas Lokal</span>
                    <span class="text-slate-500">Rp 85.000 × jumlah peserta</span>
                  </div>
                </label>
              </div>
            </div>

            <!-- Kode Promo / Referral -->
            <div>
              <label for="referral-code" class="block text-xs font-bold uppercase text-slate-600 mb-1.5">Kode Referral / Promo didiloka.com (Opsional)</label>
              <div class="flex gap-2">
                <input type="text" id="referral-code" placeholder="Masukkan kode: DIDILOKA5"
                  class="flex-1 px-4 py-2.5 rounded-xl border border-sand-200 bg-sand-50 text-sm uppercase">
                <button type="button" id="apply-promo-btn" class="px-4 py-2.5 rounded-xl bg-ocean-800 hover:bg-ocean-900 text-white text-xs font-bold transition">
                  Terapkan
                </button>
              </div>
              <p id="promo-feedback" class="text-xs mt-1.5 hidden"></p>
            </div>
          </form>
        </div>

        <!-- Ringkasan Biaya Real-Time (Right 5 Cols) -->
        <div class="lg:col-span-5 bg-ocean-950 border border-ocean-700 rounded-2xl p-6 sm:p-8 shadow-xl">
          <div class="flex items-center justify-between pb-4 border-b border-ocean-800">
            <h3 class="font-serif text-xl font-bold text-white">2. Rincian Biaya &amp; Invoice</h3>
            <span class="text-xs bg-kunyit-500/20 text-kunyit-400 font-bold px-2.5 py-1 rounded-lg">Rupiah (Rp)</span>
          </div>

          <div class="space-y-3.5 py-5 text-sm">
            <!-- Subtotal Paket -->
            <div class="flex justify-between items-start gap-4">
              <div>
                <p id="summary-pkg-name" class="font-bold text-white">Paket Keluarga (Private Trip)</p>
                <p id="summary-pkg-calc" class="text-xs text-slate-400">4 peserta × Rp 2.450.000</p>
              </div>
              <span id="summary-pkg-subtotal" class="font-bold text-white">Rp 9.800.000</span>
            </div>

            <!-- Subtotal Add-ons -->
            <div class="pt-3 border-t border-ocean-800/80">
              <div class="flex justify-between items-center text-xs font-semibold text-slate-300 mb-2">
                <span>Subtotal Layanan Tambahan (Add-ons)</span>
                <span id="summary-addons-subtotal" class="text-white font-bold">Rp 0</span>
              </div>
              <div id="summary-addons-list" class="space-y-1.5 text-xs text-slate-400">
                <p class="italic">Belum ada add-ons dipilih.</p>
              </div>
            </div>

            <!-- Diskon Grup -->
            <div id="summary-group-discount-row" class="hidden flex justify-between items-center pt-3 border-t border-ocean-800/80 text-emerald-400 text-xs font-semibold">
              <span id="summary-group-discount-label">Diskon Grup</span>
              <span id="summary-group-discount-val">- Rp 0</span>
            </div>

            <!-- Diskon Promo/Referral -->
            <div id="summary-discount-row" class="hidden flex justify-between items-center pt-2 text-emerald-400 text-xs font-semibold">
              <span>Diskon Kode Promo (5%)</span>
              <span id="summary-discount-val">- Rp 0</span>
            </div>

            <!-- Pajak & Asuransi Perjalanan -->
            <div class="flex flex-wrap justify-between items-center gap-2 pt-3 border-t border-ocean-800/80 text-xs text-slate-300">
              <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                <input type="checkbox" id="toggle-tax-insurance" checked class="w-4 h-4 accent-kunyit-500 rounded">
                <span>Sertakan Pajak Daerah &amp; Asuransi Perjalanan (5%)</span>
              </label>
              <span id="summary-tax-insurance" class="font-semibold text-white">Rp 0</span>
            </div>
          </div>

          <div class="pt-4 border-t border-ocean-700">
            <div class="flex justify-between items-baseline mb-1">
              <span class="text-sm text-slate-300">Total Estimasi Harga</span>
              <span id="summary-grand-total" class="text-2xl sm:text-3xl font-extrabold text-kunyit-400">Rp 0</span>
            </div>
            <p class="text-xs text-slate-400 text-right mb-5">Termasuk perlindungan asuransi &amp; pajak resmi didiloka.com</p>

            <button type="button" id="btn-book-now" class="w-full py-4 px-6 rounded-xl bg-kunyit-500 hover:bg-kunyit-600 text-white font-bold text-base shadow-lg transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-file-invoice-dollar"></i>
              <span>Buat Simulasi Invoice Pemesanan</span>
            </button>

            <!-- Integrasi Saluran OTA & WhatsApp (Sesuai BMC) -->
            <div class="mt-6 pt-5 border-t border-ocean-800">
              <p class="text-xs text-center text-slate-400 mb-3">Saluran pemesanan &amp; konsultasi resmi didiloka.com:</p>
              <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                <button type="button" onclick="openChannelToast('WhatsApp Business didiloka.com')" class="py-2 px-2 rounded-lg bg-emerald-600/20 hover:bg-emerald-600/30 border border-emerald-500/40 text-emerald-300 text-xs font-bold transition">
                  <i class="fa-brands fa-whatsapp mr-1"></i>WhatsApp
                </button>
                <button type="button" onclick="openChannelToast('Traveloka Xperience')" class="py-2 px-2 rounded-lg bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/40 text-sky-300 text-xs font-bold transition">
                  Traveloka
                </button>
                <button type="button" onclick="openChannelToast('Tiket.com To Do')" class="py-2 px-2 rounded-lg bg-blue-500/20 hover:bg-blue-500/30 border border-blue-400/40 text-blue-300 text-xs font-bold transition">
                  Tiket.com
                </button>
                <button type="button" onclick="openChannelToast('Klook (Wisman)')" class="py-2 px-2 rounded-lg bg-orange-500/20 hover:bg-orange-500/30 border border-orange-400/40 text-orange-300 text-xs font-bold transition">
                  Klook
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 6. INFORMASI USAHA BERBASIS BMC USAHA WISATA ==================== -->
  <section id="bmc-usaha" class="py-16 lg:py-24 bg-sand-100 border-b border-sand-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-14">
        <span class="text-xs font-bold uppercase tracking-widest text-kunyit-600">Business Model Canvas Usaha Wisata</span>
        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-ocean-900 mt-2">Fondasi Operasional, Kemitraan &amp; Keamanan didiloka.com</h2>
        <p class="text-slate-600 mt-3 text-base">Struktur bisnis kami dirancang berkelanjutan untuk memberikan pengalaman terbaik sekaligus menggerakkan ekonomi lokal.</p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6 mb-10">
        <!-- BMC 1: Proposisi Nilai -->
        <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm">
          <div class="w-11 h-11 rounded-xl bg-ocean-50 text-ocean-800 flex items-center justify-center text-lg mb-4">
            <i class="fa-solid fa-gem"></i>
          </div>
          <h3 class="font-serif text-lg font-bold text-ocean-900 mb-2">Proposisi Nilai</h3>
          <p class="text-xs text-slate-600 leading-relaxed">
            Menyajikan perjalanan yang <strong>otentik</strong> (budaya Melayu &amp; alam Kepri), <strong>aman</strong> (asuransi penuh &amp; pemandu bersertifikat), serta <strong>terjangkau</strong> dengan rincian tarif terbuka.
          </p>
        </div>

        <!-- BMC 2: Saluran & Hubungan Pelanggan -->
        <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm">
          <div class="w-11 h-11 rounded-xl bg-kunyit-50 text-kunyit-600 flex items-center justify-center text-lg mb-4">
            <i class="fa-solid fa-share-nodes"></i>
          </div>
          <h3 class="font-serif text-lg font-bold text-ocean-900 mb-2">Saluran &amp; Hubungan</h3>
          <p class="text-xs text-slate-600 leading-relaxed">
            Terhubung lewat <strong>didiloka.com</strong>, OTA (Traveloka, Tiket.com, Klook), Instagram/TikTok, dan WhatsApp. Kami menjaga loyalitas melalui ulasan terverifikasi, poin member, dan kode referral.
          </p>
        </div>

        <!-- BMC 3: Mitra Utama -->
        <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm">
          <div class="w-11 h-11 rounded-xl bg-ocean-50 text-ocean-800 flex items-center justify-center text-lg mb-4">
            <i class="fa-solid fa-people-group"></i>
          </div>
          <h3 class="font-serif text-lg font-bold text-ocean-900 mb-2">Mitra Utama</h3>
          <p class="text-xs text-slate-600 leading-relaxed">
            Berkolaborasi erat dengan <strong>warga lokal</strong> (homestay, bentor, pengrajin), <strong>hotel &amp; resort</strong>, penyedia <strong>transportasi</strong> (pompong, mobil, bus), serta <strong>Pemda &amp; Dinas Pariwisata</strong>.
          </p>
        </div>

        <!-- BMC 4: Keamanan, Lisensi & Struktur Biaya -->
        <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm">
          <div class="w-11 h-11 rounded-xl bg-kunyit-50 text-kunyit-600 flex items-center justify-center text-lg mb-4">
            <i class="fa-solid fa-file-shield"></i>
          </div>
          <h3 class="font-serif text-lg font-bold text-ocean-900 mb-2">Keamanan &amp; Lisensi</h3>
          <p class="text-xs text-slate-600 leading-relaxed">
            Beroperasi dengan izin resmi TDUP, keanggotaan ASITA, pemandu berlisensi, serta alokasi biaya terukur pada SDM/pemandu, perawatan armada, promosi, dan lisensi/asuransi.
          </p>
        </div>
      </div>

      <!-- Transparansi Keamanan & Lisensi Strip -->
      <div class="bg-white rounded-2xl p-6 border border-ocean-800/20 shadow-sm flex flex-col lg:flex-row items-start lg:items-center justify-between gap-6">
        <div class="space-y-1">
          <span class="text-xs font-bold uppercase tracking-wider text-ocean-800 flex items-center gap-1.5">
            <i class="fa-solid fa-circle-check text-emerald-600"></i> Transparansi Keamanan &amp; Legalitas didiloka.com
          </span>
          <h4 class="font-serif text-xl font-bold text-ocean-900">Terdaftar Resmi &amp; Dilindungi Asuransi Perjalanan</h4>
          <p class="text-xs text-slate-600">
            No. TDUP: <strong>556/0182/DPMPTSP-BTM</strong> • Anggota <strong>ASITA Kepulauan Riau</strong> • Alamat Kantor: <strong>Komplek Rumah Marchelia Blok B 35, Batam Center, Batam, Kepulauan Riau</strong>.
          </p>
        </div>
        <div class="flex flex-wrap gap-2 shrink-0 text-xs font-bold">
          <span class="px-3.5 py-2 rounded-xl bg-ocean-50 text-ocean-900 border border-ocean-100"><i class="fa-solid fa-shield text-ocean-800 mr-1.5"></i>Asuransi All-Risk Tour</span>
          <span class="px-3.5 py-2 rounded-xl bg-kunyit-50 text-kunyit-600 border border-kunyit-500/20"><i class="fa-solid fa-headset mr-1.5"></i>Support 24/7 (halo@didiloka.com)</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 7. ULASAN PELANGGAN & FAQ SINGKAT ==================== -->
  <section id="ulasan" class="py-16 lg:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center max-w-3xl mx-auto mb-14">
      <span class="text-xs font-bold uppercase tracking-widest text-kunyit-600">Testimoni &amp; Pertanyaan Umum</span>
      <h2 class="font-serif text-3xl sm:text-4xl font-bold text-ocean-900 mt-2">Ulasan Pelanggan &amp; FAQ didiloka.com</h2>
      <p class="text-slate-600 mt-3 text-base">Pengalaman nyata wisatawan di didiloka.com dan jawaban cepat seputar pemesanan paket maupun layanan tambahan.</p>
    </div>

    <!-- 4 Testimoni Segmen -->
    <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6 mb-14">
      <!-- Testimoni 1: Backpacker -->
      <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-4">
            <span class="px-2.5 py-1 rounded-lg bg-ocean-50 text-ocean-800 text-xs font-bold">Backpacker</span>
            <div class="text-kunyit-400 text-xs">
              <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
            </div>
          </div>
          <p class="text-sm text-slate-600 italic leading-relaxed mb-4">
            "Booking di didiloka.com sangat praktis! Open trip-nya hemat, naik pompong ke Pulau Penyengat berasa banget nuansa sejarah Melayunya."
          </p>
        </div>
        <div class="flex items-center gap-3 pt-4 border-t border-sand-100">
          <div class="w-9 h-9 rounded-full bg-ocean-800 text-white font-bold text-xs flex items-center justify-center">AR</div>
          <div>
            <p class="text-xs font-bold text-ocean-900">Andika Pratama</p>
            <p class="text-[11px] text-slate-500">Solo Traveler • Jakarta</p>
          </div>
        </div>
      </div>

      <!-- Testimoni 2: Keluarga -->
      <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-4">
            <span class="px-2.5 py-1 rounded-lg bg-kunyit-50 text-kunyit-600 text-xs font-bold">Keluarga</span>
            <div class="text-kunyit-400 text-xs">
              <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
            </div>
          </div>
          <p class="text-sm text-slate-600 italic leading-relaxed mb-4">
            "Anak-anak senang sekali keliling Penyengat naik bentor dan belajar lipat tanjak Melayu. Mobil privat nyaman dan pemandunya sangat ramah."
          </p>
        </div>
        <div class="flex items-center gap-3 pt-4 border-t border-sand-100">
          <div class="w-9 h-9 rounded-full bg-kunyit-500 text-white font-bold text-xs flex items-center justify-center">SR</div>
          <div>
            <p class="text-xs font-bold text-ocean-900">Keluarga Ibu Sari</p>
            <p class="text-[11px] text-slate-500">5 Peserta • Bandung</p>
          </div>
        </div>
      </div>

      <!-- Testimoni 3: Wisman -->
      <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-4">
            <span class="px-2.5 py-1 rounded-lg bg-ocean-50 text-ocean-800 text-xs font-bold">Wisman</span>
            <div class="text-kunyit-400 text-xs">
              <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
            </div>
          </div>
          <p class="text-sm text-slate-600 italic leading-relaxed mb-4">
            "Our English-speaking guide from didiloka.com shared rich Riau-Lingga stories and arranged a memorable Malay culinary experience."
          </p>
        </div>
        <div class="flex items-center gap-3 pt-4 border-t border-sand-100">
          <div class="w-9 h-9 rounded-full bg-ocean-800 text-white font-bold text-xs flex items-center justify-center">DC</div>
          <div>
            <p class="text-xs font-bold text-ocean-900">Daniel Chen</p>
            <p class="text-[11px] text-slate-500">International Guest • Singapore</p>
          </div>
        </div>
      </div>

      <!-- Testimoni 4: Korporat -->
      <div class="bg-white rounded-2xl p-6 border border-sand-200 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-4">
            <span class="px-2.5 py-1 rounded-lg bg-kunyit-50 text-kunyit-600 text-xs font-bold">Korporat</span>
            <div class="text-kunyit-400 text-xs">
              <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
            </div>
          </div>
          <p class="text-sm text-slate-600 italic leading-relaxed mb-4">
            "Outing 40 karyawan berjalan rapi dari penjemputan bus, team building pantai, hingga gala dinner. Invoice jelas dan tim responsif!"
          </p>
        </div>
        <div class="flex items-center gap-3 pt-4 border-t border-sand-100">
          <div class="w-9 h-9 rounded-full bg-kunyit-500 text-white font-bold text-xs flex items-center justify-center">PT</div>
          <div>
            <p class="text-xs font-bold text-ocean-900">HRD PT Maju Bersama</p>
            <p class="text-[11px] text-slate-500">40 Peserta • Surabaya</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Loyalty & Referral Banner -->
    <div class="bg-gradient-to-r from-ocean-800 to-ocean-950 rounded-2xl p-8 sm:p-10 text-white flex flex-col lg:flex-row items-center justify-between gap-8 shadow-lg mb-16">
      <div class="space-y-2 max-w-2xl">
        <div class="inline-flex items-center gap-2 text-kunyit-400 text-xs font-bold uppercase tracking-wider">
          <i class="fa-solid fa-crown"></i> Komunitas Loyalitas didiloka.com
        </div>
        <h3 class="font-serif text-2xl sm:text-3xl font-bold">Kumpulkan Poin Loyalitas &amp; Gunakan Kode Referral</h3>
        <p class="text-sm text-slate-300 leading-relaxed">
          Setiap pemesanan di <strong>didiloka.com</strong> memberi poin loyalitas yang dapat ditukar potongan biaya trip berikutnya atau suvenir khas. Gunakan kode promo <span class="font-mono font-bold text-kunyit-400 bg-white/10 px-2 py-0.5 rounded">DIDILOKA5</span> di kalkulator untuk diskon tambahan 5%!
        </p>
      </div>
      <div class="flex flex-col sm:flex-row gap-3 w-full lg:w-auto shrink-0">
        <button type="button" onclick="copyReferralCode()" class="px-6 py-3.5 rounded-xl bg-kunyit-500 hover:bg-kunyit-600 text-white font-bold text-sm transition flex items-center justify-center gap-2">
          <i class="fa-regular fa-copy"></i>
          <span id="copy-btn-text">Salin Kode: DIDILOKA5</span>
        </button>
      </div>
    </div>

    <!-- FAQ Singkat Interaktif -->
    <div class="max-w-4xl mx-auto">
      <div class="text-center mb-8">
        <span class="text-xs font-bold uppercase tracking-widest text-ocean-800">Pertanyaan yang Sering Diajukan</span>
        <h3 class="font-serif text-2xl sm:text-3xl font-bold text-ocean-900 mt-1">FAQ Singkat Didiloka Tour &amp; Travel</h3>
      </div>

      <div id="faq-list" class="space-y-3">
        <!-- FAQ 1 -->
        <div class="faq-item bg-white rounded-2xl border border-sand-200 overflow-hidden">
          <button type="button" class="faq-trigger w-full px-6 py-4 text-left flex justify-between items-center gap-4 font-bold text-sm sm:text-base text-ocean-900 hover:bg-sand-50 transition">
            <span>Bagaimana cara memesan paket wisata di didiloka.com?</span>
            <i class="fa-solid fa-chevron-down text-kunyit-600 text-xs transition-transform"></i>
          </button>
          <div class="faq-content hidden px-6 pb-5 text-xs sm:text-sm text-slate-600 leading-relaxed border-t border-sand-100 pt-3">
            Anda dapat memilih paket pada bagian Katalog, melihat rincian itinerary dan fasilitasnya, lalu menggunakan Kalkulator Estimasi Harga untuk mengatur jumlah peserta, add-ons, dan mencetak/menyalin simulasi invoice sebelum dikonfirmasi oleh tim reservasi di <strong>halo@didiloka.com</strong> atau WhatsApp resmi.
          </div>
        </div>

        <!-- FAQ 2 -->
        <div class="faq-item bg-white rounded-2xl border border-sand-200 overflow-hidden">
          <button type="button" class="faq-trigger w-full px-6 py-4 text-left flex justify-between items-center gap-4 font-bold text-sm sm:text-base text-ocean-900 hover:bg-sand-50 transition">
            <span>Apakah harga paket sudah termasuk asuransi perjalanan dan pajak?</span>
            <i class="fa-solid fa-chevron-down text-kunyit-600 text-xs transition-transform"></i>
          </button>
          <div class="faq-content hidden px-6 pb-5 text-xs sm:text-sm text-slate-600 leading-relaxed border-t border-sand-100 pt-3">
            Ya, seluruh paket standar di didiloka.com mencakup perlindungan asuransi perjalanan peserta, dan pada kalkulator estimasi harga ditampilkan pula rincian estimasi pajak daerah &amp; asuransi (5%) serta diskon grup otomatis untuk rombongan ≥10 atau ≥25 orang secara transparan.
          </div>
        </div>

        <!-- FAQ 3 -->
        <div class="faq-item bg-white rounded-2xl border border-sand-200 overflow-hidden">
          <button type="button" class="faq-trigger w-full px-6 py-4 text-left flex justify-between items-center gap-4 font-bold text-sm sm:text-base text-ocean-900 hover:bg-sand-50 transition">
            <span>Bisakah memesan add-ons seperti sewa mobil, kamera/snorkeling, tiket ferry, atau merchandise saja?</span>
            <i class="fa-solid fa-chevron-down text-kunyit-600 text-xs transition-transform"></i>
          </button>
          <div class="faq-content hidden px-6 pb-5 text-xs sm:text-sm text-slate-600 leading-relaxed border-t border-sand-100 pt-3">
            Tentu saja. Anda dapat mencentang add-ons yang dibutuhkan di kalkulator atau menghubungi tim kami di <strong>halo@didiloka.com</strong> untuk pemesanan layanan pendukung maupun suvenir khas Melayu secara terpisah.
          </div>
        </div>

        <!-- FAQ 4 -->
        <div class="faq-item bg-white rounded-2xl border border-sand-200 overflow-hidden">
          <button type="button" class="faq-trigger w-full px-6 py-4 text-left flex justify-between items-center gap-4 font-bold text-sm sm:text-base text-ocean-900 hover:bg-sand-50 transition">
            <span>Apakah tersedia pemandu berbahasa Inggris untuk wisatawan mancanegara (Wisman)?</span>
            <i class="fa-solid fa-chevron-down text-kunyit-600 text-xs transition-transform"></i>
          </button>
          <div class="faq-content hidden px-6 pb-5 text-xs sm:text-sm text-slate-600 leading-relaxed border-t border-sand-100 pt-3">
            Ya, paket khusus segmen Wisman didampingi oleh pemandu budaya berlisensi yang fasih berbahasa Inggris serta menguasai sejarah Kesultanan Melayu Riau-Lingga dan kuliner lokal.
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 8. FOOTER & KEMITRAAN ==================== -->
  <footer class="bg-ocean-950 text-slate-300 border-t border-ocean-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-10">
        <!-- Brand Info -->
        <div class="space-y-4">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-ocean-800 text-kunyit-400 flex items-center justify-center text-lg">
              <i class="fa-solid fa-compass"></i>
            </div>
            <div>
              <span class="font-serif font-bold text-lg text-white block leading-tight">didiloka.com</span>
              <span class="text-xs font-semibold uppercase text-kunyit-400">Didiloka Tour &amp; Travel</span>
            </div>
          </div>
          <p class="text-xs text-slate-400 leading-relaxed">
            Didiloka Tour &amp; Travel (didiloka.com) menghadirkan paket wisata Batam, Pulau Penyengat, serta eksplorasi budaya &amp; alam Kepulauan Riau yang otentik, aman, dan terjangkau.
          </p>
          <div class="pt-2">
            <span class="inline-block text-[11px] font-semibold bg-ocean-900 border border-ocean-700 text-kunyit-400 px-3 py-1.5 rounded-lg">
              Izin Resmi TDUP: 556/0182/DPMPTSP-BTM • Anggota ASITA Kepri
            </span>
          </div>
        </div>

        <!-- Mitra Utama (BMC Key Partnerships) -->
        <div>
          <h4 class="font-serif text-base font-bold text-white mb-4">Mitra Strategis Kami</h4>
          <ul class="space-y-2.5 text-xs text-slate-400">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-handshake text-kunyit-400 mt-0.5"></i>
              <span>Kelompok Sadar Wisata (Pokdarwis) &amp; Warga Lokal Pulau Penyengat</span>
            </li>
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-hotel text-kunyit-400 mt-0.5"></i>
              <span>Jaringan Hotel Bintang 3/4 &amp; Resort Pantai Batam</span>
            </li>
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-ship text-kunyit-400 mt-0.5"></i>
              <span>Paguyuban Kapal Pompong, Bentor &amp; PO Bus Pariwisata</span>
            </li>
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-landmark text-kunyit-400 mt-0.5"></i>
              <span>Dinas Kebudayaan &amp; Pariwisata Kota Batam &amp; Tanjungpinang</span>
            </li>
          </ul>
        </div>

        <!-- Navigasi Cepat -->
        <div>
          <h4 class="font-serif text-base font-bold text-white mb-4">Layanan didiloka.com</h4>
          <ul class="space-y-2.5 text-xs text-slate-400">
            <li><a href="#katalog" class="hover:text-kunyit-400 transition">Open Trip Backpacker 3H2M</a></li>
            <li><a href="#katalog" class="hover:text-kunyit-400 transition">Private Trip Keluarga</a></li>
            <li><a href="#katalog" class="hover:text-kunyit-400 transition">International Cultural Explorer (Wisman)</a></li>
            <li><a href="#katalog" class="hover:text-kunyit-400 transition">Corporate Outing &amp; Team Building</a></li>
            <li><a href="#katalog" class="hover:text-kunyit-400 transition">Eksplorasi Budaya &amp; Alam Kepri</a></li>
            <li><a href="#layanan-tambahan" class="hover:text-kunyit-400 transition">Sewa Mobil, Ferry &amp; Merchandise</a></li>
          </ul>
        </div>

        <!-- Kontak & Layanan Darurat 24 Jam -->
        <div>
          <h4 class="font-serif text-base font-bold text-white mb-4">Kontak &amp; Bantuan 24 Jam</h4>
          <ul class="space-y-3 text-xs text-slate-400">
            <li class="flex items-start gap-2.5">
              <i class="fa-solid fa-location-dot text-kunyit-400 mt-0.5"></i>
              <span>Komplek Rumah Marchelia Blok B 35, Batam Center, Batam, Kepulauan Riau</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-envelope text-kunyit-400"></i>
              <a href="mailto:halo@didiloka.com" class="hover:text-kunyit-400 transition">halo@didiloka.com</a>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-globe text-kunyit-400"></i>
              <span>https://didiloka.com</span>
            </li>
            <li class="p-3 rounded-xl bg-red-950/60 border border-red-800/60 text-red-200">
              <span class="font-bold block text-white mb-0.5"><i class="fa-solid fa-phone-volume text-red-400 mr-1.5"></i>Hotline Darurat Wisata 24 Jam:</span>
              <a href="tel:+628218080245" class="hover:text-white underline transition">0821-8080-245 (08218080245) — Siaga Pemandu &amp; Medis</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="mt-12 pt-8 border-t border-ocean-900 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-slate-500">
        <p>&copy; 2026 didiloka.com — Didiloka Tour &amp; Travel. Seluruh Hak Cipta Dilindungi.</p>
        <div class="flex items-center gap-4 text-base text-slate-400">
          <a href="#ulasan" aria-label="Instagram" class="hover:text-kunyit-400 transition"><i class="fa-brands fa-instagram"></i></a>
          <a href="#ulasan" aria-label="TikTok" class="hover:text-kunyit-400 transition"><i class="fa-brands fa-tiktok"></i></a>
          <a href="mailto:halo@didiloka.com" aria-label="Email halo@didiloka.com" class="hover:text-kunyit-400 transition"><i class="fa-solid fa-envelope"></i></a>
        </div>
      </div>
    </div>
  </footer>

  <!-- ==================== MODAL 1: DETAIL ITINERARY PAKET ==================== -->
  <div id="itinerary-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ocean-950/80 backdrop-blur-sm p-4 overflow-y-auto">
    <div class="bg-white rounded-2xl max-w-2xl w-full overflow-hidden shadow-2xl border border-sand-200 my-8">
      <div class="bg-ocean-900 text-white p-6 flex justify-between items-start">
        <div>
          <span id="modal-pkg-badge" class="text-xs font-bold uppercase tracking-wider text-kunyit-400 block mb-1">Segmen</span>
          <h3 id="modal-pkg-title" class="font-serif text-2xl font-bold">Judul Paket</h3>
        </div>
        <button id="close-itinerary-modal" aria-label="Tutup Modal" class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <div class="p-6 sm:p-8 space-y-6 max-h-[75vh] overflow-y-auto">
        <div class="flex flex-wrap justify-between items-center gap-4 p-4 rounded-xl bg-sand-50 border border-sand-200">
          <div>
            <span class="text-xs text-slate-500 block">Harga Paket</span>
            <span id="modal-pkg-price" class="text-2xl font-extrabold text-kunyit-600">Rp 0</span>
          </div>
          <div>
            <span class="text-xs text-slate-500 block">Target &amp; Kuota</span>
            <span id="modal-pkg-target" class="text-sm font-bold text-ocean-900">Info Peserta</span>
          </div>
        </div>

        <!-- Rincian Per Hari -->
        <div>
          <h4 class="font-serif text-lg font-bold text-ocean-900 mb-3">Rincian Itinerary (Hari ke-1, ke-2 &amp; ke-3)</h4>
          <div id="modal-itinerary-days" class="space-y-3">
            <!-- Injected by JS -->
          </div>
        </div>

        <!-- Fasilitas Termasuk & Tidak Termasuk -->
        <div class="grid sm:grid-cols-2 gap-4">
          <div class="p-4 rounded-xl bg-emerald-50/60 border border-emerald-200/80">
            <h4 class="font-serif text-base font-bold text-emerald-900 mb-2.5 flex items-center gap-1.5">
              <i class="fa-solid fa-circle-check text-emerald-600"></i> Fasilitas Termasuk
            </h4>
            <ul id="modal-facilities-list" class="space-y-2 text-xs text-slate-700">
              <!-- Injected by JS -->
            </ul>
          </div>

          <div class="p-4 rounded-xl bg-rose-50/60 border border-rose-200/80">
            <h4 class="font-serif text-base font-bold text-rose-900 mb-2.5 flex items-center gap-1.5">
              <i class="fa-solid fa-circle-xmark text-rose-600"></i> Tidak Termasuk
            </h4>
            <ul id="modal-exclusions-list" class="space-y-2 text-xs text-slate-700">
              <!-- Injected by JS -->
            </ul>
          </div>
        </div>
      </div>

      <div class="p-5 bg-sand-50 border-t border-sand-200 flex justify-end gap-3">
        <button type="button" id="close-itinerary-btn-secondary" class="px-5 py-2.5 rounded-xl border border-sand-200 bg-white text-slate-700 text-sm font-bold hover:bg-sand-100 transition">
          Tutup
        </button>
        <button type="button" id="modal-select-pkg-btn" class="px-6 py-2.5 rounded-xl bg-kunyit-500 hover:bg-kunyit-600 text-white text-sm font-bold transition">
          Pilih Paket &amp; Hitung Harga
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 2: KONFIRMASI SIMULASI BOOKING (INVOICE) ==================== -->
  <div id="invoice-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ocean-950/80 backdrop-blur-sm p-4 overflow-y-auto">
    <div id="invoice-printable-card" class="bg-white rounded-2xl max-w-lg w-full overflow-hidden shadow-2xl border border-sand-200 my-8">
      <div class="bg-ocean-900 text-white p-6 flex items-center justify-between">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-kunyit-400 block">didiloka.com • Didiloka Tour &amp; Travel</span>
          <h3 class="font-serif text-2xl font-bold mt-0.5">Simulasi Invoice Pemesanan</h3>
        </div>
        <div class="w-11 h-11 rounded-xl bg-white/10 flex items-center justify-center text-kunyit-400 text-xl">
          <i class="fa-solid fa-receipt"></i>
        </div>
      </div>

      <div class="p-6 space-y-3.5 text-sm">
        <div class="flex justify-between items-center pb-3 border-b border-sand-200">
          <span class="text-xs text-slate-500">Nomor Invoice</span>
          <span id="inv-number" class="font-mono font-bold text-ocean-900">INV-DDL-2026-001</span>
        </div>
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-500">Nama Pemesan</span>
          <span id="inv-name" class="font-bold text-slate-800">-</span>
        </div>
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-500">Tanggal Keberangkatan</span>
          <span id="inv-date" class="font-semibold text-slate-800">-</span>
        </div>
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-500">Paket Wisata</span>
          <span id="inv-package" class="font-bold text-ocean-800 text-right">-</span>
        </div>
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-500">Jumlah Peserta</span>
          <span id="inv-pax" class="font-semibold text-slate-800">-</span>
        </div>
        <div class="pt-3 border-t border-sand-200">
          <span class="text-xs text-slate-500 block mb-1">Add-ons &amp; Perhitungan Ringkas:</span>
          <p id="inv-addons" class="text-xs font-medium text-slate-700">-</p>
          <p id="inv-adjustments" class="text-xs text-slate-600 mt-1">-</p>
        </div>
        <div class="p-4 rounded-xl bg-ocean-50 border border-ocean-100 flex justify-between items-center">
          <span class="font-bold text-ocean-900">Total Estimasi Tagihan</span>
          <span id="inv-total" class="text-xl font-extrabold text-kunyit-600">Rp 0</span>
        </div>
        <p class="text-[11px] text-slate-500 text-center">
          Kantor Resmi: <strong>Komplek Rumah Marchelia Blok B 35, Batam Center, Batam, Kepulauan Riau</strong> • Hotline: <strong>0821-8080-245 (08218080245)</strong> • Konfirmasi melalui <strong>didiloka.com</strong> atau <strong>halo@didiloka.com</strong>.
        </p>
      </div>

      <div class="no-print p-5 bg-sand-50 border-t border-sand-200 grid grid-cols-1 sm:grid-cols-3 gap-2.5">
        <button type="button" id="copy-invoice-btn" class="py-2.5 px-3 rounded-xl bg-ocean-800 hover:bg-ocean-900 text-white text-xs font-bold transition flex items-center justify-center gap-1.5">
          <i class="fa-regular fa-copy"></i> Salin Invoice
        </button>
        <button type="button" id="print-invoice-btn" class="py-2.5 px-3 rounded-xl bg-kunyit-500 hover:bg-kunyit-600 text-white text-xs font-bold transition flex items-center justify-center gap-1.5">
          <i class="fa-solid fa-print"></i> Cetak Invoice
        </button>
        <button type="button" id="close-invoice-modal" class="py-2.5 px-3 rounded-xl border border-sand-200 bg-white text-slate-700 text-xs font-bold hover:bg-sand-100 transition">
          Tutup
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 2: KONFIRMASI SIMULASI BOOKING (INVOICE) ==================== -->
  <div id="invoice-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ocean-950/80 backdrop-blur-sm p-4 overflow-y-auto">
    <div class="bg-white rounded-2xl max-w-lg w-full overflow-hidden shadow-2xl border border-sand-200 my-8">
      <div class="bg-emerald-700 text-white p-6 text-center">
        <div class="w-14 h-14 rounded-full bg-white/20 flex items-center justify-center text-2xl mx-auto mb-3">
          <i class="fa-solid fa-check"></i>
        </div>
        <h3 class="font-serif text-2xl font-bold">Simulasi Pemesanan Berhasil!</h3>
        <p class="text-xs text-emerald-100 mt-1">Invoice sementara telah dibuat untuk rencana wisata Anda</p>
      </div>

      <div class="p-6 space-y-4 text-sm">
        <div class="flex justify-between items-center pb-3 border-b border-sand-200">
          <span class="text-xs text-slate-500">Nomor Invoice</span>
          <span id="inv-number" class="font-mono font-bold text-ocean-900">INV-NO-2026-001</span>
        </div>
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-500">Nama Pemesan</span>
          <span id="inv-name" class="font-bold text-slate-800">-</span>
        </div>
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-500">Tanggal Keberangkatan</span>
          <span id="inv-date" class="font-semibold text-slate-800">-</span>
        </div>
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-500">Paket Wisata</span>
          <span id="inv-package" class="font-bold text-ocean-800 text-right">-</span>
        </div>
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-500">Jumlah Peserta</span>
          <span id="inv-pax" class="font-semibold text-slate-800">-</span>
        </div>
        <div class="pt-3 border-t border-sand-200">
          <span class="text-xs text-slate-500 block mb-1">Layanan Tambahan:</span>
          <p id="inv-addons" class="text-xs font-medium text-slate-700">-</p>
        </div>
        <div class="p-4 rounded-xl bg-ocean-50 border border-ocean-100 flex justify-between items-center">
          <span class="font-bold text-ocean-900">Total Estimasi Tagihan</span>
          <span id="inv-total" class="text-xl font-extrabold text-kunyit-600">Rp 0</span>
        </div>
        <p class="text-[11px] text-slate-500 text-center">
          Tim reservasi Nusantara Otentik akan menghubungi Anda untuk konfirmasi ketersediaan jadwal dan penerbitan polis asuransi perjalanan.
        </p>
      </div>

      <div class="p-5 bg-sand-50 border-t border-sand-200 flex flex-col sm:flex-row gap-3">
        <button type="button" id="close-invoice-modal" class="flex-1 py-2.5 px-4 rounded-xl border border-sand-200 bg-white text-slate-700 text-xs font-bold hover:bg-sand-100 transition">
          Tutup
        </button>
        <button type="button" onclick="openChannelToast('WhatsApp Konfirmasi Invoice')" class="flex-1 py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition flex items-center justify-center gap-1.5">
          <i class="fa-brands fa-whatsapp text-sm"></i> Kirim Invoice ke WhatsApp
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== NOTIFICATION TOAST ==================== -->
  <div id="toast-notification" class="fixed bottom-5 right-5 z-50 hidden max-w-sm bg-ocean-950 text-white px-5 py-3.5 rounded-xl shadow-2xl border border-ocean-700 flex items-center gap-3 text-xs font-medium">
    <i class="fa-solid fa-circle-info text-kunyit-400 text-base"></i>
    <span id="toast-message">Notifikasi sistem</span>
  </div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    // 1. DATA PAKET WISATA (SESUAI BMC, DIDILOKA.COM & RENCANA PERJALANAN HARI KE-1, KE-2, KE-3)
    const tourPackages = [
      {
        id: 'backpacker',
        segmentLabel: 'Backpacker • Open Trip',
        title: 'Paket Backpacker (Hemat & Otentik)',
        price: 1150000,
        defaultPax: 10,
        targetInfo: 'Minimal 10 peserta / keberangkatan',
        duration: '3 Hari 2 Malam',
        image: 'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=900&q=80',
        fallbackImg: 'https://placehold.co/800x500/0F5257/FFFFFF?text=didiloka.com+%7C+Backpacker',
        summary: 'Eksplorasi hemat bersama komunitas traveler di didiloka.com. Menginap di homestay warga lokal, kuliner malam Nagoya, dan penyeberangan pompong ke Pulau Penyengat.',
        itinerary: [
          { day: 'Hari ke-1', desc: 'Penjemputan Bandara Hang Nadim / Pelabuhan – Check-in Homestay warga – Wisata kuliner malam Nagoya – Foto ikonik di Jembatan Barelang.' },
          { day: 'Hari ke-2', desc: 'Penyeberangan kapal pompong tradisional ke Pulau Penyengat – Tur sejarah Masjid Raya Sultan Riau & Balai Adat – Makan siang masakan Melayu otentik.' },
          { day: 'Hari ke-3', desc: 'Kunjungan sejarah Kampung Vietnam di Pulau Galang – Belanja oleh-oleh khas Batam – Pengantaran ke Bandara / Pelabuhan.' }
        ],
        facilities: [
          'Transportasi AC gabungan selama tur',
          'Homestay / Hostel lokal (1 kamar 4 orang)',
          'Kapal pompong PP ke Pulau Penyengat',
          'Tiket masuk objek wisata sesuai jadwal',
          'Pemandu lokal berlisensi & Asuransi perjalanan',
          'Merchandise gantungan kunci khas Melayu'
        ],
        exclusions: [
          'Tiket pesawat / kapal ferry menuju & dari Batam',
          'Pengeluaran makan & belanja pribadi di luar jadwal',
          'Tipping sukarela kru / pemandu & add-ons opsional'
        ]
      },
      {
        id: 'keluarga',
        segmentLabel: 'Keluarga • Private Trip',
        title: 'Paket Keluarga (Aman & Nyaman)',
        price: 2450000,
        defaultPax: 4,
        targetInfo: '4 – 6 orang (Privat Ramah Anak)',
        duration: '3 Hari 2 Malam',
        image: 'https://images.unsplash.com/photo-1540541338287-41700207dee6?auto=format&fit=crop&w=900&q=80',
        fallbackImg: 'https://placehold.co/800x500/D97724/FFFFFF?text=didiloka.com+%7C+Keluarga',
        summary: 'Liburan privat nyaman untuk keluarga. Menggunakan mobil pribadi, hotel bintang 3/4, keliling Pulau Penyengat naik bentor, dan workshop melipat tanjak Melayu.',
        itinerary: [
          { day: 'Hari ke-1', desc: 'Penjemputan privat – Makan siang seafood tepi laut – Check-in Hotel Bintang 3/4 – Wisata santai Ocarina Park & Pantai Nongsa.' },
          { day: 'Hari ke-2', desc: 'Tur privat ke Pulau Penyengat (keliling pulau naik becak motor/bentor) – Workshop budaya melipat tanjak Melayu – Makan malam keluarga.' },
          { day: 'Hari ke-3', desc: 'Wisata belanja bebas pajak (Duty Free) & sentra oleh-oleh kek lapis Batam – Pengantaran ke Bandara / Pelabuhan.' }
        ],
        facilities: [
          'Mobil privat (Avanza/Innova) + BBM & Supir',
          'Hotel Bintang 3/4 (1 kamar 2 orang + sarapan)',
          'Sewa becak motor (bentor) di Pulau Penyengat',
          'Workshop budaya Tanjak Melayu & tiket wisata',
          'Pemandu khusus keluarga & Asuransi penuh',
          'Merchandise kaos wisata didiloka.com'
        ],
        exclusions: [
          'Tiket transportasi kedatangan & kepulangan ke Batam',
          'Minibar hotel, laundry & belanja suvenir pribadi',
          'Layanan tambahan (add-ons) di luar paket standar'
        ]
      },
      {
        id: 'wisman',
        segmentLabel: 'Wisman • Cultural Immersion',
        title: 'Paket Wisman (International Explorer)',
        price: 2650000,
        defaultPax: 2,
        targetInfo: '2 – 8 pax (English-speaking licensed guide)',
        duration: '3 Hari 2 Malam',
        image: 'https://images.unsplash.com/photo-1537996194471-e657df975ab4?auto=format&fit=crop&w=900&q=80',
        fallbackImg: 'https://placehold.co/800x500/0B3138/FFFFFF?text=didiloka.com+%7C+Wisman',
        summary: 'Deep cultural immersion into the Riau-Lingga Sultanate heritage with a certified English-speaking guide, traditional Malay culinary class, and coastal sunset views.',
        itinerary: [
          { day: 'Hari ke-1', desc: 'Ferry Terminal / Airport pickup – Batam heritage walk & traditional coffee tasting – Barelang Bridge golden sunset & seafood dinner.' },
          { day: 'Hari ke-2', desc: 'Pulau Penyengat Royal Heritage tour (Sultan Riau Grand Mosque & Royal Tombs) – Interactive Malay Culinary class with local hosts.' },
          { day: 'Hari ke-3', desc: 'Galang Island historical site visit – Local artisan craft market – Transfer to Ferry Terminal / Airport.' }
        ],
        facilities: [
          'Private air-conditioned MPV & local transfers',
          'Boutique Heritage Hotel (3-Star/4-Star twin share)',
          'Licensed English-speaking cultural guide',
          'Hands-on Malay cooking class & scheduled meals',
          'Comprehensive travel insurance coverage',
          'Handwoven Malay Tanjak souvenir'
        ],
        exclusions: [
          'International ferry tickets (unless added via add-ons)',
          'Personal shopping, spa & optional extra beverages',
          'Visa / immigration fees (if applicable)'
        ]
      },
      {
        id: 'korporat',
        segmentLabel: 'Korporat • Company Outing',
        title: 'Paket Korporat (Outing & Team Building)',
        price: 2850000,
        defaultPax: 25,
        targetInfo: 'Minimal 25 peserta (Instansi / Perusahaan)',
        duration: '3 Hari 2 Malam',
        image: 'https://images.unsplash.com/photo-1528605248644-14dd04022da1?auto=format&fit=crop&w=900&q=80',
        fallbackImg: 'https://placehold.co/800x500/166B72/FFFFFF?text=didiloka.com+%7C+Korporat',
        summary: 'Perkuat kekompakan tim perusahaan dengan kegiatan Team Building & Fun Games di tepi pantai resort, Gala Dinner meriah, serta kunjungan budaya dan UMKM lokal.',
        itinerary: [
          { day: 'Hari ke-1', desc: 'Penjemputan bus pariwisata eksekutif – Check-in Resort pantai – Kegiatan Team Building & Fun Games – Gala Dinner & hiburan musik akustik.' },
          { day: 'Hari ke-2', desc: 'Tur budaya ke Pulau Penyengat & Jembatan Barelang – Kunjungan sentra UMKM lokal – Belanja oleh-oleh khas Kepulauan Riau.' },
          { day: 'Hari ke-3', desc: 'Acara bebas menikmati fasilitas resort – Check-out & pengantaran ke Bandara / Pelabuhan.' }
        ],
        facilities: [
          'Bus pariwisata eksekutif + kru operasional',
          'Akomodasi Resort tepi pantai (twin share)',
          'Aula, fasilitator & perlengkapan Team Building',
          'Gala Dinner, spanduk kegiatan & dokumentasi drone',
          'Asuransi kelompok & tim pendukung lapangan',
          'Merchandise tumbler & kaos seragam korporat'
        ],
        exclusions: [
          'Tiket penerbangan / ferry rombongan menuju Batam',
          'Permintaan hiburan khusus / kembang api di luar gala dinner',
          'Biaya tambahan kamar single supplement'
        ]
      },
      {
        id: 'budaya_alam',
        segmentLabel: 'Eksplorasi Budaya & Alam • Kepri',
        title: 'Paket Eksplorasi Budaya & Alam Kepri',
        price: 1750000,
        defaultPax: 6,
        targetInfo: '4 – 15 peserta (Budaya Melayu & Pesisir)',
        duration: '3 Hari 2 Malam',
        image: 'https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=900&q=80',
        fallbackImg: 'https://placehold.co/800x500/0F5257/FFFFFF?text=didiloka.com+%7C+Budaya+%26+Alam',
        summary: 'Perpaduan wisata alam bahari dan warisan budaya pesisir Kepulauan Riau: menyusuri hutan mangrove, pantai pasir putih, serta situs sejarah Melayu.',
        itinerary: [
          { day: 'Hari ke-1', desc: 'Penjemputan & sarapan lokal – Susur ekowisata mangrove & pantai pesisir – Menikmati senja di tepi selat Batam.' },
          { day: 'Hari ke-2', desc: 'Penyeberangan ke Pulau Penyengat – Jelajah situs sejarah Melayu, sumur tua & kuliner otak-otak – Sesi fotografi alam & budaya.' },
          { day: 'Hari ke-3', desc: 'Kunjungan sentra kerajinan alam & batik/tenun lokal – Belanja buah tangan – Pengantaran kepulangan.' }
        ],
        facilities: [
          'Transportasi darat & perahu wisata pesisir',
          'Akomodasi nyaman (twin/triple share)',
          'Tiket ekowisata alam & situs budaya',
          'Pemandu wisata budaya & alam + Asuransi',
          'Merchandise suvenir ramah lingkungan'
        ],
        exclusions: [
          'Tiket transportasi antarkota / ferry menuju lokasi awal',
          'Sewa perlengkapan snorkeling/kamera (tersedia di add-ons)',
          'Keperluan pribadi di luar itinerary'
        ]
      }
    ];

    // Format Rupiah Helper
    function formatRupiah(num) {
      return 'Rp ' + Math.round(num).toLocaleString('id-ID');
    }

    // 2. RENDER KATALOG PAKET WISATA & FILTER
    const packagesGrid = document.getElementById('packages-grid');
    const filterButtons = document.querySelectorAll('.filter-btn');

    function renderPackages(filterCategory = 'all') {
      packagesGrid.innerHTML = '';
      const filtered = filterCategory === 'all'
        ? tourPackages
        : tourPackages.filter(pkg => pkg.id === filterCategory);

      filtered.forEach(pkg => {
        const card = document.createElement('article');
        card.className = 'bg-white rounded-2xl overflow-hidden border border-sand-200 shadow-sm hover:shadow-lg transition flex flex-col justify-between';
        card.innerHTML = `
          <div>
            <div class="relative h-56 bg-ocean-900 overflow-hidden">
              <img src="${pkg.image}" onerror="this.src='${pkg.fallbackImg}'" alt="${pkg.title}" class="w-full h-full object-cover hover:scale-105 transition duration-500">
              <div class="absolute inset-0 bg-gradient-to-t from-ocean-950/75 via-transparent to-transparent"></div>
              <span class="absolute top-4 left-4 bg-ocean-900/90 backdrop-blur-sm text-kunyit-400 text-xs font-bold px-3.5 py-1.5 rounded-xl border border-white/10">
                ${pkg.segmentLabel}
              </span>
              <span class="absolute bottom-4 left-4 text-white text-xs font-semibold flex items-center gap-1.5">
                <i class="fa-regular fa-clock text-kunyit-400"></i> ${pkg.duration} • ${pkg.targetInfo}
              </span>
            </div>

            <div class="p-6 sm:p-7">
              <div class="flex flex-wrap justify-between items-baseline gap-2 mb-3">
                <h3 class="font-serif text-xl sm:text-2xl font-bold text-ocean-900">${pkg.title}</h3>
              </div>
              <p class="text-sm text-slate-600 leading-relaxed mb-5">${pkg.summary}</p>

              <!-- Ringkasan Itinerary Hari 1-3 -->
              <div class="bg-sand-50 rounded-xl p-4 border border-sand-200 space-y-2 text-xs">
                <p class="font-bold text-ocean-900 uppercase tracking-wider text-[11px] mb-1">Highlight Perjalanan:</p>
                ${pkg.itinerary.map(item => `
                  <div class="flex items-start gap-2">
                    <span class="font-bold text-kunyit-600 shrink-0">${item.day}:</span>
                    <span class="text-slate-700 line-clamp-1">${item.desc}</span>
                  </div>
                `).join('')}
              </div>
            </div>
          </div>

          <div class="px-6 sm:px-7 pb-6 pt-4 border-t border-sand-100 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <span class="text-xs text-slate-500 block">Harga Paket</span>
              <span class="text-2xl font-extrabold text-kunyit-600">${formatRupiah(pkg.price)}<span class="text-xs font-normal text-slate-500">/orang</span></span>
            </div>
            <div class="flex gap-2.5">
              <button type="button" onclick="openItineraryModal('${pkg.id}')" class="px-4 py-2.5 rounded-xl border border-ocean-800 text-ocean-800 hover:bg-ocean-50 text-xs font-bold transition">
                Lihat Detail Itinerary
              </button>
              <button type="button" onclick="selectPackageForCalculator('${pkg.id}')" class="px-4 py-2.5 rounded-xl bg-ocean-800 hover:bg-ocean-900 text-white text-xs font-bold transition">
                Pilih Paket
              </button>
            </div>
          </div>
        `;
        packagesGrid.appendChild(card);
      });
    }

    // Event listener tombol filter
    filterButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        filterButtons.forEach(b => {
          b.classList.remove('bg-ocean-800', 'text-white', 'shadow-sm');
          b.classList.add('bg-white', 'text-slate-700', 'border', 'border-sand-200');
        });
        btn.classList.remove('bg-white', 'text-slate-700', 'border', 'border-sand-200');
        btn.classList.add('bg-ocean-800', 'text-white', 'shadow-sm');
        renderPackages(btn.dataset.filter);
      });
    });

    // 3. MODAL DETAIL ITINERARY
    const itineraryModal = document.getElementById('itinerary-modal');
    let activeModalPackageId = 'keluarga';

    function openItineraryModal(pkgId) {
      const pkg = tourPackages.find(p => p.id === pkgId);
      if (!pkg) return;
      activeModalPackageId = pkgId;

      document.getElementById('modal-pkg-badge').textContent = pkg.segmentLabel;
      document.getElementById('modal-pkg-title').textContent = pkg.title;
      document.getElementById('modal-pkg-price').textContent = formatRupiah(pkg.price) + ' / orang';
      document.getElementById('modal-pkg-target').textContent = pkg.targetInfo;

      const daysContainer = document.getElementById('modal-itinerary-days');
      daysContainer.innerHTML = pkg.itinerary.map(item => `
        <div class="p-3.5 rounded-xl bg-ocean-50/70 border border-ocean-100">
          <span class="text-xs font-extrabold text-ocean-800 uppercase block mb-1">${item.day}</span>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${item.desc}</p>
        </div>
      `).join('');

      const facList = document.getElementById('modal-facilities-list');
      facList.innerHTML = pkg.facilities.map(fac => `
        <li class="flex items-start gap-2">
          <i class="fa-solid fa-circle-check text-emerald-600 mt-0.5 shrink-0"></i>
          <span>${fac}</span>
        </li>
      `).join('');

      const excList = document.getElementById('modal-exclusions-list');
      excList.innerHTML = (pkg.exclusions || []).map(exc => `
        <li class="flex items-start gap-2">
          <i class="fa-solid fa-circle-xmark text-rose-500 mt-0.5 shrink-0"></i>
          <span>${exc}</span>
        </li>
      `).join('');

      itineraryModal.classList.remove('hidden');
      itineraryModal.classList.add('flex');
    }

    function closeItineraryModal() {
      itineraryModal.classList.add('hidden');
      itineraryModal.classList.remove('flex');
    }

    document.getElementById('close-itinerary-modal').addEventListener('click', closeItineraryModal);
    document.getElementById('close-itinerary-btn-secondary').addEventListener('click', closeItineraryModal);
    document.getElementById('modal-select-pkg-btn').addEventListener('click', () => {
      closeItineraryModal();
      selectPackageForCalculator(activeModalPackageId);
    });

    // 4. KALKULATOR ESTIMASI HARGA REAL-TIME (PAKET, ADD-ONS, DISKON GRUP, PROMO & PAJAK/ASURANSI)
    const packageSelect = document.getElementById('package-select');
    const participantInput = document.getElementById('participant-count');
    const addonCar = document.getElementById('addon-car');
    const addonGear = document.getElementById('addon-gear');
    const addonFerry = document.getElementById('addon-ferry');
    const addonMerch = document.getElementById('addon-merch');
    const referralInput = document.getElementById('referral-code');
    const taxInsuranceToggle = document.getElementById('toggle-tax-insurance');
    let discountRate = 0;

    function getGroupDiscountRate(pax) {
      if (pax >= 25) return 0.10;
      if (pax >= 10) return 0.05;
      return 0;
    }

    function selectPackageForCalculator(pkgId) {
      const pkg = tourPackages.find(p => p.id === pkgId);
      if (!pkg) return;
      packageSelect.value = pkg.id;
      participantInput.value = pkg.defaultPax;
      updateCalculator();
      document.getElementById('kalkulator').scrollIntoView({ behavior: 'smooth' });
      showToast(`Memilih ${pkg.title} (${pkg.defaultPax} peserta) di didiloka.com`);
    }

    function quickSelectAddon(addonType) {
      if (addonType === 'car') addonCar.checked = true;
      if (addonType === 'gear') addonGear.checked = true;
      if (addonType === 'ferry') addonFerry.checked = true;
      if (addonType === 'merch') addonMerch.checked = true;
      updateCalculator();
      document.getElementById('kalkulator').scrollIntoView({ behavior: 'smooth' });
      showToast('Add-on berhasil ditambahkan ke kalkulator didiloka.com!');
    }

    function updateCalculator() {
      const selectedPkg = tourPackages.find(p => p.id === packageSelect.value) || tourPackages[1];
      let pax = parseInt(participantInput.value, 10);
      if (isNaN(pax) || pax < 1) pax = 1;

      document.getElementById('package-hint').textContent = `Target & Ketentuan: ${selectedPkg.targetInfo}`;

      const pkgSubtotal = selectedPkg.price * pax;
      document.getElementById('summary-pkg-name').textContent = selectedPkg.title;
      document.getElementById('summary-pkg-calc').textContent = `${pax} peserta × ${formatRupiah(selectedPkg.price)}`;
      document.getElementById('summary-pkg-subtotal').textContent = formatRupiah(pkgSubtotal);

      // Hitung Add-ons
      let addonsTotal = 0;
      const activeAddonsHTML = [];

      if (addonCar.checked) {
        const cost = 350000 * 3;
        addonsTotal += cost;
        activeAddonsHTML.push(`<div class="flex justify-between"><span>Sewa Mobil + Driver (3 Hari)</span><span>${formatRupiah(cost)}</span></div>`);
      }
      if (addonGear.checked) {
        const cost = 100000 * 3;
        addonsTotal += cost;
        activeAddonsHTML.push(`<div class="flex justify-between"><span>Kamera Aksi &amp; Snorkeling (3 Hari)</span><span>${formatRupiah(cost)}</span></div>`);
      }
      if (addonFerry.checked) {
        const cost = 750000 * pax;
        addonsTotal += cost;
        activeAddonsHTML.push(`<div class="flex justify-between"><span>Tiket Ferry Internasional PP (${pax} pax)</span><span>${formatRupiah(cost)}</span></div>`);
      }
      if (addonMerch.checked) {
        const cost = 85000 * pax;
        addonsTotal += cost;
        activeAddonsHTML.push(`<div class="flex justify-between"><span>Merchandise Khas Lokal (${pax} pax)</span><span>${formatRupiah(cost)}</span></div>`);
      }

      document.getElementById('summary-addons-subtotal').textContent = formatRupiah(addonsTotal);
      const addonsContainer = document.getElementById('summary-addons-list');
      addonsContainer.innerHTML = activeAddonsHTML.length > 0
        ? activeAddonsHTML.join('')
        : '<p class="italic">Belum ada add-ons dipilih.</p>';

      const combinedSubtotal = pkgSubtotal + addonsTotal;

      // Diskon Grup Otomatis (berdasarkan jumlah peserta)
      const groupRate = getGroupDiscountRate(pax);
      const groupDiscountAmount = combinedSubtotal * groupRate;
      const groupRow = document.getElementById('summary-group-discount-row');
      if (groupRate > 0) {
        groupRow.classList.remove('hidden');
        document.getElementById('summary-group-discount-label').textContent = `Diskon Grup (${Math.round(groupRate * 100)}% • ${pax} pax)`;
        document.getElementById('summary-group-discount-val').textContent = `- ${formatRupiah(groupDiscountAmount)}`;
      } else {
        groupRow.classList.add('hidden');
      }

      // Diskon Kode Promo / Referral
      const afterGroup = combinedSubtotal - groupDiscountAmount;
      const promoDiscountAmount = afterGroup * discountRate;
      const promoRow = document.getElementById('summary-discount-row');
      if (discountRate > 0) {
        promoRow.classList.remove('hidden');
        document.getElementById('summary-discount-val').textContent = `- ${formatRupiah(promoDiscountAmount)}`;
      // Estimasi Pajak & Asuransi Perjalanan (5% jika dicentang)
      const taxableBase = Math.max(0, combinedSubtotal - groupDiscountAmount - promoDiscountAmount);
      const isTaxIncluded = taxInsuranceToggle ? taxInsuranceToggle.checked : true;
      const taxInsuranceAmount = isTaxIncluded ? taxableBase * 0.05 : 0;
      document.getElementById('summary-tax-insurance').textContent = isTaxIncluded ? formatRupiah(taxInsuranceAmount) : 'Tidak disertakan (Rp 0)';

      const grandTotal = taxableBase + taxInsuranceAmount;
      document.getElementById('summary-grand-total').textContent = formatRupiah(grandTotal);
    }

    // Event listeners kalkulator
    packageSelect.addEventListener('change', () => {
      const pkg = tourPackages.find(p => p.id === packageSelect.value);
      if (pkg) participantInput.value = pkg.defaultPax;
      updateCalculator();
    });

    participantInput.addEventListener('input', updateCalculator);
    if (taxInsuranceToggle) {
      taxInsuranceToggle.addEventListener('change', updateCalculator);
    }
    document.getElementById('btn-minus-pax').addEventListener('click', () => {
      const current = parseInt(participantInput.value, 10) || 1;
      if (current > 1) {
        participantInput.value = current - 1;
        updateCalculator();
      }
    });
    document.getElementById('btn-plus-pax').addEventListener('click', () => {
      const current = parseInt(participantInput.value, 10) || 1;
      participantInput.value = current + 1;
      updateCalculator();
    });

    document.querySelectorAll('.addon-check').forEach(chk => {
      chk.addEventListener('change', updateCalculator);
    });

    // Promo code handler
    document.getElementById('apply-promo-btn').addEventListener('click', () => {
      const code = referralInput.value.trim().toUpperCase();
      const feedback = document.getElementById('promo-feedback');
      feedback.classList.remove('hidden');

      if (code === 'DIDILOKA5' || code === 'OTENTIK5' || code === 'DIDILOKA') {
        discountRate = 0.05;
        feedback.textContent = 'Kode promo valid! Diskon tambahan 5% berhasil diterapkan.';
        feedback.className = 'text-xs mt-1.5 text-emerald-600 font-bold';
      } else {
        discountRate = 0;
        feedback.textContent = 'Kode tidak ditemukan. Coba gunakan kode: DIDILOKA5';
        feedback.className = 'text-xs mt-1.5 text-red-600 font-medium';
      }
      updateCalculator();
    });

    // 5. SIMULASI BOOKING INVOICE MODAL, SALIN & CETAK
    const invoiceModal = document.getElementById('invoice-modal');
    let latestInvoiceText = '';

    document.getElementById('btn-book-now').addEventListener('click', () => {
      const nameVal = document.getElementById('customer-name').value.trim() || 'Tamu didiloka.com';
      const dateVal = document.getElementById('travel-date').value || 'Jadwal Fleksibel (2026)';
      const selectedPkg = tourPackages.find(p => p.id === packageSelect.value) || tourPackages[1];
      const pax = parseInt(participantInput.value, 10) || 1;

      const pkgSubtotal = selectedPkg.price * pax;
      let addonsTotal = 0;
      const selectedAddons = [];
      if (addonCar.checked) {
        addonsTotal += 1050000;
        selectedAddons.push('Sewa Mobil + Driver 3 Hari (Rp 1.050.000)');
      }
      if (addonGear.checked) {
        addonsTotal += 300000;
        selectedAddons.push('Kamera Aksi & Snorkeling 3 Hari (Rp 300.000)');
      }
      if (addonFerry.checked) {
        const ferryCost = 750000 * pax;
        addonsTotal += ferryCost;
        selectedAddons.push(`Tiket Ferry Internasional PP (${formatRupiah(ferryCost)})`);
      }
      if (addonMerch.checked) {
        const merchCost = 85000 * pax;
        addonsTotal += merchCost;
        selectedAddons.push(`Merchandise Khas Lokal (${formatRupiah(merchCost)})`);
      }

      const combinedSubtotal = pkgSubtotal + addonsTotal;
      const groupRate = getGroupDiscountRate(pax);
      const groupDisc = combinedSubtotal * groupRate;
      const afterGroup = combinedSubtotal - groupDisc;
      const promoDisc = afterGroup * discountRate;
      const taxable = Math.max(0, combinedSubtotal - groupDisc - promoDisc);
      const isTaxIncluded = taxInsuranceToggle ? taxInsuranceToggle.checked : true;
      const taxIns = isTaxIncluded ? taxable * 0.05 : 0;
      const totalVal = taxable + taxIns;

      const randomCode = Math.floor(1000 + Math.random() * 9000);
      const invNo = `INV-DDL-2026-${randomCode}`;
      const addonsText = selectedAddons.length > 0 ? selectedAddons.join('; ') : 'Tidak ada add-ons dipilih';
      const adjText = `Subtotal Paket & Add-ons: ${formatRupiah(combinedSubtotal)} | Diskon Grup: -${formatRupiah(groupDisc)} | Promo: -${formatRupiah(promoDisc)} | Pajak & Asuransi (${isTaxIncluded ? '5%' : 'Off'}): +${formatRupiah(taxIns)}`;

      document.getElementById('inv-number').textContent = invNo;
      document.getElementById('inv-name').textContent = nameVal;
      document.getElementById('inv-date').textContent = dateVal;
      document.getElementById('inv-package').textContent = selectedPkg.title;
      document.getElementById('inv-pax').textContent = `${pax} Orang`;
      document.getElementById('inv-addons').textContent = addonsText;
      document.getElementById('inv-adjustments').textContent = adjText;
      document.getElementById('inv-total').textContent = formatRupiah(totalVal);

      latestInvoiceText = [
        'SIMULASI INVOICE — didiloka.com (Didiloka Tour & Travel)',
        'Alamat Kantor: Komplek Rumah Marchelia Blok B 35, Batam Center, Batam, Kepulauan Riau',
        'Hotline 24 Jam: 0821-8080-245 (08218080245)',
        `No. Invoice: ${invNo}`,
        `Pemesan: ${nameVal}`,
        `Tanggal Berangkat: ${dateVal}`,
        `Paket: ${selectedPkg.title} (${pax} orang)`,
        `Add-ons: ${addonsText}`,
        `Rincian: ${adjText}`,
        `Total Estimasi: ${formatRupiah(totalVal)}`,
        'Kontak: halo@didiloka.com | https://didiloka.com'
      ].join('\n');

      invoiceModal.classList.remove('hidden');
      invoiceModal.classList.add('flex');
    });

    document.getElementById('copy-invoice-btn').addEventListener('click', () => {
      const tempInput = document.createElement('textarea');
      tempInput.value = latestInvoiceText;
      document.body.appendChild(tempInput);
      tempInput.select();
      document.execCommand('copy');
      document.body.removeChild(tempInput);
      showToast('Ringkasan invoice didiloka.com berhasil disalin ke clipboard!');
    });

    document.getElementById('print-invoice-btn').addEventListener('click', () => {
      window.print();
    });

    document.getElementById('close-invoice-modal').addEventListener('click', () => {
      invoiceModal.classList.add('hidden');
      invoiceModal.classList.remove('flex');
    });

    // 6. HELPER TOAST, COPY REFERRAL, FAQ ACCORDION & MOBILE MENU
    let toastTimeout;
    function showToast(msg) {
      const toast = document.getElementById('toast-notification');
      document.getElementById('toast-message').textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('hidden');
      }, 3500);
    }

    function openChannelToast(channelName) {
      showToast(`Menghubungkan pemesanan Anda ke ${channelName} (halo@didiloka.com)...`);
    }

    function copyReferralCode() {
      const tempInput = document.createElement('input');
      tempInput.value = 'DIDILOKA5';
      document.body.appendChild(tempInput);
      tempInput.select();
      document.execCommand('copy');
      document.body.removeChild(tempInput);

      referralInput.value = 'DIDILOKA5';
      document.getElementById('apply-promo-btn').click();
      showToast('Kode DIDILOKA5 disalin & diterapkan ke kalkulator didiloka.com!');
    }

    // FAQ Accordion Toggle
    document.querySelectorAll('.faq-trigger').forEach(trigger => {
      trigger.addEventListener('click', () => {
        const item = trigger.closest('.faq-item');
        const content = item.querySelector('.faq-content');
        const icon = trigger.querySelector('.fa-chevron-down');
        content.classList.toggle('hidden');
        icon.classList.toggle('rotate-180');
      });
    });

    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });
    document.querySelectorAll('.mobile-link').forEach(link => {
      link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
    });

    // Set default date +7 days
    const upcomingDate = new Date();
    upcomingDate.setDate(upcomingDate.getDate() + 7);
    document.getElementById('travel-date').value = upcomingDate.toISOString().split('T')[0];

    // Initial Render
    renderPackages('all');
    updateCalculator();
  </script>
</body>
</html>
```
