<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>الوكالة الرقمية – نسخة تجريبية</title>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#f4f6fa;--fg:#1b2433;--card:#fff;--mut:#66728a;--pri:#1f3a5f;--onpri:#fff;--acc:#0f9d8a;--line:#dde3ee;--soft:#e8eef8;--bad:#c0392b;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1724;--fg:#e7ecf5;--card:#18223a;--mut:#93a0b8;--pri:#7fa6e0;--onpri:#0f1724;--acc:#3fcfb9;--line:#2a3857;--soft:#1f2c4a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1724;--fg:#e7ecf5;--card:#18223a;--mut:#93a0b8;--pri:#7fa6e0;--onpri:#0f1724;--acc:#3fcfb9;--line:#2a3857;--soft:#1f2c4a;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.7 Tajawal,Tahoma,Arial,sans-serif}
header{background:var(--pri);color:var(--onpri);padding:12px 16px;display:flex;justify-content:space-between;align-items:center;gap:8px}
header b{font-size:18px}
nav{display:flex;gap:6px;overflow-x:auto;padding:10px 12px;background:var(--card);border-bottom:1px solid var(--line)}
nav button{white-space:nowrap}
main{max-width:760px;margin:0 auto;padding:14px}
h2{margin:18px 0 8px;font-size:20px}h3{margin:12px 0 6px;font-size:17px}
.card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:14px;margin:10px 0}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px}
.thumb{height:90px;border-radius:8px;margin-bottom:8px}
button,.btn{font:inherit;border:0;border-radius:8px;padding:8px 14px;background:var(--soft);color:var(--fg);cursor:pointer}
button.p{background:var(--pri);color:var(--onpri)}button.a{background:var(--acc);color:#fff}
button.on{background:var(--pri);color:var(--onpri)}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
input,select,textarea{width:100%;font:inherit;padding:9px;margin:4px 0 10px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--fg)}
label{font-size:14px;color:var(--mut)}
.tag{display:inline-block;padding:1px 10px;border-radius:99px;background:var(--soft);font-size:13px}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.mut{color:var(--mut);font-size:14px}.bad{color:var(--bad)}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.stats div{background:var(--soft);border-radius:8px;padding:8px;text-align:center}.stats b{display:block;font-size:20px}
.tw{overflow-x:auto}table{border-collapse:collapse;width:100%;font-size:14px}td,th{padding:6px;border-bottom:1px solid var(--line);text-align:right;white-space:nowrap}
.note{background:var(--soft);border-radius:8px;padding:10px;font-size:14px;margin:10px 0}
@media (prefers-reduced-motion:no-preference){main{animation:in .25s}@keyframes in{from{opacity:0}to{opacity:1}}}
</style>
</head>
<body>
<header><b id="ttl">الوكالة الرقمية</b><span id="who"></span></header>
<nav id="nav"></nav>
<main id="app"></main>
<script>
const CATS={video:'مونتاج فيديو',design:'تصميم',web:'تطوير مواقع'};
const SV=[['Shorts','video',20],['Long Content','video',60],['Thumbnails','design',10],['Social Media Design','design',15],['Web Development','web',200]];
const ROLES={owner:'المالك',editor:'مونتير',designer:'مصمم',developer:'مطوّر'};
const RC={editor:'video',designer:'design',developer:'web'};
const ST=['جديد','قيد المراجعة','قيد التنفيذ','مكتمل'];
const PAY=['PayPal','Binance','Whop','BaridiMob'];
const COL=['#1f3a5f','#0f9d8a','#8e5ea2','#d98324','#3b7dd8','#c2527a'];
const seed=()=>({
 workers:[{e:'owner@demo.com',p:'owner123',c:'OWN-001',role:'owner',n:'سارة (المالك)'},{e:'editor@demo.com',p:'edit123',c:'ED-101',role:'editor',n:'خالد'},{e:'designer@demo.com',p:'design123',c:'DS-102',role:'designer',n:'ليلى'},{e:'dev@demo.com',p:'dev123',c:'DV-103',role:'developer',n:'يوسف'}],
 orders:[
  {id:1001,s:'Shorts',cat:'video',d:'3 فيديوهات قصيرة لمتجر قهوة',link:'',st:2,paid:1,price:60,date:'2026-12-08',out:''},
  {id:1002,s:'Thumbnails',cat:'design',d:'صورة مصغّرة لفيديو عن السفر',link:'',st:0,paid:1,price:10,date:'2026-12-11',out:''},
  {id:1003,s:'Web Development',cat:'web',d:'صفحة هبوط لمطعم',link:'',st:3,paid:1,price:200,date:'2026-12-01',out:'https://example.com/demo'},
  {id:1004,s:'Social Media Design',cat:'design',d:'قوالب إنستغرام',link:'',st:1,paid:1,price:15,date:'2026-12-12',out:''}],
 notifs:[],exp:45,next:1005,pay:{}
});
let S;try{S=JSON.parse(localStorage.getItem('agdemo'))}catch(e){}S=S||seed();
let sess=null,view='home',flt='all',pend=null,msg='';
const save=()=>{try{localStorage.setItem('agdemo',JSON.stringify(S))}catch(e){}};
const $=id=>document.getElementById(id);
const nav=(v)=>{view=v;msg='';try{location.hash=v}catch(e){}draw()};
window.addEventListener('hashchange',()=>{const h=location.hash.slice(1);if(h&&h!==view){view=h;draw()}});
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const stTag=o=>`<span class="tag">${ST[o.st]}</span>`;
const clientTabs=[['home','الرئيسية'],['services','الخدمات'],['orders','طلباتي'],['faq','الأسئلة'],['notif','الإشعارات']];

