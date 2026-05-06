# Mi-aventura
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Minha Aventura</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
    }

    .capa {
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      background: linear-gradient(to right, #4facfe, #00f2fe);
      color: white;
      text-align: center;
    }

    h1 {
      font-size: 3em;
      margin-bottom: 20px;
    }

    button {
      padding: 15px 30px;
      font-size: 18px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      background-color: white;
      color: #333;
    }

    button:hover {
      background-color: #ddd;
    }

    .jogo {
      display: none;
      padding: 20px;
    }
  </style>
</head>

<body>

  <!-- Tela de capa -->
  <div class="capa" id="capa">
    <h1>🌟 Aventura no Mistério 🌟</h1>
    <button onclick="iniciar()">Iniciar</button>
  </div>

  <!-- Conteúdo do jogo -->
  <div class="jogo" id="jogo">
    <h2>Bem-vindo à aventura!</h2>
    <p>A história começa agora...</p>
  </div>

  <script>
    function iniciar() {
      document.getElementById("capa").style.display = "none";
      document.getElementById("jogo").style.display = "block";
    }
  </script>

</body>
</html>
