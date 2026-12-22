<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Diego Francisco Granda Zhingre, desarrollador de software backend y full-stack en Cuenca, Ecuador" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://diegofranciscog.github.io/"><img alt="Portafolio" src="https://img.shields.io/badge/Portafolio-diegofranciscog.github.io-1d4ed8?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/diego-francisco-g-61b793254/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Diego%20Granda-0a66c2?style=for-the-badge"></a>
  <img alt="Disponibilidad inmediata" src="https://img.shields.io/badge/Disponibilidad-inmediata-15803d?style=for-the-badge">
</p>

## Sobre mí

Soy **Desarrollador de Software**. Construyo software empresarial para Ecuador a partir de la norma oficial: facturación electrónica del SRI, nómina con IESS y Código del Trabajo, contabilidad NIIF para PYMES con el catálogo de la Supercias y protección de datos con la LOPDP.

- **Experiencia:** desde junio de 2026, desarrollador en **[Aldaba Software](https://aldaba-software.netlify.app/)**, el equipo que creamos en Cuenca: páginas web, bots de WhatsApp, sistemas a medida y facturación electrónica del SRI. Antes, prácticas preprofesionales en **RENAFIPSE** (Red Nacional de Finanzas Populares y Solidarias del Ecuador), diciembre de 2025 a febrero de 2026: bases de datos y desarrollo en Java con NetBeans.
- **Busco:** trabajo como desarrollador backend o full-stack, o en IA y machine learning, automatización, IoT y DevSecOps (Java y Spring Boot, C# y .NET, Python). Remoto desde cualquier país, o presencial e híbrido en Cuenca. También freelance y medio tiempo.
- **Cómo trabajo:** investigo en fuentes oficiales, derivo el modelo de datos de esa investigación y entrego con pruebas automatizadas, CI con escaneo de secretos, Docker y despliegue gratuito.

## Proyectos destacados (2026)

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/textrack"><img src="assets/projects/textrack.jpg" alt="Tablero en vivo de textrack con OEE por módulo de costura y destajo por operario" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/textrack">textrack</a></b> · MES para plantas de confección</p>
      <p>Orden de producción → bulto → prenda con tickets QR firmados (HMAC), app Android que escanea sin conexión, pago a destajo según el Código del Trabajo y OEE en vivo (ISO 22400-2).</p>
      <sub>Java 25 · Spring Boot 4 · Angular 22 · Kotlin y Compose · PostgreSQL</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/facturador-sri"><img src="assets/projects/facturador-sri.svg" alt="Flujo de facturación electrónica: venta, XML, firma XAdES-BES, autorización del SRI y RIDE" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/facturador-sri">facturador-sri</a></b> · POS con facturación electrónica</p>
      <p>Facturas y notas de crédito según el esquema offline del SRI: clave de acceso de 49 dígitos, XML validado con XSD, firma XAdES-BES, recepción y autorización, y RIDE en PDF.</p>
      <sub>Spring Boot 4 · Angular 22 · PostgreSQL · WireMock · Testcontainers</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/vuln-manager"><img src="assets/projects/vuln-manager.jpg" alt="Tablero de vuln-manager con hallazgos priorizados por KEV, EPSS y plazos" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/vuln-manager">vuln-manager</a></b> · Priorización de vulnerabilidades</p>
      <p>Ingesta SBOM CycloneDX, cruza con OSV.dev y enriquece con CISA KEV, SSVC, EPSS y NVD. Prioriza con una tabla de decisión explicable, plazos de la BOD 26-04 y VEX con justificación.</p>
      <sub>C# · .NET 10 · Blazor · EF Core · PostgreSQL</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/vision-defectos-tela"><img src="assets/projects/vision-defectos-tela.jpg" alt="Inspección de tela con mapa de calor del defecto detectado" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/vision-defectos-tela">vision-defectos-tela</a></b> · Visión por computador y MLOps</p>
      <p>Detecta y localiza defectos en tela con PatchCore y los convierte en la decisión de calidad de la industria: 4 puntos ASTM D5430 por rollo y AQL ISO 2859-1 por lote. API, MLflow y monitoreo de drift.</p>
      <sub>Python · PyTorch · ONNX Runtime · FastAPI · Streamlit</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://diegofranciscog.github.io/PEUC/"><img src="assets/projects/peuc.jpg" alt="Pantallas de la app P.E.U.C.: inicio, pregunta resuelta y simulacro" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/PEUC">PEUC</a></b> · App para el examen de admisión de la UCuenca · <a href="https://diegofranciscog.github.io/PEUC/">demo en vivo</a></p>
      <p>Las 2737 preguntas del banco oficial 2026 con respuestas verificadas, justificaciones y simulacros con la calificación real. Android, iPhone y web, sin conexión.</p>
      <sub>Flutter · Dart · SQLite · Python (pipeline de datos)</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/nlp-tickets-es"><img src="assets/projects/nlp-tickets-es.jpg" alt="Demo que clasifica un ticket en español y lo enruta al equipo de fraude" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/nlp-tickets-es">nlp-tickets-es</a></b> · Clasificación de tickets en español</p>
      <p>Intención, categoría, urgencia y sentimiento con revisión humana cuando el modelo duda. Anonimiza cédulas, RUC, teléfonos y nombres antes de guardar (LOPDP) y busca casos parecidos con pgvector.</p>
      <sub>Python · FastAPI · ONNX Runtime INT8 · PostgreSQL y pgvector</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/crm-ventas"><img src="assets/projects/crm-ventas.jpg" alt="Pipeline kanban del CRM con oportunidades por etapa" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/crm-ventas">crm-ventas</a></b> · CRM B2B con cumplimiento LOPDP</p>
      <p>Pipeline kanban, cotizaciones en PDF con IVA del SRI, forecast de ventas, registro de consentimientos, derechos del titular y log inmutable de accesos a datos personales.</p>
      <sub>Java 25 · Spring Boot 4 · Angular 22 · PostgreSQL</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/contabilidad-api"><img src="assets/projects/contabilidad-api.jpg" alt="Estado de situación financiera generado por contabilidad-api" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/contabilidad-api">contabilidad-api</a></b> · Motor de partida doble</p>
      <p>Plan de cuentas de la Supercias, asientos que no se guardan si no cuadran, cierre de periodos y estados financieros NIIF para las PYMES en Excel y PDF. Tests por propiedades con jqwik.</p>
      <sub>Java 25 · Spring Boot 4 · PostgreSQL · jqwik · Testcontainers</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/nomina-ec"><img src="assets/projects/nomina-ec.jpg" alt="Panel de nómina con costo del empleador y parámetros legales vigentes" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/nomina-ec">nomina-ec</a></b> · Rol de pagos ecuatoriano 2026</p>
      <p>IESS, décimos, fondos de reserva, vacaciones e impuesto a la renta con parámetros legales versionados por fecha: si cambia el SBU, se registra una vigencia nueva sin recompilar.</p>
      <sub>Java 21 · Spring Boot · Angular 22 · PostgreSQL</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/DiegoFranciscoG/inventario-multibodega"><img src="assets/projects/inventario-multibodega.svg" alt="Kárdex valorizado con costo promedio y transferencia entre bodegas" width="100%"></a>
      <p><b><a href="https://github.com/DiegoFranciscoG/inventario-multibodega">inventario-multibodega</a></b> · WMS con kárdex</p>
      <p>Kárdex valorizado con costo promedio (NIC 2), lotes con despacho FEFO, transferencias atómicas, conteo cíclico aprobado por otra persona y lectura de códigos GS1 y QR.</p>
      <sub>Java 25 · Spring Boot 4 · PostgreSQL · Testcontainers</sub>
    </td>
  </tr>
</table>

### Más proyectos de 2026, por área

**IA, datos y búsqueda**

| Proyecto | Qué hace | Stack |
|---|---|---|
| [memoria](https://github.com/DiegoFranciscoG/memoria) | Memoria local para agentes de IA: recuerda entre conversaciones, tapa secretos y datos personales antes de guardarlos y se conecta por MCP | Python · SQLite · MCP |
| [cpc-mini](https://github.com/DiegoFranciscoG/cpc-mini) | Clasificador propio de compras públicas: de una descripción libre al código CPC, entrenado con datos abiertos del SERCOP y ejecutable en CPU | Python |
| [lupa](https://github.com/DiegoFranciscoG/lupa) | Observatorio de la contratación pública: 2,25 millones de procesos del SERCOP con precio comparado, señales y SQL en el navegador | Rust · DuckDB · TypeScript |
| [lexec](https://github.com/DiegoFranciscoG/lexec) | Buscador de jurisprudencia de la Corte Constitucional: búsqueda híbrida por párrafo, red de precedentes y citas verificables, con anonimización | Elixir · Phoenix LiveView · Meilisearch · Bumblebee |
| [skillscope](https://github.com/DiegoFranciscoG/skillscope) · [demo](https://diegofranciscog.github.io/skillscope/) | Descubre y puntúa de 0 a 100 skills y plugins para agentes de código publicados en GitHub, con riesgos y evidencia | Python |

**Seguridad y DevSecOps**

| Proyecto | Qué hace | Stack |
|---|---|---|
| [hardening-lab](https://github.com/DiegoFranciscoG/hardening-lab) · [informe](https://diegofranciscog.github.io/hardening-lab/) | Laboratorio reproducible de endurecimiento: Lynis, OpenSCAP (CIS), docker-bench y Trivy antes y después, Ansible y detección de deriva | Python · Ansible · Docker |
| [lente](https://github.com/DiegoFranciscoG/lente) | Ingeniería inversa de formatos y binarios en Linux: describes un formato en Lua y lo lee campo a campo, solo lectura | Zig · Lua · Capstone · SQLite |

**Full-stack y producto**

| Proyecto | Qué hace | Stack |
|---|---|---|
| [gchat](https://github.com/DiegoFranciscoG/gchat) · [demo](https://gchat.diegofranciscog.workers.dev) | Convierte la hoja de cálculo de una pyme en un catálogo que los asistentes de IA pueden consultar, con vitrina web y pedido por WhatsApp | TypeScript · Cloudflare Workers · D1 |
| [norte](https://github.com/DiegoFranciscoG/norte) · [demo](https://diegofranciscog.github.io/norte/) | Empleos de tecnología cerca de ti o remotos, con tu encaje explicado y lo que te falta; se actualiza solo con GitHub Actions | Angular 22 · Spring Boot 4 · TypeScript |
| [abaco](https://github.com/DiegoFranciscoG/abaco) · [demo](https://diegofranciscog.github.io/abaco/) | PWA gratuita para estudiar las carreras económicas y administrativas: 61 materias con fuentes oficiales, ejercicios y modo sin conexión | TypeScript |
| [helpdesk-net](https://github.com/DiegoFranciscoG/helpdesk-net) | Mesa de ayuda con SLA sobre el calendario laboral de Ecuador, tiempo real y sugerencias de IA con revisión humana | C# · .NET 10 · Blazor · SignalR |
| [unisfera](https://github.com/DiegoFranciscoG/unisfera) | ERP universitario: matrícula, notas, pagos y becas con cada regla aplicada en base de datos, dominio e interfaz | Spring Boot 4 · Angular 22 · PostgreSQL 18 |
| [hilvana](https://github.com/DiegoFranciscoG/hilvana) | Base local para atender clientes por WhatsApp, Instagram, Messenger y Shopify: conectores oficiales, claves en Vault y app Flutter | TypeScript · Deno · Flutter |
| [estrella](https://github.com/DiegoFranciscoG/estrella) · [demo](https://estrella-panel.netlify.app) | 12 programas web gratuitos de dibujo, CAD, BIM, 3D y análisis solar para estudiantes de arquitectura | TypeScript |
| [turno-de-noche-nodo](https://github.com/DiegoFranciscoG/turno-de-noche-nodo) | Videojuego 3D educativo para aprender a operar un centro de datos: nueve turnos con tareas reales de energía, redes y respaldos | TypeScript · Three.js |

### Otros proyectos

| Proyecto | Qué es | Stack |
|---|---|---|
| [HuellitasInteligentes](https://github.com/DiegoFranciscoG/HuellitasInteligentes) | Proyecto de titulación: plataforma IoT para el cuidado de mascotas con app móvil, web y dispositivos ESP32 | Spring Boot · Angular · Flutter · ESP32 · PostgreSQL |
| [athletesos](https://github.com/DiegoFranciscoG/athletesos) | App personal de aprendizaje: calistenia, artes marciales, ajedrez, vocabulario y trivia | Flutter · Spring Boot · PostgreSQL |
| [sistema-matricula-backend](https://github.com/DiegoFranciscoG/sistema-matricula-backend) | API REST de matrícula estudiantil | Spring Boot · JPA · MySQL |
| [ProyectoNube](https://github.com/DiegoFranciscoG/ProyectoNube) | Gestor de tareas con API REST documentada en OpenAPI | Spring Boot · MongoDB · React |
| [ENDPOINTEVALUACION](https://github.com/DiegoFranciscoG/ENDPOINTEVALUACION) | API académica de departamentos, profesores y cursos | Java 21 · Spring Boot 4 · MongoDB · Docker |
| [ServicioWEBSoapTaxi](https://github.com/DiegoFranciscoG/ServicioWEBSoapTaxi) | Publicación y consumo de servicios web SOAP con contrato WSDL | Java · SOAP · WSDL |

## Stack

| Área | Tecnologías |
|---|---|
| Backend | ![Java](https://img.shields.io/badge/Java-b07219?style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6db33f?style=flat-square&logo=springboot&logoColor=white) ![C#](https://img.shields.io/badge/C%23-178600?style=flat-square) ![.NET](https://img.shields.io/badge/.NET%2010-512bd4?style=flat-square&logo=dotnet&logoColor=white) ![Python](https://img.shields.io/badge/Python-3572a5?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| Frontend y móvil | ![Angular](https://img.shields.io/badge/Angular-dd0031?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white) ![Blazor](https://img.shields.io/badge/Blazor-512bd4?style=flat-square&logo=blazor&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569b?style=flat-square&logo=flutter&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7f52ff?style=flat-square&logo=kotlin&logoColor=white) |
| Datos e IA | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square) ![MongoDB](https://img.shields.io/badge/MongoDB-47a248?style=flat-square&logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-ee4c2c?style=flat-square&logo=pytorch&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX%20Runtime-005ced?style=flat-square&logo=onnx&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-f2c811?style=flat-square&logoColor=black) |
| Calidad y DevOps | ![JUnit 5](https://img.shields.io/badge/JUnit%205-25a162?style=flat-square&logo=junit5&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-291a3f?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-0a9edc?style=flat-square&logo=pytest&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white) |
| Seguridad y nube | ![OWASP](https://img.shields.io/badge/OWASP%20Top%2010-000000?style=flat-square&logo=owasp&logoColor=white) ![gitleaks](https://img.shields.io/badge/gitleaks-cc3333?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-232f3e?style=flat-square) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285f4?style=flat-square&logo=googlecloud&logoColor=white) |
| Otros lenguajes en proyectos | ![Rust](https://img.shields.io/badge/Rust-dea584?style=flat-square&logo=rust&logoColor=black) ![Elixir](https://img.shields.io/badge/Elixir-6e4a7e?style=flat-square&logo=elixir&logoColor=white) ![Zig](https://img.shields.io/badge/Zig-ec915c?style=flat-square&logo=zig&logoColor=black) ![Deno](https://img.shields.io/badge/Deno-000000?style=flat-square&logo=deno&logoColor=white) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.svg">
  <img alt="Lenguajes de mis repositorios públicos según la API de GitHub" src="assets/languages-light.svg" width="480">
</picture>

## Formación y certificaciones

**Tecnólogo Superior en Desarrollo de Software** · Instituto Superior Tecnológico del Azuay, Cuenca · 2026  
**Ingeniería, en homologación** · Universidad Católica de Cuenca · en curso

Certificados con enlace del emisor:

- **Programación:** [Python Essentials 1](https://www.credly.com/badges/707e941b-df50-477e-8e17-4ab937f76b21) · [Scientific Computing with Python](https://freecodecamp.org/certification/woasous/scientific-computing-with-python-v7) · [JavaScript Algorithms and Data Structures](https://freecodecamp.org/certification/woasous/javascript-algorithms-and-data-structures-v8) · [Aprende SQL](https://certificados.midudev.com/b500678e-f12c-4baa-b7f7-1880198e8a92.pdf)
- **IA y datos:** [Introduction to AI and Machine Learning on Google Cloud](https://www.skills.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/12655940) · [Introduction to Generative AI](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/5986729) · [Ciencia y Análisis de Datos](https://api.life-global.org/learning/api/certificates/0bff202b-7c11-47b2-968e-bddf03a8e724) · [Data Visualization with Power BI](https://www.mygreatlearning.com/certificate/HUUEZLFP)
- **Nube:** [Google Cloud Fundamentals: Core Infrastructure](https://www.skills.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8126586) · [Getting Started with Google Kubernetes Engine](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8335301) · [Essential Google Cloud Infrastructure: Core Services](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8289377)
- **Ciberseguridad:** [Introduction to Cybersecurity](https://www.credly.com/badges/8164aae8-5265-46de-98b3-9a6ef0eb8749)

<details>
<summary>Ver todos los certificados</summary>

**Nube e infraestructura**
- AWS Technical Essentials (Español LATAM) · AWS Training & Certification · 2026
- [Google Cloud Fundamentals: Core Infrastructure](https://www.skills.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8126586) · Google Cloud · 2024
- [Essential Google Cloud Infrastructure: Core Services](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8289377) · Google Cloud · 2024
- [Essential Google Cloud Infrastructure: Foundation](https://www.skills.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8190482) · Google Cloud · 2024
- [Elastic Google Cloud Infrastructure: Scaling and Automation](https://www.skills.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8323829) · Google Cloud · 2024
- [Getting Started with Google Kubernetes Engine](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8335301) · Google Cloud · 2024
- [Preparing for Your Associate Cloud Engineer Journey](https://www.skills.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8334221) · Google Cloud · 2024
- [Perform Foundational Infrastructure Tasks in Google Cloud](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/6942617) · Google Cloud · 2024
- [Google Cloud Computing Foundations: Networking](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/6729527) · Google Cloud · 2023
- [Google Cloud Computing Foundations: Infrastructure in Google Cloud](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/6684924) · Google Cloud · 2023
- [Google Cloud Computing Foundations: Cloud Computing Fundamentals](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/6604631) · Google Cloud · 2023
- [Cloud Computing](https://skillshop.exceedlms.com/student/award/8p8NWQ8m8qcptrZ25odujvMg) · Google · 2023

**Desarrollo de software y web**
- [Python Essentials 1](https://www.credly.com/badges/707e941b-df50-477e-8e17-4ab937f76b21) · Cisco · 2026
- [Aprende SQL desde cero](https://certificados.midudev.com/b500678e-f12c-4baa-b7f7-1880198e8a92.pdf) · midudev · 2026
- [Java Fundamentals Course For Beginners](https://www.udemy.com/certificate/UC-1baf6d53-8698-4557-a049-8031f9486556/) · Udemy · 2024
- [Bootstrap & React Bootcamp with Hands-On Projects](https://www.udemy.com/certificate/UC-585a9d40-28fa-4064-8f83-2118b43853c7/) · Udemy · 2024
- [Python Demonstrations For Practice Course](https://www.udemy.com/certificate/UC-7e472bf9-60f3-41e5-8f57-18fa44e1b52e/) · Udemy · 2024
- [JavaScript Algorithms and Data Structures](https://freecodecamp.org/certification/woasous/javascript-algorithms-and-data-structures-v8) · freeCodeCamp · 2024
- [Responsive Web Design](https://freecodecamp.org/espanol/certification/woasous/responsive-web-design) · freeCodeCamp · 2024
- [JavaScript](https://www.sololearn.com/certificates/CC-ZPM9DJ77) · Sololearn · 2025
- [CSS Avanzado](https://cursos.desafiolatam.com/certificates/p1br09o0fl) · Desafío Latam · 2024
- [Front End Development: HTML](https://www.mygreatlearning.com/certificate/KLXXUIGU) · Great Learning · 2024
- [Front End Development: CSS](https://www.mygreatlearning.com/certificate/NDSXKLTT) · Great Learning · 2024
- [Bases de Git y GitHub](https://cursos.desafiolatam.com/certificates/geovpuzfqx) · Desafío Latam · 2024
- [Introducción a las habilidades profesionales en el desarrollo de software](https://www.linkedin.com/learning/certificates/e58869164078c2d4f3cabd480691aea55c9543666259ea76615db55fa90714c5) · LinkedIn Learning · 2023
- [Fundamentos esenciales de la programación](https://www.linkedin.com/learning/certificates/039a47f82ef9805ee181b724df77d5c75bac6db0f7eb7ce37f9aebbde2a0fa61) · LinkedIn Learning · 2023
- [Fundamentos de la programación: más allá de lo básico](https://www.linkedin.com/learning/certificates/0aeb58980b70329f4c414e1ad70267848bb92fe917e0becb7d8f613c297dfb21) · LinkedIn Learning · 2023
- Curso de Introducción al Desarrollo Web: HTML y CSS · Google · 2022

**IA, datos y BI**
- [Introduction to AI and Machine Learning on Google Cloud](https://www.skills.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/12655940) · Google Cloud · 2024
- [Google Cloud Computing Foundations: Data, ML, and AI in Google Cloud](https://www.skills.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/8335259) · Google Cloud · 2024
- [Introduction to Generative AI](https://www.cloudskillsboost.google/public_profiles/04c17f59-c775-4c12-b411-5f681170dfa7/badges/5986729) · Google Cloud · 2023
- [Ciencia y Análisis de Datos](https://api.life-global.org/learning/api/certificates/0bff202b-7c11-47b2-968e-bddf03a8e724) · HP LIFE · 2026
- [Scientific Computing with Python](https://freecodecamp.org/certification/woasous/scientific-computing-with-python-v7) · freeCodeCamp · 2025
- [Data Visualization with Power BI](https://www.mygreatlearning.com/certificate/HUUEZLFP) · Great Learning · 2024
- [Get data with Power BI Desktop](https://learn.microsoft.com/en-us/users/diegofranciscograndazhingre-5198/achievements/45qn8ack) · Microsoft Learn · 2024
- [Use Excel Spreadsheets with Python](https://www.udemy.com/certificate/UC-ca0cacd7-6974-421f-9b88-ebfe99aa06a1/) · Udemy · 2024
- [Introduction to Data Analytics](https://simpli-web.app.link/e/f92o5YNRQIb) · Simplilearn · 2024
- Taller Mujer y el poder de los datos en los negocios (WiDS Cuenca) · EDEC EP · 2026

**Ciberseguridad e IoT**
- [Introduction to Cybersecurity](https://www.credly.com/badges/8164aae8-5265-46de-98b3-9a6ef0eb8749) · Cisco · 2026
- [Ciberseguridad en la era digital: protección de datos y desafíos emergentes](https://cursos.desafiolatam.com/certificates/7ddvxsb4d5) · Desafío Latam · 2024
- Introducción a IoT · Cisco · 2023

**Complementarios**
- [English for Developers & IT Professionals](https://cursos.desafiolatam.com/certificates/boad1qvy6b) · Desafío Latam · 2024
- [La planificación estratégica en la era de la IA](https://api.life-global.org/learning/api/certificates/1b332521-86be-479e-aa52-31bfca2c2219) · HP LIFE · 2026
- [Excel para principiantes enfocado a los negocios](https://www.udemy.com/certificate/UC-38026699-50e8-4cb1-91b8-f17bf8254a52/) · Udemy · 2024
- [Advanced Microsoft Word With Job Success](https://www.udemy.com/certificate/UC-58c6a306-3544-4f0e-8788-8692bcfcaa80/) · Udemy · 2025
- Fundamentos de Marketing Digital · Google · 2022

Lista completa en [LinkedIn](https://www.linkedin.com/in/diego-francisco-g-61b793254/details/certifications/).

</details>

## Contacto

[LinkedIn](https://www.linkedin.com/in/diego-francisco-g-61b793254/) · [Portafolio](https://diegofranciscog.github.io/) · [Instagram](https://www.instagram.com/diego.granda.z/) · [Aldaba Software](https://aldaba-software.netlify.app/) · Cuenca, Ecuador · Español nativo, inglés técnico
