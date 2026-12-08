<h1 align="center">Álvaro Benjamín Berrío</h1>
<p align="center"><b>Backend Engineer (Python/Flask) · AI Applied (RAG) · CI/CD & Testing Advocate</b></p>
<p align="center">Medellín, Colombia · Open to Junior/Apprentice Remote Roles<br><i>Construyendo software con criterio de ingeniería, no solo código.</i></p>

<p align="center">
  <a href="mailto:berriobenjamin16@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/alvaro-benjamin-berrio-cabello-56a449434/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://portfolio-hub-90zb.onrender.com/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portafolio"></a>
</p>

<!-- Badges de estado rápido: Muestran que el código pasa las pruebas -->
<p align="center">
  <img src="https://img.shields.io/badge/CI-Passing-success?style=flat-square&logo=githubactions" alt="CI">
  <img src="https://img.shields.io/badge/Tests-60%2B%20Passing-success?style=flat-square&logo=pytest" alt="Tests">
  <img src="https://img.shields.io/badge/Security-SSRF%20%26%20XSS%20Mitigations-blue?style=flat-square" alt="Security">
</p>

## 🧠 Mi Filosofía de Trabajo

No solo escribo código que funciona; escribo código que **otros pueden mantener, testear y desplegar**. Mi enfoque se basa en tres pilares:

1.  **Criterio Técnico:** Elijo las herramientas por una razón. Por ejemplo, en **Berrío AI Platform** elegí **BM25 (búsqueda léxica)** sobre *embeddings* vectoriales porque el entorno gratuito de Render (512MB RAM) no soporta un modelo de embeddings sin ahogar el servidor. Documenté esta decisión [citation:3].
2.  **Calidad y Seguridad:** Implemento pruebas automatizadas con `pytest` y políticas de seguridad (SSRF, XSS) antes de desplegar. No dejo nada al azar.
3.  **Documentación Honesta:** Mi código tiene READMEs que explican *cómo* ejecutarlo, *qué* decisiones tomé y *cuáles* son sus limitaciones actuales [citation:8].

## 🚀 Proyectos Principales (Caso de Estudio)

| Proyecto | El Reto / Solución | Stack & Evidencia | Enlaces |
| :--- | :--- | :--- | :--- |
| **Berrío AI Platform** | **Problema:** Un agente que alucina datos. **Solución:** RAG con BM25 y Gemini. Validación SSRF para evitar ataques de redirección. | `Flask` `BM25` `Gemini API` `Pytest` (60+ tests) `CI/CD` | [Demo](https://berrio-ai-platform.onrender.com) · 🔒 Privado |
| **OSINT Search Pro** | **Problema:** Recolección manual de datos. **Solución:** Automatización con mitigación de **SSRF** y **XSS** en todas las peticiones externas. | `Flask` `Seguridad` `Requests` `CI` (67 tests) | [Demo](https://osint-search-pro.onrender.com/) · [Código](https://github.com/alvaroberrio23242-eng/OSINT_Search_Pro) |
| **CodeAudit** | **Problema:** Revisión manual de código inseguro. **Solución:** Análisis estático (AST) para detectar secretos, inyecciones y SSRF. | `Python` `AST` `Análisis Estático` | [Demo](https://codeaudit-zxc5.onrender.com) · 🔒 Privado |
| **SalsaQuest** | **Problema:** Falta de digitalización cultural. **Solución:** Mapa interactivo con SQLAlchemy y Leaflet. 74+ pruebas de integración. | `Flask` `SQLAlchemy` `PostgreSQL` `Leaflet` | [Demo](https://salsaquest-1.onrender.com/) · [Código](https://github.com/alvaroberrio23242-eng/salsaquest) |

> *Los demos gratuitos de Render pueden tardar hasta 1 minuto en despertar.*

## 🏗️ Arquitectura de Berrío AI Platform (Ejemplo de Decisiones)

```mermaid
graph TD
    A[Usuario] --> B[Flask API /api/agent]
    B --> C{Rate Limit}
    C -->|OK| D[Gemini Function Calling]
    D --> E[Búsqueda BM25 local]
    E --> F[Respuesta + Fuentes]
    C -->|Excedido| G[Error 429]
    B --> H[Validación SSRF]
    H -->|URL Peligrosa| I[Rechazo]
