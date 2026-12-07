<!doctype html>
<html lang="es-EC">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Disein Electric | Generadores y energía solar en Ecuador</title>
<meta name="description" content="Generadores a gas, gasolina y diésel, paneles solares, inversores y baterías. Stock en Guayaquil y envíos a todo el Ecuador. Cotiza por WhatsApp.">
<meta property="og:title" content="Disein Electric | Generadores y energía solar en Ecuador">
<meta property="og:description" content="Energía de respaldo para tu casa, negocio o industria. Cotiza por WhatsApp.">
<meta property="og:type" content="website">
<meta name="theme-color" content="#10224A">

<!-- PASO CAMPAÑA: aquí pegaremos después el Meta Pixel y la etiqueta de Google (gtag). -->

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700&family=Barlow:wght@400;500;600&display=swap" rel="stylesheet">

<style>
:root{
  --navy:#10224A;
  --navy-deep:#0A1733;
  --amber:#F5A800;
  --amber-dark:#C98A00;
  --paper:#F4F5F7;
  --white:#FFFFFF;
  --ink:#14181F;
  --steel:#5B6575;
  --line:#D9DDE4;
  --ok:#1E7A4C;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:'Barlow',system-ui,sans-serif;color:var(--ink);background:var(--paper);line-height:1.5;font-size:17px}
h1,h2,h3{font-family:'Barlow Condensed',sans-serif;font-weight:700;line-height:1.05;letter-spacing:.005em}
a{color:inherit}
button{font:inherit;cursor:pointer}
:focus-visible{outline:3px solid var(--amber);outline-offset:3px}
.wrap{max-width:1120px;margin:0 auto;padding:0 20px}

/* Botones */
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:12px 20px;border-radius:6px;border:2px solid transparent;font-weight:600;text-decoration:none;font-size:16px;transition:background .15s,color .15s}
.btn-amber{background:var(--amber);color:var(--navy-deep)}
.btn-amber:hover{background:#FFBB2E}
.btn-navy{background:var(--navy);color:var(--white)}
.btn-navy:hover{background:var(--navy-deep)}
.btn-line{border-color:var(--navy);color:var(--navy);background:transparent}
.btn-line:hover{background:var(--navy);color:var(--white)}

/* Cabecera */
header{background:var(--navy-deep);color:var(--white)}
.bar{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:14px 0}
.brand{display:flex;align-items:center;gap:10px;text-decoration:none}
.brand svg{width:34px;height:34px;flex:none}
.brand b{font-family:'Barlow Condensed',sans-serif;font-size:26px;letter-spacing:.01em}
.brand b span{color:var(--amber)}
.brand small{display:block;font-size:12px;color:#AEB8CF;margin-top:-4px}

/* Hero */
.hero{position:relative;background:var(--navy);color:var(--white);overflow:hidden;padding:56px 0 150px}
.hero h1{font-size:clamp(40px,8vw,76px);max-width:14ch}
.hero p.lead{margin-top:18px;max-width:52ch;color:#D5DCEC;font-size:19px}
.wave{position:absolute;left:0;right:0;bottom:0;width:100%;height:120px;pointer-events:none}
.wave path{fill:none;stroke:var(--amber);stroke-width:3;stroke-dasharray:1;stroke-dashoffset:1;animation:draw 2.6s ease-out .2s forwards}
.wave path.ghost{stroke:#fff;opacity:.12;animation-delay:.5s}
@keyframes draw{to{stroke-dashoffset:0}}
.finder{position:relative;z-index:1;margin-top:34px}
.finder h2{font-size:22px;color:var(--amber);margin-bottom:12px}
.uses{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.use{background:rgba(255,255,255,.07);border:1.5px solid rgba(255,255,255,.28);color:var(--white);text-align:left;padding:14px 16px;border-radius:8px;transition:background .15s,border-color .15s}
.use:hover{background:rgba(255,255,255,.14)}
.use[aria-pressed="true"]{background:var(--amber);border-color:var(--amber);color:var(--navy-deep)}
.use strong{display:block;font-size:17px}
.use span{font-size:14px;opacity:.85}

/* Catálogo */
.catalog{padding:56px 0 24px}
.catalog h2{font-size:clamp(32px,5vw,46px)}
.tabs{display:flex;flex-wrap:wrap;gap:8px;margin-top:20px}
.tab{background:var(--white);border:1.5px solid var(--line);border-radius:999px;padding:8px 18px;font-weight:600;color:var(--steel)}
.tab:hover{border-color:var(--navy);color:var(--navy)}
.tab[aria-pressed="true"]{background:var(--navy);border-color:var(--navy);color:var(--white)}
.blurb{margin-top:16px;max-width:70ch;color:var(--steel);min-height:1.5em}
.count{margin-top:6px;font-size:14px;color:var(--steel)}
.clear{margin-left:8px;background:none;border:none;color:var(--navy);text-decoration:underline;font-size:14px}
.list{margin-top:18px;border-top:2px solid var(--navy)}
.row{display:grid;grid-template-columns:auto 1fr;gap:6px 18px;padding:20px 0;border-bottom:1px solid var(--line);align-items:start}
.kw{font-family:'Barlow Condensed',sans-serif;font-weight:700;color:var(--navy);line-height:.9;min-width:84px}
.kw em{font-style:normal;font-size:46px;display:block}
.kw small{font-size:18px;color:var(--amber-dark)}
.info h3{font-size:24px}
.brandline{color:var(--steel);font-size:15px}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}
.chip{background:var(--white);border:1px solid var(--line);border-radius:4px;padding:2px 8px;font-size:13.5px;color:var(--steel)}
.prices,.act{grid-column:1 / -1}
.price-main{font-family:'Barlow Condensed',sans-serif;font-size:32px;font-weight:700;color:var(--navy);line-height:1}
.price-main small{font-family:'Barlow',sans-serif;font-size:13.5px;font-weight:400;color:var(--steel);margin-left:6px}
.tier{font-size:14px;color:var(--steel);margin-top:2px}
.tier b{color:var(--ink);font-weight:600}
.stock{font-size:14px;font-weight:600;margin-bottom:8px}
.stock.in{color:var(--ok)}
.stock.out{color:var(--amber-dark)}
.act .btn{width:100%}
.empty{padding:36px 0;color:var(--steel)}
.fine{margin-top:18px;font-size:14px;color:var(--steel);max-width:70ch}

@media (min-width:860px){
  .uses{grid-template-columns:repeat(4,1fr)}
  .row{grid-template-columns:110px 1fr 250px 200px;gap:24px;align-items:center}
  .prices,.act{grid-column:auto}
  .kw em{font-size:54px}
}

/* Cómo comprar */
.how{padding:48px 0}
.how h2{font-size:clamp(30px,5vw,42px)}
.steps{margin-top:22px;display:grid;gap:22px;counter-reset:s;list-style:none}
.steps li{counter-increment:s;padding-left:50px;position:relative}
.steps li::before{content:counter(s);position:absolute;left:0;top:-2px;width:36px;height:36px;border-radius:50%;background:var(--navy);color:var(--amber);font-family:'Barlow Condensed',sans-serif;font-weight:700;font-size:22px;display:grid;place-items:center}
.steps b{display:block;font-size:18px}
.steps span{color:var(--steel)}
@media (min-width:860px){.steps{grid-template-columns:repeat(3,1fr)}}

/* Formulario */
.quote{background:var(--navy-deep);color:var(--white);padding:52px 0}
.quote h2{font-size:clamp(30px,5vw,42px)}
.quote p.sub{color:#C7D0E4;margin-top:8px;max-width:52ch}
form{margin-top:24px;display:grid;gap:14px;max-width:640px}
label{display:grid;gap:6px;font-weight:600;font-size:15px}
input,select,textarea{font:inherit;padding:12px;border-radius:6px;border:1.5px solid #3A4A73;background:#fff;color:var(--ink);width:100%}
.two{display:grid;gap:14px}
@media (min-width:600px){.two{grid-template-columns:1fr 1fr}}

/* Pie */
footer{background:#070F24;color:#AEB8CF;padding:32px 0;font-size:15px}
footer b{color:var(--white)}
footer a{color:var(--amber)}
.fgrid{display:grid;gap:16px}
@media (min-width:760px){.fgrid{grid-template-columns:repeat(3,1fr)}}

@media (prefers-reduced-motion:reduce){
  .wave path{animation:none;stroke-dashoffset:0}
  html{scroll-behavior:auto}
}
</style>
</head>
<body>

<header>
  <div class="wrap bar">
    <a class="brand" href="#" aria-label="Disein Electric, inicio">
      <svg viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="20" r="17" fill="none" stroke="#F5A800" stroke-width="3"/><path d="M22 7 12 22h7l-2 11 11-16h-7z" fill="#F5A800"/></svg>
      <div><b>Disein <span>Electric</span></b><small>Grupo BM</small></div>
    </a>
    <a class="btn btn-amber" href="#cotizar" data-wa-header>Cotizar</a>
  </div>
</header>

<main>
<section class="hero">
  <div class="wrap">
    <h1>Energía de respaldo para cuando falla la red</h1>
    <p class="lead">Generadores a gas, gasolina y diésel, más equipos solares. Stock en Guayaquil y envíos a todo el Ecuador.</p>

    <div class="finder">
      <h2>¿Qué necesitas respaldar?</h2>
      <div class="uses" id="uses"></div>
    </div>
  </div>
  <svg class="wave" id="wave" viewBox="0 0 1200 120" preserveAspectRatio="none" aria-hidden="true">
    <path class="ghost" id="wave2" pathLength="1"/>
    <path id="wave1" pathLength="1"/>
  </svg>
</section>

<section class="catalog" id="catalogo">
  <div class="wrap">
    <h2>Catálogo</h2>
    <div class="tabs" id="tabs" role="group" aria-label="Filtrar por tipo"></div>
    <p class="blurb" id="blurb"></p>
    <p class="count" aria-live="polite"><span id="count"></span><button class="clear" id="clear" hidden>Ver todos</button></p>
    <div class="list" id="list"></div>
    <p class="fine">Precios referenciales en dólares, sujetos a confirmación de stock. Los precios por cantidad aplican al comprar varias unidades del mismo modelo.</p>
  </div>
</section>

<section class="how">
  <div class="wrap">
    <h2>Cómo comprar</h2>
    <ol class="steps">
      <li><b>Elige tu equipo</b><span>Usa el catálogo o cuéntanos qué quieres respaldar.</span></li>
      <li><b>Confirmamos precio y stock</b><span>Te respondemos por WhatsApp con la cotización.</span></li>
      <li><b>Retira o recibe</b><span>Retiras en Guayaquil o te lo enviamos a nivel nacional.</span></li>
    </ol>
  </div>
</section>

<section class="quote" id="cotizar">
  <div class="wrap">
    <h2>Pide tu cotización</h2>
    <p class="sub">Llena estos datos y se abre WhatsApp con tu mensaje listo para enviar.</p>
    <form id="form">
      <div class="two">
        <label>Nombre<input name="nombre" required autocomplete="name"></label>
        <label>Ciudad<input name="ciudad" required autocomplete="address-level2"></label>
      </div>
      <div class="two">
        <label>¿Qué necesitas?
          <select name="tipo">
            <option>Generador a gas</option>
            <option>Generador a gasolina</option>
            <option>Generador diésel</option>
            <option>Equipos solares</option>
            <option>No sé, necesito asesoría</option>
          </select>
        </label>
        <label>Potencia aproximada (kW)<input name="kw" inputmode="decimal" placeholder="Ej: 24"></label>
      </div>
      <label>Mensaje (opcional)<textarea name="msg" rows="3" placeholder="Para qué lo usarás, cuántas unidades, fecha de entrega..."></textarea></label>
      <button class="btn btn-amber" type="submit">Enviar por WhatsApp</button>
    </form>
  </div>
</section>
</main>

<footer>
  <div class="wrap fgrid">
    <div><b>Disein Electric</b><br>Grupo BM</div>
    <div><b>Ventas</b><br>WhatsApp y tel: <a href="tel:+593939213646">093 921 3646</a><br>
      <a href="mailto:mlbaque@corpbm.com">mlbaque@corpbm.com</a><br>
      <a href="mailto:lbaque@corpbm.com">lbaque@corpbm.com</a></div>
    <div><b>Dirección</b><br>Los Vergeles Mz 169 Solar 2<br>Guayaquil, Ecuador<br>Envíos a nivel nacional</div>
  </div>
</footer>

<script>
/* ===========================================================
   1. CONFIGURACIÓN: cambia solo esto para tus datos
   =========================================================== */
const WHATSAPP = "593939213646";   // 593 + tu número sin el 0 inicial

/* ===========================================================
   2. DATOS: cada equipo es una línea. Para cambiar precios o
   agregar equipos, edita esta lista. No toques el resto.
   =========================================================== */
const TIER_LABELS = {
  gas:      ["1 unidad", "2 o más"],
  gasolina: ["1 equipo", "2 a 5", "6 o más"],
  diesel:   ["1 equipo", "2 a 5", "6 o más"],
  solar:    ["1 a 4", "5 o más"]
};

const CATS = {
  todos:    { name: "Todos", blurb: "Generadores y equipos solares disponibles en Guayaquil." },
  gas:      { name: "Gas", blurb: "Generadores Generac de respaldo residencial, hechos en EE. UU. Motor a gas refrigerado por aire, gas natural o GLP, Wi-Fi incluido. Garantía de 1 año o 1000 horas contra defectos de fabricación." },
  gasolina: { name: "Gasolina", blurb: "Generadores a gasolina marca BM, monofásicos, 120/240 V a 60 Hz." },
  diesel:   { name: "Diésel", blurb: "Generadores diésel cabinados, monofásicos y trifásicos, marcas JustPower BM y Genset." },
  solar:    { name: "Solar", blurb: "Paneles Trina Solar, inversores híbridos y off-grid, baterías y equipos todo en uno." }
};

const gas = (model, kw, stock, p1, p2) => ({ cat:"gas", brand:"Generac", model, kw, kwLabel:kw, unit:"kW", fase:"Monofásico", comb:"Gas natural o GLP", volt:"120/240 V", stock, tiers:[p1,p2] });
const gasol = (model, w, stock, p1, p2, p6) => ({ cat:"gasolina", brand:"BM", model, kw:w/1000, kwLabel:(w/1000).toString().replace(".",","), unit:"kW", fase:"Monofásico", comb:"Gasolina", volt:"120/240 V", stock, tiers:[p1,p2,p6] });
const dsl = (brand, model, kw, kva, fase, stock, p1, p2, p6) => ({ cat:"diesel", brand, model, kw, kwLabel:kw, unit:"kW", kva, fase, comb:"Diésel", stock, tiers:[p1,p2,p6].filter(x => x !== undefined) });
const sol = (brand, model, kw, kwLabel, unit, desc, p1, p5) => ({ cat:"solar", brand, model, kw, kwLabel, unit, desc, tiers:[p1,p5] });

const PRODUCTS = [
  // --- Gas Generac (precios: 1 unidad / 2 o más) ---
  gas("Guardian 14 kW", 14, 1, 7895.95, 6804.79),
  gas("Guardian 22 kW", 22, 1, 10323.48, 8896.85),
  gas("Guardian 24 kW", 24, 2, 10259.97, 8822.19),
  gas("Guardian 26 kW", 26, 2, 11199.40, 9629.98),

  // --- Gasolina BM (1 / 2 a 5 / 6 o más) ---
  gasol("EC-3800", 3800, 5, 514.00, 428.00, 332.73),
  gasol("EC-7000", 7000, 15, 820.00, 645.00, 514.47),

  // --- Diésel JustPower BM ---
  dsl("JustPower BM","JPG1555",15,15,"Monofásico",1,7028.00,4811.40,4048.63),
  dsl("JustPower BM","JPG2455",24,24,"Monofásico",1,7800.00,5374.35,4529.55),
  dsl("JustPower BM","JPG23255",32,32,"Monofásico",1,9000.00,6115.50,5144.67),
  dsl("JustPower BM","26 kW",26,32.5,"Trifásico",0,7800.00,5383.80,4529.55),
  dsl("JustPower BM","JPG35SS",35,43,"Trifásico",1,8800.00,6281.55,5284.47),
  dsl("JustPower BM","JPG48SS",48,60,"Trifásico",1,9500.00,7045.65,5927.55),
  dsl("JustPower BM","JPG60SS",60,75,"Trifásico",1,10950.00,7777.36,6542.68),

  // --- Diésel Genset ---
  dsl("Genset","K-S16",15,null,"Monofásico",1,7028.00,4811.40,3964.75),
  dsl("Genset","K-S26",24,null,"Monofásico",1,7800.00,5374.35,4406.52),
  dsl("Genset","K-S35",32,null,"Monofásico",1,9000.00,6115.50,4951.74),
  dsl("Genset","K-S20",18,null,"Trifásico",2,6800.00,4021.50), // sin precio "6 o más": en el PDF salía mayor que "2 a 5"
  dsl("Genset","K-S24",22,null,"Trifásico",2,7300.00,4837.05,4105.95),
  dsl("Genset","K-S28",26,null,"Trifásico",2,7800.00,5190.75,4406.52),
  dsl("Genset","K-S38",35,null,"Trifásico",1,8800.00,6019.65,5109.72),
  dsl("Genset","K-S53",48,null,"Trifásico",1,9500.00,6709.50,5695.48),
  dsl("Genset","K-S66",60,null,"Trifásico",1,10950.00,7333.20,6225.33),

  // --- Solar (1 a 4 / 5 o más) ---
  sol("Trina Solar","Panel solar 600 W",0.6,"600","W","Panel solar",160.00,130.00),
  sol("GSL Energy","Inversor híbrido 8 kW",8,"8","kW","Inversor híbrido",3000.00,2935.37),
  sol("GSL Energy","Inversor híbrido 10 kW",10,"10","kW","Inversor híbrido",3200.00,2985.67),
  sol("GSL Energy","Inversor híbrido 12 kW",12,"12","kW","Inversor híbrido",3400.00,3087.85),
  sol("GSL Energy","Batería 10 kWh",10,"10","kWh","Batería",3000.00,1938.06),
  sol("Growatt","Inversor off-grid SPF 10000",10,"10","kW","Inversor off-grid",2200.00,1579.75),
  sol("GSL","Todo en uno 8K10 US",8,"8","kW","Batería con inversor híbrido",4120.00,3533.41),
  sol("GSL","Todo en uno 8K20 US",8,"8","kW","Batería con inversor híbrido",7200.00,5556.04)
];

/* Botones de "¿Qué necesitas respaldar?" (rango de kW) */
const USES = [
  { label:"Casa o local pequeño", sub:"hasta 8 kW",  range:[0, 8] },
  { label:"Casa grande o consultorio", sub:"14 a 26 kW", range:[14, 26] },
  { label:"Taller, negocio o finca", sub:"24 a 35 kW", range:[24, 35] },
  { label:"Industria o edificio", sub:"48 kW o más", range:[48, 1000] }
];

/* ===========================================================
   3. FUNCIONES: lo que hace que la página "piense"
   =========================================================== */
const $ = id => document.getElementById(id);
const money = n => "$" + n.toLocaleString("de-DE", { minimumFractionDigits:2, maximumFractionDigits:2 });
const state = { cat:"todos", range:null };

function track(name, data){            // para la campaña: avisa a Meta y Google
  if (window.fbq) fbq("trackCustom", name, data || {});
  if (window.gtag) gtag("event", name, data || {});
}
function waLink(text){ return "https://wa.me/" + WHATSAPP + "?text=" + encodeURIComponent(text); }

function rowHTML(p, i){
  const labels = TIER_LABELS[p.cat];
  const chips = [p.fase, p.comb, p.volt, p.kva ? p.kva + " kVA" : null, p.desc].filter(Boolean)
    .map(c => `<span class="chip">${c}</span>`).join("");
  const tiers = p.tiers.slice(1).map((pr, k) => `<div class="tier">${labels[k+1]}: <b>${money(pr)}</b></div>`).join("");
  const stock = p.stock === undefined ? "" :
    p.stock > 0 ? `<div class="stock in">En stock: ${p.stock}</div>` : `<div class="stock out">Bajo pedido</div>`;
  const msg = `Hola Disein Electric, quiero cotizar: ${p.brand} ${p.model}.`;
  return `
  <article class="row">
    <div class="kw"><em>${p.kwLabel}</em><small>${p.unit}</small></div>
    <div class="info">
      <h3>${p.model}</h3>
      <div class="brandline">${p.brand}</div>
      <div class="chips">${chips}</div>
    </div>
    <div class="prices">
      <div class="price-main">${money(p.tiers[0])}<small>${labels[0]}</small></div>
      ${tiers}
    </div>
    <div class="act">
      ${stock}
      <a class="btn btn-navy" href="${waLink(msg)}" target="_blank" rel="noopener" data-item="${p.brand} ${p.model}">Cotizar por WhatsApp</a>
    </div>
  </article>`;
}

function render(){
  const list = PRODUCTS.filter(p => {
    if (state.cat !== "todos" && p.cat !== state.cat) return false;
    if (state.range) return p.cat !== "solar" && p.kw >= state.range[0] && p.kw <= state.range[1];
    return true;
  }).sort((a,b) => a.kw - b.kw);

  $("list").innerHTML = list.length ? list.map(rowHTML).join("") :
    `<p class="empty">No tenemos equipos en este rango. Escríbenos y lo conseguimos.</p>`;
  $("count").textContent = list.length + (list.length === 1 ? " equipo" : " equipos");
  $("blurb").textContent = CATS[state.cat].blurb;
  $("clear").hidden = !state.range;

  document.querySelectorAll(".tab").forEach(b => b.setAttribute("aria-pressed", b.dataset.cat === state.cat && "true" || "false"));
  document.querySelectorAll(".use").forEach(b => b.setAttribute("aria-pressed", state.range && b.dataset.i == USES.findIndex(u => u.range === state.range) ? "true" : "false"));
}

/* Armar los botones a partir de los datos */
$("tabs").innerHTML = Object.entries(CATS).map(([k,v]) => `<button class="tab" data-cat="${k}" aria-pressed="false">${v.name}</button>`).join("");
$("uses").innerHTML = USES.map((u,i) => `<button class="use" data-i="${i}" aria-pressed="false"><strong>${u.label}</strong><span>${u.sub}</span></button>`).join("");

$("tabs").addEventListener("click", e => {
  const b = e.target.closest(".tab"); if (!b) return;
  state.cat = b.dataset.cat; state.range = null; render();
});
$("uses").addEventListener("click", e => {
  const b = e.target.closest(".use"); if (!b) return;
  state.cat = "todos"; state.range = USES[b.dataset.i].range; render();
  $("catalogo").scrollIntoView({ behavior:"smooth" });
  track("filtro_uso", { uso: USES[b.dataset.i].label });
});
$("clear").addEventListener("click", () => { state.range = null; render(); });

/* Clic en WhatsApp: avisar a la campaña */
document.addEventListener("click", e => {
  const a = e.target.closest("a[data-item]");
  if (a) track("whatsapp_click", { item: a.dataset.item });
});

/* Formulario: arma el mensaje y abre WhatsApp */
$("form").addEventListener("submit", e => {
  e.preventDefault();
  const f = new FormData(e.target);
  const partes = [
    `Hola Disein Electric, soy ${f.get("nombre")} de ${f.get("ciudad")}.`,
    `Quiero cotizar: ${f.get("tipo")}${f.get("kw") ? " de unos " + f.get("kw") + " kW" : ""}.`,
    f.get("msg") ? f.get("msg") : ""
  ].filter(Boolean).join(" ");
  track("formulario_cotizacion", { tipo: f.get("tipo") });
  window.open(waLink(partes), "_blank", "noopener");
});

/* Onda de 60 Hz del hero: se calcula con seno y se dibuja una sola vez */
(function wave(){
  const W = 1200, mid = 62;
  const make = (amp, cycles, phase) => {
    let d = "";
    for (let x = 0; x <= W; x += 8){
      const y = mid + amp * Math.sin((x / W) * cycles * 2 * Math.PI + phase);
      d += (x ? "L" : "M") + x + " " + y.toFixed(1);
    }
    return d;
  };
  $("wave1").setAttribute("d", make(38, 4, 0));
  $("wave2").setAttribute("d", make(38, 4, 1.2));
})();

render();
</script>
</body>
</html>
