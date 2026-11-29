<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>الجاسوس</title>
<style>
  body{font-family:Tahoma,system-ui,sans-serif;background:#111827;color:#f9fafb;margin:0;padding:16px}
  .card{background:#1f2937;border-radius:12px;padding:16px;margin:12px auto;max-width:520px}
  button{background:#6366f1;color:#fff;border:0;border-radius:8px;padding:12px 16px;cursor:pointer;margin:4px;font-size:1rem}
  button:disabled{opacity:.5;cursor:not-allowed}
  input,select{padding:10px;border-radius:8px;border:1px solid #374151;background:#111827;color:#fff;width:100%;box-sizing:border-box;margin:4px 0;font-size:1rem}
  .hidden{display:none!important}
  #chat{height:220px;overflow-y:auto;background:#111827;padding:8px;border-radius:8px;font-size:.95rem}
  .reveal{background:#be123c;user-select:none;touch-action:none;width:100%;font-size:1.1rem}
  .secret{font-size:2rem;font-weight:bold;text-align:center;padding:24px;min-height:80px}
  .timer{font-size:2.5rem;text-align:center;font-variant-numeric:tabular-nums}
  ul{padding-right:20px}
</style>
</head>
<body>

<!-- الشاشة الرئيسية -->
<div id="home" class="card">
  <h2>الجاسوس</h2>
  <input id="name" placeholder="اسمك" maxlength="20">
  <input id="code" placeholder="كود الغرفة (للانضمام)" maxlength="6">
  <div class="row">
    <button onclick="createRoom()">إنشاء غرفة</button>
    <button onclick="joinRoom()">انضمام</button>
  </div>
</div>

<!-- شاشة اللعبة -->
<div id="game" class="hidden">
  <div class="card">
    <p>كود الغرفة: <b id="roomCode"></b></p>
    <p style="word-break:break-all;font-size:.85rem" id="shareLink"></p>
    <button onclick="copyLink()">نسخ الرابط</button>
    <h3>اللاعبون</h3>
    <ul id="players"></ul>
  </div>

  <!-- اللوبي -->
  <div id="lobbyPanel" class="card hidden">
    <div id="hostLobby" class="hidden">
      <label>الفئة</label>
      <select id="category"></select>
      <label>مدة الجولة (بالثواني)</label>
      <input id="duration" type="number" value="300" min="60" max="1800">
      <button id="startBtn" onclick="startGame()">ابدأ اللعبة</button>
    </div>
    <p id="lobbyWait">بانتظار المضيف لبدء اللعبة...</p>
  </div>

  <!-- اللعب: الدور + المؤقت -->
  <div id="playPanel" class="card hidden">
    <div class="timer" id="timer">--:--</div>
    <p>اضغط مع الاستمرار لإظهار دورك، واتركه لإخفائه:</p>
    <button class="reveal" onpointerdown="showSecret(true)" onpointerup="showSecret(false)" onpointerleave="showSecret(false)">اضغط مطولاً لرؤية دورك</button>
    <div id="secretBox" class="secret hidden"></div>
    <button id="voteStartBtn" class="hidden" onclick="startVoting()">بدء التصويت</button>
  </div>

  <!-- التصويت -->
  <div id="votePanel" class="card hidden">
    <h3>صوّت على الجاسوس</h3>
    <div id="voteButtons"></div>
    <p id="voteStatus"></p>
  </div>

  <!-- النتيجة -->
  <div id="resultPanel" class="card hidden">
    <h3>النتيجة</h3>
    <p id="resultText"></p>
    <button id="againBtn" class="hidden" onclick="resetGame()">لعبة جديدة</button>
  </div>

  <!-- الشات -->
  <div class="card">
    <div id="chat"></div>
    <div class="row">
      <input id="msg" placeholder="اكتب رسالة..." maxlength="200" onkeydown="if(event.key==='Enter')sendMsg()">
      <button onclick="sendMsg()">إرسال</button>
    </div>
  </div>
</div>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<script>
// ضع إعدادات مشروعك من Firebase هنا
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT",
  appId: "YOUR_APP_ID"
};
firebase.initializeApp(firebaseConfig);
const db = firebase.database();
const auth = firebase.auth();
const $ = id => document.getElementById(id);

const WORDS = {
  "أماكن": ["مستشفى","مطار","سوق","مدرسة","مكتبة","شاطئ","حديقة","فندق","مسجد","ملعب"],
  "طعام": ["كبسة","شاورما","فلافل","مندي","حمص","بيتزا","كنافة","معكرونة","لقيمات","مطبق"],
  "حيوانات": ["أسد","زرافة","بطريق","قرد","جمل","دولفين","نسر","قطة","فيل","ثعلب"],
  "مهن": ["طبيب","مهندس","طيار","معلم","طباخ","شرطي","رسام","سباك","صيدلي","مصور"],
  "رياضة": ["كرة القدم","سباحة","تنس","ملاكمة","شطرنج","تزلج","جمباز","كرة السلة","فروسية","رماية"]
};

let uid = null, myName = "", code = null, room = null, secret = null;
let finalizing = false, tickInterval = null, unsubscribers = [];

Object.keys(WORDS).forEach(c => $('category').add(new Option(c, c)));

auth.onAuthStateChanged(u => {
  if (u) {
    uid = u.uid;
    const p = new URLSearchParams(location.search).get('room');
    if (p) $('code').value = p.toUpperCase();
  } else {
    auth.signInAnonymously();
  }
});

const roomRef = () => db.ref('rooms/' + code);

function genCode() {
  const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  let c = '';
  for (let i = 0; i < 6; i++) c += chars[Math.floor(Math.random() * chars.length)];
  return c;
}

async function createRoom() {
  myName = $('name').value.trim();
  if (!myName) return alert('أدخل اسمك');
  code = genCode();
  await roomRef().set({
    host: uid, status: 'lobby', category: 'أماكن', duration: 300,
    players: { [uid]: { name: myName, score: 0 } }, createdAt: Date.now()
  });
  enterRoom();
}

async function joinRoom() {
  myName = $('name').value.trim();
  const c = $('code').value.trim().toUpperCase();
  if (!myName || !c) return alert('أدخل اسمك وكود الغرفة');
  const d = (await db.ref('rooms/' + c).once('value')).val();
  if (!d) return alert('الغرفة غير موجودة');
  if (d.status !== 'lobby' && !(d.players && d.players[uid])) return alert('اللعبة بدأت بالفعل');
  code = c;
  await roomRef().child('players/' + uid).update({ name: myName, score: d.players?.[uid]?.score || 0 });
  enterRoom();
}

function enterRoom() {
  $('home').classList.add('hidden');
  $('game').classList.remove('hidden');
  $('roomCode').textContent = code;
  $('shareLink').textContent = `${location.origin}${location.pathname}?room=${code}`;

  const r = roomRef();
  const onRoom = r.on('value', s => render(s.val()));
  const onChat = r.child('chat').limitToLast(100).on('child_added', s => addMsg(s.val()));
  const sRef = db.ref(`secrets/${code}/${uid}`);
  const onSecret = sRef.on('value', s => { secret = s.val(); renderSecret(); });
  unsubscribers.push(() => r.off('value', onRoom), () => r.child('chat').off('child_added', onChat), () => sRef.off('value', onSecret));
  tickInterval = setInterval(tick, 1000);
}

function copyLink() {
  navigator.clipboard.writeText($('shareLink').textContent);
  alert('تم نسخ الرابط');
}

// ---------- الشات ----------
function sendMsg() {
  const t = $('msg').value.trim();
  if (!t) return;
  roomRef().child('chat').push({ uid, name: myName, text: t, at: Date.now() });
  $('msg').value = '';
}

function addMsg(m) {
  const div = document.createElement('div');
  const b = document.createElement('b');
  b.textContent = m.name + ': ';
  div.appendChild(b);
  div.appendChild(document.createTextNode(m.text));
  $('chat').appendChild(div);
  $('chat').scrollTop = $('chat').scrollHeight;
}

// ---------- بدء اللعبة (المضيف) ----------
async function startGame() {
  const d = room;
  const ids = Object.keys(d.players);
  if (ids.length < 3) return alert('تحتاج 3 لاعبين على الأقل');
  const list = WORDS[$('category').value];
  const word = list[Math.floor(Math.random() * list.length)];
  const spyId = ids[Math.floor(Math.random() * ids.length)];
  const dur = Math.min(1800, Math.max(60, parseInt($('duration').value) || 300));

  const updates = {};
  ids.forEach(id => {
    updates[`secrets/${code}/${id}`] = id === spyId ? { role: 'spy' } : { role: 'civ', word };
  });
  updates[`hostKeys/${code}`] = { spyId, word };
  updates[`rooms/${code}/category`] = $('category').value;
  updates[`rooms/${code}/duration`] = dur;
  updates[`rooms/${code}/status`] = 'playing';
  updates[`rooms/${code}/roundEndsAt`] = Date.now() + dur * 1000;
  updates[`rooms/${code}/votes`] = null;
  updates[`rooms/${code}/result`] = null;
  await db.ref().update(updates);
}

async function startVoting() {
  await roomRef().update({ status: 'voting', votes: null });
}

async function vote(targetId) {
  await roomRef().child('votes/' + uid).set(targetId);
}

// ---------- الحساب والنقاط (المضيف) ----------
async function finalize(d) {
  if (finalizing) return;
  finalizing = true;
  try {
    const hk = (await db.ref(`hostKeys/${code}`).once('value')).val();
    const ids = Object.keys(d.players);
    const counts = {};
    Object.values(d.votes || {}).forEach(t => counts[t] = (counts[t] || 0) + 1);
    const max = Math.max(0, ...Object.values(counts));
    const top = Object.keys(counts).filter(k => counts[k] === max);
    const accused = top.length === 1 ? top[0] : null;
    const caught = accused === hk.spyId;

    const upd = {};
    ids.forEach(id => {
      let s = d.players[id].score || 0;
      if (caught && id !== hk.spyId) s += 1;      // الأبرياء يكسبون عند كشف الجاسوس
      if (!caught && id === hk.spyId) s += 2;     // الجاسوس يكسب إذا نجا
      upd[`rooms/${code}/players/${id}/score`] = s;
    });
    upd[`rooms/${code}/result`] = {
      accused, caught, word: hk.word,
      spyName: d.players[hk.spyId]?.name || '؟',
      accusedName: accused ? (d.players[accused]?.name || '؟') : null
    };
    upd[`rooms/${code}/status`] = 'ended';
    await db.ref().update(upd);
  } finally {
    finalizing = false;
  }
}

async function resetGame() {
  await roomRef().update({ status: 'lobby', votes: null, result: null, roundEndsAt: null });
}

// ---------- المؤقت ----------
function tick() {
  if (!room || room.status !== 'playing') { $('timer').textContent = '--:--'; return; }
  const left = Math.max(0, Math.floor((room.roundEndsAt - Date.now()) / 1000));
  $('timer').textContent = `${String(Math.floor(left / 60)).padStart(2, '0')}:${String(left % 60).padStart(2, '0')}`;
  if (left === 0 && room.host === uid) startVoting();
}

// ---------- إظهار الدور بخصوصية ----------
function showSecret(show) {
  const box = $('secretBox');
  if (!show) { box.classList.add('hidden'); return; }
  if (!secret) return;
  box.textContent = secret.role === 'spy' ? 'أنت الجاسوس!' : secret.word;
  box.classList.remove('hidden');
}

function renderSecret() {
  if (!room || room.status !== 'playing') $('secretBox').classList.add('hidden');
}

// ---------- العرض ----------
function render(d) {
  if (!d) { alert('تم إغلاق الغرفة'); location.reload(); return; }
  room = d;
  const isHost = d.host === uid;
  const ids = Object.keys(d.players || {});

  $('players').innerHTML = '';
  ids.forEach(id => {
    const p = d.players[id];
    const li = document.createElement('li');
    li.textContent = `${p.name} — ${p.score || 0} نقطة` + (id === d.host ? ' (المضيف)' : '') + (id === uid ? ' (أنت)' : '');
    $('players').appendChild(li);
  });

  ['lobbyPanel', 'playPanel', 'votePanel', 'resultPanel'].forEach(x => $(x).classList.add('hidden'));
  $('hostLobby').classList.toggle('hidden', !isHost);
  $('lobbyWait').classList.toggle('hidden', isHost);

  if (d.status === 'lobby') {
    $('lobbyPanel').classList.remove('hidden');
    $('category').value = d.category || 'أماكن';
    $('secretBox').classList.add('hidden');
  }

  if (d.status === 'playing') {
    $('playPanel').classList.remove('hidden');
    $('voteStartBtn').classList.toggle('hidden', !isHost);
    renderSecret();
  }

  if (d.status === 'voting') {
    $('votePanel').classList.remove('hidden');
    $('secretBox').classList.add('hidden');
    const myVote = (d.votes || {})[uid];
    const voted = Object.keys(d.votes || {}).length;
    $('voteButtons').innerHTML = '';
    ids.filter(id => id !== uid).forEach(id => {
      const b = document.createElement('button');
      b.textContent = d.players[id].name;
      b.disabled = !!myVote;
      b.onclick = () => vote(id);
      $('voteButtons').appendChild(b);
    });
    $('voteStatus').textContent = myVote ? `تم التصويت. (${voted}/${ids.length})` : `(${voted}/${ids.length}) صوّتوا`;
    if (isHost && voted >= ids.length) finalize(d);
  }

  if (d.status === 'ended' && d.result) {
    $('resultPanel').classList.remove('hidden');
    const r = d.result;
    let txt = r.accusedName
      ? `تم اتهام: ${r.accusedName}. `
      : 'تعادل في الأصوات، لم يُتهم أحد. ';
    txt += r.caught ? `الجاسوس كان ${r.spyName} وتم كشفه! ` : `الجاسوس كان ${r.spyName} ونجا! `;
    txt += `الكلمة السرية: ${r.word}`;
    $('resultText').textContent = txt;
    $('againBtn').classList.toggle('hidden', !isHost);
  }
}
</script>
</body>
</html>
