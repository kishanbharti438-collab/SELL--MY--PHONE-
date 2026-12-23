
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#111827">
<title>Sell My Phone</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f1f5f9;color:#172033}
header{background:#111827;color:white;padding:24px 14px;text-align:center}
header h1{margin:0;font-size:29px}
header p{color:#cbd5e1;margin:8px 0 0}
nav{display:flex;gap:7px;justify-content:center;flex-wrap:wrap;background:white;padding:12px;position:sticky;top:0;z-index:2}
button,.btn{border:0;border-radius:9px;padding:12px 15px;background:#2563eb;color:white;font-weight:bold;cursor:pointer;text-decoration:none;display:inline-block}
nav button{background:#e2e8f0;color:#172033}
main{max-width:850px;margin:18px auto;padding:0 12px}
.card{background:white;padding:18px;border-radius:14px;margin-bottom:16px;box-shadow:0 3px 14px #0000000d}
h2{margin-top:0}
input,textarea,select{width:100%;padding:12px;margin:7px 0 14px;border:1px solid #cbd5e1;border-radius:8px;font-size:16px}
label{font-weight:bold;font-size:14px}
.full{width:100%}
.green{background:#15803d}
.red{background:#b91c1c}
.hidden{display:none}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.grid button{background:#334155}
.item{border:1px solid #e2e8f0;border-radius:10px;padding:12px;margin:10px 0;overflow-wrap:anywhere}
.notice{background:#eff6ff;color:#1e40af;padding:12px;border-radius:9px}
.muted{color:#64748b}
footer{text-align:center;padding:25px;color:#64748b}
</style>
</head>
<body>
<header>
<h1>Sell My Phone</h1>
<p>पुराना मोबाइल बेचें • आसान प्रक्रिया • सही जानकारी</p>
</header>

<nav>
<button onclick="showPage('home')">Home</button>
<button onclick="showPage('sell')">मोबाइल बेचें</button>
<button onclick="showPage('check')">Mobile Check</button>
<button onclick="showPage('admin')">Admin</button>
</nav>

<main>
<section id="home" class="page">
<div class="card">
<h2>अपना पुराना मोबाइल बेचें</h2>
<p>मोबाइल की जानकारी भेजें। हमारी टीम आपसे संपर्क करेगी।</p>
<button class="full" onclick="showPage('sell')">मोबाइल बेचने की रिक्वेस्ट भेजें</button>
<a class="btn green full" style="text-align:center;margin-top:12px" target="_blank" href="https://wa.me/916367592356?text=Namaste%2C%20mujhe%20mobile%20bechna%20hai">WhatsApp पर संपर्क करें</a>
<p class="notice">मोबाइल की जाँच के बाद अंतिम कीमत तय की जाएगी।</p>
</div>
<div class="card">
<h2>हमारी सुविधाएँ</h2>
<ul>
<li>मोबाइल बेचने की रिक्वेस्ट</li>
<li>Admin द्वारा रिक्वेस्ट की जाँच</li>
<li>WhatsApp से संपर्क</li>
<li>मोबाइल के बेसिक टेस्ट</li>
</ul>
</div>
</section>

<section id="sell" class="page hidden">
<div class="card">
<h2>मोबाइल बेचने का फॉर्म</h2>
<p class="muted">अभी फोटो अपलोड की सुविधा उपलब्ध नहीं है।</p>
<form id="sellForm">
<label>आपका नाम</label>
<input id="seller" required maxlength="80" placeholder="अपना नाम लिखें">
<label>मोबाइल नंबर</label>
<input id="mobile" required inputmode="numeric" maxlength="10" pattern="[6-9][0-9]{9}" placeholder="10 अंकों का मोबाइल नंबर">
<label>मोबाइल कंपनी</label>
<input id="brand" required maxlength="50" placeholder="जैसे Samsung, Vivo, Oppo">
<label>मोबाइल मॉडल</label>
<input id="model" required maxlength="70" placeholder="जैसे Galaxy M14">
<label>आपकी उम्मीद की कीमत (₹)</label>
<input id="price" required type="number" min="1" max="1000000" placeholder="जैसे 5000">
<label>मोबाइल की स्थिति और जानकारी</label>
<textarea id="details" maxlength="1000" rows="4" placeholder="मोबाइल कितना पुराना है, स्क्रीन/बैटरी की स्थिति आदि"></textarea>
<button id="submitBtn" class="full" type="submit">रिक्वेस्ट भेजें</button>
</form>
<p id="formMsg" class="muted"></p>
</div>
</section>

<section id="check" class="page hidden">
<div class="card">
<h2>Mobile Check</h2>
<p class="muted">ये बेसिक ब्राउज़र टेस्ट हैं। ये पूरी हार्डवेयर जाँच नहीं हैं।</p>
<div class="grid">
<button onclick="testScreen()">Screen Test</button>
<button onclick="testTouch()">Touch Test</button>
<button onclick="testCamera()">Camera Test</button>
<button onclick="testMic()">Microphone</button>
<button onclick="testBattery()">Battery Info</button>
<button onclick="testNetwork()">Network</button>
<button onclick="testMotion()">Motion</button>
</div>
<div id="testResult" class="item">टेस्ट चुनें।</div>
<div id="touchArea" class="hidden item" style="height:150px;background:#dbeafe;text-align:center;padding-top:55px" onclick="this.textContent='Touch काम कर रहा है ✓'">यहाँ स्क्रीन को छुएँ</div>
<video id="cameraVideo" class="hidden" autoplay playsinline style="width:100%"></video>
<button id="stopCamera" class="hidden red" onclick="stopMedia()">Camera बंद करें</button>
</div>
</section>

<section id="admin" class="page hidden">
<div class="card">
<h2>Admin Login</h2>
<div id="loginBox">
<label>Admin Email</label>
<input id="adminEmail" type="email" placeholder="Admin email">
<label>Password</label>
<input id="adminPassword" type="password" placeholder="Firebase password">
<button class="full" onclick="adminLogin()">Login</button>
</div>
<div id="adminPanel" class="hidden">
<p class="notice">Admin Login सफल। ग्राहक की रिक्वेस्ट सिर्फ यहाँ दिखाई देगी।</p>
<button class="red" onclick="adminLogout()">Logout</button>
<button onclick="loadRequests()">Refresh</button>
<div id="requests">रिक्वेस्ट लोड हो रही हैं...</div>
</div>
<p id="adminMsg" class="muted"></p>
</div>
</section>
</main>
<footer>Sell My Phone • WhatsApp: 6367592356</footer>

<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/13.5.1/firebase-app.js";
import {getAuth,signInAnonymously,signInWithEmailAndPassword,onAuthStateChanged,signOut} from "https://www.gstatic.com/firebasejs/13.5.1/firebase-auth.js";
import {getFirestore,collection,addDoc,getDocs,query,orderBy,serverTimestamp,doc,updateDoc} from "https://www.gstatic.com/firebasejs/13.5.1/firebase-firestore.js";

const firebaseConfig={
 apiKey:"AIzaSyAWnqdmfEyh3MQe7ZUFpuQPX5cyS2D_qoc",
 authDomain:"sell-my-phone-f9025.firebaseapp.com",
 databaseURL:"https://sell-my-phone-f9025-default-rtdb.asia-southeast1.firebasedatabase.app",
 projectId:"sell-my-phone-f9025",
 storageBucket:"sell-my-phone-f9025.firebasestorage.app",
 messagingSenderId:"1089742221736",
 appId:"1:1089742221736:web:d70552c4d160f2de40ad9d",
 measurementId:"G-G4S09R32H0"
};

const app=initializeApp(firebaseConfig);
const auth=getAuth(app);
const db=getFirestore(app);
const ADMIN_EMAIL="kishanbharti438@gmail.com";

window.showPage=id=>{
 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));
 document.getElementById(id).classList.remove("hidden");
};

function message(id,value){document.getElementById(id).textContent=value;}

async function ensureCustomerAuth(){
 if(!auth.currentUser) await signInAnonymously(auth);
 if(auth.currentUser && !auth.currentUser.isAnonymous){
  await signOut(auth);
  await signInAnonymously(auth);
 }
 return auth.currentUser;
}

document.getElementById("sellForm").addEventListener("submit",async e=>{
 e.preventDefault();
 const btn=document.getElementById("submitBtn");
 const mobile=document.getElementById("mobile").value.trim();
 const price=Number(document.getElementById("price").value);
 if(!/^[6-9][0-9]{9}$/.test(mobile)){
  message("formMsg","सही 10 अंकों का मोबाइल नंबर डालें।");return;
 }
 if(!Number.isFinite(price)||price<1||price>1000000){
  message("formMsg","सही कीमत डालें।");return;
 }
 btn.disabled=true;btn.textContent="भेजा जा रहा है...";
 try{
  const user=await ensureCustomerAuth();
  await addDoc(collection(db,"Requests"),{
   uid:user.uid,
   seller:document.getElementById("seller").value.trim(),
   mobile,
   brand:document.getElementById("brand").value.trim(),
   model:document.getElementById("model").value.trim(),
   price,
   details:document.getElementById("details").value.trim(),
   imagePath:"",
   status:"नई रिक्वेस्ट",
   createdAt:serverTimestamp()
  });
  message("formMsg","आपकी रिक्वेस्ट सफलतापूर्वक भेज दी गई है। धन्यवाद!");
  e.target.reset();
 }catch(err){
  console.error(err);
  message("formMsg","रिक्वेस्ट नहीं भेजी गई: "+(err.code||err.message));
 }finally{
  btn.disabled=false;btn.textContent="रिक्वेस्ट भेजें";
 }
});

window.adminLogin=async()=>{
 const email=document.getElementById("adminEmail").value.trim();
 const password=document.getElementById("adminPassword").value;
 if(email.toLowerCase()!==ADMIN_EMAIL){
  message("adminMsg","Admin Email सही नहीं है।");return;
 }
 try{
  await signInWithEmailAndPassword(auth,email,password);
  message("adminMsg","Login सफल।");
 }catch(err){message("adminMsg","Login नहीं हुआ: "+err.message);}
};

window.adminLogout=async()=>{await signOut(auth);};

onAuthStateChanged(auth,user=>{
 const isAdmin=!!user&&!user.isAnonymous&&user.email===ADMIN_EMAIL;
 document.getElementById("loginBox").classList.toggle("hidden",isAdmin);
 document.getElementById("adminPanel").classList.toggle("hidden",!isAdmin);
 if(isAdmin)loadRequests();
});

window.loadRequests=async()=>{
 const area=document.getElementById("requests");
 if(!auth.currentUser||auth.currentUser.email!==ADMIN_EMAIL){
  area.textContent="पहले Admin Login करें।";return;
 }
 area.textContent="लोड हो रहा है...";
 try{
  const q=query(collection(db,"Requests"),orderBy("createdAt","desc"));
  const snap=await getDocs(q);
  area.innerHTML="";
  if(snap.empty){area.textContent="अभी कोई रिक्वेस्ट नहीं है।";return;}
  snap.forEach(d=>{
   const x=d.data();
   const div=document.createElement("div");div.className="item";
   const heading=document.createElement("h3");
   heading.textContent=(x.brand||"")+" "+(x.model||"");
   const info=document.createElement("p");
   info.textContent=`नाम: ${x.seller||""} | फोन: ${x.mobile||""} | कीमत: ₹${x.price||""}`;
   const extra=document.createElement("p");
   extra.textContent=`जानकारी: ${x.details||"नहीं दी गई"} | स्थिति: ${x.status||""}`;
   const status=document.createElement("select");
   ["नई रिक्वेस्ट","ग्राहक से संपर्क किया","जाँच के लिए बुलाया","खरीद लिया","रद्द"].forEach(s=>{
    const opt=document.createElement("option");opt.value=s;opt.textContent=s;
    if(s===x.status)opt.selected=true;
    status.append(opt);
   });
   const save=document.createElement("button");
   save.textContent="स्थिति अपडेट करें";
   save.onclick=async()=>{
    try{
     await updateDoc(doc(db,"Requests",d.id),{status:status.value});
     alert("स्थिति अपडेट हो गई।");
    }catch(err){alert("अपडेट नहीं हुआ: "+err.message);}
   };
   const wa=document.createElement("a");
   wa.className="btn green";
   wa.target="_blank";
   wa.href="https://wa.me/91"+encodeURIComponent(x.mobile||"")+"?text="+encodeURIComponent("Namaste "+(x.seller||"")+", aapke mobile ke sambandh mein Sell My Phone se sampark kar rahe hain.");
   wa.textContent="WhatsApp";
   div.append(heading,info,extra,status,save,wa);
   area.append(div);
  });
 }catch(err){area.textContent="रिक्वेस्ट लोड नहीं हुई: "+err.message;}
};

window.testScreen=()=>{
 document.getElementById("testResult").textContent="स्क्रीन के रंग और पिक्सल ध्यान से देखें।";
 document.body.style.background="#dbeafe";
 setTimeout(()=>document.body.style.background="#f1f5f9",2000);
};
window.testTouch=()=>{
 document.getElementById("touchArea").classList.remove("hidden");
 document.getElementById("testResult").textContent="नीले बॉक्स को अलग-अलग जगह छुएँ।";
};
window.testCamera=async()=>{
 try{
  const stream=await navigator.mediaDevices.getUserMedia({video:true});
  const v=document.getElementById("cameraVideo");
  v.srcObject=stream;v.classList.remove("hidden");
  document.getElementById("stopCamera").classList.remove("hidden");
  message("testResult","Camera चालू है।");
 }catch(e){message("testResult","Camera अनुमति नहीं मिली: "+e.message);}
};
window.stopMedia=()=>{
 const v=document.getElementById("cameraVideo");
 if(v.srcObject)v.srcObject.getTracks().forEach(t=>t.stop());
 v.srcObject=null;v.classList.add("hidden");
 document.getElementById("stopCamera").classList.add("hidden");
};
window.testMic=async()=>{
 try{
  const s=await navigator.mediaDevices.getUserMedia({audio:true});
  s.getTracks().forEach(t=>t.stop());
  message("testResult","Microphone permission मिल गई। आवाज की गुणवत्ता की पूरी जाँच नहीं है।");
 }catch(e){message("testResult","Microphone अनुमति नहीं मिली: "+e.message);}
};
window.testBattery=async()=>{
 if(!navigator.getBattery){message("testResult","इस browser में Battery API उपलब्ध नहीं है।");return;}
 const b=await navigator.getBattery();
 message("testResult",`Battery: ${Math.round(b.level*100)}% | Charging: ${b.charging?"हाँ":"नहीं"}`);
};
window.testNetwork=()=>{
 const n=navigator.connection||navigator.mozConnection||navigator.webkitConnection;
 message("testResult",n?`Network: ${n.effectiveType||"अज्ञात"} | Speed estimate: ${n.downlink||"अज्ञात"} Mbps`:"Network जानकारी इस browser में उपलब्ध नहीं है।");
};
window.testMotion=()=>{
 if(!("DeviceMotionEvent" in window)){message("testResult","Motion sensor उपलब्ध नहीं है।");return;}
 message("testResult","फोन को धीरे से हिलाएँ। Sensor support browser पर निर्भर है।");
 window.addEventListener("devicemotion",e=>{
  const a=e.accelerationIncludingGravity;
  if(a)message("testResult",`Motion: X ${Math.round(a.x||0)}, Y ${Math.round(a.y||0)}, Z ${Math.round(a.z||0)}`);
 },{once:true});
};
</script>
</body>
</html>
