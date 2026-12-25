
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Barber Hair Studio</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#111;color:white;font-family:Arial}
header{padding:20px;background:#1c1c1c;display:flex;justify-content:space-between}
.logo{color:gold;font-size:23px;font-weight:bold}
nav a{color:white;text-decoration:none;margin-left:12px}
.hero{text-align:center;padding:90px 15px;background:linear-gradient(#0009,#0009),url('https://images.unsplash.com/photo-1503951914875-452162b0f3f1?w=1200') center/cover}
.hero h1{font-size:38px;margin-bottom:15px}
.hero span{color:gold}
.hero p{margin-bottom:25px}
button{background:gold;border:0;padding:12px 22px;border-radius:5px;font-weight:bold;cursor:pointer}
h2{text-align:center;padding:35px 10px}
h2 span{color:gold}
.search{display:block;width:90%;max-width:400px;padding:13px;margin:0 auto 25px;background:#222;color:white;border:1px solid #555;border-radius:5px}
.categories{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;padding:10px}
.categories button{background:#333;color:white}
.categories button.active{background:gold;color:black}
.gallery{padding:20px;display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{background:#222;border-radius:10px;overflow:hidden}
.card img{width:100%;height:250px;object-fit:cover}
.card h3{padding:15px;color:gold}
.card p{padding:0 15px 15px;color:#ccc}
footer{text-align:center;background:#222;padding:25px;color:#aaa}
</style>
</head>

<body>

<header>
<div class="logo">BARBER STYLE</div>
<nav>
<a href="#home">Home</a>
<a href="#styles">Styles</a>
</nav>
</header>

<section class="hero" id="home">
<h1>YOUR STYLE <span>YOUR LOOK</span></h1>
<p>Find Your Perfect Haircut</p>
<a href="#styles"><button>Explore Styles</button></a>
</section>

<h2>EXPLORE <span>HAIRSTYLES</span></h2>

<input class="search" id="search" placeholder="Search hairstyle...">

<div class="categories">
<button class="active" onclick="filterStyle('All',this)">All</button>
<button onclick="filterStyle('Fade',this)">Fade</button>
<button onclick="filterStyle('Taper',this)">Taper</button>
<button onclick="filterStyle('Classic',this)">Classic</button>
<button onclick="filterStyle('Modern',this)">Modern</button>
</div>

<div class="gallery" id="gallery">

<div class="card" data-category="Fade">
<img src="https://images.unsplash.com/photo-1621605815971-fbc98d665033?w=500">
<h3>Low Fade</h3>
<p>Clean and stylish haircut.</p>
</div>

<div class="card" data-category="Taper">
<img src="https://images.unsplash.com/photo-1599351431202-1e0f0137899a?w=500">
<h3>Taper Cut</h3>
<p>Modern taper hairstyle.</p>
</div>

<div class="card" data-category="Classic">
<img src="https://images.unsplash.com/photo-1503951914875-452162b0f3f1?w=500">
<h3>Classic Cut</h3>
<p>Evergreen classic look.</p>
</div>

<div class="card" data-category="Modern">
<img src="https://images.unsplash.com/photo-1622286342621-4bd786c2447c?w=500">
<h3>Modern Style</h3>
<p>Trendy modern hairstyle.</p>
</div>

</div>

<footer>
© 2026 BARBER STYLE
</footer>

<script>
let selected = "All";

function filterStyle(category,button){
selected = category;

document.querySelectorAll(".categories button")
.forEach(b=>b.classList.remove("active"));

button.classList.add("active");
searchStyle();
}

function searchStyle(){
let text=document.getElementById("search").value.toLowerCase();

document.querySelectorAll(".card").forEach(card=>{
let name=card.querySelector("h3").innerText.toLowerCase();
let category=card.dataset.category;

card.style.display=
(name.includes(text) &&
(selected==="All" || category===selected))
?"block":"none";
});
}

document.getElementById("search")
.addEventListener("input",searchStyle);
</script>

</body>
</html>

