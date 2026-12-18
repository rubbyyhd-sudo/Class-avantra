<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AVANTRA - Kelas TKJ</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  background: #080808;
  color: white;
  font-family: Arial, sans-serif;
}

/* HEADER */
header {
  position: fixed;
  top: 0;
  width: 100%;
  height: 65px;
  background: rgba(0,0,0,0.95);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  z-index: 1000;
  border-bottom: 1px solid #333;
}

.logo {
  font-size: 23px;
  font-weight: bold;
  letter-spacing: 4px;
}

/* MENU */
.menu-btn {
  background: none;
  color: white;
  border: 1px solid #555;
  border-radius: 50%;
  width: 42px;
  height: 42px;
  font-size: 25px;
  cursor: pointer;
}

nav {
  display: none;
  position: absolute;
  top: 65px;
  left: 10px;
  width: 220px;
  background: #171717;
  border: 1px solid #444;
  border-radius: 10px;
  overflow: hidden;
}

nav.active {
  display: block;
}

nav a {
  display: block;
  padding: 16px;
  color: white;
  text-decoration: none;
  border-bottom: 1px solid #333;
}

nav a:hover {
  background: #333;
}

/* BERANDA */
#beranda {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 90px 20px;
  background:
    linear-gradient(rgba(0,0,0,.65),rgba(0,0,0,.9)),
    radial-gradient(circle, #444, #080808 75%);
}

.hero h1 {
  font-size: clamp(45px, 12vw, 90px);
  letter-spacing: 10px;
  margin: 20px 0;
}

.hero p {
  color: #ccc;
  line-height: 2;
  letter-spacing: 2px;
}

/* SECTION */
section:not(#beranda) {
  padding: 100px 20px 70px;
  max-width: 1000px;
  margin: auto;
  min-height: 65vh;
}

h2 {
  font-size: 30px;
  margin: 15px 0 25px;
  letter-spacing: 3px;
}

.subtitle {
  color: #aaa;
  letter-spacing: 3px;
  font-size: 12px;
}

.card {
  background: #171717;
  border: 1px solid #383838;
  padding: 22px;
  border-radius: 12px;
  margin-bottom: 15px;
  transition: .3s;
}

.card:hover {
  transform: translateY(-5px);
  background: #222;
}

.card p {
  color: #aaa;
  margin-top: 8px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(180px,1fr));
  gap: 12px;
}

/* GALERI */
.gallery {
  width: 100%;
  min-height: 220px;
  background: #181818;
  border: 1px dashed #777;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: #aaa;
  padding: 20px;
}

/* KONTAK */
.social {
  color: white;
  text-decoration: none;
  display: block;
  padding: 12px 0;
  border-bottom: 1px solid #333;
}

/* ANIMASI */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: .7s;
}

.reveal.show {
  opacity: 1;
  transform: translateY(0);
}

footer {
  text-align: center;
  padding: 30px 15px;
  border-top: 1px solid #333;
  color: #888;
  line-height: 2;
  font-size: 12px;
}
</style>
</head>

<body>

<header>
  <div class="logo">TKJ</div>

  <button class="menu-btn" id="menuBtn"
  aria-label="Buka menu">⋮</button>

  <nav id="menu">
    <a href="#beranda">Beranda</a>
    <a href="#sekolah">Nama Sekolah</a>
    <a href="#struktur">Struktur Kelas</a>
    <a href="#galeri">Galeri</a>
    <a href="#kontak">Kontak</a>
  </nav>
</header>

<!-- BERANDA -->
<section id="beranda">
  <div class="hero">
    <p>WELCOME TO OUR CLASS</p>
    <h1>AVANTRA</h1>
    <p>KELAS TJKT • TEKNIK JARINGAN KOMPUTER DAN TELEKOMUNIKASI</p>
    <p>FRIENDSHIP • SOLIDARITY • MEMORIES</p>
  </div>
</section>

