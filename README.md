# 42-mates-studio<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mates 42 Mendillori - Minecraft 1.12.2</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="top-header">
        <div class="header-left">
            <span class="site-name">Mates 42 Mendillori</span>
        </div>
        <div class="header-right">
            <button class="search-icon">🔍</button>
        </div>
    </header>

    <div class="wrapper">
        <aside class="sidebar">
            <nav class="main-nav">
                <ul>
                    <li><a href="#">Página principal</a></li>
                    <li><a href="#">3D Rail</a></li>
                    <li><a href="#">A bit new</a></li>
                    <li><a href="#">A dance of fire and ice</a></li>
                    <li><a href="#">A small world</a></li>
                    <li><a href="#">Agar.io</a></li>
                    <li><a href="#">Among Us</a></li>
                    <li class="active"><a href="#">Minecraft 1.12.2</a></li>
                    <li><a href="#">Slope</a></li>
                    <li><a href="#">Tetris</a></li>
                </ul>
            </nav>
        </aside>

        <main class="content-area">
            <article class="post">
                <h1 class="page-title">Minecraft 1.12.2</h1>
                
                <div class="game-container">
                    <div class="embed-placeholder">
                        <p>Contenido incrustado de Minecraft</p>
                        <span>(Aquí es donde se vería el juego)</span>
                    </div>
                </div>

                <div class="page-footer-info">
                    <p>Subpágina (1): <a href="#">Minecraft Original</a></p>
                </div>
            </article>
        </main>
    </div>

</body>
</html>/* Estilos Generales */
body {
    margin: 0;
    font-family: 'Roboto', Arial, sans-serif;
    background-color: #ffffff;
    color: #3c4043;
    display: flex;
    flex-direction: column;
    height: 100vh;
}

/* Header Estilo Google */
.top-header {
    height: 64px;
    padding: 0 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid #e0e0e0;
    position: sticky;
    top: 0;
    background: #fff;
    z-index: 100;
}

.site-name {
    font-size: 1.25rem;
    color: #5f6368;
}

/* Layout Principal */
.wrapper {
    display: flex;
    flex: 1;
    overflow: hidden;
}

/* Sidebar (Navegación lateral) */
.sidebar {
    width: 260px;
    background-color: #fff;
    border-right: 1px solid #e0e0e0;
    overflow-y: auto;
    padding: 15px 0;
}

.main-nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
}

.main-nav li a {
    display: block;
    padding: 12px 24px;
    color: #3c4043;
    text-decoration: none;
    font-size: 14px;
}

.main-nav li a:hover {
    background-color: #f1f3f4;
}

.main-nav li.active {
    background-color: #e8f0fe;
}

.main-nav li.active a {
    color: #1967d2;
    font-weight: 500;
}

/* Área de Juego / Contenido */
.content-area {
    flex: 1;
    overflow-y: auto;
    padding: 40px;
}

.post {
    max-width: 900px;
    margin: 0 auto;
}

.page-title {
    font-size: 2.5rem;
    font-weight: 400;
    margin-bottom: 20px;
    color: #202124;
}

.game-container {
    width: 100%;
    background-color: #202124;
    border-radius: 8px;
    aspect-ratio: 16 / 9;
    display: flex;
    justify-content: center;
    align-items: center;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

.embed-placeholder {
    color: #9aa0a6;
    text-align: center;
}

.page-footer-info {
    margin-top: 30px;
    padding-top: 20px;
    border-top: 1px solid #eee;
    font-size: 0.9rem;
}

/* Mobile Responsive */
@media (max-width: 768px) {
    .wrapper { flex-direction: column; }
    .sidebar { width: 100%; height: 200px; border-right: none; border-bottom: 1px solid #e0e0e0; }
}
