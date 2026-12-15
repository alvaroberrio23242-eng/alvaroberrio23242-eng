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
- 🧪 **RAG con evaluación y CI públicos:** [berrio-rag-agent](https://github.com/alvaroberrio23242-eng/berrio-rag-agent): BM25 + Gemini (function calling), 71 pruebas automatizadas, evaluación de recuperación en cada ejecución del CI (20 preguntas fijas; muestra pequeña, no es un benchmark) y abstención cuando el índice no cubre la pregunta. [![CI](https://github.com/alvaroberrio23242-eng/berrio-rag-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/alvaroberrio23242-eng/berrio-rag-agent/actions/workflows/ci.yml)
- 📦 **API REST en TypeScript:** [items-api-ts](https://github.com/alvaroberrio23242-eng/items-api-ts), inventario de ítems con Express y PostgreSQL.
- 🏢 **API de datos maestros:** [master-data-guard](https://github.com/alvaroberrio23242-eng/master-data-guard): validación de NIT con dígito de verificación, tablas de parámetros y auditoría de cambios (antes/después); 38 pruebas y CI.
- 💬 **Bot de atención multicanal:** [berrio-msg-bot](https://github.com/alvaroberrio23242-eng/berrio-msg-bot): flujo de calificación y derivación a una persona, adaptadores de Telegram y WhatsApp con verificación de firma HMAC, pruebas y CI.
- 🟢 **Estado de demos automático:** una acción de GitHub revisa mis demos cada día (tabla de abajo).

## ⭐ Proyectos destacados

| Proyecto | Problema → solución | Enlaces |
|---|---|---|
| **Berrío RAG Agent** | Responder sobre mis proyectos sin inventar: BM25 en Python puro + Gemini (function calling), evaluación de recuperación en cada CI y abstención cuando faltan términos en el índice | [Código](https://github.com/alvaroberrio23242-eng/berrio-rag-agent) |
| **items-api-ts** | Gestión de inventario por API: REST con TypeScript, Express y PostgreSQL | [Código](https://github.com/alvaroberrio23242-eng/items-api-ts) |
| **master-data-guard** | Datos maestros de proveedores consistentes: validación de NIT con dígito de verificación, parámetros que controlan los valores válidos y auditoría de cada cambio | [Código](https://github.com/alvaroberrio23242-eng/master-data-guard) |
| **berrio-msg-bot** | Atención al cliente por mensajería: flujo de calificación, derivación a una persona y adaptadores de Telegram y WhatsApp | [Código](https://github.com/alvaroberrio23242-eng/berrio-msg-bot) |
| **Berrío AI Platform** | Responder sobre mis proyectos sin inventar: agente RAG (Flask, BM25, Gemini) con script de evaluación, límites de uso y validación SSRF | [Demo](https://berrio-ai-platform.onrender.com) · [Núcleo del agente (público)](https://github.com/alvaroberrio23242-eng/berrio-rag-agent) · 🔒 repo privado |
| **OSINT Search Pro** | Búsqueda de fuentes abiertas con peticiones externas seguras: SSRF y XSS corregidos, pruebas y CI en GitHub Actions | [Demo](https://osint-search-pro.onrender.com/) · [Código](https://github.com/alvaroberrio23242-eng/OSINT_Search_Pro) |
| **CodeAudit** | Revisar código a mano es lento: análisis estático (AST) de repos Flask para secretos, inyecciones y SSRF | [Demo](https://codeaudit-zxc5.onrender.com) · 🔒 repo privado |
| **EduPack Builder** | Material educativo con licencias verificadas y validación de archivos (pytest) | [Demo](https://edupack-builder.onrender.com) · [Código](https://github.com/alvaroberrio23242-eng/EduPack-Builder) |
| **SalsaQuest** | Mapa y línea del tiempo de la salsa en Medellín con Flask, SQLAlchemy y Leaflet | [Demo](https://salsaquest-1.onrender.com/) · [Código](https://github.com/alvaroberrio23242-eng/salsaquest) |
| **LAP Video** | Editor de video con cola en segundo plano y FFmpeg | [Demo](https://lap-video.onrender.com/) · 🔒 repo privado |

> Los demos están en planes gratuitos: si llevan tiempo sin visitas, la primera carga puede tardar hasta un minuto.

## 🧠 Una decisión técnica

En Berrío AI Platform usé **BM25 (búsqueda por palabras clave)** en lugar de embeddings, porque el plan gratuito de Render (512 MB de RAM) no sostiene un modelo de embeddings. Limitación honesta: BM25 no entiende sinónimos, así que la calidad depende de que los README estén bien escritos.

Y una decisión de evaluación: antes de poner un umbral de abstención medí qué separaba las preguntas sin evidencia de las válidas. El puntaje y la cobertura de BM25 no servían (una pregunta válida y una sin evidencia caían en el mismo fragmento con el mismo puntaje); la fracción de palabras ausentes de todo el índice sí. Resultado en 20 preguntas fijas: primer acierto 16/17 y recall@3 17/17 en las que tienen respuesta, y abstención 3/3 en las que no. El umbral se calibró con esas mismas 20 preguntas, así que es una heurística (léxica, no semántica) y una muestra pequeña, no un benchmark. Detalle en el [README de berrio-rag-agent](https://github.com/alvaroberrio23242-eng/berrio-rag-agent#readme).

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

<details>
<summary>Ver estado de cada demo (se actualiza a diario)</summary>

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

</details>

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
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)

## 🔨 Ahora estoy construyendo

- **Berrío AI Platform:** sección "Evidencias de Trabajo" para que se pueda comprobar cada proyecto.
- **Ruta Salsera de Medellín**, dentro de SalsaQuest: aportes de la comunidad, comentarios por sección y métricas interactivas.

## 🤝 Trabajemos juntos

Busco una posición de **aprendiz o desarrollador junior** en Python, backend o aplicaciones web.

📧 [berriobenjamin16@gmail.com](mailto:berriobenjamin16@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/alvaro-benjamin-berrio-cabello-56a449434/) · 🌐 [Portafolio](https://portfolio-hub-90zb.onrender.com/)
