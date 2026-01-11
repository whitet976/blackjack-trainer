<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Blackjack Trainer</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {
  font-family: -apple-system, BlinkMacSystemFont, Arial, sans-serif;
  background: #0b0b0b;
  color: white;
  text-align: center;
  padding: 12px;
}
h1 { margin: 6px 0 10px; }
.section {
  background: #1a1a1a;
  border-radius: 12px;
  padding: 12px;
  margin-bottom: 12px;
}
.count, .bet, .bankroll { font-size: 20px; margin: 6px 0; }
.bet { color: #f1c40f; }
.bankroll { color: #2ecc71; }
.cards { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
button { font-size: 18px; padding: 14px; border: none; border-radius: 10px; background: #2ecc71; color: #000; }
button.secondary { background: #3498db; color: #fff; }
button.danger { background: #e74c3c; color: #fff; }
button:active { opacity: 0.8; }
input { font-size: 16px; width: 70px; text-align: center; }
</style>
</head>
<body>

<h1>Blackjack Trainer</h1>

<div class="section">
  <div class="count" id="running"></div>
  <div class="count" id="true"></div>
  <div class="bet" id="bet"></div>
</div>

<div class="section">
  Bankroll $<input id="bankrollInput" type="number" value="1000">
  <div class="bankroll" id="bankroll"></div>
</div>

<div class="section">
  Player Total <input id="playerTotal" type="number" min="4" max="21">
  Dealer Card <input id="dealerCard" type="number" min="2" max="11">
  <div class="count" id="advice"></div>
</div>

<div class="section cards">
  <button data-value="1">2</button>
  <button data-value="1">3</button>
  <button data-value="1">4</button>
  <button data-value="1">5</button>
  <button data-value="1">6</button>
  <button data-value="0">7</button>
  <button data-value="0">8</button>
  <button data-value="0">9</button>
  <button data-value="-1">10</button>
  <button data-value="-1">J</button>
  <button data-value="-1">Q</button>
  <button data-value="-1">K</button>
  <button data-value="-1">A</button>
</div>

<div class="section">
  <button class="secondary" id="winBtn">Win</button>
  <button class="danger" id="loseBtn">Lose</button>
  <button class="secondary" id="pushBtn">Push</button>
</div>

<div class="section">
  <button class="danger" id="resetBtn">Reset Shoe</button>
</div>

<script>
let runningCount = 0;
let bankroll = 1000;

function updateDisplay() {
  const decks = 6;
  const baseBet = 10;
  const trueCount = runningCount / decks;

  let bet = baseBet;
  if (trueCount >= 1) bet = baseBet * Math.floor(trueCount);

  document.getElementById("running").innerText = "Running Count: " + runningCount;
  document.getElementById("true").innerText = "True Count: " + trueCount.toFixed(2);
  document.getElementById("bet").innerText = "Recommended Bet: $" + bet;
  document.getElementById("bankroll").innerText = "Bankroll: $" + bankroll;

  const p = parseInt(document.getElementById("playerTotal").value);
  const d = parseInt(document.getElementById("dealerCard").value);

  let advice = "";
  if (p && d) {
    if (p >= 17) advice = "Stand";
    else if (p <= 11) advice = "Hit";
    else if (p >= 13 && p <= 16 && d <= 6) advice = "Stand";
    else advice = "Hit";
  }
  document.getElementById("advice").innerText = advice ? "Advice: " + advice : "";
}

document.querySelectorAll(".cards button").forEach(btn => {
  btn.addEventListener("click", () => {
    runningCount += parseInt(btn.dataset.value);
    updateDisplay();
  });
});

document.getElementById("winBtn").addEventListener("click", () => {
  bankroll += parseInt(document.getElementById("bet").innerText.replace(/\D/g,'')) || 0;
  updateDisplay();
});
document.getElementById("loseBtn").addEventListener("click", () => {
  bankroll -= parseInt(document.getElementById("bet").innerText.replace(/\D/g,'')) || 0;
  updateDisplay();
});
document.getElementById("pushBtn").addEventListener("click", updateDisplay);
document.getElementById("resetBtn").addEventListener("click", () => {
  runningCount = 0;
  updateDisplay();
});
document.getElementById("bankrollInput").addEventListener("change", e => {
  bankroll = parseInt(e.target.value);
  updateDisplay();
});

updateDisplay();
</script>

</body>
</html>