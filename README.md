
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>أكاديمية الأبطال</title>
<style>
*{box-sizing:border-box}
body{
margin:0;
font-family:Arial,sans-serif;
background:#101820;
color:white;
}
header{
background:linear-gradient(135deg,#087f5b,#06452f);
padding:30px 20px;
text-align:center;
}
header h1{font-size:29px;margin:0 0 10px}
header p{color:#d8ffed}
.container{padding:20px;max-width:700px;margin:auto}
.welcome{font-size:22px;font-weight:bold}
.card{
background:#1c2b36;
border:1px solid #30434e;
border-radius:17px;
padding:20px;
margin:15px 0;
}
.card h2{color:#00d995;margin-top:0}
button{
background:#00c982;
border:0;
padding:12px 20px;
border-radius:10px;
font-weight:bold;
font-size:15px;
cursor:pointer;
}
button:hover{background:#00e6a0}
.stats{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:12px;
}
.stat{
background:#1c2b36;
padding:17px;
border-radius:14px;
text-align:center;
}
.stat strong{display:block;font-size:25px;color:#00d995}
footer{text-align:center;padding:25px;color:#aaa}
</style>
</head>
<body>

<header>
<h1>⚽ أكاديمية الأبطال</h1>
<p>طوّر مهاراتك واصنع مستقبلك الكروي</p>
</header>

<div class="container">

<p class="welcome">أهلاً بك أيها البطل! 🏆</p>
<p>رحلتك نحو الاحتراف تبدأ من هنا.</p>

<div class="stats">
<div class="stat">🔥 نقاطك<strong id="points">0</strong></div>
<div class="stat">🏅 التحديات<strong id="challenges">0</strong></div>
</div>

<div class="card">
<h2>🏃 التدريب اليومي</h2>
<p>ابدأ بتطوير سرعتك ولياقتك وتحكمك بالكرة.</p>
<button onclick="train()">أنهيت التدريب</button>
</div>

<div class="card">
<h2>⚽ مهارات كرة القدم</h2>
<p>تعلم أساسيات المراوغة والتمرير والتسديد.</p>
<button onclick="skills()">اكتشف المهارات</button>
</div>

<div class="card">
<h2>🎯 تحدي اليوم</h2>
<p>حاول تنفيذ 20 تمريرة متتالية دون فقدان الكرة.</p>
<button onclick="challenge()">أنهيت التحدي</button>
</div>

<div class="card">
<h2>🥅 نصيحة للمهاجم</h2>
<p>راقب حارس المرمى قبل التسديد، واختر الزاوية المناسبة.</p>
</div>

</div>

<footer>⚽ أكاديمية الأبطال | اصنع مجدك بنفسك</footer>

<script>
let points=0;
let challenges=0;

function train(){
points+=10;
document.getElementById("points").innerText=points;
alert("رائع! حصلت على 10 نقاط 💚");
}

function skills(){
alert("المهارات: المراوغة ⚽ - التمرير 🎯 - التسديد 🥅");
}

function challenge(){
challenges++;
points+=20;
document.getElementById("challenges").innerText=challenges;
document.getElementById("points").innerText=points;
alert("أحسنت! حصلت على 20 نقطة 🏆");
}
</script>

</body>
</html>
