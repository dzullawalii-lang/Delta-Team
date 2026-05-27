# Delta-Team
Deltaa
<!DOCTYPE html><html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Prison Life Script Share</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }body {
  background: linear-gradient(135deg, #111, #1d1d1d);
  color: white;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.card {
  width: 100%;
  max-width: 850px;
  background: #181818;
  border: 2px solid #00ff88;
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 0 30px rgba(0,255,136,0.4);
  animation: glow 2s infinite alternate;
}

@keyframes glow {
  from {
    box-shadow: 0 0 15px rgba(0,255,136,0.3);
  }
  to {
    box-shadow: 0 0 35px rgba(0,255,136,0.7);
  }
}

h1 {
  text-align: center;
  color: #00ff88;
  font-size: 40px;
  margin-bottom: 10px;
  text-shadow: 0 0 10px #00ff88;
}

p {
  text-align: center;
  color: #ccc;
  margin-bottom: 25px;
}

.script-box {
  background: #0d0d0d;
  border: 1px solid #00ff88;
  border-radius: 15px;
  padding: 20px;
  position: relative;
  overflow: hidden;
}

pre {
  white-space: pre-wrap;
  word-wrap: break-word;
  color: #00ff88;
  font-size: 15px;
  line-height: 1.5;
}

button {
  margin-top: 20px;
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 12px;
  background: #00ff88;
  color: black;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  transform: scale(1.03);
  background: #00cc6a;
}

.footer {
  text-align: center;
  margin-top: 20px;
  color: #777;
  font-size: 13px;
}

  </style>
</head>
<body>
  <div class="card">
    <h1>PRISON LIFE SCRIPT</h1>
    <p>Website bagi bagi script Prison Life 😎</p><div class="script-box">
  <pre id="scriptText">loadstring(game:HttpGet("https://raw.githubusercontent.com/zenss555a/script/refs/heads/main/Prison-Life.lua"))()</pre>
</div>

<button onclick="copyScript()">COPY SCRIPT</button>

<div class="footer">
  Dibuat oleh Dzull Awalii
</div>

  </div>  <script>
    function copyScript() {
      const text = document.getElementById('scriptText').innerText;
      navigator.clipboard.writeText(text);
      alert('Script berhasil di copy!');
    }
  </script></body>
</html>
