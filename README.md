# Pro-ia-agency
Solution for busness

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="PRO IA AGENCY - Solutions intelligentes pour les entreprises.">
<title>PRO IA AGENCY | Intelligence artificielle</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#080d19;color:white;line-height:1.6}
header{padding:20px 7%;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #253047}
.logo{font-size:23px;font-weight:bold;color:#55baff}
nav{display:flex;gap:18px;align-items:center}
a{color:white;text-decoration:none}
button{cursor:pointer;border:0;border-radius:8px;padding:11px 17px;font-weight:bold}
.lang{background:#202b40;color:white}
.hero{text-align:center;padding:95px 20px 75px;background:radial-gradient(ellipse at top,#18345b,#080d19 70%)}
.tag{color:#55baff;font-weight:bold;letter-spacing:2px}
h1{font-size:clamp(38px,7vw,65px);line-height:1.1;margin:22px auto;max-width:850px}
.hero p{color:#bdc8dc;max-width:650px;margin:20px auto;font-size:18px}
.primary{background:#1689ee;color:white;display:inline-block;margin:10px}
.secondary{background:#202b40;color:white;display:inline-block;margin:10px}
section{padding:65px 7%}
.section-title{text-align:center;font-size:32px;margin-bottom:35px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{background:#111c30;border:1px solid #263954;border-radius:15px;padding:25px}
.card h3{color:#65bdff;margin-bottom:12px}
.card p{color:#bdc8dc}
.card .emoji{font-size:32px;margin-bottom:15px}
.about{text-align:center;background:#101a2c}
.about p{max-width:720px;margin:auto;color:#c3cede}
.chat{max-width:650px;margin:auto;background:#111c30;padding:22px;border-radius:15px;border:1px solid #263954}
#messages{height:230px;overflow:auto;padding:10px;margin-bottom:15px}
.msg{padding:10px 13px;margin:8px 0;border-radius:10px;background:#263954}
.user{background:#125b9a;text-align:right}
.chat-form{display:flex;gap:8px}
.chat input{min-width:0;flex:1;padding:13px;border-radius:8px;border:1px solid #435575;background:#080d19;color:white}
.chat button{background:#1689ee;color:white}
footer{text-align:center;padding:30px;color:#91a0b7;border-top:1px solid #253047}
@media(max-width:600px){header{padding:15px 5%}nav{gap:8px}nav a{font-size:13px}.logo{font-size:18px}.hero{padding-top:65px}}
</style>
</head>
<body>
<header>
<div class="logo">PRO IA AGENCY</div>
<nav>
<a href="#services" data-fr="Services" data-en="Services">Services</a>
<a href="#contact" data-fr="Contact" data-en="Contact">Contact</a>
<button class="lang" onclick="toggleLang()">EN</button>
</nav>
</header>

<main>
<div class="hero">
<div class="tag">INNOVATION • INTELLIGENCE • BUSINESS</div>
<h1 data-fr="L'intelligence artificielle au service de votre entreprise." data-en="Artificial intelligence at the service of your business.">L'intelligence artificielle au service de votre entreprise.</h1>
<p data-fr="Découvrez des assistants intelligents pour automatiser vos échanges, améliorer votre service client et développer votre activité." data-en="Discover intelligent assistants to automate conversations, improve customer service and grow your business.">Découvrez des assistants intelligents pour automatiser vos échanges, améliorer votre service client et développer votre activité.</p>
<a class="primary" href="#services" data-fr="Découvrir nos solutions" data-en="Discover our solutions">Découvrir nos solutions</a>
<a class="secondary" href="#contact" data-fr="Nous contacter" data-en="Contact us">Nous contacter</a>
</div>

<section id="services">
<h2 class="section-title" data-fr="Nos solutions intelligentes" data-en="Our intelligent solutions">Nos solutions intelligentes</h2>
<div class="cards">
<div class="card">
<div class="emoji">🤖</div>
<h3>PRO IA SALES</h3>
<p data-fr="Un assistant commercial pour présenter vos offres, répondre aux questions des clients et faciliter les ventes." data-en="A sales assistant to present your offers, answer customer questions and support sales.">Un assistant commercial pour présenter vos offres, répondre aux questions des clients et faciliter les ventes.</p>
</div>
<div class="card">
<div class="emoji">🛍️</div>
<h3>PRO IA STORE</h3>
<p data-fr="Une solution intelligente pour présenter vos produits numériques et accompagner vos clients." data-en="An intelligent solution to showcase your digital products and assist your customers.">Une solution intelligente pour présenter vos produits numériques et accompagner vos clients.</p>
</div>
<div class="card">
<div class="emoji">⚡</div>
<h3>PRO IA BUSINESS</h3>
<p data-fr="Des outils numériques pour améliorer l'organisation et la communication de votre entreprise." data-en="Digital tools to improve your company's organization and communication.">Des outils numériques pour améliorer l'organisation et la communication de votre entreprise.</p>
</div>
</div>
</section>

<section class="about">
<h2 class="section-title" data-fr="Pourquoi PRO IA AGENCY ?" data-en="Why PRO IA AGENCY?">Pourquoi PRO IA AGENCY ?</h2>
<p data-fr="Notre ambition est de rendre l'intelligence artificielle accessible aux entreprises et aux entrepreneurs grâce à des solutions pratiques, modernes et évolutives." data-en="Our ambition is to make artificial intelligence accessible to businesses and entrepreneurs through practical, modern and scalable solutions.">Notre ambition est de rendre l'intelligence artificielle accessible aux entreprises et aux entrepreneurs grâce à des solutions pratiques, modernes et évolutives.</p>
</section>

<section id="contact">
<h2 class="section-title" data-fr="Découvrez PRO IA SALES" data-en="Discover PRO IA SALES">Découvrez PRO IA SALES</h2>
<div class="chat">
<h3>🤖 PRO IA SALES</h3>
<div id="messages">
<div class="msg" data-fr="Bonjour ! Bienvenue chez PRO IA AGENCY. Comment pouvons-nous vous aider ?" data-en="Hello! Welcome to PRO IA AGENCY. How can we help you?">Bonjour ! Bienvenue chez PRO IA AGENCY. Comment pouvons-nous vous aider ?</div>
</div>
<form class="chat-form" onsubmit="sendMessage(event)">
<input id="question" placeholder="Écrivez votre message..." required>
<button type="submit">Envoyer</button>
</form>
</div>
</section>
</main>

<footer>
<p>© 2026 PRO IA AGENCY — Tous droits réservés.</p>
<p>Innovation pour les entreprises.</p>
</footer>

<script>
let lang="fr";
function toggleLang(){
lang=lang==="fr"?"en":"fr";
document.documentElement.lang=lang;
document.querySelector(".lang").textContent=lang==="fr"?"EN":"FR";
document.querySelectorAll("[data-fr]").forEach(el=>{
el.textContent=el.dataset[lang];
});
document.getElementById("question").placeholder=lang==="fr"?"Écrivez votre message...":"Write your message...";
}
function sendMessage(e){
e.preventDefault();
const input=document.getElementById("question");
const box=document.getElementById("messages");
const q=input.value.trim();
if(!q)return;
const user=document.createElement("div");
user.className="msg user";
user.textContent=q;
box.appendChild(user);
const reply=document.createElement("div");
reply.className="msg";
reply.textContent=lang==="fr"
?"Merci pour votre intérêt pour PRO IA AGENCY ! Notre assistant commercial de démonstration est disponible. Pour une demande précise, contactez notre équipe."
:"Thank you for your interest in PRO IA AGENCY! Our demo sales assistant is available. For a specific request, contact our team.";
box.appendChild(reply);
input.value="";
box.scrollTop=box.scrollHeight;
}
</script>
</body>
</html>
