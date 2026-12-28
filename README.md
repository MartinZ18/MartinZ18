# Martín Zamora

**Developer Junior · IA aplicada y automatizaciones** — Mendoza, Argentina

Desarrollo automatizaciones en n8n y agentes con LLM, con foco en que no fallen en silencio: salida en JSON validada, controles en código que frenan respuestas inventadas y pruebas E2E de cada modo de falla. Estudio la Tecnicatura en Desarrollo de Software (ITU, UNCuyo).

Busco un puesto junior de IA, automatización o backend, remoto o en Mendoza.

[Portafolio](https://martinz18.github.io) · [LinkedIn](https://www.linkedin.com/in/martinzamora-dev) · [martin.zamorait@gmail.com](mailto:martin.zamorait@gmail.com)

## Proyectos

Son proyectos personales o académicos; ninguno está en producción.

### [ig-assistant](https://github.com/MartinZ18/ig-assistant)

Asistente de Instagram para una tienda ficticia, con n8n, ManyChat y un LLM. El modelo responde desde el catálogo, y el código revisa los precios antes de enviar la respuesta; si algo no cierra, deriva a una persona. El README separa lo que está probado de lo que no.

### [WhatsApp Booking](https://github.com/MartinZ18/whatsapp-booking)

API de reservas con seña (FastAPI, PostgreSQL, n8n). La base impide la doble reserva, los pagos de MercadoPago se verifican antes de confirmar y el asistente con LLM tiene permisos mínimos. Más de 300 pruebas; nunca corrió con cuentas reales de WhatsApp o MercadoPago.

### [Agente de búsqueda laboral](https://github.com/MartinZ18/agente-busqueda-laboral)

Agente con LLM y servidor MCP que busca ofertas, las compara con un CV y explica cuáles encajan y qué falta. El servidor solo guarda el informe si cada URL salió de una búsqueda real. La relevancia medida pasó de 31 % a 82–86 % en las últimas tres corridas.

### [AMICANA 2.0](https://github.com/MartinZ18/Amicana-v2.0)

Sistema de gestión académica con cobro por MercadoPago y un asistente RAG sobre pgvector. Proyecto grupal de 5 integrantes, en el que desarrollé la mayor parte del código. En [RAG explicado](https://github.com/MartinZ18/rag-explicado) documenté seis fallas reales del asistente: cinco devolvían `200 OK`.

### [n8n Email Incident Classifier](https://github.com/MartinZ18/n8n-email-incident-classifier)

Workflow que detecta incidentes en Gmail, los clasifica con un modelo local (Ollama) y avisa por Telegram cuando hay que escalar.

### Otros

- [job-radar](https://github.com/MartinZ18/job-radar): lee 10 bolsas de empleo, filtra por perfil y avisa por Telegram.
- [Menu JPA](https://github.com/MartinZ18/Menu_Jpa_Springboot): API REST con Spring Boot, JWT, roles y pruebas con Testcontainers.
- [Inventario EGI](https://github.com/MartinZ18/Proyecto-Inventario-EGI): inventario de laboratorio con Active Directory y Kubernetes.

## Con qué trabajo

- **IA y automatización:** n8n, agentes con tool use, MCP, RAG con pgvector, evals, Claude, Groq, Ollama
- **Backend y datos:** Python (FastAPI, Pydantic), SQL, PostgreSQL, MySQL, Java con Spring Boot
- **Infraestructura y pruebas:** Docker, GitHub Actions, pytest, Testcontainers, Playwright
