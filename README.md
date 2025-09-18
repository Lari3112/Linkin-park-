# Linkin-park-
Site sobre a banda de numetal Linkin park 
        <!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Linkin Park - Site Oficial</title>
    <style>
    :root {
        --primary-color: #0d1a2f; /* Azul escuro */
        --secondary-color: #f0f0f0; /* Branco/cinza claro */
        --text-color: #f0f0f0;
        --background-color: #0d1a2f;
        --link-color: #6a95e0;
    }

    body {
        font-family: Arial, sans-serif;
        background-color: var(--background-color);
        color: var(--text-color);
        margin: 0;
        line-height: 1.6;
        transition: background-color 0.3s, color 0.3s;
        font-size: 16px; /* Tamanho da fonte padrão */
    }

    /* Modo de Alto Contraste */
    body.high-contrast {
        --primary-color: #000000;
        --secondary-color: #ffffff;
        --text-color: #ffffff;
        --background-color: #000000;
        --link-color: #ffff00;
    }

    header {
        background-color: var(--primary-color);
        color: var(--secondary-color);
        padding: 1rem 2rem;
        display: flex;
        justify-content: space-between;
        align-items: center;
        border-bottom: 2px solid var(--link-color);
    }

    header h1 {
        margin: 0;
        font-size: 2.5rem;
    }

    .acessibility-buttons {
        display: flex;
        gap: 10px;
    }

    .acessibility-buttons button {
        background-color: var(--secondary-color);
        color: var(--primary-color);
        border: none;
        padding: 8px 12px;
        font-size: 1rem;
        cursor: pointer;
        border-radius: 5px;
        transition: background-color 0.3s, color 0.3s;
    }

    .acessibility-buttons button:hover {
        background-color: var(--link-color);
        color: var(--secondary-color);
    }

    .acessibility-buttons button svg path {
        fill: var(--primary-color);
    }
    body.high-contrast .acessibility-buttons button svg path {
        fill: var(--secondary-color);
    }

    main {
        max-width: 900px;
        margin: 2rem auto;
        padding: 0 20px;
    }

    section {
        background-color: #1a2a43; /* Tom um pouco mais claro */
        padding: 2rem;
        border-radius: 8px;
        margin-bottom: 2rem;
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    }

    h2 {
        color: var(--link-color);
        border-bottom: 2px solid var(--link-color);
        padding-bottom: 0.5rem;
        margin-top: 0;
    }

    p, li {
        font-size: 1rem;
    }

    .band-photo {
        width: 100%;
        height: auto;
        border-radius: 8px;
        margin-bottom: 1.5rem;
    }

    footer {
        background-color: var(--primary-color);
        color: var(--secondary-color);
        text-align: center;
        padding: 1rem;
        margin-top: 2rem;
    }
    </style>
</head>
<body>
    <header>
        <h1>Linkin Park</h1>
        <div class="acessibility-buttons">
            <button id="font-increase">A+</button>
            <button id="font-decrease">A-</button>
            <button id="contrast-toggle" aria-label="Alternar contraste">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M12 2C6.48 2 2 6.48 2 12C2 17.52 6.48 22 12 22V2Z" fill="white" stroke="black" stroke-width="2"/>
                    <path d="M12 2C17.52 2 22 6.48 22 12C22 17.52 17.52 22 12 22V2Z" fill="black" stroke="black" stroke-width="2"/>
                </svg>
            </button>
        </div>
    </header>

    <main>
        <section class="intro-section">
            <img src="images/banda.jpg" alt="Foto da banda Linkin Park" class="band-photo">
            <h2>A História da Banda</h2>
            <p>
                Formada em 1996 em Agoura Hills, Califórnia, o Linkin Park se tornou uma das bandas de rock mais influentes do século XXI. Conhecidos por seu estilo que mistura rock alternativo, nu-metal e eletrônica, eles cativaram milhões de fãs ao redor do mundo. Com álbuns aclamados como "Hybrid Theory" (2000) e "Meteora" (2003), a banda deixou uma marca indelével na música.
            </p>
        </section>

        <section class="discography-section">
            <h2>Discografia Principal</h2>
            <ul>
                <li><strong>Hybrid Theory (2000):</strong> Marcou a estreia da banda com hits como "In the End" e "Crawling".</li>
                <li><strong>Meteora (2003):</strong> Consolidou o sucesso com faixas como "Numb" e "Breaking the Habit".</li>
                <li><strong>Minutes to Midnight (2007):</strong> Apresentou um som mais maduro e experimental.</li>
                <li><strong>A Thousand Suns (2010):</strong> Um álbum conceitual que se destacou pela abordagem eletrônica.</li>
            </ul>
        </section>
    </main>

    <footer>
        <p>&copy; 2024 Linkin Park Site. Todos os direitos reservados.</p>
    </footer>

    <script>
    document.addEventListener('DOMContentLoaded', () => {
        const fontIncreaseButton = document.getElementById('font-increase');
        const fontDecreaseButton = document.getElementById('font-decrease');
        const contrastToggleButton = document.getElementById('contrast-toggle');
        const body = document.body;

        // Função para ajustar o tamanho da fonte
        function adjustFontSize(change) {
            const currentSize = parseFloat(getComputedStyle(body).fontSize);
            const newSize = currentSize + change;
            if (newSize >= 12 && newSize <= 24) { // Limita o tamanho para não ficar muito pequeno ou grande
                body.style.fontSize = `${newSize}px`;
            }
        }

        // Eventos de clique para os botões de fonte
        fontIncreaseButton.addEventListener('click', () => {
            adjustFontSize(1);
        });

        fontDecreaseButton.addEventListener('click', () => {
            adjustFontSize(-1);
        });

        // Evento de clique para o botão de contraste
        contrastToggleButton.addEventListener('click', () => {
            body.classList.toggle('high-contrast');
        });
    });
    </script>
</body>
</html>

