[site_oficial_resenha_fc.html](https://github.com/user-attachments/files/24246430/site_oficial_resenha_fc.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Resenha FC – Do campo pro copo</title>

  <!-- PWA -->
  <link rel="manifest" href="manifest.json">
  <meta name="theme-color" content="#0b0b0b">
  <link rel="apple-touch-icon" href="icon-192.png">

  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --preto: #0b0b0b;
      --dourado: #c9a24d;
      --dourado-escuro: #9e7c32;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Montserrat', sans-serif;
    }

    body {
      background: var(--preto);
      color: #fff;
    }

    header {
      padding: 40px 20px;
      text-align: center;
      background: radial-gradient(circle at top, #1a1a1a, #000);
    }

    header h1 {
      font-size: 3rem;
      font-weight: 800;
      color: var(--dourado);
    }

    header p {
      margin-top: 10px;
      font-size: 1.2rem;
      opacity: 0.85;
    }

    .container {
      max-width: 1100px;
      margin: auto;
      padding: 60px 20px;
    }

    .section-title {
      text-align: center;
      margin-bottom: 50px;
    }

    .section-title h2 {
      color: var(--dourado);
      font-size: 2.2rem;
      margin-bottom: 10px;
    }

    .section-title span {
      opacity: 0.7;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 30px;
    }

    .card {
      background: linear-gradient(145deg, #121212, #0a0a0a);
      border: 1px solid rgba(201,162,77,0.2);
      border-radius: 16px;
      padding: 30px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.6);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .card:hover {
      transform: translateY(-8px);
      box-shadow: 0 20px 40px rgba(0,0,0,0.9);
    }

    .card h3 {
      color: var(--dourado);
      margin-bottom: 15px;
      font-size: 1.4rem;
    }

    .card p {
      opacity: 0.85;
      line-height: 1.6;
      font-size: 0.95rem;
    }

    .cta {
      text-align: center;
      margin-top: 80px;
    }

    .cta button {
      background: linear-gradient(135deg, var(--dourado), var(--dourado-escuro));
      color: #000;
      border: none;
      padding: 18px 50px;
      font-size: 1.1rem;
      font-weight: 700;
      border-radius: 40px;
      cursor: pointer;
      box-shadow: 0 10px 30px rgba(201,162,77,0.4);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .cta button:hover {
      transform: scale(1.05);
      box-shadow: 0 15px 40px rgba(201,162,77,0.6);
    }

    footer {
      margin-top: 100px;
      padding: 30px 20px;
      text-align: center;
      border-top: 1px solid rgba(255,255,255,0.1);
      font-size: 0.9rem;
      opacity: 0.6;
    }

    .icons {
      font-size: 2rem;
      margin-bottom: 15px;
      color: var(--dourado);
    }
      
    /* === ANIMAÇÕES PREMIUM === */
    @keyframes glow {
      0% { box-shadow: 0 0 10px rgba(201,162,77,0.2); }
      50% { box-shadow: 0 0 30px rgba(201,162,77,0.6); }
      100% { box-shadow: 0 0 10px rgba(201,162,77,0.2); }
    }

    @keyframes float {
      0% { transform: translateY(0); }
      50% { transform: translateY(-8px); }
      100% { transform: translateY(0); }
    }

    header h1 {
      animation: glow 3s infinite ease-in-out;
    }

    .card {
      animation: float 6s ease-in-out infinite;
    }

    .card:nth-child(2) { animation-delay: 1s; }
    .card:nth-child(3) { animation-delay: 2s; }

    .cta button {
      animation: glow 2.5s infinite ease-in-out;
    }

    .elite-divider {
      height: 2px;
      width: 120px;
      margin: 25px auto;
      background: linear-gradient(90deg, transparent, var(--dourado), transparent);
    }
  </style>
</head>
<body>

<script>
// ===== PWA INSTALL =====
let deferredPrompt;
window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e;
  const installBtn = document.getElementById('installApp');
  if (installBtn) installBtn.style.display = 'inline-block';
});

function installPWA() {
  if (deferredPrompt) {
    deferredPrompt.prompt();
    deferredPrompt.userChoice.then(() => {
      deferredPrompt = null;
    });
  }
}

// ===== SERVICE WORKER =====
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('sw.js');
}
</script>

  <header>
    <h1>Resenha FC</h1>
    <p>Do campo pro copo, a gente domina.</p>

    <div class="elite-divider"></div>

    <button onclick="installPWA()" id="installApp" style="display:none; background:linear-gradient(135deg,#c9a24d,#9e7c32); color:#000; border:none; padding:14px 40px; border-radius:30px; font-weight:700; cursor:pointer;">📲 Instalar App</button>

    <nav style="margin-top:25px; display:flex; gap:20px; justify-content:center; flex-wrap:wrap;">
      <a href="#jogo" style="color:#c9a24d; text-decoration:none; font-weight:600;">⚽ O Jogo</a>
      <a href="#irmandade" style="color:#c9a24d; text-decoration:none; font-weight:600;">🤝 Irmandade</a>
      <a href="#resenha" style="color:#c9a24d; text-decoration:none; font-weight:600;">🍺 Resenha</a>
      <a href="#app" style="color:#c9a24d; text-decoration:none; font-weight:600;">📱 App</a>
    </nav>
  </header>

  <main class="container">

    <section id="irmandade">
    <div class="section-title">
      <h2>O DNA do Time</h2>
      <span>Amizade • Futebol • Resenha</span>
    </div>

    <div class="grid">
      <div class="card">
        <div class="icons">🤝</div>
        <h3>Irmandade</h3>
        <p>Mais que um time, uma família. Aqui todo mundo joga junto, se respeita e fortalece a amizade desde 2019.</p>
      </div>

      <div class="card">
        <div class="icons">⚽</div>
        <h3>Futebol</h3>
        <p>Pelada organizada, times equilibrados, estatísticas, ranking de artilharia e o lendário VAR da Resenha.</p>
      </div>

      <div class="card">
        <div class="icons">🍺🎤</div>
        <h3>Resenha</h3>
        <p>Churrasco, histórias exageradas, karaokê improvisado e votação do Craque da Resenha.</p>
      </div>
    </div>

    </section>

    <section id="app">
    <div class="section-title" style="margin-top: 80px;">
      <h2>Resenha FC Pro</h2>
      <span>O App Oficial do Time</span>
    </div>

    <div class="grid">
      <div class="card">
        <h3>⚽ Gestão do Jogo</h3>
        <p>Confirmação de presença, sorteio inteligente de times, scout da partida e upload de lances polêmicos.</p>
      </div>

      <div class="card">
        <h3>🤝 Perfil do Atleta</h3>
        <p>Estatísticas acumuladas, badges, posição favorita e histórico completo desde a fundação.</p>
      </div>

      <div class="card">
        <h3>🍺 Terceiro Tempo</h3>
        <p>Calculadora de churrasco, votação pós-jogo, playlist colaborativa e muita resenha.</p>
      </div>
    </div>

    </section>

    <section id="jogo">
    <div class="section-title" style="margin-top:80px;">
      <h2>⚽ Próximo Jogo</h2>
      <span>Presença, escalação e resenha garantida</span>
    </div>

    <div class="grid">
      <div class="card">
        <h3>Confirmar Presença</h3>
        <p>Check-in rápido para a pelada. Quem não confirma, assiste do alambrado.</p>
      </div>
      <div class="card">
        <h3>Sorteio Inteligente</h3>
        <p>Times equilibrados por desempenho. Aqui não tem panelinha.</p>
      </div>
      <div class="card">
        <h3>Scout & VAR</h3>
        <p>Gols, assistências e lances polêmicos registrados pra eternidade.</p>
      </div>
    </div>

    <section id="resenha" style="margin-top:80px;">
    <div class="section-title">
      <h2>🍺 Terceiro Tempo</h2>
      <span>Porque a resenha também é campeonato</span>
    </div>

    <div class="grid">
      <div class="card">
        <h3>Calculadora de Churrasco</h3>
        <p>Ninguém passa fome e ninguém fica sem bebida.</p>
      </div>
      <div class="card">
        <h3>Votações</h3>
        <p>Craque da Bola, Craque da Resenha e Inimigo da Moda.</p>
      </div>
      <div class="card">
        <h3>Playlist Oficial</h3>
        <p>Som alto, microfone aberto e histórias exageradas.</p>
      </div>
    </div>

    <div class="cta">
      <button>Confirmar Presença ⚽</button>
    </div>

  </main>

  <footer>
    © 2019–2025 Resenha FC • Futebol, amizade e resenha levados a sério
  </footer>

</body>
</html>
