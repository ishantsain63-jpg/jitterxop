<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#ffe8ef">
<title>Jhalak's World ♡</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,600;1,700&display=swap');
:root{--pink:#e94f88;--deep:#b83d70;--pale:#fff4f6;--ink:#80556b}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:linear-gradient(135deg,#fff8f6,#ffe8ef 55%,#fff0f5);color:var(--ink);font-family:'DM Sans',sans-serif;overflow-x:hidden}
header{position:sticky;top:0;z-index:10;display:flex;justify-content:space-between;align-items:center;padding:14px clamp(16px,5vw,54px);background:#fff9f5eF;backdrop-filter:blur(12px);border-bottom:1px solid #f7dce6}
.brand{font-family:'Playfair Display',serif;font-size:22px;color:var(--deep)}button{font:inherit;cursor:pointer;border:0}
.music,.btn{background:#f9dce8;color:var(--deep);padding:13px 19px;border-radius:30px;font-weight:700;box-shadow:0 7px 20px #d65c8b20}
.hero{min-height:88vh;display:grid;place-items:center;text-align:center;padding:55px 20px 70px;position:relative;overflow:hidden}
.hero-inner{max-width:760px;position:relative;z-index:1}.bigheart{font-size:100px;line-height:1;filter:drop-shadow(0 12px 12px #dc5c9238);animation:pulse 1.8s infinite}
.kicker{letter-spacing:5px;font-size:11px;font-weight:700;color:#bd6c8e;margin:30px 0}
h1{font:italic 700 clamp(48px,10vw,88px)/1.1 'Playfair Display',serif;color:#c94c7d;margin:16px 0}
.hero p{font-size:clamp(16px,3vw,20px);line-height:1.8;max-width:620px;margin:22px auto 30px}
.btn{background:linear-gradient(110deg,#f37da7,#d94380);color:white;padding:16px 28px;box-shadow:0 12px 26px #d9438033}
.float{position:absolute;font-size:35px;animation:float 6s ease-in-out infinite;opacity:.9}.f1{left:8%;top:22%}.f2{right:9%;top:25%;animation-delay:1s}.f3{left:12%;bottom:16%;animation-delay:2s}.f4{right:12%;bottom:13%;animation-delay:3s}
section{padding:64px 18px;max-width:1050px;margin:auto}.section-title{text-align:center;font:700 clamp(30px,6vw,46px) 'Playfair Display',serif;color:#c94c7d;margin:0 0 12px}.sub{text-align:center;margin:0 auto 32px;max-width:620px;line-height:1.7}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:14px}.gift{background:#fffafc;border:1px solid #f5d6e2;border-radius:22px;padding:22px 12px;text-align:center;box-shadow:0 9px 24px #a84b6b0d;transition:.2s}.gift:active{transform:scale(.96)}.gift span{display:block;font-size:37px;margin-bottom:10px}.gift b{font-size:14px}
.panel{background:#fffafc;border:1px solid #f4d8e3;border-radius:25px;padding:25px;box-shadow:0 12px 30px #a84b6b12;text-align:center}
.actions{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-top:18px}.soft{background:#f8e4eb;color:#a94370;padding:12px 18px;border-radius:22px;font-weight:700}
.reasons{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}.reason{background:#fff9fb;border-radius:18px;padding:18px;border:1px solid #f5dce5}
footer{text-align:center;padding:35px 15px 55px;color:#a46c83}.modal{position:fixed;inset:0;background:#38172977;display:none;place-items:center;padding:20px;z-index:20}.modal.show{display:grid}.modal-card{background:#fff8fb;border-radius:26px;padding:30px;max-width:440px;width:100%;text-align:center;box-shadow:0 20px 70px #38172944}.modal-card .emoji{font-size:58px}.modal-card h3{font:700 30px 'Playfair Display',serif;color:#c94c7d}.close{margin-top:18px;background:#f5dce7;color:#a94370;border-radius:22px;padding:11px 20px}
#toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%) translateY(100px);background:#9e3e69;color:white;padding:12px 20px;border-radius:25px;z-index:30;transition:.3s;max-width:90%;text-align:center}#toast.show{transform:translateX(-50%) translateY(0)}
@keyframes pulse{50%{transform:scale(1.09)}}@keyframes float{0%,100%{transform:translateY(0) rotate(-8deg)}50%{transform:translateY(-24px) rotate(8deg)}}
@media(min-width:700px){.grid{grid-template-columns:repeat(5,1fr)}}
</style>
</head>
<body>
<header><div class="brand">♡ Jhalak's World</div><button class="music" id="musicBtn">♫ Play Music</button></header>
<main>
<section class="hero">
<div class="float f1">🧸</div><div class="float f2">🌷</div><div class="float f3">🦋</div><div class="float f4">💌</div>
<div class="hero-inner"><div class="bigheart">💗</div><div class="kicker">A WORLD MADE JUST FOR YOU</div>
<h1>Hey Madam Ji!</h1>
<p>Aapke liye kuch banaya hai... Nahi nahi, koi normal gift nahi hai 😂 Thoda sa effort lagaya hai toh poora explore zaroor karna. 🥺</p>
<button class="btn" onclick="document.querySelector('#gifts').scrollIntoView({behavior:'smooth'})">Chalo andar chalte hain 💗</button>
<p style="font-size:13px;margin-top:42px">Made by Yash · Especially for Jhalak ♡</p></div></section>

<section id="gifts"><h2 class="section-title">Aapke liye chhote chhote gifts 🎁</h2><p class="sub">Har gift ko tap karna... har ek ke andar ek chhota sa message chhupa hai.</p><div class="grid" id="giftGrid"></div></section>

<section><h2 class="section-title">Ek chhota sa quiz? 💞</h2><p class="sub">Dekhte hain Madam Ji kitna sahi guess karti hain!</p>
<div class="panel"><h3 id="quizQ">Yash ne ye website kis ke liye banayi?</h3><div class="actions"><button class="soft" onclick="answer(true)">Mere liye obviously 😌</button><button class="soft" onclick="answer(false)">Pata nahi 😂</button></div><p id="quizResult" aria-live="polite"></p></div></section>

<section><h2 class="section-title">Kuch baatein jo kehni thi 💌</h2><p class="sub">Kabhi kabhi simple si baatein bhi special hoti hain.</p><div class="reasons">
<div class="reason">🌸 Aapki smile mere din ko better bana deti hai.</div><div class="reason">🧸 Aapke saath normal moments bhi yaad reh jaate hain.</div><div class="reason">✨ Aap jaisi hain, waise hi special hain.</div><div class="reason">💗 Aapki chhoti chhoti baatein bhi matter karti hain.</div><div class="reason">🦋 Aapke saath hasi mazaak ka alag hi scene hai.</div><div class="reason">💌 Bas itna ki aap meri life ka ek pyaara hissa hain.</div>
</div></section>

<section><div class="panel"><div style="font-size:50px">🎀</div><h2 class="section-title">Secret message</h2><p id="secret">Madam Ji, aapke liye ek last surprise hai...</p><button class="btn" onclick="secretMessage()">Open my message 💗</button></div></section>
</main>
<footer>Made with lots of effort, a little coding, and warm wishes ♡<br>Yash → Jhalak</footer>
<div class="modal" id="modal" onclick="if(event.target===this)closeModal()"><div class="modal-card"><div class="emoji" id="modalEmoji">🎁</div><h3 id="modalTitle">A gift for you</h3><p id="modalText"></p><button class="close" onclick="closeModal()">Awww, close ♡</button></div></div>
<div id="toast"></div>
<script>
const gifts=[
['🧸','Virtual teddy','Ye teddy aapke paas physically nahi aa sakta, par iska message hai: take care of yourself, Madam Ji!'],
['🌷','A flower','Ek flower aapke liye, kyunki aapke din mein thodi aur freshness honi chahiye.'],
['💌','A tiny letter','Dear Jhalak, thank you for being a lovely part of my days.'],
['🍫','Chocolate','Virtual chocolate hai... asli wali kabhi mil gayi toh bonus!'],
['🦋','Butterfly wish','Aapke har naye din mein kuch beautiful ho.'],
['⭐','A little star','Aap apne goals ke liye hamesha shine karti raho.'],
['🎀','Pretty bow','Aaj ka reminder: aap special ho. Bas.'],
['☁️','Cloud hug','Jab din tiring ho, thoda rest lena.'],
['🌙','Moonlight','Aapki nights peaceful aur dreams sweet hon.'],
['💗','Pink heart','No long speech. Bas ek heart, specially for you.'],
['🧁','Cupcake','Aaj khud ko thoda treat dena mat bhoolna.'],
['🎧','Music break','Ek favourite song lagao aur thoda enjoy karo.'],
['🌈','Rainbow','Har difficult day ke baad better days bhi aate hain.'],
['🐻','Teddy hug','Sending a cute virtual teddy hug.'],
['🪄','Magic wish','Aapki ek wish aaj zaroor poori ho.'],
['📸','Memory frame','Cute moments ko save karte rehna.'],
['🍓','Strawberry','Sweetness level: Madam Ji.'],
['🕊️','Peace','Aapko hamesha sukoon aur khushi mile.'],
['💎','A gem','Aapki individuality hi aapki special baat hai.'],
['🎉','Tiny celebration','Aaj kisi chhoti si win ko celebrate karna.']
];
const grid=document.getElementById('giftGrid');
gifts.forEach((g,i)=>{let b=document.createElement('button');b.className='gift';b.innerHTML=`<span>${g[0]}</span><b>${g[1]}</b>`;b.onclick=()=>openGift(i);grid.appendChild(b)});
function openGift(i){document.getElementById('modalEmoji').textContent=gifts[i][0];document.getElementById('modalTitle').textContent=gifts[i][1];document.getElementById('modalText').textContent=gifts[i][2];document.getElementById('modal').classList.add('show')}
function closeModal(){document.getElementById('modal').classList.remove('show')}
function answer(ok){document.getElementById('quizResult').textContent=ok?'Bilkul sahi! Ye poori website aapke liye hi hai 😂💗':'Hahaha hint: naam Jhalak hai aur website ka title bhi dekho 😭💗';toast(ok?'Correct answer! 🎉':'Ek aur try karo 😄')}
function secretMessage(){document.getElementById('secret').textContent='Jhalak, main bas chahta hoon ki aap hamesha khush raho, apne dreams poore karo, aur kabhi ye mat bhoolna ki aap important ho. Thank you for being you. — Yash ♡';toast('A little message, just for you 💌')}
function toast(t){let el=document.getElementById('toast');el.textContent=t;el.classList.add('show');setTimeout(()=>el.classList.remove('show'),2400)}
// Original synthesized chime; tap required by iPhone browser audio rules.
let ctx=null,osc=null,playing=false,timer=null;
function playMelody(){if(!ctx)ctx=new (window.AudioContext||window.webkitAudioContext)();let notes=[523.25,659.25,783.99,659.25,587.33,698.46,880,698.46];let i=0;function note(){if(!playing)return;let o=ctx.createOscillator(),g=ctx.createGain();o.type='sine';o.frequency.value=notes[i%notes.length];g.gain.setValueAtTime(.0001,ctx.currentTime);g.gain.exponentialRampToValueAtTime(.07,ctx.currentTime+.04);g.gain.exponentialRampToValueAtTime(.0001,ctx.currentTime+.42);o.connect(g);g.connect(ctx.destination);o.start();o.stop(ctx.currentTime+.44);i++;timer=setTimeout(note,480)}note()}
document.getElementById('musicBtn').onclick=async()=>{if(!ctx)ctx=new (window.AudioContext||window.webkitAudioContext)();if(ctx.state==='suspended')await ctx.resume();playing=!playing;document.getElementById('musicBtn').textContent=playing?'♫ Pause Music':'♫ Play Music';if(playing)playMelody();else clearTimeout(timer)};
</script>
</body>
</html>
