# HTML-y-CSS
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calculadora OS</title>
  <style>
    body {
      background: linear-gradient(135deg, #141e30, #243b55);
      font-family: 'Segoe UI', sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
      margin: 0;
    }
    .calculadora {
      background: #1e293b;
      padding: 20px;
      border-radius: 20px;
      box-shadow: 0 0 20px rgba(0,0,0,0.5);
      width: 300px;
    }
    .pantalla {
      width: 100%;
      height: 60px;
      background: #0f172a;
      border: none;
      border-radius: 10px;
      color: #fff;
      font-size: 2em;
      text-align: right;
      padding-right: 10px;
      margin-bottom: 15px;
      outline: none;
    }
    .botones {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }
    button {
      background: #334155;
      border: none;
      border-radius: 10px;
      color: #fff;
      font-size: 1.2em;
      padding: 15px;
      cursor: pointer;
      transition: 0.2s;
    }
    button:hover {
      background: #475569;
    }
    .igual {
      background: #0ea5e9;
    }
    .igual:hover {
      background: #0284c7;
    }
    .ac {
      background: #ef4444;
    }
    .ac:hover {
      background: #dc2626;
    }
  </style>
</head>
<body>
  <div class="calculadora">
    <input type="text" class="pantalla" id="pantalla" disabled>
    <div class="botones">
      <button class="ac" onclick="limpiar()">AC</button>
      <button onclick="borrar()">←</button>
      <button onclick="agregar('%')">%</button>
      <button onclick="agregar('/')">÷</button>

      <button onclick="agregar('7')">7</button>
      <button onclick="agregar('8')">8</button>
      <button onclick="agregar('9')">9</button>
      <button onclick="agregar('*')">×</button>

      <button onclick="agregar('4')">4</button>
      <button onclick="agregar('5')">5</button>
      <button onclick="agregar('6')">6</button>
      <button onclick="agregar('-')">−</button>

      <button onclick="agregar('1')">1</button>
      <button onclick="agregar('2')">2</button>
      <button onclick="agregar('3')">3</button>
      <button onclick="agregar('+')">+</button>

      <button onclick="agregar('0')">0</button>
      <button onclick="agregar('.')">.</button>
      <button class="igual" colspan="2" onclick="calcular()">=</button>
    </div>
  </div>

  <script>
    const pantalla = document.getElementById("pantalla");

    function agregar(valor) {
      pantalla.value += valor;
    }

    function limpiar() {
      pantalla.value = "";
    }

    function borrar() {
      pantalla.value = pantalla.value.slice(0, -1);
    }

    function calcular() {
      try {
        pantalla.value = eval(pantalla.value.replace('÷', '/').replace('×', '*'));
      } catch {
        pantalla.value = "Error";
      }
    }
  </script>
</body>
</html>
