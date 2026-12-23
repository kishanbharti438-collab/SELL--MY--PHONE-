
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
header{background:#111827;color:white;padding:22px 16px;text-align:center}
header h1{margin:0;font-size:28px}
header p{margin:8px 0 0;color:#cbd5e1}
nav{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;padding:12px;background:white;position:sticky;top:0;z-index:2}
button,.btn{border:0;border-radius:9px;padding:12px 16px;background:#2563eb;color:white;font-weight:bold;cursor:pointer;text-decoration:none;display:inline-block}
button:disabled{opacity:.5}
nav button{background:#e2e8f0;color:#172033}
main{max-width:850px;margin:18px auto;padding:0 12px}
.card{background:white;border-radius:14px;padding:18px;margin-bottom:16px;box-shadow:0 3px 14px #0000000d}
h2{margin-top:0}
input,textarea{width:100%;padding:12px;margin:7px 0 13px;border:1px solid #cbd5e1;border-radius:8px;font-size:16px}
label{font-weight:bold;font-size:14px}
small,.muted{color:#64748b}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.grid button{width:100%;background:#334155}
.full{width:100%}
.green{background:#15803d}
.red{background:#b91c1c}
.item{border:1px solid #e2e8f0;border-radius:10px;padding:12px;margin:10px 0;overflow-wrap:anywhere}
.item img{max-width:100%;max-height:220px;object-fit:contain;border-radius:8px}
.status{padding:5px 9px;border-radius:20px;background:#fef3c7;color:#92400e;font-size:12px}
.hidden{display:none}
footer{text-align:center;color:#64748b;padding:25px}
.notice{background:#eff6ff;padding:12px;border-radius:9px;color:#1e40af}
</style>
</head>
<body>
<header>
<h1>Sell My Phone</h1>
<p>पुराना मोबाइल बेचें • सही जानकारी • आसान प्रक्रिया</p>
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
<p>अपने मोबाइल की जानकारी भेजें। हमारी टीम आपसे संपर्क करेगी।</p>
<button class="full" onclick="showPage('sell')">मोबाइल बेचने की रिक्वेस्ट भेजें</button>
<p style="margin-top:16px"><a class="btn green full" href="https://wa.me/916367592356?text=Namaste%2C%20mujhe%20mobile%20bechna%20hai" target="_blank">WhatsApp पर संपर्क करें</a></p>
<div class="notice">मोबाइल की जाँच के बाद अंतिम कीमत तय की जाएगी।</div>
</div>
<div class="card">
<h2>हमारी सुविधा</h2>
<ul>
<li>मोबाइल बेचने की रिक्वेस्ट</li>
<li>फोटो और मोबाइल की जानकारी</li>
<li>Admin द्वारा रिक्वेस्ट की जाँच</li>
<li>मोबाइल के कुछ बेसिक टेस्ट</li>
</ul>
</div>
</section>

<section id="sell" class="page hidden">
<div class="card">
<h2>मोबाइल बेचने का फॉर्म</h2>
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
<label>मोबाइल की फोटो (वैकल्पिक, अधिकतम 5 MB)</label>
<input id="photo" type="file" accept="image/*">
<label>मोबाइल की स्थिति / अन्य जानकारी</label>
<textarea id="details" maxlength="1000" rows="4" placeholder="मोबाइल कितना पुराना है, स्क्रीन/बैटरी की स्थिति आदि"></textarea>
<button id="submitBtn" class="full" type="submit">रिक्वेस्ट भेजें</button>
</form>
<p id="formMsg" class="muted"></p>
</div>
</section>

<section id="check" class="page hidden">
<div class="card">
<h2>Mobile Check</h2>
<p class="muted">ये फोन के कुछ बेसिक ब्राउज़र टेस्ट हैं। ये पूरी हार्डवेयर जाँच या खराबी की गारंटी नहीं देते।</p>
<div class="grid">
<button onclick="testScreen()">Screen Test</button>
<button onclick="testTouch()">Touch Test</button>
<button onclick="testCamera()">Camera Test</button>
<button onclick="testMic()">Microphone Test</button>
<button onclick="testBattery()">Battery Info</button>
<button onclick="testNetwork()">Network Info</button>
<button onclick="testMotion()">Motion Test</button>
</div>
<div id="testResult" class="item" style="margin-top:14px">टेस्ट चुनें।</div>
<div id="touchArea" class="hidden item" style="height:160px;background:#dbeafe;text-align:center;padding-top:55px" onclick="this.innerText='Touch काम कर रहा है ✓'">यहाँ स्क्रीन को छुएँ</div>
<video id="cameraVideo" class="hidden" autoplay playsinline style="width:100%;margin-top:10px"></video>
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
<input id="adminPassword" type="password" placeholder="Firebase Auth password">
<button class="full" onclick="adminLogin()">Login</button>
</div>
<div id="adminPanel" class="hidden">
<p class="notice">Admin Login सफल। ग्राहक की रिक्वेस्ट नीचे दिखाई देंगी।</p>
<button class="red" onclick="adminLogout()">Logout</button>
<button onclick="loadRequests()">Refresh</button>
<div id="requests"><p>रिक्वेस्ट लोड हो रही हैं...</p></div>
</div>
<p id="adminMsg" class="muted"></p>
</div>
</section>
</main>

<footer>Sell My Phone • WhatsApp: 6367592356</footer>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-app.js";
import { getAuth, signInAnonymously, signInWithEmailAndPassword, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-auth.js";
import { getFirestore, collection, addDoc, getDocs, query, orderBy, serverTimestamp, doc, updateDoc } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-firestore.js";
import { getStorage, ref, uploadBytes, getDownloadURL } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-storage.js";

const firebaseConfig = {
  apiKey: "AIzaSyAWnqdmfEyh3MQe7ZUFpuQPX5cyS2D_qoc",
  authDomain: "sell-my-phone-f9025.firebaseapp.com",
  databaseURL: "https://sell-my-phone-f9025-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "sell-my-phone-f9025",
  storageBucket: "sell-my-phone-f9025.firebasestorage.app",
  messagingSenderId: "1089742221736",
  appId: "1:1089742221736:web:d70552c4d160f2de40ad9d",
  measurementId: "G-G4S09R32H0"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const storage = getStorage(app);
const ADMIN_EMAIL = "kishanbharti438@gmail.com";

window.showPage = function(id){
 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));
 document.getElementById(id).classList.remove("hidden");
};
function msg(id,text){document.getElementById(id).textContent=text;}

async function ensureCustomerAuth(){
 if(!auth.currentUser) await signInAnonymously(auth);
 if(auth.currentUser && !auth.currentUser.isAnonymous) {
   await signOut(auth);
   await signInAnonymously(auth);
 }
 return auth.currentUser;
}

document.getElementById("sellForm").addEventListener("submit",async e=>{
 e.preventDefault();
 const btn=document.getElementById("submitBtn");
 const file=document.getElementById("photo").files[0];
 const mobile=document.getElementById("mobile").value.trim();
 const price=Number(document.getElementById("price").value);
 if(!/^[6-9][0-9]{9}$/.test(mobile)){msg("formMsg","सही 10 अंकों का मोबाइल नंबर डालें।");return;}
 if(!Number.isFinite(price)||price<1||price>1000000){msg("formMsg","सही कीमत डालें।");return;}
 if(file && (!file.type.startsWith("image/") || file.size>5*1024*1024)){msg("formMsg","फोटो JPG/PNG जैसी image हो और 5 MB से छोटी हो।");return;}
 btn.disabled=true; btn.textContent="भेजा जा रहा है...";
 try{
  const user=await ensureCustomerAuth();
  let imagePath="";
  if(file){
   imagePath=`requestImages/${user.uid}/${Date.now()}_${file.name.replace(/[^a-zA-Z0-9._-]/g,"_")}`;
   await uploadBytes(ref(storage,imagePath),file,{contentType:file.type});
  }
  await addDoc(collection(db,"Requests"),{
   uid:user.uid,
   seller:document.getElementById("seller").value.trim(),
   mobile,
   brand:document.getElementById("brand").value.trim(),
   model:document.getElementById("model").value.trim(),
   price,
   details:document.getElementById("details").value.trim(),
   imagePath,
   status:"नई रिक्वेस्ट",
   createdAt:serverTimestamp()
  });
  msg("formMsg","आपकी रिक्वेस्ट सफलतापूर्वक भेज दी गई है। धन्यवाद!");
  e.target.reset();
 }catch(err){
  console.error(err);
  msg("formMsg","रिक्वेस्ट नहीं भेजी गई: "+(err.code||err.message));
 }finally{
  btn.disabled=false;btn.textContent="रिक्वेस्ट भेजें";
 }
});

window.adminLogin=async function(){
 const email=document.getElementById("adminEmail").value.trim();
 const password=document.getElementById("adminPassword").value;
 if(email.toLowerCase()!==ADMIN_EMAIL){msg("adminMsg","यह Admin Email सही नहीं है।");return;}
 try{await signInWithEmailAndPassword(auth,email,password);msg("adminMsg","Login सफल।");}
 catch(err){msg("adminMsg","Login नहीं हुआ: "+err.message);}
};
window.adminLogout=async function(){await signOut(auth);};
onAuthStateChanged(auth,user=>{
 const isAdmin=!!user && !user.isAnonymous && user.email===ADMIN_EMAIL;
 document.getElementById("loginBox").classList.toggle("hidden",isAdmin);
 document.getElementById("adminPanel").classList.toggle("hidden",isAdmin);
 if(isAdmin) loadRequests();
});

window.loadRequests=async function(){
 const area=document.getElementById("requests");
 const user=auth.currentUser;
 if(!user||user.email!==ADMIN_EMAIL){area.textContent="पहले Admin Login करें।";return;}
 area.textContent="लोड हो रहा है...";
 try{
  const q=query(collection(db,"Requests"),orderBy("createdAt","desc"));
  const snap=await getDocs(q);
  area.innerHTML="";
  if(snap.empty){area.textContent="अभी कोई रिक्वेस्ट नहीं है।";return;}
  for(const d of snap.docs){
   const x=d.data();
   const div=document.createElement("div");div.className="item";
   const title=document.createElement("h3");title.textContent=(x.brand||"")+" "+(x.model||"");
   const details=document.createElement("p");
   details.textContent=`नाम: ${x.seller||""} | फोन: ${x.mobile||""} | कीमत: ₹${x.price||""} | स्थिति: ${x.status||""}`;
   const more=document.createElement("p");more.textContent=x.details||"कोई अतिरिक्त जानकारी नहीं";
   div.append(title,details,more);
   if(x.imagePath){
    try{
     const url=await getDownloadURL(ref(storage,x.imagePath));
     const img=document.createElement("img");img.src=url;img.alt="मोबाइल फोटो";div.append(img);
    }catch(err){const p=document.createElement("p");p.textContent="फोटो अभी उपलब्ध नहीं।";div.append(p);}
   }
   const status=document.createElement("select");
   ["नई रिक्वेस्ट","ग्राहक से संपर्क किया","जाँच के लिए बुलाया","खरीद लिया","रद्द"].forEach(s=>{
    const o=document.createElement("option");o.value=s;o.textContent=s;if(s===x.status)o.selected=true;status.append(o);
   });
   const save=document.createElement("button");save.textContent="स्थिति अपडेट करें";
   save.onclick=async()=>{
    try{await updateDoc(doc(db,"Requests",d.id),{status:status.value});alert("स्थिति अपडेट हो गई।");}
    catch(err){alert("अपडेट नहीं हुआ: "+err.message);}
   };
   const wa=document.createElement("a");wa.className="btn green";wa.target="_blank";wa.href="https://wa.me/91"+encodeURIComponent(x.mobile||"")+"?text="+encodeURIComponent("Namaste "+(x.seller||"")+", aapke mobile ke sambandh mein Sell My Phone se sampark kar rahe hain.");wa.textContent="WhatsApp";
   div.append(status,save,wa);area.append(div);
  }
 }catch(err){area.textContent="लोड नहीं हुआ: "+err.message;}
};

window.testScreen=()=>{document.getElementById("testResult").textContent="स्क्रीन पर रंग और पिक्सल देखने के लिए स्क्रीन को ध्यान से जाँचें।";document.body.style.background="#dbeafe";setTimeout(()=>document.body.style.background="#f1f5f9",2500);};
window.testTouch=()=>{document.getElementById("touchArea").classList.remove("hidden");document.getElementById("testResult").textContent="नीले बॉक्स को अलग-अलग जगह छुएँ।";};
window.testCamera=async()=>{
 try{const stream=await navigator.mediaDevices.getUserMedia({video:true});const v=document.getElementById("cameraVideo");v.srcObject=stream;v.classList.remove("hidden");document.getElementById("stopCamera").classList.remove("hidden");document.getElementById("testResult").textContent="Camera चालू है।";}
 catch(e){document.getElementById("testResult").textContent="Camera अनुमति नहीं मिली या उपलब्ध नहीं है: "+e.message;}
};
window.stopMedia=()=>{const v=document.getElementById("cameraVideo");if(v.srcObject)v.srcObject.getTracks().forEach(t=>t.stop());v.srcObject=null;v.classList.add("hidden");document.getElementById("stopCamera").classList.add("hidden");};
window.testMic=async()=>{
 try{const s=await navigator.mediaDevices.getUserMedia({audio:true});s.getTracks().forEach(t=>t.stop());document.getElementById("testResult").textContent="Microphone permission मिल गई। यह आवाज की गुणवत्ता की पूरी जाँच नहीं है।";}
 catch(e){document.getElementById("testResult").textContent="Microphone अनुमति नहीं मिली: "+e.message;}
};
window.testBattery=async()=>{
 if(!navigator.getBattery){document.getElementById("testResult").textContent="इस browser में Battery API उपलब्ध नहीं है।";return;}
 const b=await navigator.getBattery();document.getElementById("testResult").textContent=`Battery level: ${Math.round(b.level*100)}% | Charging: ${b.charging?"हाँ":"नहीं"}`;
};
window.testNetwork=()=>{
 const n=navigator.connection||navigator.mozConnection||navigator.webkitConnection;
 document.getElementById("testResult").textContent=n?`Network: ${n.effectiveType||"अज्ञात"} | Speed estimate: ${n.downlink||"अज्ञात"} Mbps`:"इस browser में network details उपलब्ध नहीं हैं।";
};
window.testMotion=()=>{
 if(!("DeviceMotionEvent" in window)){document.getElementById("testResult").textContent="Motion sensor इस browser में उपलब्ध नहीं है।";return;}
 document.getElementById("testResult").textContent="फोन को धीरे से हिलाएँ। Motion sensor की अनुमति और support browser पर निर्भर है।";
 window.addEventListener("devicemotion",e=>{
  const a=e.accelerationIncludingGravity;
  if(a)document.getElementById("testResult").textContent=`Motion sensor: X ${Math.round(a.x||0)}, Y ${Math.round(a.y||0)}, Z ${Math.round(a.z||0)}`;
 },{once:true});
};
</script>
</body>
</html>
