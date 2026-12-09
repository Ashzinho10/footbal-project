<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>Football Penalty Game</title>
  <style>
    body { font-family: Arial; text-align: center; background: green; color: white; }
    button { margin: 5px; padding: 10px 20px; font-size: 16px; }
  </style>
</head>
<body>
  <h1>Penalty Game</h1>
  <p>Score: <span id="score">0</span>/3</p>
  <button onclick="kick('left')">Left</button>
  <button onclick="kick('center')">Center</button>
  <button onclick="kick('right')">Right</button>
  <h2 id="result"></h2>

  <script>
    let score = 0;
    let shots = 0;
    const directions = ["left", "center", "right"];

    function kick(choice) {
      if (shots === 3) return;

      const keeper = directions[Math.floor(Math.random() * 3)];
      shots++;

      if (choice === keeper) {
        document.getElementById("result").textContent = "Saved!";
      } else {
        document.getElementById("result").textContent = "Goal!";
        score++;
      }

      document.getElementById("score").textContent = score;

      if (shots === 3) {
        document.getElementById("result").textContent += ` Final score: ${score}/3`;
      }
    }
  </script>
</body>
</html>
