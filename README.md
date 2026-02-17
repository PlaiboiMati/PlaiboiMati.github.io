<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fepack - Soluciones de Embalaje Agrícola | Cartonera Profesional</title>
    <style>
        :root {
            /* Paleta de Colores Naturales y Sobrios */
            --primary-green: #2E5A33; /* Verde bosque oscuro - Profesional y serio */
            --secondary-green: #5D8A61; /* Verde medio - Natural */
            --light-green: #E8F5E9; /* Verde muy claro - Fondo limpio */
            --accent-green: #4CAF50; /* Verde vivo - Llamadas a la acción */
            --text-dark: #1A1A1A; /* Texto principal */
            --text-gray: #555555; /* Texto secundario */
            --white: #FFFFFF;
            --cardboard: #D7C4A1; /* Tono cartón sutil para detalles */
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Roboto', 'Helvetica Neue', sans-serif;
            line-height: 1.6;
            color: var(--text-dark);
            background-color: var(--white);
        }

        /* Tipografía y Elementos Generales */
        h1, h2, h3 {
            font-weight: 600;
            line-height: 1.3;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .btn {
            display: inline-block;
            padding: 12px 30px;
            background-color: var(--primary-green);
            color: var(--white);
            border-radius: 4px;
            font-weight: 500;
            transition: background-color 0.3s ease;
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }

        .btn:hover {
            background-color: var(--secondary-green);
        }

        .btn-outline {
            background-color: transparent;
            border: 2px solid var(--primary-green);
            color: var(--primary-green);
        }

        .btn-outline:hover {
            background-color: var(--primary-green);
            color: var(--white);
        }

        /* Header */
        header {
            background-color: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 110px;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-green);
            text-transform: uppercase;
            letter-spacing: 1px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            width: 30px;
            height: 30px;
            background-color: var(--primary-green); /* Placeholder para logo */
            border-radius: 4px;
        }

        .nav-links {
            display: flex;
            gap: 30px;
        }

        .nav-links a {
            font-weight: 500;
            color: var(--text-gray);
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary-green);
        }

        /* Hero Section */
        .hero {
            background-color: var(--light-green);
            padding: 80px 0;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .hero-text h1 {
            font-size: 3rem;
            color: var(--primary-green);
            margin-bottom: 20px;
        }

        .hero-text p {
            font-size: 1.2rem;
            color: var(--text-gray);
            margin-bottom: 30px;
            max-width: 500px;
        }

        .hero-image-placeholder {
            width: 100%;
            height: 400px;
            background-color: #C8E6C9; /* Verde muy suave */
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-green);
            font-weight: 500;
            border: 2px dashed var(--secondary-green);
        }

        /* Sobre Nosotros / Especialidad */
        .specialty {
            padding: 80px 0;
        }

        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-header h2 {
            font-size: 2.5rem;
            color: var(--primary-green);
            margin-bottom: 15px;
        }

        .section-header p {
            color: var(--text-gray);
            max-width: 700px;
            margin: 0 auto;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }

        .feature-card {
            padding: 30px;
            border-radius: 8px;
            background-color: var(--white);
            border: 1px solid #eee;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
            border-color: var(--secondary-green);
        }

        .feature-icon {
            font-size: 2rem;
            margin-bottom: 20px;
            color: var(--primary-green);
        }

        .feature-card h3 {
            margin-bottom: 15px;
            color: var(--text-dark);
        }

        .feature-card p {
            color: var(--text-gray);
            font-size: 0.95rem;
        }

        /* Servicios / Productos */
        .products {
            background-color: var(--light-green);
            padding: 80px 0;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .product-card {
            background: var(--white);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .product-img {
            height: 200px;
            background-color: #ddd;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #777;
        }

        .product-info {
            padding: 25px;
        }

        .product-info h3 {
            margin-bottom: 10px;
            color: var(--primary-green);
        }

        /* Contacto */
        .contact {
            padding: 80px 0;
        }

        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
        }

        .contact-info h3 {
            color: var(--primary-green);
            margin-bottom: 20px;
            font-size: 1.8rem;
        }

        .contact-details {
            margin-top: 30px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
            color: var(--text-gray);
        }

        .contact-form {
            background-color: var(--white);
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            border: 1px solid #eee;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--text-dark);
            font-weight: 500;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-family: inherit;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary-green);
        }

        /* Footer */
        footer {
            background-color: var(--primary-green);
            color: var(--white);
            padding: 40px 0;
            text-align: center;
        }

        .footer-content p {
            opacity: 0.8;
            font-size: 0.9rem;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .hero-content, .contact-container {
                grid-template-columns: 1fr;
            }
            .product-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none; /* Simplificado para boceto */
            }
            .product-grid {
                grid-template-columns: 1fr;
            }
            .hero-text h1 {
                font-size: 2.5rem;
            }
        }
    </style>
