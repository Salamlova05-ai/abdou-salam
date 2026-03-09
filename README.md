<!DOCTYPE html>
<html lang="fr">

<head>
<meta charset="UTF-8">
<title>Portfolio Abdou Salam</title>
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
/* Style général */
body{
  margin:0;
  font-family: 'Roboto', Arial, sans-serif;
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
  transition: color 0.3s;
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
  transition: background 0.3s;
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
  box-shadow: 0 4px 6px rgba(0,0,0,0.5);
  transition: transform 0.3s;
}

.card:hover{
  transform: translateY(-5px);
}

.card img{
  width:100%;
  border-radius:10px;
  margin-bottom:10px;
}

/* Footer */
footer{
  background:#020617;
  color:#888;
  padding:20px;
  text-align:center;
}

/* Formulaire */
form{
  max-width:500px;
  margin:0 auto;
  text-align:left;
}

form input, form textarea{
  width:100%;
  padding:10px;
  margin-bottom:15px;
  border-radius:5px;
  border:none;
}

form button{
  width:100%;
  padding:12px;
}

/* Animation entrée */
section h2, section p{
  opacity:0;
  transform: translateY(20px);
  animation: fadeInUp 1s forwards;
}

@keyframes fadeInUp{
  to{
    opacity:1;
    transform: translateY(0);
  }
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
<p>Je m'appelle Abdou Salam, étudiant en licence 1 en Guinée.</p>
<button onclick="message()">Clique ici</button>
</section>

<!-- À propos -->
<section id="apropos">
<h2>À propos de moi</h2>
<p>Passionné par la technologie et la programmation. Mon objectif est d'étudier en France ou Belgique et devenir développeur web professionnel.</p>
</section>

<!-- Objectifs -->
<section id="objectifs">
<h2>Mes objectifs</h2>
<p>Créer des projets web, apprendre la cybersécurité, travailler en freelance et partager mes compétences avec le monde.</p>
</section>

<!-- Projets -->
<section id="projets">
<h2>Mes projets</h2>

<div class="card">
<img src="https://via.placeholder.com/400x200.png?text=Projet+1" alt="Projet 1">
<h3>Projet 1 : Mon premier site web</h3>
<p>Un site simple pour apprendre HTML, CSS et JavaScript.</p>
</div>

<div class="card">
<img src="https://via.placeholder.com/400x200.png?text=Projet+2" alt="Projet 2">
<h3>Projet 2 : Portfolio en ligne</h3>
<p>Ce portfolio que vous regardez, mis en ligne avec GitHub Pages.</p>
</div>

</section>

<!-- Contact -->
<section id="contact">
<h2>Contact</h2>
<form action="https://formspree.io/f/your-form-id" method="POST">
<input type="text" name="name" placeholder="Votre nom" required>
<input type="email" name="email" placeholder="Votre email" required>
<textarea name="message" placeholder="Votre message" rows="5" required></textarea>
<button type="submit">Envoyer</button>
</form>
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