function draw(){
 if((view==='dashboard')&&!sess)view='team-login';
 if(view==='team-login'&&sess)view='dashboard';
 const team=view==='team-login'||view==='dashboard';
 $('ttl').textContent=team?'منطقة الفريق':'الوكالة الرقمية';
 $('who').innerHTML=sess&&team?`${esc(sess.n)} <button onclick="out()">خروج</button>`:'';
 $('nav').innerHTML=team?'':clientTabs.map(([k,t])=>`<button class="${view===k?'on':''}" onclick="nav('${k}')">${t}${k==='notif'?` (${S.notifs.filter(n=>n.to==='client'&&!n.r).length})`:''}</button>`).join('');
 const f={home,services,orders,faq,notif,pay,'team-login':login,dashboard}[view]||home;
 $('app').innerHTML=f();window.scrollTo(0,0);
}
function home(){
 const pf=[['Thumbnails','design'],['Shorts','video'],['Long Content','video'],['Social Media Design','design'],['Web Development','web'],['Thumbnails','design']];
 return `<div class="card"><h2 style="margin-top:0">نصنع محتوى يلفت الانتباه</h2><p>مونتاج، تصميم وتطوير مواقع في مكان واحد. اطلب خدمتك وتابع التنفيذ من حسابك.</p><button class="a" onclick="document.getElementById('order').scrollIntoView()">اطلب خدمة</button></div>
 <h2>معرض الأعمال</h2><div class="grid">${pf.map((p,i)=>`<div class="card"><div class="thumb" style="background:${COL[i]}"></div><b>${p[0]}</b><div class="mut">${CATS[p[1]]}</div></div>`).join('')}</div>
 <h2>من نحن</h2><div class="card">وكالة رقمية صغيرة تجمع مونتيرين ومصممين ومطورين لخدمة صنّاع المحتوى والأعمال. هدفنا: تسليم سريع وجودة ثابتة.</div>
 <h2>أبرز العملاء</h2><div class="grid">${['قهوة الصباح','رحلات نور','متجر سما','أكاديمية بدر'].map(c=>`<div class="card" style="text-align:center">${c}</div>`).join('')}</div>
 <h2 id="order">طلب خدمة</h2><div class="card">
 <label>الخدمة</label><select id="o_s">${SV.map(s=>`<option>${s[0]} – ${s[2]}$</option>`).join('')}</select>
 <label>وصف الخدمة</label><textarea id="o_d" rows="3" placeholder="اشرح ما تريده"></textarea>
 <label>رابط مرجعي (اختياري)</label><input id="o_r" placeholder="https://">
 <label>الملفات</label><input id="o_f" type="file" multiple><label>أو أرسل رابط الملفات</label><input id="o_l" placeholder="رابط Drive أو WeTransfer">
 <p class="bad">${msg}</p><button class="p" onclick="submitOrder()">تأكيد الطلب</button></div>
 <h2>التواصل</h2><div class="card">واتساب: ‎+000 000 000 · بريد: hello@agency.demo · إنستغرام: ‎@agency.demo</div>`;
}
function submitOrder(){
 const i=$('o_s').selectedIndex,d=$('o_d').value.trim();
 if(!d){msg='اكتب وصفاً مختصراً للطلب.';draw();$('order').scrollIntoView();return}
 pend={id:S.next++,s:SV[i][0],cat:SV[i][1],d,link:$('o_l').value||$('o_r').value,st:0,paid:0,price:SV[i][2],date:new Date().toISOString().slice(0,10),out:''};
 S.orders.unshift(pend);save();nav('pay');
}
function pay(){
 const o=S.orders.find(x=>!x.paid)||S.orders[0];
 return `<h2>صفحة الدفع</h2><div class="card"><b>طلب #${o.id}: ${o.s}</b><div>المبلغ: ${o.price}$</div></div>
 ${PAY.map(p=>`<div class="card row"><div><b>${p}</b><div class="mut">حساب الوكالة: ${p.toLowerCase()}@agency.demo</div></div><button class="a" onclick="doPay(${o.id},'${p}')">ادفع عبر ${p}</button></div>`).join('')}
 <div class="note">تجريبي: الضغط على زر الدفع يحاكي نجاح العملية. في الموقع الحقيقي يؤكد المالك الدفع يدوياً أو عبر الربط الآلي.</div>`;
}
function doPay(id,m){const o=S.orders.find(x=>x.id===id);o.paid=1;o.pm=m;
 S.notifs.unshift({to:'client',t:`تم استلام دفع طلبك #${id}`,r:0},{to:o.cat,t:`طلب جديد #${id}: ${o.s}`,r:0});save();nav('orders')}
