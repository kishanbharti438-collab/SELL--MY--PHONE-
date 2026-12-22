# 
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sell My Phone</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#f1f4f9;color:#172033}
header{background:#10264d;color:white;text-align:center;padding:22px}
header h1{margin:0;font-size:28px}
nav{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;background:white;padding:12px}
button{background:#1458c7;color:white;border:0;padding:12px;border-radius:8px;font-weight:bold}
.container{max-width:900px;margin:auto;padding:15px}
.hero{background:linear-gradient(120deg,#173d7c,#1675cb);color:white;padding:30px 15px;border-radius:15px;text-align:center}
.section{background:white;padding:18px;border-radius:12px;margin:15px 0}
input,select,textarea{width:100%;padding:13px;margin:8px 0;border:1px solid #ccc;border-radius:8px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.phone{border:1px solid #ddd;padding:12px;border-radius:10px}
.phone img{width:100%;height:150px;object-fit:contain}
.price{font-size:22px;color:green;font-weight:bold}
.hidden{display:none}
footer{background:#10264d;color:white;text-align:center;padding:20px}
</style>
</head>
<body>

<header>
<h1>📱 Sell My Phone</h1>
<p>पुराना मोबाइल खरीदें और बेचें</p>
</header>

<nav>
<button onclick="show('home')">Home</button>
<button onclick="show('buy')">मोबाइल खरीदें</button>
<button onclick="show('sell')">मोबाइल बेचें</button>
<button onclick="show('test')">मोबाइल चेक करें</button>
<button onclick="show('estimate')">कीमत जानें</button>
</nav>

<div class="container">

<div id="home">
<div class="hero">
<h2>आपका पुराना फोन, अब आपकी कमाई!</h2>
<p>पुराना मोबाइल बेचें और अच्छा मोबाइल खरीदें।</p>
<button onclick="show('sell')">अभी मोबाइल बेचें</button>
</div>
<div class="section">
<h2>हमारी सुविधाएं</h2>
<p>📱 मोबाइल खरीदें और बेचें</p>
<p>📸 फोटो के साथ मोबाइल लिस्टिंग</p>
<p>🔍 मोबाइल फीचर टेस्टिंग</p>
<p>💰 मोबाइल कीमत का अनुमान</p>
<p>💬 WhatsApp संपर्क</p>
</div>
</div>

<div id="buy" class="hidden">
<div class="section">
<h2>मोबाइल खरीदें</h2>
<input id="search" placeholder="मोबाइल खोजें" oninput="render()">
<div id="listings" class="grid"></div>
</div>
</div>

<div id="sell" class="hidden">
<div class="section">
<h2>मोबाइल बेचने का फॉर्म</h2>
<form id="sellForm">
<label>ब्रांड</label>
<select id="brand" required>
<option value="">चुनें</option>
<option>Samsung</option>
<option>iPhone</option>
<option>Vivo</option>
<option>Oppo</option>
<option>Realme</option>
<option>Redmi</option>
<option>OnePlus</option>
<option>Motorola</option>
</select>
<label>मॉडल</label>
<input id="model" required placeholder="मोबाइल मॉडल">
<label>कीमत ₹</label>
<input id="price" type="number" required>
<label>फोटो</label>
<input id="photo" type="file" accept="image/*" required>
<label>नाम</label>
<input id="seller" required>
<label>WhatsApp नंबर</label>
<input id="phone" type="tel" maxlength="10" required>
<button type="submit">लिस्टिंग करें</button>
</form>
</div>
</div>

<div id="test" class="hidden">
<div class="section">
<h2>मोबाइल फीचर चेक करें</h2>
<button onclick="checkPhone()">टेस्ट शुरू करें</button>
<div id="testResult"></div>
</div>
</div>

<div id="estimate" class="hidden">
<div class="section">
<h2>मोबाइल की कीमत जानें</h2>
<input id="newPrice" type="number" placeholder="नए मोबाइल की कीमत">
<select id="age">
<option value=".8">6 महीने पुराना</option>
<option value=".7">1 साल पुराना</option>
<option value=".58">2 साल पुराना</option>
<option value=".43">3 साल पुराना</option>
</select>
<button onclick="estimate()">कीमत बताएं</button>
<div id="estimateResult"></div>
</div>
</div>

</div>
<footer>
<h3>Sell My Phone</h3>
<p>पुराना मोबाइल खरीदने और बेचने का भरोसेमंद प्लेटफॉर्म</p>
</footer>
-
