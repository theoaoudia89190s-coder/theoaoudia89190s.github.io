# theoaoudia89190s.github.io
PORTFOLIO
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Portfolio</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    background: #101010;
    font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", Helvetica, Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
    user-select: none;
  }

  /* ---------- Fenêtre ---------- */
  .window {
    position: relative;
    width: min(1180px, 100%);
    aspect-ratio: 16 / 10;
    border-radius: 10px;
    overflow: hidden;
    background: #2a2a2a;
    box-shadow: 0 30px 80px rgba(0,0,0,.65), 0 0 0 1px rgba(255,255,255,.06);
  }

  .menubar {
    position: absolute;
    inset: 0 0 auto 0;
    z-index: 5;
    height: 26px;
    display: flex;
    align-items: center;
    gap: 18px;
    padding: 0 14px;
    font-size: 12px;
    color: #f2f2f2;
    background: rgba(20,20,20,.55);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
  }
  .menubar .brand { font-weight: 600; letter-spacing: .2px; }
  .menubar .spacer { margin-left: auto; opacity: .9; }

  /* ---------- Scène ---------- */
  .scene {
    position: absolute;
    inset: 0;
    background-image: url("fond.jpg");
    background-size: cover;
    background-position: center;
  }
  .scene::after {
    content: "";
    position: absolute;
    inset: 0;
    background: linear-gradient(180deg, rgba(0,0,0,.18), rgba(0,0,0,.05) 40%, rgba(0,0,0,.22));
  }

  /* ---------- Post-it ---------- */
  .note {
    position: absolute;
    z-index: 3;
    top: 11%;
    left: 7%;
    width: 210px;
    padding: 14px 16px;
    background: #fdf06a;
    color: #1b1b1b;
    font-size: 11px;
    line-height: 1.5;
    box-shadow: 0 6px 18px rgba(0,0,0,.28);
    transform: rotate(-0.6deg);
  }
  .note strong { display: block; font-weight: 700; letter-spacing: .4px; margin-bottom: 6px; }

  /* ---------- Avatar ---------- */
  .avatar {
    position: absolute;
    z-index: 3;
    top: 4%;
    right: 4%;
    width: 78px;
    height: 78px;
    border-radius: 50%;
    background: #cfe4f7 url("avatar.png") center/cover no-repeat;
    box-shadow: 0 4px 14px rgba(0,0,0,.35);
  }

  /* ---------- Icônes ---------- */
  .icon {
    position: absolute;
    z-index: 3;
    display: block;
    width: 74px;
    text-align: center;
    text-decoration: none;
    transition: transform .18s ease;
  }
  .icon:hover { transform: translateY(-4px) scale(1.04); }

  .icon img {
    display: block;
    width: 74px;
    height: auto;
    filter: drop-shadow(0 6px 10px rgba(0,0,0,.35));
  }
  .icon span {
    display: block;
    margin-top: 6px;
    font-size: 11px;
    color: #fff;
    text-shadow: 0 1px 3px rgba(0,0,0,.85);
  }

  /* positions en % de la fenêtre — ajuste librement */
  .i-soundcloud { top: 27%; left: 21%; }
  .i-flag       { top: 21%; left: 61%; }
  .i-cv         { top: 41%; left: 47%; }
  .i-news       { top: 39%; left: 71%; }
  .i-archive    { top: 51%; left: 65%; }
  .i-projects   { top: 59%; left: 43%; }
  .i-instagram  { top: 69%; left: 19%; }
  .i-contact    { top: 75%; left: 59%; }

  @media (max-width: 720px) {
    .window { aspect-ratio: 3 / 4; }
    .note { width: 150px; font-size: 10px; }
    .icon, .icon img { width: 56px; }
    .icon span { font-size: 10px; }
  }
</style>
</head>
<body>

  <div class="window">
    <div class="menubar">
      <span class="brand">Cargo®</span>
      <span>File</span><span>Edit</span><span>View</span><span>Window</span><span>Go</span><span>Help</span>
      <span class="spacer" id="clock">Tuesday December 22</span>
    </div>

    <div class="scene"></div>

    <div class="note">
      <strong>HELLO</strong>
      I'm happy if you like my aestetik &lt;3
    </div>

    <div class="avatar"></div>

    <a class="icon i-soundcloud" href="https://soundcloud.com/" target="_blank" rel="noopener">
      <img src="icone.png" alt=""><span>Soundcloud ↗</span>
    </a>
    <a class="icon i-flag" href="#" target="_blank" rel="noopener">
      <img src="icone.png" alt=""><span>flag.gif</span>
    </a>
    <a class="icon i-cv" href="#" target="_blank" rel="noopener">
      <img src="icone.png" alt=""><span>CV_2053 ↗</span>
    </a>
    <a class="icon i-news" href="#" target="_blank" rel="noopener">
      <img src="icone.png" alt=""><span>News</span>
    </a>
    <a class="icon i-archive" href="#" target="_blank" rel="noopener">
      <img src="icone.png" alt=""><span>Archive</span>
    </a>
    <a class="icon i-projects" href="#" target="_blank" rel="noopener">
      <img src="icone.png" alt=""><span>Projects</span>
    </a>
    <a class="icon i-instagram" href="https://instagram.com/" target="_blank" rel="noopener">
      <img src="icone.png" alt=""><span>Instagram ↗</span>
    </a>
    <a class="icon i-contact" href="mailto:ton@mail.com">
      <img src="icone.png" alt=""><span>Contact</span>
    </a>
  </div>

<script>
  const d = new Date();
  const days = ["Sunday","Monday","Tuesday","Wednesday","Thursday","Friday","Saturday"];
  const months = ["January","February","March","April","May","June","July","August","September","October","November","December"];
  document.getElementById("clock").textContent =
    days[d.getDay()] + " " + months[d.getMonth()] + " " + d.getDate() + "  " +
    String(d.getHours()).padStart(2,"0") + ":" + String(d.getMinutes()).padStart(2,"0");
</script>
</body>
</html>
