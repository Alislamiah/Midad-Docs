<!doctype html><html lang="ar" dir="rtl"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Midad Doc</title><link rel="icon" href="Midad.png"><style>

:root{--navy:#071426;--blue:#1769e0;--line:#e4e9f0;--muted:#66758a}
*{box-sizing:border-box}body{margin:0;font-family:Segoe UI,Tahoma,Arial,sans-serif;background:#f3f5f8;color:#182335}
button,input,select{font:inherit}button{cursor:pointer;border:0;border-radius:9px;padding:11px 16px;background:var(--blue);color:#fff;font-weight:650}
a{color:#1769e0;text-decoration:none}.muted{color:var(--muted)}
.top{height:66px;background:#fff;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 22px;position:sticky;top:0;z-index:5}
.brand{display:flex;align-items:center;gap:11px;font-weight:800;font-size:20px}.brand img{width:38px;height:38px;object-fit:contain;border-radius:9px}
.wrap{max-width:1100px;margin:30px auto;padding:0 18px}.panel{background:#fff;border:1px solid var(--line);border-radius:16px;padding:22px;box-shadow:0 8px 25px #15243b08}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:16px}
input,select{width:100%;padding:13px;border:1px solid #d9e0e9;border-radius:10px;background:#fff;outline:none}input:focus,select:focus{border-color:#3887f5}

.hero{background:linear-gradient(120deg,#0b2c55,#1769e0);color:white;border-radius:22px;padding:34px;display:flex;align-items:center;justify-content:space-between;gap:20px}.hero h1{font-size:32px;margin:0 0 10px}.hero p{color:#dceaff}.hero img{width:90px;height:90px;object-fit:contain}.tile{padding:20px;border:1px solid var(--line);background:#fff;border-radius:15px}.tile h3{margin:8px 0}.action{display:inline-block;margin-top:12px}.secondary{background:#eaf1fc;color:#1559b8}
</style></head><body><header class="top"><div class="brand"><img src="Midad.png">Midad Doc</div><div><span id="user" class="muted"></span> <button id="logout" class="secondary">تسجيل الخروج</button></div></header>
<main class="wrap"><section class="hero"><div><h1>مساحة عملك، بكل بساطة.</h1><p>أنشئ مستنداتك واكتب ونسّق أفكارك في مكان واحد.</p><button onclick="location.href='editor.html'">＋ مستند جديد</button></div><img src="Midad.png"></section>
<h2 style="margin:28px 0 16px">ابدأ العمل</h2><section class="grid"><article class="tile"><div style="font-size:28px">📄</div><h3>مستند فارغ</h3><p class="muted">ابدأ صفحة جديدة من الصفر.</p><button class="action" onclick="location.href='editor.html'">إنشاء مستند</button></article><article class="tile"><div style="font-size:28px">🗂️</div><h3>مستنداتي</h3><p class="muted">اعرض المستندات المحفوظة على هذا الجهاز.</p><button class="action secondary" onclick="location.href='documents.html'">فتح المستندات</button></article><article class="tile"><div style="font-size:28px">⚙️</div><h3>الإعدادات</h3><p class="muted">إعدادات الحساب والتطبيق.</p><button class="action secondary" onclick="location.href='settings.html'">الإعدادات</button></article></section>
<p class="muted" style="margin-top:25px;font-size:12px">Midad Doc · محرر مستندات</p></main>
<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/13.0.0/firebase-app.js";
import {getAuth,onAuthStateChanged,signOut} from "https://www.gstatic.com/firebasejs/13.0.0/firebase-auth.js";

const firebaseConfig = {
  apiKey: "AIzaSyBrv1ky0Br5nLb68uvdXE3o6QdzTKpIU4g",
  authDomain: "alislamiah-ai-34202.firebaseapp.com",
  projectId: "alislamiah-ai-34202",
  storageBucket: "alislamiah-ai-34202.firebasestorage.app",
  messagingSenderId: "683051452829",
  appId: "1:683051452829:web:e96e40422c7f31e563c774",
  measurementId: "G-LFQLND010S"
};

const auth=getAuth(initializeApp(firebaseConfig));onAuthStateChanged(auth,u=>{if(!u)location.replace('signin.html');else document.getElementById('user').textContent=u.displayName||u.email});
document.getElementById('logout').onclick=()=>signOut(auth);
</script></body></html>