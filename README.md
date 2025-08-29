<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>TESCOZ</title>
<style>
  body { font-family: Arial, sans-serif; margin:0; padding:20px; background:#f4f7fb; }
  .container { max-width:500px; margin:auto; background:#fff; padding:20px; border-radius:10px; box-shadow:0 4px 10px rgba(0,0,0,0.08); }
  h2 { margin-top:0; text-align:center; }
  form { display:grid; gap:10px; }
  input, button { padding:10px; border-radius:6px; border:1px solid #ccc; font-size:14px; }
  button { background:#2563eb; color:#fff; border:none; cursor:pointer; }
  button:hover { background:#1e4fc5; }
  .hidden { display:none; }
  .card { background:#f9fafb; padding:12px; border-radius:8px; border:1px solid #e5e7eb; margin-top:10px; }
  .muted { color:#6b7280; font-size:13px; }
  .tx { background:#fff; border:1px solid #e5e7eb; padding:8px; border-radius:6px; margin-top:6px; display:flex; justify-content:space-between; }
</style>
</head>
<body>
<div class="container">
  <h2>TESCOZ</h2>

  <!-- Registration -->
  <div id="registerBox">
    <form id="registerForm">
      <input type="text" id="regName" placeholder="Full Name" required>
      <input type="email" id="regEmail" placeholder="Email" required>
      <input type="password" id="regPassword" placeholder="Password" required>
      <button type="submit">Register</button>
    </form>
    <p class="muted">Already have an account? <a href="#" id="showLogin">Login</a><br><a href="#" id="show forgotten password">Forgotten Password</a></p>
  </div>

  <!-- Login -->
  <div id="loginBox" class="hidden">
    <form id="loginForm">
      <input type="email" id="loginEmail" placeholder="Email" required>
      <input type="password" id="loginPassword" placeholder="Password" required>
      <button type="submit">Login</button>
    </form>
    <p class="muted">Don’t have an account? <a href="#" id="showRegister">Register</a><br><a href="#" id="show Forgotten Password">Forgotten Password</a></p>
  </div>

  <!-- Deposit Area -->
  <div id="depositBox" class="hidden">
    <div class="card">
      <strong>Welcome, <span id="userName"></span></strong>
      <button id="logoutBtn" style="float:right;background:#ef4444;">Logout</button>
    </div>

    <form id="depositForm">
      <input type="number" id="depositAmount" placeholder="Enter deposit amount (₦)" required>
      <button type="submit">Get Bank Details</button>
    </form>

    <div id="bankDetails" class="card hidden">
      <strong>Transfer to:</strong>
      <p>Bank: <b>PalmPay</b><br>
         Account Number: <b>8028350534</b><br>
         Account Name: <b>Peter Oluwadarasimi Adekunle</b></p>
      <p>Amount: <span id="showAmount"></span></p>
      <p class="muted">Please transfer manually from your bank app.</p>
    </div>

    <div style="margin-top:12px">
      <strong>Transaction history</strong>
      <div id="txList"></div>
    </div>
  </div>
</div>

<script>
function $(id){ return document.getElementById(id); }
const users = {};
let activeUser = null;

// Switch views
$('showLogin').onclick = () => { $('registerBox').classList.add('hidden'); $('loginBox').classList.remove('hidden'); }
$('showRegister').onclick = () => { $('loginBox').classList.add('hidden'); $('registerBox').classList.remove('hidden'); }

// Register
$('registerForm').onsubmit = e => {
  e.preventDefault();
  const name = $('regName').value.trim();
  const email = $('regEmail').value.trim();
  const pw = $('regPassword').value;
  if(users[email]) { alert("Email already registered"); return; }
  users[email] = {name,email,pw,txs:[]};
  alert("Registered successfully, please login");
  $('registerForm').reset();
  $('registerBox').classList.add('hidden');
  $('loginBox').classList.remove('hidden');
};

// Login
$('loginForm').onsubmit = e => {
  e.preventDefault();
  const email = $('loginEmail').value.trim();
  const pw = $('loginPassword').value;
  if(!users[email] || users[email].pw!==pw) { alert("Invalid credentials"); return; }
  activeUser = users[email];
  $('userName').textContent = activeUser.name;
  $('loginBox').classList.add('hidden');
  $('depositBox').classList.remove('hidden');
};

// Logout
$('logoutBtn').onclick = () => {
  activeUser = null;
  $('depositBox').classList.add('hidden');
  $('loginBox').classList.remove('hidden');
};

// Deposit
$('depositForm').onsubmit = e => {
  e.preventDefault();
  const amt = $('depositAmount').value;
  if(amt<=0) { alert("Enter a valid amount"); return; }
  $('showAmount').textContent = "₦" + amt;
  $('bankDetails').classList.remove('hidden');
  // Save transaction
  const tx = {amt,time:new Date().toLocaleString()};
  activeUser.txs.push(tx);
  renderTxs();
};

function renderTxs(){
  const box = $('txList'); box.innerHTML='';
  activeUser.txs.slice().reverse().forEach(t=>{
    const div = document.createElement('div');
    div.className='tx';
    div.innerHTML=`<span>${t.time}</span><span>₦${t.amt}</span>`;
    box.appendChild(div);
  });
}
</script>
</body>
</html>
