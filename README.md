<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>La Despensa — Plan de comidas y compras</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{
  --paper:#F6F0E6;
  --paper-deep:#EDE3D2;
  --ink:#2B2420;
  --ink-soft:#6B5F52;
  --terracotta:#C0613F;
  --terracotta-deep:#9C4A2E;
  --sage:#6F7D5C;
  --sage-deep:#566145;
  --mustard:#D6A23A;
  --line:#D8CBB6;
  --card:#FCF9F3;
  --danger:#B0473A;
  --ok:#5C7A4E;
  --radius:14px;
  --shadow: 0 1px 2px rgba(43,36,32,0.06), 0 8px 24px -12px rgba(43,36,32,0.18);
}

*{box-sizing:border-box;}
html,body{margin:0;padding:0;}
body{
  background:
    radial-gradient(900px 500px at 100% -10%, rgba(192,97,63,0.10), transparent 60%),
    radial-gradient(700px 400px at -10% 110%, rgba(111,125,92,0.10), transparent 60%),
    var(--paper);
  color:var(--ink);
  font-family:'Space Grotesk', sans-serif;
  -webkit-font-smoothing:antialiased;
  min-height:100vh;
}

.bg-texture{
  position:fixed; inset:0; pointer-events:none; z-index:0; opacity:0.5;
  background-image:
    repeating-linear-gradient(0deg, rgba(43,36,32,0.015) 0px, rgba(43,36,32,0.015) 1px, transparent 1px, transparent 26px);
}

h1,h2,h3,.serif{ font-family:'Fraunces', serif; }

.wrap{ max-width:1180px; margin:0 auto; padding:28px 20px 100px; position:relative; z-index:1; }

/* ---------- HEADER ---------- */
header.top{
  display:flex; align-items:flex-end; justify-content:space-between; gap:20px;
  margin-bottom:28px; flex-wrap:wrap;
}
.brand{ display:flex; align-items:center; gap:14px; }
.brand .mark{
  width:46px; height:46px; border-radius:10px;
  background: linear-gradient(155deg, var(--terracotta), var(--terracotta-deep));
  display:flex; align-items:center; justify-content:center;
  box-shadow: var(--shadow);
  flex-shrink:0;
}
.brand .mark svg{ width:24px; height:24px; }
.brand h1{ font-size:26px; font-weight:600; margin:0; letter-spacing:-0.01em; color:var(--ink); line-height:1.1;}
.brand .tagline{ font-size:13px; color:var(--ink-soft); margin-top:2px; font-family:'JetBrains Mono', monospace; letter-spacing:0.01em;}

nav.tabs{
  display:flex; gap:4px; background:var(--paper-deep); padding:4px; border-radius:12px;
  border:1px solid var(--line);
}
nav.tabs button{
  border:none; background:transparent; padding:9px 16px; border-radius:9px;
  font-family:'Space Grotesk',sans-serif; font-weight:600; font-size:13.5px;
  color:var(--ink-soft); cursor:pointer; transition:all .15s ease; white-space:nowrap;
}
nav.tabs button.active{ background:var(--card); color:var(--terracotta-deep); box-shadow:var(--shadow); }
nav.tabs button:hover:not(.active){ color:var(--ink); }

/* ---------- LAYOUT ---------- */
.view{ display:none; animation: fadeIn .25s ease; }
.view.active{ display:block; }
@keyframes fadeIn{ from{opacity:0; transform:translateY(4px);} to{opacity:1; transform:translateY(0);} }

.section-head{ display:flex; align-items:baseline; justify-content:space-between; gap:12px; margin-bottom:16px; flex-wrap:wrap;}
.section-head h2{ font-size:21px; font-weight:600; margin:0; }
.section-head .hint{ font-size:13px; color:var(--ink-soft); }

.card{
  background:var(--card); border:1px solid var(--line); border-radius:var(--radius);
  box-shadow:var(--shadow);
}

