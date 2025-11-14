<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>HELIORA - E-Commerce Demo</title>
  <style>
    /* ====== Basic CSS (clean, responsive) ====== */
    :root{
      --brand:#0b6efd;
      --muted:#666;
      --card:#fff;
      --bg:#f4f6fb;
      --radius:10px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:#111;line-height:1.4}
    .container{max-width:1100px;margin:24px auto;padding:0 16px}
    header{background:#fff;box-shadow:0 2px 8px rgba(10,10,10,0.05);position:sticky;top:0;z-index:10}
    .nav{display:flex;align-items:center;justify-content:space-between;padding:12px 16px}
    .brand{font-weight:700;color:var(--brand);font-size:20px}
    .menu{display:flex;gap:12px;align-items:center}
    .menu a{color:var(--muted);text-decoration:none;padding:8px;border-radius:6px}
    .menu a.active, .menu a:hover{background:rgba(11,110,253,0.08);color:var(--brand)}
    .btn{background:var(--brand);color:#fff;padding:8px 12px;border-radius:8px;border:none;cursor:pointer}
    main{padding:20px 0}
    .grid{display:grid;gap:16px}
    .grid.cols-3{grid-template-columns:repeat(3,1fr)}
    .card{background:var(--card);padding:14px;border-radius:12px;box-shadow:0 6px 16px rgba(15,15,15,0.05)}
    .product img{width:100%;height:160px;object-fit:cover;border-radius:8px}
    h2{margin:0 0 12px}
    small{color:var(--muted)}
    form label{display:block;margin-bottom:8px}
    input[type=text], input[type=email], input[type=password], textarea, select{
      width:100%;padding:8px;border-radius:8px;border:1px solid #ddd;margin-top:6px
    }
    .row{display:flex;gap:12px}
    .row > *{flex:1}
    .muted{color:var(--muted);font-size:14px}
    .center{display:flex;justify-content:center;align-items:center}
    .stars{color:gold}
    .small{font-size:13px}
    .linkish{background:none;border:0;color:var(--brand);cursor:pointer;padding:0}
    footer{padding:16px;text-align:center;color:var(--muted);margin-top:30px}
    @media (max-width:800px){
      .grid.cols-3{grid-template-columns:repeat(1,1fr)}
      .menu{gap:6px}
      header .nav{padding:10px}
    }
    /* tiny form error */
    .error{color:#b00020;background:#ffecec;padding:8px;border-radius:8px;margin-bottom:8px}
    .pill{display:inline-block;padding:6px 10px;border-radius:999px;background:#f1f6ff;color:var(--brand);font-weight:600}
  </style>
</head>
<body>
  <header>
    <div class="nav container">
      <div style="display:flex;gap:14px;align-items:center">
        <div class="brand">HELIORA</div>
        <nav class="menu" id="mainMenu">
          <a href="#" data-view="home" class="active">Home</a>
          <a href="#" data-view="products">Products</a>
          <a href="#" data-view="contact">Contact Us</a>
          <a href="#" data-view="about">About Us</a>
        </nav>
      </div>

      <div style="display:flex;gap:12px;align-items:center">
        <a href="#" data-view="wishlist" title="Wishlist">Wishlist</a>
        <a href="#" data-view="orders" title="Orders">Orders</a>
        <div id="authArea">
          <!-- login/register or user shown here -->
          <a href="#" data-view="login" id="loginBtn">Login</a>
          <a href="#" data-view="register" id="regBtn">Register</a>
        </div>
      </div>
    </div>
  </header>

  <main class="container" id="app">
    <!-- Views are rendered into this area -->
  </main>

  <footer>
    Built with ❤ for a greener future • Demo only — not production
  </footer>

<script>
/* ===========================
   In-memory product seed + localStorage helpers
   =========================== */
const seedProducts = [
  { id: 'p1', name: 'Solar Backpack', price: 1999, desc: 'Solar-charging backpack for phones', img: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=800&q=60' },
  { id: 'p2', name: 'Portable Solar Panel', price: 4999, desc: 'Foldable high-efficiency panel', img: 'https://images.unsplash.com/photo-1509395176047-4a66953fd231?auto=format&fit=crop&w=800&q=60' },
  { id: 'p3', name: 'Solar Lantern', price: 799, desc: 'Compact solar lantern for camping', img: 'https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=800&q=60' }
];

const STORAGE_KEYS = {
  USERS: 'ecom_users',
  LOGGED_IN: 'ecom_logged',
  WISHLIST: 'ecom_wishlist',
  ORDERS: 'ecom_orders',
  REVIEWS: 'ecom_reviews'
};

function read(key){ try { return JSON.parse(localStorage.getItem(key)||'null') } catch(e){return null} }
function write(key, v){ localStorage.setItem(key, JSON.stringify(v)) }

/* seed initial data */
if(!read('ecom_products')) write('ecom_products', seedProducts)
if(!read(STORAGE_KEYS.USERS)) write(STORAGE_KEYS.USERS, [])
if(!read(STORAGE_KEYS.WISHLIST)) write(STORAGE_KEYS.WISHLIST, {})
if(!read(STORAGE_KEYS.ORDERS)) write(STORAGE_KEYS.ORDERS, {})
if(!read(STORAGE_KEYS.REVIEWS)) write(STORAGE_KEYS.REVIEWS, {})

/* ===========================
   Simple Router & UI helpers
   =========================== */
const app = document.getElementById('app')
const menu = document.getElementById('mainMenu')
menu.addEventListener('click', e => {
  if(e.target.matches('a[data-view]')){
    e.preventDefault()
    const view = e.target.dataset.view
    navigate(view)
  }
})
document.addEventListener('click', e => {
  const a = e.target.closest('a[data-view]')
  if(a){ e.preventDefault(); navigate(a.dataset.view) }
})

function setActiveMenu(view){
  document.querySelectorAll('#mainMenu a').forEach(a => a.classList.toggle('active', a.dataset.view===view))
}

/* ===========================
   Auth helpers (client-side demo)
   =========================== */
function getUsers(){ return read(STORAGE_KEYS.USERS) || [] }
function saveUsers(u){ write(STORAGE_KEYS.USERS, u) }
function getLogged(){ return read(STORAGE_KEYS.LOGGED_IN) }
function setLogged(user){ write(STORAGE_KEYS.LOGGED_IN, user) ; renderHeader() }
function logout(){ localStorage.removeItem(STORAGE_KEYS.LOGGED_IN); renderHeader(); navigate('home') }

/* render header auth area */
function renderHeader(){
  const auth = document.getElementById('authArea')
  const user = getLogged()
  if(user){
    auth.innerHTML = \`
      <span class="pill small">Hi, \${escapeHtml(user.name)}</span>
      <button class="linkish" id="logoutBtn">Logout</button>
    \`
    document.getElementById('logoutBtn').onclick = () => logout()
  } else {
    auth.innerHTML = '<a href="#" data-view="login">Login</a><a href="#" data-view="register">Register</a>'
  }
}
renderHeader()

/* small escape to prevent injection when showing user input */
function escapeHtml(s){ return String(s).replace(/[&<>"]/g, c=>({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;' }[c])) }

/* ===========================
   Views: Home, Products, Product Detail, Register, Login, Wishlist, Orders, Reviews, Contact, About
   =========================== */

function navigate(view, opts = {}) {
  setActiveMenu(view)
  switch(view){
    case 'home': renderHome(); break;
    case 'products': renderProducts(); break;
    case 'product': renderProductDetail(opts.id); break;
    case 'register': renderRegister(); break;
    case 'login': renderLogin(); break;
    case 'wishlist': renderWishlist(); break;
    case 'orders': renderOrders(); break;
    case 'reviews': renderReviews(); break;
    case 'contact': renderContact(); break;
    case 'about': renderAbout(); break;
    default: renderHome();
  }
}

/* Home */
function renderHome(){
  app.innerHTML = \`
    <div class="card">
      <h2>Welcome to HELIORA</h2>
      <p class="muted">Shop solar-powered products and help build a greener future.</p>
      <div style="margin-top:16px">
        <button class="btn" data-view="products">Browse Products</button>
      </div>
    </div>

    <div style="margin-top:18px" class="grid cols-3" id="featured"></div>
  \`
  const container = document.getElementById('featured')
  const products = read('ecom_products') || []
  products.slice(0,3).forEach(p=>{
    const div = document.createElement('div')
    div.className = 'card product'
    div.innerHTML = \`
      <img src="\${p.img}" alt="" />
      <h3 style="margin-top:8px">\${escapeHtml(p.name)}</h3>
      <p class="muted small">\${escapeHtml(p.desc)}</p>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-top:10px">
        <strong>₹\${p.price}</strong>
        <div>
          <button class="btn" onclick="navigate('product',{id:'\${p.id}'})">View</button>
        </div>
      </div>
    \`
    container.appendChild(div)
  })
}

/* Products list */
function renderProducts(){
  const products = read('ecom_products') || []
  app.innerHTML = '<h2>Products</h2><div class="grid cols-3" id="plist"></div>'
  const container = document.getElementById('plist')
  products.forEach(p=>{
    const d = document.createElement('div')
    d.className = 'card product'
    d.innerHTML = \`
      <img src="\${p.img}" alt="" />
      <h3 style="margin-top:8px">\${escapeHtml(p.name)}</h3>
      <p class="muted small">\${escapeHtml(p.desc)}</p>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-top:10px">
        <strong>₹\${p.price}</strong>
        <div>
          <button class="btn" onclick="navigate('product',{id:'\${p.id}'})">View</button>
        </div>
      </div>
    \`
    container.appendChild(d)
  })
}

/* Product detail with add to wishlist / order / review */
function renderProductDetail(id){
  const products = read('ecom_products') || []
  const p = products.find(x=>x.id===id)
  if(!p) { app.innerHTML = '<div class="card">Product not found</div>'; return }
  const reviews = read(STORAGE_KEYS.REVIEWS)[p.id] || []
  const user = getLogged()
  app.innerHTML = \`
    <div class="card" style="display:flex;gap:18px;flex-wrap:wrap">
      <div style="flex:1;min-width:260px"><img src="\${p.img}" alt="" style="border-radius:10px;max-height:340px;object-fit:cover;width:100%"/></div>
      <div style="flex:1 1 320px">
        <h2>\${escapeHtml(p.name)}</h2>
        <p class="muted">\${escapeHtml(p.desc)}</p>
        <p style="margin-top:12px"><strong>Price: ₹\${p.price}</strong></p>

        <div style="margin-top:14px;display:flex;gap:8px">
          <button class="btn" id="addCartBtn">Place Order</button>
          <button class="btn" id="wishBtn" style="background:#fff;color:var(--brand);border:1px solid rgba(11,110,253,0.15)">Toggle Wishlist</button>
        </div>

        <div style="margin-top:18px">
          <h3 class="small">Reviews</h3>
          <div id="reviewsList"></div>
          <div style="margin-top:12px">\${ user ? reviewFormHTML() : '<div class="muted">Login to add a review.</div>' }</div>
        </div>
      </div>
    </div>
  \`

  document.getElementById('addCartBtn').onclick = () => placeOrder(p)
  document.getElementById('wishBtn').onclick = () => toggleWishlist(p.id)
  renderReviewsList(p.id)
}

/* review form helper */
function reviewFormHTML(){
  return \`
    <div>
      <label>Rating
        <select id="rateInput"><option value="5">5</option><option value="4">4</option><option value="3">3</option><option value="2">2</option><option value="1">1</option></select>
      </label>
      <label style="margin-top:8px">Comment
        <textarea id="commentInput" rows="3"></textarea>
      </label>
      <div style="margin-top:8px">
        <button class="btn" id="postReviewBtn">Post Review</button>
      </div>
    </div>
  \`
}

function renderReviewsList(productId){
  const list = read(STORAGE_KEYS.REVIEWS)[productId] || []
  const container = document.getElementById('reviewsList')
  container.innerHTML = ''
  if(!list.length) container.innerHTML = '<div class="muted small">No reviews yet.</div>'
  list.forEach(r=>{
    const div = document.createElement('div'); div.className='card small'; div.style.marginTop='8px'
    div.innerHTML = \`
      <div style="display:flex;justify-content:space-between;align-items:center">
        <strong>\${escapeHtml(r.userName)}</strong>
        <span class="stars">\${'★'.repeat(r.rating)}</span>
      </div>
      <div class="muted small">\${new Date(r.date).toLocaleString()}</div>
      <p style="margin-top:8px">\${escapeHtml(r.comment)}</p>
    \`
    container.appendChild(div)
  })
  const postBtn = document.getElementById('postReviewBtn')
  if(postBtn){
    postBtn.onclick = () => {
      const rating = parseInt(document.getElementById('rateInput').value,10)
      const comment = document.getElementById('commentInput').value.trim()
      if(!comment){ alert('Please add a comment'); return }
      const logged = getLogged(); if(!logged){ alert('Please login'); navigate('login'); return }
      const reviews = read(STORAGE_KEYS.REVIEWS)
      const arr = reviews[productId]||[]
      arr.unshift({ userId: logged.email, userName: logged.name, rating, comment, date: new Date().toISOString() })
      reviews[productId] = arr
      write(STORAGE_KEYS.REVIEWS, reviews)
      alert('Review posted')
      renderReviewsList(productId)
    }
  }
}

/* Wishlist toggle */
function toggleWishlist(productId){
  const user = getLogged(); if(!user){ alert('Please login'); navigate('login'); return }
  const map = read(STORAGE_KEYS.WISHLIST) || {}
  const list = map[user.email] || []
  const idx = list.indexOf(productId)
  if(idx>=0) list.splice(idx,1); else list.push(productId)
  map[user.email] = list
  write(STORAGE_KEYS.WISHLIST, map)
  alert(idx>=0 ? 'Removed from wishlist' : 'Added to wishlist')
}

/* Place an order (simple) */
function placeOrder(product){
  const user = getLogged(); if(!user){ alert('Please login to place order'); navigate('login'); return }
  const ordersMap = read(STORAGE_KEYS.ORDERS) || {}
  const userOrders = ordersMap[user.email] || []
  const order = { id: 'o'+Date.now(), items: [{ productId: product.id, name: product.name, price: product.price, qty:1 }], date: new Date().toISOString(), status: 'placed' }
  userOrders.unshift(order)
  ordersMap[user.email] = userOrders
  write(STORAGE_KEYS.ORDERS, ordersMap)
  alert('Order placed! Check Orders page.')
}

/* Wishlist page */
function renderWishlist(){
  const user = getLogged()
  if(!user){ app.innerHTML = '<div class="card">Please login to view wishlist.</div>'; return }
  app.innerHTML = '<h2>Wishlist</h2><div id="wl" class="grid cols-3"></div>'
  const list = (read(STORAGE_KEYS.WISHLIST)[user.email] || [])
  const products = read('ecom_products') || []
  const container = document.getElementById('wl')
  if(!list.length){ container.innerHTML = '<div class="card muted">Your wishlist is empty.</div>'; return }
  list.forEach(pid=>{
    const p = products.find(x=>x.id===pid)
    if(!p) return
    const d = document.createElement('div'); d.className='card product'
    d.innerHTML = \`
      <img src="\${p.img}" />
      <h3 style="margin-top:8px">\${escapeHtml(p.name)}</h3>
      <p class="muted small">₹\${p.price}</p>
      <div style="margin-top:8px;display:flex;gap:8px">
        <button class="btn" onclick="navigate('product',{id:'\${p.id}'})">View</button>
        <button class="linkish" onclick="toggleWishlist('\${p.id}')">Remove</button>
      </div>
    \`
    container.appendChild(d)
  })
}

/* Orders page */
function renderOrders(){
  const user = getLogged()
  if(!user){ app.innerHTML = '<div class="card">Please login to view orders.</div>'; return }
  const orders = read(STORAGE_KEYS.ORDERS)[user.email] || []
  app.innerHTML = '<h2>Orders</h2><div id="olist"></div>'
  const container = document.getElementById('olist')
  if(!orders.length) { container.innerHTML = '<div class="card muted">No orders yet.</div>'; return }
  orders.forEach(o=>{
    const div = document.createElement('div'); div.className='card'; div.style.marginTop='8px'
    div.innerHTML = \`
      <div style="display:flex;justify-content:space-between;align-items:center">
        <div><strong>Order #\${o.id}</strong><div class="muted small">\${new Date(o.date).toLocaleString()}</div></div>
        <div>\${o.status}</div>
      </div>
      <div style="margin-top:8px">\${o.items.map(it=>'<div style=\"padding:6px 0;border-top:1px solid #f0f0f0\"><strong>'+escapeHtml(it.name)+'</strong> - ₹'+it.price+' x '+it.qty+'</div>').join('')}</div>
    \`
    container.appendChild(div)
  })
}

/* Reviews page (list all product reviews) */
function renderReviews(){
  const reviewsMap = read(STORAGE_KEYS.REVIEWS) || {}
  app.innerHTML = '<h2>All Reviews</h2><div id="rlist"></div>'
  const container = document.getElementById('rlist')
  const prods = read('ecom_products') || []
  const flat = []
  Object.entries(reviewsMap).forEach(([pid, arr])=>{
    arr.forEach(r => flat.push({ productId: pid, productName: (prods.find(p=>p.id===pid)||{}).name || 'Unknown', ...r }))
  })
  if(!flat.length){ container.innerHTML = '<div class="card muted">No reviews yet.</div>'; return }
  flat.forEach(r=>{
    const d = document.createElement('div'); d.className='card'; d.style.marginTop='8px'
    d.innerHTML = \`
      <div style="display:flex;justify-content:space-between"><div><strong>\${escapeHtml(r.userName)}</strong> <small class="muted">on \${escapeHtml(r.productName)}</small></div><div class="stars">\${'★'.repeat(r.rating)}</div></div>
      <div class="muted small">\${new Date(r.date).toLocaleString()}</div>
      <p style="margin-top:8px">\${escapeHtml(r.comment)}</p>
    \`
    container.appendChild(d)
  })
}

/* Contact page (customer care) */
function renderContact(){
  app.innerHTML = \`
    <div class="card" style="max-width:700px;margin:0 auto">
      <h2>Contact Us</h2>
      <p class="muted">We will get back to you within 24-48 hours. (Demo stores message in localStorage)</p>
      <div id="contactError"></div>
      <form id="contactForm">
        <label>Name
          <input type="text" id="cname" />
        </label>
        <label>Email
          <input type="email" id="cemail" />
        </label>
        <label>Message
          <textarea id="cmessage" rows="4"></textarea>
        </label>
        <div style="margin-top:8px">
          <button class="btn" type="submit">Send</button>
        </div>
      </form>
    </div>
  \`
  document.getElementById('contactForm').onsubmit = (e) => {
    e.preventDefault()
    const name = document.getElementById('cname').value.trim()
    const email = document.getElementById('cemail').value.trim()
    const message = document.getElementById('cmessage').value.trim()
    if(!name || !email || !message){ document.getElementById('contactError').innerHTML = '<div class="error">All fields required</div>'; return }
    const contacts = read('ecom_contacts') || []
    contacts.unshift({ id:'c'+Date.now(), name, email, message, date:new Date().toISOString() })
    write('ecom_contacts', contacts)
    document.getElementById('contactError').innerHTML = '<div class="pill">Message sent — thank you!</div>'
    document.getElementById('contactForm').reset()
  }
}

/* About */
function renderAbout(){
  app.innerHTML = \`
    <div class="card">
      <h2>About HELIORA</h2>
      <p class="muted">HELIORA demo showcases a simple e-commerce front-end built with HTML, CSS and vanilla JavaScript. This is a learning/demo project — not production-ready.</p>
      <ul style="margin-top:12px">
        <li>Menu navigation</li>
        <li>User registration & login (client-side demo)</li>
        <li>Wishlist, Orders, Reviews, Contact</li>
      </ul>
    </div>
  \`
}

/* Register */
function renderRegister(){
  app.innerHTML = \`
    <div class="card" style="max-width:520px;margin:0 auto">
      <h2>Register</h2>
      <div id="regError"></div>
      <form id="regForm">
        <label>Name <input type="text" id="rname" /></label>
        <label>Email <input type="email" id="remail" /></label>
        <label>Password <input type="password" id="rpass" /></label>
        <div style="margin-top:8px"><button class="btn" type="submit">Create account</button></div>
      </form>
      <p class="muted small" style="margin-top:8px">Already have an account? <a href="#" data-view="login">Login</a></p>
    </div>
  \`
  document.getElementById('regForm').onsubmit = (e) => {
    e.preventDefault()
    const name = document.getElementById('rname').value.trim()
    const email = document.getElementById('remail').value.trim()
    const pass = document.getElementById('rpass').value
    const err = validateRegister(name, email, pass)
    if(err){ document.getElementById('regError').innerHTML = '<div class="error">'+err+'</div>'; return }
    const users = getUsers()
    if(users.find(u=>u.email===email)){ document.getElementById('regError').innerHTML = '<div class="error">Email already registered</div>'; return }
    users.push({ name, email, password: pass })
    saveUsers(users)
    alert('Registered successfully. Please login.')
    navigate('login')
  }
}

/* Login */
function renderLogin(){
  app.innerHTML = \`
    <div class="card" style="max-width:520px;margin:0 auto">
      <h2>Login</h2>
      <div id="loginError"></div>
      <form id="loginForm">
        <label>Email <input type="email" id="lemail" /></label>
        <label>Password <input type="password" id="lpass" /></label>
        <div style="margin-top:8px"><button class="btn" type="submit">Login</button></div>
      </form>
      <p class="muted small" style="margin-top:8px">No account? <a href="#" data-view="register">Register</a></p>
    </div>
  \`
  document.getElementById('loginForm').onsubmit = (e) => {
    e.preventDefault()
    const email = document.getElementById('lemail').value.trim()
    const pass = document.getElementById('lpass').value
    if(!email || !pass){ document.getElementById('loginError').innerHTML = '<div class="error">Both fields required</div>'; return }
    const users = getUsers()
    const u = users.find(x=>x.email===email && x.password===pass)
    if(!u){ document.getElementById('loginError').innerHTML = '<div class="error">Invalid credentials</div>'; return }
    setLogged({ name: u.name, email: u.email })
    alert('Logged in!')
    navigate('home')
  }
}

/* simple validation for register */
function validateRegister(name,email,pass){
  if(!name) return 'Name required'
  if(!email.match(/^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$/)) return 'Valid email required'
  if(pass.length < 6) return 'Password must be at least 6 characters'
  return null
}

/* initialize: setup wishlist/orders objects if not present */
if(!read(STORAGE_KEYS.WISHLIST)) write(STORAGE_KEYS.WISHLIST, {})
if(!read(STORAGE_KEYS.ORDERS)) write(STORAGE_KEYS.ORDERS, {})
if(!read(STORAGE_KEYS.REVIEWS)) write(STORAGE_KEYS.REVIEWS, {})

/* initial navigation */
navigate('home')

/* Expose navigate globally so inline onclicks can call it */
window.navigate = navigate
window.toggleWishlist = toggleWishlist
window.placeOrder = placeOrder
</script>
</body>
</html># web-assignment
