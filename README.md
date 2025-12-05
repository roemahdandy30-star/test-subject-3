<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>Dandy Darmawan Web Profile</title>
  <link rel="preconnect" href="https://fonts.gstatic.com">
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary-bg: #f7f8fa;
      --primary-text: #222;
      --card-bg: #fff;
      --accent: #2d83ea;
      --nav-bg: #fff;
      --link: #2d83ea;
    }
    [data-theme="dark"] {
      --primary-bg: #181824;
      --primary-text: #f6f6f6;
      --card-bg: #232233;
      --accent: #82aaff;
      --nav-bg: #232233;
      --link: #82aaff;
    }
    body {
      font-family: 'Roboto', Arial, sans-serif;
      background: var(--primary-bg);
      margin: 0;
      color: var(--primary-text);
      transition: background .3s, color .3s;
    }
    header {
      padding: 1.5rem;
      background: var(--nav-bg);
      box-shadow: 0 2px 12px rgba(0,0,0,0.04);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .nav {
      display: flex;
      gap: 1rem;
    }
    .nav a {
      color: var(--primary-text);
      text-decoration: none;
      font-weight: 700;
      padding: 0.3rem 0.7rem;
      border-radius: 6px;
      transition: background .2s;
    }
    .nav a.active, .nav a:hover {
      background: var(--accent);
      color: #fff;
    }
    .switch-mode {
      cursor: pointer;
      background: none;
      border: none;
      font-size: 1.1em;
      padding: 0.35em 0.8em;
      border-radius: 6px;
      color: var(--accent);
    }
    main {
      max-width: 600px;
      margin: 2rem auto;
      background: var(--card-bg);
      border-radius: 12px;
      box-shadow: 0 4px 32px rgba(44,48,80,0.08);
      padding: 2rem;
      min-height: 350px;
    }
    h1, h2 {
      color: var(--accent);
    }
    .social {
      display: flex;
      gap: 1rem;
      margin-top: 1rem;
    }
    .social a {
      color: var(--link);
      text-decoration: none;
      font-size: 1.45em;
    }
    .profile-pic {
      width: 90px; height: 90px;
      border-radius: 50%;
      border: 3px solid var(--accent);
      object-fit: cover;
      margin-bottom: 1rem;
      box-shadow: 0 2px 8px rgba(44,48,80,0.10);
    }
    ul {
      margin-top: 1em;
      padding-left: 1.3em;
    }
    @media (max-width:700px) {
      main { margin: 1rem; }
      header { flex-direction: column; align-items: stretch; }
      .nav { justify-content: center; }
    }
  </style>
</head>
<body>
  <header>
    <nav class="nav">
      <a href="#" data-page="about" class="active">About Me</a>
      <a href="#" data-page="portfolio">My Portfolio</a>
      <a href="#" data-page="resume">My Resume</a>
    </nav>
    <button class="switch-mode" aria-label="Toggle dark/light mode">🌙</button>
  </header>
  <main id="main-content">
    <!-- loaded by JS -->
  </main>
  <!-- SVGs for Socials (for fast load) -->
  <svg style="display:none">
    <symbol id="icon-instagram" viewBox="0 0 24 24"><path fill="currentColor" d="M7.75 2h8.5A5.75 5.75 0 0122 7.75v8.5A5.75 5.75 0 0116.25 22h-8.5A5.75 5.75 0 012 16.25v-8.5A5.75 5.75 0 017.75 2zm0 1.5A4.25 4.25 0 003.5 7.75v8.5A4.25 4.25 0 007.75 20.5h8.5A4.25 4.25 0 0020.5 16.25v-8.5A4.25 4.25 0 0016.25 3.5h-8.5zm4.25 3.1A5.4 5.4 0 1112 17.9a5.4 5.4 0 010-10.8zm0 1.5a3.9 3.9 0 100 7.8 3.9 3.9 0 000-7.8zm6.3-.85a.9.9 0 11-1.8 0 .9.9 0 011.8 0z"/></symbol>
    <symbol id="icon-linkedin" viewBox="0 0 24 24"><path fill="currentColor" d="M20.45 3H3.55A2.55 2.55 0 001 5.55v12.9A2.55 2.55 0 003.55 21h16.9A2.55 2.55 0 0023 18.45V5.55A2.55 2.55 0 0020.45 3zm-13.5 15H4V9h2.95v9zm-1.48-10.14a1.71 1.71 0 110-3.42 1.71 1.71 0 010 3.42zM19 18h-2.95v-4.29c0-1.02-.02-2.34-1.42-2.34s-1.64 1.11-1.64 2.26V18H9V9h2.83v1.23h.04c.39-.74 1.33-1.52 2.74-1.52 2.93 0 3.47 1.93 3.47 4.45V18z"/></symbol>
    <symbol id="icon-youtube" viewBox="0 0 24 24"><path fill="currentColor" d="M23.498 6.186a2.995 2.995 0 00-2.109-2.114C19.465 3.5 12 3.5 12 3.5s-7.465 0-9.389.572a2.995 2.995 0 00-2.109 2.114C0 8.109 0 12.001 0 12.001s0 3.893.502 5.815a2.993 2.993 0 002.109 2.114C4.535 20.501 12 20.501 12 20.501s7.465 0 9.389-.571a2.993 2.993 0 002.109-2.114C24 15.894 24 12.001 24 12.001s0-3.892-.502-5.815zM9.545 15.568V8.432l6.568 3.568-6.568 3.568z"/></symbol>
  </svg>
  <script>
    // Profile & Pages Data
    const PROFILE = {
      name: "Dandy Darmawan",
      avatar: "https://avatars.githubusercontent.com/u/3369400?v=4", // change to your own photo!
      about: `<strong>About Me</strong><br>
      Saya adalah mahasiswa Machung angkatan 25 prodi DKV.<br>
      Motif masuk DKV: agar saya dapat meningkatkan skill fotografi yang saya punya.<br>
      Saya juga belajar sedikit mengenai coding HTML untuk mengembangkan web desain.
      <div class="social">
        <a href="https://www.instagram.com/dandy15110/" target="_blank" title="Instagram"><svg width="1em" height="1em"><use href="#icon-instagram"/></svg></a>
        <a href="https://www.linkedin.com/in/dandy-darmawan-47a44b2ba" target="_blank" title="LinkedIn"><svg width="1em" height="1em"><use href="#icon-linkedin"/></svg></a>
        <a href="https://youtube.com/@malangantiques?si=_pLXGQyVBKehp3Ww" target="_blank" title="YouTube"><svg width="1em" height="1em"><use href="#icon-youtube"/></svg></a>
      </div>`,
      portfolio: `
        <strong>Mengapa DKV menjadi pilihan prodi?</strong>
        <ul>
          <li>DKV adalah prodi di mana kreativitas kita diuji dalam bidang kreatif untuk mewarnai dunia dengan desain grafis, web, dan lain sebagainya.</li>
          <li>Dengan masuk DKV, kita dapat menyalurkan ide-ide kreatif yang pastinya belum orang lain pikirkan sebelumnya.</li>
          <li>DKV menjadi prodi pilihan karena dapat mengasah kreativitas dan inovasi.</li>
        </ul>
        <strong>Motivasi memilih DKV:</strong>
        <ul>
          <li>Di DKV, mahasiswa merasa fleksibel saat diberikan tugas. Tenggat waktu biasanya 2 atau 3 minggu, lebih longgar untuk pengerjaannya.</li>
        </ul>
      `,
      resume: `
        <strong>Pendidikan</strong>
        <ul>
          <li>Mahasiswa Machung University, DKV angkatan 25</li>
        </ul>
        <strong>Skills</strong>
        <ul>
          <li>Fotografi</li>
          <li>Web Design (HTML, basic CSS/JS)</li>
          <li>Kreativitas Visual</li>
        </ul>
        <strong>Pencapaian</strong>
        <ul>
          <li>Pernah menjadi kontributor di kanal YouTube "Malang Antiques"</li>
        </ul>
      `
    };

    // Page Loader
    function loadPage(page) {
      let html = "";
      if (page === "about") {
        html = `
          <center>
            <img src="${PROFILE.avatar}" alt="Profile" class="profile-pic"/>
            <h1>${PROFILE.name}</h1>
          </center>
          <div style="margin-top: 1.5rem;">
            ${PROFILE.about}
          </div>
        `;
      }
      else if (page === "portfolio") {
        html = `
          <h2>My Portfolio</h2>
          <div style="margin-top:1.2rem;">${PROFILE.portfolio}</div>
        `;
      }
      else if (page === "resume") {
        html = `
          <h2>My Resume</h2>
          <div style="margin-top:1.2rem;">${PROFILE.resume}</div>
        `;
      }
      document.getElementById("main-content").innerHTML = html;
      document.querySelectorAll('.nav a').forEach(a => {
        a.classList.toggle('active', a.dataset.page === page);
      });
      window.scrollTo({top:0, behavior:'smooth'});
    }

    // Navigation
    document.querySelectorAll('.nav a').forEach(a => {
      a.addEventListener('click', e => {
        e.preventDefault();
        loadPage(a.dataset.page);
      });
    });

    // Initial Load
    loadPage("about");

    // Theme Switch
    const themeBtn = document.querySelector('.switch-mode');
    let theme = localStorage.getItem('theme') || 'light';
    function updateTheme(t) {
      document.body.setAttribute("data-theme", t);
      themeBtn.textContent = t === 'dark' ? '☀️' : '🌙';
      localStorage.setItem('theme', t);
    }
    themeBtn.addEventListener('click', () => {
      theme = theme === 'dark' ? 'light' : 'dark';
      updateTheme(theme);
    });
    updateTheme(theme);
  </script>
</body>
</html>