<!-- SEKOLAH -->
<section id="sekolah" class="reveal">
  <div class="subtitle">TENTANG KAMI</div>
  <h2>NAMA SEKOLAH</h2>

  <div class="card">
    <h3>SMK CITRA MANDIRI JAKARTA</h3>
    <p>(TJKT) Teknik Jaringan Komputer Dan Telekomunikasi</p>
    <br>
    <p>Selamat datang di website kelas kami.</p>
  </div>
</section>

<!-- STRUKTUR -->
<section id="struktur" class="reveal">
  <div class="subtitle">PENGURUS KELAS</div>
  <h2>STRUKTUR KELAS</h2>

  <div class="grid">

    <div class="card">
      <p>Wali Kelas</p>
      <h3>Pak Sauqy</h3>
    </div>

    <div class="card">
      <p>Ketua Kelas</p>
      <h3>Dikky</h3>
    </div>

    <div class="card">
      <p>Wakil Ketua Kelas</p>
      <h3>Anhari</h3>
    </div>

    <div class="card">
      <p>Sekretaris</p>
      <h3>Dillah</h3>
      <h3>Kania</h3>
    </div>

    <div class="card">
      <p>Bendahara</p>
      <h3>Layl</h3>
    </div>

    <div class="card">
      <p>Keamanan</p>
      <h3>Sofian</h3>
      <h3>Andika</h3>
    </div>

  </div>
</section>

<!-- GALERI -->
<section id="galeri" class="reveal">
  <div class="subtitle">MOMEN KEBERSAMAAN</div>
  <h2>GALERI KELAS</h2>

  <div class="gallery">
    Foto kelas akan ditampilkan di sini.
  </div>
</section>

<!-- KONTAK -->
<section id="kontak" class="reveal">
  <div class="subtitle">MEDIA SOSIAL</div>
  <h2>KONTAK</h2>

  <div class="card">
      <a class="social" href="#" >Dokumentasi: Link</a>
      
      <button onclick="window.location.href='https://drive.google.com/drive/folders/1RL_5KKJgdomKxxHFpYXIbkVqZA1QSuK-'">
            Dokumentasi Resmi
          </button>
      
    <a class="social" href="#" >Instagram: Link</a>
    
      <button onclick="window.location.href='https://www.instagram.com/_avantra_?jplx=MW8wM2I4ejQzeGJlMA=='">
        Intagram Resmi
      </button>
   
    <a class="social" href="#" >TikTok: Link</a>
    
    <button         onclick="window.location.href='https://www.tiktok.com/@_avantra_?_r=1&_t=ZS-9BrixeCPwUT'">
         Tik Tok Resmi
       </button>
       
    <a class="social" href="#" >NGL: Link</a>
    
    <button         onclick="window.location.href='https://ngl.link/avantra'">
           NGL Resmi
         </button>
  </div>
</section>

<footer>
  © 2026 KELAS TKJ<br>
  ALL MEMORIES, ONE FAMILY.
</footer>

<script>
// MENU TIGA TITIK
const menuBtn = document.getElementById("menuBtn");
const menu = document.getElementById("menu");

menuBtn.addEventListener("click", function() {
  menu.classList.toggle("active");

  if(menu.classList.contains("active")) {
    menuBtn.innerHTML = "×";
  } else {
    menuBtn.innerHTML = "⋮";
  }
});

// MENU OTOMATIS TUTUP
document.querySelectorAll("nav a").forEach(function(link) {
  link.addEventListener("click", function() {
    menu.classList.remove("active");
    menuBtn.innerHTML = "⋮";
  });
});

// ANIMASI SCROLL
const observer = new IntersectionObserver(function(entries) {
  entries.forEach(function(entry) {
    if(entry.isIntersecting) {
      entry.target.classList.add("show");
    }
  });
});

document.querySelectorAll(".reveal").forEach(function(element) {
  observer.observe(element);
});
</script>

</body>
</html>
