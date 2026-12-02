<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PHONG BLOX STORE</title>
<style>
:root{--bg:#090d1b;--panel:rgba(24,30,55,.82);--line:rgba(180,151,255,.28);--purple:#a78bfa;--pink:#d18cff;--muted:#aeb6d0}
*{box-sizing:border-box}
body{margin:0;color:#f7f5ff;font-family:Inter,Arial,sans-serif;background:radial-gradient(ellipse at 15% 0%,#38236a 0,transparent 38%),radial-gradient(ellipse at 100% 35%,#142e5a 0,transparent 38%),var(--bg);min-height:100vh}
header{padding:30px 18px 24px;text-align:center;border-bottom:1px solid var(--line);background:linear-gradient(135deg,rgba(93,58,160,.35),rgba(12,20,43,.55));backdrop-filter:blur(16px)}
.logo{font-size:clamp(24px,6vw,36px);font-weight:900;letter-spacing:1.5px;background:linear-gradient(90deg,#fff,#c6a9ff,#83d8ff);color:transparent;background-clip:text}
header p{color:#c7c5dc;margin:9px 0 0;font-size:13px;letter-spacing:2px}
.wrap{max-width:950px;margin:auto;padding:20px 16px 90px}
.section-title{font-size:18px;margin:26px 0 14px;color:#d7c6ff}
.panel,.card{background:var(--panel);border:1px solid var(--line);box-shadow:0 12px 35px #0005;backdrop-filter:blur(18px);border-radius:19px}
.panel{padding:18px;margin:18px 0}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.card{padding:16px;transition:.2s}
.card:active{transform:scale(.98)}
.card h3{font-size:15px;min-height:36px;margin:0 0 10px}
.price{font-size:23px;font-weight:900;color:#c9adff}
button,.btn{border:0;border-radius:12px;padding:12px 14px;background:linear-gradient(110deg,#7952dc,#a34fdb);color:white;font-weight:800;cursor:pointer}
button:disabled{opacity:.45;cursor:not-allowed}
.card button{width:100%;margin-top:13px}
.secondary{background:#303955}
label{display:block;color:#d8ccff;font-size:13px;margin:12px 0 6px}
input,textarea,select{width:100%;border:1px solid #514c76;border-radius:11px;padding:13px;background:#0d1428;color:white;outline:none;font:inherit}
input:focus,textarea:focus,select:focus{border-color:#b69aff;box-shadow:0 0 0 3px #a78bfa22}
.row{display:flex;gap:10px}.row>*{flex:1}
.choice{padding:13px;border:1px solid var(--line);border-radius:12px;text-align:center;background:#171d35;cursor:pointer}
.choice.active{border:2px solid var(--purple);background:#342657}
.choices{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.amounts{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.amount{padding:12px 5px;border:1px solid var(--line);border-radius:11px;text-align:center;background:#171d35;cursor:pointer;font-weight:700}
.amount.active{background:#39285f;border:2px solid var(--purple)}
.total{padding:15px;background:linear-gradient(120deg,#292047,#172744);border-radius:14px;margin:14px 0}
.total strong{display:block;font-size:26px;color:#d2baff;margin-top:5px}
.hidden{display:none!important}
.note{font-size:12px;color:var(--muted);line-height:1.55}
.full{width:100%;margin-top:10px}
#toast{position:fixed;left:50%;bottom:22px;transform:translateX(-50%);background:#242b46;border:1px solid var(--line);padding:12px 16px;border-radius:12px;display:none;z-index:20;max-width:90%;text-align:center}
.support{position:fixed;right:15px;bottom:18px;z-index:10;text-decoration:none;color:white;font-weight:800;padding:13px 17px;border-radius:30px;background:linear-gradient(120deg,#9b4bea,#5638bd);box-shadow:0 0 22px #9859ed77}
footer{text-align:center;color:#858da9;font-size:12px;padding:28px}
@media(min-width:650px){.grid{grid-template-columns:repeat(3,1fr)}}
</style>
</head>
<body>
<header>
  <div class="logo">⚔ PHONG BLOX STORE</div>
  <p>PREMIUM BLOX FRUITS SERVICES</p>
</header>
<main class="wrap">
  <section class="panel">
    <h2 style="margin:0 0 8px">💎 NẠP TIỀN STORE</h2>
    <p class="note">Chọn nhà phát hành và mệnh giá. Bản demo không thu thập PIN hoặc số seri thẻ.</p>
    <button class="full" onclick="document.getElementById('topup').classList.remove('hidden');document.getElementById('topup').scrollIntoView({behavior:'smooth'})">MỞ TRANG NẠP TIỀN</button>
  </section>

  <h2 class="section-title">⚡ DỊCH VỤ BLOX FRUITS</h2>
  <div class="grid" id="services"></div>

  <section class="panel hidden" id="order">
    <h2 style="margin-top:0">📋 ĐẶT DỊCH VỤ</h2>
    <p id="selected" class="note"></p>
    <div id="quantityArea"></div>
    <label>Username Roblox</label>
    <input id="username" placeholder="Nhập tên tài khoản Roblox">
    <label>Ghi chú đơn hàng (không bắt buộc)</label>
    <textarea id="orderNote" rows="3" placeholder="Yêu cầu thêm..."></textarea>
    <div class="total">TỔNG TIỀN<strong id="orderTotal">0đ</strong></div>
    <button class="full" onclick="sendOrder()">TẠO ĐƠN QUA GMAIL</button>
    <button class="full secondary" onclick="closePanel('order')">ĐÓNG</button>
  </section>

  <section class="panel hidden" id="topup">
    <h2 style="margin-top:0">💳 NẠP TIỀN</h2>
    <label>1. Chọn loại thẻ</label>
    <div class="choices">
      <div class="choice active" data-card="Garena" onclick="chooseCard(this)">🎮 Garena</div>
      <div class="choice" data-card="Zing" onclick="chooseCard(this)">💳 Zing</div>
    </div>
    <label>2. Chọn mệnh giá</label>
    <div class="amounts" id="amounts"></div>
    <label>3. Username Roblox</label>
    <input id="topupUser" placeholder="Nhập username Roblox">
    <label>4. Mã giao dịch thanh toán</label>
    <input id="transaction" placeholder="Nhập mã giao dịch từ kênh thanh toán">
    <div class="total">LOẠI THẺ / MỆNH GIÁ<strong id="topupSummary">Garena · 20.000đ</strong></div>
    <p class="note">Không nhập PIN, mã nạp hoặc số seri thẻ. Hãy thanh toán qua kênh chính thức và dùng mã giao dịch để đối soát.</p>
    <button class="full" onclick="sendTopup()">GỬI YÊU CẦU NẠP</button>
    <button class="full secondary" onclick="closePanel('topup')">ĐÓNG</button>
  </section>
</main>
<a class="support" href="https://www.tiktok.com/@trphong.com" target="_blank" rel="noopener">🎧 HỖ TRỢ</a>
<footer>PHONG BLOX STORE © 2026 · DEMO</footer>
<div id="toast"></div>
<script>
const ADMIN_EMAIL="hackexecutor961@gmail.com";
const services=[
 {name:"Up tộc V4 full 6 tộc",price:250},
 {name:"Up tộc V4 full gear",price:40},
 {name:"Up tộc full gear từ A-Z",price:100},
 {name:"Lấy tộc Rồng",price:60},
 {name:"Lấy Dragon Storm",price:30},
 {name:"Heard Dragon",price:20},
 {name:"Beli",type:"beli"},
 {name:"F",type:"f"}
];
let selectedService=null, cardType="Garena", cardAmount=20000;
const money=n=>Number(n).toLocaleString("vi-VN")+"đ";
function toast(t){const el=document.getElementById("toast");el.textContent=t;el.style.display="block";setTimeout(()=>el.style.display="none",3000)}
services.forEach((s,i)=>{
 const d=document.createElement("div");d.className="card";
 d.innerHTML=`<h3>⚔ ${s.name}</h3><div class="price">${s.type?"Tùy chỉnh":s.price+"K"}</div><button onclick="openOrder(${i})">ĐẶT NGAY</button>`;
 document.getElementById("services").appendChild(d);
});
function openOrder(i){
 selectedService=services[i];document.getElementById("order").classList.remove("hidden");
 document.getElementById("selected").textContent="Dịch vụ: "+selectedService.name;
 const q=document.getElementById("quantityArea");
 if(selectedService.type==="beli")q.innerHTML='<label>Số lượng Beli (triệu)</label><input id="qty" type="number" min="1" step="1" value="1" oninput="calcOrder()"><p class="note">1 triệu Beli = 2K</p>';
 else if(selectedService.type==="f")q.innerHTML='<label>Số lượng (đơn vị 1000F)</label><input id="qty" type="number" min="1" step="1" value="1" oninput="calcOrder()"><p class="note">1000F = 1K</p>';
 else q.innerHTML="";
 calcOrder();document.getElementById("order").scrollIntoView({behavior:"smooth"});
}
function calcOrder(){
 let p=selectedService?.price||0;
 if(selectedService?.type){const n=Number(document.getElementById("qty")?.value);p=n>0&&Number.isFinite(n)?n*(selectedService.type==="beli"?2:1):0}
 document.getElementById("orderTotal").textContent=(p*1000).toLocaleString("vi-VN")+"đ";
 return p*1000;
}
function closePanel(id){document.getElementById(id).classList.add("hidden")}
function sendOrder(){
 const u=document.getElementById("username").value.trim();
 if(!u){toast("Vui lòng nhập username Roblox.");return}
 const p=calcOrder();if(!p){toast("Vui lòng nhập số lượng hợp lệ.");return}
 const q=document.getElementById("qty");
 const extra=q?"\nSố lượng: "+q.value+(selectedService.type==="beli"?" triệu Beli":" x 1000F"):"";
 const body=`ĐƠN HÀNG PHONG BLOX STORE\nDịch vụ: ${selectedService.name}${extra}\nTổng tiền: ${money(p)}\nUsername: ${u}\nGhi chú: ${document.getElementById("orderNote").value}`;
 location.href=`mailto:${ADMIN_EMAIL}?subject=${encodeURIComponent("Đơn hàng PHONG BLOX STORE")}&body=${encodeURIComponent(body)}`;
}
[20000,50000,100000,200000,300000,500000].forEach((v,i)=>{
 const d=document.createElement("div");d.className="amount"+(i===0?" active":"");d.textContent=(v/1000)+"K";
 d.onclick=()=>{document.querySelectorAll(".amount").forEach(x=>x.classList.remove("active"));d.classList.add("active");cardAmount=v;updateTopup()};
 document.getElementById("amounts").appendChild(d);
});
function chooseCard(el){document.querySelectorAll(".choice").forEach(x=>x.classList.remove("active"));el.classList.add("active");cardType=el.dataset.card;updateTopup()}
function updateTopup(){document.getElementById("topupSummary").textContent=cardType+" · "+money(cardAmount)}
function sendTopup(){
 const u=document.getElementById("topupUser").value.trim(),t=document.getElementById("transaction").value.trim();
 if(!u){toast("Vui lòng nhập username Roblox.");return}
 if(!t){toast("Vui lòng nhập mã giao dịch.");return}
 const body=`YÊU CẦU NẠP TIỀN PHONG BLOX STORE\nNhà phát hành: ${cardType}\nMệnh giá: ${money(cardAmount)}\nUsername Roblox: ${u}\nMã giao dịch: ${t}\nTrạng thái: Chờ quản trị viên đối soát`;
 location.href=`mailto:${ADMIN_EMAIL}?subject=${encodeURIComponent("Yêu cầu nạp tiền PHONG BLOX STORE")}&body=${encodeURIComponent(body)}`;
}
</script>
</body>
</html>``