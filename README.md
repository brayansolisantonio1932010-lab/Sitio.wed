<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8"> <!-- Codificación de caracteres -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- Adaptación a móviles -->
    <meta name="description" content="Ejemplo de estructura básica de una página web en HTML5">
    <title>Mi Página Web</title>
    <!-- Enlace a hoja de estilos externa -->
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Encabezado principal -->
    <header>
        <h1>Bienvenido a mi página</h1>
        <nav>
            <ul>
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#sobre">Sobre mí</a></li>
                <li><a href="#contacto">Contacto</a></li>
            </ul>
        </nav>
    </header>

    <!-- Contenido principal -->
    <main>
        <section id="inicio">
            <h2>Inicio</h2>
            <p>Este es el contenido de la sección de inicio.</p>
        </section>

        <section id="sobre">
            <h2>Sobre mí</h2>
 <p><strong>Texto importante</strong> y <em>texto enfatizado</em>.</p>
    <p style="color: red;">Texto rojo</p>
    <p style="color: green; font-size: 20px;">Texto verde y grande</p>
    <p style="background-color: yellow;">Texto con fondo amarillo</p>
    <p><mark>Texto resaltado</mark></p>
            <p>Aquí puedes escribir información sobre ti o tu proyecto.</p>
        </section>
    </main>

    <!-- Barra lateral opcional -->
    <aside>
        <h3>Noticias</h3>
        <p>Últimas novedades y actualizaciones.</p>
    </aside>

    <!-- Pie de página -->
    <footer>
        <p>&copy; 2026 Mi Página Web. Todos los derechos reservados.</p>
    </footer>

    <!-- Scripts opcionales -->
    <script src="script.js"></script>
</body>
</html>
