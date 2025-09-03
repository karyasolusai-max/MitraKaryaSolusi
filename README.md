<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PT Mitra Karya Solusi</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #333;
    }
    header {
      background: #004080;
      color: white;
      padding: 10px 20px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    .hero {
      position: relative;
      text-align: center;
      color: white;
    }
    .hero img {
      width: 100%;
      height: 400px;
      object-fit: cover;
    }
    .hero-text {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: rgba(0,0,0,0.5);
      padding: 20px;
      border-radius: 10px;
    }
    .container {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }
    h2 {
      color: #004080;
    }
    .services, .jobs, .contact {
      margin-bottom: 40px;
    }
    ul {
      padding-left: 20px;
    }
    .whatsapp-btn {
      display: inline-block;
      background-color: #25d366;
      color: white;
      padding: 12px 20px;
      border-radius: 30px;
      text-decoration: none;
      font-weight: bold;
      box-shadow: 0 4px 6px rgba(0,0,0,0.2);
      transition: background 0.3s;
    }
    .whatsapp-btn:hover {
      background-color: #1ebe5b;
    }
    footer {
      background: #004080;
      color: white;
      text-align: center;
      padding: 15px 10px;
    }
    @media (max-width: 768px) {
      header {
        flex-direction: column;
      }
      nav {
        margin-top: 10px;
      }
      .hero img {
        height: 250px;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <nav>
      <a href="#profil">Profil</a>
      <a href="#layanan">Layanan</a>
      <a href="#karir">Karir</a>
      <a href="#kontak">Kontak</a>
    </nav>
  </header>

  <!-- Hero Banner -->
  <section class="hero">
    <img src="banner.jpg" alt="Banner PT Mitra Karya Solusi">
    <div class="hero-text">
      <h1>Selamat Datang</h1>
      <p>PT MITRA KARYA SOLUSI - Mitra kerja andalan Anda</p>
    </div>
  </section>

  <!-- Profil -->
  <section id="profil" class="container">
    <h2>Profil Perusahaan</h2>
    <p>Didirikan pada tahun 2010, PT MITRA KARYA SOLUSI telah melayani berbagai sektor bisnis mulai dari industri, perdagangan hingga jasa. Kami mengutamakan kualitas pelayanan dan kepuasan klien sebagai prioritas utama.</p>
  </section>

  <!-- Layanan -->
  <section id="layanan" class="container services">
    <h2>Layanan Kami</h2>
    <ul>
      <li>Konsultasi Manajemen dan Bisnis</li>
      <li>Pelatihan SDM dan Pengembangan Organisasi</li>
      <li>Outsourcing Administrasi dan HR</li>
      <li>Solusi IT dan Digitalisasi Bisnis</li>
    </ul>
  </section>

  <!-- Karir -->
  <section id="karir" class="container jobs">
    <h2>Lowongan Kerja</h2>
    <h3>Admin Staff</h3>
    <p><strong>Lokasi:</strong> Jakarta Pusat</p>
    <p>Posisi ini membutuhkan individu yang teliti, terorganisir, dan mampu menjalankan tugas administrasi dengan baik.</p>
    <p>Kirimkan CV dan surat lamaran Anda ke <strong>recruitment@mitrakaryasolusi.co.id</strong> dengan subjek: <em>Lamaran Admin Staff - [Nama Anda]</em>.</p>
    <p><strong>Batas akhir pendaftaran:</strong> 30 September 2025</p>
  </section>

  <!-- Kontak -->
  <section id="kontak" class="container contact">
    <h2>Kontak Kami</h2>
    <p><strong>Alamat:</strong> Jl. Jendral Sudirman No. 25, RT 004/RW 002, Kel. Karet Tengsin, Kec. Tanah Abang, Jakarta Pusat, DKI Jakarta 10220</p>
    <p><strong>Telepon:</strong> +62 812-4187-4804</p>
    <p><strong>Email:</strong> karyamitrasolusi@officerecruitmen.co.id</p>

    <!-- Tombol WhatsApp -->
    <p>
      <a class="whatsapp-btn" href="https://wa.me/6281241874804?text=Halo%20PT%20Mitra%20Karya%20Solusi,%20saya%20ingin%20bertanya%20lebih%20lanjut." target="_blank">
        💬 Chat via WhatsApp
      </a>
    </p>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 PT Mitra Karya Solusi. All rights reserved.</p>
  </footer>

</body>
</html>
