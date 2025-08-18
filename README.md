<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Quiz de Geografia</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; }
    .questao { margin-bottom: 20px; }
    .resposta { display: none; margin-top: 10px; color: green; }
    button { margin-top: 10px; }
  </style>
</head>
<body>
  <h1>Quiz - Geografia</h1>

  <div class="questao">
    <p>1) Qual é a capital do Brasil?</p>
    <button onclick="mostrarResposta(1)">Ver resposta</button>
    <p class="resposta" id="resposta1">Brasília. Foi inaugurada em 1960 para interiorizar o desenvolvimento do país.</p>
  </div>

  <div class="questao">
    <p>2) Qual o maior rio do mundo em volume de água?</p>
    <button onclick="mostrarResposta(2)">Ver resposta</button>
    <p class="resposta" id="resposta2">Rio Amazonas. Ele possui o maior volume de água do planeta.</p>
  </div>

  <script>
    function mostrarResposta(n) {
      document.getElementById("resposta" + n).style.display = "block";
    }
  </script>
</body>
</html>
