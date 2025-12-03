<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blog Gamer do Matheus</title>
</head>
<body>
    <!-- Cabeçalho -->
    <header>
        <h1>Blog Gamer do Matheus</h1>
        <nav>
            <ul>
                <li><a href="#inicio">Início</a></li>
                <li><a href="#reviews">Reviews</a></li>
                <li><a href="#videos">Vídeos</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
        </nav>
    </header>

    <!-- Conteúdo principal -->
    <main>
        <!-- Seção inicial -->
        <section id="inicio">
            <h2>Bem-vindo ao Blog Gamer do Matheus</h2>
            <img src="img/matheus-avatar.png" alt="Avatar do Matheus jogando videogame" width="250">
            <p>Olá! Aqui você encontra notícias, gameplay e análises do mundo dos games!</p>
        </section>

        <!-- Seção de reviews -->
        <section id="reviews">
            <h2>Últimos Reviews</h2>
            <article>
                <h3>Review: God of War Ragnarök</h3>
                <p>Matheus analisa uma das maiores obras da nova geração, trazendo todos os detalhes e impressões do gameplay.</p>
            </article>
            <article>
                <h3>Review: GTA VI – O que esperar?</h3>
                <p>Análise completa dos rumores, gráficos e novidades do próximo grande título da franquia GTA.</p>
            </article>
        </section>

        <!-- Aside com dicas do Matheus -->
        <aside>
            <h2>Dicas do Matheus</h2>
            <p>🎮 Jogos baratos da semana</p>
            <p>🔥 Lançamentos imperdíveis</p>
            <p>💡 Estratégias para subir de nível rápido</p>
        </aside>

        <!-- Seção de vídeos -->
        <section id="videos">
            <h2>Vídeos do Matheus</h2>
            <p>Em breve: clipes de gameplay, highlights e tutoriais exclusivos!</p>
        </section>
    </main>

    <!-- Rodapé -->
    <footer id="contato">
        <p>Blog Gamer do Matheus © 2025</p>
        <p>Contato: matheusgamer@example.com</p>
    </footer>
</body>
</html>
/* ====== ESTILO GERAL ====== */
body {
    font-family: Arial, Helvetica, sans-serif;
    background-color: #0a0a0a;
    color: #fff;
    margin: 0;
    padding: 0;
}

/* ====== CABEÇALHO ====== */
header {
    background-color: #111;
    padding: 20px;
    text-align: center;
    border-bottom: 3px solid #00eaff;
}

header h1 {
    font-size: 2.5rem;
    color: #00eaff;
    text-shadow: 0 0 10px #00eaff;
}

/* ====== MENU ====== */
nav ul {
    list-style: none;
    padding: 0;
    margin: 15px 0 0 0;
    display: flex;
    justify-content: center;
    gap: 25px;
}

nav a {
    text-decoration: none;
    color: #00eaff;
    font-weight: bold;
    transition: 0.3s;
}

nav a:hover {
    color: #fff;
    text-shadow: 0 0 10px #00eaff;
}

/* ====== CONTEÚDO PRINCIPAL ====== */
main {
    max-width: 900px;
    margin: 20px auto;
    padding: 20px;
}

/* ====== SEÇÕES ====== */
section {
    margin-bottom: 40px;
}

h2 {
    color: #00eaff;
    border-left: 5px solid #00eaff;
    padding-left: 10px;
}

/* ====== REVIEWS ====== */
article {
    background-color: #111;
    padding: 15px;
    border-left: 4px solid #00eaff;
    margin-bottom: 15px;
    border-radius: 5px;
}

article h3 {
    color: #00eaff;
}

/* ====== ASIDE ====== */
aside {
    background-color: #181818;
    padding: 20px;
    border: 2px solid #00eaff;
    border-radius: 8px;
    margin-bottom: 40px;
}

/* ====== IMAGENS ====== */
img {
    display: block;
    margin: 15px 0;
    border-radius: 8px;
    max-width: 100%;
}

/* ====== RODAPÉ ====== */
footer {
    background-color: #111;
    text-align: center;
    padding: 20px;
    border-top: 3px solid #00eaff;
}

/* ====== RESPONSIVIDADE ====== */
@media (max-width: 600px) {
    header h1 {
        font-size: 1.8rem;
    }

    nav ul {
        flex-direction: column;
        gap: 10px;
    }
}
