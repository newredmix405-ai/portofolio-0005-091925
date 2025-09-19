<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Portofolio - Pondok Pesantren Tahfidz Dhiyaul Qur'an</title>
  <meta name="description" content="Profil singkat Pondok Pesantren Tahfidz Dhiyaul Qur'an: visi, program, galeri, dan kontak." />
  <style>
    /* Reset sederhana */
    *{box-sizing:border-box;margin:0;padding:0}
    body{font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;line-height:1.6;color:#1f2937;background:#f8fafc}
    a{text-decoration:none;color:inherit}
    .container{max-width:1100px;margin:0 auto;padding:24px}

    header{background:#0f172a;color:#fff;padding:20px 0;border-radius:10px}
    .nav{display:flex;justify-content:space-between;align-items:center}
    .brand{font-weight:700;letter-spacing:0.3px}
    nav ul{display:flex;gap:14px;list-style:none}
    nav a{padding:8px 12px;border-radius:8px;transition:background .18s}
    nav a:hover{background:rgba(255,255,255,0.06)}

    .hero{display:grid;grid-template-columns:1fr;gap:18px;align-items:center;padding:32px 0}
    .hero .text h1{font-size:28px;margin-bottom:8px}
    .hero .text p{color:#94a3b8}
    .cta{margin-top:12px;display:flex;gap:10px}
    .btn{background:#06b6d4;color:#06202a;padding:10px 14px;border-radius:8px;font-weight:600}
    .btn.secondary{background:transparent;color:#06b6d4;border:1px solid rgba(6,182,212,.12)}

    section.card{background:#fff;padding:18px;border-radius:10px;margin-top:18px;box-shadow:0 6px 18px rgba(15,23,42,0.05)}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px}

    .program .item{padding:12px;border-radius:8px;border:1px dashed #e6eef4;background:#fbfeff}
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
    .gallery img{width:100%;height:150px;object-fit:cover;border-radius:8px}

    footer{margin-top:20px;padding:18px;text-align:center;color:#64748b}

    /* responsive */
    @media (min-width:720px){
      .hero{grid-template-columns:1fr 420px}
      .hero .text h1{font-size:36px}
    }

    /* form */
    form input, form textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef4;background:#fbfeff}
    form label{display:block;margin-bottom:6px;font-weight:600;color:#0f172a}
    .muted{color:#64748b;font-size:14px}
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <div class="brand">Pondok Tahfidz <strong>Dhiyaul Qur'an</strong></div>
      <nav>
        <ul>
          <li><a href="#about">Tentang</a></li>
          <li><a href="#programs">Program</a></li>
          <li><a href="#gallery">Galeri</a></li>
          <li><a href="#contact">Kontak</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <div class="text">
        <h1>Pondok Pesantren Tahfidz Dhiyaul Qur'an</h1>
        <p class="muted">Mendidik generasi penghafal Al-Qur'an dengan metode kasih sayang, disiplin, dan pembelajaran yang aplikatif.</p>
        <div class="cta">
          <a class="btn" href="#programs">Lihat Program</a>
          <a class="btn secondary" href="#contact">Hubungi Kami</a>
        </div>

        <section id="about" class="card" style="margin-top:18px">
          <h3>Tentang Kami</h3>
          <p class="muted" style="margin-top:8px">Pondok Pesantren Tahfidz Dhiyaul Qur'an berdiri dengan tujuan membimbing santri dalam menghafal, memahami, dan mengamalkan Al-Qur'an. Kami menerima santri dari berbagai usia dan menyediakan pengajaran yang ramah keluarga, lingkungan asrama yang kondusif, serta pembinaan akhlak.</p>
          <ul style="margin-top:10px;color:#0f172a">
            <li><strong>Visi:</strong> Melahirkan penghafal Al-Qur'an yang berakhlak mulia.</li>
            <li><strong>Misi:</strong> Pembelajaran tahfidz terpadu, pendidikan agama, dan pengembangan ketrampilan dasar.</li>
          </ul>
        </section>
      </div>

      <aside class="card">
        <h3>Informasi Singkat</h3>
        <p class="muted">Lokasi: Desa Sukamaju — Kabupaten Contoh<br>Kontak: +62 812-3456-7890<br>Kuota Santri: 60 orang (penerimaan tiap tahun)</p>

        <div style="margin-top:12px">
          <h4>Jam Kegiatan</h4>
          <p class="muted">Pagi: 05.00 — 11.30<br>Sore: 15.00 — 20.00</p>
        </div>
      </aside>
    </section>

    <section id="programs" class="card program">
      <h3>Program Kami</h3>
      <div class="grid" style="margin-top:12px">
        <div class="item">
          <h4>Program Tahfidz Intensif</h4>
          <p class="muted">Pengajaran hafalan Al-Qur'an dengan target harian & metode pengulangan terstruktur.</p>
        </div>
        <div class="item">
          <h4>Pendidikan Diniyah</h4>
          <p class="muted">Kajian fiqih, akidah, akhlak dan tajwid untuk pengetahuan agama yang kuat.</p>
        </div>
        <div class="item">
          <h4>Pengembangan Keterampilan</h4>
          <p class="muted">Kegiatan ekstrakurikuler: olahraga, berkebun, dan keterampilan sosial.</p>
        </div>
      </div>
    </section>

    <section id="gallery" class="card">
      <h3>Galeri</h3>
      <div class="gallery" style="margin-top:12px">
        <!-- Ganti src dengan gambar nyata ketika tersedia -->
        <img src="https://via.placeholder.com/400x300?text=Asrama" alt="Asrama santri">
        <img src="https://via.placeholder.com/400x300?text=Kegiatan+Belajar" alt="Kegiatan belajar">
        <img src="https://via.placeholder.com/400x300?text=Acara+Pengajian" alt="Acara pengajian">
      </div>
    </section>

    <section id="contact" class="card">
      <h3>Kontak & Pendaftaran</h3>
      <p class="muted" style="margin-top:8px">Isi formulir di bawah untuk pertanyaan atau pendaftaran. Kami akan menghubungi Anda melalui nomor/WA yang dicantumkan.</p>
      <form id="contactForm" style="margin-top:12px">
        <label for="name">Nama</label>
        <input id="name" name="name" placeholder="Nama lengkap" required>

        <label for="phone" style="margin-top:8px">Nomor HP / WhatsApp</label>
        <input id="phone" name="phone" placeholder="08xx..." required>

        <label for="message" style="margin-top:8px">Pesan / Pertanyaan</label>
        <textarea id="message" name="message" rows="4" placeholder="Tulis pertanyaan atau pesan singkat" required></textarea>

        <div style="margin-top:10px;display:flex;gap:8px">
          <button type="submit" class="btn">Kirim</button>
          <button type="button" class="btn secondary" onclick="resetForm()">Reset</button>
        </div>
        <p id="formResult" style="margin-top:10px;color:#0f172a;font-weight:600;display:none"></p>
      </form>
    </section>

    <footer>
      <p>&copy; <span id="year"></span> Pondok Pesantren Tahfidz Dhiyaul Qur'an — Semua hak cipta.</p>
    </footer>
  </main>

  <script>
    // Tanggal footer
    document.getElementById('year').textContent = new Date().getFullYear();

    // Form sederhana (tidak ada backend) — tunjukkan pesan sukses, dan saran: simpan datanya manual
    const form = document.getElementById('contactForm');
    const result = document.getElementById('formResult');
    form.addEventListener('submit', function(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const phone = document.getElementById('phone').value.trim();
      const message = document.getElementById('message').value.trim();
      // tampilkan ringkasan — pengguna bisa copy paste ke WA/Email
      result.style.display = 'block';
      result.textContent = `Terima kasih, ${name}. Silakan salin pesan ini untuk dikirim ke WA pengurus: Nama: ${name} | HP: ${phone} | Pesan: ${message}`;
      form.reset();
    });
    function resetForm(){
      form.reset();
      result.style.display='none';
    }
  </script>
</body>
</html>
