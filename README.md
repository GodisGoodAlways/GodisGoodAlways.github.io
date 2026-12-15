# GodisGoodAlways.github.io
Knee_Friendly_15min_Workout
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Knee-friendly 15</title>
<meta name="claude:search" content="A 4-day-a-week, 15-minute home workout plan that is low impact, silent and needs no equipment. Each exercise has an animated stick-figure demo, a guided 45 second work and 15 second rest timer, a four-week schedule starting 14 December 2026 with done checkmarks, and settings for light, dark or system theme. Resembles a simple fitness tracker.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Lexend:wght@400;600&display=swap">
<style>
:root{--bg:#EDF2F3;--sf:#fff;--ink:#13262C;--mu:#52676D;--ac:#0B7A85;--on:#fff;--ti:#E3F1F3;--ln:#CBD8DB;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0E1A1F;--sf:#16272D;--ink:#E4EFF1;--mu:#9DB3B9;--ac:#5CC9D3;--on:#062329;--ti:#1B3339;--ln:#27414A;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0E1A1F;--sf:#16272D;--ink:#E4EFF1;--mu:#9DB3B9;--ac:#5CC9D3;--on:#062329;--ti:#1B3339;--ln:#27414A;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 16px/1.5 Lexend,system-ui,sans-serif}
main{max-width:640px;margin:0 auto;padding:20px 16px 40px}
h1{font-size:1.7rem;line-height:1.15;margin:0 0 4px;font-weight:600;letter-spacing:-.02em}
h2{font-size:1.25rem;margin:0 0 4px;font-weight:600}
h3{font-size:1rem;margin:0;font-weight:600}
p{margin:0}.mu{color:var(--mu)}.sm{font-size:.875rem}
button{font:inherit;color:inherit;cursor:pointer}
button:focus-visible,a:focus-visible{outline:3px solid var(--ac);outline-offset:2px}
.seg{display:flex;gap:4px;background:var(--ti);padding:4px;border-radius:12px;margin:14px 0}
.seg button{flex:1;min-height:44px;border:0;border-radius:9px;background:none;font-weight:600;color:var(--mu)}
.seg button[aria-pressed=true]{background:var(--sf);color:var(--ink);box-shadow:0 0 0 1px var(--ln)}
.card{background:var(--sf);border:1px solid var(--ln);border-radius:16px;padding:16px;margin-bottom:12px}
.go{min-height:48px;padding:0 24px;border:0;border-radius:24px;background:var(--ac);color:var(--on);font-weight:600;margin-top:12px}
.ghost{min-height:44px;padding:0 20px;border:1px solid var(--ln);border-radius:22px;background:var(--sf)}
.ex{display:flex;gap:14px;align-items:center}
.fg{flex:none;width:104px;height:104px;background:var(--ti);border-radius:14px}
.fig{width:100%;height:100%;display:block}
.fig path{fill:none;stroke:var(--ac);stroke-width:3.4;stroke-linecap:round;stroke-linejoin:round}
.fig circle{fill:var(--ac)}
.fig .far{opacity:.38}.fig .pr{stroke:var(--mu);stroke-width:1.6;opacity:.7}.fig .gr{stroke:var(--mu);stroke-width:1.5;opacity:.35}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px;min-height:52px;width:100%;border:1px solid var(--ln);background:var(--sf);border-radius:12px;padding:8px 14px;margin-bottom:6px;text-align:left}
.row.now{border:2px solid var(--ac)}
.row[aria-pressed=true] .ck{background:var(--ac);color:var(--on);border-color:var(--ac)}
.ck{flex:none;width:28px;height:28px;border:2px solid var(--ln);border-radius:50%;display:grid;place-items:center;font-weight:600}
.wk{margin:18px 0 8px;font-size:.875rem;color:var(--mu);font-weight:600}
ul{margin:8px 0 0;padding-left:20px}li{margin-bottom:6px}
a{color:var(--ac);font-weight:600}
#ov{position:fixed;inset:0;z-index:5;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;text-align:center;padding:env(safe-area-inset-top,0px) 20px env(safe-area-inset-bottom,0px)}
#ov[hidden]{display:none}
.big{width:min(68vw,260px);aspect-ratio:1;background:var(--ti);border-radius:24px}
.tm{font-size:3.4rem;font-weight:600;font-variant-numeric:tabular-nums;line-height:1}
.bar{width:min(80vw,320px);height:6px;background:var(--ti);border-radius:3px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--ac)}
.btns{display:flex;gap:10px;margin-top:6px}
</style>
</head>
<body>
<main>
<header><h1>Knee-friendly 15</h1><p class="mu">4 days a week, 15 minutes, no jumping, quiet.</p></header>
<nav class="seg" id="tabs">
<button data-a="tab" data-v="today">Today</button>
<button data-a="tab" data-v="plan">Schedule</button>
<button data-a="tab" data-v="set">Settings</button>
</nav>
<section id="v"></section>
</main>
<div id="ov" hidden></div>
<script>
const $=s=>document.querySelector(s);
const ld=(k,d)=>{try{const v=JSON.parse(localStorage.getItem(k));return v==null?d:v}catch(e){return d}};
const sv=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const P=s=>s.split(' ').map(q=>q.split(',').map(Number));
/* pose order: head neck hip | arm1 elbow,hand | arm2 elbow,hand | leg1 knee,foot | leg2 knee,foot */
const X={
march:['March in place','Soft steps, swing your arms',92,'','50,16 50,27 50,55 44,40 40,50 56,40 60,50 62,56 60,72 50,74 50,92','50,16 50,27 50,55 56,40 60,50 44,40 40,50 50,74 50,92 62,56 60,72'],
bridge:['Glute bridge','Lift hips, squeeze glutes, lower slowly',88,'','12,82 22,84 48,84 36,86 48,86 36,86 48,86 64,68 72,86 64,68 72,86','12,82 22,82 44,66 36,86 48,86 36,86 48,86 66,54 72,86 66,54 72,86'],
wallpush:['Wall push-ups','Hands on wall, body in one line',92,'M92 6V92','76,22 70,30 50,62 82,34 92,32 82,34 92,32 40,77 30,92 40,77 30,92','82,29 80,38 56,64 78,46 92,32 78,46 92,32 43,78 30,92 43,78 30,92'],
sidelift:['Side leg raise','Lift one leg out to the side, then the opposite leg',92,'','50,16 50,27 50,55 38,42 46,54 62,42 54,54 46,74 46,92 54,74 54,92','50,16 50,27 50,55 38,42 46,54 62,42 54,54 46,74 46,92 63,68 76,81',1],
birddog:['Bird-dog','Reach opposite arm and leg, hips level',90,'','74,38 66,52 30,52 66,70 68,90 66,70 68,90 30,86 10,88 30,86 10,88','74,38 66,52 30,52 80,48 94,46 66,70 68,90 30,86 10,88 16,52 2,52'],
wallsit:['Wall sit','Back on the wall, only as deep as pain-free',92,'M10 6V92','22,16 20,27 20,55 22,40 22,54 22,40 22,54 22,74 24,92 22,74 24,92','22,26 20,36 20,62 28,50 36,58 28,50 36,58 44,64 44,90 44,64 44,90'],
incline:['Incline push-ups','Hands on counter, elbows at 45 degrees',92,'M80 46H98M94 46V92','72,30 66,38 40,65 76,43 84,46 76,43 84,46 27,79 14,92 27,79 14,92','76,41 70,48 42,69 74,56 84,46 74,56 84,46 28,81 14,92 28,81 14,92'],
row:['Door or towel rows','Lean back, pull elbows behind you',92,'M72 8V92M72 40H66','20,24 24,32 30,60 38,38 52,42 38,38 52,42 33,76 36,92 33,76 36,92','36,24 32,32 34,60 24,46 40,40 24,46 40,40 35,76 36,92 35,76 36,92'],
plank:['Forearm plank','Forearms down, body in one line',90,'','70,52 62,58 36,73 62,86 78,86 62,86 78,86 23,81 10,88 23,81 10,88','70,52 62,58 36,70 62,86 78,86 62,86 78,86 23,79 10,88 23,79 10,88'],
deadbug:['Dead bug','Lower opposite arm and leg, back flat',88,'','22,82 32,84 56,84 32,64 32,44 32,64 32,44 56,62 72,62 56,62 72,62','22,82 32,84 56,84 20,70 6,72 32,64 32,44 56,62 72,62 72,80 88,84'],
punch:['Seated punches','Punch forward, squeeze at the end',92,'M28 34V64M30 64H70M32 64V92M68 64V92','42,24 40,34 40,62 48,46 54,36 48,46 54,36 62,62 62,88 62,62 62,88','42,24 42,34 40,62 54,38 70,36 48,46 54,36 62,62 62,88 62,62 62,88'],
kick:['Standing kickbacks','Hold the wall, kick back, squeeze glute',92,'M90 6V92','60,19 54,28 46,56 72,32 88,34 72,32 88,34 46,74 46,92 46,74 46,92','60,19 54,28 46,56 72,32 88,34 72,32 88,34 46,74 46,92 32,74 20,86'],
clam:['Clamshells','Feet together, open the top knee',88,'','10,72 20,78 44,80 14,84 8,82 28,72 36,82 66,78 46,86 66,78 46,86','10,72 20,78 44,80 14,84 8,82 28,72 36,82 66,78 46,86 62,58 46,84'],
hinge:['Hip hinge','Hips back, flat back, soft knees',92,'','50,16 50,27 50,55 58,38 48,34 58,38 48,34 50,74 50,92 50,74 50,92','74,40 66,44 38,54 72,52 64,48 72,52 64,48 44,74 46,92 44,74 46,92'],
calf:['Calf raises','Rise slowly, lower slowly',92,'M72 6V92','50,16 50,27 50,55 60,40 70,44 60,40 70,44 50,74 50,92 50,74 50,92','50,9 50,20 50,48 60,33 70,38 60,33 70,38 50,67 50,85 50,67 50,85'],
shadow:['Shadow boxing','Light and quick, stay relaxed',92,'','50,18 50,28 48,56 58,40 62,30 54,44 60,34 58,74 66,92 44,74 36,92','54,18 52,28 48,56 66,32 82,32 54,44 60,34 58,74 66,92 44,74 36,92'],
step:['Step-touch','Step out, tap feet together, swing arms',92,'','40,16 40,27 40,55 28,42 22,52 52,40 58,28 38,74 38,92 42,74 42,92','56,16 56,27 56,55 66,42 72,52 44,40 38,28 62,74 70,92 58,74 64,92'],
twist:['High-march twists','Knee up, opposite elbow across',92,'','50,16 50,27 50,55 38,22 46,16 62,22 54,16 48,74 48,92 52,74 52,92','50,16 50,27 50,55 38,22 46,16 56,42 54,18 58,52 58,70 52,74 52,92'],
slide:['Wall slide + calf raise','Slide down a little, rise on toes',92,'M10 6V92','20,16 18,27 18,55 24,30 20,18 24,30 20,18 20,74 22,92 20,74 22,92','20,25 18,36 20,62 24,42 20,30 24,42 20,30 38,70 38,86 38,70 38,86'],
stretch:['Quad stretch','Pull one foot to glute, then the opposite leg',92,'M76 6V92','50,16 50,27 50,55 62,40 74,36 44,40 42,54 50,74 50,92 46,76 40,90','50,16 50,27 50,55 62,40 74,36 40,48 32,62 50,74 50,92 46,76 32,62',2],
hamstring:['Hamstring stretch','Heel forward, hinge from the hips, then the opposite leg',92,'','38,20 37,30 36,56 44,42 52,52 44,42 52,52 48,74 62,90 36,74 32,92','70,40 62,46 36,56 62,62 58,80 62,62 58,80 48,74 62,90 36,74 32,92',2]
};
for(const k in X){X[k][4]=P(X[k][4]);X[k][5]=P(X[k][5])}
const DAYS=[
{t:'Full body',ex:[['march'],['bridge'],['wallpush'],['sidelift'],['birddog'],['wallsit']]},
{t:'Upper body and core',ex:[['incline'],['row'],['plank'],['deadbug'],['punch']]},
{t:'Glutes and hamstrings',ex:[['bridge','Single-leg if pain-free'],['kick'],['clam'],['hinge'],['calf']]},
{t:'Cardio burn, zero jumping',ex:[['shadow'],['step'],['twist'],['slide'],['shadow','Finish strong']]}];
const NOTES=['Warm up 2 to 3 minutes first. Easy marching is enough.','Never push into pain. Reduce depth or speed instead of stopping.','Weight loss helps your knees more than any single exercise. Pair this plan with a modest calorie deficit.','After Day 3, hold a 1-minute quad stretch and hamstring stretch.'];
const iso=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const S=[];for(let w=0;w<4;w++)[0,1,3,4].forEach((o,i)=>{const d=new Date(2026,11,14+w*7+o);S.push({d,iso:iso(d),i,w})});
const lab=s=>s.d.toLocaleDateString(undefined,{weekday:'short',day:'numeric',month:'short'});
const tIso=iso(new Date());
const nextS=()=>S.find(s=>s.iso>=tIso)||S[S.length-1];
let view='today',sel=nextS().i,done=ld('kf.done',[]),run=null,iv=null;
function ap(){const t=ld('kf.th','system');if(t==='system')document.documentElement.removeAttribute('data-theme');else document.documentElement.dataset.theme=t}
ap();
const fig=(k,still)=>`<svg class="fig" viewBox="0 0 100 100" data-k="${k}"${still?' data-still="1"':''} role="img" aria-label="${X[k][0]} demo"></svg>`;
function R(x,k,m){const a=x[4],b=x[5],q=a.map((p,i)=>{const px=p[0]+(b[i][0]-p[0])*k;return [m===1?100-px:px,p[1]+(b[i][1]-p[1])*k]});if(m===2)for(const[i,j]of[[3,5],[4,6],[7,9],[8,10]])[q[i],q[j]]=[q[j],q[i]];
const [H,N,Pl,E1,W1,E2,W2,K1,F1,K2,F2]=q;
const L=(...z)=>'M'+z.map(p=>p[0].toFixed(1)+' '+p[1].toFixed(1)).join('L');
return `<path class="gr" d="M4 ${x[2]}H96"/>`+(x[3]?`<path class="pr" d="${x[3]}"/>`:'')+`<path class="far" d="${L(N,E2,W2)}${L(Pl,K2,F2)}"/><path d="${L(N,Pl)}${L(Pl,K1,F1)}${L(N,E1,W1)}"/><circle cx="${H[0].toFixed(1)}" cy="${H[1].toFixed(1)}" r="6"/>`}
const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;
function tick(now){const k=(1-Math.cos(now/2400*2*Math.PI))/2;
document.querySelectorAll('svg.fig').forEach(s=>{const kk=s.dataset.still?0:reduce?+(s.dataset.flip||0):k;const x=X[s.dataset.k];s.innerHTML=R(x,kk,x[6]&&!s.dataset.still&&!reduce&&Math.floor(now/2400)%2?x[6]:0)});requestAnimationFrame(tick)}
requestAnimationFrame(tick);
function render(){
document.querySelectorAll('#tabs button').forEach(b=>b.setAttribute('aria-pressed',b.dataset.v===view));
const v=$('#v');
if(view==='today'){const ns=nextS(),d=DAYS[sel],t=ns.iso===tIso;
v.innerHTML=`<div class="card"><p class="mu sm">${t?'Today':'Next session'}, ${lab(ns)}</p><h2>Day ${sel+1}: ${d.t}</h2><p class="mu sm">2 min warm-up, 11 min circuit, 2 min cool-down</p><button class="go" data-a="start">Start guided session</button></div>
<div class="seg">${DAYS.map((x,i)=>`<button data-a="day" data-v="${i}" aria-pressed="${i===sel}">Day ${i+1}</button>`).join('')}</div>`+
d.ex.map(e=>`<div class="card ex"><div class="fg">${fig(e[0])}</div><div><h3>${X[e[0]][0]}</h3><p class="mu sm">${e[1]||X[e[0]][1]}</p><p class="sm">45 sec work, 15 sec rest</p></div></div>`).join('')+
`${['stretch','hamstring'].map(k=>`<div class="card ex"><div class="fg">${fig(k)}</div><div><h3>${X[k][0]}</h3><p class="mu sm">${X[k][1]}</p><p class="sm">Cool-down, 1 min</p></div></div>`).join('')}<div class="card"><h3>Knee-pain notes</h3><ul class="sm">${NOTES.map(n=>`<li>${n}</li>`).join('')}</ul></div>`;
}else if(view==='plan'){const ns=nextS();let h='<p class="mu sm">Tap a session to mark it done. Mon, Tue, Thu, Fri.</p>';
S.forEach((s,i)=>{if(i%4===0)h+=`<p class="wk">Week ${s.w+1}</p>`;const dn=done.includes(s.iso);
h+=`<button class="row${s.iso===ns.iso?' now':''}" data-a="done" data-v="${s.iso}" aria-pressed="${dn}"><span><b>${lab(s)}</b><br><span class="mu sm">Day ${s.i+1}: ${DAYS[s.i].t}</span></span><span class="ck">${dn?'✓':''}</span></button>`});
v.innerHTML=h}
else{const t=ld('kf.th','system');
v.innerHTML=`<div class="card"><h3>Appearance</h3><div class="seg">${['system','light','dark'].map(m=>`<button data-a="theme" data-v="${m}" aria-pressed="${t===m}">${m[0].toUpperCase()+m.slice(1)}</button>`).join('')}</div><p class="mu sm">System follows your device setting.</p></div>
<div class="card"><h3>Support</h3><p class="mu sm">Questions or feedback? <a href="mailto:BibleAdvisory@proton.me">BibleAdvisory@proton.me</a></p></div>`}}
const seq=d=>{const s=[{l:'Warm-up',k:'march',d:120,a:1,n:'Warm-up: march in place',c:'Easy marching, loosen up'}];
for(let i=0;i<11;i++){const e=d.ex[i%d.ex.length],n=d.ex[(i+1)%d.ex.length];
s.push({l:'Work',k:e[0],d:45,a:1,n:X[e[0]][0],c:e[1]||X[e[0]][1]});
s.push({l:'Rest',k:i<10?n[0]:'stretch',d:15,a:0,n:'Rest',c:i<10?'Next: '+X[n[0]][0]:'Next: cool-down'})}
s.push({l:'Cool-down',k:'stretch',d:60,a:1,n:'Cool-down: quad stretch',c:'Pull one foot to glute, then the opposite leg'});s.push({l:'Cool-down',k:'hamstring',d:60,a:1,n:'Cool-down: hamstring stretch',c:'Heel forward, then the opposite leg'});return s};
const mmss=ms=>{const s=Math.max(0,Math.ceil(ms/1000));return Math.floor(s/60)+':'+String(s%60).padStart(2,'0')};
function step(){const c=run.s[run.i];
$('#ov').innerHTML=`<p class="mu">${c.l} (${run.i+1} of ${run.s.length})</p><h2>${c.n}</h2><div class="big">${fig(c.k,!c.a)}</div><div class="tm" id="tm" aria-live="off"></div><p class="mu">${c.c}</p><div class="bar"><i id="bar"></i></div><div class="btns"><button class="ghost" data-a="pause" id="pz">${run.p?'Resume':'Pause'}</button><button class="ghost" data-a="skip">Skip</button><button class="ghost" data-a="exit">Exit</button></div>`;upd()}
function upd(){const c=run.s[run.i];$('#tm').textContent=mmss(run.l);
const tot=run.s.reduce((a,x)=>a+x.d,0)*1000,pre=run.s.slice(0,run.i).reduce((a,x)=>a+x.d,0)*1000;
$('#bar').style.width=((pre+c.d*1000-run.l)/tot*100).toFixed(1)+'%'}
function loop(){const n=performance.now();if(!run.p)run.l-=n-run.t;run.t=n;
if(run.l<=0){nxt();return}upd()}
function nxt(){run.i++;if(run.i>=run.s.length)return fin();run.l=run.s[run.i].d*1000;run.t=performance.now();step()}
function fin(){clearInterval(iv);if(run.iso&&!done.includes(run.iso)){done.push(run.iso);sv('kf.done',done)}
$('#ov').innerHTML=`<h2>Session done</h2><p class="mu">Nice work. Easy on the knees, big for the habit.</p><button class="go" data-a="exit">Close</button>`}
function begin(){const ns=nextS();run={s:seq(DAYS[sel]),i:0,p:false,t:performance.now(),iso:ns.i===sel?ns.iso:null};run.l=run.s[0].d*1000;$('#ov').hidden=false;step();clearInterval(iv);iv=setInterval(loop,200)}
function quit(){clearInterval(iv);run=null;$('#ov').hidden=true;render()}
document.addEventListener('click',e=>{const b=e.target.closest('[data-a]');
if(!b){const s=e.target.closest('svg.fig');if(s&&reduce)s.dataset.flip=s.dataset.flip==='1'?'0':'1';return}
const a=b.dataset.a,v=b.dataset.v;
if(a==='tab'){view=v;render()}
else if(a==='day'){sel=+v;render()}
else if(a==='start')begin();
else if(a==='done'){done=done.includes(v)?done.filter(x=>x!==v):[...done,v];sv('kf.done',done);render()}
else if(a==='theme'){sv('kf.th',v);ap();render()}
else if(a==='pause'){run.p=!run.p;run.t=performance.now();b.textContent=run.p?'Resume':'Pause'}
else if(a==='skip')nxt();
else if(a==='exit')quit()});
document.addEventListener('keydown',e=>{if(e.key==='Escape'&&run)quit()});
render();
</script>
</body>
</html>
