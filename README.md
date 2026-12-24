<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HomeMart Furniture &amp; Decor</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Lora:wght@500;700&family=Poppins:wght@400;500;600&display=swap">
<style>
/* ===== 1. Design tokens (colours from the task brief) ===== */
:root{--brown:#8B6B4A;--dark:#4A3727;--cream:#F5EDE6;--gold:#D4A574;--card:#FFFCF9;--line:#E4D6C8;--muted:#7A6A5C;
  --serif:'Lora',Georgia,serif;--sans:'Poppins',system-ui,sans-serif}
*{box-sizing:border-box}
body{margin:0;background:var(--cream);color:var(--dark);font:15px/1.6 var(--sans)}
h1,h2,h3{font-family:var(--serif);line-height:1.25;margin:0 0 .5em;text-wrap:balance}
h1{font-size:clamp(2rem,5vw,3.3rem)} h2{font-size:1.6rem}
a{color:inherit;text-decoration:none}
svg{display:block;width:100%;height:auto}
.wrap{max-width:1140px;margin:0 auto;padding-inline:16px}
section{padding-block:28px}
.muted{color:var(--muted)} .small{font-size:13px}

/* ===== 2. Buttons and form controls ===== */
button,.btn{font:500 14px var(--sans);cursor:pointer;border:1px solid var(--brown);background:var(--brown);color:#fff;border-radius:6px;padding:10px 18px;display:inline-block;transition:background .2s,transform .2s}
button:hover,.btn:hover{background:var(--dark);transform:translateY(-1px)}
.ghost{background:transparent;color:var(--brown)} .ghost:hover{color:#fff}
:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
input,select,textarea{font:14px var(--sans);width:100%;padding:10px;border:1px solid var(--line);border-radius:6px;background:#fff;color:var(--dark)}
label{display:block;font-size:13px;font-weight:500;margin-bottom:10px}

/* ===== 3. Navigation ===== */
header{position:sticky;top:0;z-index:5;background:var(--card);border-bottom:1px solid var(--line)}
.bar{display:flex;align-items:center;gap:18px;padding-block:12px;flex-wrap:wrap}
.logo{font:700 1.45rem var(--serif);color:var(--brown)}
nav{display:flex;gap:12px;flex-wrap:wrap;flex:1;font-size:13.5px}
nav a:hover{color:var(--brown);text-decoration:underline}
#search{width:150px}
.count{background:var(--gold);border-radius:20px;padding:0 7px;font-size:12px;font-weight:600}
#burger{display:none}

/* ===== 4. Home page ===== */
.hero{display:grid;grid-template-columns:1fr 1.1fr;gap:28px;align-items:center}
.scene{background:linear-gradient(#EBDCCB 70%,#C9A887 70%);border-radius:200px 200px 12px 12px;padding:60px 24px 20px}
.tiles{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
.tile{background:var(--card);border-radius:12px;padding:16px;text-align:center;font:700 1.05rem var(--serif);transition:transform .2s}
.tile:hover{transform:translateY(-4px)}
.offer{background:var(--dark);color:var(--cream);border-radius:14px;padding:28px;display:flex;gap:20px;justify-content:space-between;align-items:center;flex-wrap:wrap}
.offer b{color:var(--gold)} .offer h2{margin:0}

/* ===== 5. Product grid and filters ===== */
.shop{display:grid;grid-template-columns:230px 1fr;gap:24px;align-items:start}
.panel{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:18px;min-width:0}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:18px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;overflow:hidden;display:flex;flex-direction:column;transition:box-shadow .2s,transform .2s}
.card:hover{box-shadow:0 10px 24px #4a37272a;transform:translateY(-4px)}
.pic{background:#EFE3D6;padding:14px}
.info{padding:14px;display:flex;flex-direction:column;gap:6px;flex:1}
.info h3{margin:0;font-size:1.05rem}
.row{display:flex;gap:10px;justify-content:space-between;align-items:center;flex-wrap:wrap}
.price{font-weight:600;font-size:1.1rem} s{color:var(--muted);font-size:13px}
.stars{color:#B07A2A}

/* ===== 6. Detail, cart, checkout, account ===== */
.two{display:grid;grid-template-columns:1.2fr 1fr;gap:28px;align-items:start}
.two>*{min-width:0}
.thumbs{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:10px}
.thumbs button{background:#EFE3D6;border-color:var(--line);padding:6px}
.swatch{width:30px;height:30px;border-radius:50%;padding:0;border:2px solid var(--line)}
.swatch[aria-pressed=true]{border-color:var(--dark);box-shadow:0 0 0 2px var(--gold)}
table{width:100%;border-collapse:collapse} td,th{padding:8px 4px;border-bottom:1px solid var(--line);text-align:left}
.item{display:grid;grid-template-columns:100px 1fr auto;gap:14px;align-items:center;margin-bottom:12px}
.qty button{padding:4px 12px}
.choice{display:flex;gap:10px;align-items:center;border:1px solid var(--line);border-radius:8px;padding:10px;margin-bottom:8px}
.choice input{width:auto}
.track{display:flex;gap:4px;margin:10px 0}
.track span{flex:1;border-top:5px solid var(--line);font-size:12px;padding-top:4px}
.track .done{border-color:var(--brown);font-weight:600}
.error{color:#A4302A;min-height:1.4em}
#toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:var(--dark);color:#fff;padding:11px 20px;border-radius:30px;opacity:0;pointer-events:none;transition:opacity .3s;z-index:9}
#toast.show{opacity:1}
footer{background:var(--dark);color:var(--cream);padding-block:24px;margin-top:30px}

/* ===== 7. Responsive layout ===== */
@media(max-width:820px){
  .hero,.shop,.two{grid-template-columns:1fr}
  .tiles{grid-template-columns:repeat(2,1fr)}
  #burger{display:block;margin-left:auto;padding:6px 14px}
  nav{display:none;order:5;flex-basis:100%;flex-direction:column}
  nav.open{display:flex}
  #search{width:100%;order:4}
  .item{grid-template-columns:70px 1fr}
}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<header>
  <div class="wrap bar">
    <a class="logo" href="#home">🏠 HomeMart</a>
    <button id="burger" aria-label="Menu">☰</button>
    <nav id="nav">
      <a href="#home">Home</a><a href="#shop">Shop All</a><a href="#living-room">Living Room</a>
      <a href="#bedroom">Bedroom</a><a href="#dining">Dining</a><a href="#office">Office &amp; Decor</a>
      <a href="#about">About</a><a href="#contact">Contact</a><a href="#account">Account</a>
      <a href="#cart">Cart <span class="count" id="count">0</span></a>
    </nav>
    <input id="search" type="search" placeholder="Search furniture" aria-label="Search products">
  </div>
</header>
<main class="wrap" id="app"></main>
<footer><div class="wrap row small"><span>HomeMart · Student demo project (WD-EC-004). No real orders or payments.</span><span><a href="#about">About</a> · <a href="#contact">Contact</a></span></div></footer>
<div id="toast" role="status"></div>

<script>
/* ===== A. Data (no database: plain JavaScript arrays) ===== */
const CATS = {'living-room':'Living Room', bedroom:'Bedroom', dining:'Dining & Kitchen', office:'Office & Decor'};
const COLORS = {Walnut:'#7A5536', Sand:'#C9A87C', Olive:'#7D7F55', Terracotta:'#B5654A', Charcoal:'#55504C'};

// [name, type, category, price, material, colour, brand, W, D, H (inches), rating, drawing]
const products = [
  ['Aster Sectional Sofa','Sofas & Sectionals','living-room',54999,'Fabric','Olive','Nestwood',98,65,34,4.8,'sofa'],
  ['Banyan Coffee Table','Coffee Tables','living-room',8999,'Wood','Walnut','Kaira',42,24,18,4.5,'table'],
  ['Marlow TV Unit','TV Units','living-room',15999,'Wood','Sand','Nestwood',70,16,22,4.4,'cabinet'],
  ['Ledger Bookshelf','Bookshelves','living-room',11499,'Wood','Walnut','Oakline',32,12,72,4.6,'shelf'],
  ['Juno Accent Chair','Accent Chairs','living-room',12999,'Fabric','Terracotta','Kaira',29,31,33,4.7,'armchair'],
  ['Solace King Bed','Beds & Headboards','bedroom',42999,'Wood','Walnut','Oakline',80,76,48,4.7,'bed'],
  ['Haven Wardrobe','Wardrobes','bedroom',32999,'Engineered Wood','Sand','Nestwood',48,24,78,4.3,'wardrobe'],
  ['Pebble Nightstand','Nightstands','bedroom',4999,'Wood','Sand','Kaira',20,16,22,4.5,'cabinet'],
  ['Willow Dresser','Dressers','bedroom',18999,'Engineered Wood','Olive','Oakline',52,18,34,4.2,'dresser'],
  ['CloudRest Mattress','Mattresses','bedroom',16999,'Foam','Sand','CloudRest',78,72,8,4.6,'mattress'],
  ['Gather Dining Table','Dining Tables','dining',28999,'Wood','Walnut','Oakline',72,36,30,4.8,'table'],
  ['Cane Dining Chair','Dining Chairs','dining',5499,'Wood','Sand','Kaira',18,20,34,4.4,'chair'],
  ['Prep Kitchen Island','Kitchen Islands','dining',24999,'Engineered Wood','Charcoal','Nestwood',54,26,36,4.3,'dresser'],
  ['Perch Bar Stool','Bar Stools','dining',3999,'Metal','Charcoal','Ferro',16,16,30,4.1,'stool'],
  ['Heirloom Sideboard','Sideboards','dining',21999,'Wood','Olive','Oakline',60,18,32,4.6,'cabinet'],
  ['Focus Work Desk','Desks & Workstations','office',13999,'Engineered Wood','Sand','Ferro',55,26,30,4.5,'table'],
  ['ErgoLift Office Chair','Office Chairs','office',9999,'Fabric','Charcoal','Ferro',26,26,42,4.4,'office'],
  ['Saffron Wool Rug','Rugs & Carpets','office',7499,'Wool','Terracotta','Kaira',96,60,1,4.5,'rug'],
  ['Glow Floor Lamp','Lamps & Lighting','office',3499,'Metal','Charcoal','Ferro',16,16,60,4.3,'lamp'],
  ['Arch Wall Mirror','Wall Decor','office',4499,'Metal','Walnut','Kaira',24,2,36,4.6,'mirror']
].map(([name,type,category,price,material,color,brand,w,d,h,rating,art],i)=>
  ({id:i+1,name,type,category,price,material,color,brand,w,d,h,rating,art}));

const STEPS = ['Placed','Packed','Shipped','Delivered'];

/* ===== B. Saved state (localStorage, optional) ===== */
const load = (key, fallback) => { try { return JSON.parse(localStorage.getItem('hm_'+key)) ?? fallback; } catch { return fallback; } };
const save = () => { try { for (const [k,v] of Object.entries({cart,wishlist,user,orders,addresses,reviews})) localStorage.setItem('hm_'+k, JSON.stringify(v)); } catch {} };
let cart = load('cart', []), wishlist = load('wishlist', []), user = load('user', null);
let orders = load('orders', []), addresses = load('addresses', []), reviews = load('reviews', {});
let coupon = '', delivery = 'standard';
const filters = {q:'', category:'', type:'', max:60000, material:'', color:'', brand:'', sort:'featured'};

/* ===== C. Helpers ===== */
const $ = s => document.querySelector(s);
const money = n => '₹' + Math.round(n).toLocaleString('en-IN');
const esc = t => String(t).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const byId = id => products.find(p => p.id === Number(id));
function toast(msg){ const t=$('#toast'); t.textContent=msg; t.classList.add('show'); clearTimeout(t.timer); t.timer=setTimeout(()=>t.classList.remove('show'),1800); }

/* ===== D. Furniture drawings (inline SVG, so no image files are needed) ===== */
function draw(kind, colorName){
  const c = COLORS[colorName] || colorName, leg = '#4A3727', light = '#F5EDE6';
  const r = (x,y,w,h,f=c,rx=4) => `<rect x="${x}" y="${y}" width="${w}" height="${h}" rx="${rx}" fill="${f}"/>`;
  const shapes = {
    sofa: r(35,45,170,60,c,16)+r(20,80,30,55)+r(190,80,30,55)+r(45,92,74,36,c)+r(121,92,74,36,c)+r(45,92,150,4,'#0002')+r(40,133,8,16,leg)+r(192,133,8,16,leg),
    armchair: r(75,35,90,75,c,28)+r(60,80,24,52)+r(156,80,24,52)+r(78,95,84,34)+r(72,130,8,22,leg)+r(160,130,8,22,leg),
    table: r(30,65,180,14)+r(45,79,10,70,leg)+r(185,79,10,70,leg)+r(55,88,130,6,c)+r(102,45,14,20,'#D4A574'),
    cabinet: r(30,60,180,75)+r(40,70,50,55,'#0002')+r(95,70,50,55,'#0002')+r(150,70,50,55,'#0002')+r(83,92,4,12,light)+r(138,92,4,12,light)+r(155,92,4,12,light)+r(42,135,8,16,leg)+r(190,135,8,16,leg),
    dresser: r(45,40,150,105)+[50,82,114].map(y=>r(55,y,130,26,'#0002')+r(105,y+11,30,5,light)).join('')+r(55,145,8,12,leg)+r(177,145,8,12,leg),
    shelf: r(65,12,110,145)+[20,55,90,122].map((y,i)=>r(73,y,94,28,light)+r(80+i*6,y+6,8,22,'#B5654A')+r(90+i*6,y+10,8,18,'#7D7F55')+r(102+i*6,y+4,8,24,'#D4A574')).join(''),
    wardrobe: r(55,10,130,142)+r(62,17,56,128,'#0001')+r(122,17,56,128,'#0001')+r(110,68,4,26,leg)+r(126,68,4,26,leg)+r(62,152,8,8,leg)+r(170,152,8,8,leg),
    bed: r(25,35,190,75,c,20)+r(40,75,70,28,light,10)+r(130,75,70,28,light,10)+r(20,98,200,38,'#D4A574',8)+r(20,120,200,20)+r(26,140,10,14,leg)+r(204,140,10,14,leg),
    mattress: r(25,80,190,50,c,16)+r(25,92,190,3,'#8B6B4A')+r(25,116,190,3,'#8B6B4A')+r(45,66,60,20,light,9),
    chair: r(85,20,70,70,c,10)+r(95,32,50,44,'#D4A574')+r(80,90,80,14)+r(85,104,8,50,leg)+r(147,104,8,50,leg),
    stool: r(80,45,80,18,c,9)+r(90,63,8,92,leg)+r(142,63,8,92,leg)+r(94,115,52,7,leg),
    office: r(85,20,70,70,c,18)+r(75,92,90,18,c,9)+r(115,108,10,35,leg)+r(80,140,80,7,leg)+r(78,147,12,12,leg,6)+r(150,147,12,12,leg,6),
    rug: `<path d="M50 70H190L220 135H20Z" fill="${c}"/><path d="M62 80H178L198 125H42Z" fill="none" stroke="#F5EDE6" stroke-width="4"/><path d="M120 88L145 102L120 116L95 102Z" fill="#D4A574"/>`,
    lamp: `<path d="M95 15H145L165 60H75Z" fill="#D4A574"/>`+r(117,60,6,90,c)+r(92,148,56,10,c),
    mirror: `<path d="M75 155V70a45 55 0 0 1 90 0V155Z" fill="${c}"/><path d="M84 147V72a36 46 0 0 1 72 0V147Z" fill="#DCE6E4"/><path d="M96 90L130 55" stroke="#fff" stroke-width="6"/>`
  };
  return `<svg viewBox="0 0 240 170" role="img" aria-label="${kind} illustration"><ellipse cx="120" cy="158" rx="100" ry="7" fill="#0001"/>${shapes[kind]}</svg>`;
}

/* ===== E. Reusable pieces ===== */
const card = p => `<article class="card"><a class="pic" href="#product-${p.id}">${draw(p.art,p.color)}</a>
  <div class="info"><span class="small muted">${p.type} · ${p.brand}</span><h3><a href="#product-${p.id}">${p.name}</a></h3>
  <span class="small"><span class="stars">★</span> ${p.rating} · ${p.material}</span>
  <div class="row"><span class="price">${money(p.price)}</span>
  <button class="ghost" data-wish="${p.id}" aria-label="Wishlist">${wishlist.includes(p.id)?'♥':'♡'}</button></div>
  <button data-add="${p.id}">Add to cart</button></div></article>`;
const options = (list, selected, all) => `<option value="">${all}</option>` + list.map(v=>`<option value="${v}" ${v===selected?'selected':''}>${CATS[v]||v}</option>`).join('');
const unique = key => [...new Set(products.map(p=>p[key]))];

/* ===== F. Pages ===== */
const pages = {
  home: () => `
    <section class="hero"><div><h1>Furniture that makes a house feel like home</h1>
      <p>Warm woods, soft fabrics and honest sizes for every room.</p>
      <a class="btn" href="#shop">Shop the collection</a> <a class="btn ghost" href="#about">Our story</a></div>
      <div class="scene">${draw('sofa','Terracotta')}</div></section>
    <section><h2>Shop by room</h2><div class="tiles">
      ${[['living-room','armchair'],['bedroom','bed'],['dining','table'],['office','office']].map(([k,a])=>`<a class="tile" href="#${k}">${draw(a,'Walnut')}${CATS[k]}</a>`).join('')}</div></section>
    <section><div class="offer"><div><h2>Winter home sale</h2><span>Use code <b>HOME10</b> at the cart for 10% off. Free standard delivery above ₹25,000.</span></div><a class="btn" href="#shop">See offers</a></div></section>
    <section><h2>Featured collection</h2><div class="grid">${[1,6,11,5].map(byId).map(card).join('')}</div></section>`,

  shop: () => `
    <section><h2>${filters.category ? CATS[filters.category] : 'All furniture'}</h2><div class="shop">
      <form class="panel" id="filters">
        <label>Category<select name="category">${options(Object.keys(CATS),filters.category,'All rooms')}</select></label>
        <label>Type<select name="type">${options(products.filter(p=>!filters.category||p.category===filters.category).map(p=>p.type),filters.type,'All types')}</select></label>
        <label>Max price: <b id="maxLabel">${money(filters.max)}</b><input type="range" name="max" min="3000" max="60000" step="1000" value="${filters.max}"></label>
        <label>Material<select name="material">${options(unique('material'),filters.material,'Any material')}</select></label>
        <label>Colour<select name="color">${options(unique('color'),filters.color,'Any colour')}</select></label>
        <label>Brand<select name="brand">${options(unique('brand'),filters.brand,'Any brand')}</select></label>
        <label>Sort<select name="sort">${[['featured','Featured'],['low','Price: low to high'],['high','Price: high to low'],['rating','Top rated']].map(([v,t])=>`<option value="${v}" ${filters.sort===v?'selected':''}>${t}</option>`).join('')}</select></label>
        <button type="button" class="ghost" id="clear">Clear filters</button>
      </form><div style="min-width:0"><p class="muted" id="found"></p><div class="grid" id="results"></div></div></div></section>`,

  product: id => {
    const p = byId(id); if (!p) return pages.home();
    const list = reviews[p.id] || [];
    const related = products.filter(x=>x.category===p.category && x.id!==p.id).slice(0,4);
    return `<section><p class="small"><a href="#shop">Shop</a> / <a href="#${p.category}">${CATS[p.category]}</a> / ${p.name}</p><div class="two">
      <div><div class="pic" id="main">${draw(p.art,p.color)}</div><div class="thumbs">
        <button data-view="front" aria-label="Front view">${draw(p.art,p.color)}</button>
        <button data-view="close" aria-label="Close-up"><div style="overflow:hidden"><div style="transform:scale(2)">${draw(p.art,p.color)}</div></div></button>
        <button data-view="room" aria-label="In a room"><div class="scene" style="padding:20px 6px 6px">${draw(p.art,p.color)}</div></button></div></div>
      <div><h1>${p.name}</h1><p><span class="stars">★</span> ${p.rating} · ${p.brand}</p><p class="price">${money(p.price)} <s>${money(p.price*1.2)}</s></p>
        <p>The ${p.name.toLowerCase()} is made of ${p.material.toLowerCase()} in a ${p.color.toLowerCase()} finish, built to suit everyday family life.</p>
        <p class="small">Preview colour</p><p>${Object.entries(COLORS).map(([n,h])=>`<button class="swatch" style="background:${h}" data-color="${n}" aria-label="${n}" aria-pressed="${n===p.color}"></button>`).join(' ')}</p>
        <p class="small muted">Swatches preview the look. The item ships in ${p.color}.</p>
        <table><tr><th>Material</th><td>${p.material}</td></tr><tr><th>Width</th><td>${p.w} in</td></tr><tr><th>Depth</th><td>${p.d} in</td></tr><tr><th>Height</th><td>${p.h} in</td></tr></table>
        <p><button data-add="${p.id}">Add to cart</button> <button class="ghost" data-wish="${p.id}">${wishlist.includes(p.id)?'♥ Saved':'♡ Add to wishlist'}</button></p></div></div></section>
      <section><h2>Reviews</h2><div class="two"><div>${list.length ? list.map(v=>`<p class="panel"><span class="stars">${'★'.repeat(v.stars)}</span> <b>${esc(v.name)}</b><br>${esc(v.text)}</p>`).join('') : '<p class="muted">No written reviews yet. Be the first.</p>'}</div>
        <form class="panel" id="review" data-id="${p.id}"><label>Your name<input name="name" required></label>
        <label>Stars<select name="stars"><option>5</option><option>4</option><option>3</option><option>2</option><option>1</option></select></label>
        <label>Review<textarea name="text" required></textarea></label><button>Post review</button></form></div></section>
      <section><h2>Related products</h2><div class="grid">${related.map(card).join('')}</div></section>`;
  },

  cart: () => {
    if (!cart.length) return `<section><h2>Your cart</h2><p>Your cart is empty.</p><a class="btn" href="#shop">Browse furniture</a></section>`;
    return `<section><h2>Your cart</h2><div class="two"><div>${cart.map(i=>{ const p=byId(i.id); return `
      <div class="panel item"><div class="pic">${draw(p.art,p.color)}</div>
      <div><b>${p.name}</b><br><span class="small muted">${money(p.price)} each</span>
      <div class="qty"><button data-qty="${p.id}" data-step="-1">−</button> ${i.qty} <button data-qty="${p.id}" data-step="1">+</button> <button class="ghost" data-remove="${p.id}">Remove</button></div></div>
      <b>${money(p.price*i.qty)}</b></div>`;}).join('')}</div>
      <div class="panel">${summary()}<form id="coupon" class="row"><input name="code" placeholder="Coupon code" value="${coupon}" style="flex:1"><button class="ghost">Apply</button></form>
      <p><a class="btn" href="#checkout">Proceed to checkout</a></p></div></div></section>`;
  },

  checkout: () => {
    if (!cart.length) return pages.cart();
    if (!user) return `<section><h2>Checkout</h2><p>Please log in to place your order.</p><a class="btn" href="#login">Log in or register</a></section>`;
    const a = addresses[0] || {};
    return `<section><h2>Checkout</h2><form id="order" class="two"><div class="panel">
      <h3>Shipping address</h3>
      <label>Full name<input name="name" required value="${esc(a.name||user.name)}"></label>
      <label>Phone (10 digits)<input name="phone" required pattern="[0-9]{10}" inputmode="numeric" value="${esc(a.phone||'')}"></label>
      <label>Address<textarea name="street" required>${esc(a.street||'')}</textarea></label>
      <label>City<input name="city" required value="${esc(a.city||'')}"></label>
      <label>PIN code<input name="pin" required pattern="[0-9]{6}" inputmode="numeric" value="${esc(a.pin||'')}"></label>
      <h3>Delivery option</h3>
      ${[['standard','Standard (5 days)'],['express','Express (2 days), ₹1,499'],['pickup','Store pickup, free']].map(([v,t])=>`<label class="choice"><input type="radio" name="delivery" value="${v}" ${delivery===v?'checked':''}>${t}</label>`).join('')}
      <label>Delivery date<input type="date" name="date" id="date" required></label>
      <h3>Payment method (simulated)</h3>
      ${['Cash on delivery','UPI','Card'].map((m,i)=>`<label class="choice"><input type="radio" name="pay" value="${m}" ${i?'':'checked'}>${m}</label>`).join('')}
      </div><div class="panel"><h3>Order summary</h3>${cart.map(i=>`<div class="row small"><span>${byId(i.id).name} × ${i.qty}</span><span>${money(byId(i.id).price*i.qty)}</span></div>`).join('')}
      <div id="totals">${summary()}</div><button>Place order</button></div></form></section>`;
  },

  login: () => `<section><h2>Welcome to HomeMart</h2><p class="muted">Simulated login for this demo. Do not use a real password; it is never saved.</p><div class="two">
    <form class="panel" id="login"><h3>Log in</h3><label>Email<input name="email" type="email" required></label><label>Password<input name="password" type="password" required minlength="6"></label><button>Log in</button></form>
    <form class="panel" id="register"><h3>Register</h3><label>Name<input name="name" required></label><label>Email<input name="email" type="email" required></label><label>Password (6+ characters)<input name="password" type="password" required minlength="6"></label><button>Create account</button></form></div></section>`,

  account: () => {
    if (!user) return pages.login();
    const wished = wishlist.map(byId);
    return `<section class="row"><div><h2>Hello, ${esc(user.name)}</h2><span class="muted">${esc(user.email)}</span></div><button class="ghost" id="logout">Log out</button></section>
      <section class="two"><form class="panel" id="profile"><h3>Profile</h3><label>Name<input name="name" required value="${esc(user.name)}"></label><button>Save profile</button></form>
      <div class="panel"><h3>Saved addresses</h3>${addresses.length?addresses.map(a=>`<p>${esc(a.name)}, ${esc(a.street)}, ${esc(a.city)} ${esc(a.pin)}</p>`).join(''):'<p class="muted">Saved when you place your first order.</p>'}</div></section>
      <section><h2>Order history</h2>${orders.length?orders.map((o,n)=>`<div class="panel" style="margin-bottom:12px"><div class="row"><b>${o.id}</b><span>${money(o.total)} · ${o.pay}</span></div>
        <div class="small">${o.items.map(i=>byId(i.id).name+' × '+i.qty).join(', ')}<br>Delivery on ${o.date}</div>
        <div class="track">${STEPS.map((s,i)=>`<span class="${i<=o.step?'done':''}">${s}</span>`).join('')}</div>
        ${o.step<3?`<button class="ghost" data-track="${n}">Simulate next update</button>`:''}</div>`).join(''):'<p class="muted">No orders yet.</p>'}</section>
      <section><h2>Wishlist</h2>${wished.length?`<div class="grid">${wished.map(card).join('')}</div>`:'<p class="muted">Tap ♡ on any product to save it.</p>'}</section>`;
  },

  about: () => `<section class="two"><div><h1>About HomeMart</h1><p>HomeMart is a demo furniture store built around one idea: a home should feel warm before it looks expensive.</p>
    <h2>Craftsmanship</h2><p>Our pieces are designed with solid joints, rounded edges and finishes that can be repaired.</p>
    <h2>Sustainability</h2><p>We favour responsibly sourced wood, low-waste cutting and flat-pack shipping that needs less space on the road.</p></div>
    <div class="scene">${draw('armchair','Olive')}</div></section>`,

  contact: () => `<section><h2>Visit or write to us</h2><div class="two"><div class="panel"><h3>Store locator</h3>
    <label>City<select id="store">${Object.keys(STORES).map(c=>`<option>${c}</option>`).join('')}</select></label><p id="storeInfo">${STORES.Chennai}</p>
    <p><b>Hours:</b> Monday to Saturday, 10 am to 8 pm<br><b>Phone:</b> +91 00000 00000 (sample)</p></div>
    <form class="panel" id="contact"><h3>Send a message</h3><label>Name<input name="name" required></label><label>Email<input name="email" type="email" required></label><label>Message<textarea name="message" required></textarea></label><button>Send (demo)</button></form></div></section>`
};
const STORES = {Chennai:'Sample showroom, Anna Nagar, Chennai', Coimbatore:'Sample showroom, RS Puram, Coimbatore', Bengaluru:'Sample showroom, Indiranagar, Bengaluru'};

/* ===== G. Price calculation ===== */
function totals(){
  const sub = cart.reduce((s,i)=>s + byId(i.id).price*i.qty, 0);
  const off = coupon==='HOME10' ? Math.round(sub*0.1) : 0;
  const ship = delivery==='express' ? 1499 : delivery==='pickup' || sub>=25000 ? 0 : 799;
  return {sub, off, ship, total: sub-off+ship};
}
function summary(){
  const t = totals();
  return `<table><tr><td>Subtotal</td><td>${money(t.sub)}</td></tr><tr><td>Discount</td><td>− ${money(t.off)}</td></tr><tr><td>Delivery</td><td>${t.ship?money(t.ship):'Free'}</td></tr><tr><th>Total (incl. taxes)</th><th>${money(t.total)}</th></tr></table><br>`;
}

/* ===== H. Filtering and search ===== */
function showResults(){
  if (!$('#results')) return;
  const q = filters.q.trim().toLowerCase();
  const list = products.filter(p =>
    (!q || `${p.name} ${p.type} ${p.material} ${p.brand}`.toLowerCase().includes(q)) &&
    ['category','type','material','color','brand'].every(k => !filters[k] || p[k]===filters[k]) &&
    p.price <= filters.max);
  const sorters = {low:(a,b)=>a.price-b.price, high:(a,b)=>b.price-a.price, rating:(a,b)=>b.rating-a.rating};
  if (sorters[filters.sort]) list.sort(sorters[filters.sort]);
  $('#found').textContent = list.length + ' products';
  $('#results').innerHTML = list.length ? list.map(card).join('') : '<p>Nothing matches. Try clearing a filter.</p>';
}
function setDateLimit(){
  const d = new Date(); d.setDate(d.getDate() + (delivery==='express'?2:delivery==='pickup'?1:5));
  const iso = new Date(d - d.getTimezoneOffset()*60000).toISOString().slice(0,10);
  const box = $('#date'); box.min = iso; if (!box.value || box.value < iso) box.value = iso;
}

/* ===== I. Router: the address after # decides the page ===== */
function render(){
  const hash = location.hash.slice(1) || 'home';
  let [page, id] = hash.startsWith('product-') ? ['product', hash.slice(8)] : [hash];
  if (CATS[page]) { if (filters.category!==page) filters.type=''; filters.category=page; page='shop'; }
  else if (page==='shop' && lastHash!==hash) { filters.category=''; filters.type=''; }
  $('#app').innerHTML = (pages[page] || pages.home)(id);
  $('#count').textContent = cart.reduce((s,i)=>s+i.qty, 0);
  showResults();
  if ($('#date')) setDateLimit();
  if (lastHash!==hash) scrollTo(0,0);
  lastHash = hash;
}
let lastHash = '';
const refresh = () => { save(); const y = scrollY; render(); scrollTo(0,y); };
const go = page => { if (location.hash === '#'+page) render(); else location.hash = page; };

/* ===== J. Events ===== */
document.addEventListener('click', e => {
  const el = e.target.closest('button, nav a'); if (!el) return;
  const d = el.dataset;
  if (el.closest('nav')) $('#nav').classList.remove('open');
  if (el.id==='burger') $('#nav').classList.toggle('open');
  if (d.add) { const item = cart.find(i=>i.id==d.add); item ? item.qty++ : cart.push({id:+d.add, qty:1}); refresh(); toast(byId(d.add).name+' added to cart'); }
  if (d.wish) { const id=+d.wish; wishlist = wishlist.includes(id) ? wishlist.filter(x=>x!==id) : [...wishlist,id]; refresh(); toast(wishlist.includes(id)?'Saved to wishlist':'Removed from wishlist'); }
  if (d.qty) { const item=cart.find(i=>i.id==d.qty); item.qty = Math.max(1, item.qty + +d.step); refresh(); }
  if (d.remove) { cart = cart.filter(i=>i.id!=d.remove); refresh(); }
  if (d.track) { orders[d.track].step++; refresh(); }
  if (d.color) {
    const p = byId(location.hash.split('-')[1]);
    $('#main').innerHTML = draw(p.art, d.color);
    document.querySelectorAll('.swatch').forEach(s=>s.setAttribute('aria-pressed', s===el));
  }
  if (d.view) $('#main').innerHTML = el.innerHTML;
  if (el.id==='logout') { user=null; refresh(); }
  if (el.id==='clear') { Object.assign(filters,{q:'',category:'',type:'',max:60000,material:'',color:'',brand:'',sort:'featured'}); $('#search').value=''; go('shop'); }
});

document.addEventListener('input', e => {
  if (e.target.id==='search') { filters.q = e.target.value; location.hash==='#shop' ? showResults() : go('shop'); }
  if (e.target.name==='max') { filters.max = +e.target.value; $('#maxLabel').textContent = money(filters.max); showResults(); }
});

document.addEventListener('change', e => {
  const {name, value, form, id} = e.target;
  if (form?.id==='filters' && name!=='max') {
    filters[name] = value;
    if (name==='category') { filters.type=''; go(value || 'shop'); if (!value) render(); }
    else if (name==='type') render();
    else showResults();
  }
  if (name==='delivery') { delivery=value; $('#totals').innerHTML = summary(); setDateLimit(); }
  if (id==='store') $('#storeInfo').textContent = STORES[value];
});

document.addEventListener('submit', e => {
  e.preventDefault();
  const form = e.target, data = Object.fromEntries(new FormData(form));
  if (form.id==='login' || form.id==='register') {
    user = {name: data.name || data.email.split('@')[0], email: data.email};
    save(); toast('Welcome, '+user.name); go(cart.length?'checkout':'account');
  }
  if (form.id==='coupon') { coupon = data.code.trim().toUpperCase(); refresh(); toast(coupon==='HOME10'?'Coupon applied: 10% off':'That code is not valid'); }
  if (form.id==='review') { (reviews[form.dataset.id] ||= []).unshift({name:data.name, stars:+data.stars, text:data.text}); refresh(); toast('Review posted'); }
  if (form.id==='profile') { user.name=data.name; refresh(); toast('Profile saved'); }
  if (form.id==='contact') { form.reset(); toast('Demo: message not actually sent'); }
  if (form.id==='order') {
    const {name,phone,street,city,pin} = data;
    addresses = [{name,phone,street,city,pin}];
    orders.unshift({id:'HM-'+Date.now().toString().slice(-6), items:cart, total:totals().total, pay:data.pay, date:data.date, step:0});
    cart = []; coupon=''; delivery='standard'; save(); toast('Order placed'); go('account');
  }
});

addEventListener('hashchange', render);
render();
</script>
</body>
</html>
