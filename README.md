
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>QR FOOD</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f4f5f7;font-family:Arial,sans-serif;color:#222}
header{background:#f97316;color:white;padding:20px 6%;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px}
.logo{font-size:27px;font-weight:bold}
nav{display:flex;gap:8px;flex-wrap:wrap}
button{border:0;border-radius:9px;padding:12px 17px;background:#f97316;color:white;cursor:pointer;font-weight:bold}
button:hover{filter:brightness(.9)}
nav button{background:white;color:#c2410c}
.container{max-width:1100px;margin:25px auto;padding:0 16px}
.panel{background:white;padding:22px;border-radius:15px;margin-bottom:20px;box-shadow:0 3px 12px #0001}
input,select{width:100%;padding:13px;margin:7px 0;border:1px solid #ddd;border-radius:8px;font-size:15px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:16px}
.food{background:white;border-radius:14px;overflow:hidden;box-shadow:0 3px 12px #0001}
.food-img{height:135px;background:#ffedd5;display:grid;place-items:center;font-size:65px}
.food-info{padding:15px}
.price{font-size:20px;color:#ea580c;font-weight:bold;margin:10px 0}
.row{display:flex;align-items:center;justify-content:space-between;gap:10px}
.item{padding:13px 0;border-bottom:1px solid #eee}
.balance{font-size:30px;color:#ea580c;font-weight:bold}
.hidden{display:none!important}
a{color:#ea580c;cursor:pointer}
footer{text-align:center;color:#888;padding:30px}
</style>
</head>
<body>

<header>
 <div class="logo">🍽️ QR FOOD</div>
 <nav>
  <button onclick="showPage('home')">หน้าหลัก</button>
  <button onclick="showPage('wallet')">กระเป๋าเงิน</button>
  <button onclick="showPage('history')">ประวัติ</button>
  <button onclick="showPage('account')">บัญชีของฉัน</button>
  <button onclick="logout()">ออกจากระบบ</button>
 </nav>
</header>

<div class="container">

<section id="login" class="panel">
 <h2>เข้าสู่ระบบ QR FOOD</h2>
 <input id="loginUser" placeholder="ชื่อผู้ใช้">
 <input id="loginPass" type="password" placeholder="รหัสผ่าน">
 <button onclick="login()">เข้าสู่ระบบ</button>
 <p>ยังไม่มีบัญชี? <a onclick="showPage('register')">สมัครสมาชิก</a></p>
</section>

<section id="register" class="panel hidden">
 <h2>สมัครสมาชิก QR FOOD</h2>
 <input id="regName" placeholder="ชื่อ-นามสกุล">
 <input id="regUser" placeholder="ชื่อผู้ใช้">
 <input id="regPass" type="password" placeholder="รหัสผ่าน">
 <input id="regPhone" placeholder="เบอร์โทรศัพท์">
 <button onclick="register()">สมัครสมาชิก</button>
 <button onclick="showPage('login')">กลับไปเข้าสู่ระบบ</button>
</section>

<section id="home" class="hidden">
 <div class="panel">
  <h2>🍛 เมนูอาหาร QR FOOD</h2>
  <p>เลือกอาหารที่คุณต้องการ</p>
  <input id="search" placeholder="ค้นหาอาหาร..." oninput="renderFoods()">
 </div>
 <div class="grid" id="foods"></div>
 <div class="panel" style="margin-top:20px">
  <h2>🛒 ตะกร้าสินค้า</h2>
  <div id="cart"></div>
  <h2 id="total">รวม ฿0</h2>
  <button onclick="checkout()">ยืนยันการสั่งซื้อ</button>
 </div>
</section>

<section id="wallet" class="hidden">
 <div class="panel">
  <h2>💰 กระเป๋าเงิน</h2>
  <p>ยอดเงินคงเหลือ</p>
  <div class="balance" id="balance">฿0</div>
  <h3>เติมเงินเข้ากระเป๋า</h3>
  <input id="topup" type="number" min="1" placeholder="จำนวนเงิน">
  <button onclick="topUp()">เติมเงิน</button>
  <p style="color:#888">ระบบเติมเงินจำลอง ไม่ใช่การรับชำระเงินจริง</p>
 </div>
</section>

<section id="history" class="hidden">
 <div class="panel">
  <h2>📋 ประวัติของฉัน</h2>
  <button onclick="showHistory('orders')">ประวัติสั่งอาหาร</button>
  <button onclick="showHistory('money')">ประวัติการเงิน</button>
  <div id="historyList" style="margin-top:15px"></div>
 </div>
</section>

<section id="account" class="hidden">
 <div class="panel">
  <h2>👤 บัญชีของฉัน</h2>
  <div id="profile"></div>
 </div>
</section>

</div>
<footer>QR FOOD © 2026 ระบบสั่งอาหารออนไลน์</footer>

<script>
const $ = id => document.getElementById(id);

const defaultFoods = [
 {id:1,name:"ข้าวกะเพราหมูสับ",price:55,emoji:"🍛"},
 {id:2,name:"ข้าวผัดหมู",price:50,emoji:"🍚"},
 {id:3,name:"ผัดไทยกุ้งสด",price:65,emoji:"🍜"},
 {id:4,name:"ชาเย็น",price:30,emoji:"🧋"},
 {id:5,name:"เฟรนช์ฟรายส์",price:45,emoji:"🍟"},
 {id:6,name:"น้ำเปล่า",price:10,emoji:"💧"}
];

let users = JSON.parse(localStorage.getItem("qrf_users") || "[]");
let foods = JSON.parse(localStorage.getItem("qrf_foods") || "null") || defaultFoods;
let current = localStorage.getItem("qrf_current") || "";
let cart = {};

function save(){
 localStorage.setItem("qrf_users",JSON.stringify(users));
 localStorage.setItem("qrf_foods",JSON.stringify(foods));
}

function user(){
 return users.find(u=>u.username===current);
}

function showPage(page){
 if(!["login","register"].includes(page) && !user()){
  alert("กรุณาเข้าสู่ระบบก่อน");
  page="login";
 }

 document.querySelectorAll(".container section").forEach(s=>{
  s.classList.add("hidden");
 });
 $(page).classList.remove("hidden");

 if(page==="home"){renderFoods();renderCart();}
 if(page==="wallet")renderWallet();
 if(page==="history")showHistory("orders");
 if(page==="account")renderProfile();
}

function register(){
 const name=$("regName").value.trim();
 const username=$("regUser").value.trim();
 const pass=$("regPass").value;
 const phone=$("regPhone").value.trim();

 if(!name||!username||!pass||!phone){
  alert("กรุณากรอกข้อมูลให้ครบ");
  return;
 }
 if(users.some(u=>u.username===username)){
  alert("ชื่อผู้ใช้นี้มีแล้ว");
  return;
 }

 users.push({
  name,username,pass,phone,
  balance:0,orders:[],money:[]
 });
 save();
 alert("สมัครสมาชิกสำเร็จ กรุณาเข้าสู่ระบบ");
 showPage("login");
}

function login(){
 const username=$("loginUser").value.trim();
 const pass=$("loginPass").value;
 const found=users.find(u=>u.username===username&&u.pass===pass);

 if(!found){
  alert("ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง");
  return;
 }

 current=found.username;
 localStorage.setItem("qrf_current",current);
 alert("เข้าสู่ระบบสำเร็จ");
 showPage("home");
}

function logout(){
 if(!user()){
  showPage("login");
  return;
 }
 if(!confirm("ต้องการออกจากระบบหรือไม่?"))return;
 current="";
 localStorage.removeItem("qrf_current");
 cart={};
 showPage("login");
}

function renderFoods(){
 const q=$("search").value.toLowerCase();
 $("foods").innerHTML=foods.filter(f=>f.name.toLowerCase().includes(q)).map(f=>`
  <div class="food">
   <div class="food-img">${f.emoji}</div>
   <div class="food-info">
    <h3>${f.name}</h3>
    <div class="price">฿${f.price}</div>
    <button onclick="addCart(${f.id})">เพิ่มลงตะกร้า</button>
   </div>
  </div>
 `).join("") || "<p>ไม่พบเมนูอาหาร</p>";
}

function addCart(id){
 cart[id]=(cart[id]||0)+1;
 renderCart();
}

function renderCart(){
 let total=0;
 let html="";

 Object.entries(cart).forEach(([id,qty])=>{
  const f=foods.find(x=>x.id==id);
  if(!f)return;
  total+=f.price*qty;
  html+=`<div class="item row">
   <span>${f.name} × ${qty}</span>
   <span>฿${f.price*qty}</span>
   <button onclick="removeCart(${id})">ลบ</button>
  </div>`;
 });

 $("cart").innerHTML=html||"ยังไม่มีสินค้า";
 $("total").textContent="รวม ฿"+total;
}

function removeCart(id){
 delete cart[id];
 renderCart();
}

function checkout(){
 const u=user();
 const items=Object.entries(cart).filter(([id,qty])=>qty>0);

 if(!items.length)return alert("กรุณาเลือกอาหารก่อน");

 const list=items.map(([id,qty])=>{
  const f=foods.find(x=>x.id==id);
  return {name:f.name,price:f.price,qty};
 });

 const total=list.reduce((s,x)=>s+x.price*x.qty,0);

 if(u.balance<total){
  alert("เงินในกระเป๋าไม่เพียงพอ กรุณาเติมเงิน");
  showPage("wallet");
  return;
 }

 u.balance-=total;
 u.orders.unshift({
  items:list,total,
  date:new Date().toLocaleString("th-TH"),
  status:"รับคำสั่งซื้อแล้ว"
 });
 u.money.unshift({
  type:"ชำระค่าอาหาร",
  amount:-total,
  date:new Date().toLocaleString("th-TH")
 });

 cart={};
 save();
 renderCart();
 alert("สั่งอาหารสำเร็จ");
}

function renderWallet(){
 $("balance").textContent="฿"+user().balance.toLocaleString("th-TH");
}

function topUp(){
 const amount=Number($("topup").value);
 if(!Number.isFinite(amount)||amount<=0){
  alert("กรุณาใส่จำนวนเงินที่ถูกต้อง");
  return;
 }

 const u=user();
 u.balance+=amount;
 u.money.unshift({
  type:"เติมเงิน (จำลอง)",
  amount,
  date:new Date().toLocaleString("th-TH")
 });

 $("topup").value="";
 save();
 renderWallet();
 alert("เติมเงินสำเร็จ");
}

function showHistory(type){
 const u=user();
 const list=$("historyList");

 if(type==="orders"){
  list.innerHTML=u.orders.length?u.orders.map(o=>`
   <div class="item">
    <b>คำสั่งซื้อ</b>
    <p>${o.items.map(i=>i.name+" × "+i.qty).join(", ")}</p>
    <b>ยอดรวม ฿${o.total}</b>
    <p>${o.date} | ${o.status}</p>
   </div>
  `).join(""):"ยังไม่มีประวัติการสั่งอาหาร";
 }else{
  list.innerHTML=u.money.length?u.money.map(m=>`
   <div class="item">
    <b>${m.type}</b>
    <p>${m.date}</p>
    <strong>${m.amount>0?"+":""}฿${m.amount}</strong>
   </div>
  `).join(""):"ยังไม่มีประวัติการเงิน";
 }
}

function renderProfile(){
 const u=user();
 $("profile").innerHTML=`
  <p>ชื่อ: ${u.name}</p>
  <p>ชื่อผู้ใช้: ${u.username}</p>
  <p>เบอร์โทรศัพท์: ${u.phone}</p>
  <p>ยอดเงิน: ฿${u.balance}</p>
 `;
}

if(!user()){
 current="";
 localStorage.removeItem("qrf_current");
}
showPage(current?"home":"login");
</script>
</body>
</html>
