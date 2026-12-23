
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
header h1{margin:0;font-size:27px}
header p{margin:8px 0 0;color:#cbd5e1}
main{max-width:850px;margin:18px auto;padding:0 12px}
.card{background:white;border-radius:14px;padding:17px;margin:14px 0;box-shadow:0 2px 10px #0000000c}
h2{font-size:20px;margin:0 0 14px}
h3{font-size:17px;margin:12px 0}
label{display:block;font-weight:bold;margin:12px 0 6px}
input,select,textarea{width:100%;padding:12px;border:1px solid #cbd5e1;border-radius:9px;font-size:16px;background:white}
textarea{min-height:75px}
button{border:0;border-radius:9px;padding:12px 16px;font-size:15px;font-weight:bold;background:#2563eb;color:white;cursor:pointer;margin:5px 4px 5px 0}
button.secondary{background:#475569}
button.green{background:#15803d}
button.red{background:#b91c1c}
button:disabled{opacity:.5}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
small,.muted{color:#64748b}
.status{padding:5px 9px;border-radius:20px;background:#e2e8f0;display:inline-block;font-size:12px}
.result{padding:10px;background:#f8fafc;border-radius:8px;margin:7px 0}
video{width:100%;max-width:340px;background:#111;border-radius:10px;display:block;margin:10px 0}
.hidden{display:none!important}
.phonecard{border:1px solid #e2e8f0;padding:13px;border-radius:10px;margin:12px 0}
.phonecard img{max-width:130px;max-height:130px;object-fit:cover;border-radius:8px}
footer{text-align:center;padding:25px;color:#64748b}
@media(max-width:520px){.grid{grid-template-columns:1fr}header h1{font-size:23px}}
</style>
</head>
<body>
<header>
<h1>📱 Sell My Phone</h1>
<p>पुराना मोबाइल बेचें • मोबाइल की जाँच करें • सही कीमत पाएँ</p>
</header>

<main>
<section class="card">
<h2>मोबाइल बेचने का फॉर्म</h2>
<form id="sellForm">
<label>आपका नाम *</label>
<input id="customerName" required placeholder="अपना नाम लिखें">

<label>मोबाइल नंबर *</label>
<input id="mobileNumber" type="tel" required pattern="[0-9]{10}" maxlength="10" placeholder="10 अंकों का मोबाइल नंबर">

<label>शहर *</label>
<input id="city" required placeholder="आपका शहर">

<div class="grid">
<div>
<label>मोबाइल कंपनी *</label>
<select id="brand" required>
<option value="">कंपनी चुनें</option>
<option>Apple</option><option>Samsung</option><option>Redmi</option>
<option>Realme</option><option>Vivo</option><option>Oppo</option>
<option>OnePlus</option><option>Motorola</option><option>iQOO</option>
<option>Infinix</option><option>अन्य</option>
</select>
</div>
<div>
<label>मोबाइल मॉडल *</label>
<input id="model" required placeholder="जैसे Redmi Note 12">
</div>
</div>

<div class="grid">
<div>
<label>RAM</label>
<select id="ram">
<option>2 GB</option><option>3 GB</option><option>4 GB</option>
<option>6 GB</option><option>8 GB</option><option>12 GB</option><option>16 GB</option>
</select>
</div>
<div>
<label>Storage</label>
<select id="storage">
<option>32 GB</option><option>64 GB</option><option>128 GB</option>
<option>256 GB</option><option>512 GB</option><option>1 TB</option>
</select>
</div>
</div>

<label>मोबाइल की उम्र</label>
<select id="age">
<option>6 महीने से कम</option><option>6 महीने से 1 साल</option>
<option>1 से 2 साल</option><option>2 से 3 साल</option><option>3 साल से ज्यादा</option>
</select>

<label>मोबाइल की स्थिति</label>
<select id="condition">
<option>बहुत अच्छी</option><option>अच्छी</option><option>औसत</option><option>खराब</option>
</select>

<label>आपकी मांगी हुई कीमत ₹ *</label>
<input id="askingPrice" type="number" min="1" required placeholder="जैसे 5000">

<label>मोबाइल की फोटो</label>
<input id="phonePhoto" type="file" accept="image/*" capture="environment">
<small>एक फोटो चुनें। अधिकतम 8 MB।</small>

<label>अन्य जानकारी</label>
<textarea id="extraInfo" placeholder="मोबाइल में कोई खराबी, बिल या बॉक्स की जानकारी"></textarea>

<div class="result">
<strong>मोबाइल टेस्टिंग</strong>
<p class="muted">नीचे दिए गए टेस्ट चलाकर उनकी रिपोर्ट रिक्वेस्ट के साथ भेज सकते हैं।</p>
<button type="button" class="secondary" id="runTests">मोबाइल टेस्ट शुरू करें</button>
<div id="testResults" class="muted">अभी टेस्ट नहीं हुआ है।</div>
</div>

<button type="submit" class="green" id="submitBtn">मोबाइल बेचने की रिक्वेस्ट भेजें</button>
<p id="formMessage" role="status"></p>
</form>
</section>

<section class="card">
<h2>मोबाइल टेस्टिंग</h2>
<p class="muted">कैमरा और माइक की अनुमति आपके फोन के ब्राउज़र में माँगी जाएगी।</p>
<button type="button" id="cameraTest">📷 कैमरा टेस्ट</button>
<button type="button" id="micTest" class="secondary">🎤 माइक टेस्ट</button>
<video id="cameraVideo" autoplay playsinline muted class="hidden"></video>
<div id="hardwareResult" class="result">टेस्ट शुरू करने के लिए बटन दबाएँ।</div>
</section>

<section class="card">
<h2>🔐 एडमिन लॉगिन</h2>
<div id="loginArea">
<label>एडमिन ईमेल</label>
<input id="adminEmail" type="email" placeholder="Admin email">
<label>पासवर्ड</label>
<input id="adminPassword" type="password" placeholder="पासवर्ड">
<button id="loginBtn">लॉगिन करें</button>
<p id="loginMessage" role="status"></p>
</div>
<div id="adminArea" class="hidden">
<p>एडमिन लॉगिन सफल।</p>
<button id="refreshBtn" class="secondary">रिक्वेस्ट रीफ्रेश करें</button>
<button id="logoutBtn" class="red">लॉगआउट</button>
<h3>ग्राहकों की रिक्वेस्ट</h3>
<div id="requestsList">लोड हो रहा है...</div>
<h3>खरीदे गए मोबाइल</h3>
<div id="phonesList">लोड हो रहा है...</div>
</div>
</section>
</main>

<footer>Sell My Phone • सुरक्षित और आसान मोबाइल बिक्री</footer>

<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
import {
 getAuth,onAuthStateChanged,signInAnonymously,
 signInWithEmailAndPassword,signOut
} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-auth.js";
import {
 getFirestore,collection,addDoc,query,orderBy,onSnapshot,
 doc,updateDoc,serverTimestamp
} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";
import {
 getStorage,ref,uploadBytes,getDownloadURL
} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-storage.js";

const firebaseConfig = {
 apiKey: "AIzaSyAWnqdmfEyh3MQe7ZUFpuQPX5cyS2D_qoc",
 authDomain: "sell-my-phone-f9025.firebaseapp.com",
 databaseURL: "https://sell-my-phone-f9025-default-rtdb.asia-southeast1.firebasedatabase.app",
 projectId: "sell-my-phone-f9025",
 storageBucket: "sell-my-phone-f9025.firebasestorage.app",
 messagingSenderId: "1089742221736",
 appId: "1:1089742221736:web:676855d47d577c1540ad9d",
 measurementId: "G-JLQ1H1P7SP"
};

const ADMIN_EMAIL = "kishanbharti438@gmail.com";
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const storage = getStorage(app);

const $ = id => document.getElementById(id);
let testReport = {};
let stopRequests = null;
let stopPhones = null;

function message(id,text,color="#166534"){
 $(id).textContent=text;
 $(id).style.color=color;
}
function esc(value){
 return String(value ?? "").replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}
function money(value){
 return "₹"+Number(value||0).toLocaleString("en-IN");
}

async function getUser(){
 if(auth.currentUser) return auth.currentUser;
 const credential=await signInAnonymously(auth);
 return credential.user;
}

$("runTests").addEventListener("click",async()=>{
 const results=[];
 testReport={};
 testReport.touch=("ontouchstart" in window || navigator.maxTouchPoints>0);
 testReport.internet=navigator.onLine;
 testReport.browser=navigator.userAgent;
 testReport.screen=screen.width+" × "+screen.height;
 results.push("टच स्क्रीन सपोर्ट: "+(testReport.touch?"उपलब्ध":"नहीं मिला"));
 results.push("इंटरनेट कनेक्शन: "+(testReport.internet?"कनेक्टेड":"ऑफलाइन"));
 results.push("स्क्रीन: "+testReport.screen);
 results.push("ब्राउज़र/डिवाइस जानकारी उपलब्ध");
 try{
  if(navigator.getBattery){
   const b=await navigator.getBattery();
   testReport.battery=b.level!==undefined?Math.round(b.level*100)+"%":"जानकारी उपलब्ध नहीं";
   testReport.charging=b.charging?"चार्ज हो रहा है":"चार्ज नहीं हो रहा";
   results.push("बैटरी स्तर: "+testReport.battery);
   results.push("बैटरी स्थिति: "+testReport.charging);
  }else{
   testReport.battery="इस ब्राउज़र में उपलब्ध नहीं";
   results.push("बैटरी हेल्थ API: उपलब्ध नहीं");
  }
 }catch(e){
  testReport.battery="जाँच उपलब्ध नहीं";
  results.push("बैटरी जानकारी नहीं मिल सकी");
 }
 testReport.checkedAt=new Date().toLocaleString("hi-IN");
 $("testResults").innerHTML=results.map(x=>"<div>✓ "+esc(x)+"</div>").join("");
});

async function mediaTest(kind){
 if(!navigator.mediaDevices?.getUserMedia){
  message("hardwareResult","इस ब्राउज़र में कैमरा/माइक टेस्ट उपलब्ध नहीं है।","#b91c1c");
  return;
 }
 try{
  const stream=await navigator.mediaDevices.getUserMedia(
   kind==="video"?{video:true}:{audio:true}
  );
  if(kind==="video"){
   $("cameraVideo").srcObject=stream;
   $("cameraVideo").classList.remove("hidden");
   message("hardwareResult","कैमरा चालू हुआ। कैमरा टेस्ट सफल।");
  }else{
   message("hardwareResult","माइक की अनुमति मिली। माइक टेस्ट सफल।");
  }
  setTimeout(()=>stream.getTracks().forEach(t=>t.stop()),kind==="video"?15000:3000);
 }catch(e){
  message("hardwareResult","टेस्ट नहीं हो पाया: अनुमति दें और दोबारा कोशिश करें।","#b91c1c");
 }
}
$("cameraTest").onclick=()=>mediaTest("video");
$("micTest").onclick=()=>mediaTest("audio");

$("sellForm").addEventListener("submit",async e=>{
 e.preventDefault();
 const btn=$("submitBtn");
 btn.disabled=true;
 message("formMessage","रिक्वेस्ट भेजी जा रही है...","#1d4ed8");
 try{
  const user=await getUser();
  let photoURL="";
  const file=$("phonePhoto").files[0];
  if(file){
   if(file.size>8*1024*1024) throw new Error("फोटो 8 MB से छोटी रखें।");
   if(!file.type.startsWith("image/")) throw new Error("कृपया फोटो फाइल चुनें।");
   const path="requestPhotos/"+user.uid+"/"+Date.now()+"_"+file.name.replace(/[^a-zA-Z0-9._-]/g,"_");
   const fileRef=ref(storage,path);
   await uploadBytes(fileRef,file,{contentType:file.type});
   photoURL=await getDownloadURL(fileRef);
  }
  const data={
   customerUid:user.uid,
   name:$("customerName").value.trim(),
   mobile:$("mobileNumber").value.trim(),
   city:$("city").value.trim(),
   brand:$("brand").value,
   model:$("model").value.trim(),
   ram:$("ram").value,
   storage:$("storage").value,
   age:$("age").value,
   condition:$("condition").value,
   askingPrice:Number($("askingPrice").value),
   photoURL,
   photoPath:file?("requestPhotos/"+user.uid+"/"+Date.now()+"_"+file.name.replace(/[^a-zA-Z0-9._-]/g,"_")):"",
   extraInfo:$("extraInfo").value.trim(),
   testReport,
   status:"जाँच बाकी",
   offeredPrice:0,
   createdAt:serverTimestamp()
  };
  await addDoc(collection(db,"Requests"),data);
  $("sellForm").reset();
  testReport={};
  $("testResults").textContent="अभी टेस्ट नहीं हुआ है।";
  message("formMessage","रिक्वेस्ट सफलतापूर्वक भेज दी गई! धन्यवाद।");
 }catch(err){
  console.error(err);
  message("formMessage","समस्या: "+(err.message||"रिक्वेस्ट नहीं भेजी जा सकी"),"#b91c1c");
 }finally{
  btn.disabled=false;
 }
});

function showAdmin(user){
 const isAdmin=user && user.email===ADMIN_EMAIL;
 $("loginArea").classList.toggle("hidden",!!isAdmin);
 $("adminArea").classList.toggle("hidden",!isAdmin);
 if(isAdmin) watchAdminData();
 else stopAdminWatch();
}
function stopAdminWatch(){
 if(stopRequests){stopRequests();stopRequests=null;}
 if(stopPhones){stopPhones();stopPhones=null;}
}
function stopAdminWatchSafe(){
 stopAdminWatch();
}
function watchAdminData(){
 stopAdminWatchSafe();
 const rq=query(collection(db,"Requests"),orderBy("createdAt","desc"));
 stopRequests=onSnapshot(rq,snap=>{
  $("requestsList").innerHTML="";
  if(snap.empty){$("requestsList").textContent="अभी कोई रिक्वेस्ट नहीं है।";return;}
  snap.forEach(item=>{
   const d=item.data();
   const el=document.createElement("div");
   el.className="phonecard";
   el.innerHTML=`
    <h3>${esc(d.name)} — ${esc(d.brand)} ${esc(d.model)}</h3>
    ${d.photoURL?`<img src="${esc(d.photoURL)}" alt="मोबाइल फोटो">`:""}
    <p>मोबाइल: ${esc(d.mobile)} | शहर: ${esc(d.city)}</p>
    <p>RAM: ${esc(d.ram)} | Storage: ${esc(d.storage)}</p>
    <p>उम्र: ${esc(d.age)} | स्थिति: ${esc(d.condition)}</p>
    <p>मांगी कीमत: ${money(d.askingPrice)}</p>
    <p>टेस्ट रिपोर्ट: ${esc(JSON.stringify(d.testReport||{}))}</p>
    <p>अन्य जानकारी: ${esc(d.extraInfo)}</p>
    <p><span class="status">${esc(d.status)}</span></p>
    <label>नई कीमत ₹</label>
    <input type="number" min="0" id="price_${item.id}" value="${Number(d.offeredPrice||0)}">
    <label>स्टेटस</label>
    <select id="status_${item.id}">
     ${["जाँच बाकी","जाँच जारी","कीमत बताई गई","ग्राहक से बात बाकी","खरीद लिया","रद्द"].map(s=>`<option ${d.status===s?"selected":""}>${s}</option>`).join("")}
    </select>
    <button data-save="${item.id}">कीमत और स्टेटस सेव करें</button>
    <button class="green" data-buy="${item.id}" ${d.purchasedPhoneId?"disabled":""}>खरीदे गए मोबाइल में जोड़ें</button>
    ${d.purchasedPhoneId?"<p>यह मोबाइल खरीदे गए रिकॉर्ड में जोड़ा जा चुका है।":""}
   `;
   $("requestsList").appendChild(el);
  });
 });
 const ph=query(collection(db,"Phones"),orderBy("createdAt","desc"));
 stopPhones=onSnapshot(ph,snap=>{
  $("phonesList").innerHTML="";
  if(snap.empty){$("phonesList").textContent="अभी खरीदे गए मोबाइल का रिकॉर्ड नहीं है।";return;}
  snap.forEach(item=>{
   const d=item.data();
   const el=document.createElement("div");
   el.className="result";
   el.innerHTML=`<strong>${esc(d.brand)} ${esc(d.model)}</strong>
    <p>ग्राहक: ${esc(d.customerName)} | ${esc(d.mobile)}</p>
    <p>खरीद कीमत: ${money(d.purchasePrice)}</p>
    <p>रिकॉर्ड ID: ${esc(item.id)}</p>`;
   $("phonesList").appendChild(el);
  });
 });
}

$("requestsList").addEventListener("click",async e=>{
 const saveId=e.target.dataset.save;
 const buyId=e.target.dataset.buy;
 try{
  if(saveId){
   const price=Number($("price_"+saveId).value);
   const status=$("status_"+saveId).value;
   await updateDoc(doc(db,"Requests",saveId),{
    offeredPrice:price,status,updatedAt:serverTimestamp()
   });
   alert("कीमत और स्टेटस सेव हो गए।");
  }
  if(buyId){
   const snapData=await new Promise((resolve,reject)=>{
    const stop=onSnapshot(doc(db,"Requests",buyId),s=>{
     stop(); if(s.exists()) resolve(s.data()); else reject(new Error("रिक्वेस्ट नहीं मिली"));
    },reject);
   });
   const purchasePrice=Number(prompt("इस मोबाइल की खरीद कीमत ₹ लिखें:","0"));
   if(!Number.isFinite(purchasePrice)||purchasePrice<=0) return;
   const phoneRef=await addDoc(collection(db,"Phones"),{
    customerName:snapData.name,
    mobile:snapData.mobile,
    city:snapData.city,
    brand:snapData.brand,
    model:snapData.model,
    ram:snapData.ram,
    storage:snapData.storage,
    condition:snapData.condition,
    purchasePrice,
    photoURL:snapData.photoURL||"",
    sourceRequestId:buyId,
    createdAt:serverTimestamp()
   });
   await updateDoc(doc(db,"Requests",buyId),{
    status:"खरीद लिया",purchasedPhoneId:phoneRef.id,
    updatedAt:serverTimestamp()
   });
   alert("मोबाइल खरीदे गए रिकॉर्ड में जोड़ दिया गया।");
  }
 }catch(err){
  console.error(err);
  alert("काम पूरा नहीं हुआ: "+err.message);
 }
});

$("loginBtn").onclick=async()=>{
 message("loginMessage","लॉगिन हो रहा है...","#1d4ed8");
 try{
  const email=$("adminEmail").value.trim();
  const password=$("adminPassword").value;
  const credential=await signInWithEmailAndPassword(auth,email,password);
  if(credential.user.email!==ADMIN_EMAIL){
   await signOut(auth);
   throw new Error("यह एडमिन ईमेल अधिकृत नहीं है।");
  }
  message("loginMessage","लॉगिन सफल।");
 }catch(err){
  message("loginMessage","लॉगिन नहीं हुआ: "+err.message,"#b91c1c");
 }
};
$("logoutBtn").onclick=async()=>{stopAdminWatch();await signOut(auth);};
$("refreshBtn").onclick=()=>watchAdminData();

onAuthStateChanged(auth,user=>{
 showAdmin(user);
});
</script>
</body>
</html>
