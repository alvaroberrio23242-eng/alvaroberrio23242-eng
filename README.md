<h1 align="center">Álvaro Benjamín Berrío</h1>
<p align="center"><b>Desarrollador Python (Flask) · Backend · Pruebas automatizadas · IA aplicada (RAG)</b></p>
<p align="center">Medellín, Colombia · Busco mi primera oportunidad como aprendiz o desarrollador junior (remoto o Medellín)<br><i>Open to junior / apprentice remote backend roles</i></p>

<p align="center">
  <a href="mailto:berriobenjamin16@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/alvaro-benjamin-berrio-cabello-56a449434/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://portfolio-hub-90zb.onrender.com/"><img src="https://img.shields.io/badge/Portafolio-000000?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portafolio"></a>
</p>

<!-- DEMOS:AUTO-START -->
![Demos online](https://img.shields.io/badge/Demos-8%2F8%20online-brightgreen)
<!-- DEMOS:AUTO-END -->

## 👋 Sobre mí

Construyo aplicaciones web con Python y Flask: base de datos, pruebas automatizadas, integración continua, despliegue y documentación. No doy nada por terminado hasta probarlo.

## ✅ Compruébalo en 2 minutos

- 🔐 **Seguridad con commits públicos:** corregí SSRF ([3ee1632](https://github.com/alvaroberrio23242-eng/OSINT_Search_Pro/commit/3ee1632)) y XSS ([ab72315](https://github.com/alvaroberrio23242-eng/OSINT_Search_Pro/commit/ab72315)) en OSINT Search Pro, con pruebas y CI.
- 🤖 **Agente RAG en vivo:** pregúntale por mis proyectos. [Probar el demo](https://berrio-ai-platform.onrender.com)
- 🟢 **Estado de demos automático:** una acción de GitHub revisa mis demos cada día (tabla de abajo).

## ⭐ Proyectos destacados

| Proyecto | Problema → solución | Enlaces |
|---|---|---|
| **Berrío AI Platform** | Responder sobre mis proyectos sin inventar: agente RAG (Flask, BM25, Gemini) con script de evaluación, límites de uso y validación SSRF | [Demo](https://berrio-ai-platform.onrender.com) · 🔒 repo privado |
| **OSINT Search Pro** | Búsqueda de fuentes abiertas con peticiones externas seguras: SSRF y XSS corregidos, pruebas y CI en GitHub Actions | [Demo](https://osint-search-pro.onrender.com/) · [Código](https://github.com/alvaroberrio23242-eng/OSINT_Search_Pro) |
| **CodeAudit** | Revisar código a mano es lento: análisis estático (AST) de repos Flask para secretos, inyecciones y SSRF | [Demo](https://codeaudit-zxc5.onrender.com) · 🔒 repo privado |
| **EduPack Builder** | Material educativo con licencias verificadas y validación de archivos (pytest) | [Demo](https://edupack-builder.onrender.com) · [Código](https://github.com/alvaroberrio23242-eng/EduPack-Builder) |
| **SalsaQuest** | Mapa y línea del tiempo de la salsa en Medellín con Flask, SQLAlchemy y Leaflet | [Demo](https://salsaquest-1.onrender.com/) · [Código](https://github.com/alvaroberrio23242-eng/salsaquest) |
| **LAP Video** | Editor de video con cola en segundo plano y FFmpeg | [Demo](https://lap-video.onrender.com/) · 🔒 repo privado |

> Los demos están en planes gratuitos: si llevan tiempo sin visitas, la primera carga puede tardar hasta un minuto.

## 🧠 Una decisión técnica

En Berrío AI Platform usé **BM25 (búsqueda por palabras clave)** en lugar de embeddings, porque el plan gratuito de Render (512 MB de RAM) no sostiene un modelo de embeddings. Limitación honesta: BM25 no entiende sinónimos, así que la calidad depende de que los README estén bien escritos.

```mermaid
graph TD
    A[Usuario] --> B[Flask API]
    B --> C{Limite de uso}
    C -->|OK| D[Gemini con herramientas]
    D --> E[buscar_docs con BM25]
    E --> F[Respuesta con proyecto y archivo]
    D --> G[comprobar_url con validacion SSRF]
    C -->|Excedido| H[Error 429]
```

## 🟢 Estado de las demos

<!-- PROJECTS:AUTO-START -->
| Proyecto | Estado | Demo | Repo |
| --- | --- | --- | --- |
| 🔎 **OSINT Search Pro** | 🟡 Online (despertando) | [Ver ↗](https://osint-search-pro.onrender.com/) | [Código ↗](https://github.com/alvaroberrio23242-eng/OSINT_Search_Pro) |
| 🎵 **SalsaQuest** | 🟡 Online (despertando) | [Ver ↗](https://salsaquest-1.onrender.com/) | [Código ↗](https://github.com/alvaroberrio23242-eng/salsaquest) |
| 📚 **EduPack Builder** | 🟡 Online (despertando) | [Ver ↗](https://edupack-builder.onrender.com/) | [Código ↗](https://github.com/alvaroberrio23242-eng/EduPack-Builder) |
| 🎸 **RockQuest** | 🟡 Online (despertando) | [Ver ↗](https://rockquest.onrender.com/) | [Código ↗](https://github.com/alvaroberrio23242-eng/rockquest) |
| 🏟️ **Aventura Antioqueña** | 🟢 Online | [Ver ↗](https://alvaroberrio23242-eng.github.io/aventura-antioquena-web/) | [Código ↗](https://github.com/alvaroberrio23242-eng/aventura-antioquena-web) |
| 🌐 **Portfolio Hub** | 🟢 Online | [Ver ↗](https://alvaroberrio23242-eng.github.io/portfolio-hub/) | [Código ↗](https://github.com/alvaroberrio23242-eng/portfolio-hub) |
| 🛡️ **CodeAudit** | 🟡 Online (despertando) | [Ver ↗](https://codeaudit-zxc5.onrender.com/) | 🔒 Privado |
| 🎬 **LAP Video** | 🟡 Online (despertando) | [Ver ↗](https://lap-video.onrender.com/) | 🔒 Privado |
| 🎤 **Benja Karaoke** | 🚧 En desarrollo | [Ver ↗](https://alvaroberrio23242-eng.github.io/benja-karaoque/karaoke.html) | [Código ↗](https://github.com/alvaroberrio23242-eng/benja-karaoque) |
| 💰 **Berrío Budget** | 🚧 En desarrollo | [Ver ↗](https://berrio-budget.vercel.app/) | 🔒 Privado |
<!-- PROJECTS:AUTO-END -->

## 🧭 Cómo trabajo

Alcance → arquitectura → MVP → pruebas y seguridad → documentación. Cambios pequeños y verificados antes de dar algo por terminado.

## 🛠️ Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)

## 🔨 Ahora estoy construyendo

- **Berrío AI Platform:** sección "Evidencias de Trabajo" para que se pueda comprobar cada proyecto.
- **Ruta Salsera de Medellín**, dentro de SalsaQuest: aportes de la comunidad, comentarios por sección y métricas interactivas.

## 🤝 Trabajemos juntos

Busco una posición de **aprendiz o desarrollador junior** en Python, backend o aplicaciones web.

📧 [berriobenjamin16@gmail.com](mailto:berriobenjamin16@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/alvaro-benjamin-berrio-cabello-56a449434/) · 🌐 [Portafolio](https://portfolio-hub-90zb.onrender.com/)
