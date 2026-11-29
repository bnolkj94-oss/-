<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>لعبة الحرب</title>
<style>
  body{margin:0;font-family:sans-serif;background:#1e1b4b;color:#fff;min-height:100vh;display:flex;flex-direction:column;align-items:center;padding:16px;box-sizing:border-box}
  h1{margin:8px 0}
  .board{display:flex;justify-content:space-around;width:100%;max-width:500px;gap:12px;margin-top:16px}
  .side{flex:1;text-align:center;background:#312e81;border-radius:14px;padding:12px}
  .score{font-size:20px;margin:6px 0}
  .card{width:90px;height:126px;margin:10px auto;border-radius:10px;background:#fff;color:#000;display:flex;align-items:center;justify-content:center;font-size:26px;font-weight:bold;box-shadow:0 2px 8px #0008}
  .card.back{background:linear-gradient(135deg,#6366f1,#a855f7)}
  .red{color:#dc2626}
  button{margin-top:16px;padding:14px 28px;font-size:18px;border:none;border-radius:12px;background:#22c55e;color:#fff;cursor:pointer}
  button:disabled{background:#6b7280}
  #msg{min-height:48px;margin-top:16px;font-size:18px;text-align:center}
</style>
</head>
<body>
<h1>لعبة الحرب</h1>
<div class="board">
  <div class="side">
    <div>أنت</div>
    <div class="score" id="pCount">26</div>
    <div id="pCard" class="card back"></div>
  </div>
  <div class="side">
    <div>الكمبيوتر</div>
    <div class="score" id="cCount">26</div>
    <div id="cCard" class="card back"></div>
  </div>
</div>
<div id="msg">اضغط "اسحب" لتبدأ</div>
<button id="btn">اسحب</button>

<script>
const suits = ["♠", "♥", "♦", "♣"];
const names = {11: "J", 12: "Q", 13: "K", 14: "A"};
const pCard = document.getElementById("pCard");
const cCard = document.getElementById("cCard");
const pCount = document.getElementById("pCount");
const cCount = document.getElementById("cCount");
const msg = document.getElementById("msg");
const btn = document.getElementById("btn");

let player = [], cpu = [], busy = false;

function makeDeck() {
  const d = [];
  for (const s of suits) for (let v = 2; v <= 14; v++) d.push({v, s});
  for (let i = d.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [d[i], d[j]] = [d[j], d[i]];
  }
  return d;
}

function show(el, c) {
  if (!c) { el.className = "card back"; el.textContent = ""; return; }
  el.className = "card" + ((c.s === "♥" || c.s === "♦") ? " red" : "");
  el.textContent = (names[c.v] || c.v) + c.s;
}

function update() {
  pCount.textContent = player.length;
  cCount.textContent = cpu.length;
}

function start() {
  const d = makeDeck();
  player = d.slice(0, 26);
  cpu = d.slice(26);
  busy = false;
  show(pCard, null);
  show(cCard, null);
  update();
  msg.textContent = "اضغط اسحب لتبدأ";
  btn.textContent = "اسحب";
  btn.disabled = false;
}

function endGame() {
  busy = false;
  if (player.length === 0) msg.textContent = "خسرت اللعبة! الكمبيوتر فاز بكل الأوراق";
  else msg.textContent = "فزت باللعبة! جمعت كل الأوراق";
  btn.textContent = "لعبة جديدة";
  btn.disabled = false;
}

function play(pot) {
  if (player.length === 0 || cpu.length === 0) return endGame();

  const p = player.shift();
  const c = cpu.shift();
  pot.push(p, c);
  show(pCard, p);
  show(cCard, c);
  update();

  if (p.v === c.v) {
    msg.textContent = "تعادل! حرب، كل طرف يحط 3 أوراق مخفية";
    for (let i = 0; i < 3; i++) {
      if (player.length > 0) pot.push(player.shift());
      if (cpu.length > 0) pot.push(cpu.shift());
    }
    update();
    setTimeout(() => play(pot), 1200);
    return;
  }

  const winner = p.v > c.v ? player : cpu;
  winner.push(...pot.sort(() => Math.random() - 0.5));
  msg.textContent = p.v > c.v ? "فزت بالجولة!" : "الكمبيوتر كسب الجولة";
  update();
  busy = false;
  btn.disabled = false;
  if (player.length === 0 || cpu.length === 0) {
    setTimeout(endGame, 600);
  }
}

btn.onclick = () => {
  if (player.length === 0 || cpu.length === 0) return start();
  if (busy) return;
  busy = true;
  btn.disabled = true;
  msg.textContent = "";
  play([]);
};

start();
</script>
</body>
</html>
