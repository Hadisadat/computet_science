
<!DOCTYPE html>
<html lang="ps" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Computer Science Academy</title>
<style>
*{box-sizing:border-box}
body{
margin:0;
font-family:Arial,sans-serif;
background:#edf2ff;
color:#172554;
}
header{
background:linear-gradient(120deg,#111827,#2563eb);
color:white;
text-align:center;
padding:30px 12px;
}
header h1{font-size:30px}
nav{
background:#172554;
padding:17px;
text-align:center;
}
nav a{
color:white;
text-decoration:none;
margin:12px;
font-weight:bold;
}
.hero{
background:linear-gradient(135deg,#2563eb,#7c3aed);
color:white;
text-align:center;
padding:65px 15px;
}
.hero h2{font-size:29px}
.hero p{line-height:2}
button{
background:#facc15;
color:#172554;
border:0;
padding:14px 25px;
border-radius:25px;
font-weight:bold;
font-size:16px;
}
.container{
max-width:1000px;
margin:auto;
padding:35px 15px;
}
.container h2{
text-align:center;
color:#1d4ed8;
margin-bottom:28px;
}
.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
gap:20px;
}
.card{
background:white;
padding:27px 15px;
border-radius:18px;
text-align:center;
box-shadow:0 5px 20px #1e3a8a20;
border-bottom:5px solid #3b82f6;
}
.card:nth-child(2){border-color:#10b981}
.card:nth-child(3){border-color:#8b5cf6}
.card:nth-child(4){border-color:#f59e0b}
.card .emoji{font-size:40px}
.card h3{color:#1d4ed8}
.card p{line-height:1.8;color:#475569}
.about{
background:#dbeafe;
padding:30px;
border-radius:18px;
line-height:2;
}
footer{
background:#111827;
color:white;
text-align:center;
padding:25px;
}
@media(max-width:500px){
header h1{font-size:23px}
.hero h2{font-size:23px}
nav a{margin:5px;font-size:13px}
}
</style>
</head>
<body>

<header>
<h1>🌐 Computer Science Academy</h1>
<p>د کمپیوټر ساینس د زده‌کړې مرکز</p>
</header>

<nav>
<a href="#home">کور</a>
<a href="#courses">کورسونه</a>
<a href="#about">زموږ په اړه</a>
</nav>

<section class="hero" id="home">
<h2>د ټکنالوژۍ نړۍ ته ښه راغلاست 🚀</h2>
<p>له صفر څخه تر مسلکي کچې پورې د کمپیوټر ساینس زده‌کړه وکړئ.</p>
<button onclick="document.getElementById('courses').scrollIntoView()">زده‌کړه پیل کړئ</button>
</section>

<section class="container" id="courses">
<h2>📚 زموږ تعلیمي برخې</h2>
<div class="cards">

<div class="card">
<div class="emoji">💻</div>
<h3>Programming</h3>
<p>د پروګرامنګ زده‌کړه</p>
</div>

<div class="card">
<div class="emoji">🌐</div>
<h3>Networking</h3>
<p>د کمپیوټري شبکو زده‌کړه</p>
</div>

<div class="card">
<div class="emoji">🔐</div>
<h3>Cybersecurity</h3>
<p>د سایبري امنیت زده‌کړه</p>
</div>

<div class="card">
<div class="emoji">🖥️</div>
<h3>Web Development</h3>
<p>د ویب‌سایټ جوړولو زده‌کړه</p>
</div>

</div>
</section>

<section class="container" id="about">
<div class="about">
<h2>زموږ په اړه</h2>
<p>دا ویب‌سایټ د کمپیوټر ساینس د زده‌کړې لپاره جوړ شوی دی. زموږ هدف د ټکنالوژۍ پوهه له ټولو سره شریکول دي.</p>
</div>
</section>

<footer>
<h3>Computer Science Academy</h3>
<p>© 2026 All Rights Reserved</p>
</footer>

</body>
</html>
