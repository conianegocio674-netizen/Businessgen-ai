# Businessgen-ai<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusinessGen AI - Generador de Ideas de Negocio</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); min-height: 100vh; color: #333; }
        .container { max-width: 1200px; margin: 0 auto; padding: 20px; }
        header { text-align: center; padding: 40px 20px; color: white; }
        header h1 { font-size: 3em; margin-bottom: 10px; text-shadow: 2px 2px 4px rgba(0,0,0,0.3); }
        header p { font-size: 1.2em; opacity: 0.9; }
        .ad-space { background: #f0f0f0; border: 2px dashed #ccc; border-radius: 10px; padding: 20px; text-align: center; margin: 20px 0; color: #666; font-size: 0.9em; }
        .ad-space.top { min-height: 90px; }
        .ad-space.sidebar { min-height: 250px; }
        .ad-label { font-size: 0.7em; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 10px; color: #999; }
        .main-content { display: grid; grid-template-columns: 1fr 300px; gap: 30px; margin-top: 30px; }
        @media (max-width: 968px) { .main-content { grid-template-columns: 1fr; } }
        .generator-section { background: white; border-radius: 20px; padding: 40px; box-shadow: 0 20px 60px rgba(0,0,0,0.3); }
        .input-group { margin-bottom: 25px; }
        .input-group label { display: block; margin-bottom: 8px; font-weight: 600; color: #555; }
        .input-group select, .input-group input { width: 100%; padding: 12px; border: 2px solid #e0e0e0; border-radius: 10px; font-size: 1em; }
        .input-group select:focus, .input-group input:focus { outline: none; border-color: #667eea; }
        .generate-btn { width: 100%; padding: 15px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; border: none; border-radius: 10px; font-size: 1.2em; font-weight: bold; cursor: pointer; transition: transform 0.2s; }
        .generate-btn:hover { transform: translateY(-2px); box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4); }
        .results { margin-top: 30px; display: none; }
        .results.active { display: block; animation: fadeIn 0.5s; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .idea-card { background: #f8f9fa; border-left: 5px solid #667eea; padding: 20px; margin-bottom: 20px; border-radius: 0 10px 10px 0; position: relative; }
        .idea-card h3 { color: #667eea; margin-bottom: 10px; font-size: 1.3em; }
        .idea-card p { color: #666; line-height: 1.6; margin-bottom: 10px; }
        .idea-meta { display: flex; gap: 15px; flex-wrap: wrap; margin-top: 15px; }
        .meta-tag { background: #667eea; color: white; padding: 5px 12px; border-radius: 20px; font-size: 0.85em; }
        .meta-tag.investment { background: #28a745; }
        .meta-tag.time { background: #ffc107; color: #333; }
        .copy-btn { position: absolute; top: 20px; right: 20px; background: white; border: 2px solid #667eea; color: #667eea; padding: 8px 15px; border-radius: 5px; cursor: pointer; font-size: 0.9em; }
        .copy-btn:hover { background: #667eea; color: white; }
        .copy-btn.copied { background: #28a745; border-color: #28a745; color: white; }
        .sidebar { display: flex; flex-direction: column; gap: 20px; }
        .resources-section { background: white; border-radius: 20px; padding: 30px; box-shadow: 0 10px 40px rgba(0,0,0,0.2); }
        .resources-section h2 { color: #667eea; margin-bottom: 20px; font-size: 1.5em; }
        .resource-item { display: flex; align-items: center; padding: 15px; margin-bottom: 10px; background: #f8f9fa; border-radius: 10px; text-decoration: none; color: #333; }
        .resource-item:hover { transform: translateX(5px); box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
        .resource-icon { width: 40px; height: 40px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); border-radius: 10px; display: flex; align-items: center; justify-content: center; margin-right: 15px; color: white; font-size: 1.2em; }
        .resource-info h4 { margin-bottom: 3px; color: #333; }
        .resource-info span { font-size: 0.85em; color: #28a745; font-weight: 600; }
        footer { text-align: center; padding: 40px 20px; color: white; margin-top: 50px; }
        .loading { display: none; text-align: center; padding: 40px; }
        .loading.active { display: block; }
        .spinner { width: 50px; height: 50px; border: 5px solid #f3f3f3; border-top: 5px solid #667eea; border-radius: 50%; animation: spin 1s linear infinite; margin: 0 auto 20px; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        .stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 15px; margin-bottom: 30px; }
        .stat-card { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 20px; border-radius: 15px; text-align: center; }
        .stat-number { font-size: 2em; font-weight: bold; display: block; }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🚀 BusinessGen AI</h1>
            <p>Descubre ideas de negocio rentables personalizadas para ti</p>
        </header>

        <div class="ad-space top">
            <div class="ad-label">Espacio Publicitario</div>
            <p>Google AdSense o tu banner aquí (728x90)</p>
        </div>

        <div class="main-content">
            <div class="generator-section">
                <div class="stats">
                    <div class="stat-card"><span class="stat-number">500+</span><span>Ideas Generadas</span></div>
                    <div class="stat-card"><span class="stat-number">15</span><span>Categorías</span></div>
                    <div class="stat-card"><span class="stat-number">100%</span><span>Gratis</span></div>
                </div>

                <h2 style="margin-bottom: 25px; color: #333;">Configura tu generador</h2>
                
                <div class="input-group">
                    <label for="category">Categoría de interés</label>
                    <select id="category">
                        <option value="all">Todas las categorías</option>
                        <option value="tech">Tecnología y Software</option>
                        <option value="content">Contenido y Medios</option>
                        <option value="services">Servicios Profesionales</option>
                        <option value="ecommerce">E-commerce y Retail</option>
                        <option value="investment">Inversión y Finanzas</option>
                    </select>
                </div>

                <div class="input-group">
                    <label for="budget">Presupuesto inicial</label>
                    <select id="budget">
                        <option value="low">Bajo ($0 - $500)</option>
                        <option value="medium">Medio ($500 - $5,000)</option>
                        <option value="high">Alto ($5,000+)</option>
                    </select>
                </div>

                <div class="input-group">
                    <label for="time">Tiempo disponible</label>
                    <select id="time">
                        <option value="part-time">Tiempo parcial (5-10h/semana)</option>
                        <option value="full-time">Tiempo completo (40h+/semana)</option>
                        <option value="passive">Ingreso pasivo (mínimo esfuerzo)</option>
                    </select>
                </div>

                <div class="input-group">
                    <label for="skills">Habilidades principales</label>
                    <input type="text" id="skills" placeholder="Ej: programación, diseño, marketing...">
                </div>

                <button class="generate-btn" onclick="generateIdeas()">✨ Generar Ideas de Negocio</button>

                <div class="loading" id="loading">
                    <div class="spinner"></div>
                    <p>Analizando oportunidades...</p>
                </div>

                <div class="results" id="results">
                    <h2 style="margin: 30px 0 20px; color: #333;">💡 Ideas recomendadas</h2>
                    <div id="ideas-container"></div>
                </div>
            </div>

            <aside class="sidebar">
                <div class="ad-space sidebar">
                    <div class="ad-label">Espacio Publicitario</div>
                    <p>Google AdSense (300x250)</p>
                </div>

                <div class="resources-section">
                    <h2>🛠️ Recursos Recomendados</h2>
                    <p style="color: #666; margin-bottom: 20px; font-size: 0.9em;">Enlaces de afiliados disponibles</p>
                    
                    <a href="https://shopify.com" target="_blank" class="resource-item">
                        <div class="resource-icon">🛒</div>
                        <div class="resource-info"><h4>Shopify</h4><span>Crear tienda →</span></div>
                    </a>
                    
                    <a href="https://canva.com" target="_blank" class="resource-item">
                        <div class="resource-icon">🎨</div>
                        <div class="resource-info"><h4>Canva Pro</h4><span>Diseño profesional →</span></div>
                    </a>
                    
                    <a href="https://hostinger.com" target="_blank" class="resource-item">
                        <div class="resource-icon">🌐</div>
                        <div class="resource-info"><h4>Hostinger</h4><span>Hosting web →</span></div>
                    </a>
                </div>
            </aside>
        </div>

        <footer>
            <p>&copy; 2024 BusinessGen AI. Generador gratuito de ideas de negocio.</p>
        </footer>
    </div>

    <script>
        const businessIdeas = {
            tech: [
                {title: "Agencia de Automatización IA", description: "Ayuda a empresas a automatizar tareas con ChatGPT, Zapier y Make.", investment: "$500-$2,000", time: "Tiempo completo", difficulty: "Media", potential: "$3,000-$10,000/mes"},
                {title: "Apps No-Code", description: "Crea apps con Bubble o FlutterFlow sin programar tradicionalmente.", investment: "$100-$500", time: "Tiempo completo", difficulty: "Media", potential: "$2,000-$8,000/mes"},
                {title: "SaaS de Nicho", description: "Software específico para industrias (dentistas, gimnasios, etc.).", investment: "$1,000-$5,000", time: "Tiempo completo", difficulty: "Alta", potential: "$5,000-$50,000/mes"}
            ],
            content: [
                {title: "Newsletter Monetizada", description: "Newsletter especializada monetizada con sponsors y afiliados.", investment: "$0-$100", time: "Tiempo parcial", difficulty: "Baja", potential: "$1,000-$20,000/mes"},
                {title: "YouTube Automatizado", description: "Canal con contenido generado por IA (guiones, voz, edición).", investment: "$500-$1,500", time: "Tiempo parcial", difficulty: "Media", potential: "$500-$10,000/mes"},
                {title: "Cursos Digitales", description: "Crea y vende cursos en Udemy o Teachable.", investment: "$200-$1,000", time: "Tiempo parcial", difficulty: "Media", potential: "$2,000-$15,000/mes"}
            ],
            services: [
                {title: "Agencia de Marketing", description: "SEO, ads y redes sociales para pymes.", investment: "$0-$500", time: "Tiempo completo", difficulty: "Media", potential: "$3,000-$20,000/mes"},
                {title: "Consultoría Especializada", description: "Monetiza tu expertise ayudando a empresas.", investment: "$0-$200", time: "Tiempo completo", difficulty: "Media", potential: "$5,000-$30,000/mes"},
                {title: "Implementación de IA", description: "Chatbots y soluciones IA para empresas tradicionales.", investment: "$500-$2,000", time: "Tiempo completo", difficulty: "Alta", potential: "$4,000-$25,000/mes"}
            ],
            ecommerce: [
                {title: "Print-on-Demand", description: "Diseña camisetas, tazas, posters. Sin inventario.", investment: "$100-$500", time: "Tiempo parcial", difficulty: "Baja", potential: "$500-$5,000/mes"},
                {title: "Dropshipping IA", description: "Vende productos personalizados con IA.", investment: "$500-$2,000", time: "Tiempo parcial", difficulty: "Media", potential: "$1,000-$10,000/mes"},
                {title: "Private Label Amazon", description: "Productos bajo tu marca en Amazon FBA.", investment: "$3,000-$10,000", time: "Tiempo completo", difficulty: "Alta", potential: "$5,000-$50,000/mes"}
            ],
            investment: [
                {title: "Flipping de Websites", description: "Compra, mejora y vende sitios web.", investment: "$1,000-$10,000", time: "Tiempo parcial", difficulty: "Alta", potential: "20-50% ROI"},
                {title: "Arbitraje Airbnb", description: "Alquila y sube a Airbnb por diferencia.", investment: "$2,000-$5,000", time: "Tiempo parcial", difficulty: "Media", potential: "$1,000-$5,000/mes"},
                {title: "Dividendos", description: "Portafolio de acciones para ingreso pasivo.", investment: "$5,000+", time: "Pasivo", difficulty: "Baja", potential: "3-6% anual"}
            ]
        };

        function generateIdeas() {
            const category = document.getElementById('category').value;
            const budget = document.getElementById('budget').value;
            const time = document.getElementById('time').value;
            
            document.getElementById('loading').classList.add('active');
            document.getElementById('results').classList.remove('active');
            
            setTimeout(() => {
                let ideas = [];
                if (category === 'all') {
                    Object.values(businessIdeas).forEach(cat => ideas = ideas.concat(cat));
                } else {
                    ideas = businessIdeas[category] || [];
                }
                
                // Filtrado simple
                if (budget === 'low') ideas = ideas.filter((_,i) => i % 2 === 0);
                if (time === 'passive') ideas = ideas.filter(i => i.time.includes('parcial') || i.time.includes('Pasivo'));
                
                // Mezclar y tomar 3
                ideas = ideas.sort(() => Math.random() - 0.5).slice(0, 3);
                
                displayIdeas(ideas);
                document.getElementById('loading').classList.remove('active');
                document.getElementById('results').classList.add('active');
            }, 1500);
        }

        function displayIdeas(ideas) {
            const container = document.getElementById('ideas-container');
            container.innerHTML = '';
            
            ideas.forEach((idea, index) => {
                const card = document.createElement('div');
                card.className = 'idea-card';
                card.innerHTML = `
                    <button class="copy-btn" onclick="copyIdea(this, '${idea.title}', '${idea.description}')">📋 Copiar</button>
                    <h3>${idea.title}</h3>
                    <p>${idea.description}</p>
                    <div class="idea-meta">
                        <span class="meta-tag investment">💰 ${idea.investment}</span>
                        <span class="meta-tag time">⏱️ ${idea.time}</span>
                        <span class="meta-tag">📊 ${idea.difficulty}</span>
                        <span class="meta-tag" style="background: #764ba2;">🎯 ${idea.potential}</span>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function copyIdea(btn, title, desc) {
            const text = `💡 Idea: ${title}\n\n${desc}\n\nvia BusinessGen AI`;
            navigator.clipboard.writeText(text).then(() => {
                btn.textContent = '✅ Copiado';
                btn.classList.add('copied');
                setTimeout(() => {
                    btn.textContent = '📋 Copiar';
                    btn.classList.remove('copied');
                }, 2000);
            });
        }
    </script>
</body>
</html>