</head>
<body>

    <!-- Navegación -->
    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <img src="logo-transparent.png" alt="Fepack Logo" style="height: 85px;">
                </div>
                <ul class="nav-links">
                    <li><a href="#inicio">Inicio</a></li>
                    <li><a href="#nosotros">Nosotros</a></li>
                    <li><a href="#soluciones">Soluciones Agrícolas</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
                <a href="#contacto" class="btn">Solicitar Cotización</a>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>Protección Segura para su Exportación Frutícola</h1>
                    <p>Especialistas en la fabricación de cajas de cartón corrugado de alta resistencia. Garantizamos que su producto llegue impecable a su destino internacional.</p>
                    <div style="display: flex; gap: 15px;">
                        <a href="#contacto" class="btn">Contáctenos</a>
                        <a href="#soluciones" class="btn btn-outline">Ver Productos</a>
                    </div>
                </div>
                <div class="hero-image-placeholder">
                    [Imagen Principal: Cajas con fruta fresca en packing]
                </div>
            </div>
        </div>
    </section>

    <!-- Por Qué Elegirnos -->
    <section id="nosotros" class="specialty">
        <div class="container">
            <div class="section-header">
                <h2>Excelencia en Cada Caja</h2>
                <p>Entendemos las exigencias del mercado exportador. Nuestro cartón está diseñado para soportar cadenas de frío y largos trayectos.</p>
            </div>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">🛡️</div>
                    <h3>Alta Resistencia</h3>
                    <p>Cartón corrugado de doble y triple pared diseñado para soportar el apilamiento y proteger la integridad de la fruta.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">❄️</div>
                    <h3>Resistente a la Humedad</h3>
                    <p>Tratamientos especiales para mantener la estructura de la caja en condiciones de refrigeración y alta humedad.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🌿</div>
                    <h3>Sostenibilidad</h3>
                    <p>Materiales 100% reciclables y procesos de fabricación respetuosos con el medio ambiente.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Productos -->
    <section id="soluciones" class="products">
        <div class="container">
            <div class="section-header">
                <h2>Soluciones de Empaque</h2>
            </div>
            <div class="product-grid">
                <div class="product-card">
                    <div class="product-img">[Imagen Caja Cerezas]</div>
                    <div class="product-info">
                        <h3>Cajas para Cerezas</h3>
                        <p>Diseños optimizados para la ventilación y protección de frutas delicadas. Formatos 2.5kg y 5kg.</p>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-img">[Imagen Caja Manzanas]</div>
                    <div class="product-info">
                        <h3>Cajas Telescópicas</h3>
                        <p>Ideales para manzanas, peras y cítricos. Máxima resistencia al apilamiento vertical.</p>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-img">[Imagen Bandejas]</div>
                    <div class="product-info">
                        <h3>Bandejas Autoarmables</h3>
                        <p>Eficiencia en línea de empaque. Perfectas para berries y uvas de mesa.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contacto -->
    <section id="contacto" class="contact">
        <div class="container">
            <div class="contact-container">
                <div class="contact-info">
                    <h3>Hablemos de su Proyecto</h3>
                    <p>Estamos listos para ser su aliado estratégico en la exportación. Déjenos sus datos y un asesor especializado le contactará a la brevedad.</p>
                    
                    <div class="contact-details">
                        <div class="contact-item">
                            <span>📍</span>
                            <span>[Dirección de la Planta Industrial]</span>
                        </div>
                        <div class="contact-item">
                            <span>📞</span>
                            <span>+56 9 1234 5678</span>
                        </div>
                        <div class="contact-item">
                            <span>✉️</span>
                            <span>ventas@suempresa.com</span>
                        </div>
                    </div>
                </div>
                <form class="contact-form" onsubmit="event.preventDefault(); alert('Mensaje enviado (Simulación). Gracias por contactarnos.');">
                    <div class="form-group">
                        <label for="nombre">Nombre Completo</label>
                        <input type="text" id="nombre" placeholder="Ej: Juan Pérez">
                    </div>
                    <div class="form-group">
                        <label for="empresa">Empresa</label>
                        <input type="text" id="empresa" placeholder="Ej: Agrícola del Sur SpA">
                    </div>
                    <div class="form-group">
                        <label for="email">Correo Electrónico</label>
                        <input type="email" id="email" placeholder="nombre@empresa.com">
                    </div>
                    <div class="form-group">
                        <label for="mensaje">Mensaje</label>
                        <textarea id="mensaje" rows="4" placeholder="Cuéntenos qué tipo de cajas necesita..."></textarea>
                    </div>
                    <button type="submit" class="btn" style="width: 100%">Enviar Solicitud</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container footer-content">
            <p>&copy; 2024 Fepack. Todos los derechos reservados. Expertos en Cartón Corrugado.</p>
        </div>
    </footer>

</body>
</html>