/* buttons */
.btn{
  font-family:'Space Grotesk',sans-serif; font-weight:600; font-size:13.5px;
  border-radius:10px; padding:9px 16px; cursor:pointer; border:1px solid transparent;
  display:inline-flex; align-items:center; gap:7px; transition:all .15s ease;
}
.btn-primary{ background:var(--terracotta); color:#fff; }
.btn-primary:hover{ background:var(--terracotta-deep); }
.btn-ghost{ background:transparent; border-color:var(--line); color:var(--ink); }
.btn-ghost:hover{ border-color:var(--ink-soft); background:var(--paper-deep); }
.btn-sage{ background:var(--sage); color:#fff; }
.btn-sage:hover{ background:var(--sage-deep); }
.btn-danger{ background:transparent; color:var(--danger); border-color:rgba(176,71,58,0.3); }
.btn-danger:hover{ background:rgba(176,71,58,0.08); }
.btn-sm{ padding:6px 11px; font-size:12.5px; border-radius:8px; }
.btn-icon{ padding:7px; border-radius:8px; line-height:0; }
.btn:disabled{ opacity:0.4; cursor:not-allowed; }

input[type=text], input[type=number], select, textarea{
  font-family:'Space Grotesk', sans-serif; font-size:13.5px;
  background:var(--paper); border:1px solid var(--line); border-radius:8px;
  padding:8px 10px; color:var(--ink); width:100%;
}
input:focus, select:focus, textarea:focus{ outline:2px solid var(--terracotta); outline-offset:1px; border-color:transparent; }
label{ font-size:11.5px; text-transform:uppercase; letter-spacing:0.04em; color:var(--ink-soft); font-weight:600; display:block; margin-bottom:4px;}

/* ============ DASHBOARD / MENU SEMANAL ============ */
.week-grid{
  display:grid; grid-template-columns:repeat(7,1fr); gap:10px; margin-bottom:20px;
}
@media (max-width:980px){ .week-grid{ grid-template-columns:repeat(auto-fit,minmax(140px,1fr)); } }

.day-card{
  background:var(--card); border:1px solid var(--line); border-radius:var(--radius);
  padding:12px; display:flex; flex-direction:column; gap:8px; box-shadow:var(--shadow);
  min-height:230px;
}
.day-card .day-name{
  font-family:'Fraunces',serif; font-weight:600; font-size:15px; color:var(--terracotta-deep);
  display:flex; justify-content:space-between; align-items:baseline;
}
.day-card .day-total{ font-family:'JetBrains Mono',monospace; font-size:11px; color:var(--ink-soft); }
.meal-slot{ display:flex; flex-direction:column; gap:3px; }
.meal-slot .meal-label{ font-size:10px; text-transform:uppercase; letter-spacing:0.05em; color:var(--ink-soft); font-weight:600;}
.meal-slot select{ padding:6px 7px; font-size:12.5px; }
.meal-slot .meal-cost{ font-size:10.5px; color:var(--sage-deep); font-family:'JetBrains Mono',monospace; padding-left:1px;}

/* ============ RECIPE CARDS ============ */
.recipe-grid{
  display:grid; grid-template-columns:repeat(auto-fill,minmax(250px,1fr)); gap:14px;
}
.recipe-card{
  background:var(--card); border:1px solid var(--line); border-radius:var(--radius);
  padding:16px; box-shadow:var(--shadow); display:flex; flex-direction:column; gap:10px;
  position:relative; overflow:hidden;
}
.recipe-card::before{
  content:""; position:absolute; left:0; top:0; bottom:0; width:4px;
  background:var(--meal-color, var(--mustard));
}
.recipe-card .rc-head{ display:flex; justify-content:space-between; align-items:flex-start; gap:8px; padding-left:6px;}
.recipe-card h3{ font-size:17px; margin:0; font-weight:600; }
.recipe-card .rc-meal{
  font-size:10px; text-transform:uppercase; letter-spacing:0.04em; font-weight:700;
  color:var(--meal-color, var(--mustard)); font-family:'JetBrains Mono',monospace;
}
.recipe-card .rc-price{
  font-family:'JetBrains Mono',monospace; font-weight:600; font-size:18px; color:var(--ink);
  padding-left:6px;
}
.recipe-card .rc-price small{ font-size:11px; color:var(--ink-soft); font-weight:400; }
.recipe-card ul.ing-list{ list-style:none; margin:0; padding:0 0 0 6px; display:flex; flex-direction:column; gap:4px;}
.recipe-card ul.ing-list li{
  font-size:12.5px; display:flex; justify-content:space-between; color:var(--ink-soft);
  border-bottom:1px dashed var(--line); padding-bottom:4px;
}
.recipe-card ul.ing-list li:last-child{ border-bottom:none; }
.recipe-card ul.ing-list li span.amt{ font-family:'JetBrains Mono',monospace; color:var(--ink); }
.recipe-card .rc-actions{ display:flex; gap:6px; padding-left:6px; margin-top:auto; padding-top:4px;}
.recipe-card.add-new{
  align-items:center; justify-content:center; text-align:center; cursor:pointer;
  border-style:dashed; color:var(--ink-soft); min-height:160px;
}
.recipe-card.add-new:hover{ border-color:var(--terracotta); color:var(--terracotta-deep); background:var(--paper-deep); }

.meal-chip{ display:inline-block; padding:1px 8px; border-radius:20px; font-size:10px; font-weight:700; text-transform:uppercase; letter-spacing:0.03em;}
.meal-Desayuno{ --c:var(--mustard); }
.meal-Comida{ --c:var(--terracotta); }
.meal-Cena{ --c:var(--sage); }
.meal-Libre{ --c:var(--ink-soft); }

/* ============ TABLE (productos) ============ */
table.products{
  width:100%; border-collapse:collapse; font-size:13px;
}
table.products thead th{
  text-align:left; font-size:10.5px; text-transform:uppercase; letter-spacing:0.04em;
  color:var(--ink-soft); padding:8px 10px; border-bottom:2px solid var(--line); font-weight:700;
}
table.products tbody td{ padding:7px 10px; border-bottom:1px solid var(--line); vertical-align:middle;}
table.products tbody tr:hover{ background:var(--paper-deep); }
table.products input{ padding:5px 7px; font-size:12.5px; }
.best-price{ font-weight:700; color:var(--sage-deep); }
.unit-price{ font-family:'JetBrains Mono',monospace; font-size:11.5px; color:var(--ink-soft); }
.provider-cell{ display:flex; flex-direction:column; gap:3px; }
.provider-cell .ph{ font-size:9.5px; color:var(--ink-soft); }

.stock-cell{ display:flex; flex-direction:column; gap:5px; min-width:150px; }
.stock-cell .stock-current{ font-family:'JetBrains Mono',monospace; font-size:12.5px; color:var(--ink); font-weight:600;}
.stock-add{ display:flex; gap:5px; }
.stock-add input{ width:80px; padding:5px 7px; font-size:12px; }
.stock-add input::placeholder{ color:var(--ink-soft); opacity:0.6; }

/* ============ SHOPPING LIST ============ */
.shop-summary{
  display:grid; grid-template-columns:repeat(auto-fit,minmax(160px,1fr)); gap:12px; margin-bottom:20px;
}
.stat-card{
  background:var(--card); border:1px solid var(--line); border-radius:var(--radius);
  padding:16px; box-shadow:var(--shadow);
}
.stat-card .stat-label{ font-size:11px; text-transform:uppercase; letter-spacing:0.04em; color:var(--ink-soft); font-weight:600; margin-bottom:6px;}
.stat-card .stat-value{ font-family:'Fraunces',serif; font-size:28px; font-weight:600; color:var(--terracotta-deep); }
.stat-card .stat-sub{ font-size:12px; color:var(--ink-soft); margin-top:2px; }

.shop-list{ display:flex; flex-direction:column; gap:8px; }
.shop-item{
  background:var(--card); border:1px solid var(--line); border-radius:10px;
  padding:12px 14px; display:flex; align-items:center; gap:12px; box-shadow:var(--shadow);
}
.shop-item.checked{ opacity:0.45; }
.shop-item.checked .si-name{ text-decoration:line-through; }
.shop-item input[type=checkbox]{ width:19px; height:19px; accent-color:var(--sage); cursor:pointer; flex-shrink:0;}
.shop-item .si-name{ font-weight:600; flex:1; min-width:120px; }
.shop-item .si-qty{ font-family:'JetBrains Mono',monospace; font-size:12.5px; color:var(--ink-soft); white-space:nowrap;}
.shop-item .si-provider{
  font-size:10.5px; text-transform:uppercase; letter-spacing:0.03em; font-weight:700;
  padding:3px 9px; border-radius:20px; background:var(--paper-deep); color:var(--ink-soft); white-space:nowrap;
}
.shop-item .si-cost{ font-family:'JetBrains Mono',monospace; font-weight:600; min-width:60px; text-align:right;}

.empty-state{
  text-align:center; padding:50px 20px; color:var(--ink-soft);
}
.empty-state .es-icon{ font-size:32px; margin-bottom:10px; }
.empty-state .serif{ font-size:18px; color:var(--ink); margin-bottom:4px; }

/* ============ MODAL ============ */
.modal-overlay{
  position:fixed; inset:0; background:rgba(43,36,32,0.45); backdrop-filter:blur(2px);
  display:none; align-items:center; justify-content:center; z-index:100; padding:20px;
}
.modal-overlay.open{ display:flex; }
.modal{
  background:var(--paper); border-radius:18px; max-width:560px; width:100%;
  max-height:88vh; overflow-y:auto; box-shadow:0 30px 60px -15px rgba(0,0,0,0.35);
  border:1px solid var(--line);
}
.modal-head{
  display:flex; justify-content:space-between; align-items:center;
  padding:18px 22px; border-bottom:1px solid var(--line); position:sticky; top:0; background:var(--paper); z-index:2;
}
.modal-head h3{ margin:0; font-size:19px; }
.modal-body{ padding:20px 22px; display:flex; flex-direction:column; gap:14px; }
.modal-foot{ padding:16px 22px; border-top:1px solid var(--line); display:flex; justify-content:flex-end; gap:8px; }
.close-x{ background:none; border:none; font-size:20px; cursor:pointer; color:var(--ink-soft); line-height:1; padding:4px;}
.close-x:hover{ color:var(--ink); }

.field-row{ display:grid; grid-template-columns:1fr 1fr; gap:10px; }
.ing-row{ display:grid; grid-template-columns:1fr 90px 70px auto; gap:8px; align-items:end; }
.ing-row-head{ display:grid; grid-template-columns:1fr 90px 70px auto; gap:8px; margin-bottom:-6px;}

/* toast */
#toast{
  position:fixed; bottom:24px; left:50%; transform:translateX(-50%) translateY(20px);
  background:var(--ink); color:var(--paper); padding:11px 20px; border-radius:30px;
  font-size:13.5px; font-weight:600; box-shadow:0 10px 30px rgba(0,0,0,0.25);
  opacity:0; pointer-events:none; transition:all .25s ease; z-index:200; display:flex; align-items:center; gap:8px;
}
#toast.show{ opacity:1; transform:translateX(-50%) translateY(0); }

.divider-label{
  display:flex; align-items:center; gap:10px; color:var(--ink-soft); font-size:11px;
  text-transform:uppercase; letter-spacing:0.05em; font-weight:700; margin:4px 0;
}
.divider-label::after{ content:""; flex:1; height:1px; background:var(--line); }

::-webkit-scrollbar{ width:10px; height:10px; }
::-webkit-scrollbar-thumb{ background:var(--line); border-radius:10px; }

footer.app-foot{ text-align:center; padding:30px 0 10px; color:var(--ink-soft); font-size:12px; font-family:'JetBrains Mono',monospace;}
</style>
</head>
<body>
<div class="bg-texture"></div>
<div class="wrap">

  <header class="top">
    <div class="brand">
      <div class="mark">
        <svg viewBox="0 0 24 24" fill="none"><path d="M4 8h13a3 3 0 0 1 0 6h-1" stroke="#fff" stroke-width="1.8" stroke-linecap="round"/><path d="M4 8v8a3 3 0 0 0 3 3h6a3 3 0 0 0 3-3v-2" stroke="#fff" stroke-width="1.8" stroke-linecap="round"/><path d="M7 5v2M10 5v2M13 5v2" stroke="#fff" stroke-width="1.8" stroke-linecap="round"/></svg>
      </div>
      <div>
        <h1>La Despensa</h1>
        <div class="tagline">menú semanal · precios · lista de compras</div>
      </div>
    </div>
    <nav class="tabs">
      <button data-view="menu" class="active">Menú semanal</button>
      <button data-view="recetas">Recetas</button>
      <button data-view="productos">Productos</button>
      <button data-view="compras">Lista de compras</button>
    </nav>
  </header>

  <!-- ============ VIEW: MENU SEMANAL ============ -->
  <section class="view active" id="view-menu">
    <div class="section-head">
      <h2>Tu semana</h2>
      <div class="hint" id="weekCostHint">Costo total de la semana: <strong id="weekTotal">$0</strong></div>
    </div>
    <div class="week-grid" id="weekGrid"></div>
  </section>

  <!-- ============ VIEW: RECETAS ============ -->
  <section class="view" id="view-recetas">
    <div class="section-head">
      <h2>Recetario</h2>
      <div class="hint">El costo se calcula con el precio más barato disponible de cada ingrediente</div>
    </div>
    <div class="recipe-grid" id="recipeGrid"></div>
  </section>

  <!-- ============ VIEW: PRODUCTOS ============ -->
  <section class="view" id="view-productos">
    <div class="section-head">
      <h2>Productos y proveedores</h2>
      <button class="btn btn-primary" id="addProductBtn">+ Producto</button>
    </div>
    <div class="card" style="overflow-x:auto; padding:6px;">
      <table class="products">
        <thead>
          <tr>
            <th style="min-width:140px;">Producto</th>
            <th style="min-width:130px;">Walmart</th>
            <th style="min-width:130px;">Solecito</th>
            <th style="min-width:130px;">Abarrey</th>
            <th>Más barato</th>
            <th>En stock</th>
            <th></th>
          </tr>
        </thead>
        <tbody id="productsBody"></tbody>
      </table>
    </div>
  </section>

  <!-- ============ VIEW: LISTA DE COMPRAS ============ -->
  <section class="view" id="view-compras">
    <div class="section-head">
      <h2>Lista de compras</h2>
      <div class="hint">Según tu menú semanal, restando lo que ya tienes en stock. Marca ✓ cuando lo compres y se suma a tu despensa.</div>
    </div>
    <div class="shop-summary" id="shopSummary"></div>
    <div class="shop-list" id="shopList"></div>
  </section>

  <footer class="app-foot">Pasaporte del Café × La Despensa — Hermosillo</footer>
</div>

<!-- ============ MODAL: PRODUCTO ============ -->
<div class="modal-overlay" id="productModal">
  <div class="modal">
    <div class="modal-head">
      <h3 id="productModalTitle">Nuevo producto</h3>
      <button class="close-x" data-close="productModal">✕</button>
    </div>
    <div class="modal-body">
      <div>
        <label>Nombre del producto</label>
        <input type="text" id="pf-name" placeholder="Ej. Yogurt griego">
      </div>
      <div class="divider-label">Walmart</div>
      <div class="field-row">
        <div><label>Precio ($)</label><input type="number" step="0.01" id="pf-w-price" placeholder="95"></div>
        <div><label>Contenido (g / ml)</label><input type="number" step="0.01" id="pf-w-qty" placeholder="1000"></div>
      </div>
      <div class="divider-label">Solecito</div>
      <div class="field-row">
        <div><label>Precio ($)</label><input type="number" step="0.01" id="pf-s-price" placeholder="77.9"></div>
        <div><label>Contenido (g / ml)</label><input type="number" step="0.01" id="pf-s-qty" placeholder="750"></div>
      </div>
      <div class="divider-label">Abarrey</div>
      <div class="field-row">
        <div><label>Precio ($)</label><input type="number" step="0.01" id="pf-a-price" placeholder="69"></div>
        <div><label>Contenido (g / ml)</label><input type="number" step="0.01" id="pf-a-qty" placeholder="750"></div>
      </div>
      <div class="divider-label">Despensa</div>
      <div class="field-row" style="align-items:end;">
        <div>
          <label>Stock actual</label>
          <div id="pf-stock-display" style="padding:8px 10px; font-family:'JetBrains Mono',monospace; font-weight:600;">0 g/ml</div>
        </div>
        <div>
          <label>Agregar cantidad (g / ml)</label>
          <input type="number" step="0.01" id="pf-stock-add" placeholder="Ej. 500">
        </div>
      </div>
      <div class="hint" style="font-size:11.5px;">Escribe lo que acabas de comprar y se suma al stock actual al guardar.</div>
    </div>
    <div class="modal-foot">
      <button class="btn btn-danger" id="deleteProductBtn" style="margin-right:auto;">Eliminar</button>
      <button class="btn btn-ghost" data-close="productModal">Cancelar</button>
      <button class="btn btn-primary" id="saveProductBtn">Guardar</button>
    </div>
  </div>
</div>

<!-- ============ MODAL: RECETA ============ -->
<div class="modal-overlay" id="recipeModal">
  <div class="modal">
    <div class="modal-head">
      <h3 id="recipeModalTitle">Nueva receta</h3>
      <button class="close-x" data-close="recipeModal">✕</button>
    </div>
    <div class="modal-body">
      <div class="field-row">
        <div>
          <label>Nombre de la receta</label>
          <input type="text" id="rf-name" placeholder="Ej. Tacos de pescado">
        </div>
        <div>
          <label>Tipo de comida</label>
          <select id="rf-meal">
            <option value="Desayuno">Desayuno</option>
            <option value="Comida">Comida</option>
            <option value="Cena">Cena</option>
            <option value="Libre">Libre</option>
          </select>
        </div>
      </div>

      <div class="divider-label">Ingredientes</div>
      <div class="ing-row-head">
        <label>Producto</label><label>Cantidad</label><label>Unidad</label><span></span>
      </div>
      <div id="ingredientsList" style="display:flex; flex-direction:column; gap:8px;"></div>
      <button class="btn btn-ghost btn-sm" id="addIngredientBtn" style="align-self:flex-start;">+ Ingrediente</button>
    </div>
    <div class="modal-foot">
      <button class="btn btn-danger" id="deleteRecipeBtn" style="margin-right:auto;">Eliminar</button>
      <button class="btn btn-ghost" data-close="recipeModal">Cancelar</button>
      <button class="btn btn-primary" id="saveRecipeBtn">Guardar receta</button>
    </div>
  </div>
</div>

<div id="toast"></div>

<script>
/* =========================================================================
   DATOS INICIALES — migrados de Calculo_de_Dieta.xlsx (hoja "Plan")
   Precios y contenidos tal como estaban en el Excel original.
   ========================================================================= */
const SEED = {
  products: [
    { id:"yogurt", name:"Yogurt griego", stock:1000,
      providers:{ walmart:{price:95, qty:1000}, solecito:{price:77.9, qty:750}, abarrey:{price:69, qty:750} } },
    { id:"fresas", name:"Fresas", stock:500,
      providers:{ walmart:{price:69, qty:454}, solecito:null, abarrey:{price:74, qty:454} } },
    { id:"durazno", name:"Durazno", stock:0,
      providers:{ walmart:{price:94, qty:1000}, solecito:{price:157, qty:1000}, abarrey:null } },
    { id:"almendra", name:"Almendra", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"leche", name:"Leche Desl Light", stock:0,
      providers:{ walmart:null, solecito:{price:34.9, qty:1000}, abarrey:{price:32, qty:1000} } },
    { id:"stevia", name:"Stevia", stock:1, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"pollo", name:"Pollo", stock:310,
      providers:{ walmart:null, solecito:{price:169, qty:1000}, abarrey:null } },
    { id:"carne", name:"Carne", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"cebolla", name:"Cebolla", stock:0,
      providers:{ walmart:null, solecito:{price:17.9, qty:1000}, abarrey:null } },
    { id:"pimiento", name:"Pimiento", stock:150,
      providers:{ walmart:null, solecito:{price:109, qty:1000}, abarrey:{price:119, qty:1000} } },
    { id:"tomate", name:"Tomate", stock:268,
      providers:{ walmart:null, solecito:{price:44.9, qty:1000}, abarrey:{price:45.9, qty:1000} } },
    { id:"queso", name:"Queso fresco", stock:40,
      providers:{ walmart:null, solecito:{price:109, qty:1000}, abarrey:{price:28, qty:235} } },
    { id:"carne_desh", name:"Carne deshebrada", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"lechuga", name:"Lechuga", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"multivit", name:"Multivitamínico", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"omega3", name:"Omega 3", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"tostada", name:"Tostada Sanísimo", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"pan", name:"Pan", stock:20, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"machaca", name:"Machaca", stock:0,
      providers:{ walmart:null, solecito:{price:101.9, qty:120}, abarrey:{price:31, qty:50} } },
    { id:"aceite_spray", name:"Aceite en aerosol", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"conserva_fresa", name:"Conserva de fresa", stock:0,
      providers:{ walmart:{price:235, qty:45}, solecito:null, abarrey:{price:109, qty:383} } },
    { id:"chocolate", name:"Chocolate Turín", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"uva", name:"Uva", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"pina", name:"Piña", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"rice_cake", name:"Rice cake", stock:0, providers:{ walmart:{price:29, qty:16}, solecito:null, abarrey:null } },
    { id:"frijol", name:"Frijol", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"tortillas", name:"Tortillas", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
    { id:"huevo", name:"Huevo", stock:0, providers:{ walmart:null, solecito:null, abarrey:null } },
  ],
  recipes: [
    { id:"smoothie", name:"Smoothie", meal:"Desayuno",
      ingredients:[ {pid:"yogurt", qty:200}, {pid:"fresas", qty:100}, {pid:"durazno", qty:100}, {pid:"leche", qty:350}, {pid:"stevia", qty:1} ] },
    { id:"fajitas", name:"Fajitas", meal:"Comida",
      ingredients:[ {pid:"pollo", qty:200}, {pid:"cebolla", qty:75}, {pid:"pimiento", qty:75}, {pid:"tortillas", qty:3} ] },
    { id:"bistec", name:"Bistec", meal:"Comida",
      ingredients:[ {pid:"carne", qty:200}, {pid:"cebolla", qty:75}, {pid:"pimiento", qty:75}, {pid:"frijol", qty:100}, {pid:"queso", qty:30} ] },
    { id:"chilaquiles", name:"Chilaquiles", meal:"Comida",
      ingredients:[ {pid:"pollo", qty:110}, {pid:"cebolla", qty:75}, {pid:"pimiento", qty:75}, {pid:"queso", qty:40}, {pid:"tortillas", qty:4} ] },
    { id:"salpicon", name:"Salpicón", meal:"Comida",
      ingredients:[ {pid:"carne_desh", qty:200}, {pid:"tostada", qty:3}, {pid:"lechuga", qty:75}, {pid:"tomate", qty:75} ] },
    { id:"huevo_machaca", name:"Huevo con Machaca", meal:"Cena",
      ingredients:[ {pid:"huevo", qty:2}, {pid:"machaca", qty:25}, {pid:"pan", qty:1}, {pid:"cebolla", qty:75}, {pid:"tomate", qty:75} ] },
    { id:"mollete", name:"Mollete", meal:"Cena",
      ingredients:[ {pid:"pan", qty:2}, {pid:"frijol", qty:100}, {pid:"queso", qty:100}, {pid:"tomate", qty:75}, {pid:"cebolla", qty:75} ] },
    { id:"libre", name:"Libre", meal:"Libre", ingredients:[] },
  ],
  // menu[day][slot] = recipeId  -- slots: desayuno, comida, cena
  menu: {
    lunes:    { desayuno:"smoothie", comida:"chilaquiles", cena:"huevo_machaca" },
    martes:   { desayuno:"smoothie", comida:"bistec",      cena:"mollete" },
    miercoles:{ desayuno:"smoothie", comida:"fajitas",     cena:"huevo_machaca" },
    jueves:   { desayuno:"smoothie", comida:"salpicon",    cena:"mollete" },
    viernes:  { desayuno:"smoothie", comida:"bistec",      cena:"huevo_machaca" },
    sabado:   { desayuno:"huevo_machaca", comida:"libre",  cena:"huevo_machaca" },
    domingo:  { desayuno:"mollete", comida:"salpicon",     cena:"huevo_machaca" },
  }
};
const DAYS = [
  {key:"lunes", label:"Lunes"}, {key:"martes", label:"Martes"}, {key:"miercoles", label:"Miércoles"},
  {key:"jueves", label:"Jueves"}, {key:"viernes", label:"Viernes"}, {key:"sabado", label:"Sábado"}, {key:"domingo", label:"Domingo"}
];
const SLOTS = [ {key:"desayuno", label:"Desayuno"}, {key:"comida", label:"Comida"}, {key:"cena", label:"Cena"} ];
const PROVIDERS = [ {key:"walmart", label:"Walmart"}, {key:"solecito", label:"Solecito"}, {key:"abarrey", label:"Abarrey"} ];
const STORAGE_KEY = "ladespensa_state_v1";

/* ---------------- STATE ---------------- */
let state = loadState();

function loadState(){
  try{
    const raw = localStorage.getItem(STORAGE_KEY);
    if(raw) return JSON.parse(raw);
  }catch(e){ console.warn("No se pudo leer localStorage", e); }
  return JSON.parse(JSON.stringify(SEED));
}
function saveState(){
  try{ localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
  catch(e){ console.warn("No se pudo guardar", e); }
}

/* ---------------- HELPERS ---------------- */
function fmtMoney(n){
  if(n===null||n===undefined||isNaN(n)) return "$0";
  return "$" + n.toLocaleString("es-MX",{minimumFractionDigits:2, maximumFractionDigits:2});
}
function fmtUnit(n){
  if(n===null||n===undefined||isNaN(n)) return "$0";
  return "$" + n.toLocaleString("es-MX",{minimumFractionDigits:3, maximumFractionDigits:3});
}
function fmtQty(n){
  if(n===null||n===undefined) return "0";
  return Number(n.toFixed(2)).toLocaleString("es-MX");
}
function getProduct(pid){ return state.products.find(p=>p.id===pid); }
function getRecipe(rid){ return state.recipes.find(r=>r.id===rid); }

// precio unitario más barato ($/unidad) de un producto, y de qué proveedor viene
function bestUnitPrice(product){
  let best = null;
  for(const pk of PROVIDERS.map(p=>p.key)){
    const prov = product.providers[pk];
    if(prov && prov.qty>0 && prov.price>0){
      const unit = prov.price/prov.qty;
      if(best===null || unit < best.unit){ best = { unit, providerKey:pk, providerPrice:prov.price, providerQty:prov.qty }; }
    }
  }
  return best; // null si no hay ningún proveedor con datos
}

function recipeCost(recipe){
  let total = 0; let missing = [];
  for(const ing of recipe.ingredients){
    const prod = getProduct(ing.pid);
    if(!prod){ missing.push(ing.pid); continue; }
    const best = bestUnitPrice(prod);
    if(!best){ missing.push(prod.name); continue; }
    total += best.unit * ing.qty;
  }
  return { total, missing };
}

function uid(prefix){ return prefix + "_" + Math.random().toString(36).slice(2,9); }

/* ---------------- TOAST ---------------- */
let toastTimer;
function toast(msg){
  const el = document.getElementById("toast");
  el.textContent = msg;
  el.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(()=>el.classList.remove("show"), 2200);
}

/* ---------------- NAV ---------------- */
document.querySelectorAll("nav.tabs button").forEach(btn=>{
  btn.addEventListener("click", ()=>{
    document.querySelectorAll("nav.tabs button").forEach(b=>b.classList.remove("active"));
    btn.classList.add("active");
    const v = btn.dataset.view;
    document.querySelectorAll(".view").forEach(sec=>sec.classList.remove("active"));
    document.getElementById("view-"+v).classList.add("active");
    if(v==="menu") renderMenu();
    if(v==="recetas") renderRecipes();
    if(v==="productos") renderProducts();
    if(v==="compras") renderShoppingList();
  });
});

/* =========================================================================
   RENDER: MENÚ SEMANAL
   ========================================================================= */
function renderMenu(){
  const grid = document.getElementById("weekGrid");
  grid.innerHTML = "";
  let weekTotal = 0;

  DAYS.forEach(day=>{
    const card = document.createElement("div");
    card.className = "day-card";

    let dayTotal = 0;
    const slotsHtml = SLOTS.map(slot=>{
      const rid = (state.menu[day.key] && state.menu[day.key][slot.key]) || "";
      const recipe = rid ? getRecipe(rid) : null;
      let cost = 0;
      if(recipe){ cost = recipeCost(recipe).total; dayTotal += cost; }
      const options = ['<option value="">— vacío —</option>']
        .concat(state.recipes.filter(r=>r.meal===slot.label).map(r=>
          `<option value="${r.id}" ${r.id===rid?"selected":""}>${escapeHtml(r.name)}</option>`
        ))
        .concat(state.recipes.filter(r=>r.meal!==slot.label).length ?
          [`<optgroup label="Otras recetas">` + state.recipes.filter(r=>r.meal!==slot.label).map(r=>
            `<option value="${r.id}" ${r.id===rid?"selected":""}>${escapeHtml(r.name)}</option>`).join("") + `</optgroup>`] : [])
        .join("");
      return `
        <div class="meal-slot">
          <div class="meal-label">${slot.label}</div>
          <select data-day="${day.key}" data-slot="${slot.key}" class="menu-select">${options}</select>
          <div class="meal-cost">${recipe ? fmtMoney(cost) : "&nbsp;"}</div>
        </div>`;
    }).join("");

    weekTotal += dayTotal;

    card.innerHTML = `
      <div class="day-name">${day.label} <span class="day-total">${fmtMoney(dayTotal)}</span></div>
      ${slotsHtml}
    `;
    grid.appendChild(card);
  });

  document.getElementById("weekTotal").textContent = fmtMoney(weekTotal);

  grid.querySelectorAll(".menu-select").forEach(sel=>{
    sel.addEventListener("change", ()=>{
      const {day, slot} = sel.dataset;
      if(!state.menu[day]) state.menu[day] = {};
      state.menu[day][slot] = sel.value;
      saveState();
      renderMenu();
    });
  });
}

/* =========================================================================
   RENDER: RECETAS
   ========================================================================= */
const MEAL_COLOR = { Desayuno:"var(--mustard)", Comida:"var(--terracotta)", Cena:"var(--sage)", Libre:"var(--ink-soft)" };

function renderRecipes(){
  const grid = document.getElementById("recipeGrid");
  grid.innerHTML = "";

  state.recipes.forEach(r=>{
    const {total, missing} = recipeCost(r);
    const card = document.createElement("div");
    card.className = "recipe-card";
    card.style.setProperty("--meal-color", MEAL_COLOR[r.meal] || "var(--mustard)");

    const ingHtml = r.ingredients.length ? r.ingredients.map(ing=>{
      const prod = getProduct(ing.pid);
      const name = prod ? prod.name : ing.pid;
      return `<li><span>${escapeHtml(name)}</span><span class="amt">${fmtQty(ing.qty)} g/ml</span></li>`;
    }).join("") : `<li style="border:none; color:var(--ink-soft);">Sin ingredientes — día libre</li>`;

    card.innerHTML = `
      <div class="rc-head">
        <div>
          <h3>${escapeHtml(r.name)}</h3>
          <div class="rc-meal">${r.meal}</div>
        </div>
      </div>
      <div class="rc-price">${fmtMoney(total)} <small>por porción</small></div>
      <ul class="ing-list">${ingHtml}</ul>
      ${missing.length ? `<div style="font-size:11px; color:var(--danger); padding-left:6px;">⚠ Falta precio de: ${missing.map(escapeHtml).join(", ")}</div>` : ""}
      <div class="rc-actions">
        <button class="btn btn-ghost btn-sm" data-edit-recipe="${r.id}">Editar</button>
      </div>
    `;
    grid.appendChild(card);
  });

  const addCard = document.createElement("div");
  addCard.className = "recipe-card add-new";
  addCard.innerHTML = `<div><div style="font-size:26px;">+</div><div class="serif">Nueva receta</div></div>`;
  addCard.addEventListener("click", ()=>openRecipeModal(null));
  grid.appendChild(addCard);

  grid.querySelectorAll("[data-edit-recipe]").forEach(btn=>{
    btn.addEventListener("click", ()=>openRecipeModal(btn.dataset.editRecipe));
  });
}

/* ----- Recipe modal ----- */
let editingRecipeId = null;
function openRecipeModal(rid){
  editingRecipeId = rid;
  const recipe = rid ? getRecipe(rid) : { name:"", meal:"Desayuno", ingredients:[{pid:"", qty:""}] };
  document.getElementById("recipeModalTitle").textContent = rid ? "Editar receta" : "Nueva receta";
  document.getElementById("rf-name").value = recipe.name;
  document.getElementById("rf-meal").value = recipe.meal;
  document.getElementById("deleteRecipeBtn").style.display = rid ? "inline-flex" : "none";

  const list = document.getElementById("ingredientsList");
  list.innerHTML = "";
  const ings = recipe.ingredients.length ? recipe.ingredients : [{pid:"", qty:""}];
  ings.forEach(ing=>addIngredientRow(ing.pid, ing.qty));

  document.getElementById("recipeModal").classList.add("open");
}
function addIngredientRow(pid="", qty=""){
  const list = document.getElementById("ingredientsList");
  const row = document.createElement("div");
  row.className = "ing-row";
  const options = ['<option value="">Selecciona…</option>'].concat(
    state.products.map(p=>`<option value="${p.id}" ${p.id===pid?"selected":""}>${escapeHtml(p.name)}</option>`)
  ).join("");
  row.innerHTML = `
    <select class="ing-pid">${options}</select>
    <input type="number" class="ing-qty" value="${qty}" placeholder="100">
    <div style="font-size:11.5px; color:var(--ink-soft); align-self:center;">g/ml</div>
    <button class="btn btn-ghost btn-icon" title="Quitar">✕</button>
  `;
  row.querySelector("button").addEventListener("click", ()=>row.remove());
  list.appendChild(row);
}
document.getElementById("addIngredientBtn").addEventListener("click", ()=>addIngredientRow());

document.getElementById("saveRecipeBtn").addEventListener("click", ()=>{
  const name = document.getElementById("rf-name").value.trim();
  if(!name){ toast("Ponle un nombre a la receta"); return; }
  const meal = document.getElementById("rf-meal").value;
  const ingredients = [...document.querySelectorAll("#ingredientsList .ing-row")].map(row=>({
    pid: row.querySelector(".ing-pid").value,
    qty: parseFloat(row.querySelector(".ing-qty").value) || 0
  })).filter(i=>i.pid && i.qty>0);

  if(editingRecipeId){
    const r = getRecipe(editingRecipeId);
    r.name = name; r.meal = meal; r.ingredients = ingredients;
  }else{
    state.recipes.push({ id:uid("r"), name, meal, ingredients });
  }
  saveState();
  closeModal("recipeModal");
  renderRecipes();
  renderMenu();
  toast("Receta guardada ✓");
});
document.getElementById("deleteRecipeBtn").addEventListener("click", ()=>{
  if(!editingRecipeId) return;
  if(!confirm("¿Eliminar esta receta? También se quitará del menú semanal donde esté asignada.")) return;
  state.recipes = state.recipes.filter(r=>r.id!==editingRecipeId);
  // limpiar del menú
  Object.values(state.menu).forEach(day=>{
    Object.keys(day).forEach(slot=>{ if(day[slot]===editingRecipeId) day[slot]=""; });
  });
  saveState();
  closeModal("recipeModal");
  renderRecipes();
  renderMenu();
  toast("Receta eliminada");
});

/* =========================================================================
   RENDER: PRODUCTOS
   ========================================================================= */
function renderProducts(){
  const tbody = document.getElementById("productsBody");
  tbody.innerHTML = "";
  state.products.forEach(p=>{
    const best = bestUnitPrice(p);
    const tr = document.createElement("tr");
    tr.innerHTML = `
      <td><strong>${escapeHtml(p.name)}</strong></td>
      ${PROVIDERS.map(pr=>{
        const data = p.providers[pr.key];
        if(!data) return `<td style="color:var(--ink-soft); font-size:12px;">— sin dato —</td>`;
        const unit = data.price/data.qty;
        const isBest = best && best.providerKey===pr.key;
        return `<td>
          <div class="provider-cell">
            <span>${fmtMoney(data.price)} / ${fmtQty(data.qty)}</span>
            <span class="unit-price ${isBest?'best-price':''}">${fmtUnit(unit)}/u ${isBest?'★':''}</span>
          </div>
        </td>`;
      }).join("")}
      <td>${best ? `<span class="best-price">${PROVIDERS.find(x=>x.key===best.providerKey).label}</span>` : `<span style="color:var(--danger); font-size:12px;">sin precios</span>`}</td>
      <td>
        <div class="stock-cell">
          <span class="stock-current">${fmtQty(p.stock)} g/ml</span>
          <div class="stock-add">
            <input type="number" class="stock-add-input" placeholder="+ cantidad" data-add-stock="${p.id}">
            <button class="btn btn-sage btn-sm" data-add-stock-btn="${p.id}">Agregar</button>
          </div>
        </div>
      </td>
      <td><button class="btn btn-ghost btn-sm" data-edit-product="${p.id}">Editar</button></td>
    `;
    tbody.appendChild(tr);
  });
  tbody.querySelectorAll("[data-edit-product]").forEach(btn=>{
    btn.addEventListener("click", ()=>openProductModal(btn.dataset.editProduct));
  });

  tbody.querySelectorAll("[data-add-stock-btn]").forEach(btn=>{
    const pid = btn.dataset.addStockBtn;
    const doAdd = ()=>{
      const input = tbody.querySelector(`[data-add-stock="${pid}"]`);
      const amount = parseFloat(input.value);
      if(!amount || amount<=0){ toast("Escribe cuánto agregaste"); input.focus(); return; }
      const p = getProduct(pid);
      p.stock = (p.stock||0) + amount;
      saveState();
      renderProducts();
      renderShoppingList();
      toast(`+${fmtQty(amount)} g/ml agregado a ${p.name} ✓`);
    };
    btn.addEventListener("click", doAdd);
    const input = tbody.querySelector(`[data-add-stock="${pid}"]`);
    input.addEventListener("keydown", e=>{ if(e.key==="Enter"){ e.preventDefault(); doAdd(); } });
  });
}

let editingProductId = null;
function openProductModal(pid){
  editingProductId = pid;
  const p = pid ? getProduct(pid) : { name:"", stock:0, providers:{walmart:null,solecito:null,abarrey:null} };
  document.getElementById("productModalTitle").textContent = pid ? "Editar producto" : "Nuevo producto";
  document.getElementById("pf-name").value = p.name;
  document.getElementById("pf-stock-display").textContent = fmtQty(p.stock||0) + " g/ml";
  document.getElementById("pf-stock-add").value = "";
  document.getElementById("pf-w-price").value = p.providers.walmart ? p.providers.walmart.price : "";
  document.getElementById("pf-w-qty").value = p.providers.walmart ? p.providers.walmart.qty : "";
  document.getElementById("pf-s-price").value = p.providers.solecito ? p.providers.solecito.price : "";
  document.getElementById("pf-s-qty").value = p.providers.solecito ? p.providers.solecito.qty : "";
  document.getElementById("pf-a-price").value = p.providers.abarrey ? p.providers.abarrey.price : "";
  document.getElementById("pf-a-qty").value = p.providers.abarrey ? p.providers.abarrey.qty : "";
  document.getElementById("deleteProductBtn").style.display = pid ? "inline-flex" : "none";
  document.getElementById("productModal").classList.add("open");
}
document.getElementById("addProductBtn").addEventListener("click", ()=>openProductModal(null));

function readProviderField(prefix){
  const price = parseFloat(document.getElementById(`pf-${prefix}-price`).value);
  const qty = parseFloat(document.getElementById(`pf-${prefix}-qty`).value);
  if(!price || !qty) return null;
  return { price, qty };
}

document.getElementById("saveProductBtn").addEventListener("click", ()=>{
  const name = document.getElementById("pf-name").value.trim();
  if(!name){ toast("Ponle un nombre al producto"); return; }
  const addAmount = parseFloat(document.getElementById("pf-stock-add").value) || 0;
  const providers = {
    walmart: readProviderField("w"),
    solecito: readProviderField("s"),
    abarrey: readProviderField("a"),
  };
  if(editingProductId){
    const p = getProduct(editingProductId);
    p.name = name; p.stock = (p.stock||0) + addAmount; p.providers = providers;
  }else{
    state.products.push({ id: uid("p"), name, stock: addAmount, providers });
  }
  saveState();
  closeModal("productModal");
  renderProducts();
  renderRecipes();
  renderMenu();
  toast("Producto guardado ✓");
});
document.getElementById("deleteProductBtn").addEventListener("click", ()=>{
  if(!editingProductId) return;
  if(!confirm("¿Eliminar este producto? Las recetas que lo usan quedarán con un ingrediente faltante.")) return;
  state.products = state.products.filter(p=>p.id!==editingProductId);
  saveState();
  closeModal("productModal");
  renderProducts();
  renderRecipes();
  toast("Producto eliminado");
});

/* =========================================================================
   RENDER: LISTA DE COMPRAS
   ========================================================================= */
function renderShoppingList(){
  // 1. sumar necesidad por producto según menú semanal
  const need = {}; // pid -> qty total necesaria
  Object.values(state.menu).forEach(day=>{
    Object.entries(day || {}).forEach(([slotKey, rid])=>{
      if(!rid) return;
      const recipe = getRecipe(rid);
      if(!recipe) return;
      recipe.ingredients.forEach(ing=>{
        need[ing.pid] = (need[ing.pid]||0) + ing.qty;
      });
    });
  });

  const list = document.getElementById("shopList");
  const summary = document.getElementById("shopSummary");
  list.innerHTML = "";

  const rows = Object.entries(need).map(([pid, needed])=>{
    const prod = getProduct(pid);
    if(!prod) return null;
    const missing = Math.max(0, needed - (prod.stock||0));
    const best = bestUnitPrice(prod);
    const cost = best ? best.unit * missing : null;
    return { prod, needed, missing, best, cost };
  }).filter(r=>r && r.missing > 0.001)
    .sort((a,b)=>a.prod.name.localeCompare(b.prod.name));

  const totalCost = rows.reduce((s,r)=> s + (r.cost||0), 0);
  const itemsCount = rows.length;
  const noPriceCount = rows.filter(r=>!r.best).length;

  summary.innerHTML = `
    <div class="stat-card">
      <div class="stat-label">Artículos por comprar</div>
      <div class="stat-value">${itemsCount}</div>
      <div class="stat-sub">según tu menú de la semana</div>
    </div>
    <div class="stat-card">
      <div class="stat-label">Costo estimado</div>
      <div class="stat-value">${fmtMoney(totalCost)}</div>
      <div class="stat-sub">${noPriceCount>0 ? noPriceCount+" sin precio cargado" : "con el proveedor más barato"}</div>
    </div>
  `;

  if(rows.length===0){
    list.innerHTML = `<div class="empty-state card"><div class="es-icon">🧺</div><div class="serif">Tu despensa ya cubre el menú</div><div>No falta comprar nada con el stock actual.</div></div>`;
    return;
  }

  const checked = state.shopChecked || {};
  rows.forEach(r=>{
    const item = document.createElement("div");
    item.className = "shop-item" + (checked[r.prod.id] ? " checked" : "");
    item.innerHTML = `
      <input type="checkbox" data-check="${r.prod.id}" ${checked[r.prod.id] ? "checked" : ""}>
      <div class="si-name">${escapeHtml(r.prod.name)}</div>
      <div class="si-qty">${fmtQty(r.missing)} g/ml</div>
      ${r.best ? `<div class="si-provider">${PROVIDERS.find(x=>x.key===r.best.providerKey).label}</div>` : `<div class="si-provider" style="color:var(--danger);">sin precio</div>`}
      <div class="si-cost">${r.cost!==null ? fmtMoney(r.cost) : "—"}</div>
    `;
    list.appendChild(item);
  });

  list.querySelectorAll("[data-check]").forEach(cb=>{
    cb.addEventListener("change", ()=>{
      if(!state.shopChecked) state.shopChecked = {};
      state.shopChecked[cb.dataset.check] = cb.checked;
      const pid = cb.dataset.check;
      const row = rows.find(r=>r.prod.id===pid);
      if(cb.checked && row){
        const p = getProduct(pid);
        p.stock = (p.stock||0) + row.missing;
        toast(`${p.name} agregado a tu despensa ✓`);
      }
      saveState();
      cb.closest(".shop-item").classList.toggle("checked", cb.checked);
    });
  });
}

/* =========================================================================
   MODALES
   ========================================================================= */
function closeModal(id){ document.getElementById(id).classList.remove("open"); }
document.querySelectorAll("[data-close]").forEach(btn=>{
  btn.addEventListener("click", ()=>closeModal(btn.dataset.close));
});
document.querySelectorAll(".modal-overlay").forEach(ov=>{
  ov.addEventListener("click", e=>{ if(e.target===ov) closeModal(ov.id); });
});

function escapeHtml(str){
  return String(str).replace(/[&<>"']/g, c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

/* ---------------- INIT ---------------- */
renderMenu();
renderRecipes();
renderProducts();
renderShoppingList();
</script>
</body>
</html>
