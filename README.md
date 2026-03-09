# abdou-salam
développeur en apprentissage 
<!DOCTYPE html>
<html lang="fr">

<head>
<meta charset="UTF-8">
<title>Portfolio Abdou Salam</title>

<style>
/* Style général */
body{
  margin:0;
  font-family: Arial, sans-serif;
  background:#0f172a;
  color:white;
}

/* Menu fixe en haut */
nav{
  position:fixed;
  top:0;
  width:100%;
  background:#020617;
  padding:15px;
  text-align:center;
  z-index:100;
}

nav a{
  color:white;
  margin:15px;
  text-decoration:none;
  font-size:18px;
}

nav a:hover{
  color:#38bdf8;
}

/* Sections */
section{
  padding:100px 50px;
  text-align:center;
}

section:nth-child(even){
  background:#111827;
}

/* Titres */
h1, h2{
  margin-bottom:20px;
}

/* Boutons */
button{
  background:#22c55e;
  border:none;
  padding:12px 20px;
  color:white;
  font-size:16px;
  border-radius:5px;
  cursor:pointer;
}

button:hover{
  background:#16a34a;
}

/* Cartes projets */
.card{
  background:#1f2937;
  padding:20px;
  margin:20px auto;
  max-width:400px;
  border-radius:10px;
  text-align:left;
}

/* Footer */
footer{
  background:#020617;
  color:#888;
  padding:20px;
  text-align:center;
}
</style>

</head>

<body>

<!-- Menu -->
<nav>
<a href="#accueil">Accueil</a>
<a href="#apropos">À propos</a>
<a href="#objectifs">Objectifs</a>
<a href="#projets">Projets</a>
<a href="#contact">Contact</a>
</nav>

<!-- Accueil -->
<section id="accueil">
<h1>Bienvenue sur mon Portfolio</h1>
<p>Je m'appelle Abdou Salam et je suis étudiant en licence 1 en Guinée.</p>
<button onclick="message()">Clique ici</button>
</section>

<!-- À propos -->
<section id="apropos">
<h2>À propos de moi</h2>
<p>Passionné par la technologie et la programmation. Je souhaite étudier en France ou Belgique et devenir développeur web professionnel.</p>
</section>

<!-- Objectifs -->
<section id="objectifs">
<h2>Mes objectifs</h2>
<p>Créer des projets web, apprendre la cybersécurité et travailler en freelance.</p>
</section>

<!-- Projets -->
<section id="projets">
<h2>Mes projets</h2>

<div class="card">
<h3>Projet 1 : Mon premier site web</h3>
<p>Un site simple pour apprendre HTML, CSS et JavaScript.</p>
</div>

<div class="card">
<h3>Projet 2 : Portfolio en ligne</h3>
<p>Ce portfolio que vous regardez, mis en ligne avec GitHub Pages.</p>
</div>

</section>

<!-- Contact -->
<section id="contact">
<h2>Contact</h2>
<p>Email : salamlova05@gmail.com</p>
<p>LinkedIn : linkedin.com/in/AbdoulSalamy</p>
</section>

<!-- Footer -->
<footer>
<p>© 2026 Abdou Salam. Tous droits réservés.</p>
</footer>

<script>
function message(){
  alert("Merci de visiter mon portfolio !");
}
</script>

</body>
</html>
