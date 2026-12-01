<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ملزمة الفيزياء - سادس علمي</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: "Tahoma", "Segoe UI", sans-serif;
    background: #f4f6fb;
    color: #1f2937;
    line-height: 1.8;
  }
  header {
    background: linear-gradient(135deg, #1e3a8a, #3b82f6);
    color: #fff;
    text-align: center;
    padding: 28px 16px 22px;
  }
  header h1 { font-size: 1.7rem; margin-bottom: 4px; }
  header p { opacity: 0.9; font-size: 0.95rem; }
  .container { max-width: 860px; margin: 0 auto; padding: 16px; }

  .stats {
    background: #fff;
    border-radius: 14px;
    padding: 14px 18px;
    margin-top: -22px;
    box-shadow: 0 4px 14px rgba(0,0,0,0.08);
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
  .progress-bar {
    width: 100%;
    height: 10px;
    background: #e5e7eb;
    border-radius: 99px;
    overflow: hidden;
    margin-top: 8px;
  }
  .progress-fill {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, #22c55e, #16a34a);
    transition: width 0.4s ease;
  }

  nav.units {
    display: flex;
    gap: 8px;
    overflow-x: auto;
    padding: 18px 0 8px;
    scrollbar-width: none;
  }
  nav.units button {
    flex: 0 0 auto;
    border: 2px solid #dbeafe;
    background: #fff;
    color: #1e3a8a;
    padding: 8px 14px;
    border-radius: 99px;
    cursor: pointer;
    font-size: 0.95rem;
    font-family: inherit;
    transition: all 0.2s;
  }
  nav.units button.active {
    background: #1e3a8a;
    color: #fff;
    border-color: #1e3a8a;
  }

  .unit-title {
    font-size: 1.3rem;
    color: #1e3a8a;
    margin: 14px 0 12px;
  }

  .card {
    background: #fff;
    border-radius: 16px;
    padding: 18px;
    margin-bottom: 16px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.06);
    border-right: 6px solid #3b82f6;
  }
  .card.reviewed { border-right-color: #22c55e; }

  .card-head {
    display: flex;
    align-items: flex-start;
    gap: 12px;
  }
  .num {
    flex: 0 0 auto;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    background: #dbeafe;
    color: #1e3a8a;
    font-weight: bold;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .question {
    font-size: 1.1rem;
    font-weight: bold;
    flex: 1;
    padding-top: 4px;
  }
  .label {
    display: inline-block;
    font-size: 0.8rem;
    color: #6b7280;
    margin-bottom: 2px;
  }

  .btn-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
    align-items: center;
  }
  .btn {
    border: none;
    padding: 8px 14px;
    border-radius: 10px;
    cursor: pointer;
    font-family: inherit;
    font-size: 0.92rem;
    transition: opacity 0.2s;
  }
  .btn:hover { opacity: 0.85; }
  .btn-audio { background: #fef3c7; color: #92400e; }
  .btn-show { background: #1e3a8a; color: #fff; }
  .btn-stop { background: #fee2e2; color: #991b1b; }

  .check {
    margin-right: auto;
    display: flex;
    align-items: center;
    gap: 6px;
    cursor: pointer;
    font-size: 0.92rem;
    color: #374151;
  }
  .check input { width: 18px; height: 18px; cursor: pointer; }

  .answer {
    display: none;
    margin-top: 14px;
    background: #ecfdf5;
    border-radius: 12px;
    padding: 14px 16px;
    border: 1px dashed #34d399;
  }
  .answer.open { display: block; }
  .answer-text { font-size: 1.02rem; color: #064e3b; }

  .empty { text-align: center; color: #6b7280; padding: 30px 0; }

  footer {
    text-align: center;
    color: #6b7280;
    font-size: 0.85rem;
    padding: 24px 12px 40px;
  }

  @media (max-width: 520px) {
    header h1 { font-size: 1.3rem; }
    .question { font-size: 1rem; }
    .btn { font-size: 0.85rem; padding: 7px 11px; }
  }
</style>
</head>
<body>

<header>
  <h1>ملزمة الفيزياء - سادس علمي</h1>
  <p>أسئلة وأجوبة مع صوت للاستماع والمراجعة</p>
</header>

<div class="container">
  <div class="stats">
    <div>
      <strong>التقدم في المراجعة:</strong>
      <span id="statText">0 / 0</span>
    </div>
    <button class="btn btn-stop" id="stopAll">إيقاف الصوت</button>
    <div class="progress-bar" style="width:100%;">
      <div class="progress-fill" id="progressFill"></div>
    </div>
  </div>

  <nav class="units" id="unitNav"></nav>

  <h2 class="unit-title" id="unitTitle"></h2>
  <div id="cards"></div>
</div>

<footer>تم تصميم هذه الملزمة للمراجعة الذاتية - حظاً موفقاً في الامتحان</footer>

<script>
// ===== المحتوى =====
const UNITS = [
  {
    id: "u1",
    title: "الكهرباء الساكنة والتيار",
    items: [
      { q: "ما الشحنة الكهربائية؟", a: "خاصية في الجسيمات تجعلها تتأثر بقوة كهربائية، وتقاس بوحدة الكولوم (C)." },
      { q: "ما نص قانون أوم؟", a: "فرق الجهد بين طرفي الموصل يساوي شدة التيار المار فيه مضروبة في مقاومته، أي V = I × R." },
      { q: "ما وحدة قياس المقاومة الكهربائية؟", a: "وحدتها في النظام الدولي هي الأوم، ويرمز لها بالرمز Ω." }
    ]
  },
  {
    id: "u2",
    title: "المغناطيسية",
    items: [
      { q: "ما هو المجال المغناطيسي؟", a: "هو الحيز المحيط بالمغناطيس أو السلك الحامل للتيار، وتظهر فيه قوة مغناطيسية على المواد المؤثرة." },
      { q: "ما القوة المتبادلة بين قطبين متشابهين؟", a: "تكون قوة تنافر، بينما تكون القوة بين القطبين المختلفين تجاذباً." },
      { q: "ما قاعدة اليد اليمنى للسلك المستقيم؟", a: "إذا أمسكت السلك بيدك اليمنى وجعل الإبهام باتجاه التيار، فإن بقية الأصابع تشير إلى اتجاه خطوط المجال المغناطيسي." }
    ]
  },
  {
    id: "u3",
    title: "الحث الكهرومغناطيسي",
    items: [
      { q: "ما نص قانون فاراداي للحث؟", a: "القوة الدافعة الكهربائية المستحثة تتناسب طردياً مع معدل التغير في الفيض المغناطيسي، وتعطى بالعلاقة: ε = -N × ΔΦ/Δt." },
      { q: "ما الذي ينص عليه قانون لenz؟", a: "اتجاه التيار المستحث يكون بحيث يعاكس السبب الذي أنتجه، وهذا ما تعبر عنه الإشارة السالبة في قانون فاراداي." },
      { q: "ما المحول الكهربائي؟", a: "جهاز يرفع أو يخفض الجهد المتناوب بالاعتماد على الحث المتبادل بين ملفين، ويعمل فقط مع التيار المتناوب." }
    ]
  },
  {
    id: "u4",
    title: "الفيزياء الحديثة",
    items: [
      { q: "ما هي الظاهرة الكهروضوئية؟", a: "انبعاث الإلكترونات من سطح معدن عند سقوط ضوء ذي تردد مناسب عليه." },
      { q: "ما فرضية دي برولي؟", a: "كل جسيم متحرك له طول موجي مرتبط بكمية حركته، ويعطى بالعلاقة λ = h / p." },
      { q: "ما نص مبدأ الشك لهايزنبرغ؟", a: "لا يمكن تحديد موضع جسيم وكمية حركته في اللحظة نفسها بدقة مطلقة، فكلما زادت دقة أحدهما قلت دقة الآخر." }
    ]
  }
];

const STORAGE_KEY = "phys-progress";
let currentUnit = 0;
let progress = loadProgress();

// ===== التخزين =====
function loadProgress() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? JSON.parse(raw) : {};
  } catch (e) {
    return {};
  }
}

function saveProgress() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
  } catch (e) {
    // التخزين غير متاح، نتجاهل الخطأ
  }
}

// ===== الصوت (صوت ولد بنبرة خشنة) =====
let arabicVoice = null;

function pickVoice() {
  const voices = window.speechSynthesis ? speechSynthesis.getVoices() : [];
  const arVoices = voices.filter(v => v.lang && v.lang.toLowerCase().startsWith("ar"));
  const maleHints = ["male", "maged", "tarik", "hamed", "ahmed", "ziad"];
  let found = arVoices.find(v => maleHints.some(h => v.name.toLowerCase().includes(h)));
  arabicVoice = found || arVoices[0] || null;
}

if (window.speechSynthesis) {
  pickVoice();
  speechSynthesis.onvoiceschanged = pickVoice;
}

function speak(text) {
  if (!window.speechSynthesis) {
    alert("المتصفح لا يدعم خاصية الصوت.");
    return;
  }
  speechSynthesis.cancel();
  const utter = new SpeechSynthesisUtterance(text);
  utter.lang = "ar-SA";
  if (arabicVoice) utter.voice = arabicVoice;
  utter.pitch = 0.6;   // طبقة منخفضة لصوت ولد خشن
  utter.rate = 0.95;
  utter.volume = 1;
  speechSynthesis.speak(utter);
}

// ===== بناء الواجهة =====
function buildNav() {
  const nav = document.getElementById("unitNav");
  nav.innerHTML = "";
  UNITS.forEach((unit, index) => {
    const btn = document.createElement("button");
    btn.textContent = (index + 1) + ". " + unit.title;
    if (index === currentUnit) btn.classList.add("active");
    btn.addEventListener("click", () => {
      currentUnit = index;
      render();
    });
    nav.appendChild(btn);
  });
}

function makeBtn(text, cls, handler) {
  const b = document.createElement("button");
  b.className = "btn " + cls;
  b.textContent = text;
  b.addEventListener("click", handler);
  return b;
}

function render() {
  buildNav();
  const unit = UNITS[currentUnit];
  document.getElementById("unitTitle").textContent = unit.title;
  const cards = document.getElementById("cards");
  cards.innerHTML = "";

  unit.items.forEach((item, i) => {
    const key = unit.id + "-" + i;
    const card = document.createElement("div");
    card.className = "card" + (progress[key] ? " reviewed" : "");

    const head = document.createElement("div");
    head.className = "card-head";

    const num = document.createElement("div");
    num.className = "num";
    num.textContent = i + 1;

    const qBox = document.createElement("div");
    qBox.className = "question";
    const qLabel = document.createElement("span");
    qLabel.className = "label";
    qLabel.textContent = "السؤال";
    qBox.appendChild(qLabel);
    qBox.appendChild(document.createElement("br"));
    qBox.appendChild(document.createTextNode(item.q));

    head.appendChild(num);
    head.appendChild(qBox);
    card.appendChild(head);

    const answer = document.createElement("div");
    answer.className = "answer";
    const aLabel = document.createElement("span");
    aLabel.className = "label";
    aLabel.textContent = "الجواب";
    const aText = document.createElement("div");
    aText.className = "answer-text";
    aText.textContent = item.a;
    const aAudio = makeBtn("🔊 استمع للجواب", "btn-audio", () => speak(item.a));
    aAudio.style.marginTop = "8px";
    answer.appendChild(aLabel);
    answer.appendChild(aText);
    answer.appendChild(aAudio);

    const row = document.createElement("div");
    row.className = "btn-row";

    const qAudio = makeBtn("🔊 استمع للسؤال", "btn-audio", () => speak(item.q));
    const toggle = makeBtn("إظهار الجواب", "btn-show", () => {
      const open = answer.classList.toggle("open");
      toggle.textContent = open ? "إخفاء الجواب" : "إظهار الجواب";
    });

    const checkLabel = document.createElement("label");
    checkLabel.className = "check";
    const checkbox = document.createElement("input");
    checkbox.type = "checkbox";
    checkbox.checked = !!progress[key];
    checkbox.addEventListener("change", () => {
      if (checkbox.checked) progress[key] = true;
      else delete progress[key];
      saveProgress();
      card.classList.toggle("reviewed", checkbox.checked);
      updateStats();
    });
    checkLabel.appendChild(checkbox);
    checkLabel.appendChild(document.createTextNode("تمت المراجعة"));

    row.appendChild(qAudio);
    row.appendChild(toggle);
    row.appendChild(checkLabel);

    card.appendChild(row);
    card.appendChild(answer);
    cards.appendChild(card);
  });

  updateStats();
}

function updateStats() {
  let total = 0;
  let done = 0;
  UNITS.forEach(unit => {
    unit.items.forEach((_, i) => {
      total++;
      if (progress[unit.id + "-" + i]) done++;
    });
  });
  document.getElementById("statText").textContent = done + " / " + total;
  const pct = total ? Math.round((done / total) * 100) : 0;
  document.getElementById("progressFill").style.width = pct + "%";
}

document.getElementById("stopAll").addEventListener("click", () => {
  if (window.speechSynthesis) speechSynthesis.cancel();
});

render();
</script>
</body>
</html>
