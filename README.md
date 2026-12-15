
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#041b36">
<title>ATLANTIS</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
/* ===== GAME ROOM ===== */

.game-room {
  display:none;
  padding:16px;
  animation:pageIn .25s ease both;
}
.game-room.active {display:block}

.game-top {
  display:flex;
  align-items:center;
  gap:12px;
  margin-bottom:16px;
}
.back-button {
  width:42px;height:42px;
  border:1px solid var(--line);
  border-radius:14px;
  background:var(--panel);
  font-size:19px;
}
.game-heading {font-size:21px;font-weight:950}
.game-subtitle {font-size:10px;color:var(--muted);margin-top:4px}
.game-board {
  padding:17px;
  border:1px solid var(--line);
  border-radius:23px;
  background:
    radial-gradient(circle at 50% 0%,rgba(69,232,245,.10),transparent 55%),
    linear-gradient(145deg,rgba(30,43,98,.92),rgba(17,19,57,.96));
  box-shadow:var(--shadow);
}
.game-display {
  min-height:170px;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:9px;
  margin-bottom:15px;
  border:1px solid rgba(69,232,245,.14);
  border-radius:18px;
  background:rgba(5,9,30,.55);
  text-align:center;
}
.game-display-value {
  color:var(--gold);
  font-size:46px;
  font-weight:1000;
  text-shadow:0 0 25px rgba(244,202,118,.24);
}
.game-display-caption {
  color:var(--muted);
  font-size:11px;
}
.game-controls {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:10px;
}
.game-label {
  display:block;
  margin-bottom:7px;
  color:var(--muted);
  font-size:10px;
  font-weight:800;
}
.game-input {
  width:100%;
  padding:13px;
  border:1px solid var(--line);
  border-radius:12px;
  outline:none;
  color:var(--pearl);
  background:rgba(4,8,27,.7);
}
.game-input:focus {border-color:var(--cyan)}
.game-action {
  width:100%;
  padding:14px;
  margin-top:12px;
  border:1px solid rgba(244,202,118,.4);
  border-radius:13px;
  color:#21183e;
  background:linear-gradient(110deg,#F4CA76,#ffe7a9);
  font-size:13px;
  font-weight:1000;
}
.game-action.secondary {
  color:var(--cyan);
  border-color:rgba(69,232,245,.3);
  background:rgba(69,232,245,.08);
}
.game-action.danger {
  color:white;
  border-color:rgba(255,113,140,.4);
  background:rgba(255,113,140,.16);
}
.game-message {
  min-height:37px;
  display:flex;
  align-items:center;
  justify-content:center;
  margin-top:12px;
  padding:8px;
  border-radius:11px;
  color:var(--muted);
  background:rgba(255,255,255,.035);
  text-align:center;
  font-size:11px;
}
.game-message.success {color:var(--green)}
.game-message.fail {color:var(--red)}
.game-history {
  display:flex;
  flex-wrap:wrap;
  gap:7px;
  margin-top:12px;
}
.history-chip {
  padding:7px 10px;
  border:1px solid var(--line);
  border-radius:9px;
  color:var(--cyan);
  background:rgba(69,232,245,.06);
  font-size:10px;
  font-weight:850;
}
.crash-graph {
  width:100%;
  height:110px;
  position:relative;
  overflow:hidden;
  border-bottom:1px solid rgba(69,232,245,.3);
  background:repeating-linear-gradient(0deg,transparent 0 26px,rgba(69,232,245,.06) 27px),
    repeating-linear-gradient(90deg,transparent 0 35px,rgba(69,232,245,.05) 36px);
}
.crash-line {
  position:absolute;
  inset:0;
  width:100%;
  height:100%;
}
.plinko-board {
  display:flex;
  flex-direction:column;
  align-items:center;
  gap:8px;
  padding:14px 3px;
  overflow:hidden;
}
.plinko-row {
  display:flex;
  justify-content:center;
  gap:clamp(7px,2.4vw,14px);
}
.plinko-peg {
  width:7px;height:7px;
  border-radius:50%;
  background:var(--cyan);
  box-shadow:0 0 8px rgba(69,232,245,.65);
}
.plinko-ball {
  width:16px;height:16px;
  border-radius:50%;
  background:var(--gold);
  box-shadow:0 0 18px var(--gold);
  transition:transform .18s ease;
}
.plinko-slots {
  display:flex;
  justify-content:center;
  gap:3px;
  margin-top:10px;
}
.plinko-slot {
  flex:1;
  max-width:42px;
  padding:8px 1px;
  border-radius:6px;
  background:rgba(166,123,255,.18);
  color:var(--pearl);
  text-align:center;
  font-size:9px;
  font-weight:900;
}
.plinko-slot.hit {
  outline:2px solid var(--gold);
  background:rgba(244,202,118,.28);
}
.slot-reels {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:8px;
  width:100%;
  padding:12px;
}
.slot-reel {
  height:85px;
  display:grid;
  place-items:center;
  border:1px solid rgba(244,202,118,.28);
  border-radius:15px;
  background:linear-gradient(180deg,#17275c,#30205b);
  font-size:43px;
  box-shadow:inset 0 0 18px rgba(0,0,0,.25);
}
.slot-reel.spinning {
  animation:reelShake .12s linear infinite;
}
@keyframes reelShake {
  0%{transform:translateY(-3px)}
  50%{transform:translateY(3px)}
  100%{transform:translateY(-3px)}
}
.mines-grid {
  display:grid;
  grid-template-columns:repeat(5,minmax(0,1fr));
  gap:7px;
  width:100%;
}
.mine-cell {
  aspect-ratio:1;
  border:1px solid rgba(69,232,245,.24);
  border-radius:11px;
  background:linear-gradient(145deg,#263d83,#211b55);
  font-size:23px;
  box-shadow:inset 0 0 12px rgba(0,0,0,.15);
}
.mine-cell.open-safe {
  border-color:rgba(109,230,176,.4);
  background:rgba(109,230,176,.13);
}
.mine-cell.open-bomb {
  border-color:rgba(255,113,140,.5);
  background:rgba(255,113,140,.18);
}
.mine-cell:disabled {opacity:1}
@media(max-width:350px) {
  .game-board{padding:12px}
  .mine-cell{font-size:19px}
}

*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;color:#eafaff;
 font-family:Arial,sans-serif;
 background:radial-gradient(circle at 50% 0%,#12618a,#062b50 48%,#031329);
 padding:20px 16px 35px;
}
.app{max-width:480px;margin:auto}
header{display:flex;justify-content:space-between;align-items:center}
.logo{font-size:29px;font-weight:900;letter-spacing:4px;color:#75f5ed}
.tag{color:#f5d47c;border:1px solid #b78e43;border-radius:20px;padding:7px 12px;font-size:11px}
.hero{text-align:center;padding:35px 10px 24px}
.crown{font-size:43px}
h1{font-size:35px;letter-spacing:5px;margin:8px 0;color:#f7d98b}
.subtitle{color:#a7dce9;font-size:13px}
.panel{
 background:linear-gradient(145deg,#104c70,#082b4d);
 border:1px solid #3986a0;border-radius:22px;
 padding:22px;margin:16px 0;
 box-shadow:0 12px 30px #00101e80;
}
.small{font-size:11px;letter-spacing:2px;color:#a8dce8}
.balance{font-size:39px;font-weight:900;color:#ffdf91;margin:12px 0}
.note{font-size:11px;color:#a9d2dc}
.section{font-size:18px;color:#f7d98b;margin:25px 3px 12px}
.bonus{text-align:center}
.chest{font-size:62px;margin:10px}
button{
 width:100%;border:0;border-radius:14px;padding:16px;
 background:linear-gradient(90deg,#f3d17b,#ffe8a7);
 color:#17324b;font-size:15px;font-weight:900;
}
button:disabled{opacity:.55}
.cards{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.card{
 background:linear-gradient(145deg,#105477,#082847);
 border:1px solid #347a96;border-radius:18px;
 padding:18px 12px;text-align:center;min-height:125px;
}
.card .emoji{font-size:34px}
.card strong{display:block;margin-top:9px;color:#f6d98e}
.card span{font-size:11px;color:#a8dce8}
.footer{text-align:center;color:#8ebdce;font-size:11px;margin-top:25px;line-height:1.6}
</style>
</head>
<body>
<div class="app">
<header>
 <div class="logo">ATLANTIS</div>
 <div class="tag">✦ V2 ✦</div>
</header>

<div class="hero">
 <div class="crown">👑</div>
 <h1>ATLANTIS</h1>
 <div class="subtitle">ТАЙНЫ ЗАТОНУВШЕГО ГОРОДА</div>
</div>

<div class="panel">
 <div class="small">ТВОЙ ВИРТУАЛЬНЫЙ БАЛАНС</div>
 <div class="balance" id="balance">10 000</div>
 <div class="note">Виртуальные очки ATLANTIS · Не являются деньгами</div>
</div>

<div class="section">🎁 Ежедневный сундук</div>
<div class="panel bonus">
 <div class="chest">🧰</div>
 <div style="color:#ffdf91;font-size:21px;font-weight:bold">+500 очков</div>
 <p class="subtitle">Заглядывай за сокровищами каждый день!</p>
 <button id="bonusButton" onclick="claimBonus()">ЗАБРАТЬ БОНУС</button>
 <div class="note" id="bonusMessage" style="margin-top:13px"></div>
</div>

<div class="section">🌊 Мир ATLANTIS</div>
<div class="cards">
 <div class="card">
  <div class="emoji">💎</div>
  <strong>Сокровища</strong>
  <span>Скоро открытие</span>
 </div>
 <div class="card">
  <div class="emoji">🎮</div>
  <strong>Игры</strong>
  <span>Скоро открытие</span>
 </div>
 <div class="card">
  <div class="emoji">🗺️</div>
  <strong>Задания</strong>
  <span>Скоро открытие</span>
 </div>
 <div class="card">
  <div class="emoji">🏆</div>
  <strong>Профиль</strong>
  <span>Скоро открытие</span>
 </div>
</div>

<div class="footer">
 ✦ ДОБРО ПОЖАЛОВАТЬ В ATLANTIS ✦<br>
 Все очки виртуальные и не имеют денежной стоимости.
</div>
</div>

<script>
const tg = window.Telegram?.WebApp;
if(tg){tg.ready();tg.expand();}

let balance = Number(localStorage.getItem("atlantis_balance"));
if(!Number.isFinite(balance) || balance < 0) balance = 10000;

let lastBonus = localStorage.getItem("atlantis_bonus_date");

function today(){
 return new Date().toLocaleDateString("en-CA");
}
function render(){
 document.getElementById("balance").textContent =
 balance.toLocaleString("ru-RU");
 const claimed = lastBonus === today();
 const btn = document.getElementById("bonusButton");
 btn.disabled = claimed;
 btn.textContent = claimed ? "БОНУС УЖЕ ПОЛУЧЕН" : "ЗАБРАТЬ БОНУС";
 document.getElementById("bonusMessage").textContent =
 claimed ? "Возвращайся завтра за новым бонусом!" : "Твой сундук уже ждёт!";
}
function claimBonus(){
 if(lastBonus === today()) return;
 balance += 500;
 lastBonus = today();
 localStorage.setItem("atlantis_balance",String(balance));
 localStorage.setItem("atlantis_bonus_date",lastBonus);
 render();
}
render();
</script>
</body>
</html>

<section class="game-room" id="gameRoom">
  <div class="game-top">
    <button class="back-button" onclick="closeGame()">←</button>
    <div>
      <div class="game-heading" id="gameTitle">Игровой зал</div>
      <div class="game-subtitle">RUBAP CASINO · ATLANTIS</div>
    </div>
  </div>

  <div class="game-board">
    <div id="gameContent"></div>
  </div>

  <div class="notice">
    Игра ведётся на виртуальные монеты. Результаты этой версии генерируются локально в браузере.
  </div>
</section>

/* =========================================
   PLAYABLE GAME ENGINE
========================================= */

let activeGame = null;
let gameBusy = false;
let gameRound = null;
let crashTimer = null;
let crashStarted = 0;
let crashStopAt = 0;
let crashMultiplier = 1;
let mineState = null;

const GAME_CONFIG = {
  crash:{name:"Crash",icon:"🚀"},
  plinko:{name:"Plinko",icon:"🔮"},
  slots:{name:"Slots",icon:"🎰"},
  mines:{name:"Mines",icon:"💎"}
};

function randomInt(min,max) {
  return Math.floor(Math.random()*(max-min+1))+min;
}

function randomFloat(min,max) {
  return Math.random()*(max-min)+min;
}

function gameContent() {
  return document.getElementById("gameContent");
}

function setGameMessage(message,type="") {
  const element=document.getElementById("gameMessage");
  if(!element)return;
  element.textContent=message;
  element.className="game-message "+type;
}

function gameBalanceRefresh() {
  document.getElementById("topBalance").textContent=
    formatNumber(state.balance);
  document.getElementById("profileBalance").textContent=
    formatNumber(state.balance)+" ✦";
}

function gameBetValue() {
  const input=document.getElementById("gameBet");
  if(!input)return 0;
  return Math.floor(Number(input.value));
}

function validateBet() {
  const bet=gameBetValue();
  if(!Number.isFinite(bet)||bet<1) {
    showToast("Минимальная ставка — 1 монета");
    return 0;
  }
  if(bet>state.balance) {
    showToast("Недостаточно монет");
    return 0;
  }
  return bet;
}

function recordGameRound(name,bet,payout,result) {
  state.gamesPlayed++;
  if(payout>bet)state.wins++;
  if(payout>0) {
    state.balance+=Math.floor(payout);
    addHistory("earn",payout,"Выплата: "+name);
  }
  addHistory("game",bet,name+" — "+result);
  addXP(5);
  saveState();
  renderAll();
  gameBalanceRefresh();
}

function beginGameRound(bet,name) {
  if(gameBusy)return false;
  if(!spend(bet,"Ставка: "+name))return false;
  gameBusy=true;
  return true;
}

function finishGameRound() {
  gameBusy=false;
  gameRound=null;
  saveState();
  renderAll();
}

function closeGame() {
  if(gameBusy) {
    showToast("Сначала заверши текущий раунд");
    return;
  }
  clearInterval(crashTimer);
  activeGame=null;
  document.getElementById("gameRoom").classList.remove("active");
  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  document.getElementById("page-games").classList.add("active");
  document.querySelectorAll(".nav-button").forEach(b=>{
    b.classList.toggle("active",b.dataset.page==="games");
  });
  currentPage="games";
  renderAll();
}

function openGame(id) {
  if(!GAME_CONFIG[id]) {
    showToast("Этот игровой модуль появится в следующей части");
    return;
  }
  if(gameBusy) {
    showToast("Заверши текущий раунд");
    return;
  }

  activeGame=id;
  clearInterval(crashTimer);

  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  document.querySelectorAll(".nav-button").forEach(b=>b.classList.remove("active"));
  document.getElementById("gameRoom").classList.add("active");
  document.getElementById("gameTitle").textContent=GAME_CONFIG[id].name;

  renderGameScreen();
  window.scrollTo({top:0,behavior:"smooth"});
}

function renderGameScreen() {
  if(activeGame==="crash")renderCrash();
  if(activeGame==="plinko")renderPlinko();
  if(activeGame==="slots")renderSlots();
  if(activeGame==="mines")renderMines();
}

function betControls(defaultBet=25) {
  return `
    <div>
      <label class="game-label" for="gameBet">СТАВКА · ВИРТУАЛНЫЕ МОНЕТЫ</label>
      <input class="game-input" id="gameBet" type="number"
        min="1" max="${state.balance}" step="1"
        value="${Math.min(defaultBet,Math.max(1,state.balance))}">
    </div>
    <div>
      <label class="game-label">ТВОЙ БАЛАНС</label>
      <div class="game-input" style="color:var(--gold)">
        ${formatNumber(state.balance)} ✦
      </div>
    </div>
  `;
}

/* =========================================
   CRASH
========================================= */

function renderCrash() {
  gameContent().innerHTML=`
    <div class="game-display">
      <div class="game-display-caption">ТЕКУЩИЙ МНОЖИТЕЛЬ</div>
      <div class="game-display-value" id="crashValue">1.00x</div>
      <div class="crash-graph">
        <svg class="crash-line" viewBox="0 0 320 110" preserveAspectRatio="none">
          <polyline id="crashPolyline" points="0,105"
            fill="none" stroke="#45E8F5" stroke-width="3"/>
        </svg>
      </div>
    </div>
    <div class="game-controls">${betControls(25)}</div>
    <button class="game-action" id="crashStart" onclick="startCrash()">НАЧАТЬ РАУНД</button>
    <button class="game-action secondary" id="crashCashout"
      onclick="cashoutCrash()" style="display:none">ЗАБРАТЬ ВЫИГРЫШ</button>
    <div class="game-message" id="gameMessage">Сделай ставку и запусти раунд.</div>
    <div class="game-history" id="crashHistory"></div>
  `;
  renderCrashHistory();
}

let crashHistory=[];

function renderCrashHistory() {
  const el=document.getElementById("crashHistory");
  if(!el)return;
  el.innerHTML=crashHistory.map(v=>
    `<span class="history-chip">${v.toFixed(2)}x</span>`
  ).join("");
}

function startCrash() {
  const bet=validateBet();
  if(!bet||!beginGameRound(bet,"Crash"))return;

  crashStarted=Date.now();
  crashMultiplier=1;
  crashStopAt=randomFloat(1.05,7.5);

  document.getElementById("crashStart").style.display="none";
  document.getElementById("crashCashout").style.display="block";
  setGameMessage("Раунд идёт! Забери выигрыш до остановки.");

  const poly=document.getElementById("crashPolyline");
  const value=document.getElementById("crashValue");

  crashTimer=setInterval(()=>{
    const elapsed=(Date.now()-crashStarted)/1000;
    crashMultiplier=Math.exp(elapsed*0.23);
    value.textContent=crashMultiplier.toFixed(2)+"x";

    const x=Math.min(315,elapsed*34);
    const y=Math.max(5,105-Math.log(crashMultiplier)*32);
    const old=poly.getAttribute("points");
    poly.setAttribute("points",old+" "+x+","+y);

    if(crashMultiplier>=crashStopAt) {
      endCrashLoss();
    }
  },70);
}

function cashoutCrash() {
  if(!gameBusy||activeGame!=="crash")return;
  clearInterval(crashTimer);

  if(crashMultiplier>=crashStopAt) {
    endCrashLoss();
    return;
  }

  const bet=gameRoundBet();
  const payout=Math.floor(bet*crashMultiplier);

  crashHistory.unshift(crashStopAt);
  crashHistory=crashHistory.slice(0,8);

  recordGameRound("Crash",bet,payout,
    "Забрал на "+crashMultiplier.toFixed(2)+"x");

  setGameMessage(
    "Ты забрал "+formatNumber(payout)+" монет · "+crashMultiplier.toFixed(2)+"x",
    "success"
  );

  finishGameRound();
  showCrashButtons();
}

function gameRoundBet() {
  return gameRound ? gameRound.bet : lastBet;
}

let lastBet=0;

/* Ставка сохраняется отдельно для расчёта раунда. */
const originalBeginGameRound=beginGameRound;
beginGameRound=function(bet,name) {
  const ok=originalBeginGameRound(bet,name);
  if(ok) {
    lastBet=bet;
    gameRound={bet,name};
  }
  return ok;
};

function endCrashLoss() {
  if(!gameBusy)return;
  clearInterval(crashTimer);

  const bet=gameRoundBet();
  crashHistory.unshift(crashStopAt);
  crashHistory=crashHistory.slice(0,8);

  recordGameRound("Crash",bet,0,
    "Краш на "+crashStopAt.toFixed(2)+"x");

  document.getElementById("crashValue").textContent=
    crashStopAt.toFixed(2)+"x";

  setGameMessage(
    "Краш! Множитель остановился на "+crashStopAt.toFixed(2)+"x. Ставка потеряна.",
    "fail"
  );

  finishGameRound();
  showCrashButtons();
}

function showCrashButtons() {
  const start=document.getElementById("crashStart");
  const cash=document.getElementById("crashCashout");
  if(start)start.style.display="block";
  if(cash)cash.style.display="none";
}

/* =========================================
   PLINKO
========================================= */

function renderPlinko() {
  gameContent().innerHTML=`
    <div class="game-display" style="min-height:290px">
      <div class="game-display-caption">ПОЛЕ PLINKO · 8 РЯДОВ</div>
      <div class="plinko-board" id="plinkoBoard"></div>
      <div class="plinko-slots" id="plinkoSlots"></div>
    </div>
    <div class="game-controls">
      ${betControls(25)}
      <div>
        <label class="game-label">СЛОЖНОСТЬ</label>
        <select class="game-input" id="plinkoRisk">
          <option value="low">Низкая</option>
          <option value="medium" selected>Средняя</option>
          <option value="high">Высокая</option>
        </select>
      </div>
    </div>
    <button class="game-action" id="plinkoStart" onclick="startPlinko()">БРОСИТЬ ШАР</button>
    <div class="game-message" id="gameMessage">Шар пройдёт восемь рядов и попадёт в один из слотов.</div>
  `;
  drawPlinkoBoard();
}

const PLINKO_MULTIPLIERS={
  low:[5,2,1.5,1.2,1,1.2,1.5,2,5],
  medium:[12,3,1.8,1.1,0.5,1.1,1.8,3,12],
  high:[25,5,2,0.5,0.2,0.5,2,5,25]
};

function drawPlinkoBoard() {
  const board=document.getElementById("plinkoBoard");
  const slots=document.getElementById("plinkoSlots");
  if(!board||!slots)return;

  board.innerHTML="";
  for(let row=0;row<8;row++) {
    const line=document.createElement("div");
    line.className="plinko-row";
    for(let i=0;i<=row;i++) {
      const peg=document.createElement("span");
      peg.className="plinko-peg";
      line.appendChild(peg);
    }
    board.appendChild(line);
  }

  slots.innerHTML=PLINKO_MULTIPLIERS.medium.map((v,i)=>
    `<div class="plinko-slot" id="plinkoSlot${i}">${v}x</div>`
  ).join("");
}

async function startPlinko() {
  if(gameBusy)return;
  const bet=validateBet();
  if(!bet||!beginGameRound(bet,"Plinko"))return;

  const risk=document.getElementById("plinkoRisk").value;
  const multipliers=PLINKO_MULTIPLIERS[risk];

  document.getElementById("plinkoStart").disabled=true;
  setGameMessage("Шар начинает движение...");

  let position=0;
  const path=[];
  for(let i=0;i<8;i++) {
    const direction=Math.random()<0.5?0:1;
    path.push(direction);
    position+=direction;
  }

  const ball=document.createElement("div");
  ball.className="plinko-ball";
  ball.id="plinkoBall";
  document.getElementById("plinkoBoard").prepend(ball);

  for(let i=0;i<path.length;i++) {
    await new Promise(resolve=>setTimeout(resolve,220));
    ball.style.transform=
      `translate(${(position*0)+((path.slice(0,i+1).reduce((a,b)=>a+b,0)-i/2)*15)}px,${(i+1)*3}px)`;
  }

  const payout=Math.floor(bet*multipliers[position]);
  document.getElementById("plinkoSlot"+position).classList.add("hit");

  recordGameRound("Plinko",bet,payout,
    "Слот "+position+" · "+multipliers[position]+"x");

  setGameMessage(
    "Слот "+position+" · "+multipliers[position]+"x · выплата "+formatNumber(payout)+" ✦",
    payout>bet?"success":""
  );

  finishGameRound();
  document.getElementById("plinkoStart").disabled=false;
}

/* =========================================
   SLOTS
========================================= */

const SLOT_SYMBOLS=[
  {icon:"🍒",weight:30},
  {icon:"🍋",weight:25},
  {icon:"🔱",weight:18},
  {icon:"💎",weight:13},
  {icon:"👑",weight:9},
  {icon:"🐉",weight:5}
];

function weightedSymbol() {
  const total=SLOT_SYMBOLS.reduce((s,v)=>s+v.weight,0);
  let roll=Math.random()*total;
  for(const item of SLOT_SYMBOLS) {
    roll-=item.weight;
    if(roll<=0)return item.icon;
  }
  return SLOT_SYMBOLS[0].icon;
}

function renderSlots() {
  gameContent().innerHTML=`
    <div class="game-display">
      <div class="game-display-caption">ATLANTIS REELS</div>
      <div class="slot-reels">
        <div class="slot-reel" id="reel0">🍒</div>
        <div class="slot-reel" id="reel1">💎</div>
        <div class="slot-reel" id="reel2">👑</div>
      </div>
      <div class="game-display-caption">СОБЕРИ КОМБИНАЦИЮ</div>
    </div>
    <div class="game-controls">${betControls(25)}</div>
    <button class="game-action" id="slotsStart" onclick="spinSlots()">ВРАЩАТЬ БАРАБАНЫ</button>
    <div class="game-message" id="gameMessage">Три одинаковых символа дают выплату.</div>
    <div class="notice">
      Три вишни: 2x · три лимона: 3x · три трезубца: 5x · три алмаза: 10x · три короны: 20x · три дракона: 50x.
    </div>
  `;
}

function slotPayout(symbols,bet) {
  if(symbols.every(s=>s===symbols[0])) {
    const pay={
      "🍒":2,
      "🍋":3,
      "🔱":5,
      "💎":10,
      "👑":20,
      "🐉":50
    };
    return bet*pay[symbols[0]];
  }
  if(symbols.filter(s=>s==="💎").length===2)return bet;
  return 0;
}

async function spinSlots() {
  if(gameBusy)return;
  const bet=validateBet();
  if(!bet||!beginGameRound(bet,"Slots"))return;

  document.getElementById("slotsStart").disabled=true;

  /* Итог выбирается до начала анимации. */
  const result=[
    weightedSymbol(),
    weightedSymbol(),
    weightedSymbol()
  ];

  const reels=[0,1,2];

  reels.forEach(index=>{
    document.getElementById("reel"+index).classList.add("spinning");
  });

  for(let i=0;i<3;i++) {
    await new Promise(resolve=>setTimeout(resolve,650));
    const reel=document.getElementById("reel"+i);
    reel.textContent=result[i];
    reel.classList.remove("spinning");
  }

  const payout=slotPayout(result,bet);

  recordGameRound("Slots",bet,payout,
    result.join(" "));

  setGameMessage(
    payout>bet
      ?"ПОБЕДА! Выплата "+formatNumber(payout)+" ✦"
      :payout===bet
        ?"Возврат ставки."
        :"Комбинация не выиграла. Попробуй ещё раз.",
    payout>bet?"success":""
  );

  finishGameRound();
  document.getElementById("slotsStart").disabled=false;
}

/* =========================================
   MINES
========================================= */

function renderMines() {
  gameContent().innerHTML=`
    <div class="game-display" style="min-height:100px">
      <div class="game-display-caption">ТВОЙ ТЕКУЩИЙ МНОЖИТЕЛЬ</div>
      <div class="game-display-value" id="minesMultiplier">1.00x</div>
      <div class="game-display-caption" id="minesSafeCount">Открыто безопасных клеток: 0</div>
    </div>
    <div class="game-controls">
      ${betControls(25)}
      <div>
        <label class="game-label">КОЛИЧЕСТВО МИН</label>
        <select class="game-input" id="mineCount">
          <option value="3">3 мины</option>
          <option value="5" selected>5 мин</option>
          <option value="8">8 мин</option>
          <option value="10">10 мин</option>
          <option value="15">15 мин</option>
          <option value="20">20 мин</option>
        </select>
      </div>
    </div>
    <div class="mines-grid" id="minesGrid" style="margin-top:14px"></div>
    <button class="game-action" id="minesStart" onclick="startMines()">НАЧАТЬ ИГРУ</button>
    <button class="game-action secondary" id="minesCashout"
      onclick="cashoutMines()" style="display:none">ЗАБРАТЬ ВЫИГРЫШ</button>
    <div class="game-message" id="gameMessage">Выбери количество мин и начни раунд.</div>
  `;
  drawMineGrid();
}

function drawMineGrid() {
  const grid=document.getElementById("minesGrid");
  if(!grid)return;

  grid.innerHTML=Array.from({length:25},(_,i)=>
    `<button class="mine-cell" id="mine${i}" onclick="pickMine(${i})" disabled>?</button>`
  ).join("");
}

function startMines() {
  if(gameBusy)return;
  const bet=validateBet();
  if(!bet||!beginGameRound(bet,"Mines"))return;

  const count=Number(document.getElementById("mineCount").value);
  const bombs=new Set();

  while(bombs.size<count) {
    bombs.add(randomInt(0,24));
  }

  mineState={
    bet,
    bombs,
    opened:new Set(),
    count,
    active:true
  };

  drawMineGrid();

  for(let i=0;i<25;i++) {
    document.getElementById("mine"+i).disabled=false;
  }

  document.getElementById("minesStart").style.display="none";
  document.getElementById("minesCashout").style.display="block";
  setGameMessage("Раунд начался. Выбирай клетки!");
}

function minesMultiplier() {
  if(!mineState)return 1;

  const safeTotal=25-mineState.count;
  const opened=mineState.opened.size;

  let probability=1;
  for(let i=0;i<opened;i++) {
    probability*=(safeTotal-i)/(25-i);
  }

  if(probability<=0)return 0;

  return 0.96/probability;
}

function pickMine(index) {
  if(!mineState||!mineState.active)return;
  if(mineState.opened.has(index))return;

  const cell=document.getElementById("mine"+index);

  if(mineState.bombs.has(index)) {
    cell.textContent="💣";
    cell.classList.add("open-bomb");
    mineState.active=false;

    mineState.bombs.forEach(b=>{
      const target=document.getElementById("mine"+b);
      if(target) {
        target.textContent="💣";
        target.classList.add("open-bomb");
        target.disabled=true;
      }
    });

    recordGameRound("Mines",mineState.bet,0,"Попалась мина");

    setGameMessage("Мина! Ставка потеряна. Попробуй ещё раз.","fail");
    finishGameRound();
    showMinesButtons();
    return;
  }

  mineState.opened.add(index);
  cell.textContent="💎";
  cell.classList.add("open-safe");
  cell.disabled=true;

  const multiplier=minesMultiplier();

  document.getElementById("minesMultiplier").textContent=
    multiplier.toFixed(2)+"x";

  document.getElementById("minesSafeCount").textContent=
    "Открыто безопасных клеток: "+mineState.opened.size;

  setGameMessage(
    "Безопасно! Текущая выплата: "+
    formatNumber(mineState.bet*multiplier)+" ✦",
    "success"
  );

  if(mineState.opened.size===25-mineState.count) {
    cashoutMines();
  }
}

function cashoutMines() {
  if(!mineState||!mineState.active)return;

  const payout=Math.floor(
    mineState.bet*minesMultiplier()
  );

  mineState.active=false;

  recordGameRound(
    "Mines",
    mineState.bet,
    payout,
    "Забрано после "+mineState.opened.size+" клеток"
  );

  mineState.bombs.forEach(b=>{
    const cell=document.getElementById("mine"+b);
    if(cell) {
      cell.textContent="💣";
      cell.classList.add("open-bomb");
      cell.disabled=true;
    }
  });

  setGameMessage(
    "Забрано "+formatNumber(payout)+" монет!",
    "success"
  );

  finishGameRound();
  showMinesButtons();
}

function showMinesButtons() {
  const start=document.getElementById("minesStart");
  const cash=document.getElementById("minesCashout");
  if(start)start.style.display="block";
  if(cash)cash.style.display="none";
  mineState=null;
}

/* =========================================
   CASE ENGINE — WEIGHTED DROP
========================================= */

function chooseWeightedRarity(weights) {
  const entries=Object.entries(weights);
  const total=entries.reduce((sum,item)=>sum+item[1],0);
  let roll=Math.random()*total;

  for(const [rarity,weight] of entries) {
    roll-=weight;
    if(roll<=0)return rarity;
  }
  return entries[entries.length-1][0];
}

function openCase(caseId) {
  if(gameBusy)return;

  const item=CASES.find(entry=>entry.id===caseId);
  if(!item)return;

  if(!spend(item.cost,"Открытие кейса: "+item.name))return;

  const rarity=chooseWeightedRarity(item.weights);
  const pool=GIFTS.filter(gift=>gift.rarity===rarity);

  if(!pool.length) {
    showToast("Ошибка таблицы наград");
    earn(item.cost,"Возврат за ошибку кейса");
    return;
  }

  const selected=pool[randomInt(0,pool.length-1)];
  addGift(selected.id,item.name);

  showToast(
    "Выпал "+selected.name+" · "+selected.rarity
  );

  renderAll();
}

/* =========================================
   SAFETY: CLEANUP
========================================= */

window.addEventListener("pagehide",()=>{
  clearInterval(crashTimer);
});