function services(){return `<h2>الخدمات</h2>${SV.map(s=>`<div class="card row"><div><b>${s[0]}</b><div class="mut">${CATS[s[1]]} · يبدأ من ${s[2]}$</div></div><button onclick="nav('home');setTimeout(()=>document.getElementById('order').scrollIntoView(),50)">اطلب</button></div>`).join('')}`}
function orders(){
 return `<h2>طلباتي</h2><div class="mut">حساب: عميل تجريبي</div>${S.orders.map(o=>`<div class="card"><div class="row"><b>#${o.id} ${o.s}</b>${o.paid?stTag(o):'<span class="tag bad">بانتظار الدفع</span>'}</div><div class="mut">${esc(o.d)}</div>${o.out?`<div>التسليم: <a href="${esc(o.out)}" target="_blank" rel="noopener">${esc(o.out)}</a></div>`:''}${o.paid?'':`<button class="a" onclick="nav('pay')">أكمل الدفع</button>`}</div>`).join('')}`}
function faq(){return `<h2>الأسئلة الشائعة</h2>${[['كم يستغرق التنفيذ؟','من يوم إلى أسبوع حسب الخدمة.'],['كيف أدفع؟','بعد تأكيد الطلب تظهر لك طرق الدفع المتاحة.'],['هل أستطيع إرسال رابط بدل رفع الملفات؟','نعم، ضع رابط الملفات في نموذج الطلب.'],['كيف أتابع طلبي؟','من صفحة طلباتي، وسنُشعرك عند كل تحديث.']].map(q=>`<div class="card"><b>${q[0]}</b><div>${q[1]}</div></div>`).join('')}`}
function notif(){S.notifs.filter(n=>n.to==='client').forEach(n=>n.r=1);save();const l=S.notifs.filter(n=>n.to==='client');setTimeout(()=>{$('nav').querySelectorAll('button')[4].textContent='الإشعارات (0)'},0);
 return `<h2>الإشعارات</h2>${l.length?l.map(n=>`<div class="card">${esc(n.t)}</div>`).join(''):'<div class="card mut">لا توجد إشعارات بعد. ستظهر هنا عند تحديث طلباتك.</div>'}`}
function login(){
 return `<div class="card"><h2 style="margin-top:0">دخول الفريق</h2><label>البريد</label><input id="l_e" type="email" autocomplete="off"><label>كلمة المرور</label><input id="l_p" type="password"><label>رمز الوصول</label><input id="l_c" autocomplete="off"><p class="bad">${msg}</p><button class="p" onclick="doLogin()">دخول</button></div>
 <div class="note"><b>حسابات التجربة:</b><br>المالك: owner@demo.com / owner123 / OWN-001<br>مونتير: editor@demo.com / edit123 / ED-101<br>مصمم: designer@demo.com / design123 / DS-102<br>مطوّر: dev@demo.com / dev123 / DV-103</div><button onclick="nav('home')">العودة لواجهة العملاء</button>`}
function doLogin(){
 const w=S.workers.find(x=>x.e===$('l_e').value.trim().toLowerCase()&&x.p===$('l_p').value&&x.c===$('l_c').value.trim().toUpperCase());
 if(!w){msg='البيانات غير صحيحة. تحقق من البريد وكلمة المرور والرمز.';draw();return}
 sess=w;msg='';nav('dashboard')}
function out(){sess=null;nav('home')}
function setSt(id,v){const o=S.orders.find(x=>x.id===id);o.st=+v;S.notifs.unshift({to:'client',t:`تم تحديث طلبك #${id} إلى: ${ST[o.st]}`,r:0});save();draw()}
function setOut(id){const v=$('out'+id).value.trim();if(!v)return;S.orders.find(x=>x.id===id).out=v;save();draw()}
function setRole(e,r){S.workers.find(x=>x.e===e).role=r;save();draw()}
function setF(f){flt=f;draw()}
function dashboard(){
 const own=sess.role==='owner',vis=S.orders.filter(o=>o.paid&&(own||o.cat===RC[sess.role])&&(flt==='all'||o.st==flt));
 const all=S.orders.filter(o=>o.paid),rev=all.reduce((a,o)=>a+o.price,0);
 let h=`<div class="note">دورك: <b>${ROLES[sess.role]}</b> — ${own?'ترى كل الأقسام والطلبات':'ترى فقط طلبات '+CATS[RC[sess.role]]}</div>`;
 if(own)h+=`<div class="stats"><div><b>${rev}$</b>الإيرادات</div><div><b>${S.exp}$</b>المصاريف</div><div><b>${rev-S.exp}$</b>الربح</div></div><div class="card"><label>المصاريف (تجريبي)</label><input type="number" value="${S.exp}" onchange="S.exp=+this.value;save();draw()"></div>`;
 h+=`<div class="row" style="margin-top:10px">${['all',0,1,2,3].map(f=>`<button class="${flt==f?'on':''}" onclick="setF('${f}')">${f==='all'?'الكل':ST[f]}</button>`).join('')}</div><h2>الطلبات (${vis.length})</h2>`;
 h+=vis.map(o=>`<div class="card"><div class="row"><b>#${o.id} ${o.s}</b>${stTag(o)}</div><div class="mut">${esc(o.d)}</div>${o.link?`<div class="mut">مرجع: ${esc(o.link)}</div>`:''}
 <label>الحالة</label><select onchange="setSt(${o.id},this.value)">${ST.map((s,i)=>`<option value="${i}" ${o.st===i?'selected':''}>${s}</option>`).join('')}</select>
 <label>رابط التسليم</label><div class="row"><input id="out${o.id}" value="${esc(o.out)}" style="flex:1" placeholder="https://"><button class="a" onclick="setOut(${o.id})">حفظ</button></div></div>`).join('')||'<div class="card mut">لا توجد طلبات هنا. ستظهر الطلبات المدفوعة الجديدة تلقائياً.</div>';
 if(own)h+=`<h2>العمال والصلاحيات</h2><div class="card tw"><table><tr><th>الاسم</th><th>البريد</th><th>الدور</th></tr>${S.workers.map(w=>`<tr><td>${w.n}</td><td>${w.e}</td><td>${w.role==='owner'?'المالك':`<select onchange="setRole('${w.e}',this.value)" style="margin:0">${['editor','designer','developer'].map(r=>`<option value="${r}" ${w.role===r?'selected':''}>${ROLES[r]}</option>`).join('')}</select>`}</td></tr>`).join('')}</table></div>`;
 return h}
if(location.hash.slice(1))view=location.hash.slice(1);
draw();
</script>
</body>
</html>