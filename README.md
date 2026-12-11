<div align="center">

# Eduardo Yauri

**AI Systems & Full-Stack Engineer · MCP & AI Agent Infrastructure · Applied Research**

Barcelona, Spain · Human Intelligence + Artificial Intelligence

[Español](#español) · [English](#english)

[Web profesional e investigación](https://eduardoyauriluna.com/) · [LinkedIn](https://www.linkedin.com/in/eduardoyauriluna/) · [Emmake](https://www.emmake.com/) · [Kairoseth](https://kairoseth.com/)

</div>

---

## Español

### Sobre mí

Soy Eduardo Yauri, desarrollador Full Stack, consultor de estrategia digital e investigador en formación. Combino ingeniería de software, inteligencia artificial aplicada y visión de negocio para construir sistemas digitales útiles, seguros, mantenibles y medibles.

Mi trabajo abarca desde la investigación de sistemas generativos y la integración de agentes de IA hasta plataformas empresariales, automatización, comercio electrónico, SEO/GEO y transformación digital.

### Ecosistema de productos

| Iniciativa | Propósito |
| --- | --- |
| [Kairoseth](https://kairoseth.com/) | Ecosistema de software, integración de agentes de IA, automatización y extensiones empresariales. |
| [IA Empleado](https://iaempleado.com/) | Empleados y equipos de IA orientados a procesos empresariales. [Web comercial: código y documentación](https://github.com/Emmakex/ia-empleado-web). |
| [Emmake](https://www.emmake.com/) | Consultoría, desarrollo, estrategia digital e integración tecnológica. |
| [GSLHub](https://github.com/gslhub) | Investigación aplicada sobre descubrimiento, citación, selección y recomendación de información mediante IA generativa. |

### Infraestructura MCP y agentes de IA

Diseño y desarrollo servidores **Model Context Protocol (MCP)** propios para conectar asistentes y agentes de IA con sistemas empresariales reales. El objetivo no es solo conversar: es proporcionar herramientas de negocio con autorización explícita, ejecución acotada y resultados verificables.

| Sistema | Capacidad y madurez documentada |
| --- | --- |
| [Mail Manager](https://github.com/Emmakex/mail-manager) | MCP multibuzón autenticado para lectura, borradores y gestión de PDF. v0.4.0: aprobación independiente y canal comercial de envío revisado activado; envío directo por MCP deshabilitado. Entrega externa aún no verificada en la documentación de la versión. |
| [Social Media Manager](https://github.com/Emmakex/social-media-manager) | MCP para publicación social con OAuth oficial, aprobación humana y recibos. Piloto real de publicación de texto en LinkedIn completado; multimedia y otras redes no certificadas por ese piloto. |
| [Mobility Manager](https://github.com/Emmakex/mobility-manager) | MCP autenticado para CRM, flota e inventario: panel, consultas limitadas y cálculos; piloto remoto con ChatGPT validado. Escrituras CRM deshabilitadas. |
| [Site Manager](https://github.com/Emmakex/Site-Manager) | Gobernanza web mediante GitHub Actions, Command Gateway y MCP de producción: descubrimiento, planificación, aplicación autorizada, verificación y rollback. |
| [Fliparas](https://fliparas.com/) | Plataforma de viajes con integración MCP privada de catálogo en desarrollo y validación; no se afirma disponibilidad general ni escritura en catálogo. |
| [Agent Bridge](https://github.com/Emmakex/kairoseth-agent-bridge) | Runtime de integración con adaptadores MCP y A2A, contratos de herramientas, políticas, aprobaciones y auditoría. |

**Patrones de arquitectura desarrollados:** servidores MCP en TypeScript/Node.js, herramientas tipadas y validación de esquemas, transporte HTTPS autenticado, OAuth 2.0/OIDC con PKCE y MFA donde corresponde, identidad privada, permisos mínimos, separación de lectura y escritura, aprobación humana, idempotencia, reconciliación de resultados ambiguos, trazabilidad y recuperación. Despliegues autogestionados, aislamiento de servicios y CI/CD con GitHub Actions.

Las capacidades varían por producto y entorno. Los pilotos y las validaciones técnicas no equivalen a certificaciones externas ni a disponibilidad comercial general.

### Proyectos destacados

#### IA, agentes y automatización

| Proyecto | Descripción |
| --- | --- |
| [Agent Bridge](https://github.com/Emmakex/kairoseth-agent-bridge) | Capa de ejecución e integración de agentes de IA con sistemas empresariales mediante contratos de herramientas. |
| [Social Media Manager](https://github.com/Emmakex/social-media-manager) | Publicación social mediante MCP, OAuth oficial, aprobación humana y trazabilidad. Primer piloto de publicación de texto en LinkedIn completado. |
| [Mail Manager](https://github.com/Emmakex/mail-manager) | Gateway multibuzón autogestionado mediante IMAP/SMTP y MCP autenticado, con revisión humana de comunicaciones comerciales. |
| [Site Manager](https://github.com/Emmakex/Site-Manager) | Plano de control para gobernar sitios web: inspeccionar, planificar, aplicar, verificar y revertir cambios. WordPress es el primer adaptador. |
| [Lead Assistant](https://github.com/Emmakex/lead-assistant) | Asistente conversacional de IA para captación y cualificación de leads en WordPress. |
| [Work Manager / Gestor de Trabajo](https://github.com/Emmakex/Kairoseth-Command-Center) | Proyectos, tareas, hitos, decisiones y actividad operativa. |

#### Integraciones y software empresarial

| Proyecto | Descripción |
| --- | --- |
| [Integration Gateway](https://github.com/Emmakex/integration-gateway) | Gateway MIT para REST, SOAP/XML, webhooks firmados y procesos asíncronos. |
| [Open Travel Platform](https://github.com/Emmakex/open-travel-platform) | Starter MIT independiente de proveedores para agencias, catálogos y reservas de viajes. |
| [DeCA Transporte](https://github.com/Emmakex/puente-deca) | Documentación electrónica de control administrativo para transporte, conectores y API. |
| [Puente VeriFactu](https://github.com/Emmakex/puente-verifactu) | Integración de sistemas de facturación con VERI*FACTU; candidato a release, aún no destinado a producción. |
| [Kairoseth Product Security / CRA OS](https://github.com/Emmakex/Kairoseth-Product-Security) | Gestión de seguridad de producto, vulnerabilidades, SBOM y evidencias regulatorias; no implica certificación de cumplimiento. |

#### WordPress, comercio electrónico y visibilidad digital

| Proyecto | Descripción |
| --- | --- |
| [AI Search Optimizer](https://github.com/Emmakex/ai-search-optimizer) | Optimización para búsqueda generativa y llms.txt en WordPress/WooCommerce. |
| [AI Transparency](https://github.com/Emmakex/AI-Transparency) | Transparencia del uso de IA en WordPress. |
| [WooCommerce Variable Manager](https://github.com/Emmakex/woocommerce-variable-manager) | Gestión de plantillas y productos configurables en WooCommerce (beta). |
| [PrestaShop Client Care](https://github.com/Emmakex/prestashop-client-care) | Atención al cliente, incidencias de pedidos y seguimiento de envíos (beta). |

#### Laboratorio de innovación

| Proyecto | Descripción |
| --- | --- |
| [Tokentiva](https://github.com/Emmakex/tokentiva) | Infraestructura B2B para operaciones de tokenización de activos reales (alpha). |
| [AERVIGIA](https://github.com/Emmakex/aervigia-drone-detection) | Prototipo de conciencia situacional pasiva del espacio aéreo; observaciones simuladas, sin detección real en vivo. |
| [TactiTwin](https://github.com/Emmakex/tactitwin) | Inteligencia táctica de fútbol y simulación reproducible de escenarios de partido. |

### Investigación y formación

Mis líneas de interés incluyen IA generativa, sistemas autónomos, transformación digital, evaluación de sistemas de información y Generative Engine Optimization (GEO).

- [Identidad investigadora y web académica](https://eduardoyauriluna.com/) · [Repositorio de investigación](https://github.com/Emmakex/eduardoyauriluna-research).
- [GSLHub](https://github.com/gslhub): [plataforma](https://github.com/gslhub/website), [metodología](https://github.com/gslhub/research), [benchmarks](https://github.com/gslhub/benchmarks), [software](https://github.com/gslhub/software) y [documentación](https://github.com/gslhub/docs).
- [@gslhub/metrics-core](https://github.com/gslhub/software/tree/main/packages/metrics-core): implementaciones deterministas y auditables de las métricas AIR, CR, MCP y RCR.

Mi formación de posgrado combina IA y Front End, transformación digital, estrategia y creatividad publicitaria, y marketing digital internacional.

### Principios de ingeniería

Arquitectura modular y desacoplada · seguridad por diseño · mínimo privilegio · aprobación humana para acciones sensibles · trazabilidad · pruebas automatizadas · accesibilidad · verificación y rollback · investigación reproducible.

---

## English

### About me

I'm Eduardo Yauri, a full-stack developer, digital strategy consultant and developing researcher. I combine software engineering, applied AI and business strategy to build useful, secure, maintainable and measurable digital systems.

My work spans generative AI research, agent integrations, enterprise platforms, automation, e-commerce, SEO/GEO and digital transformation.

### Product ecosystem

| Initiative | Purpose |
| --- | --- |
| [Kairoseth](https://kairoseth.com/) | Software ecosystem for AI agent integrations, automation and enterprise extensions. |
| [IA Empleado](https://iaempleado.com/) | AI employees and teams for business processes. [Public website code and documentation](https://github.com/Emmakex/ia-empleado-web). |
| [Emmake](https://www.emmake.com/) | Consulting, software development, digital strategy and technology integration. |
| [GSLHub](https://github.com/gslhub) | Applied research into how generative AI discovers, cites, selects and recommends information. |

### MCP infrastructure and AI agents

I design and develop first-party **Model Context Protocol (MCP)** servers that connect AI assistants and agents to real business systems. The goal goes beyond conversation: bounded business tools with explicit authorization and verifiable outcomes.

| System | Documented capabilities and maturity |
| --- | --- |
| [Mail Manager](https://github.com/Emmakex/mail-manager) | Authenticated multi-mailbox MCP for reads, drafts and PDF workflows. v0.4.0: independent approval and reviewed commercial dispatch channel activated; direct MCP sending disabled. External delivery not yet verified in the release documentation. |
| [Social Media Manager](https://github.com/Emmakex/social-media-manager) | MCP social publishing with official OAuth, human approval and provider receipts. Live LinkedIn text-publishing pilot completed; media and other networks not certified by that pilot. |
| [Mobility Manager](https://github.com/Emmakex/mobility-manager) | Authenticated MCP for CRM, fleet and inventory: dashboard, bounded record reads and calculations; remote ChatGPT pilot validated. CRM writes disabled. |
| [Site Manager](https://github.com/Emmakex/Site-Manager) | Website governance through GitHub Actions, Command Gateway and production MCP: discovery, planning, authorized application, verification and rollback. |
| [Fliparas](https://fliparas.com/) | Travel platform with private catalogue MCP integration under development and validation; no claim of general availability or catalogue writes. |
| [Agent Bridge](https://github.com/Emmakex/kairoseth-agent-bridge) | Integration runtime with MCP and A2A adapters, tool contracts, policy enforcement, approvals and audit. |

**Implemented architectural patterns:** TypeScript/Node.js MCP servers, typed tools and schema validation, authenticated HTTPS transport, OAuth 2.0/OIDC with PKCE and MFA where applicable, private identity, least privilege, read/write separation, human approval, idempotency, ambiguous-outcome reconciliation, auditability and recovery. Self-hosted deployments, service isolation and GitHub Actions CI/CD.

Capabilities vary by product and environment. Pilots and technical validations do not constitute external certifications or general commercial availability.

### Featured projects

#### AI, agents and automation

| Project | Description |
| --- | --- |
| [Agent Bridge](https://github.com/Emmakex/kairoseth-agent-bridge) | AI agent execution and business-system integration through tool contracts. |
| [Social Media Manager](https://github.com/Emmakex/social-media-manager) | MCP-controlled social publishing with official OAuth, human approval and auditability. First LinkedIn text-publishing pilot completed. |
| [Mail Manager](https://github.com/Emmakex/mail-manager) | Self-hosted multi-mailbox IMAP/SMTP gateway with authenticated MCP and human-reviewed commercial communications. |
| [Site Manager](https://github.com/Emmakex/Site-Manager) | Website governance control plane: inspect, plan, apply, verify and roll back. WordPress is the first adapter. |
| [Lead Assistant](https://github.com/Emmakex/lead-assistant) | Conversational AI for lead capture and qualification in WordPress. |
| [Work Manager](https://github.com/Emmakex/Kairoseth-Command-Center) | Project, task, milestone, decision and operational activity management. |

#### Enterprise software and integrations

| Project | Description |
| --- | --- |
| [Integration Gateway](https://github.com/Emmakex/integration-gateway) | MIT-licensed gateway for REST, SOAP/XML, signed webhooks and asynchronous workflows. |
| [Open Travel Platform](https://github.com/Emmakex/open-travel-platform) | MIT-licensed, vendor-neutral travel catalogue and booking starter. |
| [DeCA Transporte](https://github.com/Emmakex/puente-deca) | Electronic administrative transport documentation, connectors and API. |
| [Puente VeriFactu](https://github.com/Emmakex/puente-verifactu) | Invoicing-system integration with VERI*FACTU; release candidate, not yet intended for production. |
| [Kairoseth Product Security / CRA OS](https://github.com/Emmakex/Kairoseth-Product-Security) | Product security, vulnerabilities, SBOM and regulatory evidence workflows; not a compliance certification. |

#### WordPress, e-commerce and digital visibility

| Project | Description |
| --- | --- |
| [AI Search Optimizer](https://github.com/Emmakex/ai-search-optimizer) | Generative search and llms.txt optimization for WordPress/WooCommerce. |
| [AI Transparency](https://github.com/Emmakex/AI-Transparency) | AI usage transparency for WordPress. |
| [WooCommerce Variable Manager](https://github.com/Emmakex/woocommerce-variable-manager) | Reusable templates and configurable products for WooCommerce (beta). |
| [PrestaShop Client Care](https://github.com/Emmakex/prestashop-client-care) | Customer support, order-related issues and shipment tracking (beta). |

#### Innovation lab

| Project | Description |
| --- | --- |
| [Tokentiva](https://github.com/Emmakex/tokentiva) | B2B infrastructure for real-world asset tokenization operations (alpha). |
| [AERVIGIA](https://github.com/Emmakex/aervigia-drone-detection) | Passive airspace awareness prototype; simulated observations, no live detection. |
| [TactiTwin](https://github.com/Emmakex/tactitwin) | Football tactical intelligence and reproducible match-scenario simulation. |

### Research and education

My research interests include generative AI, autonomous systems, digital transformation, information-system evaluation and Generative Engine Optimization (GEO).

- [Research identity and academic website](https://eduardoyauriluna.com/) · [Research repository](https://github.com/Emmakex/eduardoyauriluna-research).
- [GSLHub](https://github.com/gslhub): [platform](https://github.com/gslhub/website), [methodology](https://github.com/gslhub/research), [benchmarks](https://github.com/gslhub/benchmarks), [software](https://github.com/gslhub/software) and [documentation](https://github.com/gslhub/docs).
- [@gslhub/metrics-core](https://github.com/gslhub/software/tree/main/packages/metrics-core): deterministic and auditable implementations of AIR, CR, MCP and RCR metrics.

My postgraduate education combines AI and front-end development, digital transformation, advertising strategy and creativity, and international digital marketing.

### Engineering principles

Modular, decoupled architecture · security by design · least privilege · human approval for sensitive actions · auditability · automated testing · accessibility · verification and rollback · reproducible research.

---

## Documentation hub / Centro de documentación

[Public repository portfolio](docs/PORTFOLIO.md) · [Documentation standard](docs/DOCUMENTATION_STANDARD.md) · [Reusable README template](docs/README_TEMPLATE.md)

Explore the complete public product and research catalogue, repository metadata recommendations and shared documentation standards.

Consulta el catálogo completo de productos e investigación públicos, las propuestas de metadatos de repositorios y el estándar común de documentación.

---

## Technology & capabilities / Tecnologías y capacidades

| Area / Área | Technologies & capabilities / Tecnologías y capacidades |
| --- | --- |
| AI & automation | LLMs, AI agents, Model Context Protocol (MCP) servers and tools, A2A adapters, tool contracts, evaluation, human-in-the-loop workflows |
| MCP & enterprise connectivity | Official MCP SDK, TypeScript, authenticated remote tool gateways, REST, IMAP/SMTP, Google Sheets, LinkedIn API, WordPress adapters |
| Identity & execution governance | OAuth 2.0, OIDC, PKCE, MFA/TOTP, Keycloak, scoped authorization, read/write isolation, approval-bound execution, idempotency, audit and reconciliation |
| Frontend | JavaScript, TypeScript, React, Next.js, Vue.js, Angular, HTML, CSS |
| Backend | Node.js, Fastify, Express, Python, PHP, Laravel, REST, SOAP/XML, webhooks |
| Data & CMS | MongoDB, PostgreSQL, MySQL, Payload CMS, Strapi |
| Commerce | WordPress, WooCommerce, PrestaShop |
| DevOps & security | Linux, Docker, systemd, Caddy, self-hosted runtimes, GitHub Actions / Command Gateway, CI/CD, TLS, RBAC, testing, dependency auditing |
| Digital strategy | SEO, GEO, WPO, SEA, analytics, conversion optimization, digital transformation |

## Collaboration / Colaboración

Open to professional opportunities, B2B collaborations and applied research in AI, software engineering, enterprise integrations, automation and digital transformation.

Abierto a oportunidades profesionales, colaboraciones B2B e investigación aplicada en IA, ingeniería de software, integraciones empresariales, automatización y transformación digital.

[LinkedIn](https://www.linkedin.com/in/eduardoyauriluna/) · [Personal & research website](https://eduardoyauriluna.com/) · [Emmake](https://www.emmake.com/) · [Kairoseth](https://kairoseth.com/)

## Repository licenses / Licencias de los repositorios

This profile includes open-source projects and publicly visible proprietary projects. Public visibility does not grant permission to reuse, modify or redistribute software. Please consult the individual repository's LICENSE and third-party notices.

Este perfil incluye proyectos de código abierto y proyectos propietarios con repositorios públicos. La visibilidad pública no concede derechos de reutilización, modificación o redistribución. Consulta la licencia y los avisos de terceros de cada repositorio.

<div align="center">

[View all public repositories / Ver todos los repositorios públicos](https://github.com/Emmakex?tab=repositories)

Copyright © 2026 Eduardo Yauri

</div>
