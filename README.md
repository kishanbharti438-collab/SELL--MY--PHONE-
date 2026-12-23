
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#111827">
<title>Sell My Phone</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f1f5f9;color:#172033}
header{background:#111827;color:white;padding:20px;text-align:center}
header h1{margin:0;font-size:26px}
nav{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;padding:12px;background:white;position:sticky;top:0}
button{border:0;border-radius:9px;padding:12px 16px;background:#2563eb;color:white;font-weight:bold;cursor:pointer}
nav button{background:#e2e8f0;color:#111827}
main{max-width:850px;margin:auto;padding:15px}
.card{background:white;padding:18px;border-radius:14px;margin:14px 0;box-shadow:0 2px 10px #0001}
input,textarea,select{width:100%;padding:13px;margin:7px 0 13px;border:1px solid #cbd5e1;border-radius:8px;font-size:16px}
label{font-weight:bold}
h2{margin-top:0}
.green{background:#15803d}
.orange{background:#ea580c}
.red{background:#dc2626}
.hidden{display:none}
.item{border:1px solid #ddd;border-radius:10px;padding:12px;margin:10px 0}
.item img{max-width:100%;max-height:180px;object-fit:contain}
small{color:#64748b}
footer{text-align:center;padding:20px;color:#64748b}
</style>
</head>
<body>
<header>
<h1>Sell My Phone</h1>
<p>पुराना मोबाइल बेचें और सही कीमत पाएँ</p>
</header>

<nav>
<button onclick="showPage('home')">Home</button>
<button onclick="showPage('sell')">मोबाइल बेचें</button>
<button onclick="showPage('phones')">मोबाइल देखें</button>
<button onclick="showPage('test')">Mobile Test</button>
<button onclick="showPage('admin')">Admin</button>
</nav>

<main>
<section id="home" class="page">
<div class="card">
<h2>Sell My Phone में आपका स्वागत है</h2>
<p>अपने पुराने मोबाइल की जानकारी भरें और बेचने के लिए संपर्क करें।</p>
<button onclick="showPage('sell')">अभी मोबाइल बेचें</button>
<button class="green" onclick="whatsapp('नमस्ते, मुझे अपना मोबाइल बेचना है।')">WhatsApp संपर्क</button>
</div>
<div class="card">
<h2>हमारी सुविधाएँ</h2>
<p>✔ मोबाइल बेचने का फॉर्म</p>
<p>✔ मोबाइल लिस्टिंग</p>
<p>✔ मोबाइल टेस्टिंग टूल</p>
<p>✔ WhatsApp संपर्क</p>
<p>✔ Admin Dashboard</p>
</div>
</section>

<section id="sell" class="page hidden">
<div class="card">
<h2>अपना मोबाइल बेचें</h2>
<form id="sellForm">
<label>आपका नाम</label>
<input id="seller" required maxlength="100">
<label>मोबाइल नंबर</label>
<input id="mobile" required type="tel" pattern="[6-9][0-9]{9}" maxlength="10">
<label>मोबाइल ब्रांड</label>
<select id="brand" required>
<option value="">चुनें</option>
<option>Samsung</option><option>Apple</option>
<option>Vivo</option><option>Oppo</option>
<option>Realme</option><option>Redmi</option>
<option>OnePlus</option><option>Motorola</option>
<option>Other</option>
</select>
<label>मोबाइल मॉडल</label>
<input id="phone" required maxlength="100">
<label>माँगी गई कीमत ₹</label>
<input id="price" type="number" required min="1" max="10000000">
<label>मोबाइल की फोटो</label>
<input id="image" type="file" accept="image/*">
<label>मोबाइल की जानकारी</label>
<textarea id="details" maxlength="1000"></textarea>
<button type="submit" class="green">रिक्वेस्ट भेजें</button>
</form>
<p id="sellStatus"></p>
</div>
</section>

<section id="phones" class="page hidden">
<div class="card">
<h2>उपलब्ध मोबाइल</h2>
<div id="phoneList">मोबाइल लोड हो रहे हैं...</div>
</div>
</section>

<section id="test" class="page hidden">
<div class="card">
<h2>मोबाइल टेस्टिंग</h2>
<p>इन टेस्ट को अपने मोबाइल में चलाकर जाँचें।</p>
<button onclick="testScreen()">Screen Test</button>
<button onclick="testTouch()">Touch Test</button>
<button onclick="testCamera()">Camera Test</button>
<button onclick="testMic()">Microphone Test</button>
<button onclick="testBattery()">Battery Test</button>
<button onclick="testNetwork()">Network Test</button>
<button onclick="testMotion()">Motion Test</button>
<div id="testResult" class="item">टेस्ट चुनें।</div>
<div id="touchArea" class="item hidden" style="height:180px;background:#dbeafe">
इस बॉक्स में उंगली घुमाकर Touch जाँचें।
</div>
</div>
</section>

<section id="admin" class="page hidden">
<div class="card">
<h2>Admin Login</h2>
<input id="adminEmail" type="email" placeholder="Admin Email">
<input id="adminPassword" type="password" placeholder="Password">
<button onclick="adminLogin()">Login</button>
<p id="adminStatus"></p>
</div>
<div class="card hidden" id="adminPanel">
<h2>Admin Dashboard</h2>
<button onclick="loadAdmin()">Refresh Requests</button>
<div id="adminRequests"></div>
</div>
</section>
</main>

<footer>© 2026 Sell My Phone</footer>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.0/firebase-app.js";
import {
 getFirestore,collection,addDoc,getDocs,serverTimestamp,query,orderBy
} from "https://www.gstatic.com/firebasejs/11.6.0/firebase-firestore.js";
import {
 getAuth,signInWithEmailAndPassword,onAuthStateChanged
} from "https://www.gstatic.com/firebasejs/11.6.0/firebase-auth.js";

/* Firebase Console > Project Settings > Your Apps > Web App > Config */
const firebaseConfig = {
 apiKey: "PASTE_YOUR_API_KEY",
 authDomain: "PASTE_YOUR_AUTH_DOMAIN",
 projectId: "sell-my-phone-f9025",
 storageBucket: "PASTE_YOUR_STORAGE_BUCKET",
 messagingSenderId: "PASTE_YOUR_MESSAGING_SENDER_ID",
 appId: "PASTE_YOUR_APP_ID"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const auth = getAuth(app);
const ADMIN_EMAIL = "kishanbharti438@gmail.com";
const WHATSAPP = "916367592356";

window.showPage = function(id){
 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));
 document.getElementById(id).classList.remove("hidden");
 if(id==="phones") loadPhones();
};

window.whatsapp = function(message){
 window.open("https://wa.me/"+WHATSAPP+"?text="+encodeURIComponent(message),"_blank");
};

document.getElementById("sellForm").addEventListener("submit",async e=>{
 e.preventDefault();
 const status=document.getElementById("sellStatus");
 status.textContent="रिक्वेस्ट सेव हो रही है...";
 try{
  const data={
   seller:document.getElementById("seller").value.trim(),
   mobile:document.getElementById("mobile").value.trim(),
   phone:document.getElementById("brand").value+" "+document.getElementById("phone").value.trim(),
   price:Number(document.getElementById("price").value),
   image:"",
   details:document.getElementById("details").value.trim(),
   createdAt:serverTimestamp()
  };
  const file=document.getElementById("image").files[0];
  if(file){
   if(file.size>1500000) throw new Error("फोटो 1.5 MB से छोटी रखें।");
   if(!file.type.startsWith("image/")) throw new Error("कृपया फोटो चुनें।");
   data.image=await new Promise((resolve,reject)=>{
    const reader=new FileReader();
    reader.onload=()=>resolve(reader.result);
    reader.onerror=reject;
    reader.readAsDataURL(file);
   });
  }
  await addDoc(collection(db,"Phones"),data);
  status.textContent="रिक्वेस्ट सेव हो गई। अब WhatsApp पर भेजें।";
  whatsapp("नया मोबाइल बेचने की रिक्वेस्ट\nनाम: "+data.seller+"\nनंबर: "+data.mobile+"\nमोबाइल: "+data.phone+"\nकीमत: ₹"+data.price+"\nजानकारी: "+data.details);
  e.target.reset();
 }catch(err){
  status.textContent="त्रुटि: "+err.message;
 }
});

async function loadPhones(){
 const box=document.getElementById("phoneList");
 box.textContent="लोड हो रहा है...";
 try{
  const snap=await getDocs(collection(db,"Phones"));
  box.innerHTML="";
  snap.forEach(doc=>{
   const d=doc.data();
   const div=document.createElement("div");
   div.className="item";
   const title=document.createElement("h3");
   title.textContent=d.phone||"मोबाइल";
   const price=document.createElement("p");
   price.textContent="कीमत: ₹"+d.price;
   div.append(title,price);
   if(d.image){
    const img=document.createElement("img");
    img.src=d.image;
    img.alt="Mobile";
    div.append(img);
   }
   const contact=document.createElement("button");
   contact.textContent="WhatsApp संपर्क";
   contact.onclick=()=>whatsapp("मुझे यह मोबाइल पसंद है: "+d.phone+" कीमत ₹"+d.price);
   div.append(contact);
   box.append(div);
  });
  if(!snap.size) box.textContent="अभी कोई मोबाइल उपलब्ध नहीं है।";
 }catch(e){box.textContent="लोड नहीं हुआ: "+e.message;}
}

window.adminLogin=async function(){
 const email=document.getElementById("adminEmail").value.trim();
 const password=document.getElementById("adminPassword").value;
 const status=document.getElementById("adminStatus");
 try{
  if(email!==ADMIN_EMAIL) throw new Error("Admin email सही नहीं है।");
  await signInWithEmailAndPassword(auth,email,password);
  status.textContent="Login सफल!";
  document.getElementById("adminPanel").classList.remove("hidden");
  loadAdmin();
 }catch(e){status.textContent="Login असफल: "+e.message;}
};

async function loadAdmin(){
 const box=document.getElementById("adminRequests");
 box.textContent="लोड हो रहा है...";
 try{
  const snap=await getDocs(query(collection(db,"Phones"),orderBy("createdAt","desc")));
  box.innerHTML="";
  snap.forEach(doc=>{
   const d=doc.data();
   const div=document.createElement("div");
   div.className="item";
   const title=document.createElement("h3");
   title.textContent=d.phone||"Mobile";
   const details=document.createElement("p");
   details.textContent="नाम: "+d.seller+" | फोन: "+d.mobile+" | कीमत: ₹"+d.price;
   const btn=document.createElement("button");
   btn.textContent="WhatsApp";
   btn.onclick=()=>whatsapp("ग्राहक: "+d.seller+" मोबाइल: "+d.mobile+" मॉडल: "+d.phone);
   div.append(title,details,btn);
   box.append(div);
  });
  if(!snap.size) box.textContent="कोई रिक्वेस्ट नहीं मिली।";
 }catch(e){box.textContent="Admin डेटा नहीं मिला: "+e.message;}
}
window.loadAdmin=loadAdmin;

window.testScreen=()=>document.getElementById("testResult").textContent="Screen Test: स्क्रीन पर रंग और डॉट्स देखकर जाँचें।";
window.testTouch=()=>{
 const area=document.getElementById("touchArea");
 area.classList.remove("hidden");
 area.onpointermove=e=>document.getElementById("testResult").textContent="Touch काम कर रहा है: "+Math.round(e.clientX)+", "+Math.round(e.clientY);
};
window.testCamera=async()=>{
 try{
  const s=await navigator.mediaDevices.getUserMedia({video:true});
  s.getTracks().forEach(t=>t.stop());
  document.getElementById("testResult").textContent="Camera अनुमति और परीक्षण सफल।";
 }catch(e){document.getElementById("testResult").textContent="Camera उपलब्ध नहीं/अनुमति नहीं मिली।";}
};
window.testMic=async()=>{
 try{
  const s=await navigator.mediaDevices.getUserMedia({audio:true});
  s.getTracks().forEach(t=>t.stop());
  document.getElementById("testResult").textContent="Microphone अनुमति और परीक्षण सफल।";
 }catch(e){document.getElementById("testResult").textContent="Microphone अनुमति नहीं मिली।";}
};
window.testBattery=async()=>{
 if(!navigator.getBattery){document.getElementById("testResult").textContent="इस ब्राउज़र में Battery API उपलब्ध नहीं है।";return;}
 const b=await navigator.getBattery();
 document.getElementById("testResult").textContent="Battery: "+Math.round(b.level*100)+"% | Charging: "+(b.charging?"हाँ":"नहीं");
};
window.testNetwork=()=>{
 const c=navigator.connection;
 document.getElementById("testResult").textContent="Online: "+navigator.onLine+(c?" | Network: "+c.effectiveType:"");
};
window.testMotion=()=>{
 if(!("DeviceMotionEvent" in window)){document.getElementById("testResult").textContent="Motion sensor उपलब्ध नहीं।";return;}
 document.getElementById("testResult").textContent="Motion sensor उपलब्ध है; अनुमति/सेंसर सपोर्ट डिवाइस पर निर्भर है।";
};

onAuthStateChanged(auth,user=>{
 if(user && user.email===ADMIN_EMAIL){
  document.getElementById("adminPanel").classList.remove("hidden");
 }
});
</script>
</body>
</html>
