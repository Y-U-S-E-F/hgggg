# hgggg
soy unn g
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inserción Sociolaboral - Portal Ento</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Inserción Sociolaboral</h1>
        <nav>
            <ul>
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#actividades">Actividades</a></li>
                <li><a href="#inscripcion">Inscripción</a></li>
                <li><a href="#contacto">Contacto</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="inicio">
            <h2>Bienvenido al Programa de Inserción Sociolaboral</h2>
            <p>En Portal Ento, nos comprometemos a facilitar la inserción sociolaboral de personas con discapacidad.</p>
        </section>

        <section id="actividades">
            <h2>Actividades Disponibles</h2>
            <div class="actividad">
                <h3>Actividades de Adquisición de Habilidades</h3>
                <ul>
                    <li>Programas de capacitación profesional</li>
                    <li>Cursos de habilidades blandas</li>
                    <li>Prácticas laborales simuladas</li>
                </ul>
            </div>
            <div class="actividad">
                <h3>Apoyo Psicosocial</h3>
                <ul>
                    <li>Talleres de autoestima</li>
                    <li>Ayuda psicológica individual</li>
                    <li>Apoyo familiar</li>
                </ul>
            </div>
        </section>

        <section id="inscripcion">
            <h2>Formulario de Inscripción</h2>
            <form id="formulario-inscripcion">
                <input type="text" id="nombre" placeholder="Nombre completo" required>
                <input type="email" id="email" placeholder="Correo electrónico" required>
                <select id="discapacidad" required>
                    <option value="">Selecciona tu discapacidad</option>
                    <option value="visual">Visual</option>
                    <option value="auditiva">Auditiva</option>
                    <option value="motriz">Motriz</option>
                    <option value="intelectual">Intelectual</option>
                </select>
                <textarea id="descripcion" placeholder="Descripción de tus necesidades"></textarea>
                <button type="submit">Enviar solicitud</button>
            </form>
        </section>

        <section id="contacto">
            <h2>Contacto</h2>
            <p>Para más información:</p>
            <ul>
                <li>Email: info@ento.es</li>
                <li>Teléfono: 911 234 567</li>
                <li>Dirección: C/ Ejemplo, 123, Madrid</li>
            </ul>
        </section>
    </main>

    <script src="script.js"></script>
</body>
</html>
