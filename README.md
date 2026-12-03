<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071b16"><title>Football Academy | أكاديمية كرة القدم</title>
<style>
:root{--bg:#071b16;--panel:#102b23;--green:#19d38a;--muted:#b8c9c1;--gold:#ffd166}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Tahoma,sans-serif;background:linear-gradient(160deg,#071b16,#102b23 60%,#071b16);color:#f4fff9;min-height:100vh}
header{padding:28px 16px;text-align:center;background:linear-gradient(120deg,#087f5b,#0c503e);border-bottom:3px solid var(--green)}
header h1{font-size:30px;margin:0 0 8px}header p{margin:0;color:#e0fff0}
main{max-width:850px;margin:auto;padding:18px}.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:14px 0}
.stat,.card{background:var(--panel);border:1px solid #245344;border-radius:16px;padding:16px}.stat strong{display:block;color:var(--gold);font-size:24px;margin-bottom:4px}
nav{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin:18px 0}
nav button,.btn{border:0;border-radius:11px;padding:12px 16px;background:var(--green);color:#062117;font-weight:bold;font-size:15px;cursor:pointer}
nav button.active{background:var(--gold)}button:focus{outline:2px solid white;outline-offset:2px}
.card{margin:12px 0;text-align:right}.card h2,.card h3{margin-top:0;color:var(--green)}
.muted{color:var(--muted);line-height:1.8}.item{padding:12px;border-radius:12px;background:#17392e;margin:9px 0;line-height:1.8}
.item label{display:flex;gap:10px;align-items:flex-start;cursor:pointer}.item input{accent-color:var(--green);width:19px;height:19px;margin-top:4px}
.tag{display:inline-block;background:#244d3e;color:#bfffe0;padding:4px 9px;border-radius:20px;font-size:12px;margin:3px}
.hidden{display:none}.btn2{background:#244d3e;color:white;border:1px solid #4d806b}.result{color:var(--gold);font-weight:bold;margin-top:12px}
footer{text-align:center;color:#9db7aa;padding:25px;font-size:13px}
@media(max-width:500px){header h1{font-size:24px}.stats{gap:6px}.stat{padding:10px;font-size:13px}.stat strong{font-size:20px}nav button{flex:1}}
</style></head><body>
<header><h1>⚽ Football Academy</h1><p>أكاديمية كرة القدم — تدرّب، تحدَّ نفسك، وارتقِ بمستواك!</p></header>
<main>
<section class="stats"><div class="stat"><strong id="points">0</strong>⭐ نقاطك</div><div class="stat"><strong id="done">0</strong>✅ تدريبات مكتملة</div><div class="stat"><strong id="streak">0</strong>🔥 تحديات منجزة</div></section>
<nav><button class="active" data-tab="training">🏃 التدريب اليومي</button><button data-tab="skills">🎯 المهارات</button><button data-tab="challenges">🏆 التحديات</button><button data-tab="tips">💡 نصائح</button></nav>
<section id="training" class="tab"><div class="card"><h2>🏃 برنامجك التدريبي اليومي</h2><p class="muted">نفّذ التمارين بالتدريج، وخذ استراحة عند الحاجة. لا تنسَ الإحماء وشرب الماء.</p><div id="trainingList"></div><button class="btn" onclick="finishSection()">أنهيت التدريب اليومي</button><p id="trainingMsg" class="result"></p></div></section>
<section id="skills" class="tab hidden"><div class="card"><h2>🎯 تعلّم المهارات الكروية</h2><div id="skillsList"></div></div></section>
<section id="challenges" class="tab hidden"><div class="card"><h2>🏆 تحديات الأكاديمية</h2><p class="muted">اختر تحدياً، نفّذه بأمان، ثم اضغط تم الإنجاز لتحصل على نقاط.</p><div id="challengeList"></div></div></section>
<section id="tips" class="tab hidden"><div class="card"><h2>💡 نصائح للمهاجم ورأس الحربة</h2><div class="item">⚽ تحرّك خلف المدافعين وراقب لحظة التمرير.</div><div class="item">👀 ارفع رأسك قبل استلام الكرة لتعرف أين زملاؤك والمرمى.</div><div class="item">🎯 تدرب على التسديد بالقدمين، وابدأ بالقدم الأضعف بهدوء.</div><div class="item">🧠 لا تكتفِ بالسرعة؛ اتخذ قرارك بسرعة ومرّر عندما تكون التمريرة أفضل من التسديدة.</div><div class="item">💪 اهتم بالإحماء والنوم والراحة، فالتطور يحتاج استمرارية.</div></div></section>
</main><footer>Football Academy ⚽ | العب بروح رياضية وتدرّب بذكاء</footer>
<script>
const training=[['إحماء خفيف','5 دقائق','مشي سريع وحركة للمفاصل قبل التمرين.'],['جري متدرّج','5 دقائق','ابدأ ببطء ثم زد السرعة تدريجياً.'],['لمسات بالكرة','3 مجموعات × دقيقة','المس الكرة بباطن القدمين بالتبادل.'],['تمرير على الحائط','3 مجموعات × 20 تمريرة','استخدم القدمين واستقبل الكرة بهدوء.'],['مراوغة بين أقماع','4 جولات','استخدم أقماعاً أو زجاجات فارغة بمسافة آمنة.'],['تسديد دقيق','10 تسديدات','صوّب نحو زوايا مرمى آمن أو هدف محدد.'],['تهدئة وتمدد','5 دقائق','امشِ ببطء ومدد العضلات بلطف.']];
const skills=[['التحكم بالكرة','المس الكرة بلمسات قصيرة بباطن القدم وخارجها، وحاول إبقاءها قريبة منك.'],['المراوغة','غيّر الاتجاه والسرعة، واستخدم حركة الجسم لخداع المدافع.'],['التمرير','ضع قدم الارتكاز بجانب الكرة ومرر بباطن القدم نحو زميلك.'],['التسديد','انظر إلى الهدف، وثبّت قدم الارتكاز، واضرب منتصف الكرة أو أسفلها حسب نوع التسديدة.'],['التحرك بدون كرة','تحرك إلى مساحة فارغة واطلب الكرة في الوقت المناسب.'],['الاستلام','وجّه أول لمسة إلى المساحة التي تريد التحرك إليها.']];
const challenges=[['تحدي اللمسات','حافظ على الكرة في الهواء 10 لمسات أو أكثر.'],['تحدي التمرير','نفّذ 20 تمريرة دقيقة على الحائط.'],['تحدي المراوغة','راوغ بين 5 علامات 4 مرات دون لمسها.'],['تحدي الدقة','صوّب 5 مرات نحو هدف صغير وآمن.'],['تحدي القدم الأضعف','نفّذ 15 تمريرة بقدمك الأضعف.']];
let points=Number(localStorage.getItem('fa_points')||0),done=Number(localStorage.getItem('fa_done')||0),streak=Number(localStorage.getItem('fa_challenges')||0);
function stats(){document.getElementById('points').textContent=points;document.getElementById('done').textContent=done;document.getElementById('streak').textContent=streak}
function renderChecks(id,items,type){document.getElementById(id).innerHTML=items.map((x,i)=>'<div class="item"><label><input type="checkbox" data-type="'+type+'" data-index="'+i+'"><span><b>'+x[0]+'</b> <span class="tag">'+(x[1]||'')+'</span><br>'+(x[2]||'')+'</span></label></div>').join('')}
renderChecks('trainingList',training,'training');
document.getElementById('skillsList').innerHTML=skills.map((x,i)=>'<div class="item"><b>'+(i+1)+'. '+x[0]+'</b><br>'+x[1]+'</div>').join('');
document.getElementById('challengeList').innerHTML=challenges.map((x,i)=>'<div class="item"><b>'+x[0]+'</b><p>'+x[1]+'</p><button class="btn btn2" onclick="completeChallenge('+i+',this)">تم الإنجاز +10 نقاط</button></div>').join('');
document.querySelectorAll('nav button').forEach(b=>b.addEventListener('click',()=>{document.querySelectorAll('nav button').forEach(x=>x.classList.remove('active'));b.classList.add('active');document.querySelectorAll('.tab').forEach(x=>x.classList.add('hidden'));document.getElementById(b.dataset.tab).classList.remove('hidden')}));
function finishSection(){const checks=[...document.querySelectorAll('#trainingList input')],count=checks.filter(x=>x.checked).length;if(count!==checks.length){document.getElementById('trainingMsg').textContent='باقي '+(checks.length-count)+' تمارين. أكملها ثم اضغط مرة ثانية 💪';return}if(!localStorage.getItem('fa_training_'+new Date().toDateString())){points+=20;done++;localStorage.setItem('fa_points',points);localStorage.setItem('fa_done',done);localStorage.setItem('fa_training_'+new Date().toDateString(),'1');stats()}document.getElementById('trainingMsg').textContent='بطل! أنهيت تدريب اليوم وحصلت على 20 نقطة ⭐'}
function completeChallenge(i,btn){const key='fa_challenge_'+new Date().toDateString()+'_'+i;if(localStorage.getItem(key)){btn.textContent='أنجزت هذا التحدي اليوم ✓';btn.disabled=true;return}localStorage.setItem(key,'1');points+=10;streak++;localStorage.setItem('fa_points',points);localStorage.setItem('fa_challenges',streak);stats();btn.textContent='تم الإنجاز ✓';btn.disabled=true}
stats();document.querySelectorAll('#challengeList button').forEach((b,i)=>{if(localStorage.getItem('fa_challenge_'+new Date().toDateString()+'_'+i)){b.textContent='أنجزت هذا التحدي اليوم ✓';b.disabled=true}});
</script></body></html>
