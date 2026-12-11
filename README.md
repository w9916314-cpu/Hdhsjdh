
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>FTAYTA STORE</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#08020f;--panel:#10091c;--purple:#a000ff;--pink:#ed00ff;--gold:#ffd34d;--green:#00ed78;--blue:#168cff}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:white;font-family:Cairo,sans-serif;padding-bottom:90px;overflow-x:hidden}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
.hidden{display:none!important}
#fx{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none;background:radial-gradient(ellipse at 50% 0%,#40005d 0%,transparent 48%),#08020f}
.glow{position:absolute;width:500px;height:500px;border-radius:50%;filter:blur(110px);opacity:.28;animation:float 10s ease-in-out infinite alternate}
.g1{background:#a000ff;top:-150px;left:-180px}
.g2{background:#4b00ff;top:650px;right:-200px;animation-delay:-4s}
.g3{background:#ed00ff;top:1500px;left:20%;animation-delay:-7s}
@keyframes float{to{transform:translate(120px,150px) scale(1.35)}}
.spark{position:absolute;width:3px;height:3px;border-radius:50%;background:#fff;box-shadow:0 0 12px 4px #c000ff;animation:rise linear infinite}
@keyframes rise{from{transform:translateY(110vh);opacity:0}15%{opacity:1}to{transform:translateY(-20px);opacity:0}}
.bolt{position:absolute;top:-150px;height:420px;width:2px;background:linear-gradient(transparent,#a000ff,#fff,#d000ff,transparent);filter:blur(1px);opacity:0;transform:rotate(30deg);animation:flash 6s infinite}
.b1{left:15%;animation-delay:1s}.b2{right:15%;animation-delay:3s}.b3{left:70%;animation-delay:5s}
@keyframes flash{0%,90%,100%{opacity:0}91%{opacity:1}93%{opacity:.1}95%{opacity:.8}97%{opacity:0}}
.app{max-width:1100px;margin:auto;padding:10px 14px}
header{height:155px;position:relative;display:flex;align-items:center;justify-content:center;border-bottom:1px solid #8c16c4}
.brand{text-align:center;position:relative;z-index:1}
.crown{font-size:44px;color:var(--gold);filter:drop-shadow(0 0 15px #ffcb35)}
.brand h1{font-size:clamp(36px,7vw,60px);font-weight:900;font-style:italic;margin:0;letter-spacing:1px;color:white;text-shadow:0 0 5px white,0 0 12px #e500ff,0 0 28px #b000ff,0 0 55px #9000ff;animation:logoGlow 2s ease-in-out infinite alternate}
.brand small{display:block;color:var(--gold);font-weight:900;letter-spacing:5px;text-shadow:0 0 12px #ffbd28}
@keyframes logoGlow{to{text-shadow:0 0 10px white,0 0 24px #f000ff,0 0 45px #b000ff,0 0 80px #8500ff}}
.menu{position:absolute;right:5px;top:18px;border:1px solid #e000ff;border-radius:20px;width:58px;height:58px;background:linear-gradient(140deg,#b000ff,#37005e);color:white;font-size:29px;box-shadow:0 0 28px #a000ff}
.profile-mini{position:absolute;left:3px;top:20px;border:1px solid #a000ff;border-radius:30px;padding:8px 12px;background:#10091c;display:flex;gap:8px;align-items:center;font-size:12px}
.avatar{width:38px;height:38px;border-radius:50%;display:grid;place-items:center;background:linear-gradient(135deg,#bd00ff,#3a0068);font-size:22px;border:2px solid #e000ff}
.online{color:var(--green)}
.dropdown{position:absolute;z-index:30;right:5px;top:85px;width:220px;background:#10091c;border:1px solid #a000ff;border-radius:16px;padding:8px;box-shadow:0 0 30px #a000ff88}
.dropdown button{width:100%;text-align:right;padding:10px;color:white;background:none;border:0;border-radius:9px}
.dropdown button:hover{background:#520080}
.admin-nav{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin:12px 0}
.admin-nav button{background:#10091c;border:1px solid #67208c;border-radius:13px;color:white;padding:9px 4px;font-size:12px}
.admin-nav button span{display:block;font-size:23px}
.admin-nav button.active{background:linear-gradient(130deg,#8b00db,#310052);box-shadow:0 0 15px #a000ff}
.panel{background:linear-gradient(145deg,#160c24ed,#090510ed);border:1px solid #8c1bd0;border-radius:20px;padding:16px;margin:14px 0;box-shadow:0 0 18px #8b00ca30,inset 0 0 22px #9a00ff0c;position:relative;overflow:hidden}
.panel h2,.panel h3{margin:0 0 13px}
.panel:before{content:"";position:absolute;top:-100%;left:-40%;width:30%;height:300%;transform:rotate(30deg);background:linear-gradient(transparent,#ffffff0c,transparent);animation:shine 8s infinite;pointer-events:none}
@keyframes shine{to{left:140%}}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.stat{border:1px solid var(--c);border-radius:18px;text-align:center;padding:17px 8px;background:radial-gradient(ellipse at top,var(--shade),#090510 78%);box-shadow:0 0 16px color-mix(in srgb,var(--c),transparent 45%);min-height:140px}
.stat .ico{font-size:34px;filter:drop-shadow(0 0 10px var(--c))}
.stat strong{display:block;font-size:28px}
.stat small{font-size:13px}
.stat em{display:block;color:var(--green);font-style:normal;font-weight:bold}
.page{display:none}.page.active{display:block;animation:appear .3s}
@keyframes appear{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
.field{display:flex;flex-direction:column;gap:5px;margin:11px 0}
.field label{font-size:13px;color:#d9c4ee}
.field input,.field textarea,.field select{width:100%;padding:11px;background:#080510;border:1px solid #71329a;color:white;border-radius:10px;outline:none}
.field textarea{min-height:90px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.btn{background:linear-gradient(100deg,#9a00ed,#4b007e);border:1px solid #d34aff;color:white;border-radius:11px;padding:10px 15px}
.btn.green{background:linear-gradient(100deg,#00a95b,#005b32);border-color:#00ed78}
.btn.gold{background:linear-gradient(100deg,#a87500,#523400);border-color:var(--gold)}
.btn.red{background:#901744;border-color:#ff4385}
.btn.full{width:100%}
.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.product,.payment{border:1px solid #8e1bd0;background:#10091c;border-radius:17px;padding:12px;text-align:center;overflow:hidden}
.product img,.payment img{width:100%;height:135px;object-fit:cover;border-radius:12px;border:1px solid #65208a;margin-bottom:7px}
.product .emoji{font-size:43px}
.product h3{margin:5px;font-size:17px}
.product p{font-size:12px;color:#bda9ce}
.price{color:var(--gold);font-size:24px;font-weight:900}
.preview{max-width:180px;max-height:150px;object-fit:contain;border:1px solid #a000ff;border-radius:12px;margin:8px 0}
table{border-collapse:collapse;width:100%;font-size:12px;white-space:nowrap}
th,td{padding:9px 6px;border-bottom:1px solid #342044;text-align:center}
th{background:#21102e}
.scroll{overflow:auto}
.announcement{display:none;align-items:center;gap:10px;border:2px solid var(--gold);background:#211020;padding:12px;border-radius:16px;margin:12px 0;box-shadow:0 0 18px #ffbf2855}
.announcement.show{display:flex;animation:appear .4s}
.announcement .msg{flex:1}
.announcement b{color:var(--gold)}
.notification{display:flex;align-items:center;gap:12px;padding:13px;border:1px solid #5d237d;background:#10091c;border-radius:15px;margin:9px 0}
.nicon{width:43px;height:43px;border-radius:50%;display:grid;place-items:center;background:#480078;font-size:21px;flex-shrink:0}
.nbody{flex:1}.nbody small{display:block;color:#bda9ce;font-size:11px}
.badge{background:#ed1b37;color:white;border-radius:20px;padding:2px 7px;font-size:11px}
.bottom{position:fixed;bottom:0;left:0;right:0;z-index:40;display:grid;grid-template-columns:repeat(3,1fr);gap:2px;background:#10091cf2;border-top:1px solid #a000ff;box-shadow:0 0 25px #a000ff55;padding:7px max(10px,calc((100vw - 700px)/2)) 10px;backdrop-filter:blur(12px)}
.bottom button{background:none;border:0;color:#d5c0e7;padding:5px 3px;font-size:12px}
.bottom button span{display:block;font-size:23px}
.bottom button.active{color:#e400ff;text-shadow:0 0 12px #d000ff}
.bottom button.active span{filter:drop-shadow(0 0 8px #d000ff)}
.auth{position:fixed;inset:0;z-index:80;background:#08020ff5;display:grid;place-items:center;padding:15px}
.authbox{width:min(420px,100%);padding:22px;border:1px solid #b000ff;border-radius:20px;background:#10091c;box-shadow:0 0 40px #a000ff66}
.authbox h1{text-align:center;text-shadow:0 0 20px #b000ff}
.toast{position:fixed;bottom:90px;left:15px;z-index:100;background:#190a29;border:1px solid #c000ff;border-radius:12px;padding:12px 16px;box-shadow:0 0 20px #9000ff}
footer{text-align:center;color:#c6a2df;font-size:12px;padding:20px}
@media(min-width:700px){.stats{grid-template-columns:repeat(4,1fr)}.cards{grid-template-columns:repeat(3,1fr)}}
@media(max-width:420px){.brand h1{font-size:37px}.profile-mini{font-size:10px}.profile-mini .avatar{width:31px;height:31px}.row{grid-template-columns:1fr}}
</style>
</head>
<body>
<div id="fx">
 <div class="glow g1"></div><div class="glow g2"></div><div class="glow g3"></div>
 <div class="bolt b1"></div><div class="bolt b2"></div><div class="bolt b3"></div>
</div>

<div class="auth" id="auth">
 <div class="authbox">
  <div class="crown" style="text-align:center">♛</div>
  <h1>FTAYTA STORE</h1>
  <p style="text-align:center;color:var(--gold);letter-spacing:3px">DIGITAL STORE</p>
  <div id="loginForm">
   <div class="field"><label>اسم المستخدم أو البريد</label><input id="loginName"></div>
   <div class="field"><label>كلمة المرور</label><input id="loginPass" type="password"></div>
   <button class="btn full" onclick="login()">تسجيل الدخول</button>
   <p style="text-align:center;font-size:12px">ليس لديك حساب؟ <a href="#" onclick="showReg()" style="color:#e000ff">إنشاء حساب</a></p>
  </div>
  <div id="regForm" class="hidden">
   <div class="field"><label>الاسم</label><input id="regName"></div>
   <div class="field"><label>اسم المستخدم</label><input id="regUser"></div>
   <div class="field"><label>رقم الهاتف</label><input id="regPhone"></div>
   <div class="field"><label>البريد الإلكتروني</label><input id="regEmail"></div>
   <div class="field"><label>كلمة المرور</label><input id="regPass" type="password"></div>
   <button class="btn green full" onclick="register()">إنشاء حساب</button>
   <p style="text-align:center"><a href="#" onclick="showLogin()" style="color:#e000ff">العودة للدخول</a></p>
  </div>
 </div>
</div>

<div class="app hidden" id="app">
<header>
 <button class="menu" onclick="toggleMenu()">☰</button>
 <div class="brand">
  <div class="crown">♛</div>
  <h1>FTAYTA STORE</h1>
  <small>DIGITAL STORE</small>
 </div>
 <div class="profile-mini">
  <div class="avatar">👑</div>
  <div><b id="headName">User</b><div class="online">Online 🟢</div></div>
 </div>
 <div class="dropdown hidden" id="dropdown">
  <button onclick="go('account')">👤 حسابي</button>
  <button onclick="go('notifications')">🔔 الإشعارات</button>
  <button onclick="go('settings')">⚙ الإعدادات</button>
  <button onclick="go('store')">🛍 المنتجات</button>
  <button onclick="go('shipping')">💳 طرق الشحن</button>
  <button onclick="logout()">⇥ تسجيل الخروج</button>
 </div>
</header>

<nav class="admin-nav hidden" id="adminNav">
 <button class="active" onclick="go('dashboard',this)"><span>⌂</span>لوحة التحكم</button>
 <button onclick="go('manageProducts',this)"><span>📦</span>المنتجات</button>
 <button onclick="go('manageUsers',this)"><span>👥</span>المستخدمون</button>
 <button onclick="go('manageMessages',this)"><span>📢</span>الرسائل</button>
 <button onclick="go('manageShipping',this)"><span>💳</span>طرق الشحن</button>
 <button onclick="go('manageAdmins',this)"><span>♛</span>الأدمن</button>
 <button onclick="go('orders',this)"><span>🛒</span>الطلبات</button>
 <button onclick="go('settings',this)"><span>⚙</span>الإعدادات</button>
</nav>

<div class="announcement" id="announcement">
 <div style="font-size:28px">📢</div>
 <div class="msg"><b id="annTitle"></b><div id="annText"></div></div>
 <button class="btn" onclick="dismissAnn()">×</button>
</div>

<main>
<section class="page active" id="dashboard">
 <div class="stats">
  <div class="stat" style="--c:#c000ff;--shade:#30004c"><div class="ico">👥</div><strong id="sUsers">0</strong><small>إجمالي المستخدمين</small><em>↑ مستخدمون</em></div>
  <div class="stat" style="--c:#00ed78;--shade:#00351e"><div class="ico">🛒</div><strong id="sOrders">0</strong><small>إجمالي الطلبات</small><em>↑ طلبات</em></div>
  <div class="stat" style="--c:#ffbd35;--shade:#392000"><div class="ico">💰</div><strong id="sRevenue">$0</strong><small>إجمالي المبيعات</small><em>إحصائيات</em></div>
  <div class="stat" style="--c:#168cff;--shade:#001d42"><div class="ico">📦</div><strong id="sProducts">0</strong><small>المنتجات</small><em>مخزون</em></div>
 </div>
 <div class="panel"><h3>مرحباً بك في FTAYTA STORE</h3><p>إدارة المنتجات والمستخدمين والرسائل وطرق الشحن من مكان واحد.</p></div>
 <div class="panel"><h3>أحدث الطلبات</h3><div class="scroll"><table><thead><tr><th>الطلب</th><th>المستخدم</th><th>المنتج</th><th>السعر</th></tr></thead><tbody id="recentOrders"></tbody></table></div></div>
</section>

<section class="page" id="account">
 <div class="panel">
  <h2>👤 حسابي</h2>
  <div style="font-size:38px;color:var(--gold)" id="myBalance">$0</div>
  <p>رصيد الحساب</p>
  <p>معرفك الشخصي: <b id="myId" style="color:var(--gold)"></b></p>
  <p>اسم المستخدم: <b id="myUsername"></b></p>
  <p>حالة الحساب: <span style="color:var(--green)">نشط ●</span></p>
 </div>
 <div class="panel"><h3>المنتجات المتاحة</h3><div class="cards" id="accountProducts"></div></div>
 <div class="panel"><h3>طرق الشحن المتاحة</h3><div class="cards" id="accountPayments"></div></div>
</section>

<section class="page" id="notifications">
 <div class="panel"><h2>🔔 الإشعارات <span class="badge" id="notifCount">0</span></h2><div id="notificationList"></div></div>
</section>

<section class="page" id="settings">
 <div class="panel"><h2>⚙ الإعدادات</h2><button class="btn" onclick="toggleSound()">🔊 تشغيل / إيقاف الصوت</button><p>إعدادات واجهة FTAYTA STORE.</p></div>
</section>

<section class="page" id="store">
 <div class="panel"><h2>🛍 المنتجات المتاحة</h2><div class="cards" id="storeProducts"></div></div>
</section>

<section class="page" id="shipping">
 <div class="panel"><h2>💳 طرق الشحن</h2><p style="font-size:12px;color:#c3afd3">طرق الشحن المعروضة هنا للشرح فقط، ولا يتم تحصيل أموال حقيقية.</p><div class="cards" id="shippingCards"></div></div>
</section>

<section class="page" id="manageProducts">
 <div class="panel"><h2>📦 إدارة المنتجات</h2>
  <div class="field"><label>اسم المنتج</label><input id="pName"></div>
  <div class="field"><label>الوصف</label><input id="pDesc"></div>
  <div class="row">
   <div class="field"><label>السعر</label><input id="pPrice" type="number" min="0"></div>
   <div class="field"><label>رمز المنتج</label><input id="pIcon" value="🎮"></div>
  </div>
  <div class="field"><label>صورة المنتج من الهاتف</label><input id="pImage" type="file" accept="image/*" onchange="previewFile(this,'pPreview')"><img id="pPreview" class="preview hidden"></div>
  <button class="btn green full" onclick="addProduct()">＋ حفظ المنتج</button>
 </div>
 <div class="panel"><h3>المنتجات الحالية</h3><div id="adminProducts" class="cards"></div></div>
</section>

<section class="page" id="manageUsers">
 <div class="panel"><h2>👥 المستخدمون</h2><div class="scroll"><table><thead><tr><th>الاسم</th><th>ID</th><th>اسم المستخدم</th><th>الرصيد</th></tr></thead><tbody id="usersTable"></tbody></table></div></div>
</section>

<section class="page" id="manageMessages">
 <div class="panel"><h2>📢 إرسال رسالة</h2>
  <div class="field"><label>إرسال إلى</label><select id="messageTarget"><option value="all">جميع المستخدمين</option></select></div>
  <div class="field"><label>عنوان الرسالة</label><input id="messageTitle"></div>
  <div class="field"><label>محتوى الرسالة</label><textarea id="messageText"></textarea></div>
  <div class="field"><label>مدة ظهور الإعلان العام بالدقائق</label><select id="messageDuration"><option value="5">5 دقائق</option><option value="30">30 دقيقة</option><option value="60">ساعة</option><option value="1440">24 ساعة</option></select></div>
  <button class="btn gold full" onclick="sendMessage()">إرسال الرسالة</button>
 </div>
</section>

<section class="page" id="manageShipping">
 <div class="panel"><h2>💳 إضافة طريقة شحن</h2>
  <div class="field"><label>اسم طريقة الشحن</label><input id="payName" placeholder="مثال: محفظة إلكترونية"></div>
  <div class="field"><label>وصف طريقة الشحن</label><textarea id="payDesc" placeholder="معلومات تعريفية عن الطريقة"></textarea></div>
  <div class="field"><label>صورة الطريقة أو QR توضيحي</label><input id="payImage" type="file" accept="image/*" onchange="previewFile(this,'payPreview')"><img id="payPreview" class="preview hidden"></div>
  <button class="btn green full" onclick="addPayment()">＋ إضافة طريقة الشحن</button>
 </div>
 <div class="panel"><h3>الطرق المضافة</h3><div id="adminPayments" class="cards"></div></div>
</section>

<section class="page" id="manageAdmins">
 <div class="panel"><h2>♛ إضافة أدمن عن طريق ID</h2>
  <div class="field"><label>ID المستخدم - 10 أرقام</label><input id="newAdminId" inputmode="numeric" maxlength="10" placeholder="مثال: 1234567890"></div>
  <button class="btn gold full" onclick="promoteAdmin()">ترقية المستخدم إلى أدمن</button>
  <p style="font-size:12px;color:#c5afd4">يجب أن يكون المستخدم مسجلاً بالفعل وأن يكون الـID صحيحاً.</p>
 </div>
 <div class="panel"><h3>الأدمن الحاليون</h3><div id="adminsList"></div></div>
</section>

<section class="page" id="orders">
 <div class="panel"><h2>🛒 الطلبات</h2><div class="scroll"><table><thead><tr><th>رقم</th><th>المستخدم</th><th>المنتج</th><th>السعر</th></tr></thead><tbody id="ordersTable"></tbody></table></div></div>
</section>
</main>
<footer>♛ Powered by <b style="color:#e000ff">FTAYTA STORE</b></footer>
</div>

<nav class="bottom hidden" id="bottomNav">
 <button id="bottomSettings" onclick="go('settings',this)"><span>⚙</span>الإعدادات</button>
 <button id="bottomNotifications" onclick="go('notifications',this)"><span>🔔 <i class="badge" id="bottomBadge">0</i></span>الإشعارات</button>
 <button id="bottomAccount" onclick="go('account',this)"><span>👤</span>حسابي</button>
</nav>
<div class="toast hidden" id="toast"></div>

<script>
const DBKEY='FTAYTA_STORE_V1';
let db=JSON.parse(localStorage.getItem(DBKEY)||'null'),current=null,sound=true;

if(!db){
 db={
  users:[{
   id:'2736589104',
   name:'Store Admin',
   username:'admin',
   email:'admin@ftayta.local',
   password:'demo123',
   balance:0,
   role:'admin'
  }],
  products:[],
  payments:[],
  orders:[],
  notifications:[],
  announcements:[]
 };
 save();
}

function save(){localStorage.setItem(DBKEY,JSON.stringify(db))}
function $(x){return document.getElementById(x)}
function esc(s){
 return String(s??'').replace(/[&<>"']/g,c=>({
  '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'
 }[c]))
}
function beep(freq=650){
 if(!sound)return;
 try{
  let c=new AudioContext(),o=c.createOscillator(),g=c.createGain();
  o.connect(g);g.connect(c.destination);o.frequency.value=freq;
  g.gain.value=.025;o.start();
  g.gain.exponentialRampToValueAtTime(.001,c.currentTime+.2);
  o.stop(c.currentTime+.2);
 }catch(e){}
}
function toast(t){
 $('toast').textContent=t;
 $('toast').classList.remove('hidden');
 beep();
 setTimeout(()=>$('toast').classList.add('hidden'),2600);
}
function showReg(){
 $('loginForm').classList.add('hidden');
 $('regForm').classList.remove('hidden');
}
function showLogin(){
 $('regForm').classList.add('hidden');
 $('loginForm').classList.remove('hidden');
}
function makeId(){
 let ids=new Set(db.users.map(u=>u.id)),id;
 do{id=String(Math.floor(1000000000+Math.random()*9000000000))}
 while(ids.has(id));
 return id;
}
function register(){
 let name=$('regName').value.trim();
 let username=$('regUser').value.trim();
 let phone=$('regPhone').value.trim();
 let email=$('regEmail').value.trim().toLowerCase();
 let password=$('regPass').value;
 if(!name||!username||!phone||!email||password.length<6)
  return toast('أكمل البيانات وكلمة المرور 6 أحرف على الأقل');
 if(db.users.some(u=>u.email===email||u.username.toLowerCase()===username.toLowerCase()))
  return toast('الحساب موجود بالفعل');
 current={
  id:makeId(),name,username,phone,email,password,
  balance:0,role:'user'
 };
 db.users.push(current);
 save();
 enter();
}
function login(){
 let n=$('loginName').value.trim().toLowerCase();
 let p=$('loginPass').value;
 let u=db.users.find(x=>(x.email.toLowerCase()===n||x.username.toLowerCase()===n)&&x.password===p);
 if(!u)return toast('بيانات الدخول غير صحيحة');
 current=u;
 enter();
}
function enter(){
 $('auth').classList.add('hidden');
 $('app').classList.remove('hidden');
 $('bottomNav').classList.remove('hidden');
 $('headName').textContent=current.name;
 $('adminNav').classList.toggle('hidden',current.role!=='admin');
 $('bottomNav').classList.toggle('hidden',current.role==='admin');
 if(current.role==='admin')go('dashboard');
 else go('account');
 render();
}
function logout(){
 current=null;
 $('app').classList.add('hidden');
 $('bottomNav').classList.add('hidden');
 $('auth').classList.remove('hidden');
 showLogin();
}
function toggleMenu(){$('dropdown').classList.toggle('hidden')}
function go(id,btn){
 if(!current)return;
 let adminPages=['dashboard','manageProducts','manageUsers','manageMessages','manageShipping','manageAdmins','orders'];
 if(current.role!=='admin'&&adminPages.includes(id))
  return toast('هذه الصفحة للإدارة');
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 $(id).classList.add('active');
 document.querySelectorAll('.admin-nav button,.bottom button').forEach(b=>b.classList.remove('active'));
 if(btn)btn.classList.add('active');
 if(id==='account')$('bottomAccount').classList.add('active');
 if(id==='notifications')$('bottomNotifications').classList.add('active');
 if(id==='settings')$('bottomSettings').classList.add('active');
 $('dropdown').classList.add('hidden');
 render();
}
function readFile(file){
 return new Promise((resolve,reject)=>{
  if(!file)return resolve('');
  if(file.size>2*1024*1024)return reject(Error('حجم الصورة يجب ألا يتجاوز 2MB'));
  let r=new FileReader();
  r.onload=()=>resolve(r.result);
  r.onerror=reject;
  r.readAsDataURL(file);
 });
}
function previewFile(input,id){
 let f=input.files[0],img=$(id);
 if(!f){img.classList.add('hidden');return}
 if(f.size>2*1024*1024){
  input.value='';
  return toast('حجم الصورة أكبر من 2MB');
 }
 let r=new FileReader();
 r.onload=()=>{
  img.src=r.result;
  img.classList.remove('hidden');
 };
 r.readAsDataURL(f);
}
async function addProduct(){
 let name=$('pName').value.trim();
 let desc=$('pDesc').value.trim();
 let price=Number($('pPrice').value);
 let icon=$('pIcon').value.trim()||'🎮';
 if(!name||$('pPrice').value===''||price<0||!Number.isFinite(price))
  return toast('أدخل اسم المنتج والسعر بشكل صحيح');
 try{
  let image=await readFile($('pImage').files[0]);
  db.products.push({id:Date.now(),name,desc,price,icon,image});
  save();
  $('pName').value='';
  $('pDesc').value='';
  $('pPrice').value='';
  $('pImage').value='';
  $('pPreview').classList.add('hidden');
  render();
  toast('تمت إضافة المنتج بالصورة');
 }catch(e){toast(e.message||'تعذر قراءة الصورة')}
}
async function addPayment(){
 let name=$('payName').value.trim();
 let desc=$('payDesc').value.trim();
 if(!name)return toast('اكتب اسم طريقة الشحن');
 try{
  let image=await readFile($('payImage').files[0]);
  db.payments.push({id:Date.now(),name,desc,image});
  save();
  $('payName').value='';
  $('payDesc').value='';
  $('payImage').value='';
  $('payPreview').classList.add('hidden');
  render();
  toast('تمت إضافة طريقة الشحن');
 }catch(e){toast(e.message||'تعذر قراءة الصورة')}
}
function productCard(p){
 return `<div class="product">
 ${p.image?`<img src="${p.image}" alt="صورة المنتج">`:`<div class="emoji">${esc(p.icon)}</div>`}
 <h3>${esc(p.name)}</h3><p>${esc(p.desc)}</p>
 <div class="price">$${p.price}</div></div>`;
}
function paymentCard(p){
 return `<div class="payment">
 ${p.image?`<img src="${p.image}" alt="صورة طريقة الشحن">`:`<div class="emoji">💳</div>`}
 <h3>${esc(p.name)}</h3><p>${esc(p.desc)}</p>
 <button class="btn" onclick="showPaymentInfo(${p.id})">عرض التفاصيل</button>
 </div>`;
}
function showPaymentInfo(id){
 let p=db.payments.find(x=>x.id===id);
 if(!p)return;
 alert(p.name+'\n'+p.desc+'\n\nهذه معلومات عرض فقط وليست تأكيداً للدفع.');
}
function promoteAdmin(){
 let id=$('newAdminId').value.trim();
 if(!/^\d{10}$/.test(id))return toast('اكتب ID مكوّناً من 10 أرقام');
 let u=db.users.find(x=>x.id===id);
 if(!u)return toast('لم يتم العثور على مستخدم بهذا ID');
 if(u.role==='admin')return toast('هذا المستخدم أدمن بالفعل');
 u.role='admin';
 db.notifications.push({
  userId:u.id,
  title:'تحديث صلاحية الحساب',
  text:'تمت ترقية حسابك إلى أدمن.',
  date:new Date().toLocaleString('ar-EG'),
  read:false
 });
 save();
 $('newAdminId').value='';
 render();
 toast('تمت ترقية الحساب');
}
function sendMessage(){
 let target=$('messageTarget').value;
 let title=$('messageTitle').value.trim();
 let text=$('messageText').value.trim();
 if(!title||!text)return toast('اكتب العنوان والرسالة');
 let recipients=target==='all'
  ?db.users.filter(u=>u.role==='user')
  :[db.users.find(u=>u.id===target)].filter(Boolean);
 recipients.forEach(u=>db.notifications.push({
  userId:u.id,title,text,
  date:new Date().toLocaleString('ar-EG'),
  read:false
 }));
 if(target==='all'){
  db.announcements.unshift({
   title,text,
   expires:Date.now()+Number($('messageDuration').value)*60000
  });
 }
 save();
 render();
 toast('تم إرسال الإشعار');
}
function dismissAnn(){$('announcement').classList.remove('show')}
function render(){
 if(!current)return;
 let unread=db.notifications.filter(n=>n.userId===current.id&&!n.read).length;
 $('notifCount').textContent=unread;
 $('bottomBadge').textContent=unread;
 $('bottomBadge').style.display=unread?'inline':'none';

 $('notificationList').innerHTML=db.notifications
 .filter(n=>n.userId===current.id).slice().reverse()
 .map(n=>`<div class="notification">
  <div class="nicon">✉</div>
  <div class="nbody"><b>${esc(n.title)}</b><div>${esc(n.text)}</div><small>${esc(n.date)}</small></div>
  ${n.read?'':'<span class="badge">جديد</span>'}
 </div>`).join('')||'<p>لا توجد إشعارات بعد.</p>';

 db.notifications.filter(n=>n.userId===current.id).forEach(n=>n.read=true);
 save();

 $('accountProducts').innerHTML=db.products.map(productCard).join('')||'<p>لا توجد منتجات حالياً</p>';
 $('storeProducts').innerHTML=db.products.map(productCard).join('')||'<p>لا توجد منتجات حالياً</p>';
 $('accountPayments').innerHTML=db.payments.map(paymentCard).join('')||'<p>لا توجد طرق شحن مضافة</p>';
 $('shippingCards').innerHTML=db.payments.map(paymentCard).join('')||'<p>لا توجد طرق شحن مضافة</p>';

 if(current.role==='admin'){
  $('sUsers').textContent=db.users.filter(u=>u.role==='user').length;
  $('sOrders').textContent=db.orders.length;
  $('sProducts').textContent=db.products.length;
  $('sRevenue').textContent='$'+db.orders.reduce((a,o)=>a+o.price,0);

  $('recentOrders').innerHTML=db.orders.slice(-5).reverse().map(o=>
   `<tr><td>${esc(o.id)}</td><td>${esc(o.username)}</td><td>${esc(o.product)}</td><td>$${o.price}</td></tr>`
  ).join('')||'<tr><td colspan="4">لا توجد طلبات</td></tr>';

  $('adminProducts').innerHTML=db.products.map(p=>
   `<div class="product">
    ${p.image?`<img src="${p.image}">`:`<div class="emoji">${esc(p.icon)}</div>`}
    <h3>${esc(p.name)}</h3><b>$${p.price}</b>
    <button class="btn red full" onclick="deleteProduct(${p.id})">حذف</button>
   </div>`
  ).join('')||'<p>لا توجد منتجات</p>';

  $('adminPayments').innerHTML=db.payments.map(p=>
   `<div class="payment">
    ${p.image?`<img src="${p.image}">`:'💳'}
    <h3>${esc(p.name)}</h3>
    <button class="btn red" onclick="deletePayment(${p.id})">حذف</button>
   </div>`
  ).join('')||'<p>لا توجد طرق شحن</p>';

  $('usersTable').innerHTML=db.users.map(u=>
   `<tr><td>${esc(u.name)}</td><td>${u.id}</td><td>${esc(u.username)}</td><td>$${u.balance}</td></tr>`
  ).join('');

  $('adminsList').innerHTML=db.users.filter(u=>u.role==='admin').map(u=>
   `<div class="notification"><div class="nicon">♛</div><div class="nbody"><b>${esc(u.name)}</b><small>ID: ${u.id}</small></div></div>`
  ).join('');

  $('messageTarget').innerHTML=
   '<option value="all">جميع المستخدمين</option>'+
   db.users.filter(u=>u.role==='user').map(u=>
    `<option value="${u.id}">${esc(u.name)} - ${u.id}</option>`
   ).join('');

  $('ordersTable').innerHTML=db.orders.map(o=>
   `<tr><td>${esc(o.id)}</td><td>${esc(o.username)}</td><td>${esc(o.product)}</td><td>$${o.price}</td></tr>`
  ).join('')||'<tr><td colspan="4">لا توجد طلبات</td></tr>';
 }else{
  $('myBalance').textContent='$'+current.balance;
  $('myId').textContent=current.id;
  $('myUsername').textContent=current.username;
 }

 let a=db.announcements.find(x=>x.expires>Date.now());
 if(a){
  $('announcement').classList.add('show');
  $('annTitle').textContent=a.title;
  $('annText').textContent=a.text;
 }else{
  $('announcement').classList.remove('show');
 }
}
function deleteProduct(id){
 if(!confirm('حذف المنتج؟'))return;
 db.products=db.products.filter(p=>p.id!==id);
 save();render();
}
function deletePayment(id){
 if(!confirm('حذف طريقة الشحن؟'))return;
 db.payments=db.payments.filter(p=>p.id!==id);
 save();render();
}
function toggleSound(){
 sound=!sound;
 toast(sound?'تم تشغيل الصوت':'تم إيقاف الصوت');
}
function particles(){
 for(let i=0;i<38;i++){
  let p=document.createElement('i');
  p.className='spark';
  p.style.left=Math.random()*100+'%';
  p.style.animationDuration=(8+Math.random()*14)+'s';
  p.style.animationDelay=(-Math.random()*18)+'s';
  $('fx').appendChild(p);
 }
}
particles();

setInterval(()=>{
 if(db.announcements.length){
  db.announcements=db.announcements.filter(a=>a.expires>Date.now());
  save();
  if(current)render();
 }
},15000);
</script>
</body>
</html>
