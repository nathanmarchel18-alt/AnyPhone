# AnyPhone
anything about phone, specifications, types, durability, advantages and disadvantages 
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spesifikasi & Ulasan HP - TechReview</title>
    <style>
        :root {
            --bg-color: #f4f6f9;
            --card-bg: #ffffff;
            --primary: #2563eb;
            --text-color: #1e293b;
            --text-muted: #64748b;
            --success: #16a34a;
            --danger: #dc2626;
            --border: #e2e8f0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
        }

        header h1 {
            font-size: 2.2rem;
            color: var(--primary);
        }

        header p {
            color: var(--text-muted);
        }

        .card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 24px;
            margin-bottom: 24px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }

        .hero-section {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            align-items: center;
        }

        .phone-img {
            flex: 1;
            min-width: 250px;
            text-align: center;
        }

        .phone-img img {
            max-width: 100%;
            height: auto;
            border-radius: 8px;
        }

        .phone-details {
            flex: 2;
            min-width: 280px;
        }

        .badge {
            display: inline-block;
            background: #dbeafe;
            color: var(--primary);
            padding: 4px 12px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.85rem;
            margin-bottom: 10px;
        }

        h2 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            border-bottom: 2px solid var(--border);
            padding-bottom: 8px;
        }

        /* Table Specs */
        .spec-table {
            width: 100%;
            border-collapse: collapse;
        }

        .spec-table tr {
            border-bottom: 1px solid var(--border);
        }

        .spec-table tr:last-child {
            border-bottom: none;
        }

        .spec-table td {
            padding: 10px 5px;
        }

        .spec-table td:first-child {
            font-weight: 600;
            width: 35%;
            color: var(--text-muted);
        }

        /* Pros & Cons Grid */
        .pros-cons-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .pros, .cons {
            padding: 16px;
            border-radius: 8px;
        }

        .pros {
            background-color: #f0fdf4;
            border: 1px solid #bbf7d0;
        }

        .cons {
            background-color: #fef2f2;
            border: 1px solid #fecaca;
        }

        .pros h3 {
            color: var(--success);
            margin-bottom: 10px;
        }

        .cons h3 {
            color: var(--danger);
            margin-bottom: 10px;
        }

        ul {
            list-style-type: none;
        }

        ul li {
            position: relative;
            padding-left: 20px;
            margin-bottom: 8px;
        }

        .pros ul li::before {
            content: "✓";
            position: absolute;
            left: 0;
            color: var(--success);
            font-weight: bold;
        }

        .cons ul li::before {
            content: "✕";
            position: absolute;
            left: 0;
            color: var(--danger);
            font-weight: bold;
        }

        /* Durable Section */
        .durability-box {
            display: flex;
            gap: 15px;
            align-items: center;
            background: #f8fafc;
            padding: 15px;
            border-radius: 8px;
            border-left: 4px solid var(--primary);
            margin-top: 10px;
        }

        footer {
            text-align: center;
            color: var(--text-muted);
            margin-top: 40px;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>TechReview Indonesia</h1>
            <p>Ulasan & Spesifikasi Gadget Terlengkap</p>
        </header>

        <div class="card">
            <div class="hero-section">
                <div class="phone-img">
                    <img src="https://via.placeholder.com/300x400?text=Smartphone+X" alt="Smartphone X Pro">
                </div>
                <div class="phone-details">
                    <span class="badge">Flagship 2026</span>
                    <h1 style="font-size: 2rem; margin-bottom: 10px;">Smartphone X Pro 5G</h1>
                    <p style="color: var(--text-muted); margin-bottom: 15px;">
                        HP serba bisa dengan performa kencang, kamera kelas profesional, dan material bodi super tangguh.
                    </p>
                    <h3 style="color: var(--primary);">Rp 12.999.000</h3>
                </div>
            </div>
        </div>

        <div class="card">
            <h2>Spesifikasi Lengkap</h2>
            <table class="spec-table">
                <tr>
                    <td>Layar</td>
                    <td>6.7" AMOLED, 120Hz, HDR10+, 2000 nits peak brightness</td>
                </tr>
                <tr>
                    <td>Chipset</td>
                    <td>Snapdragon 8 Gen 3 (4 nm)</td>
                </tr>
                <tr>
                    <td>RAM & Penyimpanan</td>
                    <td>12GB RAM / 256GB, 512GB (UFS 4.0)</td>
                </tr>
                <tr>
                    <td>Kamera Belakang</td>
                    <td>50 MP (Main, OIS) + 50 MP (Ultrawide) + 64 MP (Telephoto 3x)</td>
                </tr>
                <tr>
                    <td>Kamera Depan</td>
                    <td>32 MP (Wide, 4K Video)</td>
                </tr>
                <tr>
                    <td>Baterai & Charging</td>
                    <td>5.000 mAh, Fast Charging 80W (0-100% dalam 35 menit)</td>
                </tr>
                <tr>
                    <td>Sistem Operasi</td>
                    <td>Android 14 (Jaminan update 4 tahun)</td>
                </tr>
                <tr>
                    <td>Konektivitas</td>
                    <td>5G, Wi-Fi 7, Bluetooth 5.4, NFC, USB Type-C 3.2</td>
                </tr>
            </table>
        </div>

        <div class="card">
            <h2>Ketahanan & Material (Durability)</h2>
            <p>Perangkat ini dirancang khusus untuk menghadapi penggunaan harian yang berat serta kondisi lingkungan ekstrem.</p>
            
            <div class="durability-box" style="margin-top: 15px;">
                <div>
                    <strong>Sertifikasi IP68:</strong> Tahan air hingga kedalaman 1.5 meter selama 30 menit serta kedap debu secara total.
                </div>
            </div>
            <div class="durability-box">
                <div>
                    <strong>Pelindung Layar:</strong> Menggunakan Gorilla Glass Victus 2 yang lebih tahan goresan dan jatuh dari ketinggian hingga 2 meter.
                </div>
            </div>
            <div class="durability-box">
                <div>
                    <strong>Rangka Bodi:</strong> Menggunakan material *Armor Aluminum* yang memberikan ketahanan ekstra dari lekukan dan benturan keras.
                </div>
            </div>
        </div>

        <div class="card">
            <h2>Kelebihan & Kekurangan</h2>
            <div class="pros-cons-grid">
                <div class="pros">
                    <h3>Kelebihan</h3>
                    <ul>
                        <li>Performa chipset sangat kencang untuk game berat.</li>
                        <li>Layar sangat cerah dan nyaman digunakan di bawah sinar matahari.</li>
                        <li>Material bodi kokoh dan sudah sertifikasi IP68.</li>
                        <li>Pengisian daya baterai super cepat (80W).</li>
                        <li>Hasil jepretan kamera sangat tajam dengan OIS stabil.</li>
                    </ul>
                </div>

                <div class="cons">
                    <h3>Kekurangan</h3>
                    <ul>
                        <li>Tidak memiliki slot MicroSD tambahan.</li>
                        <li>Tidak menyertakan adaptor charger dalam kotak penjualan.</li>
                        <li>Suhu bodi terasa agak hangat saat dipakai merekam video 4K lama.</li>
                        <li>Absennya lubang audio jack 3.5mm.</li>
                    </ul>
                </div>
            </div>
        </div>

        <footer>
            <p>&copy; 2026 TechReview. Hak Cipta Dilindungi.</p>
        </footer>
    </div>

</body>
</html>
