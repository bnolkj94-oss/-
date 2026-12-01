<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ملزمة الفيزياء - سادس علمي</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; font-family: Tahoma, Arial, sans-serif; background: #f4f6fb; color: #1f2937; line-height: 1.8; }
    header { background: #1e3a8a; color: #fff; text-align: center; padding: 16px; }
    main { max-width: 900px; margin: 0 auto; padding: 16px; }
    nav { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
    nav button { flex: 1 1 140px; padding: 10px; border: 1px solid #1e3a8a; background: #fff; color: #1e3a8a; border-radius: 8px; cursor: pointer; font-size: 15px; }
    nav button.active { background: #1e3a8a; color: #fff; }
    .card { background: #fff; border-radius: 10px; padding: 14px; margin-bottom: 12px; box-shadow: 0 1px 3px rgba(0,0,0,.1); }
    .q-row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; justify-content: space-between; }
    .q-text { font-weight: bold; flex: 1 1 260px; }
    .btn { background: #2563eb; color: #fff; border: 0; border-radius: 6px; padding: 8px 12px; cursor: pointer; font-size: 14px; }
    .btn.secondary { background: #6b7280; }
    .answer { display: none; margin-top: 10px; padding: 10px; background: #ecfdf5; border-radius: 8px; }
    .answer.show { display: block; }
    .done { margin-top: 8px; font-size: 14px; }
    .stats { text-align: center; margin-bottom: 12px; color: #374151; }
    @media (max-width: 480px) { .q-text { flex-basis: 100%; } }
  </style>
</head>
<body>
  <header>
    <h1>ملزمة الفيزياء - سادس علمي</h1>
    <div class="stats" id="stats"></div>
  </header>
  <main>
    <nav id="nav"></nav>
    <section id="content"></section>
  </main>

  <script>
    // ====== المحتوى: أضف وحدات وأسئلة هنا ======
    const UNITS = [
      {
        title: "الكهرباء الساكنة والتيار",
        items: [
          { q: "ما قانون أوم؟", a: "فرق الجهد بين طرفي موصل يساوي التيار المار فيه مضروباً في مقاومته، أي V = I × R." },
          { q: "ما وحدة قياس المقاومة الكهربائية؟", a: "وحدة قياس المقاومة هي الأوم، ويرمز لها بالرمز Ω." },
          { q: "ما القدرة الكهربائية، وكيف تُحسب؟", a: "القدرة الكهربائية هي معدل تحويل الطاقة الكهربائية، وتُحسب بالعلاقة P = V × I، ووحدتها الواط." }
        ]
      },
      {
        title: "المغناطيسية",
        items: [
          { q: "ما القوة المؤثرة في شحنة تتحرك داخل مجال مغناطيسي؟", a: "القوة المغناطيسية تساوي F = q × v × B × sin θ، حيث q الشحنة وv السرعة وB كثافة الفيض المغناطيسي وθ الزاوية بين السرعة والمجال." },
          { q: "ما اتجاه المجال المغناطيسي حول سلك مستقيم يمر به تيار؟", a: "المجال المغناطيسي يكون على شكل دوائر متمركزة حول السلك، ويُحدد اتجاهها بقاعدة اليد اليمنى." },
          { q: "متى تكون القوة المغناطيسية على شحنة متحركة أكبر ما يمكن؟", a: "تكون أكبر ما يمكن عندما تكون السرعة عمودية على المجال، أي عندما تكون الزاوية θ تساوي 90 درجة." }
        ]
      },
      {
        title: "الحث الكهرومغناطيسي",
        items: [
          { q: "ما قانون فاراداي للحث الكهرومغناطيسي؟", a: "القوة الدافعة الكهربائية المستحثة تساوي المعدل الزمني لتغير الفيض المغناطيسي، وتُكتب بالعلاقة: القوة الدافعة = -N × Δφ / Δt." },
          { q: "ما نص قانون لنز؟", a: "اتجاه التيار المستحث يكون بحيث يعاكس السبب الذي أنتجه." },
          { q: "ماذا يحدث للتيار المستحث إذا زاد عدد لفات الملف؟", a: "تزداد القوة الدافعة المستحثة بزيادة عدد اللفات، لأن القانون يتناسب طردياً مع N." }
        ]
      },
      {
        title: "الفيزياء الحديثة",
        items: [
          { q: "ما المقصود بالتأثير الكهروضوئي؟", a: "هو انبعاث إلكترونات من سطح فلز عند سقوط ضوء عليه بتردد مناسب." },
          { q: "ما علاقة طاقة الفوتون بتردده؟", a: "طاقة الفوتون تساوي E = h × f، حيث h ثابت بلانك وf التردد." },
          { q: "ما عمر النصف للنظير المشع؟", a: "هو الزمن اللازم لتفكك نصف عدد أنوية العينة المشعة." }
        ]
      }
    ];

    // ====== الحالة والتخزين ======
    const STORAGE_KEY = "phys-progress";
    let progress = JSON.parse(localStorage.getItem(STORAGE_KEY)) || { reviewed: {} };
    let currentUnit = 0;

    function saveProgress() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
    }

    // ====== النطق ======
    function speak(text) {
      if (!("speechSynthesis" in window)) {
        alert("المتصفح لا يدعم خاصية النطق.");
        return;
      }
      speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = "ar-SA";
      utterance.rate = 0.9;
      const arVoice = speechSynthesis.getVoices().find(v => v.lang.startsWith("ar"));
      if (arVoice) utterance.voice = arVoice;
      speechSynthesis.speak(utterance);
    }

    // ====== العرض ======
    function renderNav() {
      const nav = document.getElementById("nav");
      nav.innerHTML = "";
      UNITS.forEach((unit, index) => {
        const btn = document.createElement("button");
        btn.textContent = unit.title;
        if (index === currentUnit) btn.classList.add("active");
        btn.addEventListener("click", () => {
          currentUnit = index;
          render();
        });
        nav.appendChild(btn);
      });
    }

    function renderStats() {
      const total = UNITS.reduce((sum, u) => sum + u.items.length, 0);
      const done = Object.keys(progress.reviewed).length;
      document.getElementById("stats").textContent = `تمت مراجعة ${done} من ${total} سؤالاً`;
    }

    function renderContent() {
      const content = document.getElementById("content");
      content.innerHTML = "";
      const unit = UNITS[currentUnit];

      unit.items.forEach((item, index) => {
        const key = currentUnit + "-" + index;

        const card = document.createElement("div");
        card.className = "card";

        const row = document.createElement("div");
        row.className = "q-row";

        const qText = document.createElement("div");
        qText.className = "q-text";
        qText.textContent = (index + 1) + ". " + item.q;

        const speakQ = document.createElement("button");
        speakQ.className = "btn";
        speakQ.textContent = "🔊 نطق السؤال";
        speakQ.addEventListener("click", () => speak(item.q));

        const showBtn = document.createElement("button");
        showBtn.className = "btn secondary";
        showBtn.textContent = "عرض الجواب";

        row.append(qText, speakQ, showBtn);

        const answer = document.createElement("div");
        answer.className = "answer";

        const aText = document.createElement("p");
        aText.textContent = item.a;

        const speakA = document.createElement("button");
        speakA.className = "btn";
        speakA.textContent = "🔊 نطق الجواب";
        speakA.addEventListener("click", () => speak(item.a));

        answer.append(aText, speakA);

        const doneLabel = document.createElement("label");
        doneLabel.className = "done";
        const checkbox = document.createElement("input");
        checkbox.type = "checkbox";
        checkbox.checked = !!progress.reviewed[key];
        checkbox.addEventListener("change", () => {
          if (checkbox.checked) progress.reviewed[key] = true;
          else delete progress.reviewed[key];
          saveProgress();
          renderStats();
        });
        doneLabel.append(checkbox, " تمت المراجعة");

        showBtn.addEventListener("click", () => {
          const open = answer.classList.toggle("show");
          showBtn.textContent = open ? "إخفاء الجواب" : "عرض الجواب";
        });

        card.append(row, answer, doneLabel);
        content.appendChild(card);
      });
    }

    function render() {
      renderNav();
      renderStats();
      renderContent();
    }

    // بعض المتصفحات تحمّل الأصوات بشكل متأخر
    if ("speechSynthesis" in window) {
      speechSynthesis.onvoiceschanged = () => {};
    }

    render();
  </script>
</body>
</html>
