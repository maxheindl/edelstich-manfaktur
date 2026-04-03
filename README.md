<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Edelstich Manufaktur</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&display=swap" rel="stylesheet">
<style>
body{
  font-family:Georgia,serif;
  background:#f0f4f8;
  color:#333;
  margin:0;
  padding:0;
}
header{
  background:linear-gradient(135deg,#cfe0fc,#ffffff);
  text-align:center;
  padding:25px 0;
  border-bottom:4px solid #7a5642;
  position:relative;
}
header h1{
  font-family:'Dancing Script',cursive;
  font-size:clamp(2.5rem,5vw,3.5em);
  margin:0;
  color:#4a2e1f;
}
.logo img{
  width:150px;
  max-width:100%;
  height:auto;
  margin:10px auto;
  display:block;
}
nav{
  margin-top:20px;
  text-align:center;
}
nav button, form button{
  margin:0 8px;
  font-weight:bold;
  font-size:1.3em;
  padding:16px 36px;
  border:none;
  border-radius:16px;
  background:#5a3e36;
  color:white;
  cursor:pointer;
  transition: background 0.3s, transform 0.2s;
}
nav button:hover, form button:hover{
  background:#a67c52;
  transform:scale(1.05);
}
main{
  max-width:900px;
  margin:30px auto;
  padding:0 15px;
}
.section{
  display:none;
  padding:30px;
  border-radius:20px;
  background:#ffffff;
  border:1px solid #d1c4b1;
  box-shadow:0 8px 20px rgba(0,0,0,0.05);
  margin-bottom:40px;
}
.section.active{
  display:block;
}
.section h2{
  font-family:'Dancing Script',cursive;
  font-size:2.3em;
  margin-bottom:20px;
  text-align:center;
  color:#4a2e1f;
}
.cards{
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  gap:12px;
  margin-top:15px;
}
.card{
  flex:1 1 200px;
  background:#fffaf3;
  padding:14px;
  border-radius:12px;
  border:1px solid #d1c4b1;
  box-shadow:0 4px 10px rgba(0,0,0,0.05);
  text-align:center;
}
.card:nth-child(2){ background:#f0f6ff; }
.card:nth-child(3){ background:#f0fff4; }
form label{
  display:block;
  margin-top:12px;
  font-weight:bold;
}
form input{
  width:100%;
  padding:12px;
  margin-top:6px;
  border-radius:10px;
  border:1px solid #c8bfa3;
}
#meldung{
  color:#8B0000;
  font-weight:bold;
  margin-top:20px;
  text-align:center;
  display:none;
}
footer{
  background:#cfe0fc;
  padding:25px;
  text-align:center;
  border-top:4px solid #7a5642;
  font-weight:bold;
}
#cartIcon{
  position:fixed; 
  top:20px;
  right:20px;
  width:50px;
  height:50px;
  background:#ffffff;
  border:2px solid #4a2e1f;
  border-radius:10px;
  display:flex;
  align-items:center;
  justify-content:center;
  cursor:pointer;
  font-size:28px;
  z-index:1000;
}
#cartDot{
  position:absolute;
  top:2px;
  right:2px;
  width:12px;
  height:12px;
  background:red;
  border-radius:50%;
  display:none;
}
#cartList{
  margin-top:20px;
  list-style:none;
  padding:0;
}
#cartList li{
  margin-bottom:10px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:8px 12px;
  background:#fff8f0;
  border-radius:8px;
  border:1px solid #d1c4b1;
  flex-wrap:wrap;
}
#cartList li button{
  background:#5a3e36;
  color:white;
  border:none;
  border-radius:8px;
  padding:14px 20px;
  cursor:pointer;
  font-size:1.2em;
}
#cartEmptyText{
  color:rgba(0,0,0,0.4);
  margin-top:20px;
  font-size:1em;
}
.infoText{
  margin-top:20px;
  font-size:1.1em;
  text-align:center;
  color:#4a2e1f;
}
</style>
</head>
<body>

<header>
<h1>Edelstich Manufaktur</h1>
<div class="logo"><img src="logo.png" alt="Logo"></div>
<nav>
<button onclick="showSection('ueberuns')">Über uns</button>
<button onclick="showSection('produkte')">Potenzielle Produkte</button>
<button onclick="showSection('anfrage')">Anfrage</button>
</nav>
<div id="cartIcon" onclick="showSection('warenkorb')">🛒
  <div id="cartDot"></div>
</div>
</header>

