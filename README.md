[<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>LastLife Network</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
font-family:Tahoma,Arial,sans-serif;
background:#050505;
color:#fff;
overflow-x:hidden
}

body:before{
content:"";
position:fixed;
inset:0;
z-index:-3;
background:
radial-gradient(circle at 50% 10%,rgba(255,0,0,.25),transparent 32%),
radial-gradient(circle at 10% 80%,rgba(150,0,0,.18),transparent 28%),
#050505
}

body:after{
content:"";
position:fixed;
inset:0;
z-index:-2;
opacity:.045;
background-image:
linear-gradient(#ff0000 1px,transparent 1px),
linear-gradient(90deg,#ff0000 1px,transparent 1px);
background-size:50px 50px
}

nav{
position:fixed;
top:0;
left:0;
width:100%;
height:70px;
z-index:1000;
padding:0 7%;
display:flex;
align-items:center;
justify-content:space-between;
background:rgba(3,3,3,.92);
backdrop-filter:blur(15px);
border-bottom:1px solid #350000
}

.logo{
font-size:26px;
font-weight:900;
color:#ff2020;
text-shadow:0 0 18px red
}

.links a{
color:#aaa;
text-decoration:none;
margin:0 7px;
transition:.3s
}

.links a:hover{color:#ff2222}

.menu{
display:none;
font-size:28px;
cursor:pointer
}

.hero{
min-height:100vh;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
padding:110px 20px 60px
}

.badge{
display:inline-block;
padding:9px 18px;
border:1px solid #800000;
border-radius:30px;
background:#190000;
color:#ff5555;
margin-bottom:20px
}

.hero h1{
font-size:clamp(65px,13vw,135px);
line-height:1;
letter-spacing:-6px;
text-shadow:0 0 12px red,0 0 40px #900,0 0 90px #400
}

.hero h1 span{color:#ff2222}

.hero p{
max-width:700px;
margin:25px auto;
color:#999;
font-size:18px;
line-height:2
}

.btn{
display:inline-block;
padding:15px 28px;
margin:6px;
border:0;
border-radius:10px;
color:#fff;
font-weight:bold;
text-decoration:none;
cursor:pointer;
transition:.3s
}

.btn:hover{
transform:translateY(-4px);
box-shadow:0 10px 30px #650000
}

.red{
background:linear-gradient(135deg,#ff1515,#800000)
}

.dark{
background:#111;
border:1px solid #333
}

section{padding:90px 7%}

.title{
text-align:center;
margin-bottom:45px
}

.title h2{
font-size:38px;
margin-bottom:12px
}

.title span{color:#ff2929}
.title p{color:#777}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:22px
}

.card,.rank{
padding:30px 25px;
text-align:center;
background:linear-gradient(145deg,#171717,#080808);
border:1px solid #292929;
border-radius:18px;
transition:.4s
}

.card:hover,.rank:hover{
transform:translateY(-8px);
border-color:#d00000;
box-shadow:0 15px 40px #390000
}

.icon{
font-size:45px;
margin-bottom:15px
}

.card h3{margin-bottom:12px}
.card p{color:#777;line-height:1.8}

.shop{
background:rgba(20,0,0,.45);
border-top:1px solid #250000;
border-bottom:1px solid #250000
}

.rank h3{
font-size:30px;
color:#ff3030
}

.price{
font-size:27px;
font-weight:bold;
margin:18px 0
}

.rank ul{
list-style:none;
color:#999;
line-height:2.1;
margin-bottom:20px
}

.buy{
width:100%;
padding:14px;
border:0;
border-radius:9px;
background:linear-gradient(135deg,#ff1818,#850000);
color:white;
font-size:16px;
font-weight:bold;
cursor:pointer;
transition:.3s
}

.buy:hover{
transform:scale(1.03);
box-shadow:0 0 25px #900
}

/* PAYMENT */

.payment{
display:none;
max-width:700px;
margin:45px auto 0;
padding:30px;
background:#0d0d0d;
border:1px solid #760000;
border-radius:20px;
box-shadow:0 0 45px #300000
}

.payment.active{
display:block;
animation:showPayment .35s ease
}

@keyframes showPayment{
from{
opacity:0;
transform:translateY(20px) scale(.97)
}
to{
opacity:1;
transform:translateY(0) scale(1)
}
}

.payment h3{
font-size:24px;
color:#ff3030;
margin-bottom:15px
}

.amount{
color:#aaa;
margin-bottom:20px
}

.amount b{color:#ff3333}

.bank{
padding:22px;
text-align:center;
background:#180000;
border:1px dashed #b00000;
border-radius:14px;
margin:18px 0
}

.owner{
color:#aaa;
margin-bottom:12px
}

.owner b{color:#ff5555}

.cardNumber{
direction:ltr;
font-size:22px;
letter-spacing:2px;
color:#ff5555;
margin:15px 0
}

.smallBtn{
padding:11px 18px;
background:#292929;
color:#fff;
border:0;
border-radius:8px;
cursor:pointer
}

.steps{
padding:20px;
background:#160000;
border:1px solid #4e0000;
border-radius:14px;
color:#aaa;
line-height:2;
margin-bottom:18px
}

.steps h4{
color:#ff3030;
margin-bottom:8px
}

.supportName{
color:#ff4444;
direction:ltr;
display:inline-block
}

.input{
width:100%;
padding:14px;
margin:6px 0;
background:#151515;
color:#fff;
border:1px solid #333;
border-radius:8px;
outline:none
}

.input:focus{border-color:#e00000}

.success{
display:none;
margin-top:18px;
padding:18px;
background:#09200f;
border:1px solid #15953c;
border-radius:12px;
color:#59ff8d;
line-height:2
}

.success.show{display:block}

/* COMMENTS */

.commentsSection{
background:rgba(10,0,0,.5);
border-top:1px solid #250000
}

.commentBox{
max-width:800px;
margin:auto
}

.writeComment{
background:#101010;
padding:25px;
border:1px solid #400000;
border-radius:18px;
margin-bottom:30px
}

.comment{
background:linear-gradient(145deg,#151515,#090909);
border:1px solid #292929;
border-radius:15px;
padding:20px;
margin:12px 0
}

.commentHeader{
display:flex;
justify-content:space-between;
margin-bottom:12px
}

.username{
font-weight:bold;
color:#ff3636
}

.commentText{
color:#bbb;
line-height:1.9;
margin-bottom:15px
}

.likeButton{
background:#191919;
border:1px solid #333;
border-radius:30px;
padding:8px 15px;
color:#aaa;
cursor:pointer
}

.likeButton.liked{
color:#ff3030;
border-color:#900;
background:#250000
}

/* SUPPORT */

.supportBox{
max-width:600px;
margin:auto;
padding:35px;
text-align:center;
background:linear-gradient(145deg,#161616,#080808);
border:1px solid #650000;
border-radius:22px
}

.supportBox p{
color:#888;
line-height:2
}

.supportId{
display:inline-block;
direction:ltr;
color:#ff4444;
background:#250000;
padding:7px 13px;
border-radius:8px;
font-weight:bold;
margin:7px
}

/* INFO */

.infoBox{
max-width:700px;
margin:auto;
padding:25px;
text-align:center;
background:#101010;
border:1px solid #450000;
border-radius:18px;
color:#aaa;
line-height:2
}

.channel{
color:#ff4444;
font-weight:bold;
direction:ltr;
display:inline-block
}

/* FOOTER */

footer{
padding:35px 20px;
text-align:center;
background:#030303;
border-top:1px solid #222;
color:#666
}

footer b{color:#ff2222}

@media(max-width:700px){

nav{padding:0 20px}

.links{
display:none;
position:absolute;
top:70px;
right:0;
width:100%;
background:#080808;
padding:15px;
text-align:center
}

.links.active{display:block}

.links a{
display:block;
padding:12px
}

.menu{display:block}

section{padding:70px 20px}

.hero h1{letter-spacing:-4px}

}
</style>
</head>

<body>

<nav>

<div class="logo">🩸 LASTLIFE</div>

<div class="links" id="links">
<a href="#home">خانه</a>
<a href="#features">ویژگی‌ها</a>
<a href="#shop">فروشگاه</a>
<a href="#comments">نظرات</a>
<a href="#support">پشتیبانی</a>
</div>

<div class="menu" onclick="toggleMenu()">☰</div>

</nav>

<!-- HERO -->

<div class="hero" id="home">

<div>

<div class="badge">⚔️ Minecraft LifeSteal Network</div>

<h1>LAST<span>LIFE</span></h1>

<p>
قلب بقیه را بگیر، قدرتمند شو و
در دنیای LastLife به قوی‌ترین بازیکن تبدیل شو.
</p>

<a href="#shop" class="btn red">🛒 فروشگاه رنک</a>

</div>

</div>

<!-- FEATURES -->

<section id="features">

<div class="title">
<h2>ویژگی‌های <span>LastLife</span></h2>
<p>یک تجربه متفاوت از LifeSteal</p>
</div>

<div class="grid">

<div class="card">
<div class="icon">❤️</div>
<h3>سیستم قلب</h3>
<p>با شکست دادن بازیکنان قلب آنها را به دست بیاور.</p>
</div>

<div class="card">
<div class="icon">⚔️</div>
<h3>PVP</h3>
<p>با بازیکنان مبارزه کن و قدرتت را ثابت کن.</p>
</div>

<div class="card">
<div class="icon">💰</div>
<h3>اقتصاد</h3>
<p>پول جمع کن و در سرور پیشرفت کن.</p>
</div>

<div class="card">
<div class="icon">🏆</div>
<h3>رقابت</h3>
<p>در رویدادها شرکت کن و جایزه بگیر.</p>
</div>

</div>

</section>

<!-- SHOP -->

<section class="shop" id="shop">

<div class="title">
<h2>🛒 فروشگاه <span>رنک‌ها</span></h2>
<p>رنک موردنظر خودت را انتخاب کن</p>
</div>

<div class="grid">

<div class="rank">
<h3>VIP</h3>

<div class="price">۲۹,۰۰۰ تومان</div>

<ul>
<li>✓ تگ VIP</li>
<li>✓ دسترسی Fly</li>
<li>✓ ۲۵۰ سکه</li>
<li>✓ کیت VIP</li>
</ul>

<button class="buy"
onclick="chooseRank('VIP','۲۹,۰۰۰')">
خرید VIP
</button>
</div>


<div class="rank">
<h3>VIP+</h3>

<div class="price">۳۹,۰۰۰ تومان</div>

<ul>
<li>✓ تگ VIP+</li>
<li>✓ امکانات بیشتر</li>
<li>✓ ۷۵۰ سکه</li>
<li>✓ کیت VIP+</li>
</ul>

<button class="buy"
onclick="chooseRank('VIP+','۳۹,۰۰۰')">
خرید VIP+
</button>
</div>


<div class="rank">
<h3>MVP</h3>

<div class="price">۴۹,۰۰۰ تومان</div>

<ul>
<li>✓ تگ MVP</li>
<li>✓ امکانات ویژه</li>
<li>✓ ۱۵۰۰ سکه</li>
<li>✓ کیت MVP</li>
</ul>

<button class="buy"
onclick="chooseRank('MVP','۴۹,۰۰۰')">
خرید MVP
</button>
</div>

</div>


<!-- PAYMENT -->

<div class="payment" id="payment">

<h3>
💳 خرید رنک <span id="rankName"></span>
</h3>

<div class="amount">
مبلغ قابل پرداخت:
<b id="rankPrice"></b> تومان
</div>

<div class="bank">

<div class="owner">
صاحب کارت:
<b>امیر محمد بانگی</b>
</div>

<div class="cardNumber" id="cardDisplay">
شماره کارت را وارد کنید
</div>

<button class="smallBtn" onclick="copyCard()">
📋 کپی شماره کارت
</button>

</div>

<div class="steps">

<h4>📋 مراحل خرید</h4>

۱️⃣ مبلغ رنک را به شماره کارت بالا واریز کنید.

<br>

۲️⃣ عکس رسید پرداخت را برای ادمین ارسال کنید.

<br>

ادمین:
<span class="supportName">@mehrbod_kalwars</span>

<br>

پشتیبانی:
<span class="supportName">@amirjists</span>

<br>

۳️⃣ نام Minecraft و شماره پیگیری را وارد کنید.

</div>

<input
class="input"
id="player"
placeholder="🎮 نام
](https://github.com/amirbangi2918-dot/MinecarftSite.git)
