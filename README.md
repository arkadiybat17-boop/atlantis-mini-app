
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#041b36">
<title>ATLANTIS</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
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
