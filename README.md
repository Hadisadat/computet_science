
<!DOCTYPE html>
<html lang="ps" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Computer Science Academy</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f3f6fb;
  color: #172b46;
}
header {
  background: #10243b;
  color: white;
  padding: 22px;
  text-align: center;
}
nav {
  background: #1d3c5c;
  padding: 14px;
  text-align: center;
}
nav a {
  color: white;
  text-decoration: none;
  margin: 10px;
}
.hero {
  background: #173b60;
  color: white;
  text-align: center;
  padding: 55px 15px;
}
.hero h1 { font-size: 30px; }
.hero p { line-height: 2; }
button {
  background: #16a085;
  color: white;
  border: 0;
  padding: 13px 25px;
  border-radius: 8px;
  cursor: pointer;
}
.container {
  max-width: 950px;
  margin: auto;
  padding: 25px 15px;
}
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
  gap: 18px;
}
.card {
  background: white;
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 3px 12px #0001;
  text-align: center;
}
.card h3 { color: #176b87; }
footer {
  background: #10243b;
  color: white;
  text-align: center;
  padding: 22px;
}
</style>
</head>
<body>

<header>
<h2>Computer Science Academy</h2>
<p>د کمپیوټر ساینس زده‌کړه</p>
</header>

<nav>
<a href="#home">کور</a>
<a href="#courses">کورسونه</a>
<a href="#about">زموږ په اړه</a>
</nav>

<section class="hero" id="home">
<h1>د کمپیوټر ساینس نړۍ ته ښه راغلاست</h1>
<p>له صفر څخه تر پرمختللي مهارتونو پورې زده‌کړه وکړئ.</p>
<button onclick="document.getElementById('courses').scrollIntoView()">زده‌کړه پیل کړئ</button>
</section>

<section class="container" id="courses">
<h2 style="text-align:center">زموږ تعلیمي برخې</h2>

<div class="cards">
<div class="card">
<h3>Programming</h3>
<p>د پروګرامنګ زده‌کړه</p>
</div>

<div class="card">
<h3>Networking</h3>
<p>د کمپیوټري شبکو زده‌کړه</p>
</div>

<div class="card">
<h3>Cybersecurity</h3>
<p>د سایبري امنیت زده‌کړه</p>
</div>

<div class="card">
<h3>Web Development</h3>
<p>د ویب‌سایټ جوړولو زده‌کړه</p>
</div>
</div>
</section>

<section class="container" id="about">
<h2>زموږ په اړه</h2>
<p>دا ویب‌سایټ د کمپیوټر ساینس د زده‌کړې لپاره جوړ شوی دی.</p>
</section>

<footer>
<p>Computer Science Academy</p>
<p>© 2026 All Rights Reserved</p>
</footer>

</body>
</html>
