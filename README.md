<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>سماء النجوم البنفسجية</title>
<style>
*{box-sizing:border-box}
body{margin:0;min-height:100vh;overflow:hidden;font-family:Tahoma,Arial,sans-serif;color:#fff;background:radial-gradient(ellipse at 50% 100%,#4a176f 0%,#241044 48%,#09051c 100%)}
.sky{position:relative;width:100vw;height:100vh;overflow:hidden}
.stars-bg{position:absolute;inset:0;background-image:radial-gradient(2px 2px at 10% 20%,#fff 60%,transparent),radial-gradient(1px 1px at 30% 70%,#fff 60%,transparent),radial-gradient(2px 2px at 80% 25%,#fff 60%,transparent),radial-gradient(1px 1px at 65% 55%,#fff 60%,transparent),radial-gradient(1px 1px at 90% 80%,#fff 60%,transparent),radial-gradient(2px 2px at 45% 12%,#fff 60%,transparent);background-size:190px 170px;opacity:.8;animation:twinkle 3s infinite alternate}
@keyframes twinkle{to{opacity:.35}}
.login{position:absolute;z-index:5;inset:0;display:grid;place-items:center;background:#09051ccc;backdrop-filter:blur(8px)}
.login-card{width:min(88%,350px);padding:28px;border:1px solid #c69cff66;border-radius:22px;text-align:center;background:#251342dd;box-shadow:0 0 35px #b45cff44}
h1{font-size:24px;margin:0 0 12px;color:#f2d9ff}.login p{color:#e3cafa}
input{width:100%;padding:13px;border:1px solid #b98bdf;border-radius:12px;background:#160b2b;color:white;text-align:center;font-size:18px;outline:none}
button{margin-top:13px;padding:12px 24px;border:0;border-radius:12px;background:#d58bff;color:#29103c;font-weight:bold;font-size:16px;cursor:pointer}
#error{color:#ffb6d5;min-height:20px;font-size:13px}
h2{position:absolute;top:5%;width:100%;text-align:center;font-size:clamp(20px,4vw,30px);color:#f0d8ff;text-shadow:0 0 15px #cf8cff}
.constellation{position:absolute;width:min(90vw,560px);height:min(70vh,520px);left:50%;top:52%;transform:translate(-50%,-50%)}
svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
line{stroke:#d9b5ff;stroke-width:1.5;opacity:.72;filter:drop-shadow(0 0 5px #d7a0ff)}
.star{position:absolute;transform:translate(-50%,-50%);border:0;background:transparent;color:#e9d5ff;font-size:clamp(28px,6vw,43px);padding:4px;margin:0;text-shadow:0 0 12px #d49bff,0 0 25px #b46aff;transition:.25s;cursor:pointer}
.star.active{color:#ff8fc8;text-shadow:0 0 15px #ff7cbd,0 0 32px #ff5aaa;transform:translate(-50%,-50%) scale(1.25)}
.message{position:absolute;bottom:5%;left:50%;transform:translateX(-50%);width:min(88%,440px);padding:16px 20px;border:1px solid #d8a8ff66;border-radius:18px;background:#1c0e35eF;text-align:center;line-height:1.8;opacity:0;pointer-events:none;transition:.3s;box-shadow:0 0 25px #9c4bcb33}
.message.show{opacity:1}
@media(max-height:620px){.constellation{height:58vh}.message{bottom:2%;padding:9px}}
</style>
</head>
<body>
<div class="sky">
<div class="stars-bg"></div>
<div class="login" id="login">
 <div class="login-card">
  <h1>سماء النجوم البنفسجية ✨</h1>
  <p>اكتبي كلمة السر عشان تفتحي عالمنا الصغير</p>
  <input id="pass" type="password" placeholder="كلمة المرور">
  <button onclick="enter()">دخول</button>
  <div id="error"></div>
 </div>
</div>
<h2>اختار نجمتك واكتشف رسالتك 💜</h2>
<div class="constellation">
 <svg viewBox="0 0 560 520" preserveAspectRatio="none">
  <line x1="280" y1="55" x2="115" y2="145"/><line x1="115" y1="145" x2="75" y2="285"/>
  <line x1="75" y1="285" x2="185" y2="420"/><line x1="185" y1="420" x2="280" y2="470"/>
  <line x1="280" y1="470" x2="375" y2="420"/><line x1="375" y1="420" x2="485" y2="285"/>
  <line x1="485" y1="285" x2="445" y2="145"/><line x1="445" y1="145" x2="280" y2="55"/>
 </svg>
 <button class="star" style="left:50%;top:11%" onclick="showMsg(0,this)">★</button>
 <button class="star" style="left:21%;top:28%" onclick="showMsg(1,this)">★</button>
 <button class="star" style="left:13%;top:55%" onclick="showMsg(2,this)">★</button>
 <button class="star" style="left:33%;top:81%" onclick="showMsg(3,this)">★</button>
 <button class="star" style="left:50%;top:91%" onclick="showMsg(4,this)">★</button>
 <button class="star" style="left:67%;top:81%" onclick="showMsg(5,this)">★</button>
 <button class="star" style="left:87%;top:55%" onclick="showMsg(6,this)">★</button>
 <button class="star" style="left:79%;top:28%" onclick="showMsg(7,this)">★</button>
</div>
<div class="message" id="message"></div>
</div>
<script>
const messages=[
"إنت من أجمل الحاجات اللي حصلتلي 💗",
"بحبك أوي، وبحب وجودك في حياتي 😔✨",
"ليك مكانة مميزة عندي، محدش يقدر ياخدها 💕",
"وأتمنى دايمًا أشوفك مبسوط وكويس 🥹",
"ويا رب نتجوز ونفضل سوا يا عمري ❣️",
"دي نجمتك، خليها تفكرك إنك غالي عليا يا حياتي 🌟",
"هفضل أحبك دايمًا، وعمري ما هبعد عنك 💋",
"ربنا يخليك ليا وتفضل معايا دايمًا يا بسبوستي 😋💗"
];
function enter(){
 const p=document.getElementById('pass').value;
 if(p==='1234'){document.getElementById('login').style.display='none'}
 else{document.getElementById('error').textContent='كلمة المرور مش صحيحة، جربي تاني'}
}
function showMsg(i,el){
 document.querySelectorAll('.star').forEach(s=>s.classList.remove('active'));
 el.classList.add('active');
 const box=document.getElementById('message');
 box.textContent=messages[i];box.classList.add('show');
}
document.getElementById('pass').addEventListener('keydown',e=>{if(e.key==='Enter')enter()});
</script>
</body>
</html>
