<p align="center">
  <img src="assets/banner.svg" alt="José Alberto Yair Ángeles Conde · Desarrollador Full Stack, Back-End PHP (Laravel) y Python, líder técnico y desarrollo con agentes de IA" width="100%" />
</p>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jos%C3%A9-alberto-yair-%C3%A1ngeles-conde-17a540123/)
[![Email](https://img.shields.io/badge/Email-pospp43%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pospp43@gmail.com)
[![Portafolio](https://img.shields.io/badge/Portafolio-jayacnexodevs.github.io-24292F?style=for-the-badge&logo=githubpages&logoColor=white)](https://jayacnexodevs.github.io)
![Ubicación](https://img.shields.io/badge/Estado_de_M%C3%A9xico-Disponible_para_remoto-2EA043?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

---

## 🚀 Sobre mí

Ingeniero en Sistemas Computacionales con **más de 7 años** construyendo software en producción: **ERPs, e-commerce, puntos de venta multi-tenant, APIs REST y plataformas de datos**.

- 💼 Hoy: **Desarrollador Full Stack en EnviaFlores.com** (remoto, desde 2023). Trabajo en el backend de la tienda en línea y en su ecosistema de servicios de pedidos, pagos y finanzas.
- 👥 Antes: **Líder técnico de un equipo de 7 desarrolladores** en Grupo Panamotors. Llevé el ERP interno de los requerimientos a producción, con Django, Laravel y AWS.
- 🤖 **Desarrollo con IA todos los días.** Orquesto agentes y subagentes de código (Claude Code y Codex), diseño skills reutilizables y llevo cada cambio del issue al PR con validación independiente.
- 🧪 Me importa la calidad medible: pruebas automatizadas, contratos OpenAPI, CI, pruebas de carga, observabilidad y seguridad desde el diseño.
- 📈 **Más de 1,400 commits** en los últimos proyectos, casi todos en repositorios privados de organizaciones. Puedo mostrar el código y las demos en una entrevista.

```php
<?php

namespace JAYACNexoDevs;

final class JoseAngeles extends Developer
{
    public array $busco = ['Back-End', 'Full Stack', 'Tech Lead'];
    public string $modalidad = 'Remoto';

    public function stack(): array
    {
        return [
            'diario'  => ['PHP 8', 'Laravel', 'CakePHP', 'MySQL', 'Redis', 'Docker'],
            'también' => ['Python', 'Django', 'FastAPI', 'PostgreSQL', 'TypeScript', 'React Native'],
            'ia'      => ['Claude Code', 'Codex', 'agentes y subagentes', 'skills propias'],
        ];
    }

    public function reglas(): array
    {
        return [
            'Nadie valida ni integra su propio cambio, tampoco un agente.',
            'Si la prueba no se ejecutó, no se dice que pasó.',
            'Un issue, un PR completo: nada de entregas a medias.',
            'Cada tarea va al modelo más barato que la hace bien.',
        ];
    }
}
```

## 📊 En números

<table>
  <tr>
    <td align="center" width="20%"><h2>7+</h2><sub>años construyendo<br/>software en producción</sub></td>
    <td align="center" width="20%"><h2>7</h2><sub>desarrolladores liderados<br/>en Grupo Panamotors</sub></td>
    <td align="center" width="20%"><h2>1,400+</h2><sub>commits míos<br/>en 16 repositorios</sub></td>
    <td align="center" width="20%"><h2>5</h2><sub>servicios en mi sandbox<br/>Docker de EnviaFlores</sub></td>
    <td align="center" width="20%"><h2>4</h2><sub>roles de agentes en mi<br/>flujo del issue a main</sub></td>
  </tr>
</table>

---

## 🤖 Cómo trabajo con IA (no solo "uso ChatGPT")

Uso la IA como un **equipo de ingeniería con roles, reglas y evidencia**, no como un autocompletado.

```mermaid
flowchart LR
  I["📋 Issue"] --> A["🔎 Analizador<br/>criterios verificables"]
  A --> W["🛠️ Implementador<br/>rama exclusiva + PR"]
  W --> V["✅ Validador independiente<br/>pruebas y evidencia local"]
  V -->|Correcciones| W
  V -->|Aprobado| C["🔀 Coordinador<br/>merge a main"]
  C --> X["🏁 Issue cerrado"]
```

| Qué hago | Cómo lo hago |
|---|---|
| **Flujo agéntico propio: Agent Workflow Playbook** | Metodología que escribí para llevar cambios del **issue a `main`**. Roles separados de **analizador, implementador, validador y coordinador**. Rama exclusiva por issue, PR con `Closes #N` y estados por etiquetas (`cycle:*`, `pr:*`). Ningún agente valida ni integra su propio cambio. |
| **Enrutamiento de modelos por costo** | Cada tarea va al modelo más barato que la hace bien: **ligero** (Haiku / mini) para tareas mecánicas, **estándar** (Sonnet) para implementar y **fuerte** (Opus) para analizar y validar. Equivalencias en Claude y Codex. |
| **Skills y subagentes para Claude Code** | Creé skills completas que producen **videos animados 2D/3D narrados** (Whisper + Blender), un **editor de video con IA** y un **revisor de guiones** contra las políticas de YouTube, TikTok y Meta. |
| **LLMs dentro de productos** | Asistente virtual con OpenAI (opcional, por configuración). **Redacción de PII y secretos** antes de enviar prompts al proveedor, con opt-in por tenant. Control de **gasto de tokens** por tarea con topes y pausa automática. |
| **Automatización con guardas de seguridad** | Pipeline diario que lee páginas oficiales, detecta cambios y abre un **PR con propuesta de un LLM** (Groq, con Claude de respaldo). Solo se fusiona solo si cada cambio trae su **cita textual**, no se suaviza ninguna regla y el CI pasa. Bloquea **instrucciones escondidas** (prompt injection) y enlaces ajenos. |
| **Revisión y verificación asistida** | Los agentes analizan issues, revisan código y **comparan respuestas HTTP entre ramas** en un sandbox Docker antes de cada Pull Request. |

> La IA me hace más rápido. La disciplina de pruebas, revisión y evidencia es lo que hace que el resultado sea confiable.

---

## 🛠️ Stack técnico

<p>
  <img src="https://skillicons.dev/icons?i=php,laravel,py,django,fastapi,nodejs&theme=dark" alt="Back-End: PHP, Laravel, Python, Django, FastAPI, Node.js" /><br/>
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,tailwind,tauri&theme=dark" alt="Front-End y móvil: TypeScript, JavaScript, React Native, Next.js, Tailwind CSS, Tauri" /><br/>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,sqlite,redis,docker,aws,githubactions,linux,nginx&theme=dark" alt="Datos e infraestructura: MySQL, PostgreSQL, SQLite, Redis, Docker, AWS, GitHub Actions, Linux, Nginx" /><br/>
  <img src="https://skillicons.dev/icons?i=grafana,prometheus,sentry,blender&theme=dark" alt="Observabilidad y más: Grafana, Prometheus, Sentry, Blender" />
</p>

**También:** CakePHP · Django REST Framework · OpenAPI · PHPUnit / Pest · Pytest · Locust · Jira · Whisper.

**Inteligencia artificial:**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![Agentes](https://img.shields.io/badge/Agentes_y_subagentes-6E40C9?style=flat-square)
![Skills](https://img.shields.io/badge/Skills_propias-6E40C9?style=flat-square)
![Prompt engineering](https://img.shields.io/badge/Prompt_engineering-6E40C9?style=flat-square)

---

## 💼 Experiencia y trayectoria

```mermaid
timeline
    2017 : Iacsitec · Desarrollador Web Jr
         : Walmart de México · Subjefe de Sistemas
    2019 : Grupo Panamotors · Líder técnico de 7 devs
         : ERP con Django, Laravel y AWS
    2023 : EnviaFlores.com · Full Stack remoto
    2026 : Agent Workflow Playbook · desarrollo con agentes
         : POS multi-tenant · Aurora Trading · Estudio de video con IA
```

**EnviaFlores.com** · Desarrollador Full Stack · 11/2023 – hoy · Remoto
- Desarrollo y mantengo el backend de la tienda en línea con **PHP, Laravel, CakePHP y MySQL**, integrado con los servicios de pagos, finanzas y procesamiento de pedidos.
- Construí un **sandbox local aislado en Docker** que levanta **5 servicios** del ecosistema con MySQL, Redis y daemon de colas propios. Sirve para probar cambios sin tocar bases ni redes remotas.
- Diseñé **pruebas de carga con Locust** que simulan los flujos completos de Web y App: registro, catálogo, carrito, ventanas de entrega, orden y pago.
- Uso agentes de IA para análisis de issues, implementación, revisión de código y comparación de respuestas HTTP entre ramas.

**Grupo Panamotors** · Líder técnico y Desarrollador Back-End · 06/2019 – 11/2023
- Lideré a **7 desarrolladores** en el ERP interno: requerimientos con las áreas de negocio, tareas en Jira y revisión de código.
- Desarrollé módulos con **Python, Django, DRF y PostgreSQL**, y con **PHP, Laravel y MySQL**. Diseñé **APIs REST** para integrar el ERP con otros sistemas internos.
- Administré la infraestructura en **AWS** (EC2, S3, Route 53, IAM, Certificate Manager, Load Balancer) y contenericé servicios con Docker.

---

## 🧩 Proyectos destacados

> Los repositorios son **privados** (organizaciones CodeWave Innovations, JAYAC Projects y Nexo Devs). Con gusto muestro código, arquitectura y demos en entrevista.

### 🧾 POS multi-tenant · Punto de venta dockerizado
`Laravel` `PostgreSQL` `Redis` `React Native / Expo` `Next.js` `FastAPI` `Docker` `GitHub Actions`

Plataforma de punto de venta con **API REST en Laravel**, app móvil, **panel web multi-tenant** y **microservicio de analítica e IA**. Proyecto de equipo con más de 1,800 commits; mis aportes (160+ commits):

<p align="center">
  <img src="assets/pos-web.jpg" alt="POS: personalización de marca en la versión web, tema oscuro" width="66%" />
  <img src="assets/pos-mobile.jpg" alt="POS: la misma pantalla en la app móvil" width="29%" />
  <br><sub>Tokens neutros y temas por color de acento que implementé, en web y móvil.</sub>
</p>

- **Inventario:** kardex por producto con auditoría de movimientos, ajustes clasificados y valorizados, y **reportes de merma con exportación**.
- **Seguridad:** escáner de **SQL raw inseguro en CI**, validación y saneamiento de archivos subidos, saneamiento de logs de proveedores, **redacción de PII antes de llamar al LLM** y alcance por tienda en operaciones sensibles (pruebas negativas cross-tenant).
- **Calidad y arquitectura:** **contratos OpenAPI validados** para backend, app y panel. Extracción de lógica a **capa de servicios** (pedidos, reembolsos, reportes, restaurante). **Correlation IDs** para observabilidad.
- **UX:** tokens de diseño unificados, navegación responsive (tabs móviles y menú lateral), confirmaciones dentro de la app y mejoras de contraste y accesibilidad.

### 📊 Aurora Trading · Plataforma propia de gráficos y estrategias
`TypeScript` `Node.js 22` `SQLite` `Web Workers` `Tauri (Rust)` `Docker` `GitHub Actions`

Plataforma web y de escritorio construida casi por completo por mí (**380+ commits**) con mi flujo de agentes.

- Motor de gráficos propio con **79 herramientas de dibujo y 77 indicadores**, más ejecución de **Pine Script** (PineTS) en un **Web Worker** para no bloquear la interfaz.
- Datos de mercado de **Binance, Bybit y BingX**, con caché, historial paginado, reintentos con espera progresiva y alertas de precio evaluadas en el servidor.
- **Cuentas, planes y suscripciones** con cuotas exigidas por el servidor, panel de administración e historial de cambios auditado.
- **Sistema de diseño** con tokens, galería y editor de temas guardados por cuenta, y un **check de CI** que rechaza colores y tamaños sueltos.
- App de **escritorio nativa con Tauri** y compilaciones de prueba en CI.

### 🤖 Bots de trading algorítmico (investigación con rigor)
`Python` `Arquitectura hexagonal` `Docker` `SQLite WAL` `Prometheus` `CI`

Dos motores de trading (**650+ commits** en el principal), diseñados para **no engañarse con resultados**:

- **Arquitectura hexagonal** (dominio, engines, runners, adapters), **API web y panel de administración**, validación de OpenAPI y documentación en el pipeline.
- **Backtesting** con costos reales (comisión, spread, slippage, funding, latencia, liquidación), **walk-forward fuera de muestra, Monte Carlo** y desglose por régimen de mercado.
- **Paper trading** persistente, **OMS idempotente**, reconciliación con el exchange, **kill switch**, límites de pérdida y escalera paper → sandbox. El modo real queda bloqueado por compuertas de seguridad.
- Operación seria: migraciones versionadas, **backups con manifiesto SHA-256 y simulacro de restauración**, logs JSON, métricas Prometheus, alertas por webhook/Telegram y contenedores **sin root con sistema de archivos de solo lectura**.

### 📱 MobilProject · Compraventa y reparación de dispositivos
`PHP 8.4` `Laravel 12` `Tailwind CSS 4` `MySQL 8.4` `Docker` `OpenAI`

Sistema completo para un negocio real (**150 commits, autor único**):

<p align="center">
  <img src="assets/mobilproject-resumen.png" alt="MobilProject: panel de resumen del negocio" width="39%" />
  <img src="assets/mobilproject-login.png" alt="MobilProject: pantalla de acceso, tema oscuro" width="56%" />
  <br><sub>Panel de resumen y pantalla de acceso (entorno de demostración, datos ficticios).</sub>
</p>

- Inventario con **kardex permanente y costo promedio**, ventas mixtas, anticipos, cortes de caja, garantías, códigos de barras y venta con escáner.
- Recepción de reparaciones con **contratos PDF versionados**, evidencia de firma, presupuesto y entrega; despiece de equipos con autorización por otra persona.
- **Auditoría inalterable protegida con permisos y triggers de MySQL**: la aplicación no puede editar ni borrar el historial.
- Roles y permisos configurables, catálogo público con contacto por WhatsApp, reportes con exportación CSV y **asistente virtual con IA** opcional.

### 🎬 Estudio de video con IA · Skills de Claude Code
`JavaScript` `Python` `Whisper` `Blender` `Claude Code` `Docker`

Ecosistema propio para producir contenido de extremo a extremo (**250+ commits** entre los repositorios):

<p align="center">
  <img src="assets/videos-2d-estilos.jpg" alt="Misma escena renderizada en 8 estilos 2D" width="100%" />
  <br><sub>La misma escena en 8 estilos 2D generados por el motor.</sub>
  <br><br>
  <img src="assets/videos-3d-estilos.jpg" alt="Misma escena renderizada en 8 looks 3D con Blender" width="100%" />
  <br><sub>Y en 8 looks 3D renderizados con Blender.</sub>
</p>

- **Estudio 2D/3D:** app web que convierte una voz y un guion en un **video animado narrado en MP4**. Marcas de tiempo con Whisper, tomas 2D y 3D (Blender), música, efectos y metadatos para YouTube y Shorts.
- **Editor IA:** edita un video grabado hablando. Elige la mejor toma contra el guion, quita silencios y muletillas, limpia la voz, pone subtítulos animados y entrega 3 shorts, miniaturas y metadatos por red.
- **Candado de políticas** con revisión por LLM, **registro de gasto de tokens** por tarea y canal, topes de presupuesto y pruebas automáticas con un Claude simulado que no gasta el plan.

### 🧪 Herramientas de calidad y entornos
`Docker` `Bash` `Locust` `Python` `Laravel Sail` `Pest`

- **Sandbox Docker** de un ecosistema e-commerce de 5 servicios: red interna, puertos solo en `127.0.0.1`, daemon de colas con reinicio automático al cambiar código o rama.
- **Pruebas de carga con Locust** para flujos Web y App de punta a punta.
- **Plantillas base de Laravel** con Sail, Pest y PHP-CS-Fixer, y entornos Laravel + Orchid en Docker.

---

## 🎓 Educación y certificaciones

- **Ingeniería en Sistemas Computacionales** (Titulado). Tecnológico de Estudios Superiores de Jocotitlán (TESJo).
- Platzi (2022): Curso Básico de Django · Python Intermedio · Curso Básico de Python.

## 🌎 Idiomas

- Español: nativo.
- Inglés: básico (A2), lectura de documentación técnica.

---

<details>
<summary><b>🇺🇸 English summary</b></summary>

<br>

**Full Stack Developer** (PHP/Laravel, Python/Django/FastAPI, TypeScript) with **7+ years** shipping ERPs, e-commerce, multi-tenant POS systems and REST APIs. Currently at **EnviaFlores.com** (remote). Previously **tech lead of a 7-person team** building an internal ERP on AWS.

I build software **with AI agents every day** (Claude Code, Codex). I wrote my own agent workflow (analyzer, implementer, independent validator and coordinator; issue → PR → `main`), route tasks to models by cost, build Claude Code skills, and ship LLM features with PII redaction, token-budget caps and prompt-injection guards.

Strong focus on quality: automated tests, OpenAPI contracts, CI/CD, load testing (Locust), observability (Grafana, Sentry, Prometheus) and security by design. Most of my work lives in private organization repos; code walkthroughs are available on request.

</details>

<div align="center">

### 📫 ¿Hablamos?

**Abierto a oportunidades remotas** como Back-End / Full Stack Developer o Tech Lead, en equipos que quieran sacarle provecho real a la IA.

[![LinkedIn](https://img.shields.io/badge/Conectemos_en_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jos%C3%A9-alberto-yair-%C3%A1ngeles-conde-17a540123/)
[![Email](https://img.shields.io/badge/Escr%C3%ADbeme-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pospp43@gmail.com)

</div>
