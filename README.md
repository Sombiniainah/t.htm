<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>StudentHub</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: 'Segoe UI', sans-serif;
}

body{
    background:#f5f7fa;
}

/* HEADER */
header{
    background:#1e3a8a;
    color:white;
    padding:15px 50px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

header h1{
    font-size:24px;
}

nav a{
    color:white;
    text-decoration:none;
    margin-left:20px;
    font-weight:500;
}

nav a:hover{
    color:#38bdf8;
}

/* HERO */
.hero{
    text-align:center;
    padding:80px 20px;
    background:linear-gradient(to right, #1e3a8a, #2563eb);
    color:white;
}

.hero h2{
    font-size:40px;
    margin-bottom:20px;
}

.hero p{
    font-size:18px;
    margin-bottom:30px;
}

.btn{
    background:white;
    color:#1e3a8a;
    padding:12px 25px;
    border:none;
    border-radius:30px;
    font-weight:bold;
    cursor:pointer;
}

.btn:hover{
    background:#e0e7ff;
}

/* SECTIONS */
.section{
    padding:60px 20px;
    text-align:center;
}

.section h3{
    font-size:28px;
    margin-bottom:40px;
}

/* CARDS */
.cards{
    display:flex;
    justify-content:center;
    gap:30px;
    flex-wrap:wrap;
}

.card{
    background:white;
    width:280px;
    padding:25px;
    border-radius:15px;
    box-shadow:0 6px 15px rgba(0,0,0,0.1);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-10px);
}

.card h4{
    margin-bottom:15px;
    color:#1e3a8a;
}

/* FOOTER */
footer{
    background:#0f172a;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:50px;
}

/* RESPONSIVE */
@media(max-width:768px){
    header{
        flex-direction:column;
    }

    nav{
        margin-top:10px;
    }

    .hero h2{
        font-size:28px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🎓 StudentHub</h1>
    <nav>
        <a href="#">Accueil</a>
        <a href="#">Cours</a>
        <a href="#">Forum</a>
        <a href="#">Contact</a>
    </nav>
</header>

<section class="hero">
    <h2>Bienvenue sur StudentHub</h2>
    <p>Plateforme dédiée aux étudiants pour apprendre, partager et réussir.</p>
    <button class="btn">Commencer</button>
</section>

<section class="section">
    <h3>Nos Services</h3>
    <div class="cards">
        <div class="card">
            <h4>📚 Cours en ligne</h4>
            <p>Accès à des ressources pédagogiques modernes.</p>
        </div>

        <div class="card">
            <h4>💬 Forum Étudiant</h4>
            <p>Échange et entraide entre étudiants.</p>
        </div>

        <div class="card">
            <h4>📝 Examens & Quiz</h4>
            <p>Préparez vos examens avec des tests interactifs.</p>
        </div>
    </div>
</section>

<footer>
    <p>© 2026 StudentHub - Tous droits réservés</p>
</footer>

</body>
</html
