<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>COBOT 2.0 - De Venezuela al Mundo</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary-color: #1a3a8f;
            --secondary-color: #e63946;
            --accent-color: #2a9d8f;
            --light-color: #f8f9fa;
            --dark-color: #212529;
            --gray-color: #6c757d;
        }
        
        body {
            background-color: #f5f7ff;
            color: var(--dark-color);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.9)), url('https://images.unsplash.com/photo-1577083552431-6e5fd01988b9?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 80px 0 60px;
            text-align: center;
        }
        
        .logo {
            font-size: 2.8rem;
            font-weight: 800;
            margin-bottom: 10px;
            color: white;
        }
        
        .logo span {
            color: var(--secondary-color);
        }
        
        .tagline {
            font-size: 1.4rem;
            font-weight: 300;
            margin-bottom: 30px;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .contact-header {
            background-color: rgba(255, 255, 255, 0.15);
            display: inline-block;
            padding: 12px 25px;
            border-radius: 30px;
            margin-top: 20px;
            font-size: 1.1rem;
        }
        
        .contact-header a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            transition: color 0.3s;
        }
        
        .contact-header a:hover {
            color: var(--secondary-color);
        }
        
        .contact-header i {
            margin-right: 8px;
        }
        
        .presenters {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 30px;
        }
        
        .presenter {
            background-color: rgba(255, 255, 255, 0.1);
            padding: 15px 25px;
            border-radius: 8px;
            font-weight: 500;
        }
        
        /* Section Styles */
        section {
            padding: 80px 0;
        }
        
        .section-title {
            font-size: 2.2rem;
            color: var(--primary-color);
            margin-bottom: 40px;
            position: relative;
            padding-bottom: 15px;
        }
        
        .section-title:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 80px;
            height: 4px;
            background-color: var(--secondary-color);
        }
        
        .section-subtitle {
            font-size: 1.6rem;
            color: var(--dark-color);
            margin-bottom: 30px;
        }
        
        .highlight {
            color: var(--secondary-color);
            font-weight: 700;
        }
        
        /* Problem Section */
        .problem-section {
            background-color: white;
        }
        
        .problem-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .problem-card {
            background-color: var(--light-color);
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease;
        }
        
        .problem-card:hover {
            transform: translateY(-5px);
        }
        
        .problem-card h3 {
            color: var(--primary-color);
            margin-bottom: 15px;
            font-size: 1.4rem;
        }
        
        .problem-stats {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 20px;
        }
        
        .stat {
            background-color: white;
            padding: 10px 15px;
            border-radius: 6px;
            font-weight: 700;
            color: var(--secondary-color);
            box-shadow: 0 3px 6px rgba(0, 0, 0, 0.05);
        }
        
        /* Solution Section */
        .solution-section {
            background-color: #f0f7ff;
        }
        
        .solution-hero {
            text-align: center;
            max-width: 800px;
            margin: 0 auto 60px;
        }
        
        .solution-hero h2 {
            font-size: 2.8rem;
            color: var(--primary-color);
            margin-bottom: 20px;
        }
        
        .solution-features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .feature-card {
            background-color: white;
            border-radius: 10px;
            padding: 25px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .feature-icon {
            font-size: 2.5rem;
            color: var(--accent-color);
            margin-bottom: 20px;
        }
        
        .feature-card h3 {
            color: var(--primary-color);
            margin-bottom: 15px;
        }
        
        .price-tag {
            background-color: var(--secondary-color);
            color: white;
            font-weight: 800;
            font-size: 1.8rem;
            padding: 10px 20px;
            border-radius: 30px;
            display: inline-block;
            margin-top: 15px;
        }
        
        /* Architecture Section */
        .architecture-section {
            background-color: white;
        }
        
        .comparison-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 40px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            border-radius: 10px;
            overflow: hidden;
        }
        
        .comparison-table th, .comparison-table td {
            padding: 20px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }
        
        .comparison-table th {
            background-color: var(--primary-color);
            color: white;
            font-weight: 600;
        }
        
        .comparison-table tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        
        .comparison-table .cobot-cell {
            background-color: rgba(42, 157, 143, 0.1);
            font-weight: 700;
            color: var(--accent-color);
        }
        
        .savings-badge {
            background-color: var(--secondary-color);
            color: white;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 700;
            margin-left: 10px;
        }
        
        /* Business Model Section */
        .business-section {
            background-color: #f0f7ff;
        }
        
        .revenue-model {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .revenue-card {
            background-color: white;
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .revenue-card h3 {
            color: var(--primary-color);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .revenue-card i {
            color: var(--accent-color);
        }
        
        /* Roadmap Section */
        .roadmap-section {
            background-color: white;
        }
        
        .roadmap-container {
            position: relative;
            max-width: 1000px;
            margin: 60px auto 0;
        }
        
        .roadmap-container:before {
            content: '';
            position: absolute;
            top: 0;
            left: 50px;
            width: 4px;
            height: 100%;
            background-color: var(--accent-color);
        }
        
        .roadmap-phase {
            position: relative;
            margin-bottom: 50px;
            padding-left: 100px;
        }
        
        .phase-marker {
            position: absolute;
            left: 40px;
            top: 0;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background-color: var(--secondary-color);
            border: 4px solid white;
            box-shadow: 0 0 0 3px var(--secondary-color);
        }
        
        .phase-content {
            background-color: #f8f9fa;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.05);
        }
        
        .phase-title {
            color: var(--primary-color);
            font-size: 1.4rem;
            margin-bottom: 10px;
        }
        
        /* Impact Section */
        .impact-section {
            background-color: #f0f7ff;
        }
        
        .impact-stats {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 30px;
            margin-top: 40px;
        }
        
        .impact-stat {
            text-align: center;
            padding: 25px;
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            min-width: 200px;
        }
        
        .stat-number {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--secondary-color);
            margin-bottom: 10px;
        }
        
        .stat-label {
            color: var(--dark-color);
            font-weight: 600;
        }
        
        /* Call to Action */
        .cta-section {
            background: linear-gradient(rgba(26, 58, 143, 0.9), rgba(26, 58, 143, 0.95)), url('https://images.unsplash.com/photo-1513475382585-d06e58bcb0e0?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 100px 0;
        }
        
        .cta-title {
            font-size: 2.5rem;
            margin-bottom: 30px;
        }
        
        .cta-subtitle {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 40px;
            opacity: 0.9;
        }
        
        .contact-cta {
            background-color: rgba(255, 255, 255, 0.2);
            padding: 25px;
            border-radius: 10px;
            max-width: 600px;
            margin: 40px auto;
            backdrop-filter: blur(5px);
        }
        
        .contact-cta h3 {
            margin-bottom: 20px;
            font-size: 1.5rem;
        }
        
        .contact-info {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 30px;
            margin-top: 20px;
        }
        
        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.1rem;
        }
        
        .contact-item i {
            color: var(--secondary-color);
            font-size: 1.3rem;
        }
        
        .contact-item a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .contact-item a:hover {
            color: var(--secondary-color);
        }
        
        .allies-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .ally-card {
            background-color: rgba(255, 255, 255, 0.1);
            padding: 25px;
            border-radius: 10px;
            backdrop-filter: blur(5px);
        }
        
        .ally-card h3 {
            margin-bottom: 15px;
            color: white;
        }
        
        /* Footer */
        footer {
            background-color: var(--dark-color);
            color: white;
            padding: 60px 0 30px;
            text-align: center;
        }
        
        .footer-logo {
            font-size: 2rem;
            font-weight: 800;
            margin-bottom: 20px;
            color: white;
        }
        
        .footer-tagline {
            max-width: 600px;
            margin: 0 auto 40px;
            opacity: 0.8;
        }
        
        .key-features {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .key-feature {
            background-color: rgba(255, 255, 255, 0.1);
            padding: 15px 25px;
            border-radius: 30px;
            font-weight: 500;
        }
        
        .footer-contact {
            margin: 30px 0;
            padding: 25px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            max-width: 500px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .footer-contact h3 {
            margin-bottom: 20px;
            color: white;
        }
        
        .footer-contact-links {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 30px;
        }
        
        .footer-contact-link {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .footer-contact-link i {
            color: var(--accent-color);
        }
        
        .footer-contact-link a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-contact-link a:hover {
            color: var(--accent-color);
        }
        
        .copyright {
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            opacity: 0.7;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .section-title {
                font-size: 1.8rem;
            }
            
            .solution-hero h2 {
                font-size: 2rem;
            }
            
            .roadmap-container:before {
                left: 25px;
            }
            
            .roadmap-phase {
                padding-left: 70px;
            }
            
            .phase-marker {
                left: 15px;
            }
            
            .comparison-table {
                font-size: 0.9rem;
            }
            
            .comparison-table th, .comparison-table td {
                padding: 12px 8px;
            }
            
            .contact-header {
                display: block;
                padding: 15px;
            }
            
            .contact-header a {
                display: block;
                margin: 10px 0;
            }
            
            .contact-info {
                flex-direction: column;
                align-items: center;
                gap: 15px;
            }
            
            .footer-contact-links {
                flex-direction: column;
                gap: 15px;
            }
        }
    </style>
</head>
<body>
    <!-- Header / Hero Section -->
    <header>
        <div class="container">
            <h1 class="logo">NeuralPatch <span>COBOT 2.0</span></h1>
            <p class="tagline">De las calles de Caracas al mundo - Tecnología nacida en la crisis, diseñada para la resiliencia global</p>
            
            <div class="contact-header">
                <a href="mailto:neuralpatch@gmail.com">
                    <i class="fas fa-envelope"></i> neuralpatch@gmail.com
                </a>
                <a href="tel:+584122122993">
                    <i class="fas fa-phone"></i> +58 412 212 2993
                </a>
            </div>
            
            <div class="presenters">
                <div class="presenter">Derek Arias</div>
                <div class="presenter">Jose Flores</div>
                <div class="presenter">Jose Sultan</div>
            </div>
        </div>
    </header>

    <!-- Problem Section -->
    <section class="problem-section">
        <div class="container">
            <h2 class="section-title">El Problema</h2>
            <p class="section-subtitle">40,000 kilómetros de abandono: Venezuela como laboratorio de innovación forzada</p>
            
            <div class="problem-grid">
                <div class="problem-card">
                    <h3>Accidentes Viales</h3>
                    <p>916 muertes en 2024 (OVSV), 2,682 accidentes reportados, 48.5% involucran motos</p>
                    <div class="problem-stats">
                        <div class="stat">916 muertes</div>
                        <div class="stat">2,682 accidentes</div>
                        <div class="stat">48.5% motos</div>
                    </div>
                </div>
                
                <div class="problem-card">
                    <h3>Vías Destruidas</h3>
                    <p>40,000 km de vías en estado crítico, baches de 15cm+ en autopistas como Caracas-La Guaira, Petare</p>
                    <div class="problem-stats">
                        <div class="stat">40K km críticos</div>
                        <div class="stat">Baches 15cm+</div>
                    </div>
                </div>
                
                <div class="problem-card">
                    <h3>Apagones</h3>
                    <p>68% ocurren en horas aprovechables, 54,029 fallas solo en enero 2025. Estados críticos: Zulia, Bolívar, Mérida</p>
                    <div class="problem-stats">
                        <div class="stat">54,029 fallas</div>
                        <div class="stat">68% horas útiles</div>
                    </div>
                </div>
                
                <div class="problem-card">
                    <h3>Aislamiento Digital</h3>
                    <p>Solo 27% conectividad durante apagones, 8 de cada 10 sin internet en zonas populares: aislamiento total</p>
                    <div class="problem-stats">
                        <div class="stat">27% conectividad</div>
                        <div class="stat">80% sin internet</div>
                    </div>
                </div>
            </div>
            
            <div style="margin-top: 40px; padding: 20px; background-color: #fff8e1; border-radius: 8px; border-left: 4px solid var(--accent-color);">
                <p><i class="fas fa-quote-left" style="color: var(--accent-color); margin-right: 10px;"></i> 
                <em>"En Petare, los apagones duran 12 horas y los accidentes aumentan cuando la infraestructura falla" — Contexto real, comunidades organizadas</em></p>
                <p style="margin-top: 15px; font-weight: 600;">La crisis como catalizador: La innovación frugal maximiza valor reduciendo costos y repurponiendo materiales. COBOT nace de la necesidad, no de la abundancia.</p>
            </div>
        </div>
    </section>

    <!-- Global Context Section -->
    <section class="solution-section">
        <div class="container">
            <h2 class="section-title">Contexto Global</h2>
            <p class="section-subtitle">No es solo Venezuela: Un problema latinoamericano con alcance mundial</p>
            
            <div class="solution-features">
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-globe-americas"></i>
                    </div>
                    <h3>Haití Post-crisis</h3>
                    <p>Infraestructura cero tras terremoto 2010. Mesh networks salvaron vidas.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-city"></i>
                    </div>
                    <h3>Brasil Favelas</h3>
                    <p>13M personas en favelas sin servicios básicos. Río, São Paulo.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-bolt"></i>
                    </div>
                    <h3>Sudáfrica Load-shedding</h3>
                    <p>Apagones diarios de 12h. Smart cities paralizadas. 167 días/año.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-mountain"></i>
                    </div>
                    <h3>Colombia Zonas rurales</h3>
                    <p>Conectividad cero en áreas remotas. 30% de población sin acceso.</p>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 40px;">
                <div class="stat" style="display: inline-block; font-size: 1.4rem; padding: 15px 30px;">
                    $200,000M Déficit anual en infraestructura (BID) Para cumplir ODS 2030
                </div>
                <p style="margin-top: 20px; font-style: italic; max-width: 800px; margin-left: auto; margin-right: auto;">
                    Insight clave: Las "smart cities" tradicionales fracasan donde no hay electricidad confiable. COBOT funciona sin ella.
                </p>
            </div>
        </div>
    </section>

    <!-- Solution Section -->
    <section class="architecture-section">
        <div class="container">
            <div class="solution-hero">
                <h2>COBOT 2.0: Diseñado en el epicentro</h2>
                <p>Listo para el mundo. Funciona en Petare. Funciona en cualquier lugar.</p>
            </div>
            
            <div class="solution-features">
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-sun"></i>
                    </div>
                    <h3>Autonomía 72h</h3>
                    <p>Panel solar 20W + batería de segunda vida. Olvídate de los apagones. Funciona cuando todo falla.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-wifi"></i>
                    </div>
                    <h3>Red Mesh Sin Internet</h3>
                    <p>LoRaWAN 5km de alcance. Comunicación barrio-a-barrio sin depender de infraestructura centralizada.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-road"></i>
                    </div>
                    <h3>Detección de Baches >15cm</h3>
                    <p>ESP32-CAM con visión artificial local. Sin nube, sin internet. Como los de la autopista Caracas-La Guaira.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-mobile-alt"></i>
                    </div>
                    <h3>Carga Celular Gratis</h3>
                    <p>Servicio público en zonas sin electricidad. USB 5V para emergencias. Empoderamiento ciudadano.</p>
                    <div class="price-tag">$37 USD</div>
                    <p style="font-size: 0.9rem; margin-top: 5px;">Por dispositivo completo</p>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 40px; padding: 20px; background-color: #f0f7ff; border-radius: 8px;">
                <p><strong>Innovación frugal:</strong> Mismos componentes que usan makers en Caracas, Buenos Aires o Ciudad de México. Tecnología probada, costo mínimo, impacto máximo.</p>
            </div>
        </div>
    </section>

    <!-- Architecture Section -->
    <section class="solution-section">
        <div class="container">
            <h2 class="section-title">Arquitectura Técnica</h2>
            <p class="section-subtitle">$37 de solución para un problema de millones</p>
            <p>Tecnología accesible, componentes probados, economía circular</p>
            
            <table class="comparison-table">
                <thead>
                    <tr>
                        <th>Componente</th>
                        <th>Costo</th>
                        <th>Funcionalidad</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>ESP32-CAM</strong></td>
                        <td>$10 USD</td>
                        <td>Visión artificial edge (local), no requiere conexión a nube, procesamiento en tiempo real, OV2640 2MP, WiFi/BT integrado</td>
                    </tr>
                    <tr>
                        <td><strong>Panel Solar 20W</strong></td>
                        <td>$15 USD</td>
                        <td>Autonomía total de energía, batería segunda vida (circular), carga durante el día, funciona 72h sin sol</td>
                    </tr>
                    <tr>
                        <td><strong>LoRaWAN 5km</strong></td>
                        <td>$8 USD</td>
                        <td>Comunicación barrio-a-barrio, sin internet, sin operadora, bajo consumo energético, red mesh auto-organizada</td>
                    </tr>
                    <tr>
                        <td><strong>LED + Sensores</strong></td>
                        <td>$4 USD</td>
                        <td>Señalización vial inteligente, publicidad responsable, sensores ambientales, carga USB 5V pública</td>
                    </tr>
                    <tr class="cobot-cell">
                        <td><strong>COBOT 2.0 TOTAL</strong></td>
                        <td><strong>$37 USD</strong></td>
                        <td><strong>Solución completa de autonomía energética y comunicaciones para zonas críticas</strong></td>
                    </tr>
                </tbody>
            </table>
            
            <div style="display: flex; justify-content: space-between; flex-wrap: wrap; margin-top: 40px; gap: 20px;">
                <div style="flex: 1; min-width: 300px;">
                    <h3 style="color: var(--primary-color); margin-bottom: 20px;">Comparativa de Costos</h3>
                    <div style="background-color: white; padding: 20px; border-radius: 8px; box-shadow: 0 3px 10px rgba(0,0,0,0.08);">
                        <div style="margin-bottom: 15px;">
                            <p><strong>Smart City Tradicional:</strong> $500-2K</p>
                            <div style="height: 10px; background-color: #e0e0e0; border-radius: 5px; overflow: hidden; margin: 5px 0;">
                                <div style="width: 100%; height: 100%; background-color: var(--gray-color);"></div>
                            </div>
                        </div>
                        <div style="margin-bottom: 15px;">
                            <p><strong>Solución Importada:</strong> $2K-5K</p>
                            <div style="height: 10px; background-color: #e0e0e0; border-radius: 5px; overflow: hidden; margin: 5px 0;">
                                <div style="width: 100%; height: 100%; background-color: var(--primary-color);"></div>
                            </div>
                        </div>
                        <div>
                            <p><strong>COBOT 2.0:</strong> $37 <span class="savings-badge">Ahorro 98%</span></p>
                            <div style="height: 10px; background-color: #e0e0e0; border-radius: 5px; overflow: hidden; margin: 5px 0;">
                                <div style="width: 10%; height: 100%; background-color: var(--accent-color);"></div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div style="flex: 1; min-width: 300px;">
                    <h3 style="color: var(--primary-color); margin-bottom: 20px;">Precedentes de Éxito</h3>
                    <div style="background-color: white; padding: 20px; border-radius: 8px; box-shadow: 0 3px 10px rgba(0,0,0,0.08);">
                        <div style="margin-bottom: 15px; padding-bottom: 15px; border-bottom: 1px solid #eee;">
                            <p><strong>M-19 Collective, India</strong></p>
                            <p>1M+ escudos faciales producidos por 42 makerspaces durante COVID. Innovación distribuida.</p>
                        </div>
                        <div style="margin-bottom: 15px; padding-bottom: 15px; border-bottom: 1px solid #eee;">
                            <p><strong>Isinnova, Italia</strong></p>
                            <p>100 válvulas de ventilador impresas en 24h. Salvando vidas con makers locales.</p>
                        </div>
                        <div>
                            <p><strong>Arbutus Medical, Uganda</strong></p>
                            <p>Taladro ortopédico 30x más barato. Frugal innovation desde África.</p>
                        </div>
                    </div>
                </div>
            </div>
            
            <div style="margin-top: 30px; padding: 20px; background-color: #e8f5e9; border-radius: 8px; border-left: 4px solid var(--accent-color);">
                <p><strong>Economía circular:</strong> Baterías de segunda vida de vehículos eléctricos. Paneles solares reacondicionados. Todos los componentes disponibles localmente en Caracas, Buenos Aires, Ciudad de México. Sin dependencia de importaciones.</p>
            </div>
        </div>
    </section>

    <!-- Business Model Section -->
    <section class="business-section">
        <div class="container">
            <h2 class="section-title">Modelo de Negocio</h2>
            <p class="section-subtitle">Rentable en contextos de crisis - Fuentes de ingreso circular y sostenible</p>
            
            <div class="revenue-model">
                <div class="revenue-card">
                    <h3><i class="fas fa-road"></i> Datos Viales</h3>
                    <p>Monitoreo en tiempo real para municipalidades: baches y deterioro vial, patrones de tráfico, incidentes y alertas.</p>
                    <p><strong>Target:</strong> Caracas, Maracaibo, Valencia</p>
                </div>
                
                <div class="revenue-card">
                    <h3><i class="fas fa-ad"></i> Publicidad Responsable</h3>
                    <p>LED para empresas locales éticas: comercios locales, servicios públicos, sin publicidad invasiva.</p>
                    <p><strong>Ingreso recurrente mensual</strong></p>
                </div>
                
                <div class="revenue-card">
                    <h3><i class="fas fa-sms"></i> Alianzas Telecom</h3>
                    <p>SMS gratuito mediante blockchain: Digitel, Movistar, tokens por engagement, micro-pagos ciudadanos.</p>
                    <p><strong>Modelo:</strong> Freemium + tokens</p>
                </div>
                
                <div class="revenue-card">
                    <h3><i class="fas fa-globe"></i> Licenciamiento</h3>
                    <p>Modelo exportable a gobiernos: Haití, Colombia, Perú, ONG internacionales, BID, CAF, PNUD.</p>
                    <p><strong>Royalties + implementación</strong></p>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 40px;">
                <div style="display: inline-block; padding: 20px 30px; background-color: white; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
                    <p><strong>Modelo circular:</strong> Cada nodo genera múltiples ingresos. Economía de escala reduce costos 40% al duplicar producción.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Roadmap Section -->
    <section class="roadmap-section">
        <div class="container">
            <h2 class="section-title">De Caracas al mundo</h2>
            <p class="section-subtitle">Hitos geográficos claros y validaciones progresivas</p>
            
            <div class="roadmap-container">
                <div class="roadmap-phase">
                    <div class="phase-marker"></div>
                    <div class="phase-content">
                        <h3 class="phase-title">Piloto en Caracas</h3>
                        <p><strong>Mes 1-6</strong></p>
                        <p>20 nodos en zona crítica específica. Validación técnica y social.</p>
                        <p><strong>Inversión:</strong> $2,500 (Hardware + operaciones)</p>
                        <p><strong>Métricas:</strong> Funcionamiento, adopción, impacto, feedback usuarios</p>
                    </div>
                </div>
                
                <div class="roadmap-phase">
                    <div class="phase-marker"></div>
                    <div class="phase-content">
                        <h3 class="phase-title">Expansión Nacional</h3>
                        <p><strong>Mes 7-12</strong></p>
                        <p>50 nodos en Maracaibo y Valencia. Prueba con apagones extremos.</p>
                        <p><strong>Inversión:</strong> $12,000 (Escala + alianzas telecom)</p>
                        <p><strong>Métricas:</strong> Resiliencia, ROI, modelo, validación crisis extrema</p>
                    </div>
                </div>
                
                <div class="roadmap-phase">
                    <div class="phase-marker"></div>
                    <div class="phase-content">
                        <h3 class="phase-title">Exportación del Modelo</h3>
                        <p><strong>Mes 13-18</strong></p>
                        <p>150 nodos en Haití y Colombia. ONGs + gobiernos locales.</p>
                        <p><strong>Inversión:</strong> $50,000 (Internacionalización)</p>
                        <p><strong>Métricas:</strong> Adaptabilidad, escalabilidad, licenciamiento validado</p>
                    </div>
                </div>
                
                <div class="roadmap-phase">
                    <div class="phase-marker"></div>
                    <div class="phase-content">
                        <h3 class="phase-title">Escalamiento LATAM</h3>
                        <p><strong>Mes 19-24</strong></p>
                        <p>500 nodos en México y Brasil. Favelas Río, barrios CDMX.</p>
                        <p><strong>Inversión:</strong> $150,000 (Serie A + partnerships)</p>
                        <p><strong>Métricas:</strong> Liderazgo regional, impacto, modelo replicable global</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Impact Section -->
    <section class="impact-section">
        <div class="container">
            <h2 class="section-title">Impacto Medible</h2>
            <p class="section-subtitle">Métricas que salvan vidas - Impacto cuantificable y escalable desde Venezuela hacia LATAM</p>
            
            <div class="impact-stats">
                <div class="impact-stat">
                    <div class="stat-number">10x</div>
                    <div class="stat-label">más barato</div>
                </div>
                
                <div class="impact-stat">
                    <div class="stat-number">5x</div>
                    <div class="stat-label">más rápido de desplegar</div>
                </div>
                
                <div class="impact-stat">
                    <div class="stat-number">0</div>
                    <div class="stat-label">infraestructura requerida</div>
                </div>
                
                <div class="impact-stat">
                    <div class="stat-number">14 meses</div>
                    <div class="stat-label">ROI estimado</div>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 40px;">
                <div style="display: inline-block; padding: 20px; background-color: white; border-radius: 10px; max-width: 600px; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
                    <p><i class="fas fa-quote-left" style="color: var(--accent-color); margin-right: 10px;"></i> 
                    <em>"Cargué mi celular en el COBOT de mi esquina mientras alertaba del bache que causó el accidente de ayer"</em></p>
                    <p style="margin-top: 10px; text-align: right; font-weight: 600;">— Residente de Petare, Caracas</p>
                </div>
            </div>
            
            <div style="margin-top: 40px; padding: 20px; background-color: #e3f2fd; border-radius: 8px;">
                <p><strong>Metodología:</strong> Cálculos basados en reducción de 15-25% en accidentes viales en zonas con monitoreo activo (OPS, BID estudios).</p>
                <p><strong>Inversión:</strong> $1,850 | <strong>ROI:</strong> 14 meses</p>
                <p><strong>Países objetivo:</strong> Venezuela, Haití, Colombia, Brasil, México, Perú</p>
            </div>
        </div>
    </section>

    <!-- Strategic Advantage Section -->
    <section class="solution-section">
        <div class="container">
            <h2 class="section-title">Ventaja Estratégica</h2>
            <p class="section-subtitle">Si funciona aquí, funciona en cualquier lado</p>
            <p>Por qué Venezuela es el laboratorio perfecto para innovación frugal</p>
            
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; margin-top: 40px;">
                <div style="background-color: white; padding: 25px; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
                    <h3 style="color: var(--primary-color); margin-bottom: 15px;">01 Déficit Situacional</h3>
                    <p>Si sobrevive a las fallas eléctricas, sobrevive a todo.</p>
                    <ul style="margin-top: 15px; padding-left: 20px;">
                        <li>54,029 fallas eléctricas/mes (ene 2025)</li>
                        <li>Apagones de 12+ horas</li>
                        <li>27% conectividad durante cortes</li>
                    </ul>
                </div>
                
                <div style="background-color: white; padding: 25px; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
                    <h3 style="color: var(--primary-color); margin-bottom: 15px;">02 Talento Técnico</h3>
                    <p>UCAB, USB, UCV forman ingenieros de clase mundial.</p>
                    <ul style="margin-top: 15px; padding-left: 20px;">
                        <li>Comunidad maker vibrante en Caracas</li>
                        <li>Expertos en IoT y hardware</li>
                        <li>Diáspora regresando con experiencia</li>
                    </ul>
                </div>
                
                <div style="background-color: white; padding: 25px; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
                    <h3 style="color: var(--primary-color); margin-bottom: 15px;">03 Necesidad Real</h3>
                    <p>78% prioriza seguridad vial según encuestas universitarias.</p>
                    <ul style="margin-top: 15px; padding-left: 20px;">
                        <li>916 muertes/año en accidentes</li>
                        <li>40.000 km de vías críticas</li>
                        <li>Comunidades organizadas demandando soluciones</li>
                    </ul>
                </div>
                
                <div style="background-color: white; padding: 25px; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
                    <h3 style="color: var(--primary-color); margin-bottom: 15px;">04 Demostración</h3>
                    <p>Éxito en Caracas = credibilidad instantánea para ONG internacionales.</p>
                    <ul style="margin-top: 15px; padding-left: 20px;">
                        <li>Valida modelo en crisis extrema</li>
                        <li>Atrae fondos de impacto</li>
                        <li>Facilita expansión regional</li>
                    </ul>
                </div>
            </div>
            
            <div style="margin-top: 40px; padding: 25px; background-color: #f0f7ff; border-radius: 10px;">
                <h3 style="color: var(--primary-color); margin-bottom: 20px; text-align: center;">Precedentes de Éxito Global</h3>
                <div style="display: flex; justify-content: space-around; flex-wrap: wrap; gap: 20px;">
                    <div style="text-align: center; flex: 1; min-width: 200px;">
                        <h4 style="color: var(--secondary-color); margin-bottom: 10px;">M-Pesa Kenia</h4>
                        <p>Nació en Kenia 2007. Ahora 50M+ usuarios en 7 países. Revolucionó pagos móviles.</p>
                    </div>
                    <div style="text-align: center; flex: 1; min-width: 200px;">
                        <h4 style="color: var(--secondary-color); margin-bottom: 10px;">M-19 Collective India</h4>
                        <p>1M+ escudos faciales COVID. 42 makerspaces. Modelo replicado globalmente.</p>
                    </div>
                    <div style="text-align: center; flex: 1; min-width: 200px;">
                        <h4 style="color: var(--secondary-color); margin-bottom: 10px;">Arbutus Medical Uganda</h4>
                        <p>Taladro ortopédico 30x más barato. Desde África al mundo.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Call to Action Section -->
    <section class="cta-section">
        <div class="container">
            <h2 class="cta-title">Llamado a la Acción</h2>
            <p class="cta-subtitle">Construyamos desde la crisis hacia fuera - Aliados estratégicos necesarios para escalar el impacto</p>
            
            <div class="contact-cta">
                <h3>¿Interesado en colaborar?</h3>
                <p>Contáctanos para ser parte de esta revolución tecnológica que está transformando comunidades en Venezuela y América Latina.</p>
                
                <div class="contact-info">
                    <div class="contact-item">
                        <i class="fas fa-envelope"></i>
                        <a href="mailto:neuralpatch@gmail.com">neuralpatch@gmail.com</a>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-phone"></i>
                        <a href="tel:+584122122993">+58 412 212 2993</a>
                    </div>
                </div>
            </div>
            
            <div class="allies-grid">
                <div class="ally-card">
                    <h3>Proveedores Solares</h3>
                    <p>Mercado venezolano de segunda vida, paneles reacondicionados, baterías EV segunda vida, economía circular.</p>
                </div>
                
                <div class="ally-card">
                    <h3>Alcaldías</h3>
                    <p>Caracas, Chacao, Baruta, pilotos reales, datos viales, respaldo institucional.</p>
                </div>
                
                <div class="ally-card">
                    <h3>Operadores Telecom</h3>
                    <p>Digitel, Movistar para SMS blockchain, SMS gratuito, tokens blockchain, micro-pagos.</p>
                </div>
                
                <div class="ally-card">
                    <h3>Fundaciones Internacionales</h3>
                    <p>Implementación Haití/Colombia, BID, CAF, PNUD, ONG locales, fondos de impacto.</p>
                </div>
                
                <div class="ally-card">
                    <h3>Inversores de Impacto</h3>
                    <p>Focalizados en LATAM y ODS (Objetivos de Desarrollo Sostenible).</p>
                </div>
            </div>
            
            <div style="margin-top: 40px; display: flex; justify-content: center; flex-wrap: wrap; gap: 30px;">
                <div style="text-align: center; background-color: rgba(255, 255, 255, 0.15); padding: 20px; border-radius: 10px; min-width: 200px;">
                    <div style="font-size: 2.5rem; font-weight: 800; margin-bottom: 10px;">50K+</div>
                    <div>personas impactadas</div>
                </div>
                
                <div style="text-align: center; background-color: rgba(255, 255, 255, 0.15); padding: 20px; border-radius: 10px; min-width: 200px;">
                    <div style="font-size: 2.5rem; font-weight: 800; margin-bottom: 10px;">12-18</div>
                    <div>vidas salvadas/año</div>
                </div>
                
                <div style="text-align: center; background-color: rgba(255, 255, 255, 0.15); padding: 20px; border-radius: 10px; min-width: 200px;">
                    <div style="font-size: 2.5rem; font-weight: 800; margin-bottom: 10px;">350</div>
                    <div>baches reportados/mes</div>
                </div>
                
                <div style="text-align: center; background-color: rgba(255, 255, 255, 0.15); padding: 20px; border-radius: 10px; min-width: 200px;">
                    <div style="font-size: 2.5rem; font-weight: 800; margin-bottom: 10px;">15K+</div>
                    <div>cargas gratuitas</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-logo">COBOT 2.0</div>
            <p class="footer-tagline">Tecnología nacida en la crisis, diseñada para la resiliencia global. Empezamos donde nadie más quiere ir. Porque si la infraestructura puede renacer en Petare, puede renacer en cualquier favela, barrio marginal o zona rural del mundo.</p>
            
            <div class="key-features">
                <div class="key-feature">100% Autónomo</div>
                <div class="key-feature">Energía solar + 72h batería</div>
                <div class="key-feature">Red Mesh Sin internet, 5km alcance</div>
                <div class="key-feature">$37 por nodo 98% más barato</div>
            </div>
            
            <div class="footer-contact">
                <h3>Contacto</h3>
                <div class="footer-contact-links">
                    <div class="footer-contact-link">
                        <i class="fas fa-envelope"></i>
                        <a href="mailto:neuralpatch@gmail.com">neuralpatch@gmail.com</a>
                    </div>
                    <div class="footer-contact-link">
                        <i class="fas fa-phone"></i>
                        <a href="tel:+584122122993">+58 412 212 2993</a>
                    </div>
                </div>
            </div>
            
            <p style="max-width: 800px; margin: 0 auto; opacity: 0.9;">
                COBOT 2.0 no es solo tecnología: es prueba de que la innovación frugal puede transformar la crisis en oportunidad. Como el M-19 Collective que produjo 1 millón de escudos en India, como Isinnova que salvó vidas en Italia, como M-Pesa que revolucionó pagos desde Kenia: COBOT 2.0 demuestra que las mejores soluciones nacen de las mayores necesidades.
            </p>
            
            <div style="margin-top: 40px; font-size: 1.5rem; font-weight: 300; line-height: 1.8;">
                <p>Ahorremos vidas • Sembremos Con-ciencia • Cultivemos oportunidades • Creemos Futuro</p>
            </div>
            
            <div class="copyright">
                <p>¡Gracias por su atención!</p>
                <p>COBOT 2.0 - De Venezuela al mundo</p>
                <p style="margin-top: 10px; font-size: 0.9rem;">NeuralPatch • Derek Arias • Jose Flores • Jose Sultan</p>
            </div>
        </div>
    </footer>
</body>
</html>
