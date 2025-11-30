<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Links Úteis — Davi</title>
  <style>
    :root{
      --accent:#6366f1;
      --bg:#0f172a;
      --card:#1e293b;
      --text:#e2e8f0;
      --muted:#94a3b8;
      font-family: 'Poppins', sans-serif;
    }
    @keyframes fadeIn{0%{opacity:0;transform:translateY(20px)}100%{opacity:1;transform:translateY(0)}}
    @keyframes float{0%{transform:translateY(0)}50%{transform:translateY(-6px)}100%{transform:translateY(0)}}

    *{box-sizing:border-box;margin:0;padding:0}
    body{
      background:linear-gradient(180deg,#0f172a,#1e293b);
      color:var(--text);
      padding:40px 20px;
      display:flex;
      justify-content:center;
    }
    .container{
      max-width:900px;
      width:100%;
      animation:fadeIn 1.2s ease;
    }

    header{text-align:center;margin-bottom:30px}
    header h1{font-size:32px;font-weight:700;margin-bottom:6px}
    header p{color:var(--muted);font-size:16px}

    .grid{
      margin-top:24px;
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
      gap:18px;
    }
    .card{
      background:var(--card);
      padding:18px;
      border-radius:16px;
      display:flex;
      align-items:center;
      gap:16px;
      box-shadow:0 6px 18px rgba(0,0,0,0.35);
      transition:0.3s;
      animation:fadeIn 1s ease;
    }
    .card:hover{
      transform:translateY(-4px) scale(1.02);
      box-shadow:0 10px 24px rgba(0,0,0,0.45);
    }

    .logo{
      width:60px;height:60px;border-radius:12px;overflow:hidden;
      display:flex;align-items:center;justify-content:center;
      background:#0f172a;
      animation:float 3s infinite ease-in-out;
    }
    .logo img{width:42px;height:42px}

    .card strong{font-size:17px}
    .card small{color:var(--muted)}

    a.btn{
      margin-left:auto;
      background:var(--accent);
      padding:10px 16px;
      border-radius:10px;
      color:white;
      text-decoration:none;
      font-weight:600;
      transition:0.2s;
    }
    a.btn:hover{opacity:0.85}

    footer{text-align:center;margin-top:30px;color:var(--muted);font-size:14px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Bem-vindo, Davi! 👋</h1>
      <p>Aqui estão seus acessos rápidos com animações e logos oficiais.</p>
    </header>

    <div class="grid">

      <!-- Instagram -->
      <div class="card">
        <div class="logo">
          <img src="https://upload.wikimedia.org/wikipedia/commons/a/a5/Instagram_icon.png" alt="Instagram">
        </div>
        <div>
          <strong>Instagram</strong>
          <small>Rede social oficial.</small>
        </div>
        <a class="btn" href="https://www.instagram.com/" target="_blank">Abrir</a>
      </div>

      <!-- WhatsApp Web -->
      <div class="card">
        <div class="logo">
          <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp">
        </div>
        <div>
          <strong>WhatsApp Web</strong>
          <small>Converse pelo navegador.</small>
        </div>
        <a class="btn" href="https://web.whatsapp.com/" target="_blank">Abrir</a>
      </div>

      <!-- Google Classroom -->
      <div class="card">
        <div class="logo">
          <img src="https://upload.wikimedia.org/wikipedia/commons/5/59/Google_Classroom_Logo.png" alt="Classroom">
        </div>
        <div>
          <strong>Google Classroom</strong>
          <small>Plataforma escolar Google.</small>
        </div>
        <a class="btn" href="https://classroom.google.com/" target="_blank">Abrir</a>
      </div>

      <!-- Plurall -->
      <div class="card">
        <div class="logo">
          <img src="https://play-lh.googleusercontent.com/uO-mSbT1yoynZMhUlCT3VkOITkkpFmS6r30YIOCwVDDDeWGPAHDLcGRIDvXNte1qMME=w240-h480-rw" alt="Plurall">
        </div>
        <div>
          <strong>Plurall</strong>
          <small>Plataforma de estudos.</small>
        </div>
        <a class="btn" href="https://www.plurall.net.br/" target="_blank">Abrir</a>
      </div>

      <!-- Google Drive -->
      <div class="card">
        <div class="logo">
          <img src="https://upload.wikimedia.org/wikipedia/commons/d/da/Google_Drive_logo.png" alt="Google Drive">
        </div>
        <div>
          <strong>Google Drive</strong>
          <small>Armazenamento na nuvem.</small>
        </div>
        <a class="btn" href="https://drive.google.com/" target="_blank">Abrir</a>
      </div>

    </div>

    <footer>
      Página personalizada com animações e logos — Davi
    </footer>
  </div>
</body>
</html>
