# Webpribadi
Website
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jasa Desain Grafis & PPOB Online 24 Jam</title>
    <!-- Google Fonts & Font Awesome Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --bg-main: #090d16;
            --card-bg: rgba(21, 28, 44, 0.65);
            --card-border: rgba(255, 255, 255, 0.08);
            --accent-purple: #8b5cf6;
            --accent-blue: #38bdf8;
            --accent-green: #10b981;
            --text-title: #f8fafc;
            --text-body: #94a3b8;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', sans-serif;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-title);
            line-height: 1.6;
            padding-bottom: 100px;
            background-image: 
                radial-gradient(circle at 15% 15%, rgba(139, 92, 246, 0.12) 0%, transparent 40%),
                radial-gradient(circle at 85% 85%, rgba(16, 185, 129, 0.1) 0%, transparent 40%);
            background-attachment: fixed;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 2rem 1.25rem;
        }

        /* HERO HEADER */
        header {
            text-align: center;
            margin-bottom: 3rem;
        }

        .live-status {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(16, 185, 129, 0.1);
            border: 1px solid rgba(16, 185, 129, 0.3);
            color: var(--accent-green);
            padding: 6px 16px;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 700;
            margin-bottom: 1.25rem;
        }

        .pulse-dot {
            width: 8px;
            height: 8px;
            background-color: var(--accent-green);
            border-radius: 50%;
            box-shadow: 0 0 10px var(--accent-green);
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.4; transform: scale(1.2); }
            100% { opacity: 1; transform: scale(1); }
        }

        header h1 {
            font-size: 2.5rem;
            font-weight: 800;
            line-height: 1.25;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, #ffffff 30%, #a5f3fc 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        header p {
            color: var(--text-body);
            font-size: 1.05rem;
            max-width: 620px;
            margin: 0 auto;
        }

        /* BENTO GRID LAYOUT */
        .bento-grid {
            display: grid;
            grid-template-columns: repeat(12, 1fr);
            gap: 1.25rem;
            margin-bottom: 2.5rem;
        }

        .bento-card {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            backdrop-filter: blur(16px);
            border-radius: 24px;
            padding: 1.75rem;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .bento-card:hover {
            border-color: rgba(255, 255, 255, 0.2);
            transform: translateY(-4px);
        }

        /* BENTO SPAN SIZES */
        .col-8 { grid-column: span 7; }
        .col-4 { grid-column: span 5; }
        .col-12 { grid-column: span 12; }
        .col-6 { grid-column: span 6; }

        @media (max-width: 900px) {
            .col-8, .col-4, .col-6 { grid-column: span 12; }
            header h1 { font-size: 1.8rem; }
        }

        /* CARD HEADERS */
        .card-header {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 1.5rem;
        }

        .icon-badge {
            width: 44px;
            height: 44px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }

        .purple-glow { background: rgba(139, 92, 246, 0.15); color: #a78bfa; border: 1px solid rgba(139, 92, 246, 0.3); }
        .green-glow { background: rgba(16, 185, 129, 0.15); color: #6ee7b7; border: 1px solid rgba(16, 185, 129, 0.3); }
        .blue-glow { background: rgba(56, 189, 248, 0.15); color: #7dd3fc; border: 1px solid rgba(56, 189, 248, 0.3); }

        .card-title h2 { font-size: 1.2rem; font-weight: 700; }
        .card-title p { font-size: 0.8rem; color: var(--text-body); }

        /* TAG CHIPS (DESAIN GRAFIS) */
        .chips-container {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .chip {
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid var(--card-border);
            padding: 8px 14px;
            border-radius: 12px;
            font-size: 0.875rem;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 8px;
            color: #cbd5e1;
            transition: background 0.2s;
        }

        .chip i { color: #a78bfa; font-size: 0.8rem; }
        .chip:hover { background: rgba(139, 92, 246, 0.15); color: #fff; }

        /* PPOB LIST STYLING */
        .ppob-list {
            display: flex;
            flex-direction: column;
            gap: 0.9rem;
        }

        .ppob-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid var(--card-border);
            padding: 10px 14px;
            border-radius: 12px;
        }

        .ppob-item-left {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.9rem;
            font-weight: 600;
        }

        .ppob-item-left i { color: var(--accent-green); }

        .operators-pill {
            display: flex;
            gap: 4px;
            font-size: 0.7rem;
            font-weight: 700;
        }

        .op { background: rgba(255, 255, 255, 0.08); padding: 2px 6px; border-radius: 4px; }

        /* STATS & HIGHLIGHT BENTO */
        .feature-mini-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1rem;
            text-align: center;
        }

        @media (max-width: 600px) {
            .feature-mini-grid { grid-template-columns: 1fr; }
        }

        .mini-stat-card {
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid var(--card-border);
            padding: 1.25rem 1rem;
            border-radius: 16px;
        }

        .mini-stat-card i { font-size: 1.5rem; color: var(--accent-blue); margin-bottom: 0.5rem; }
        .mini-stat-card h4 { font-size: 0.95rem; font-weight: 700; margin-bottom: 2px; }
        .mini-stat-card p { font-size: 0.75rem; color: var(--text-body); }

        /* PAYMENT GRID */
        .payment-flex {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            align-items: center;
            margin-top: 0.5rem;
        }

        .pay-tag {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--card-border);
            padding: 6px 14px;
            border-radius: 8px;
            font-size: 0.8rem;
            font-weight: 700;
            color: #e2e8f0;
        }

        .pay-qris {
            background: linear-gradient(135deg, rgba(56, 189, 248, 0.2), rgba(16, 185, 129, 0.2));
            border: 1px solid rgba(56, 189, 248, 0.4);
            color: #7dd3fc;
        }

        /* FLOATING BOTTOM CTA BAR */
        .floating-cta-bar {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            width: calc(100% - 2.5rem);
            max-width: 600px;
            background: rgba(15, 23, 42, 0.85);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.15);
            padding: 10px 14px;
            border-radius: 50px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6);
            z-index: 999;
        }

        .cta-text {
            padding-left: 10px;
        }

        .cta-text span {
            display: block;
            font-size: 0.75rem;
            color: var(--text-body);
        }

        .cta-text strong {
            font-size: 0.95rem;
            color: #fff;
        }

        .btn-order-now {
            background: linear-gradient(135deg, #25d366 0%, #10b981 100%);
            color: #ffffff;
            padding: 10px 22px;
            border-radius: 40px;
            text-decoration: none;
            font-weight: 800;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 4px 15px rgba(37, 211, 102, 0.3);
            transition: transform 0.2s;
        }

        .btn-order-now:hover {
            transform: scale(1.03);
        }

        footer {
            text-align: center;
            font-size: 0.8rem;
            color: var(--text-body);
            margin-top: 2rem;
        }
    </style>
</head>
<body>

    <div class="container">
        
        <!-- HEADER -->
        <header>
            <div class="live-status">
                <div class="pulse-dot"></div> ONLINE 24 JAM
            </div>
            <h1>Jasa Desain Grafis &<br>Layanan PPOB Terlengkap</h1>
            <p>Satu platform cepat untuk cetak desain kustom bisnis Anda sekaligus transaksi tagihan harian tanpa antre.</p>
        </header>

        <!-- BENTO GRID -->
        <div class="bento-grid">

            <!-- BENTO 1: DESAIN GRAFIS (SPAN 7) -->
            <div class="bento-card col-8">
                <div class="card-header">
                    <div class="icon-badge purple-glow">
                        <i class="fa-solid fa-wand-magic-sparkles"></i>
                    </div>
                    <div class="card-title">
                        <h2>Desain Grafis & Percetakan</h2>
                        <p>Layanan kustom sesuai kebutuhan Anda</p>
                    </div>
                </div>

                <div class="chips-container">
                    <div class="chip"><i class="fa-solid fa-check"></i> Jadwal Pelajaran Sekolah</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Jadwal Baju</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> CV & Resume Kerja</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Biodata</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Label Nama Buku</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Baner Usaha</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Price List Menu</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Katalog Produk</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Undangan Acara</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Tabel Perkalian</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Kalender Custom</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Halaman Web</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Script Program</div>
                    <div class="chip"><i class="fa-solid fa-check"></i> Watermark Logo</div>
                </div>
            </div>

            <!-- BENTO 2: PPOB ONLINE (SPAN 5) -->
            <div class="bento-card col-4">
                <div class="card-header">
                    <div class="icon-badge green-glow">
                        <i class="fa-solid fa-bolt"></i>
                    </div>
                    <div class="card-title">
                        <h2>Layanan PPOB 24 Jam</h2>
                        <p>Proses otomatis & serba cepat</p>
                    </div>
                </div>

                <div class="ppob-list">
                    <div class="ppob-item">
                        <div class="ppob-item-left">
                            <i class="fa-solid fa-mobile-screen"></i> Pulsa Reguler
                        </div>
                        <div class="operators-pill">
                            <span class="op">T-Sel</span>
                            <span class="op">ISAT</span>
                            <span class="op">XL</span>
                        </div>
                    </div>

                    <div class="ppob-item">
                        <div class="ppob-item-left">
                            <i class="fa-solid fa-wifi"></i> Kuota Internet
                        </div>
                        <span style="font-size: 0.75rem; color: var(--accent-green); font-weight: 700;">All Op</span>
                    </div>

                    <div class="ppob-item">
                        <div class="ppob-item-left">
                            <i class="fa-solid fa-lightbulb"></i> PLN (Listrik Pintar)
                        </div>
                        <span style="font-size: 0.75rem; color: #a78bfa; font-weight: 700;">Token/Tagihan</span>
                    </div>

                    <div class="ppob-item">
                        <div class="ppob-item-left">
                            <i class="fa-solid fa-file-invoice-dollar"></i> Tagihan Bulanan
                        </div>
                    </div>

                    <div class="ppob-item">
                        <div class="ppob-item-left">
                            <i class="fa-solid fa-heart-pulse"></i> BPJS Kesehatan
                        </div>
                    </div>

                    <div class="ppob-item">
                        <div class="ppob-item-left">
                            <i class="fa-solid fa-droplet"></i> PDAM Air
                        </div>
                    </div>
                </div>
            </div>

            <!-- BENTO 3: MENGAPA KAMI (SPAN 12) -->
            <div class="bento-card col-12">
                <div class="feature-mini-grid">
                    <div class="mini-stat-card">
                        <i class="fa-solid fa-clock-rotate-left"></i>
                        <h4>Proses Kilat</h4>
                        <p>Pekerjaan diproses dengan cepat & responsif</p>
                    </div>
                    <div class="mini-stat-card">
                        <i class="fa-solid fa-shield-check" style="color: var(--accent-green);"></i>
                        <h4>100% Terpercaya</h4>
                        <p>Amanah, transparan, dan bergaransi</p>
                    </div>
                    <div class="mini-stat-card">
                        <i class="fa-solid fa-tags" style="color: var(--accent-purple);"></i>
                        <h4>Harga Bersahabat</h4>
                        <p>Kualitas terbaik dengan harga terjangkau</p>
                    </div>
                </div>
            </div>

            <!-- BENTO 4: METODE PEMBAYARAN (SPAN 12) -->
            <div class="bento-card col-12">
                <div class="card-header" style="margin-bottom: 0.75rem;">
                    <div class="icon-badge blue-glow">
                        <i class="fa-solid fa-credit-card"></i>
                    </div>
                    <div class="card-title">
                        <h2>Metode Pembayaran</h2>
                        <p>Menerima Bank, E-Wallet, dan Scan QRIS</p>
                    </div>
                </div>

                <div class="payment-flex">
                    <span class="pay-tag">BCA</span>
                    <span class="pay-tag">Mandiri</span>
                    <span class="pay-tag">BNI</span>
                    <span class="pay-tag">DANA</span>
                    <span class="pay-tag">OVO</span>
                    <span class="pay-tag">GoPay</span>
                    <span class="pay-tag pay-qris"><i class="fa-solid fa-qrcode"></i> QRIS ALL PAYMENT</span>
                </div>
            </div>

        </div>

        <footer>
            <p>&copy; 2026 Jasa Desain Grafis & PPOB. All rights reserved.</p>
        </footer>

    </div>

    <!-- FLOATING BAR WHATSAPP (Sangat nyaman di layar HP) -->
    <div class="floating-cta-bar">
        <div class="cta-text">
            <span>Butuh bantuan / Order?</span>
            <strong>085705440403</strong>
        </div>
        <a href="https://wa.me/6285705440403?text=Halo,%20saya%20ingin%20order%20/tanya%20layanan" target="_blank" class="btn-order-now">
            <i class="fa-brands fa-whatsapp" style="font-size: 1.1rem;"></i> Chat WA
        </a>
    </div>

</body>
</html>
