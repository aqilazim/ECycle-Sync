<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cycle-Sync: Simulasi Kitaran Haid Interaktif Biologi Tingkatan 4 KSSM</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js for smooth hormone charts -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- FontAwesome for high-quality icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts (Inter) -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        /* Custom scrollbar */
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 3px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
        /* 3D card flip style for Flashcards */
        .flip-card {
            background-color: transparent;
            perspective: 1000px;
        }
        .flip-card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.6s;
            transform-style: preserve-3d;
        }
        .flip-card.flipped .flip-card-inner {
            transform: rotateY(180deg);
        }
        .flip-card-front, .flip-card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            border-radius: 1rem;
        }
        .flip-card-back {
            transform: rotateY(180deg);
        }
        /* Pulse for ovulation & interactive elements */
        @keyframes pulse-gold {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.05); opacity: 0.9; }
        }
        .animate-pulse-gold {
            animation: pulse-gold 2s infinite ease-in-out;
        }
        /* Soft fade transition */
        .fade-out-transition {
            transition: opacity 0.6s ease, visibility 0.6s;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col overflow-x-hidden">

    <!-- -->
    <!-- WELCOME/LANDING PAGE OVERLAY (Muka Depan) -->
    <div id="welcome-screen" class="fixed inset-0 z-[200] bg-gradient-to-tr from-slate-950 via-purple-950 to-rose-950 flex flex-col justify-between p-6 sm:p-12 text-white overflow-y-auto fade-out-transition">
        <!-- Header Muka Depan -->
        <div class="max-w-7xl w-full mx-auto flex justify-between items-center border-b border-white/10 pb-4">
            <div class="flex items-center space-x-2">
                <i class="fa-solid fa-arrows-spin text-2xl text-pink-400 animate-spin-slow"></i>
                <span class="font-black text-lg tracking-wider text-pink-300">CYCLE-SYNC</span>
            </div>
            <span class="text-xs font-bold text-slate-400 border border-white/10 px-3 py-1.5 rounded-full backdrop-blur-sm">BIOLOGI T4 KSSM</span>
        </div>

        <!-- Kandungan Utama Muka Depan -->
        <div class="max-w-4xl w-full mx-auto my-auto py-12 flex flex-col lg:flex-row items-center gap-10">
            <!-- Teks Pengenalan -->
            <div class="lg:w-3/5 space-y-6 text-center lg:text-left">
                <span class="bg-pink-500/20 text-pink-300 border border-pink-500/30 text-xs font-extrabold px-3 py-1.5 rounded-full uppercase tracking-wider">
                    Modul Simulasi Maya Interaktif
                </span>
                <h1 class="text-4xl sm:text-6xl font-black tracking-tight leading-none bg-clip-text text-transparent bg-gradient-to-r from-white via-pink-100 to-pink-300">
                    Sistem Koordinasi Kitaran Haid
                </h1>
                <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                    Terokai dinamika fisiologi ovari dan uterus (endometrium) berpandukan Bab 15 Biologi Tingkatan 4 KSSM. Kuasai mekanisme kawal atur maklum balas empat hormon utama melalui animasi interaktif yang mudah difahami.
                </p>
                <!-- Grid Ciri Utama -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2 text-left">
                    <div class="flex items-center gap-2.5 bg-white/5 p-3 rounded-xl border border-white/5 backdrop-blur-sm">
                        <i class="fa-solid fa-compass text-pink-400 text-base"></i>
                        <span class="text-xs font-semibold text-slate-200">1. Roda Interaktif 28 Hari</span>
                    </div>
                    <div class="flex items-center gap-2.5 bg-white/5 p-3 rounded-xl border border-white/5 backdrop-blur-sm">
                        <i class="fa-solid fa-gamepad text-purple-400 text-base"></i>
                        <span class="text-xs font-semibold text-slate-200">2. Makmal Cabaran Hormon</span>
                    </div>
                    <div class="flex items-center gap-2.5 bg-white/5 p-3 rounded-xl border border-white/5 backdrop-blur-sm">
                        <i class="fa-solid fa-venus-double text-indigo-400 text-base"></i>
                        <span class="text-xs font-semibold text-slate-200">3. Visual Uterus & Ovari</span>
                    </div>
                    <div class="flex items-center gap-2.5 bg-white/5 p-3 rounded-xl border border-white/5 backdrop-blur-sm">
                        <i class="fa-solid fa-book-open text-amber-400 text-base"></i>
                        <span class="text-xs font-semibold text-slate-200">4. Kad Imbasan & Nota SPM</span>
                    </div>
                </div>
                <!-- Butang CTA -->
                <div class="pt-4 flex flex-col sm:flex-row gap-3 justify-center lg:justify-start">
                    <button onclick="dismissWelcomeScreen()" class="bg-gradient-to-r from-pink-500 to-purple-600 hover:from-pink-600 hover:to-purple-700 text-white font-black py-4 px-8 rounded-xl shadow-lg shadow-pink-500/20 text-sm transition-all transform hover:scale-[1.03] flex items-center justify-center gap-2 group">
                        MULA TEROKA CYCLE-SYNC
                        <i class="fa-solid fa-arrow-right transition-transform group-hover:translate-x-1"></i>
                    </button>
                </div>
            </div>

            <!-- Hiasan Visual Biologi (SVG Dinamik Oosit & Hormon) -->
            <div class="lg:w-2/5 flex items-center justify-center relative">
                <div class="absolute w-72 h-72 bg-pink-500/10 rounded-full blur-3xl"></div>
                <div class="absolute w-48 h-48 bg-purple-500/10 rounded-full blur-2xl"></div>
                <!-- Animasi Lingkaran Cell / Ovary -->
                <svg viewBox="0 0 200 200" class="w-64 h-64 sm:w-80 sm:h-80 relative drop-shadow-2xl">
                    <defs>
                        <radialGradient id="gradCell" cx="50%" cy="50%" r="50%">
                            <stop offset="0%" stop-color="#fda4af" stop-opacity="0.3" />
                            <stop offset="100%" stop-color="#db2777" stop-opacity="0" />
                        </radialGradient>
                    </defs>
                    <!-- Jalur orbit hormon -->
                    <circle cx="100" cy="100" r="85" fill="none" stroke="rgba(244,63,94,0.15)" stroke-width="1" stroke-dasharray="4,4"/>
                    <circle cx="100" cy="100" r="65" fill="none" stroke="rgba(168,85,247,0.15)" stroke-width="1"/>
                    
                    <!-- Sel Oosit Sekunder Utama di Tengah -->
                    <circle cx="100" cy="100" r="45" fill="url(#gradCell)" />
                    <circle cx="100" cy="100" r="28" fill="#ffe4e6" fill-opacity="0.2" stroke="#f43f5e" stroke-width="2" stroke-dasharray="1,1" class="animate-spin-slow"/>
                    <circle cx="100" cy="100" r="14" fill="#fecdd3" stroke="#db2777" stroke-width="2" />
                    <circle cx="100" cy="100" r="4" fill="#ffffff" />
                    
                    <!-- Zarah-zarah Hormon Berpusing (Hiasan) -->
                    <circle cx="40" cy="55" r="5" fill="#f59e0b" />
                    <text x="40" y="45" fill="#f59e0b" font-size="8" font-weight="extrabold">LH</text>
                    
                    <circle cx="150" cy="150" r="6" fill="#3b82f6" />
                    <text x="150" y="140" fill="#3b82f6" font-size="8" font-weight="extrabold">FSH</text>
                    
                    <circle cx="165" cy="65" r="5" fill="#10b981" />
                    <text x="165" y="55" fill="#10b981" font-size="7" font-weight="extrabold">Estrogen</text>

                    <!-- Tambahan Zarah Progesteron -->
                    <circle cx="45" cy="145" r="5.5" fill="#8b5cf6" />
                    <text x="45" y="135" fill="#8b5cf6" font-size="7" font-weight="extrabold">Progesteron</text>
                </svg>
            </div>
        </div>

        <!-- Footer Muka Depan -->
        <div class="max-w-7xl w-full mx-auto text-center border-t border-white/5 pt-4 text-[11px] text-slate-500">
            Silibus Biologi Tingkatan 4 KSSM (Sistem Pembiakan Wanita & Mekanisme Kawal Atur) &bull; Hak Cipta Terpelihara &copy; 2026 Cycle-Sync
        </div>
    </div>

    <!-- -->
    <!-- HEADER UTAMA APLIKASI (Hanya kelihatan selepas Muka Depan ditutup) -->
    <header class="bg-gradient-to-r from-pink-600 via-purple-600 to-indigo-700 text-white shadow-md sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 flex-wrap md:flex-nowrap py-2">
                <div class="flex items-center space-x-3">
                    <div class="bg-white/10 p-2 rounded-xl backdrop-blur-md">
                        <i class="fa-solid fa-arrows-spin text-2xl text-pink-200 animate-spin-slow"></i>
                    </div>
                    <div>
                        <!-- Brand renamed to Cycle-Sync -->
                        <h1 class="text-lg sm:text-2xl font-black tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-white via-pink-100 to-pink-200">Cycle-Sync</h1>
                        <p class="text-[10px] sm:text-xs text-pink-100 font-medium">Biologi Tingkatan 4 KSSM (Bab 15)</p>
                    </div>
                </div>
                <!-- Navigasi Halaman SPA (5 Halaman Utama) -->
                <nav class="flex space-x-1 mt-2 md:mt-0 bg-black/15 p-1 rounded-xl w-full md:w-auto overflow-x-auto custom-scrollbar">
                    <button onclick="switchPage('page1')" id="nav-page1" class="page-tab px-3 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all text-white bg-white/20 whitespace-nowrap">
                        <i class="fa-solid fa-circle-info mr-1"></i> 1. Organ & Hormon
                    </button>
                    <button onclick="switchPage('page2')" id="nav-page2" class="page-tab px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all text-pink-100 hover:text-white whitespace-nowrap">
                        <i class="fa-solid fa-compass mr-1"></i> 2. Roda & Simulasi
                    </button>
                    <button onclick="switchPage('page3')" id="nav-page3" class="page-tab px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all text-pink-100 hover:text-white whitespace-nowrap">
                        <i class="fa-solid fa-venus-double mr-1"></i> 3. Kesihatan & Fisiologi
                    </button>
                    <button onclick="switchPage('page4')" id="nav-page4" class="page-tab px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all text-pink-100 hover:text-white whitespace-nowrap">
                        <i class="fa-solid fa-gamepad mr-1"></i> 4. Cabaran Pengawal
                    </button>
                    <button onclick="switchPage('page5')" id="nav-page5" class="page-tab px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all text-pink-100 hover:text-white whitespace-nowrap">
                        <i class="fa-solid fa-book-open mr-1"></i> 5. Flashcards & Nota
                    </button>
                </nav>
            </div>
        </div>
    </header>

    <!-- Main Container -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 py-6 sm:px-6 lg:px-8">

        <!-- ==================== HALAMAN 1 ==================== -->
        <section id="page1" class="page-section block space-y-6">
            <div class="bg-gradient-to-br from-white to-pink-50/20 p-6 rounded-2xl shadow-sm border border-pink-100">
                <div class="flex flex-col md:flex-row gap-6 items-center">
                    <div class="md:w-2/3">
                        <span class="bg-pink-100 text-pink-700 text-xs font-black px-3 py-1.5 rounded-full uppercase tracking-wider">Halaman 1: Pengenalan Asas</span>
                        <h2 class="text-2xl md:text-3xl font-extrabold text-slate-800 mt-3 mb-2">Apa itu Kitaran Haid?</h2>
                        <p class="text-sm md:text-base text-slate-600 leading-relaxed">
                            Kitaran haid merujuk kepada siri perubahan berkala pada <strong>dinding uterus (endometrium)</strong> dan <strong>ovari</strong> yang melibatkan pembentukan oosit sekunder dan persediaan uterus untuk penempelan embrio. Kitaran haid wanita normal biasanya berlangsung selama <strong>28 hari</strong> dan dikawal atur sepenuhnya secara maklum balas oleh hormon pembiakan wanita.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mt-4">
                            <div class="flex items-start gap-2 bg-white p-3 rounded-xl border border-slate-100">
                                <i class="fa-solid fa-calendar-check text-pink-500 mt-1"></i>
                                <div class="text-xs">
                                    <h4 class="font-bold">Tempoh Purata</h4>
                                    <p class="text-slate-500">28 hari (julat normal 21 - 35 hari)</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2 bg-white p-3 rounded-xl border border-slate-100">
                                <i class="fa-solid fa-rotate text-purple-500 mt-1"></i>
                                <div class="text-xs">
                                    <h4 class="font-bold">Tujuan Utama</h4>
                                    <p class="text-slate-500">Persediaan pembiakan dan penempelan embrio</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    <!-- Visual Organ Anatomy Card -->
                    <div class="md:w-1/3 w-full bg-white p-4 rounded-xl shadow-inner border border-slate-100 flex flex-col items-center">
                        <h3 class="text-xs font-black text-slate-400 uppercase tracking-widest mb-3 text-center"><i class="fa-solid fa-cubes"></i> Paksi Hipotalamus-Pituitari-Ovari</h3>
                        <svg viewBox="0 0 200 200" class="w-44 h-44">
                            <!-- Otak (Hipotalamus & Pituitari) -->
                            <rect x="75" y="10" width="50" height="30" rx="10" fill="#e0e7ff" stroke="#4f46e5" stroke-width="2"/>
                            <text x="100" y="25" text-anchor="middle" font-size="10" font-weight="bold" fill="#312e81">Pituitari</text>
                            
                            <!-- Panah Turun FSH/LH -->
                            <path d="M 100 40 L 100 70" stroke="#f59e0b" stroke-width="2" marker-end="url(#arrow)"/>
                            <text x="110" y="58" font-size="9" font-weight="extrabold" fill="#d97706">FSH & LH</text>
                            
                            <!-- Ovari -->
                            <circle cx="50" cy="110" r="22" fill="#ffe4e6" stroke="#f43f5e" stroke-width="2"/>
                            <text x="50" y="113" text-anchor="middle" font-size="9" font-weight="bold" fill="#9f1239">Ovari</text>
                            
                            <!-- Uterus (Endometrium) -->
                            <path d="M 120 110 L 160 110 L 140 145 Z" fill="#fee2e2" stroke="#dc2626" stroke-width="2"/>
                            <text x="140" y="125" text-anchor="middle" font-size="8" font-weight="bold" fill="#7f1d1d">Uterus</text>
                            
                            <!-- Panah Estrogen/Progesteron -->
                            <path d="M 72 110 L 118 110" stroke="#10b981" stroke-width="2" marker-end="url(#arrow)"/>
                            <text x="95" y="105" text-anchor="middle" font-size="8" font-weight="extrabold" fill="#047857">Estrogen</text>
                            
                            <!-- Maklum Balas Positif/Negatif -->
                            <path d="M 50 88 C 50 60, 70 50, 85 40" stroke="#8b5cf6" stroke-width="1.5" stroke-dasharray="3,3" marker-end="url(#arrow)"/>
                            <text x="45" y="65" font-size="8" fill="#6d28d9" font-weight="bold">M. Balas</text>
                            
                            <!-- SVG Marker Definition for Arrows -->
                            <defs>
                                <marker id="arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                                    <path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" />
                                </marker>
                            </defs>
                        </svg>
                        <p class="text-[10px] text-slate-500 text-center mt-2">Kelenjar pituitari mengawal ovari, manakala hormon ovari mengawal ketebalan endometrium.</p>
                    </div>
                </div>
            </div>

            <!-- -->
            <!-- Organ Terlibat & Hormon -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- 1. Kelenjar & Organ (4 Cols) -->
                <div class="lg:col-span-4 bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex flex-col justify-between">
                    <div>
                        <h3 class="text-sm font-extrabold text-slate-400 uppercase tracking-widest mb-4 flex items-center gap-2">
                            <i class="fa-solid fa-hospital-user text-pink-500"></i> Organ & Peranan Utama
                        </h3>
                        <div class="space-y-4">
                            <div class="p-3 bg-indigo-50/50 rounded-xl border border-indigo-100">
                                <h4 class="font-extrabold text-xs text-indigo-900 flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-indigo-500"></span> HIPOTALAMUS (Otak)
                                </h4>
                                <p class="text-xs text-slate-600 mt-1">
                                    Merembeskan <strong>GnRH</strong> (Hormon Pelepas Gonadotropin) untuk merangsang kelenjar pituitari.
                                </p>
                            </div>
                            <div class="p-3 bg-purple-50/50 rounded-xl border border-purple-100">
                                <h4 class="font-extrabold text-xs text-purple-900 flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-purple-500"></span> KELENJAR PITUITARI
                                </h4>
                                <p class="text-xs text-slate-600 mt-1">
                                    Terletak di bawah otak. Merembeskan hormon gonadotropin utama iaitu <strong>FSH</strong> dan <strong>LH</strong>.
                                </p>
                            </div>
                            <div class="p-3 bg-rose-50/50 rounded-xl border border-rose-100">
                                <h4 class="font-extrabold text-xs text-rose-900 flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-rose-500"></span> OVARI
                                </h4>
                                <p class="text-xs text-slate-600 mt-1">
                                    Mengandungi oosit dan merembeskan hormon steroid iaitu <strong>Estrogen</strong> (oleh folikel Graaf) dan <strong>Progesteron</strong> (oleh korpus luteum).
                                </p>
                            </div>
                            <div class="p-3 bg-red-50/50 rounded-xl border border-red-100">
                                <h4 class="font-extrabold text-xs text-red-900 flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-red-500"></span> UTERUS (Endometrium)
                                </h4>
                                <p class="text-xs text-slate-600 mt-1">
                                    Tapak penempelan zigot. Melaraskan ketebalan dindingnya berdasarkan pendedahan kepada paras estrogen & progesteron.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 2. Hormon & Fungsi Interaktif (8 Cols) -->
                <div class="lg:col-span-8 bg-white p-5 rounded-2xl shadow-sm border border-slate-100">
                    <h3 class="text-sm font-extrabold text-slate-400 uppercase tracking-widest mb-4 flex items-center gap-2">
                        <i class="fa-solid fa-flask text-amber-500"></i> Profil Hormon & Fungsi (Buku Teks Jadual 15.2)
                    </h3>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <!-- FSH -->
                        <div class="p-4 rounded-xl border border-blue-100 bg-gradient-to-tr from-white to-blue-50/30 hover:shadow-md transition-all">
                            <div class="flex justify-between items-center mb-2">
                                <span class="bg-blue-100 text-blue-800 text-[10px] font-black px-2.5 py-1 rounded-md">PITUITARI</span>
                                <i class="fa-solid fa-dna text-blue-500"></i>
                            </div>
                            <h4 class="font-bold text-slate-800 text-sm">FSH (H. Perangsang Folikel)</h4>
                            <ul class="text-xs text-slate-600 mt-2 space-y-1.5 list-disc pl-4">
                                <li>Merangsang perkembangan <strong>folikel primer</strong> di dalam ovari menjadi folikel matang (folikel Graaf).</li>
                                <li>Merangsang sel folikel merembeskan <strong>Estrogen</strong>.</li>
                            </ul>
                        </div>

                        <!-- LH -->
                        <div class="p-4 rounded-xl border border-amber-100 bg-gradient-to-tr from-white to-amber-50/30 hover:shadow-md transition-all">
                            <div class="flex justify-between items-center mb-2">
                                <span class="bg-amber-100 text-amber-800 text-[10px] font-black px-2.5 py-1 rounded-md">PITUITARI</span>
                                <i class="fa-solid fa-bolt text-amber-500"></i>
                            </div>
                            <h4 class="font-bold text-slate-800 text-sm">LH (H. Peluteinan)</h4>
                            <ul class="text-xs text-slate-600 mt-2 space-y-1.5 list-disc pl-4">
                                <li>Puncak lonjakan LH merangsang **ovulasi** pada Hari 14 bagi membebaskan oosit sekunder.</li>
                                <li>Menyebabkan sisa folikel membentuk **korpus luteum** dan merangsang rembesan progesteron.</li>
                            </ul>
                        </div>

                        <!-- Estrogen -->
                        <div class="p-4 rounded-xl border border-emerald-100 bg-gradient-to-tr from-white to-emerald-50/30 hover:shadow-md transition-all">
                            <div class="flex justify-between items-center mb-2">
                                <span class="bg-emerald-100 text-emerald-800 text-[10px] font-black px-2.5 py-1 rounded-md">OVARI (FOLIKEL)</span>
                                <i class="fa-solid fa-seedling text-emerald-500"></i>
                            </div>
                            <h4 class="font-bold text-slate-800 text-sm">Estrogen</h4>
                            <ul class="text-xs text-slate-600 mt-2 space-y-1.5 list-disc pl-4">
                                <li>Merangsang **pemulihan** dan **penebalan** dinding endometrium uterus pada fasa awal.</li>
                                <li>Merangsang perkembangan ciri-ciri seks sekunder wanita.</li>
                                <li>Merangsang rembesan FSH & LH (maklum balas positif sebelum ovulasi).</li>
                            </ul>
                        </div>

                        <!-- Progesteron -->
                        <div class="p-4 rounded-xl border border-purple-150 bg-gradient-to-tr from-white to-purple-50/30 hover:shadow-md transition-all">
                            <div class="flex justify-between items-center mb-2">
                                <span class="bg-purple-100 text-purple-800 text-[10px] font-black px-2.5 py-1 rounded-md">OVARI (KORPUS LUTEUM)</span>
                                <i class="fa-solid fa-shield-heart text-purple-500"></i>
                            </div>
                            <h4 class="font-bold text-slate-800 text-sm">Progesteron</h4>
                            <ul class="text-xs text-slate-600 mt-2 space-y-1.5 list-disc pl-4">
                                <li>**Mengekalkan ketebalan** endometrium dengan merangsang pembentukan salur darah dan tisu kelenjar.</li>
                                <li>Merencat rembesan FSH & LH untuk menghalang pembentukan folikel baru semasa persediaan hamil.</li>
                            </ul>
                        </div>
                    </div>

                    <!-- Klik Teroka Cepat -->
                    <div class="bg-slate-50 border border-slate-100 p-3.5 rounded-xl mt-4 text-xs flex justify-between items-center">
                        <span class="text-slate-500 font-medium"><i class="fa-solid fa-graduation-cap text-indigo-500"></i> Sedia untuk menguji kefahaman profil hormon ini?</span>
                        <button onclick="switchPage('page5')" class="text-indigo-600 font-bold hover:underline">Sila Buka Flashcards <i class="fa-solid fa-arrow-right"></i></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== HALAMAN 2 ==================== -->
        <section id="page2" class="page-section hidden space-y-6">
            <div class="bg-white p-4 rounded-2xl shadow-sm border border-slate-100 flex flex-col md:flex-row justify-between items-center gap-4">
                <div>
                    <h2 class="text-xl font-black text-slate-800 flex items-center gap-2">
                        <i class="fa-solid fa-play-circle text-pink-500"></i> Makmal Simulasi & Roda Kitar Haid
                    </h2>
                    <p class="text-xs text-slate-500">Klik segmen roda hari di bawah atau mainkan simulasi automatik bagi melihat dinamika perubahan harian.</p>
                </div>
                
                <!-- Toggle Mode Kehamilan -->
                <div class="flex items-center gap-2 bg-slate-100 p-1 rounded-xl border border-slate-200">
                    <button id="sim-btn-no-preg" class="px-3 py-1.5 rounded-lg text-xs font-bold transition-all bg-white text-pink-600 shadow-sm border border-pink-100" onclick="setSimPregnancyMode(false)">
                        <i class="fa-solid fa-circle-xmark mr-1"></i> Tiada Kehamilan
                    </button>
                    <button id="sim-btn-preg" class="px-3 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-500 hover:text-indigo-600" onclick="setSimPregnancyMode(true)">
                        <i class="fa-solid fa-baby mr-1"></i> Berlaku Kehamilan
                    </button>
                </div>
            </div>

            <!-- -->
            <!-- Dashboard Grid Utama -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- PANEL KIRI: Roda Hari Kitaran Haid Interaktif (5 Cols) -->
                <div class="lg:col-span-5 bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex flex-col items-center justify-between min-h-[460px]">
                    <div class="w-full text-center">
                        <h3 class="text-xs font-black text-slate-400 uppercase tracking-widest mb-1">Roda Interaktif Hari</h3>
                        <p class="text-[11px] text-slate-500">Klik mana-mana hari (1-28) pada roda untuk simulasi langsung</p>
                    </div>

                    <!-- Interactive SVG Wheel -->
                    <div class="relative w-64 h-64 my-4 flex items-center justify-center">
                        <svg id="svg-roda-hari" viewBox="0 0 200 200" class="w-full h-full transform -rotate-90 select-none">
                            <!-- Roda dijana dinamik oleh JavaScript -->
                        </svg>
                        <!-- Center Display -->
                        <div class="absolute inset-0 m-auto w-24 h-24 bg-white rounded-full shadow-lg border border-slate-100 flex flex-col items-center justify-center pointer-events-none">
                            <span class="text-[10px] font-black text-slate-400 uppercase tracking-widest">HARI</span>
                            <span id="roda-day-number" class="text-3xl font-black text-pink-600 leading-none">14</span>
                            <span id="roda-phase-mini" class="text-[8px] font-extrabold text-slate-500 mt-1 uppercase text-center max-w-[80px] truncate">Ovulasi</span>
                        </div>
                    </div>

                    <!-- Slider Control -->
                    <div class="w-full px-2 mb-4 bg-slate-50/80 p-3 rounded-xl border border-slate-100 shadow-inner">
                        <label for="sim-day-slider" class="flex justify-between items-center text-xs font-bold text-slate-600 mb-1.5">
                            <span class="flex items-center gap-1.5"><i class="fa-solid fa-sliders text-indigo-500 animate-pulse"></i> Kawal Hari Kitaran:</span>
                            <span class="bg-indigo-100 text-indigo-700 px-2.5 py-0.5 rounded-full font-black text-[11px]">Hari <span id="slider-day-val">14</span></span>
                        </label>
                        <input type="range" id="sim-day-slider" min="1" max="28" value="14" oninput="handleSliderChange(this.value)" class="w-full h-2 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-pink-600 hover:accent-pink-700 transition-all">
                    </div>

                    <!-- Playback & Day Control panel -->
                    <div class="w-full border-t border-slate-100 pt-4 space-y-3">
                        <div class="flex items-center justify-between gap-2">
                            <button id="sim-play-btn" onclick="toggleSimPlay()" class="flex-grow bg-gradient-to-r from-pink-500 to-rose-500 hover:from-pink-600 hover:to-rose-600 text-white font-bold py-2 px-4 rounded-xl text-xs sm:text-sm shadow-sm transition-all flex items-center justify-center gap-1.5">
                                <i id="sim-play-icon" class="fa-solid fa-play"></i>
                                <span id="sim-play-text">Mainkan Putaran</span>
                            </button>
                            <button onclick="resetSim()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 p-2.5 rounded-xl transition-all border border-slate-200" title="Ulang dari Hari 1">
                                <i class="fa-solid fa-arrow-rotate-left"></i>
                            </button>
                        </div>
                        <div class="flex justify-between text-[10px] font-semibold text-slate-400">
                            <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-red-400 inline-block"></span> Haid (1-5)</span>
                            <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-cyan-400 inline-block"></span> Pemulihan (6-13)</span>
                            <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-amber-400 inline-block"></span> Ovulasi (14)</span>
                            <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-purple-400 inline-block"></span> Sekretori (15-28)</span>
                        </div>
                    </div>
                </div>

                <!-- PANEL KANAN: Visualisasi Fisiologi & Graf Hormon (7 Cols) -->
                <div class="lg:col-span-7 flex flex-col gap-6">
                    <!-- Penjelasan Fasa Semasa -->
                    <div id="sim-fasa-card" class="bg-red-50 border border-red-200 text-red-900 p-4 rounded-2xl transition-all duration-300">
                        <div class="flex items-center justify-between border-b border-red-200/50 pb-2 mb-2">
                            <h4 id="sim-fasa-title" class="font-extrabold text-sm flex items-center gap-2 text-red-800">
                                <i class="fa-solid fa-rotate"></i> Fasa Haid (Hari 1-5)
                            </h4>
                            <span id="sim-day-badge" class="bg-red-600 text-white text-[10px] font-black px-2.5 py-0.5 rounded-full">HARI 1</span>
                        </div>
                        <p id="sim-fasa-desc" class="text-xs leading-relaxed text-red-950">
                            Dinding endometrium luruh bersama-sama darah haid disebabkan aras progesteron dan estrogen yang menjunam sangat rendah. Pituitari mula merembeskan semula FSH.
                        </p>
                    </div>

                    <!-- -->
                    <!-- Grafik Organ Ovari & Uterus -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <!-- Ovari (Perkembangan Oosit) -->
                        <div class="bg-white p-4 rounded-2xl border border-slate-100 shadow-sm flex flex-col items-center">
                            <div class="w-full flex justify-between items-center mb-2 border-b border-slate-50 pb-2">
                                <span class="text-xs font-bold text-slate-600 flex items-center gap-1.5"><i class="fa-solid fa-egg text-amber-500"></i> Keadaan Folikel Ovari</span>
                                <span id="sim-follicle-state" class="text-[10px] font-bold text-pink-600 bg-pink-50 px-2 py-0.5 rounded-md">Folikel Primer</span>
                            </div>
                            <div class="w-full h-44 flex items-center justify-center bg-slate-50/50 rounded-xl relative overflow-hidden">
                                <svg id="sim-svg-follicle" viewBox="0 0 100 100" class="w-28 h-28">
                                    <!-- Dynamic SVG contents injected here -->
                                </svg>
                                <!-- Ovulation burst graphic -->
                                <div id="sim-ovulation-spark" class="absolute hidden flex items-center justify-center">
                                    <div class="w-10 h-10 bg-yellow-400/20 rounded-full animate-ping border border-yellow-500"></div>
                                </div>
                            </div>
                        </div>

                        <!-- Uterus (Ketebalan Dinding Endometrium) -->
                        <div class="bg-white p-4 rounded-2xl border border-slate-100 shadow-sm flex flex-col justify-between min-h-[190px]">
                            <div class="w-full flex justify-between items-center border-b border-slate-50 pb-2">
                                <span class="text-xs font-bold text-slate-600 flex items-center gap-1.5"><i class="fa-solid fa-fill-drip text-red-500"></i> Dinding Uterus & Endometrium</span>
                                <span id="sim-lining-state" class="text-[10px] font-bold text-red-600 bg-red-50 px-2 py-0.5 rounded-md">Meluruh</span>
                            </div>
                            
                            <!-- Box visual mengandungi SVG dinamik -->
                            <div class="relative w-full flex-grow bg-slate-50 rounded-xl overflow-hidden my-3 border border-slate-150 flex flex-col justify-end h-32">
                                <svg id="uterus-svg-display" viewBox="0 0 500 200" preserveAspectRatio="none" class="w-full h-full">
                                    <!-- Dynamic layers, red spiral arteries & blue spiral veins rendered in JavaScript -->
                                </svg>
                            </div>
                            
                            <!-- Maklumat Ketebalan & Fasa Semasa -->
                            <div class="flex justify-between items-center text-[11px] border-t border-slate-100 pt-1.5 font-semibold text-slate-700">
                                <div>Ketebalan: <span id="sim-thickness-mm" class="text-rose-600 font-extrabold">4.5mm</span></div>
                                <div class="text-right">Fasa: <span id="sim-fasa-badge" class="text-indigo-600 font-extrabold">Fasa Luteal (Hari 15-28)</span></div>
                            </div>
                        </div>
                    </div>

                    <!-- -->
                    <!-- Paparan Aras Hormon Semasa & Graf Interaktif -->
                    <div class="bg-white p-5 rounded-2xl border border-slate-100 shadow-sm flex flex-col gap-4">
                        <div class="flex justify-between items-center border-b border-slate-100 pb-2">
                            <span class="text-xs font-extrabold text-slate-700 flex items-center gap-1.5">
                                <i class="fa-solid fa-chart-line text-indigo-500"></i> Graf & Analisis Aras Hormon Semasa
                            </span>
                            <span class="text-[9px] bg-indigo-50 text-indigo-600 px-2 py-0.5 rounded-md font-bold uppercase tracking-wider">
                                Paksi Y: Aras Relatif (%)
                            </span>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-12 gap-5">
                            <!-- Chart Canvas (7 Cols) -->
                            <div class="md:col-span-7 h-48 relative">
                                <canvas id="liveHormoneChart"></canvas>
                            </div>
                            
                            <!-- Real-time Progress Indicators (5 Cols) -->
                            <div class="md:col-span-5 flex flex-col justify-between gap-2.5 bg-slate-50 p-3.5 rounded-xl border border-slate-200">
                                <div class="text-[9px] font-black text-slate-400 uppercase tracking-widest mb-1 flex items-center gap-1">
                                    <i class="fa-solid fa-gauge-high"></i> Meter Hormon Semasa (Hari <span id="meter-current-day">14</span>)
                                </div>
                                
                                <!-- FSH Row -->
                                <div class="space-y-1">
                                    <div class="flex justify-between text-[11px] font-bold">
                                        <span class="text-blue-600 flex items-center gap-1">
                                            <span class="w-2.5 h-2.5 rounded-full bg-blue-600"></span> FSH <span class="text-[9px] text-slate-400 font-normal">(Sebut Pematangan)</span>
                                        </span>
                                        <span id="badge-fsh" class="text-[10px] text-blue-700 bg-blue-100/60 px-1.5 py-0.5 rounded font-black">25%</span>
                                    </div>
                                    <div class="w-full bg-slate-200 h-2 rounded-full overflow-hidden">
                                        <div id="bar-fsh" class="bg-blue-600 h-full transition-all duration-300" style="width: 25%"></div>
                                    </div>
                                </div>

                                <!-- LH Row -->
                                <div class="space-y-1">
                                    <div class="flex justify-between text-[11px] font-bold">
                                        <span class="text-amber-600 flex items-center gap-1">
                                            <span class="w-2.5 h-2.5 rounded-full bg-amber-600"></span> LH <span class="text-[9px] text-slate-400 font-normal">(Sebab Ovulasi)</span>
                                        </span>
                                        <span id="badge-lh" class="text-[10px] text-amber-700 bg-amber-100/60 px-1.5 py-0.5 rounded font-black">10%</span>
                                    </div>
                                    <div class="w-full bg-slate-200 h-2 rounded-full overflow-hidden">
                                        <div id="bar-lh" class="bg-amber-600 h-full transition-all duration-300" style="width: 10%"></div>
                                    </div>
                                </div>

                                <!-- Estrogen Row -->
                                <div class="space-y-1">
                                    <div class="flex justify-between text-[11px] font-bold">
                                        <span class="text-emerald-600 flex items-center gap-1">
                                            <span class="w-2.5 h-2.5 rounded-full bg-emerald-600"></span> Estrogen <span class="text-[9px] text-slate-400 font-normal">(Bina Dinding)</span>
                                        </span>
                                        <span id="badge-estrogen" class="text-[10px] text-emerald-700 bg-emerald-100/60 px-1.5 py-0.5 rounded font-black">10%</span>
                                    </div>
                                    <div class="w-full bg-slate-200 h-2 rounded-full overflow-hidden">
                                        <div id="bar-estrogen" class="bg-emerald-600 h-full transition-all duration-300" style="width: 10%"></div>
                                    </div>
                                </div>

                                <!-- Progesterone Row -->
                                <div class="space-y-1">
                                    <div class="flex justify-between text-[11px] font-bold">
                                        <span class="text-purple-600 flex items-center gap-1">
                                            <span class="w-2.5 h-2.5 rounded-full bg-purple-600"></span> Progesteron <span class="text-[9px] text-slate-400 font-normal">(Kekal Dinding)</span>
                                        </span>
                                        <span id="badge-progesterone" class="text-[10px] text-purple-700 bg-purple-100/60 px-1.5 py-0.5 rounded font-black">5%</span>
                                    </div>
                                    <div class="w-full bg-slate-200 h-2 rounded-full overflow-hidden">
                                        <div id="bar-progesterone" class="bg-purple-600 h-full transition-all duration-300" style="width: 5%"></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== HALAMAN 3 ==================== -->
        <section id="page3" class="page-section hidden space-y-6">
            <!-- Tajuk Sesi -->
            <div class="bg-gradient-to-br from-white to-purple-50/20 p-5 rounded-2xl shadow-sm border border-purple-100">
                <span class="bg-purple-100 text-purple-700 text-xs font-black px-3 py-1.5 rounded-full uppercase tracking-wider">Halaman 3: Kesihatan & Fisiologi</span>
                <h2 class="text-2xl font-extrabold text-slate-800 mt-2 mb-1">Peranan Hormon, Kehamilan & Kitaran Wanita</h2>
                <p class="text-xs text-slate-500">Kefahaman mendalam tentang fisiologi persenyawaan, keguguran, sindrom prahaid dan fasa putus haid.</p>
            </div>

            <!-- -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- PANEL KIRI: Kehamilan & Keguguran (6 Cols) -->
                <div class="lg:col-span-6 bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex flex-col justify-between">
                    <div>
                        <h3 class="text-sm font-extrabold text-slate-400 uppercase tracking-widest mb-4 flex items-center gap-2">
                            <i class="fa-solid fa-heart-pulse text-red-500"></i> Fisiologi Kehamilan & Keguguran
                        </h3>
                        
                        <div class="space-y-4">
                            <!-- Berlaku Kehamilan -->
                            <div class="p-4 rounded-xl border border-emerald-100 bg-gradient-to-tr from-white to-emerald-50/20">
                                <h4 class="font-bold text-slate-800 text-sm flex items-center gap-2">
                                    <i class="fa-solid fa-circle-check text-emerald-500"></i> Jika Persenyawaan Berlaku
                                </h4>
                                <ul class="text-xs text-slate-600 mt-2 space-y-2 list-disc pl-4">
                                    <li><strong>Korpus luteum</strong> akan terus berkembang dan merembeskan estrogen serta progesteron secara berterusan selama beberapa bulan pertama.</li>
                                    <li>Seleoperasinya, <strong>plasenta</strong> yang terbentuk akan mengambil alih peranan merembeskan estrogen dan progesteron sehingga bayi dilahirkan.</li>
                                    <li>Aras progesteron yang tinggi bertindak <strong>merencat rembesan FSH & LH</strong> daripada kelenjar pituitari. Oleh itu, perkembangan folikel baru dan kitaran haid terhenti sepanjang tempoh kehamilan.</li>
                                </ul>
                            </div>

                            <!-- Keguguran Kandungan -->
                            <div class="p-4 rounded-xl border border-red-100 bg-gradient-to-tr from-white to-red-50/20">
                                <h4 class="font-bold text-slate-800 text-sm flex items-center gap-2">
                                    <i class="fa-solid fa-triangle-exclamation text-red-500"></i> Ketidakseimbangan Hormon & Keguguran
                                </h4>
                                <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                    Ketidakseimbangan aras hormon estrogen dan terutamanya <strong>progesteron</strong> yang menjunam rendah boleh mengakibatkan keguguran kandungan. Penurunan aras progesteron menyebabkan <strong>endometrium merosot dan otot rahim mengecut</strong>, lantas menyingkirkan plasenta dan embrio.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- PANEL KANAN: Sindrom Prahaid & Putus Haid (6 Cols) -->
                <div class="lg:col-span-6 bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex flex-col justify-between">
                    <div>
                        <h3 class="text-sm font-extrabold text-slate-400 uppercase tracking-widest mb-4 flex items-center gap-2">
                            <i class="fa-solid fa-person-half-dress text-pink-500"></i> Isu Fasa Reproduksi Wanita
                        </h3>
                        
                        <div class="space-y-4">
                            <!-- Sindrom Prahaid (PMS) -->
                            <div class="border border-slate-150 p-4 rounded-2xl hover:bg-slate-50/50 transition-all">
                                <div class="flex items-center justify-between mb-2">
                                    <span class="bg-amber-100 text-amber-800 text-[10px] font-black px-2.5 py-1 rounded-full uppercase tracking-wider">Sindrom Prahaid (PMS)</span>
                                    <i class="fa-solid fa-brain text-amber-500"></i>
                                </div>
                                <p class="text-xs text-slate-600 leading-relaxed mb-3">
                                    Gejala fizikal dan emosional yang berlaku biasanya antara <strong>7 hingga 14 hari sebelum hari pertama haid</strong> disebabkan oleh turun naik mendadak hormon estrogen dan progesteron.
                                </p>
                                <div class="grid grid-cols-2 gap-2 text-[11px] text-slate-700">
                                    <span class="bg-white p-2 rounded-lg border border-slate-100 flex items-center gap-1.5"><i class="fa-solid fa-face-frown text-amber-500"></i> Mood tidak stabil</span>
                                    <span class="bg-white p-2 rounded-lg border border-slate-100 flex items-center gap-1.5"><i class="fa-solid fa-head-side-virus text-amber-500"></i> Sakit kepala</span>
                                    <span class="bg-white p-2 rounded-lg border border-slate-100 flex items-center gap-1.5"><i class="fa-solid fa-bed text-amber-500"></i> Keletihan melampau</span>
                                    <span class="bg-white p-2 rounded-lg border border-slate-100 flex items-center gap-1.5"><i class="fa-solid fa-cloud text-amber-500"></i> Rasa bimbang</span>
                                </div>
                            </div>

                            <!-- Putus Haid (Menopause) -->
                            <div class="border border-slate-150 p-4 rounded-2xl hover:bg-slate-50/50 transition-all">
                                <div class="flex items-center justify-between mb-2">
                                    <span class="bg-purple-100 text-purple-800 text-[10px] font-black px-2.5 py-1 rounded-full uppercase tracking-wider">Putus Haid (Menopause)</span>
                                    <i class="fa-solid fa-moon text-purple-500"></i>
                                </div>
                                <p class="text-xs text-slate-600 leading-relaxed mb-3">
                                    Berlaku dalam lingkungan umur <strong>46 hingga 50 tahun</strong> apabila ovari kurang sensitif kepada rangsangan LH dan FSH, lalu berhenti menghasilkan oosit sekunder dan rembesan estrogen serta progesteron merosot.
                                </p>
                                <div class="grid grid-cols-2 gap-2 text-[11px] text-slate-700">
                                    <span class="bg-white p-2 rounded-lg border border-slate-100 flex items-center gap-1.5"><i class="fa-solid fa-fire text-purple-500"></i> Panas badan (Hot flushes)</span>
                                    <span class="bg-white p-2 rounded-lg border border-slate-100 flex items-center gap-1.5"><i class="fa-solid fa-ban text-purple-500"></i> Kitaran haid terhenti</span>
                                    <span class="bg-white p-2 rounded-lg border border-slate-100 flex items-center gap-1.5"><i class="fa-solid fa-face-sad-tear text-purple-500"></i> Mudah murung</span>
                                    <span class="bg-white p-2 rounded-lg border border-slate-100 flex items-center gap-1.5"><i class="fa-solid fa-moon text-purple-500"></i> Sukar tidur malam</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== HALAMAN 4: CABARAN PENGAWAL HORMON ==================== -->
        <section id="page4" class="page-section hidden space-y-6">
            <div class="bg-gradient-to-br from-indigo-900 to-slate-900 p-6 rounded-2xl shadow-xl text-white">
                <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                    <div>
                        <span class="bg-indigo-500/30 text-indigo-300 text-xs font-black px-3 py-1.5 rounded-full uppercase tracking-wider">Halaman 4: Makmal Cabaran Interaktif</span>
                        <h2 class="text-2xl md:text-3xl font-extrabold text-white mt-3 mb-1"><i class="fa-solid fa-gamepad text-pink-400"></i> Cabaran Pengawal Hormon</h2>
                        <p class="text-xs text-indigo-200">Anda berperanan sebagai Otak & Pituitari! Selaraskan slider hormon ovari dan pituitari di bawah untuk mencapai sasaran mengikut fasa.</p>
                    </div>
                    <div class="bg-black/30 px-4 py-2.5 rounded-xl border border-indigo-500/20 text-right">
                        <span class="block text-[9px] text-indigo-400 font-bold uppercase">Markah Penyelaras</span>
                        <span id="game-score-badge" class="text-2xl font-black text-pink-400">0 / 4 Berjaya</span>
                    </div>
                </div>
            </div>

            <!-- -->
            <!-- Main Interactive Game Board -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- Panel Kawalan Sliders (7 Cols) -->
                <div class="lg:col-span-7 bg-white p-5 rounded-2xl shadow-sm border border-slate-200 flex flex-col justify-between">
                    <div>
                        <!-- Scenario Selection & Details -->
                        <div class="bg-indigo-50/50 border border-indigo-100 p-4 rounded-xl mb-5">
                            <div class="flex justify-between items-center mb-1.5">
                                <span class="text-[10px] font-black text-indigo-700 bg-indigo-100 px-2.5 py-0.5 rounded-md uppercase" id="game-challenge-step">Sasaran 1 daripada 4</span>
                                <button onclick="showGameHint()" class="text-xs font-extrabold text-indigo-600 hover:underline"><i class="fa-solid fa-lightbulb"></i> Lihat Petunjuk</button>
                            </div>
                            <h3 class="text-base font-extrabold text-slate-800" id="game-challenge-title">Fasa Haid (Hari 1-5)</h3>
                            <p class="text-xs text-slate-600 mt-1" id="game-challenge-desc">Melaraskan aras estrogen dan progesteron kepada aras yang betul untuk meluluhkan dinding endometrium.</p>
                        </div>

                        <!-- Hormones Control Sliders -->
                        <div class="space-y-4">
                            <!-- FSH -->
                            <div class="bg-blue-50/20 border border-blue-100/50 p-3.5 rounded-xl">
                                <div class="flex justify-between items-center text-xs font-bold text-slate-700 mb-1">
                                    <span class="flex items-center gap-1.5 text-blue-700"><span class="w-2.5 h-2.5 rounded-full bg-blue-600 inline-block"></span> FSH (Pituitari)</span>
                                    <span class="text-blue-800 bg-blue-100/70 px-2 py-0.5 rounded font-black text-[11px]" id="game-fsh-val">0%</span>
                                </div>
                                <input type="range" id="game-slider-fsh" min="0" max="100" value="0" oninput="updateGameSlidersLive()" class="w-full h-1.5 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-blue-600">
                            </div>

                            <!-- LH -->
                            <div class="bg-amber-50/20 border border-amber-100/50 p-3.5 rounded-xl">
                                <div class="flex justify-between items-center text-xs font-bold text-slate-700 mb-1">
                                    <span class="flex items-center gap-1.5 text-amber-700"><span class="w-2.5 h-2.5 rounded-full bg-amber-600 inline-block"></span> LH (Pituitari)</span>
                                    <span class="text-amber-800 bg-amber-100/70 px-2 py-0.5 rounded font-black text-[11px]" id="game-lh-val">0%</span>
                                </div>
                                <input type="range" id="game-slider-lh" min="0" max="100" value="0" oninput="updateGameSlidersLive()" class="w-full h-1.5 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-amber-600">
                            </div>

                            <!-- Estrogen -->
                            <div class="bg-emerald-50/20 border border-emerald-100/50 p-3.5 rounded-xl">
                                <div class="flex justify-between items-center text-xs font-bold text-slate-700 mb-1">
                                    <span class="flex items-center gap-1.5 text-emerald-700"><span class="w-2.5 h-2.5 rounded-full bg-emerald-600 inline-block"></span> Estrogen (Ovari)</span>
                                    <span class="text-emerald-800 bg-emerald-100/70 px-2 py-0.5 rounded font-black text-[11px]" id="game-estrogen-val">0%</span>
                                </div>
                                <input type="range" id="game-slider-estrogen" min="0" max="100" value="0" oninput="updateGameSlidersLive()" class="w-full h-1.5 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-emerald-600">
                            </div>

                            <!-- Progesteron -->
                            <div class="bg-purple-50/20 border border-purple-100/50 p-3.5 rounded-xl">
                                <div class="flex justify-between items-center text-xs font-bold text-slate-700 mb-1">
                                    <span class="flex items-center gap-1.5 text-purple-700"><span class="w-2.5 h-2.5 rounded-full bg-purple-600 inline-block"></span> Progesteron (Ovari)</span>
                                    <span class="text-purple-800 bg-purple-100/70 px-2 py-0.5 rounded font-black text-[11px]" id="game-progesterone-val">0%</span>
                                </div>
                                <input type="range" id="game-slider-progesterone" min="0" max="100" value="0" oninput="updateGameSlidersLive()" class="w-full h-1.5 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-purple-600">
                            </div>
                        </div>
                    </div>

                    <!-- -->
                    <!-- Action Controls and Live Game Feedback Messages -->
                    <div class="border-t border-slate-100 pt-5 mt-5 space-y-3">
                        <div id="game-feedback-box" class="p-3.5 rounded-xl bg-slate-100 border border-slate-200 text-xs hidden flex items-start gap-3">
                            <span id="game-feedback-icon" class="text-lg mt-0.5"></span>
                            <div>
                                <h4 class="font-bold text-slate-800" id="game-feedback-title">Analisis Keputusan</h4>
                                <p class="text-slate-600 mt-0.5" id="game-feedback-msg">Gerakkan panel meter di atas dan klik butang semakan untuk menganalisis hormon anda.</p>
                            </div>
                        </div>

                        <div class="flex gap-3">
                            <button onclick="resetGameSliders()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold px-4 py-2.5 rounded-xl text-xs transition-all border border-slate-200">
                                <i class="fa-solid fa-undo mr-1"></i> Padam Aras
                            </button>
                            <button id="game-action-btn" onclick="checkGameAnswer()" class="flex-grow bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-700 hover:to-purple-700 text-white font-extrabold py-2.5 px-6 rounded-xl text-xs sm:text-sm shadow-md transition-all flex items-center justify-center gap-1.5">
                                <i class="fa-solid fa-clipboard-check"></i> Semak & Analisis Jawapan
                            </button>
                            <button id="game-next-btn" onclick="nextGameChallenge()" class="bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold px-4 py-2.5 rounded-xl text-xs transition-all shadow-md flex items-center gap-1.5 hidden">
                                Seterusnya <i class="fa-solid fa-arrow-right"></i>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Panel Visualisasi Fisiologi Masa Nyata - Berubah ikut Sliders Pelajar (5 Cols) -->
                <div class="lg:col-span-5 bg-white p-5 rounded-2xl shadow-sm border border-slate-200 flex flex-col justify-between min-h-[460px]">
                    <div class="w-full text-center border-b border-slate-100 pb-3">
                        <h3 class="text-xs font-black text-slate-400 uppercase tracking-widest mb-1">Visual Fisiologi Dinamik Pelajar</h3>
                        <p class="text-[10px] text-slate-500">Melihat tindak balas rahim & ovari secara langsung berdasarkan kombinasi hormon anda</p>
                    </div>

                    <!-- Dynamic Follicle Preview -->
                    <div class="flex flex-col items-center justify-center bg-slate-50 rounded-xl p-4 my-3 border border-slate-100">
                        <span class="text-[10px] font-bold text-slate-500 uppercase tracking-wide mb-1 flex items-center gap-1">
                            <i class="fa-solid fa-egg text-amber-500"></i> Respons Folikel Ovari
                        </span>
                        <div class="w-24 h-24 flex items-center justify-center relative">
                            <svg id="game-ovary-svg" viewBox="0 0 100 100" class="w-20 h-20">
                                <!-- Dynamic layers -->
                            </svg>
                        </div>
                        <span id="game-ovary-text" class="text-[11px] font-bold text-indigo-600 mt-1">Sila laraskan FSH & LH</span>
                    </div>

                    <!-- -->
                    <!-- Dynamic Endometrium Preview -->
                    <div class="flex flex-col items-center justify-center bg-slate-50 rounded-xl p-4 my-3 border border-slate-100 flex-grow">
                        <span class="text-[10px] font-bold text-slate-500 uppercase tracking-wide mb-1 flex items-center gap-1">
                            <i class="fa-solid fa-fill-drip text-red-500"></i> Respons Endometrium Rahim
                        </span>
                        <div class="relative w-full h-24 bg-white border border-slate-200 rounded-lg overflow-hidden flex flex-col justify-end">
                            <svg id="game-uterus-svg" viewBox="0 0 500 200" preserveAspectRatio="none" class="w-full h-full">
                                <!-- Dynamic layers -->
                            </svg>
                        </div>
                        <div class="flex justify-between w-full text-[10px] font-bold text-slate-500 mt-1.5">
                            <span>Ketebalan: <span id="game-thickness-text" class="text-pink-600 font-extrabold">1.0mm</span></span>
                            <span>Salur Darah: <span id="game-vascular-text" class="text-blue-600">Sangat Sedikit</span></span>
                        </div>
                    </div>

                    <!-- Petunjuk sasaran kecil -->
                    <div class="bg-indigo-50 border border-indigo-100 p-3 rounded-xl text-[11px]">
                        <span class="font-extrabold text-indigo-950 block mb-1">Misi Ringkas:</span>
                        <div class="space-y-1 text-slate-700 font-medium">
                            <div class="flex justify-between"><span>Sasar FSH:</span> <span id="target-lbl-fsh" class="font-bold text-indigo-700">-</span></div>
                            <div class="flex justify-between"><span>Sasar LH:</span> <span id="target-lbl-lh" class="font-bold text-indigo-700">-</span></div>
                            <div class="flex justify-between"><span>Sasar Estrogen:</span> <span id="target-lbl-estrogen" class="font-bold text-indigo-700">-</span></div>
                            <div class="flex justify-between"><span>Sasar Progesteron:</span> <span id="target-lbl-progesterone" class="font-bold text-indigo-700">-</span></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== HALAMAN 5: FLASHCARDS & NOTA ==================== -->
        <section id="page5" class="page-section hidden space-y-6">
            <!-- Tajuk Nota & Flashcard -->
            <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                <div>
                    <h2 class="text-xl font-black text-slate-800 flex items-center gap-2">
                        <i class="fa-solid fa-graduation-cap text-indigo-500"></i> Flashcards & Imbasan Nota Ringkas
                    </h2>
                    <p class="text-xs text-slate-500">Gunakan flashcard di bawah untuk menghafal, dan baca rangkuman nota visual ringkas bagi rujukan pantas SPM.</p>
                </div>
                <div class="text-xs bg-slate-100 px-3 py-1.5 rounded-lg font-bold text-slate-500 flex items-center gap-1.5">
                    Skor Hafalan: <span id="flashcard-score" class="text-indigo-600 font-extrabold">0 / 5 Teroka</span>
                </div>
            </div>

            <!-- -->
            <!-- Grid Flashcards Interaktif -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- Bahagian Flashcards (5 Cols) -->
                <div class="lg:col-span-5 bg-gradient-to-tr from-slate-900 to-indigo-950 p-6 rounded-2xl text-white flex flex-col justify-between items-center min-h-[420px]">
                    <div class="w-full text-center">
                        <span class="text-[10px] bg-pink-500/30 text-pink-300 font-black px-2.5 py-1 rounded-full uppercase tracking-wider">Uji Ingatan Anda</span>
                        <h3 class="text-sm font-bold text-indigo-200 mt-2">Klik kad untuk menterbalikkan jawapan!</h3>
                    </div>

                    <!-- Flashcard 3D Block -->
                    <div class="w-full max-w-[280px] h-[220px] flip-card cursor-pointer my-4" id="flashcard-box" onclick="toggleFlipFlashcard()">
                        <div class="flip-card-inner w-full h-full duration-500">
                            <!-- Depan (Front) -->
                            <div class="flip-card-front bg-white text-slate-800 p-5 shadow-xl flex flex-col justify-between border-2 border-indigo-400">
                                <div class="flex justify-between items-center text-slate-400">
                                    <span class="text-[10px] font-black tracking-widest uppercase" id="fc-category">Hormon Biologi</span>
                                    <i class="fa-solid fa-question-circle text-indigo-500 text-lg"></i>
                                </div>
                                <div class="text-center py-2">
                                    <h4 class="font-extrabold text-base md:text-lg leading-relaxed text-indigo-950" id="fc-question">Apakah hormon utama yang merangsang fasa pemulihan endometrium?</h4>
                                </div>
                                <div class="text-[10px] text-center text-slate-400 font-bold">
                                    KLIK UNTUK LIHAT JAWAPAN <i class="fa-solid fa-rotate-right"></i>
                                </div>
                            </div>
                            <!-- Belakang (Back) -->
                            <div class="flip-card-back bg-indigo-900 text-indigo-100 p-5 shadow-xl flex flex-col justify-between border-2 border-indigo-500">
                                <div class="flex justify-between items-center text-indigo-400">
                                    <span class="text-[10px] font-black tracking-widest uppercase">Jawapan Biologi</span>
                                    <i class="fa-solid fa-circle-check text-emerald-400 text-lg"></i>
                                </div>
                                <div class="text-center py-2">
                                    <p class="font-extrabold text-sm md:text-base leading-relaxed text-white" id="fc-answer">Hormon Estrogen. Ia dirembeskan oleh sel folikel matang bagi membina semula tisu endometrium.</p>
                                </div>
                                <div class="text-[10px] text-center text-indigo-400 font-bold">
                                    KLIK UNTUK KEMBALI KE SOALAN <i class="fa-solid fa-rotate-left"></i>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Flashcard Nav Buttons -->
                    <div class="w-full flex justify-between items-center gap-3">
                        <button onclick="prevFlashcard()" class="bg-indigo-900/60 hover:bg-indigo-900 border border-indigo-800 text-indigo-100 font-bold py-1.5 px-3 rounded-lg text-xs transition-all">
                            <i class="fa-solid fa-chevron-left"></i> Sblm
                        </button>
                        <div class="text-xs text-indigo-300 font-extrabold" id="fc-index">KAD 1 / 5</div>
                        <button onclick="nextFlashcard()" class="bg-indigo-900/60 hover:bg-indigo-900 border border-indigo-800 text-indigo-100 font-bold py-1.5 px-3 rounded-lg text-xs transition-all">
                            Seterusnya <i class="fa-solid fa-chevron-right"></i>
                        </button>
                    </div>
                </div>

                <!-- Bahagian Imbasan Nota Ringkas (7 Cols) -->
                <div class="lg:col-span-7 bg-white p-5 rounded-2xl shadow-sm border border-slate-100">
                    <h3 class="text-sm font-extrabold text-slate-400 uppercase tracking-widest mb-4 flex items-center gap-2">
                        <i class="fa-solid fa-book-bookmark text-indigo-500"></i> Imbasan Nota Ringkas SPM
                    </h3>
                    
                    <div class="space-y-3 max-h-[350px] overflow-y-auto custom-scrollbar pr-2">
                        <!-- Nota 1 -->
                        <details class="group bg-slate-50 border border-slate-150 rounded-xl p-3" open>
                            <summary class="font-bold text-xs md:text-sm text-slate-700 cursor-pointer flex items-center justify-between list-none">
                                <span class="flex items-center gap-2"><i class="fa-solid fa-calendar-day text-pink-500"></i> Hari 1 hingga Hari 5 (Fasa Haid)</span>
                                <span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs"></i></span>
                            </summary>
                            <p class="text-xs text-slate-600 mt-2 pl-6 leading-relaxed">
                                Kejatuhan paras <strong>estrogen & progesteron</strong> menyebabkan peluruhan dinding endometrium. Kelenjar pituitari mengesan ketiadaan progesteron dan bertindak balas dengan merembeskan <strong>FSH</strong> bagi memulakan kitaran baharu di ovari.
                            </p>
                        </details>

                        <!-- Nota 2 -->
                        <details class="group bg-slate-50 border border-slate-150 rounded-xl p-3">
                            <summary class="font-bold text-xs md:text-sm text-slate-700 cursor-pointer flex items-center justify-between list-none">
                                <span class="flex items-center gap-2"><i class="fa-solid fa-hourglass-start text-cyan-500"></i> Hari 6 hingga Hari 13 (Fasa Perkembangan Folikel)</span>
                                <span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs"></i></span>
                            </summary>
                            <p class="text-xs text-slate-600 mt-2 pl-6 leading-relaxed">
                                FSH merangsang perkembangan <strong>folikel primer</strong>. Sel-sel folikel matang membebaskan <strong>Estrogen</strong>. Estrogen ini memulihkan endometrium uterus serta memberi maklum balas positif merangsang rembesan <strong>LH</strong> di hipofisis anterior/pituitari.
                            </p>
                        </details>

                        <!-- Nota 3 -->
                        <details class="group bg-slate-50 border border-slate-150 rounded-xl p-3">
                            <summary class="font-bold text-xs md:text-sm text-slate-700 cursor-pointer flex items-center justify-between list-none">
                                <span class="flex items-center gap-2"><i class="fa-solid fa-star text-amber-500"></i> Hari 14 (Hari Ovulasi)</span>
                                <span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs"></i></span>
                            </summary>
                            <p class="text-xs text-slate-600 mt-2 pl-6 leading-relaxed">
                                Pelepasan <strong>oosit sekunder</strong> keluar dari folikel Graaf yang sudah matang menuju ke Tiub Falopio (proses Ovulasi). Baki folikel Graaf akan bertukar menjadi **Korpus Luteum**.
                            </p>
                        </details>

                        <!-- Nota 4 -->
                        <details class="group bg-slate-50 border border-slate-150 rounded-xl p-3">
                            <summary class="font-bold text-xs md:text-sm text-slate-700 cursor-pointer flex items-center justify-between list-none">
                                <span class="flex items-center gap-2"><i class="fa-solid fa-heart text-purple-500"></i> Hari 15 hingga Hari 28 (Fasa Sekretori)</span>
                                <span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs"></i></span>
                            </summary>
                            <p class="text-xs text-slate-600 mt-2 pl-6 leading-relaxed">
                                Korpus luteum merembeskan <strong>Progesteron</strong> & <strong>Estrogen</strong> secara aktif. Progesteron merangsang endometrium uterus agar menjadi lebih tebal, berlekuk, kaya dengan kapilari darah untuk persediaan menerima embrio sekiranya persenyawaan berlaku.
                            </p>
                        </details>
                    </div>

                    <!-- Quick Download/Share/Print Mock Action -->
                    <div class="bg-indigo-50 border border-indigo-100 p-4 rounded-xl mt-4 flex justify-between items-center flex-wrap gap-2 text-xs">
                        <span class="text-indigo-950 font-bold"><i class="fa-solid fa-file-pdf text-red-500"></i> Rujukan visual berdasarkan silibus KSSM Biologi.</span>
                        <button onclick="window.print()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold px-3 py-1.5 rounded-lg shadow-sm transition-all flex items-center gap-1">
                            <i class="fa-solid fa-print"></i> Cetak Nota
                        </button>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-6 border-t border-slate-800 text-xs mt-auto">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row justify-between items-center gap-4">
            <p>&copy; 2026 Cycle-Sync - Modul Biologi Maya Interaktif SPM. Diterbitkan untuk tujuan pembelajaran KSSM Tingkatan 4.</p>
            <div class="flex gap-4">
                <span class="text-slate-500 flex items-center gap-1"><i class="fa-solid fa-graduation-cap"></i> Silibus KSSM</span>
            </div>
        </div>
    </footer>

    <!-- -->
    <script>
        // State Management
        let currentDay = 14; // Default starting at Day 14 (Ovulation)
        let isSimPregnant = false;
        let isSimPlaying = false;
        let simInterval = null;
        let chartInstance = null;
        let fcIndex = 0;
        let exploredFlashcards = new Set();

        // Game State Management (Page 4)
        let currentChallengeIdx = 0;
        let gameScore = 0;
        let solvedChallenges = [false, false, false, false];

        // Scenario definitions for Hormone Controller
        const gameChallenges = [
            {
                stepTitle: "Cabaran 1: Fasa Haid (Hari 1-5)",
                desc: "Aras estrogen dan progesteron perlu menjunam sangat rendah untuk membolehkan endometrium yang tebal meluruh sepenuhnya. Selaraskan hormon ovari di bawah.",
                hint: "FSH (20-45%), LH (0-20%), Estrogen (0-20%), Progesteron (0-15%). Fokus utama: Turunkan hormon ovari ke paras minima!",
                targets: {
                    fsh: { min: 20, max: 45, text: "Sederhana (20% - 45%)" },
                    lh: { min: 0, max: 20, text: "Sangat Rendah (< 20%)" },
                    estrogen: { min: 0, max: 20, text: "Sangat Rendah (< 20%)" },
                    progesterone: { min: 0, max: 15, text: "Sangat Rendah (< 15%)" }
                }
            },
            {
                stepTitle: "Cabaran 2: Fasa Pemulihan (Hari 6-13)",
                desc: "FSH merangsang perkembangan folikel, yang kemudiannya mula merembeskan hormon pemulihan endometrium. Laraskan arasnya untuk membina semula dinding uterus.",
                hint: "FSH (20-55%), LH (0-25%), Estrogen (60-100% - merangsang pemulihan!), Progesteron (0-20%). Fokus utama: Tingkatkan estrogen!",
                targets: {
                    fsh: { min: 20, max: 55, text: "Sederhana (20% - 55%)" },
                    lh: { min: 0, max: 25, text: "Rendah (< 25%)" },
                    estrogen: { min: 60, max: 100, text: "Tinggi (60% - 100%)" },
                    progesterone: { min: 0, max: 20, text: "Rendah (< 20%)" }
                }
            },
            {
                stepTitle: "Cabaran 3: Hari Ovulasi (Hari 14)",
                desc: "Hari 14 ialah kemuncak! Untuk membebaskan oosit sekunder dari folikel Graaf yang matang, kelenjar pituitari perlu menghasilkan satu LONJAKAN hormon pembebasan.",
                hint: "FSH (30-65%), LH (75-100% - Lonjakan LH!), Estrogen (50-90%), Progesteron (0-25%). Fokus utama: Tolak LH ke paras paling maksimum!",
                targets: {
                    fsh: { min: 30, max: 65, text: "Sederhana-Tinggi (30% - 65%)" },
                    lh: { min: 75, max: 100, text: "Lonjakan Maksimum (75% - 100%)" },
                    estrogen: { min: 50, max: 90, text: "Tinggi (50% - 90%)" },
                    progesterone: { min: 0, max: 25, text: "Rendah (< 25%)" }
                }
            },
            {
                stepTitle: "Cabaran 4: Fasa Sekretori (Hari 15-28)",
                desc: "Korpus luteum kini terbentuk. Dinding rahim mesti terus menebal, berlekuk, kaya dengan kapilari untuk bersiap sedia sekiranya persenyawaan oosit berlaku.",
                hint: "FSH (0-20%), LH (0-20%), Estrogen (40-80%), Progesteron (70-100% - untuk mengekalkan endometrium!). Fokus utama: Naikkan Progesteron setinggi mungkin!",
                targets: {
                    fsh: { min: 0, max: 20, text: "Rendah (< 20%)" },
                    lh: { min: 0, max: 20, text: "Rendah (< 20%)" },
                    estrogen: { min: 40, max: 80, text: "Sederhana-Tinggi (40% - 80%)" },
                    progesterone: { min: 70, max: 100, text: "Sangat Tinggi (70% - 100%)" }
                }
            }
        ];

        // Flashcards Data Array
        const flashcardsData = [
            {
                category: "Hormon Kelenjar Pituitari",
                question: "Apakah fungsi utama FSH (Hormon Perangsang Folikel)?",
                answer: "Merangsang ovari untuk mematangkan oosit primer di dalam folikel Graaf, dan merangsang sel ovari merembeskan estrogen."
            },
            {
                category: "Hari Kitaran Utama",
                question: "Bilakah berlakunya lonjakan hormon LH and apakah kesannya?",
                answer: "Lonjakan LH berlaku pada Hari 13, merangsang pembebasan oosit sekunder pada Hari 14 (proses Ovulasi) dari folikel Graaf yang matang."
            },
            {
                category: "Hormon Ovari",
                question: "Apakah fungsi penting Progesteron semasa Kitaran Haid?",
                answer: "Mengekalkan ketebalan endometrium dengan membina saluran kapilari darah dan merangsang kelenjar bagi persediaan penempelan embrio."
            },
            {
                category: "Fisiologi Kehamilan",
                question: "Mengapakah wanita hamil tidak mengalami kitar haid?",
                answer: "Aras Progesteron yang terus tinggi bertindak merencat FSH & LH daripada pituitari, lantas menghentikan pematangan folikel baru dan kitaran haid baru."
            },
            {
                category: "Faktor Keguguran",
                question: "Bagaimanakah kejatuhan mendadak aras progesteron menyebabkan keguguran?",
                answer: "Tanpa progesteron yang mencukupi, rahim tidak boleh menyokong embrio menyebabkan endometrium meluruh dan otot rahim mengecut untuk menyingkirkan plasenta."
            }
        ];

        // Chart Data Definition for 28 Days
        const cycleDays = Array.from({length: 28}, (_, i) => i + 1);
        const cycleChartData = {
            fsh: [25, 20, 18, 16, 15, 18, 22, 24, 25, 24, 23, 26, 45, 55, 30, 20, 15, 12, 11, 10, 10, 10, 11, 12, 15, 20, 24, 25],
            lh:  [10, 8, 8, 8, 9, 10, 12, 13, 14, 15, 18, 35, 95, 80, 25, 15, 11, 10, 9, 8, 8, 7, 7, 8, 8, 9, 10, 10],
            estrogen: [10, 12, 14, 16, 18, 25, 35, 45, 60, 75, 90, 95, 75, 40, 35, 42, 52, 60, 64, 65, 63, 58, 48, 35, 25, 18, 12, 10],
            progesteroneNormal: [5, 5, 5, 5, 5, 5, 5, 6, 6, 6, 6, 8, 12, 18, 32, 50, 70, 85, 92, 95, 94, 88, 75, 55, 35, 18, 8, 5],
            progesteronePreg:   [5, 5, 5, 5, 5, 5, 5, 6, 6, 6, 6, 8, 12, 18, 32, 50, 70, 85, 92, 95, 96, 97, 98, 98, 99, 99, 99, 99],
            liningNormal: [1.5, 1.2, 1.0, 1.2, 1.5, 2.0, 2.8, 3.5, 4.2, 5.0, 5.8, 6.5, 7.0, 7.5, 8.0, 8.4, 8.8, 9.0, 9.2, 9.4, 9.5, 9.2, 8.5, 7.0, 4.5, 2.5, 1.8, 1.5],
            liningPreg:   [1.5, 1.2, 1.0, 1.2, 1.5, 2.0, 2.8, 3.5, 4.2, 5.0, 5.8, 6.5, 7.0, 7.5, 8.0, 8.4, 8.8, 9.0, 9.2, 9.4, 9.5, 9.6, 9.7, 9.8, 9.8, 9.9, 9.9, 9.9]
        };

        window.onload = function() {
            // Draw interactive Roda Hari
            drawCycleWheel();
            // Init live chart representation
            initHormoneChart();
            // Trigger first visual simulation update
            updateSimulationVisuals();
            // Initialize hormone game
            initHormoneGame();
            // Load first flashcard
            loadFlashcard(0);
        }

        // Dissmiss Welcome Screen
        function dismissWelcomeScreen() {
            const welcome = document.getElementById('welcome-screen');
            welcome.style.opacity = '0';
            setTimeout(() => {
                welcome.classList.add('hidden');
                welcome.style.visibility = 'hidden';
            }, 600);
        }

        // Switch SPA Pages (Expanded to support 5 pages)
        function switchPage(pageId) {
            // Sembunyikan semua bahagian seksyen
            document.querySelectorAll('.page-section').forEach(sec => sec.classList.add('hidden'));
            
            // Buang kelas aktif dari semua tab navigasi
            document.querySelectorAll('.page-tab').forEach(tab => {
                tab.className = "page-tab px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all text-pink-100 hover:text-white whitespace-nowrap";
            });

            const currentPage = document.getElementById(pageId);
            if (currentPage) {
                // Tunjukkan halaman aktif semasa
                currentPage.classList.remove('hidden');
            }

            const currentNav = document.getElementById(`nav-${pageId}`);
            if (currentNav) {
                // Tambah penggayaan aktif pada tab semasa
                currentNav.className = "page-tab px-3 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all text-white bg-white/20 whitespace-nowrap";
            }

            // Jika membuka Halaman 2 (Simulasi), selaraskan saiz grafik hormon Chart.js
            if (pageId === 'page2' && chartInstance) {
                setTimeout(() => {
                    chartInstance.resize();
                    chartInstance.update();
                }, 50);
            }
        }

        function drawCycleWheel() {
            const svg = document.getElementById('svg-roda-hari');
            svg.innerHTML = ''; // Clear prior elements
            
            const numSlices = 28;
            const radius = 95;
            const centerX = 100;
            const centerY = 100;
            
            for (let i = 0; i < numSlices; i++) {
                const day = i + 1;
                const angleStart = (i * 360) / numSlices;
                const angleEnd = ((i + 1) * 360) / numSlices;
                
                // Color mapping berdasarkan fasa kitaran haid
                let color = '#c084fc'; // Ungu (Sekretori 15-28)
                if (day >= 1 && day <= 5) color = '#f87171'; // Merah (Haid)
                else if (day >= 6 && day <= 13) color = '#22d3ee'; // Sian (Fasa Pemulihan)
                else if (day === 14) color = '#fbbf24'; // Kuning (Ovulasi)
                
                // Convert polar coordinates to Cartesian
                const radStart = (angleStart * Math.PI) / 180;
                const radEnd = (angleEnd * Math.PI) / 180;
                
                const x1 = centerX + radius * Math.cos(radStart);
                const y1 = centerY + radius * Math.sin(radStart);
                const x2 = centerX + radius * Math.cos(radEnd);
                const y2 = centerY + radius * Math.sin(radEnd);
                
                // SVG Path for slice
                const slicePath = `
                    M ${centerX} ${centerY} 
                    L ${x1} ${y1} 
                    A ${radius} ${radius} 0 0 1 ${x2} ${y2} 
                    Z
                `;
                
                // Create SVG Group
                const group = document.createElementNS("http://www.w3.org/2000/svg", "g");
                group.setAttribute("class", "cursor-pointer group");
                group.onclick = () => selectDayFromWheel(day);
                
                // Path
                const pathEl = document.createElementNS("http://www.w3.org/2000/svg", "path");
                pathEl.setAttribute("d", slicePath);
                pathEl.setAttribute("fill", color);
                pathEl.setAttribute("stroke", "#ffffff");
                pathEl.setAttribute("stroke-width", "1");
                pathEl.setAttribute("id", `wheel-slice-${day}`);
                pathEl.setAttribute("class", "transition-all hover:opacity-80");
                
                // Teks bagi nombor hari
                const textAngle = angleStart + (360 / numSlices) / 2;
                const textRad = (textAngle * Math.PI) / 180;
                const textRadius = radius - 15; // Kedudukan teks di dalam hirisan
                const tx = centerX + textRadius * Math.cos(textRad);
                const ty = centerY + textRadius * Math.sin(textRad);
                
                const textEl = document.createElementNS("http://www.w3.org/2000/svg", "text");
                textEl.setAttribute("x", tx);
                textEl.setAttribute("y", ty);
                textEl.setAttribute("fill", "#1e293b");
                textEl.setAttribute("font-size", "7");
                textEl.setAttribute("font-weight", "black");
                textEl.setAttribute("text-anchor", "middle");
                textEl.setAttribute("dominant-baseline", "central");
                textEl.setAttribute("transform", `rotate(${textAngle + 90}, ${tx}, ${ty})`);
                textEl.textContent = day;
                
                group.appendChild(pathEl);
                group.appendChild(textEl);
                svg.appendChild(group);
            }
        }

        // Wheel day selection event
        function selectDayFromWheel(day) {
            currentDay = day;
            updateSimulationVisuals();
        }

        function initHormoneChart() {
            const ctx = document.getElementById('liveHormoneChart').getContext('2d');
            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: cycleDays,
                    datasets: [
                        {
                            label: 'FSH (Biru)',
                            data: cycleChartData.fsh,
                            borderColor: '#2563eb', // Royal Blue diselaraskan
                            borderWidth: 2.5,
                            tension: 0.4,
                            pointRadius: 0,
                            pointHoverRadius: 6,
                            fill: false
                        },
                        {
                            label: 'LH (Jingga)',
                            data: cycleChartData.lh,
                            borderColor: '#ea580c', // Vivid Orange diselaraskan
                            borderWidth: 2.5,
                            tension: 0.4,
                            pointRadius: 0,
                            pointHoverRadius: 6,
                            fill: false
                        },
                        {
                            label: 'Estrogen (Hijau)',
                            data: cycleChartData.estrogen,
                            borderColor: '#10b981', // Emerald Green diselaraskan
                            borderWidth: 2.5,
                            tension: 0.4,
                            pointRadius: 0,
                            pointHoverRadius: 6,
                            fill: false
                        },
                        {
                            label: 'Progesteron (Ungu)',
                            data: isSimPregnant ? cycleChartData.progesteronePreg : cycleChartData.progesteroneNormal,
                            borderColor: '#8b5cf6', // Amethyst Purple diselaraskan
                            borderWidth: 2.5,
                            tension: 0.4,
                            pointRadius: 0,
                            pointHoverRadius: 6,
                            fill: false
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { 
                            display: true,
                            position: 'top',
                            labels: {
                                font: {
                                    size: 10,
                                    weight: 'bold',
                                    family: 'Inter'
                                },
                                boxWidth: 12
                            }
                        },
                        tooltip: {
                            mode: 'index',
                            intersect: false,
                            backgroundColor: 'rgba(15, 23, 42, 0.9)',
                            titleFont: { size: 11, weight: 'bold', family: 'Inter' },
                            bodyFont: { size: 10, family: 'Inter' }
                        }
                    },
                    scales: {
                        x: { 
                            display: true, 
                            grid: { display: false },
                            ticks: {
                                font: { size: 9, family: 'Inter' }
                            }
                        },
                        y: { 
                            min: 0, 
                            max: 110, 
                            grid: { color: '#f1f5f9' },
                            ticks: {
                                font: { size: 9, family: 'Inter' },
                                callback: function(value) { return value + "%"; }
                            }
                        }
                    }
                }
            });
        }

        // Set Pregnancy Mode Simulation Toggles
        function setSimPregnancyMode(preg) {
            isSimPregnant = preg;
            const btnNo = document.getElementById('sim-btn-no-preg');
            const btnPreg = document.getElementById('sim-btn-preg');
            
            if (isSimPregnant) {
                btnPreg.className = "px-3 py-1.5 rounded-lg text-xs font-bold transition-all bg-white text-indigo-600 shadow-sm border border-indigo-150";
                btnNo.className = "px-3 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-500 hover:text-pink-600";
            } else {
                btnNo.className = "px-3 py-1.5 rounded-lg text-xs font-bold transition-all bg-white text-pink-600 shadow-sm border border-pink-150";
                btnPreg.className = "px-3 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-500 hover:text-indigo-600";
            }

            // Update chart data & update simulation elements
            if (chartInstance) {
                chartInstance.data.datasets[3].data = isSimPregnant ? cycleChartData.progesteronePreg : cycleChartData.progesteroneNormal;
                chartInstance.update();
            }
            updateSimulationVisuals();
        }

        function toggleSimPlay() {
            const playText = document.getElementById('sim-play-text');
            const playIcon = document.getElementById('sim-play-icon');
            
            if (isSimPlaying) {
                clearInterval(simInterval);
                isSimPlaying = false;
                playText.innerText = "Mainkan Putaran";
                playIcon.className = "fa-solid fa-play";
            } else {
                isSimPlaying = true;
                playText.innerText = "Hentikan Putaran";
                playIcon.className = "fa-solid fa-pause";
                
                simInterval = setInterval(() => {
                    currentDay++;
                    if (currentDay > 28) currentDay = 1;
                    updateSimulationVisuals();
                }, 1000); // Progresses one day per second
            }
        }

        function resetSim() {
            if (isSimPlaying) toggleSimPlay();
            currentDay = 1;
            updateSimulationVisuals();
        }

        function updateSimulationVisuals() {
            const idx = currentDay - 1;
            
            // Dapatkan nilai hormon semasa daripada dataset kitaran
            const fshVal = cycleChartData.fsh[idx];
            const lhVal = cycleChartData.lh[idx];
            const estVal = cycleChartData.estrogen[idx];
            const progVal = isSimPregnant ? cycleChartData.progesteronePreg[idx] : cycleChartData.progesteroneNormal[idx];

            // Kemas kini meter progress bar & lencana teks %
            document.getElementById('bar-fsh').style.width = `${fshVal}%`;
            document.getElementById('badge-fsh').innerText = `${fshVal}%`;

            document.getElementById('bar-lh').style.width = `${lhVal}%`;
            document.getElementById('badge-lh').innerText = `${lhVal}%`;

            document.getElementById('bar-estrogen').style.width = `${estVal}%`;
            document.getElementById('badge-estrogen').innerText = `${estVal}%`;

            document.getElementById('bar-progesterone').style.width = `${progVal}%`;
            document.getElementById('badge-progesterone').innerText = `${progVal}%`;
            
            // Kemas kini nombor hari semasa pada tajuk meter
            document.getElementById('meter-current-day').innerText = currentDay;

            // 1. Update Roda segment selection
            document.querySelectorAll('#svg-roda-hari path').forEach(p => {
                p.setAttribute("stroke", "#ffffff");
                p.setAttribute("stroke-width", "1");
            });
            const selectedSlice = document.getElementById(`wheel-slice-${currentDay}`);
            if (selectedSlice) {
                selectedSlice.setAttribute("stroke", "#0f172a");
                selectedSlice.setAttribute("stroke-width", "3");
            }

            // 2. Update Inner text display on wheel
            document.getElementById('roda-day-number').innerText = currentDay;
            
            // 3. Phase metadata
            let phaseTitle = "";
            let phaseDesc = "";
            let miniPhase = "";
            let elementClass = "";
            let textFasaLabel = "";

            if (currentDay >= 1 && currentDay <= 5) {
                phaseTitle = "Fasa Haid (Hari 1-5)";
                phaseDesc = "Aras estrogen & progesteron luruh. Endometrium menipis dan meluruh keluar bersama darah haid. Pituitari mula membebaskan FSH semula.";
                miniPhase = "Haid";
                elementClass = "bg-red-50 border border-red-200 text-red-900";
                textFasaLabel = "Fasa Haid (Hari 1-5)";
            } else if (currentDay >= 6 && currentDay <= 13) {
                phaseTitle = "Fasa Pemulihan & Perkembangan (Hari 6-13)";
                phaseDesc = "Oosit primer berkembang kepada oosit sekunder di dalam folikel yang kian membesar. Estrogen dirembes untuk memulih & menebalkan dinding rahim.";
                miniPhase = "Perkembangan";
                elementClass = "bg-cyan-50 border border-cyan-200 text-cyan-900";
                textFasaLabel = "Fasa Folikel (Hari 6-13)";
            } else if (currentDay === 14) {
                phaseTitle = "Hari Ovulasi (Hari 14)";
                phaseDesc = "Lonjakan estrogen pada Hari 12-13 mencetuskan kemuncak pembuakan LH. LH merangsang pembebasan oosit sekunder ke Tiub Falopio.";
                miniPhase = "Ovulasi!";
                elementClass = "bg-amber-50 border border-amber-200 text-amber-900 animate-pulse-gold";
                textFasaLabel = "Ovulasi (Hari 14)";
            } else {
                if (isSimPregnant) {
                    phaseTitle = "Fasa Sekretori - Berlaku Kehamilan (Hari 15-28)";
                    phaseDesc = "Embrio menempel. Korpus luteum diperlihara dan terus merembeskan estrogen serta progesteron yang tinggi untuk mengekalkan kehamilan.";
                    miniPhase = "Hamil";
                    elementClass = "bg-indigo-50 border border-indigo-200 text-indigo-900";
                    textFasaLabel = "Kehamilan (Hari 15-28)";
                } else {
                    phaseTitle = "Fasa Sekretori Normal (Hari 15-28)";
                    phaseDesc = "Korpus luteum menghasilkan progesteron tinggi bagi menebalkan endometrium (vaskular). Jika tiada pensenyawaan, ia merosot pada hari ke-28.";
                    miniPhase = "Sekretori";
                    elementClass = "bg-purple-50 border border-purple-200 text-purple-900";
                    textFasaLabel = "Fasa Luteal (Hari 15-28)";
                }
            }

            document.getElementById('roda-phase-mini').innerText = miniPhase;
            document.getElementById('sim-day-badge').innerText = `HARI ${currentDay}`;
            document.getElementById('sim-fasa-card').className = `${elementClass} p-4 rounded-2xl transition-all duration-300`;
            document.getElementById('sim-fasa-title').innerHTML = `<i class="fa-solid fa-rotate"></i> ${phaseTitle}`;
            document.getElementById('sim-fasa-desc').innerText = phaseDesc;

            // Synchronize Slider element
            const daySlider = document.getElementById('sim-day-slider');
            if (daySlider) {
                daySlider.value = currentDay;
                document.getElementById('slider-day-val').innerText = currentDay;
            }

            // 4. Update Ovari (Follicle) Graphic
            updateOvaryGraphic();

            // 5. Update Endometrium Thickness Graphic
            updateEndometriumGraphic(textFasaLabel);

            // 6. Focus point and update chart
            if (chartInstance) {
                for (let i = 0; i < 4; i++) {
                    const radiusArr = new Array(28).fill(0);
                    radiusArr[idx] = 6;
                    chartInstance.data.datasets[i].pointRadius = radiusArr;
                }
                chartInstance.update('none'); // Update real-time tanpa fasa animasi lambat
            }
        }

        function updateOvaryGraphic() {
            const folSvg = document.getElementById('sim-svg-follicle');
            const stateLabel = document.getElementById('sim-follicle-state');
            const spark = document.getElementById('sim-ovulation-spark');
            
            folSvg.innerHTML = '';
            spark.classList.add('hidden');

            let svgCode = '';
            // Background stroma ovarium
            svgCode += `<circle cx="50" cy="50" r="45" fill="none" stroke="#f1f5f9" stroke-width="2" stroke-dasharray="2,2"/>`;

            if (currentDay >= 1 && currentDay <= 5) {
                stateLabel.innerText = "Folikel Primer";
                svgCode += `
                    <circle cx="50" cy="50" r="10" fill="#fecdd3" stroke="#f43f5e" stroke-width="1.5" />
                    <circle cx="50" cy="50" r="2.5" fill="#e11d48" />
                `;
            } else if (currentDay >= 6 && currentDay <= 10) {
                stateLabel.innerText = "Folikel Sekunder";
                svgCode += `
                    <circle cx="50" cy="50" r="18" fill="#ffe4e6" stroke="#f43f5e" stroke-width="1.5" />
                    <circle cx="45" cy="46" r="5" fill="#bae6fd" opacity="0.8" />
                    <circle cx="56" cy="54" r="4" fill="#fda4af" stroke="#e11d48" stroke-width="1" />
                `;
            } else if (currentDay >= 11 && currentDay <= 13) {
                stateLabel.innerText = "Folikel Graaf";
                svgCode += `
                    <circle cx="50" cy="50" r="28" fill="#ffe4e6" stroke="#f43f5e" stroke-width="2" />
                    <path d="M 35 40 A 15 15 0 1 1 65 65 Z" fill="#e0f2fe" opacity="0.9" />
                    <circle cx="62" cy="48" r="6" fill="#fda4af" stroke="#e11d48" stroke-width="1.5" />
                    <circle cx="62" cy="48" r="2" fill="#ffffff" />
                `;
            } else if (currentDay === 14) {
                stateLabel.innerText = "Letusan Ovulasi!";
                spark.classList.remove('hidden');
                svgCode += `
                    <!-- Broken follicle structure -->
                    <path d="M 30 50 C 30 35, 70 30, 75 45 C 72 55, 60 68, 50 70 C 35 68, 30 60, 30 50" fill="#fecdd3" stroke="#f43f5e" stroke-dasharray="1,1" stroke-width="1.5" />
                    <!-- Oocyte escaping -->
                    <circle cx="80" cy="40" r="6.5" fill="#fda4af" stroke="#e11d48" stroke-width="1.5" />
                    <circle cx="80" cy="40" r="2" fill="#ffffff" />
                `;
            } else if (currentDay >= 15 && currentDay <= 21) {
                stateLabel.innerText = "Korpus Luteum";
                svgCode += `
                    <circle cx="50" cy="50" r="22" fill="#fef08a" stroke="#ca8a04" stroke-width="2" />
                    <circle cx="50" cy="50" r="8" fill="#eab308" opacity="0.5" />
                `;
            } else {
                if (isSimPregnant) {
                    stateLabel.innerText = "Korpus Luteum Kelemahan";
                    svgCode += `
                        <circle cx="50" cy="50" r="26" fill="#fde047" stroke="#eab308" stroke-width="2.5" />
                        <circle cx="50" cy="50" r="12" fill="#fef08a" stroke="#ca8a04" stroke-width="1" />
                    `;
                } else {
                    stateLabel.innerText = "Korpus Luteum Merosot";
                    svgCode += `
                        <path d="M 42 42 Q 50 38 54 44 Q 58 54 50 56 Q 44 58 40 48 Z" fill="#e2e8f0" stroke="#94a3b8" stroke-width="2" />
                    `;
                }
            }
            folSvg.innerHTML = svgCode;
        }

        function updateEndometriumGraphic(textFasaLabel) {
            const idx = currentDay - 1;
            const liningLevel = isSimPregnant ? cycleChartData.liningPreg[idx] : cycleChartData.liningNormal[idx];
            
            // Kemas kini ketebalan milimeter (mm) & fasa
            document.getElementById('sim-thickness-mm').innerText = `${liningLevel.toFixed(1)}mm`;
            document.getElementById('sim-fasa-badge').innerText = textFasaLabel;

            const stateLabel = document.getElementById('sim-lining-state');
            if (liningLevel <= 1.5) {
                stateLabel.innerText = "Meluruh & Nipis";
                stateLabel.className = "text-[10px] font-bold text-red-600 bg-red-50 px-2 py-0.5 rounded-md";
            } else if (liningLevel <= 4.5) {
                stateLabel.innerText = "Fasa Pemulihan";
                stateLabel.className = "text-[10px] font-bold text-cyan-600 bg-cyan-50 px-2 py-0.5 rounded-md";
            } else if (liningLevel <= 7.5) {
                stateLabel.innerText = "Penebalan Sederhana";
                stateLabel.className = "text-[10px] font-bold text-purple-600 bg-purple-50 px-2 py-0.5 rounded-md";
            } else {
                stateLabel.innerText = "Sangat Tebal & Vaskular";
                stateLabel.className = "text-[10px] font-bold text-emerald-600 bg-emerald-50 px-2 py-0.5 rounded-md";
            }

            const svg = document.getElementById('uterus-svg-display');
            svg.innerHTML = '';

            // Miometrium bermula pada y = 170 hingga y = 200 (viewBox 500x200)
            const yMiometrium = 170;
            // Ketinggian dinding endometrium dinaikkan secara dinamik mengikut paras hormon progesteron
            const yTop = yMiometrium - ((liningLevel / 10.0) * 125);

            // 1. Dinding Endometrium (Merah Crimson lembut)
            const waveAmplitude = liningLevel > 3 ? 5 : 2; 
            const pathEndometrium = `
                M 0,${yTop} 
                Q 62.5,${yTop - waveAmplitude} 125,${yTop}
                Q 187.5,${yTop + waveAmplitude} 250,${yTop}
                Q 312.5,${yTop - waveAmplitude} 375,${yTop}
                Q 437.5,${yTop + waveAmplitude} 500,${yTop}
                L 500,${yMiometrium}
                L 0,${yMiometrium}
                Z
            `;

            const pathEl = document.createElementNS("http://www.w3.org/2000/svg", "path");
            pathEl.setAttribute("d", pathEndometrium);
            pathEl.setAttribute("fill", "#cc3355"); // Crimson Pink Khas Buku Teks
            svg.appendChild(pathEl);

            // 2. Salur Darah Berpasangan (Arteri Merah & Vena Biru Berpilin)
            const vesselCount = 9;
            const spacing = 500 / (vesselCount + 1);
            const endometriumHeight = yMiometrium - yTop;

            if (endometriumHeight > 10) {
                for (let i = 1; i <= vesselCount; i++) {
                    const x = i * spacing;
                    
                    // Laluan lingkaran Arteri (Merah) - offset kiri sikit (-7px)
                    let dRedCurve = `M ${x - 7},${yMiometrium}`;
                    // Laluan lingkaran Vena (Biru) - offset kanan sikit (+7px)
                    let dBlueCurve = `M ${x + 7},${yMiometrium}`;
                    
                    const curveSegments = 4;
                    const segmentHeight = endometriumHeight / curveSegments;
                    
                    for (let j = 1; j <= curveSegments; j++) {
                        const targetY = yMiometrium - (j * segmentHeight);
                        const controlY = targetY + (segmentHeight / 2);
                        
                        // Menghasilkan selekoh sinus alunan berlawanan
                        const bendXRed = (j % 2 === 0) ? x - 14 : x;
                        const bendXBlue = (j % 2 === 0) ? x : x + 14;
                        
                        dRedCurve += ` Q ${bendXRed},${controlY} ${x - 5},${targetY}`;
                        dBlueCurve += ` Q ${bendXBlue},${controlY} ${x + 5},${targetY}`;
                    }

                    // Lukis Arteri Spiral (Merah Terang)
                    const redEl = document.createElementNS("http://www.w3.org/2000/svg", "path");
                    redEl.setAttribute("d", dRedCurve);
                    redEl.setAttribute("stroke", "#ff3b30"); // Red Artery
                    redEl.setAttribute("stroke-width", "2");
                    redEl.setAttribute("fill", "none");
                    redEl.setAttribute("stroke-linecap", "round");
                    svg.appendChild(redEl);

                    // Lukis Vena Spiral (Biru Terang / Sian)
                    const blueEl = document.createElementNS("http://www.w3.org/2000/svg", "path");
                    blueEl.setAttribute("d", dBlueCurve);
                    blueEl.setAttribute("stroke", "#2f80ed"); // Blue Vein
                    blueEl.setAttribute("stroke-width", "1.8");
                    blueEl.setAttribute("fill", "none");
                    blueEl.setAttribute("stroke-linecap", "round");
                    svg.appendChild(blueEl);
                }
            }

            // 3. Lapisan Miometrium
            const miometriumEl = document.createElementNS("http://www.w3.org/2000/svg", "rect");
            miometriumEl.setAttribute("x", "0");
            miometriumEl.setAttribute("y", `${yMiometrium}`);
            miometriumEl.setAttribute("width", "500");
            miometriumEl.setAttribute("height", "30");
            miometriumEl.setAttribute("fill", "#fbcfe8"); 
            svg.appendChild(miometriumEl);

            // 4. Label bertulis "Miometrium"
            const textEl = document.createElementNS("http://www.w3.org/2000/svg", "text");
            textEl.setAttribute("x", "20");
            textEl.setAttribute("y", `${yMiometrium + 20}`);
            textEl.setAttribute("fill", "#9d174d"); 
            textEl.setAttribute("font-weight", "bold");
            textEl.setAttribute("font-size", "14");
            textEl.setAttribute("font-family", "Inter, sans-serif");
            textEl.textContent = "Miometrium";
            svg.appendChild(textEl);
        }

        // Game Logic (Page 4)
        function initHormoneGame() {
            loadGameChallenge(0);
        }

        function loadGameChallenge(index) {
            currentChallengeIdx = index;
            const challenge = gameChallenges[currentChallengeIdx];

            // Render details
            document.getElementById('game-challenge-step').innerText = `Cabaran ${index + 1} daripada 4`;
            document.getElementById('game-challenge-title').innerText = challenge.stepTitle;
            document.getElementById('game-challenge-desc').innerText = challenge.desc;

            // Render small targets label box
            document.getElementById('target-lbl-fsh').innerText = challenge.targets.fsh.text;
            document.getElementById('target-lbl-lh').innerText = challenge.targets.lh.text;
            document.getElementById('target-lbl-estrogen').innerText = challenge.targets.estrogen.text;
            document.getElementById('target-lbl-progesterone').innerText = challenge.targets.progesterone.text;

            // Reset box feedback
            document.getElementById('game-feedback-box').classList.add('hidden');
            document.getElementById('game-next-btn').classList.add('hidden');
            document.getElementById('game-action-btn').classList.remove('hidden');

            resetGameSliders();
        }

        function updateGameSlidersLive() {
            const fsh = parseInt(document.getElementById('game-slider-fsh').value);
            const lh = parseInt(document.getElementById('game-slider-lh').value);
            const estrogen = parseInt(document.getElementById('game-slider-estrogen').value);
            const progesterone = parseInt(document.getElementById('game-slider-progesterone').value);

            // Update text labels
            document.getElementById('game-fsh-val').innerText = `${fsh}%`;
            document.getElementById('game-lh-val').innerText = `${lh}%`;
            document.getElementById('game-estrogen-val').innerText = `${estrogen}%`;
            document.getElementById('game-progesterone-val').innerText = `${progesterone}%`;

            // Live Uterus rendering (Lining thickness based on Estrogen, vessel density on Progesterone)
            const thickness = 1.0 + (estrogen / 100.0) * 4.0 + (progesterone / 100.0) * 5.0; // max ~ 10mm
            document.getElementById('game-thickness-text').innerText = `${thickness.toFixed(1)}mm`;

            let vascularLabel = "Sangat Sedikit";
            if (progesterone > 70) vascularLabel = "Sangat Lebat & Berpilin (Sedia untuk Zigot)";
            else if (progesterone > 35) vascularLabel = "Sederhana (Mula Membentuk)";
            else if (estrogen > 50) vascularLabel = "Sedikit (Mula Pulih)";
            document.getElementById('game-vascular-text').innerText = vascularLabel;

            renderDynamicStudentUterus(thickness, progesterone);

            // Live Ovary rendering (Follicle size based on FSH, burst based on LH)
            renderDynamicStudentOvary(fsh, lh);
        }

        function renderDynamicStudentUterus(thickness, progesterone) {
            const svg = document.getElementById('game-uterus-svg');
            svg.innerHTML = '';

            const yMiometrium = 170;
            const yTop = yMiometrium - ((thickness / 10.0) * 125);

            // Draw Endometrium
            const pathEndometrium = `
                M 0,${yTop} 
                Q 125,${yTop - 4} 250,${yTop}
                Q 375,${yTop + 4} 500,${yTop}
                L 500,${yMiometrium}
                L 0,${yMiometrium}
                Z
            `;
            const pathEl = document.createElementNS("http://www.w3.org/2000/svg", "path");
            pathEl.setAttribute("d", pathEndometrium);
            pathEl.setAttribute("fill", "#dd4466");
            svg.appendChild(pathEl);

            // Draw Spiral vessels if progesterone is higher
            if (thickness > 2.0) {
                const vesselCount = 7;
                const spacing = 500 / (vesselCount + 1);
                const height = yMiometrium - yTop;

                for (let i = 1; i <= vesselCount; i++) {
                    const x = i * spacing;
                    let dCurve = `M ${x},${yMiometrium}`;
                    const segments = 3;
                    const segHeight = height / segments;

                    for (let j = 1; j <= segments; j++) {
                        const targetY = yMiometrium - (j * segHeight);
                        const controlY = targetY + (segHeight / 2);
                        const bendX = (j % 2 === 0) ? x - (progesterone / 8) : x + (progesterone / 8);
                        dCurve += ` Q ${bendX},${controlY} ${x},${targetY}`;
                    }

                    const vessel = document.createElementNS("http://www.w3.org/2000/svg", "path");
                    vessel.setAttribute("d", dCurve);
                    vessel.setAttribute("stroke", "#ff2222");
                    vessel.setAttribute("stroke-width", "1.8");
                    vessel.setAttribute("fill", "none");
                    svg.appendChild(vessel);
                }
            }

            // Draw Miometrium
            const miometrium = document.createElementNS("http://www.w3.org/2000/svg", "rect");
            miometrium.setAttribute("x", "0");
            miometrium.setAttribute("y", `${yMiometrium}`);
            miometrium.setAttribute("width", "500");
            miometrium.setAttribute("height", "30");
            miometrium.setAttribute("fill", "#ffd2e8");
            svg.appendChild(miometrium);
        }

        function renderDynamicStudentOvary(fsh, lh) {
            const svg = document.getElementById('game-ovary-svg');
            const txt = document.getElementById('game-ovary-text');
            svg.innerHTML = '';

            // Base ovary outline
            svg.innerHTML += `<circle cx="50" cy="50" r="45" fill="none" stroke="#e2e8f0" stroke-width="2" stroke-dasharray="2,2"/>`;

            let follicleSize = 5 + (fsh / 100.0) * 20; // 5px to 25px max size

            if (lh > 75 && fsh > 25) {
                // Letusan Ovulasi triggered by LH Surge
                txt.innerText = "Letusan Ovulasi Berjaya! Oosit sekunder dibebaskan.";
                svg.innerHTML += `
                    <circle cx="50" cy="50" r="${follicleSize}" fill="#fee2e2" stroke="#ef4444" stroke-width="2" stroke-dasharray="3,3"/>
                    <circle cx="75" cy="30" r="7" fill="#fda4af" stroke="#e11d48" stroke-width="2" />
                    <circle cx="75" cy="30" r="2.5" fill="#ffffff" />
                `;
            } else if (fsh > 60) {
                txt.innerText = "Folikel Graaf Matang sedia untuk ovulasi (Perlu LH!)";
                svg.innerHTML += `
                    <circle cx="50" cy="50" r="${follicleSize}" fill="#ffe4e6" stroke="#f43f5e" stroke-width="2" />
                    <circle cx="45" cy="45" r="${follicleSize * 0.3}" fill="#bae6fd" opacity="0.6" />
                    <circle cx="55" cy="50" r="5" fill="#fda4af" stroke="#e11d48" stroke-width="1.5" />
                    <circle cx="55" cy="50" r="1.5" fill="#ffffff" />
                `;
            } else if (fsh > 20) {
                txt.innerText = "Folikel sedang berkembang (Membesar...)";
                svg.innerHTML += `
                    <circle cx="50" cy="50" r="${follicleSize}" fill="#ffe4e6" stroke="#f43f5e" stroke-width="1.5" />
                    <circle cx="50" cy="50" r="3" fill="#e11d48" />
                `;
            } else {
                txt.innerText = "Folikel tidak berkembang / mereput (Aras FSH terlalu rendah)";
                svg.innerHTML += `
                    <circle cx="50" cy="50" r="6" fill="#fbcfe8" stroke="#db2777" stroke-width="1" />
                `;
            }
        }

        function checkGameAnswer() {
            const fsh = parseInt(document.getElementById('game-slider-fsh').value);
            const lh = parseInt(document.getElementById('game-slider-lh').value);
            const estrogen = parseInt(document.getElementById('game-slider-estrogen').value);
            const progesterone = parseInt(document.getElementById('game-slider-progesterone').value);

            const challenge = gameChallenges[currentChallengeIdx];
            const targets = challenge.targets;

            // Validate each hormone
            const fshOk = fsh >= targets.fsh.min && fsh <= targets.fsh.max;
            const lhOk = lh >= targets.lh.min && lh <= targets.lh.max;
            const estOk = estrogen >= targets.estrogen.min && estrogen <= targets.estrogen.max;
            const progOk = progesterone >= targets.progesterone.min && progesterone <= targets.progesterone.max;

            const feedbackBox = document.getElementById('game-feedback-box');
            const feedbackIcon = document.getElementById('game-feedback-icon');
            const feedbackTitle = document.getElementById('game-feedback-title');
            const feedbackMsg = document.getElementById('game-feedback-msg');

            feedbackBox.classList.remove('hidden');

            if (fshOk && lhOk && estOk && progOk) {
                // Success
                feedbackBox.className = "p-3.5 rounded-xl bg-emerald-50 border border-emerald-200 text-xs flex items-start gap-3 text-emerald-900";
                feedbackIcon.className = "fa-solid fa-circle-check text-emerald-600 text-lg";
                feedbackTitle.innerText = "Kombinasi Sempurna! Tahniah!";
                feedbackMsg.innerText = "Kadar hormon anda adalah tepat bagi fasa ini. Anda telah memahami tindak balas sistem endokrin pembiakan dengan baik.";

                solvedChallenges[currentChallengeIdx] = true;
                updateGameScore();

                // Show next button
                document.getElementById('game-action-btn').classList.add('hidden');
                document.getElementById('game-next-btn').classList.remove('hidden');
            } else {
                // Fail - show customized tips
                feedbackBox.className = "p-3.5 rounded-xl bg-rose-50 border border-rose-200 text-xs flex items-start gap-3 text-rose-900";
                feedbackIcon.className = "fa-solid fa-triangle-exclamation text-rose-600 text-lg";
                feedbackTitle.innerText = "Kombinasi Kurang Tepat!";
                
                let tips = "Sila semak petunjuk biologi ini: ";
                if (!fshOk) tips += `FSH sepatutnya berada pada paras ${targets.fsh.text}. `;
                if (!lhOk) tips += `LH sepatutnya berada pada paras ${targets.lh.text}. `;
                if (!estOk) tips += `Estrogen sepatutnya berada pada paras ${targets.estrogen.text}. `;
                if (!progOk) tips += `Progesteron sepatutnya berada pada paras ${targets.progesterone.text}. `;

                feedbackMsg.innerText = tips;
            }
        }

        function updateGameScore() {
            gameScore = solvedChallenges.filter(Boolean).length;
            document.getElementById('game-score-badge').innerText = `${gameScore} / 4 Berjaya`;
        }

        function nextGameChallenge() {
            if (currentChallengeIdx < 3) {
                loadGameChallenge(currentChallengeIdx + 1);
            } else {
                // Completed all challenges
                const feedbackBox = document.getElementById('game-feedback-box');
                feedbackBox.className = "p-4 rounded-xl bg-indigo-100 border border-indigo-200 text-xs text-indigo-900 flex flex-col gap-2";
                feedbackBox.innerHTML = `
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-crown text-amber-500 text-lg"></i>
                        <h4 class="font-extrabold text-indigo-950">Syabas! Anda Juara Pengawal Hormon!</h4>
                    </div>
                    <p class="text-[11px]">Anda berjaya menamatkan semua cabaran fasa kitaran haid secara interaktif di Cycle-Sync. Teruskan prestasi cemerlang ini dalam peperiksaan Biologi anda!</p>
                `;
                document.getElementById('game-next-btn').classList.add('hidden');
            }
        }

        function resetGameSliders() {
            document.getElementById('game-slider-fsh').value = 0;
            document.getElementById('game-slider-lh').value = 0;
            document.getElementById('game-slider-estrogen').value = 0;
            document.getElementById('game-slider-progesterone').value = 0;
            updateGameSlidersLive();
        }

        function showGameHint() {
            const challenge = gameChallenges[currentChallengeIdx];
            const box = document.getElementById('game-feedback-box');
            box.className = "p-3.5 rounded-xl bg-amber-50 border border-amber-200 text-xs flex items-start gap-3 text-amber-900";
            box.classList.remove('hidden');
            document.getElementById('game-feedback-icon').className = "fa-solid fa-lightbulb text-amber-600 text-lg";
            document.getElementById('game-feedback-title').innerText = "Petunjuk Guru Pakar:";
            document.getElementById('game-feedback-msg').innerText = challenge.hint;
        }

        // Flashcards Logic (Page 5)
        function loadFlashcard(index) {
            fcIndex = index;
            const box = document.getElementById('flashcard-box');
            box.classList.remove('flipped');
            
            setTimeout(() => {
                const data = flashcardsData[fcIndex];
                document.getElementById('fc-category').innerText = data.category;
                document.getElementById('fc-question').innerText = data.question;
                document.getElementById('fc-answer').innerText = data.answer;
                document.getElementById('fc-index').innerText = `KAD ${fcIndex + 1} / ${flashcardsData.length}`;
            }, 150);

            exploredFlashcards.add(fcIndex);
            document.getElementById('flashcard-score').innerText = `${exploredFlashcards.size} / ${flashcardsData.length} Teroka`;
        }

        function toggleFlipFlashcard() {
            const box = document.getElementById('flashcard-box');
            box.classList.toggle('flipped');
        }

        function nextFlashcard() {
            let nextIndex = fcIndex + 1;
            if (nextIndex >= flashcardsData.length) nextIndex = 0;
            loadFlashcard(nextIndex);
        }

        function prevFlashcard() {
            let prevIndex = fcIndex - 1;
            if (prevIndex < 0) prevIndex = flashcardsData.length - 1;
            loadFlashcard(prevIndex);
        }

        // Fungsi kawalan apabila slider digerakkan
        function handleSliderChange(val) {
            currentDay = parseInt(val);
            updateSimulationVisuals();
        }
    </script>
</body>
</html>