<main>
<section id="ueberuns" class="section active">
<h2>Über uns</h2>
<p style="line-height:1.6; font-size:1.1em; text-align:justify;">
Wir sind Amalie und Max Heindl, ein kreatives Duo mit einer großen Leidenschaft für Handarbeit und Design. Bei Edelstich Manufaktur fertigen wir individuelle, hochwertige Produkte, die ganz auf die Wünsche unserer Kundinnen und Kunden abgestimmt sind. Jedes Stück entsteht mit viel Herz, Sorgfalt und Freude. Wir lieben, was wir tun, und möchten mit unseren Arbeiten Menschen eine kleine Freude bereiten und besondere Momente schaffen. Wenn Sie eine Idee oder einen Wunsch haben, können Sie uns jederzeit über das Anfrageformular kontaktieren – wir setzen Ihre Vorstellungen gerne um.
</p>
</section>

<section id="produkte" class="section">
<h2>Potenzielle Produkte</h2>
<div class="cards">
<div class="card"><h3>Genähtes</h3><p>Individuell genähte Produkte nach Wunsch.</p></div>
<div class="card"><h3>Gehäkeltes</h3><p>Handgehäkelte Produkte mit Liebe.</p></div>
<div class="card"><h3>Gesticktes</h3><p>Personalisierte Stickereien.</p></div>
</div>
<p class="infoText">Wir fertigen auch anderes. Geben Sie bei der Anfrage ein, was Sie möchten.</p>
</section>

<section id="anfrage" class="section">
<h2>Individuelle Anfrage</h2>
<label>Name</label>
<input type="text" id="nameInput">
<label>Email</label>
<input type="email" id="emailInput">
<label>Produkt / Wunsch</label>
<input type="text" id="produktInput">
<button onclick="addToCart()">In Warenkorb</button>
<button onclick="submitDirect()">Direkt absenden</button>
<p id="meldung">Danke für Ihre Anfrage. Sie werden innerhalb drei Tagen kontaktiert.</p>
</section>

<section id="warenkorb" class="section">
<h2>Warenkorb</h2>
<ul id="cartList"></ul>
<p id="cartEmptyText">Derzeit befindet sich nichts im Warenkorb.</p>
<button onclick="submitCart()">Absenden</button>
</section>

</main>

<footer>© 2026 Edelstich Manufaktur</footer>

<script>
let cartItems=[];

function showSection(id){
  document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  updateCartDisplay();
}

function validateEmail(email){
  const re=/^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return re.test(email);
}

function addToCart(){
  let name=document.getElementById('nameInput').value.trim();
  let email=document.getElementById('emailInput').value.trim();
  let prod=document.getElementById('produktInput').value.trim();
  if(!name || !email || !prod){
    alert("Bitte Name, Email und Produkt ausfüllen!");
    return;
  }
  if(!validateEmail(email)){
    alert("Bitte geben Sie eine gültige E-Mail-Adresse ein!");
    return;
  }
  cartItems.push({name,email,prod});
  document.getElementById('nameInput').value='';
  document.getElementById('emailInput').value='';
  document.getElementById('produktInput').value='';
  updateCartDisplay();
}

function updateCartDisplay(){
  const list=document.getElementById('cartList');
  const empty=document.getElementById('cartEmptyText');
  const cartDot=document.getElementById('cartDot');
  list.innerHTML="";
  if(cartItems.length===0){
    empty.style.display="block";
    cartDot.style.display="none";
  }else{
    empty.style.display="none";
    cartDot.style.display="block";
    cartItems.forEach((item,index)=>{
      const li=document.createElement('li');
      li.innerHTML=`${item.name} (${item.email}) - ${item.prod}`;
      const btn=document.createElement('button');
      btn.innerText="Löschen";
      btn.onclick=function(){cartItems.splice(index,1); updateCartDisplay();}
      li.appendChild(btn);
      list.appendChild(li);
    });
  }
}

function submitCart(){
  if(cartItems.length>0){
    document.getElementById('meldung').style.display="block";
    cartItems=[];
    updateCartDisplay();
  }else{
    alert("Warenkorb ist leer");
  }
}

function submitDirect(){
  let name=document.getElementById('nameInput').value.trim();
  let email=document.getElementById('emailInput').value.trim();
  let prod=document.getElementById('produktInput').value.trim();
  if(!name || !email || !prod){
    alert("Bitte Name, Email und Produkt ausfüllen!");
    return;
  }
  if(!validateEmail(email)){
    alert("Bitte geben Sie eine gültige E-Mail-Adresse ein!");
    return;
  }
  document.getElementById('meldung').style.display="block";
  document.getElementById('nameInput').value='';
  document.getElementById('emailInput').value='';
  document.getElementById('produktInput').value='';
}
</script>

</body>
</html>
