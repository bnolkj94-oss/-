<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>برا السالفة</title>
  <style>
    :root { --bg:#080d1a; --card:#11182a; --cyan:#32d8ff; --pink:#ff3e81; --text:#f5f7ff; }
    * { box-sizing:border-box; font-family:Tahoma,Arial,sans-serif }
    body { margin:0; min-height:100vh; background:linear-gradient(135deg,#080d1a,#17102e); color:var(--text); }
    button,input,select { font:inherit }
    button { cursor:pointer; border:0 }
    .app { width:min(100%,520px); min-height:100vh; margin:auto; padding:20px; }
    .hidden { display:none!important }
    .logo { text-align:center; margin:10px 0 24px; font-size:32px; font-weight:bold }
    .logo span { color:var(--pink) }
    .card { background:rgba(17,24,42,.94); border:1px solid #283552; border-radius:22px; padding:18px; margin-bottom:14px; box-shadow:0 12px 35px #0005 }
    label { display:block; margin:12px 0 7px; color:#bbc5df }
    input,select { width:100%; padding:14px; border-radius:12px; border:1px solid #354468; background:#0a1020; color:white; outline:none }
    .primary { width:100%; padding:15px; border-radius:14px; background:linear-gradient(90deg,var(--pink),#a93cff); color:white; font-weight:bold; font-size:18px }
    .secondary { padding:12px 16px; border-radius:12px; background:#26324b; color:white }
    .players { display:flex; flex-direction:column; gap:8px }
    .player-row { display:flex; gap:8px }
    .player-row input { flex:1 }
    .remove { width:44px; border-radius:12px; background:#48243a; color:#ff91af }
    .chips { display:flex; flex-wrap:wrap; gap:8px }
    .chip { padding:10px 12px; border-radius:99px; background:#202b47; color:#dce5ff }
    .chip.active { background:#12445a; outline:1px solid var(--cyan); color:var(--cyan) }
    .title { font-size:25px; text-align:center; margin:8px 0 }
    .muted { color:#9ba8c7; text-align:center }
    .reveal { min-height:330px; display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center }
    .card-cover { font-size:85px }
    .role { color:var(--cyan); font-size:42px; margin:16px }
    .role.spy { color:var(--pink) }
    .timer { font-size:68px; text-align:center; font-weight:bold; color:var(--cyan); font-variant-numeric:tabular-nums }
    .timer.danger { color:var(--pink) }
    .actions { display:grid; grid-template-columns:1fr 1fr; gap:10px }
    .actions button { padding:14px; border-radius:12px }
    .vote-grid { display:grid; grid-template-columns:1fr 1fr; gap:8px }
    .vote-grid button { padding:13px 8px; border-radius:12px; background:#26324b; color:white }
    .winner { color:#ffd166; font-size:30px }
  </style>
</head>
<body>
<div class="app">
  <div id="setup">
    <h1 class="logo">برا <span>السالفة</span></h1>
    <div class="card">
      <label>أسماء اللاعبين</label>
      <div id="players" class="players"></div>
      <button class="secondary" id="addPlayer" style="margin-top:8px">+ إضافة لاعب</button>
    </div>
    <div class="card">
      <label>الفئات — اختر واحدة أو أكثر</label>
      <div id="categories" class="chips"></div>
      <label for="spyCount">عدد الجواسيس</label>
      <select id="spyCount"><option value="1">جاسوس واحد</option><option value="2">جاسوسين</option></select>
      <label for="minutes">مدة النقاش بالدقائق</label>
      <select id="minutes"><option value="3">3 دقائق</option><option value="5">5 دقائق</option><option value="7">7 دقائق</option></select>
    </div>
    <button class="primary" id="start">ابدأ اللعبة</button>
  </div>

  <div id="reveal" class="hidden">
    <h2 class="title" id="turnName"></h2>
    <div class="card reveal" id="revealCard">
      <div id="cover"><div class="card-cover">🕵️</div><p class="muted">اضغط للكشف</p></div>
      <div id="roleInfo" class="hidden">
        <div id="roleText" class="role"></div>
      </div>
    </div>
    <button class="primary" id="hideCard">أخفي البطاقة وتمريرها</button>
  </div>

  <div id="discussion" class="hidden">
    <h2 class="title">النقاش</h2>
    <div class="card"><div class="timer" id="timer"></div></div>
    <button class="primary" id="toVote">بدء التصويت</button>
  </div>

  <div id="vote" class="hidden">
    <h2 class="title">اختر المشتبه به</h2>
    <div class="card"><div id="voteGrid" class="vote-grid"></div></div>
  </div>

  <div id="guess" class="hidden">
    <h2 class="title">فرصة الجاسوس الأخيرة</h2>
    <p class="muted">اختر الكلمة السرية</p>
    <div class="card"><div id="guessGrid" class="vote-grid"></div></div>
  </div>

  <div id="result" class="hidden">
    <h2 class="title">النتيجة</h2>
    <div class="card" style="text-align:center">
      <div class="winner" id="winner"></div>
      <p id="resultText"></p>
      <p id="scores"></p>
    </div>
    <button class="primary" id="nextRound">جولة جديدة</button>
  </div>
</div>

<script>
const words = {
  "أكلات":["كبسة","شاورما","بيتزا","برجر","كسكس","مندي","فلافل","سمبوسة","برياني","منسف","فتة","حلوى"],
  "أماكن":["مطار","مستشفى","مدرسة","ملعب","شاطئ","مسجد","سوق","سينما","مطعم","حديقة","متحف","فندق"],
  "حيوانات":["أسد","نمر","فيل","زرافة","دب","قرد","ذئب","نسر","تمساح","حصان","دلفين","باندا"],
  "مسلسلات":["الدحيح","الهيبة","طاش ما طاش","باب الحارة","عائلة سيمبسون","لا كاسا دي بابيل","صراع العروش","فريندز","سكويربونو","الخوف الحلال","أثر الفراشة","رقم سري"],
  "دول":["السعودية","مصر","اليمن","الكويت","الإمارات","قطر","البحرين","الأردن","تركيا","اليابان","فرنسا","البرازيل"],
  "ألعاب فيديو":["ببجي","فورتنايت","فيفا","كلاش أوف كلانس","ماينكرافت","جراند ثفت أوتو","فالورانت","ماريو","سونيك","ريزدنت إيفل","تيمبولسكا","فري فاير"],
  "وظائف":["طبيب","مهندس","معلم","شرطي","طباخ","طيار","مبرمج","محامي","صحفي","فنان","حلاق","جندي"],
  "سينما":["الرسالة","الجوكر","أفاتار","تيتانيك","سبايدرمان","باتمان","توب جان","إنقاذ الجندي ريان","فيلم بينك بانثر","ذراع الشيطان","التكفير","عمر مختار"]
};

let players=[], spies=[], secret="", categories=[], revealIndex=0, scores={}, timerInterval, votes={};

function el(id){ return document.getElementById(id) }
function shuffle(a){ return [...a].sort(()=>Math.random()-.5) }
function screen(id){
  ["setup","reveal","discussion","vote","guess","result"].forEach(x=>el(x).classList.add("hidden"));
  el(id).classList.remove("hidden");
}

function addPlayer(name=""){
  const i=el("players").querySelectorAll(".player-row").length;
  if(i>=12)return;
  const row=document.createElement("div");
  row.className="player-row";
  row.innerHTML=`<input placeholder="لاعب ${i+1}" value="${name}" maxlength="20"><button class="remove" title="حذف">×</button>`;
  row.querySelector("button").onclick=()=>{ if(el("players").children.length>3) row.remove(); };
  el("players").appendChild(row);
}
for(let i=0;i<4;i++) addPlayer();

Object.keys(words).forEach(cat=>{
  const b=document.createElement("button");
  b.className="chip active";
  b.textContent=cat;
  b.onclick=()=>b.classList.toggle("active");
  el("categories").appendChild(b);
});

el("addPlayer").onclick=()=>addPlayer();

el("start").onclick=()=>{
  players=[...el("players").querySelectorAll("input")].map((x,i)=>x.value.trim()||`لاعب ${i+1}`);
  if(new Set(players).size!==players.length){ alert("يجب أن تكون أسماء اللاعبين مختلفة"); return; }
  if(players.length<3){ alert("الحد الأدنى 3 لاعبين"); return; }
  categories=[...el("categories").querySelectorAll(".chip.active")].map(x=>x.textContent);
  if(!categories.length){ alert("اختر فئة واحدة على الأقل"); return; }

  const pool=categories.flatMap(c=>words[c]);
  secret=pool[Math.floor(Math.random()*pool.length)];
  const count=Math.min(+el("spyCount").value, players.length-1);
  spies=shuffle(players).slice(0,count);
  players.forEach(p=>scores[p]??=0);
  revealIndex=0;
  showReveal();
};

function showReveal(){
  screen("reveal");
  el("turnName").textContent=`دور ${players[revealIndex]}`;
  el("cover").classList.remove("hidden");
  el("roleInfo").classList.add("hidden");
  el("hideCard").classList.add("hidden");
  el("revealCard").onclick=()=>{
    el("cover").classList.add("hidden");
    el("roleInfo").classList.remove("hidden");
    el("hideCard").classList.remove("hidden");
    const isSpy=spies.includes(players[revealIndex]);
    el("roleText").textContent=isSpy?"أنت الجاسوس":"الكلمة السرية";
    el("roleText").className=isSpy?"role spy":"role";
    if(!isSpy) el("roleInfo").insertAdjacentHTML("beforeend","");
  };
  if(!spies.includes(players[revealIndex])){
    el("revealCard").queryContent=secret;
  }
};

el("revealCard").addEventListener("click",()=>{
  if(el("roleInfo").classList.contains("hidden")) return;
  const isSpy=spies.includes(players[revealIndex]);
  if(!isSpy){
    if(!el("roleInfo").querySelector(".word")){
      const d=document.createElement("div"); d.className="word"; d.textContent=secret;
      d.style.cssText="font-size:34px;font-weight:bold";
      el("roleInfo").appendChild(d);
    }
  }else{
    el("roleText").textContent="أنت الجاسوس";
  }
});

el("hideCard").onclick=()=>{
  revealIndex++;
  if(revealIndex<players.length) showReveal();
  else startDiscussion();
};

function startDiscussion(){
  screen("discussion");
  let seconds=+el("minutes").value*60;
  clearInterval(timerInterval);
  updateTimer(seconds);
  timerInterval=setInterval(()=>{
    seconds--; updateTimer(seconds);
    if(seconds<=0){ clearInterval(timerInterval); alarm(); el("toVote").textContent="انتهى الوقت — تصويت"; }
  },1000);
}
function updateTimer(s){
  el("timer").textContent=`${String(Math.floor(s/60)).padStart(2,"0")}:${String(s%60).padStart(2,"0")}`;
  el("timer").classList.toggle("danger",s<=30);
}
function alarm(){
  try{const c=new AudioContext(),o=c.createOscillator(),g=c.createGain();o.connect(g);g.connect(c.destination);o.frequency.value=700;g.gain.value=.08;o.start();setTimeout(()=>o.stop(),400)}catch(e){}
}
el("toVote").onclick=()=>showVote();

function showVote(){
  clearInterval(timerInterval);
  screen("vote");
  el("voteGrid").innerHTML="";
  votes={};
  shuffle(players).forEach(p=>{
    const b=document.createElement("button"); b.textContent=p;
    b.onclick=()=>{
      votes[p]=(votes[p]||0)+1;
      if(Object.keys(votes).length===1){
        const winner=Object.entries(votes).sort((a,b)=>b[1]-a[1])[0][0];
        resolveVote(winner);
      }
    };
    el("voteGrid").appendChild(b);
  });
  // تصويت مبسط: أول اختيار ينهي التصويت
}
function resolveVote(selected){
  if(spies.includes(selected)){
    showGuess();
  }else{
    spies.forEach(p=>scores[p]=(scores[p]||0)+2);
    finish("فاز الجواسيس!","تم تصويت لاعب بريء.");
  }
}
function showGuess(){
  screen("guess");
  el("guessGrid").innerHTML="";
  const pool=[secret,...shuffle(categories.flatMap(c=>words[c])).filter(x=>x!==secret)];
  shuffle(pool.slice(0,6).concat([secret])).slice(0,6).forEach(word=>{
    const b=document.createElement("button");b.textContent=word;
    b.onclick=()=>{
      if(word===secret){
        spies.forEach(p=>scores[p]=(scores[p]||0)+3);
        finish("فاز الجاسوس!","خمن الكلمة السرية بشكل صحيح.");
      }else{
        players.filter(p=>!spies.includes(p)).forEach(p=>scores[p]=(scores[p]||0)+1);
        finish("فاز باقي اللاعبين!","خمن الجاسوس كلمة خاطئة.");
      }
    };
    el("guessGrid").appendChild(b);
  });
}
function finish(title,text){
  screen("result");
  el("winner").textContent=title;
  el("resultText").textContent=text+" الكلمة كانت: "+secret;
  el("scores").innerHTML=Object.entries(scores).sort((a,b)=>b[1]-a[1]).map(([n,p])=>`${n}: ${p} نقطة`).join("<br>");
}
el("nextRound").onclick=()=>{
  el("revealCard").onclick=null;
  location.reload();
};
</script>
</body>
</html>
