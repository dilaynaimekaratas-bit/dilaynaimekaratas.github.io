<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Hareket Ağacım | Gelişim Takip Sistemi</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f2f6e9;color:#28452e}
header{background:linear-gradient(120deg,#174d35,#55965c);color:white;padding:30px 18px;text-align:center}
header h1{margin:0;font-size:30px}
header p{margin-bottom:0}
main{max-width:1050px;margin:25px auto;padding:15px}
.card{background:white;border-radius:18px;padding:22px;margin-bottom:20px;box-shadow:0 4px 15px #254b2915}
h2{color:#28633b}
input,select{padding:12px;border:1px solid #b9cbb9;border-radius:9px;font-size:15px;margin:5px;max-width:100%}
button{background:#347c48;color:white;border:0;padding:11px 17px;border-radius:9px;cursor:pointer;margin:5px;font-size:14px}
button:hover{background:#205c34}
.tree{text-align:center;font-size:100px;padding:10px}
.progress{height:16px;background:#e1ebdc;border-radius:20px;overflow:hidden}
.progress div{height:100%;background:#54a75c;width:0%;transition:.3s}
.stats{display:flex;gap:12px;flex-wrap:wrap}
.stat{flex:1;min-width:120px;background:#edf5e9;padding:16px;border-radius:12px;text-align:center}
.stat strong{display:block;font-size:25px;color:#347c48}
.grade{border-left:5px solid #5b9c5e}
.activity{padding:12px;border-bottom:1px solid #e7eee4;display:flex;gap:10px;align-items:center}
.activity input{width:19px;height:19px}
.activity label{flex:1}
.small{color:#718270;font-size:13px}
footer{text-align:center;padding:25px;color:#718270}
@media print{button,.no-print{display:none!important}body{background:white}.card{box-shadow:none}}
</style>
</head>
<body>
<header>
<h1>🌳 HAREKET AĞACIM</h1>
<p>Hareket gelişimi ve öğrenci takip sistemi</p>
<p>Her hareket bir yaprak, her gelişim yeni bir dal!</p>
</header>

<main>
<section class="card">
<h2>👩‍🎓 Öğrenci Bilgileri</h2>
<input id="student" placeholder="Öğrenci adı soyadı">
<select id="grade" onchange="render()">
<option value="5">5. Sınıf</option>
<option value="6">6. Sınıf</option>
<option value="7">7. Sınıf</option>
<option value="8">8. Sınıf</option>
</select>
<input id="date" type="date">
<button onclick="save()">Bilgileri Kaydet</button>
</section>

<section class="card">
<h2>🌲 Gelişim Ağacım</h2>
<div class="tree" id="tree">🌱</div>
<div style="text-align:center">
<strong id="treeText">Yeni bir başlangıç!</strong>
<p class="small">Tamamlanan hareketler ağacını büyütür.</p>
</div>
<div class="progress"><div id="bar"></div></div>
<p id="percent" style="text-align:center;font-weight:bold">0% Tamamlandı</p>
<div class="stats">
<div class="stat"><strong id="done">0</strong>Tamamlanan</div>
<div class="stat"><strong id="total">0</strong>Toplam hareket</div>
<div class="stat"><strong id="remaining">0</strong>Kalan
</div>
</div>
</section>

<section class="card">
<h2>🍃 Hareket Gelişim Basamakları</h2>
<p class="small">Etkinlikleri gerçekleştirdikçe kutucukları işaretleyin.</p>
<div id="activities"></div>
</section>

<section class="card">
<h2>📊 Öğretmen Değerlendirmesi</h2>
<textarea id="note" rows="4" style="width:100%;padding:12px;border:1px solid #b9cbb9;border-radius:10px" placeholder="Öğrencinin gelişimi, gözlemler ve öneriler..."></textarea>
<br>
<button onclick="save()">Gelişimi Kaydet</button>
<button onclick="window.print()">🖨️ Raporu Yazdır / PDF Kaydet</button>
<button onclick="reset()">Sıfırla</button>
</section>
</main>
<footer>🌿 Hareket Ağacım | Öğren, Hareket Et, Geliş!</footer>

<script>
const data={
5:[
["Temel Hareket Becerileri",["Yürüme ve koşma","Farklı yönlere hareket etme","Tek ve çift ayak sıçrama","Atlama ve sekme","Temel denge çalışmaları","Nesne yuvarlama","Top atma ve yakalama","Topa ayakla vurma"]],
["Koordinasyon",["El-göz koordinasyonu","Ayak-göz koordinasyonu","Basit ritim çalışmaları","Engeller arasında hareket"]],
["Esneklik ve Dayanıklılık",["Temel esneklik hareketleri","Kısa süreli dayanıklılık etkinlikleri","Isınma ve soğuma hareketleri"]]
],
6:[
["Denge ve Koordinasyon",["Tek ayak üzerinde denge","Hareketli denge çalışmaları","Çapraz koordinasyon","Ritimli hareket dizileri","Yön değiştirme çalışmaları"]],
["Birleşik Hareketler",["Koşu ve sıçrama kombinasyonu","Top sürme ve pas verme","Atma ve yakalama kombinasyonu","Engelli parkur tamamlama"]],
["Fiziksel Gelişim",["Esneklik egzersizleri","Dayanıklılık çalışmaları","Çeviklik çalışmaları","Kontrollü kuvvet egzersizleri"]]
],
7:[
["İleri Koordinasyon",["Hızlı yön değiştirme","Çok yönlü hareket kombinasyonları","Hareket sırasında denge","Ritim ve tempo uyumu","Çeviklik parkuru"]],
["Sportif Hareketler",["Basketbol top sürme ve pas","Voleybol manşet ve parmak pas","Futbol top kontrolü ve pas","Hentbol temel pas çalışması"]],
["Performans Gelişimi",["Dayanıklılık parkuru","Esneklik ve hareket açıklığı","Hareket kombinasyonları","Kişisel performans takibi"]]
],
8:[
["İleri Düzey Hareket Becerileri",["Karmaşık hareket kombinasyonları","Hızlı reaksiyon çalışmaları","Dinamik denge","Çeviklik ve koordinasyon parkuru","Ritimli seri hareketler"]],
["Sportif Uygulamalar",["Takım sporlarında hareket becerileri","Oyun içinde doğru konumlanma","Hareket stratejileri","İş birliğine dayalı etkinlikler"]],
["Bağımsız Gelişim",["Kişisel egzersiz planı hazırlama","Kendi performansını değerlendirme","Isınma ve soğuma planlama","Gelişim hedefi belirleme","Güvenli egzersiz alışkanlığı"]]
]
};

let checked={};
let current="";

function key(){
return (document.getElementById("student").value.trim()||"anonim")+"_"+document.getElementById("grade").value;
}
function save(){
const k=key();
localStorage.setItem("hareket_"+k,JSON.stringify({
checked,student:document.getElementById("student").value,
date:document.getElementById("date").value,
note:document.getElementById("note").value
}));
alert("Gelişim bilgileri kaydedildi!");
}
function load(){
current=key();
const d=JSON.parse(localStorage.getItem("hareket_"+current)||"{}");
checked=d.checked||{};
document.getElementById("date").value=d.date||new Date().toISOString().slice(0,10);
document.getElementById("note").value=d.note||"";
}
function render(){
load();
const g=document.getElementById("grade").value;
const container=document.getElementById("activities");
container.innerHTML="";
let i=0;
data[g].forEach(group=>{
const section=document.createElement("div");
section.className="grade card";
const h=document.createElement("h3");
h.textContent=group[0];
section.appendChild(h);
group[1].forEach(item=>{
const id=g+"_"+i++;
const row=document.createElement("div");
row.className="activity";
const cb=document.createElement("input");
cb.type="checkbox";
cb.checked=!!checked[id];
cb.onchange=()=>{
checked[id]=cb.checked;
update();
saveSilent();
};
const label=document.createElement("label");
label.textContent=item;
row.append(cb,label);
section.appendChild(row);
});
container.appendChild(section);
});
update();
}
function update(){
const g=document.getElementById("grade").value;
let total=0,done=0;
data[g].forEach(group=>group[1].forEach(()=>{
const id=g+"_"+total;
if(checked[id])done++;
total++;
}));
let p=Math.round(done/total*100);
document.getElementById("done").textContent=done;
document.getElementById("total").textContent=total;
document.getElementById("remaining").textContent=total-done;
document.getElementById("percent").textContent=p+"% Tamamlandı";
document.getElementById("bar").style.width=p+"%";
let tree=p===100?"🌳":p>=70?"🌲":p>=40?"🌿":p>=15?"🌱":"🌰";
document.getElementById("tree").textContent=tree;
document.getElementById("treeText").textContent=
p===100?"Harika! Gelişim ağacın büyüdü!":
p>=70?"Ağacın güçleniyor!":
p>=40?"Yeni dallar oluşuyor!":
p>=15?"İlk yaprakların açılıyor!":"Büyümek için ilk adımı at!";
}
function saveSilent(){
localStorage.setItem("hareket_"+key(),JSON.stringify({
checked,
student:document.getElementById("student").value,
date:document.getElementById("date").value,
note:document.getElementById("note").value
}));
}
function reset(){
if(confirm("Bu öğrencinin seçili sınıftaki gelişim kayıtları silinsin mi?")){
checked={};
localStorage.removeItem("hareket_"+key());
render();
}
}
document.getElementById("student").addEventListener("change",render);
render();
</script>
</body>
</html>
