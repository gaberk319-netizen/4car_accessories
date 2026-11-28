<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Car accessories</title>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef1f4;--card:#fff;--ink:#14202b;--mute:#5b6875;--line:#d7dde3;--acc:#f2b705;--acc-ink:#14202b;--hd:#14202b;--hd-ink:#fff;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f161d;--card:#18222c;--ink:#eef1f4;--mute:#9aa7b3;--line:#2a3743;--hd:#0a1015;}}
:root[data-theme="dark"]{--bg:#0f161d;--card:#18222c;--ink:#eef1f4;--mute:#9aa7b3;--line:#2a3743;--hd:#0a1015}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:Tajawal,system-ui,sans-serif;line-height:1.6}
header{background:var(--hd);color:var(--hd-ink);padding:28px 18px 22px;border-bottom:6px solid var(--acc)}
header h1{margin:0;font-size:28px;font-weight:900}
header p{margin:6px 0 0;color:#c8d0d8;font-size:15px}
main{max-width:720px;margin:0 auto;padding:18px}
h2{font-size:19px;margin:24px 0 10px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:12px}
.p{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:14px;display:flex;flex-direction:column;gap:6px}
.p b{font-size:16px}.p span{color:var(--mute);font-size:14px}
.price{font-weight:900;font-size:18px}
.qty{display:flex;align-items:center;gap:10px;margin-top:auto;padding-top:8px}
.qty button{width:38px;height:38px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font-size:20px;font-family:inherit;cursor:pointer}
.qty output{min-width:24px;text-align:center;font-weight:700}
form{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:16px;display:grid;gap:12px}
label{display:grid;gap:4px;font-size:14px;font-weight:700}
input,textarea{font:inherit;padding:11px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink);width:100%}
input:focus,textarea:focus,button:focus-visible{outline:3px solid var(--acc);outline-offset:1px}
.sum{display:flex;justify-content:space-between;font-weight:900;font-size:18px;border-top:1px dashed var(--line);padding-top:12px}
.note{background:rgba(242,183,5,.18);border-right:4px solid var(--acc);padding:10px 12px;border-radius:6px;font-size:14px}
.send{background:var(--acc);color:var(--acc-ink);border:0;border-radius:10px;padding:15px;font:inherit;font-weight:900;font-size:17px;cursor:pointer}
.err{color:#d33;font-size:14px;min-height:20px}
.locbox{display:grid;gap:6px}
#map{height:260px;border-radius:8px;border:1px solid var(--line);z-index:0}
.srch{display:flex;gap:8px}.srch input{flex:1}.srch button{padding:0 18px}
.rows{display:grid;gap:4px}.rows div{display:flex;justify-content:space-between;color:var(--mute);font-size:15px}
#res{display:grid;gap:4px;font-size:14px;color:var(--mute)}
#res button{text-align:right;padding:10px;border:1px solid var(--line);border-radius:8px;background:var(--card);color:var(--ink);font:inherit;font-size:14px;cursor:pointer}
.locbtn{padding:11px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font:inherit;font-weight:700;cursor:pointer}
#locst{font-size:14px;color:var(--mute)}
</style>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.js"></script>
</head>
<body>
<header>
<h1>Car accessories</h1>
<p>اختر المنتجات واطلب مباشرة. الدفع عند الاستلام.</p>
</header>
<main>
<h2>المنتجات</h2>
<div class="grid" id="grid"></div>

<h2>بيانات الطلب</h2>
<form id="f" novalidate>
<label>الاسم<input id="name" autocomplete="name"></label>
<label>رقم الجوال<input id="phone" type="tel" inputmode="tel" autocomplete="tel" placeholder="05xxxxxxxx"></label>
<label>المدينة والحي<input id="addr" autocomplete="street-address"></label>
<div class="locbox"><b style="font-size:14px">حدد موقع التوصيل</b><div class="srch"><input id="q" type="search" placeholder="اكتب اسم الحي أو الشارع بالعربي"><button type="button" id="sbtn" class="locbtn">بحث</button></div><div id="res"></div><div id="map"></div><button type="button" id="loc" class="locbtn">استخدم موقعي الحالي</button><span id="locst">التوصيل داخل الرياض فقط. اضغط على الخريطة أو ابحث عن حيك. كبّر الخريطة لتظهر أسماء الشوارع.</span></div>
<label>موديل وسنة السيارة<input id="car" placeholder="مثال: تويوتا كامري 2020"></label>
<label>ملاحظات (اختياري)<textarea id="notes" rows="2"></textarea></label>
<div class="rows"><div><span>المنتجات</span><span id="sub">0 ريال</span></div><div><span>التوصيل</span><span id="del">20 ريال</span></div></div>
<div class="sum"><span>الإجمالي</span><span id="total">0 ريال</span></div>
<div class="note">الدفع نقدًا عند الاستلام، والتوصيل داخل الرياض فقط برسوم 20 ريال لكل طلب. سنتواصل معك على واتساب لتأكيد الطلب والتوصيل.</div>
<div class="err" id="err" role="alert"></div>
<a id="wa" class="send" target="_blank" rel="noopener" style="display:none;text-align:center;text-decoration:none">اضغط هنا لفتح واتساب وإرسال الطلب</a>
<button class="send" type="submit">أرسل الطلب على واتساب</button>
</form>
</main>
<script>
// عدّل هذا الجزء: رقم الواتساب (بدون صفر وبصيغة دولية) والمنتجات
var WHATSAPP = "966562136275";
var DELIVERY = 20;
var PRODUCTS = [
  {id:1, name:"حامل جوال للسيارة", desc:"تثبيت مغناطيسي", price:35},
  {id:2, name:"شاحن سيارة سريع", desc:"منفذين USB", price:45},
  {id:3, name:"أغطية مقاعد", desc:"طقم كامل", price:250},
  {id:4, name:"معطر سيارة", desc:"رائحة تدوم", price:20},
  {id:5, name:"كاميرا أمامية", desc:"تسجيل بدقة عالية", price:180},
  {id:6, name:"فرشات أرضية", desc:"مطاط مقاوم للماء", price:90}
];
var qty = {};
var grid = document.getElementById("grid");
PRODUCTS.forEach(function(p){
  qty[p.id] = 0;
  var d = document.createElement("div");
  d.className = "p";
  d.innerHTML = "<b>"+p.name+"</b><span>"+p.desc+"</span><div class='price'>"+p.price+" ريال</div>"+
    "<div class='qty'><button type='button' data-id='"+p.id+"' data-d='1' aria-label='زيادة'>+</button>"+
    "<output id='q"+p.id+"'>0</output>"+
    "<button type='button' data-id='"+p.id+"' data-d='-1' aria-label='نقصان'>−</button></div>";
  grid.appendChild(d);
});
function grand(){return total()>0?total()+DELIVERY:0;}
function total(){
  return PRODUCTS.reduce(function(s,p){return s+qty[p.id]*p.price},0);
}
grid.addEventListener("click", function(e){
  var b = e.target.closest("button");
  if(!b) return;
  var id = +b.dataset.id;
  qty[id] = Math.max(0, qty[id] + (+b.dataset.d));
  document.getElementById("q"+id).textContent = qty[id];
  document.getElementById("sub").textContent = total()+" ريال";
  document.getElementById("total").textContent = grand()+" ريال";
});
var locUrl = "", mapOK = false, map, marker;
var B = {w:46.2,s:24.2,e:47.3,n:25.2}, last, rt;
function fillAddr(lat,lng){
  var ad = document.getElementById("addr");
  if(ad.value&&ad.dataset.auto!=="1") return;
  fetch("https://nominatim.openstreetmap.org/reverse?format=jsonv2&accept-language=ar&zoom=17&lat="+lat+"&lon="+lng)
  .then(function(r){return r.json()})
  .then(function(d){if(d&&d.display_name){ad.value = d.display_name;ad.dataset.auto = "1";}})
  .catch(function(){});
}
document.getElementById("addr").addEventListener("input",function(){this.dataset.auto = "";});
function inRiyadh(lat,lng){return lat>=B.s&&lat<=B.n&&lng>=B.w&&lng<=B.e;}
function setPoint(lat,lng,center){
  if(!inRiyadh(lat,lng)){
    document.getElementById("locst").textContent = "التوصيل داخل الرياض فقط. اختر موقعًا داخل الرياض.";
    if(marker&&last) marker.setLatLng(last);
    return false;
  }
  last = [lat,lng];
  clearTimeout(rt); rt = setTimeout(function(){fillAddr(lat,lng);},600);
  locUrl = "https://maps.google.com/?q="+lat.toFixed(6)+","+lng.toFixed(6);
  if(!map) return;
  if(!marker){
    marker = L.marker([lat,lng],{draggable:true}).addTo(map);
    marker.on("dragend",function(){var p=marker.getLatLng();setPoint(p.lat,p.lng,false);});
  } else marker.setLatLng([lat,lng]);
  if(center) map.setView([lat,lng],17);
  document.getElementById("locst").textContent = "تم تحديد موقع التوصيل. اسحب الدبوس لتعديله.";
}
try{
  if(window.L){
    map = L.map("map",{minZoom:9,maxBounds:[[B.s,B.w],[B.n,B.e]],maxBoundsViscosity:1}).setView([24.7136,46.6753],14);
    var tiles = L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png",{maxZoom:19,attribution:"© OpenStreetMap"});
    tiles.on("tileerror",function(){
      if(mapOK){mapOK=false;document.getElementById("locst").textContent="الخريطة لا تظهر هنا. اكتب العنوان بالتفصيل.";}
    });
    var sat = L.tileLayer("https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",{maxZoom:19,attribution:"Esri"});
    tiles.addTo(map);
    var det = L.tileLayer("https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}",{maxZoom:19,attribution:"Esri"});
    L.control.layers({"خريطة":tiles,"تفاصيل أكثر":det,"قمر صناعي":sat}).addTo(map);
    mapOK = true;
    map.on("click",function(e){setPoint(e.latlng.lat,e.latlng.lng,false);});
  }
}catch(x){}
if(!mapOK){document.getElementById("map").style.display = "none";document.querySelector(".srch").style.display = "none";}
var seq = 0, timer;
function doSearch(){
  var q = document.getElementById("q").value.trim(), res = document.getElementById("res");
  if(q.length<2){res.textContent = "";return;}
  res.textContent = "جاري البحث...";
  var my = ++seq;
  var u = "https://photon.komoot.io/api/?limit=8&lat=24.7136&lon=46.6753&bbox=46.2,24.2,47.3,25.2&q="+encodeURIComponent(q);
  var get = function(x){return fetch(x,{headers:{"Accept-Language":"ar"}}).then(function(r){if(!r.ok) throw 0; return r.json();});};
  get(u+"&lang=default").catch(function(){return get(u);})
  .then(function(data){
    if(my!==seq) return;
    var list = (data.features||[]).map(function(f){var p=f.properties||{};return {label:[p.name,p.street,p.district,p.city||p.county].filter(Boolean).join("، "),lat:f.geometry.coordinates[1],lon:f.geometry.coordinates[0]};}).filter(function(x){return x.label&&inRiyadh(x.lat,x.lon);}).sort(function(a,b){return /[\u0600-\u06FF]/.test(b.label)-/[\u0600-\u06FF]/.test(a.label);}).slice(0,6);
    res.textContent = "";
    if(!list.length){res.textContent = "لا توجد نتائج داخل الرياض. جرب اسم الحي بالعربي."; return;}
    list.forEach(function(it){
      var b = document.createElement("button");
      b.type = "button"; b.textContent = it.label;
      b.onclick = function(){setPoint(+it.lat,+it.lon,true); res.textContent = "";};
      res.appendChild(b);
    });
  }).catch(function(){res.textContent = "تعذر البحث الآن. حدد الموقع على الخريطة.";});
}
document.getElementById("sbtn").addEventListener("click", doSearch);
document.getElementById("q").addEventListener("input", function(){clearTimeout(timer);timer = setTimeout(doSearch,350);});
document.getElementById("q").addEventListener("keydown", function(e){if(e.key==="Enter"){e.preventDefault();doSearch();}});
document.getElementById("loc").addEventListener("click", function(){
  var st = document.getElementById("locst");
  if(!navigator.geolocation){st.textContent="المتصفح لا يدعم تحديد الموقع. اكتب العنوان."; return;}
  st.textContent = "جاري تحديد الموقع...";
  navigator.geolocation.getCurrentPosition(function(pos){
    setPoint(pos.coords.latitude,pos.coords.longitude,true);

  }, function(){
    st.textContent = "تعذر تحديد الموقع. اسمح بالوصول للموقع أو اكتب العنوان.";
  });
});
document.getElementById("f").addEventListener("submit", function(e){
  e.preventDefault();
  var v = function(i){return document.getElementById(i).value.trim()};
  var err = document.getElementById("err");
  var items = PRODUCTS.filter(function(p){return qty[p.id]>0});
  if(!items.length){err.textContent="اختر منتجًا واحدًا على الأقل."; return;}
  if(!v("name")||!v("phone")||!v("addr")){err.textContent="اكتب الاسم والجوال والعنوان."; return;}
  if(mapOK&&!locUrl){err.textContent="حدد موقع التوصيل على الخريطة."; return;}
  err.textContent = "";
  var lines = items.map(function(p){return "- "+p.name+" × "+qty[p.id]+" = "+(qty[p.id]*p.price)+" ريال"});
  var msg = "طلب جديد (الدفع عند الاستلام)\n"+lines.join("\n")+
    "\nالتوصيل: "+DELIVERY+" ريال\nالإجمالي: "+grand()+" ريال\nالاسم: "+v("name")+"\nالجوال: "+v("phone")+
    "\nالعنوان: "+v("addr")+(locUrl?"\nالموقع: "+locUrl:"")+(v("car")?"\nالسيارة: "+v("car"):"")+(v("notes")?"\nملاحظات: "+v("notes"):"");
  var a = document.getElementById("wa");
  a.href = "https://wa.me/"+WHATSAPP+"?text="+encodeURIComponent(msg);
  a.style.display = "block";
  a.click();
});
</script>
</body>
</html>
