<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blog Gamer do Matheus</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>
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

    <main>
        <!-- INÍCIO -->
        <section id="inicio">
            <h2>Bem-vindo ao Vlog Gamer do Matheus</h2>

            <img src="img/matheus-avatar.png" alt="Avatar do Matheus Gamer" width="250">

            <p>Aqui você encontra gameplay, notícias, reviews e tudo sobre o universo gamer!</p>
        </section>

        <!-- REVIEWS -->
        <section id="reviews">
            <h2>Últimos Reviews</h2>

            <article>
                <h3>Review: God of War Ragnarök</h3>
                <p>Matheus analisa uma das maiores obras da nova geração…</p>
            </article>

            <article>
                <h3>Review: GTA VI – O que esperar?</h3>
                <p>Rumores, gráficos e novidades que podem mudar tudo.</p>
            </article>
        </section>

        <!-- ASIDE -->
        <aside>
            <h2>Dicas do Matheus</h2>
            <p>🎮 Jogos baratos da semana</p>
            <p>🔥 Lançamentos imperdíveis</p>
        </aside>

        <!-- VIDEOS -->
        <section id="videos">
            <h2>Vídeos do Matheus</h2>
            <p>Em breve: clipes de gameplay e highlights!</p>
        </section>
    </main>

    <!-- RODAPÉ -->
    <footer id="contato">
        <p>Blog Gamer do Matheus © 2025</p>
        <p>Email: matheusgamer@example.com</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
/* ===== ESTILO GERAL ===== */
body {
    font-family: Arial, sans-serif;
    background-color: #0b0b0b;
    color: white;
    margin: 0;
    padding: 0;
}

/* ===== CABEÇALHO ===== */
header {
    text-align: center;
    background: #111;
    padding: 20px;
    border-bottom: 3px solid #00eaff;
}

header h1 {
    color: #00eaff;
    text-shadow: 0 0 10px #00eaff;
}

/* ===== MENU ===== */
nav ul {
    list-style: none;
    display: flex;
    justify-content: center;
    gap: 25px;
    padding: 0;
}

nav a {
    color: #00eaff;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

nav a:hover {
    color: white;
    text-shadow: 0 0 10px #00eaff;
}

/* ===== SEÇÕES ===== */
main {
    max-width: 900px;
    margin: auto;
    padding: 20px;
}

section {
    margin-bottom: 40px;
}

h2 {
    color: #00eaff;
    border-left: 5px solid #00eaff;
    padding-left: 10px;
}

/* ===== ARTIGOS ===== */
article {
    background: #111;
    padding: 15px;
    border-left: 3px solid #00eaff;
    margin-bottom: 15px;
    border-radius: 6px;
}

/* ===== ASIDE ===== */
aside {
    background: #181818;
    padding: 20px;
    border: 2px solid #00eaff;
    border-radius: 8px;
}

/* ===== RODAPÉ ===== */
footer {
    background: #111;
    text-align: center;
    padding: 20px;
    border-top: 3px solid #00eaff;
}

/* ===== RESPONSIVIDADE ===== */
@media (max-width: 600px) {
    nav ul {
        flex-direction: column;
    }
}
// Animação suave ao carregar
window.addEventListener('load', () => {
    document.body.style.opacity = "1";
});
document.body.style.opacity = "0";
document.body.style.transition = "1s";

// Rolagem suave no menu
document.querySelectorAll('nav a').forEach(link => {
    link.addEventListener('click', (e) => {
        e.preventDefault();
        document.querySelector(link.getAttribute('href'))
            .scrollIntoView({ behavior: 'smooth' });
    });
});

// Sistema de likes para artigos
document.querySelectorAll("article").forEach((article) => {
    let likes = 0;

    const botao = document.createElement("button");
    botao.textContent = "👍 Curtir";
    botao.style.marginTop = "10px";

    const contador = document.createElement("span");
    contador.textContent = " 0 curtidas";

    botao.addEventListener("click", () => {
        likes++;
        contador.textContent = ` ${likes} curtidas`;
    });

    article.appendChild(botao);
    article.appendChild(contador);
});

// Botão Dark Mode
const darkButton = document.createElement("button");
darkButton.textContent = "🌙 Dark Mode";
darkButton.style.position = "fixed";
darkButton.style.bottom = "20px";
darkButton.style.right = "20px";
darkButton.style.padding = "10px";
darkButton.style.background = "#00eaff";
darkButton.style.color = "#000";
darkButton.style.fontWeight = "bold";
darkButton.style.border = "none";
darkButton.style.cursor = "pointer";
darkButton.style.borderRadius = "6px";

document.body.appendChild(darkButton);

let dark = false;

darkButton.addEventListener("click", () => {
    dark = !dark;
    if (dark) {
        document.body.style.background = "#ffffff";
        document.body.style.color = "#000000";
        darkButton.textContent = "☀️ Light Mode";
    } else {
        document.body.style.background = "#0b0b0b";
        document.body.style.color = "#ffffff";
        darkButton.textContent = "🌙 Dark Mode";
    }
});

// Mensagem no console
console.log("🔥 Blog Gamer do Matheus carregado! 🔥");
