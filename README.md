# CodeAI Academy

> Formación profesional para **comprender, diseñar, construir, probar, desplegar y mantener software con inteligencia artificial**, sin depender ciegamente de ella.

CodeAI Academy es a la vez:

1. **Un currículo** de 12 etapas que lleva a una persona desde los fundamentos hasta un perfil profesional de desarrollo de software asistido por IA.
2. **Una plataforma educativa** propia donde ese currículo se vive: lecciones, laboratorios de código, ejercicios interactivos, repaso espaciado, proyectos y simulaciones de entrevista.

---

## Estado del proyecto

| Fase | Descripción | Estado |
|------|-------------|--------|
| **A** | Documentación fuente de verdad (`docs/`) | ✅ completada |
| **B** | Roadmap de sprints y fichas de tareas atómicas | ✅ completada |
| **C** | Construcción de la plataforma (S0 → S12) | 🔄 en curso — **S0–S2 ✅ · S3 🔄 (falta visto bueno pedagógico humano) · S4–S10 ✅ · S11 🔄 (14/16) · S12 ✅ (10/10)** |

### Estado de construcción

| Sprint | Foco | Estado |
|--------|------|--------|
| **S0** | Monorepo, contratos compartidos, API base y landing pública | ✅ completado |
| **S1** | Identidad y acceso (registro, login, roles) | ✅ completado |
| **S2** | Modelo de datos y API de contenido | ✅ completado |
| **S3** | Plataforma de aprendizaje (catálogo y lección) | 🔄 construido y verificado en navegador; falta visto bueno pedagógico humano de las lecciones |
| **S4** | Progreso, desbloqueos y competencias | ✅ completado |
| **S5** | Laboratorio de código (ejercicios + sandbox mock) | ✅ completado |
| **S6** | Corrección automática y pistas graduadas | ✅ completado |
| **S7** | Repaso espaciado con SM-2 | ✅ completado |
| **S8** | Capa de IA y tutor socrático | ✅ implementado y verificado (2026-10-28) |
| **S9** | Proyectos, rúbricas y portafolio | ✅ completado (18/18 criterios; verificación HTTP 16/16) |
| **S10** | Simulaciones de entrevista | ✅ completado (17/17 tareas; 16/16 criterios; HTTP 16/16) |
| **S11** | Analítica, rendimiento y lanzamiento | 🔄 14/16 tareas (T1–T14 ✅; T15 despliegue construido pero sin imágenes compiladas; T16: el adaptador `docker` del sandbox ya existe y está probado contra Docker real, pero `SANDBOX_MODE` sigue en `mock` por defecto y faltan pruebas automáticas del checklist de [`sandbox-ejecucion.md`](docs/03-arquitectura/sandbox-ejecucion.md) §9). Ver [`sprint-11`](docs/04-plan-ejecucion/sprints/sprint-11-analitica-lanzamiento.md) |
| **S12** | Experiencia de aprendizaje (UX / Frontend) | ✅ completado (10/10 tareas; T9, el streaming del tutor, se cerró después: `POST /api/ai/tutor/stream`). 366 pruebas web verdes. Ver [`sprint-12`](docs/04-plan-ejecucion/sprints/sprint-12-experiencia-aprendizaje.md) |
| **S13** | Multi-ruta: la plataforma sirve más de un curso | ✅ cerrado (23/23 tareas, 2026-11-09; recorrido visual en navegador pendiente). Ver [`sprint-13`](docs/04-plan-ejecucion/sprints/sprint-13-multi-ruta.md) |

**Contenido sembrado (2026-10-28; +14 juegos de memoria en E0 el 2026-11-03):** 12 etapas, 48 módulos, 207 unidades con 207 lecciones publicadas y 34 recursos. El seed ya trae 3.203 ejercicios publicados (E0–E11, sin revisión humana; el sandbox actual es `mock`, así que los laboratorios de E0–E2 no certifican; E3–E11 solo tienen quizzes, tarjetas y reflexiones), deuda pedagógica declarada en [`banco-ejercicios.md`](docs/02-contenido/banco-ejercicios.md) §5. La revisión pedagógica de las lecciones (qué se corrigió y qué sigue abierto) está en [`revision-pedagogica.md`](docs/02-contenido/revision-pedagogica.md).

**Trabajo posterior a S12 (2026-11-03):** adaptador `docker` del sandbox (con arnés ESM corregido y pruebas contra Docker real: `SANDBOX_DOCKER_TESTS=1`), reproductores `MEMORY` y `DEBUG`, diagramas Mermaid en las lecciones, proveedor de IA Anthropic, streaming del tutor con guarda de soluciones sobre el flujo, política `ACCREDIT_ONLY_REVIEWED` (apagada por defecto) y los servicios de autoría asistida `ExerciseGeneratorService` y `LabDraftVerifierService` (sin endpoint todavía). Detalle en [`capa-ia.md`](docs/03-arquitectura/capa-ia.md) §10, [`sandbox-ejecucion.md`](docs/03-arquitectura/sandbox-ejecucion.md) §10 y [`banco-ejercicios.md`](docs/02-contenido/banco-ejercicios.md) §5b.

**Ruta AWS Cloud (planificada 2026-11-06):** segunda ruta de la plataforma, con 13 etapas (A0–A12), 262 unidades y preparación para once certificaciones de AWS (arquitectura, desarrollo, operación, DevOps, seguridad, datos e IA). Currículo en [`curriculo-aws.md`](docs/01-curriculo/curriculo-aws.md), método en [`metodo-aws.md`](docs/02-contenido/metodo-aws.md) y sprints S13–S26 en el [roadmap](docs/04-plan-ejecucion/roadmap-sprints.md) §3.1. S13 está cerrado: la plataforma ya sirve varias rutas (`GET /api/content/courses`, `/learn/courses`) y el esqueleto de la ruta AWS (13 etapas, 77 módulos, 262 unidades, sin publicar) se carga con `npm run db:seed:aws`. S14 tiene la construcción terminada:
- un `QUIZ` puede ser de respuesta única, múltiple, de ordenar o de emparejar, y se corrige en el servidor;
- cada pregunta de la ruta AWS declara certificación, dominio, tarea y banco (el banco reservado no sale en unidades, laboratorio ni repaso);
- `AUDIT` ya se juega y se corrige.

S14 está cerrado. Dos revisiones humanas quedan diferidas ([ficha](docs/04-plan-ejecucion/sprints/sprint-14-preguntas-examen.md) §5). S15 (simulador de examen) también está cerrado:
- simulacros por forma, aleatorios y por dominio, con cronómetro en el servidor;
- informe por dominio;
- panel «listo para presentar»;
- vista de cohorte para instructores.

S21 (contenido de A5 para DOP-C02) está construido y sin publicar: las 23 unidades, el banco reservado de 225 preguntas con enunciados de nivel profesional, las tres formas del simulacro de 75 preguntas, el proyecto «Plataforma de entrega multi-cuenta» y el escenario SIM de despliegue fallido; quedan la verificación de fuentes y datos del banco, la revisión humana y la publicación. Antes, S20 (contenido de A4 para SOA-C03) está construido y sin publicar: las 22 unidades, el banco reservado de 195 preguntas, las tres formas del simulacro de 65 preguntas, el proyecto «Operación con remediación automática» y el escenario SIM de CloudOps; quedan la verificación de fuentes y datos del banco, la revisión humana y la publicación. Antes, S19 (contenido de A3 para DVA-C03) está construido y sin publicar: las 32 unidades, el banco reservado de 198 preguntas, las tres formas del simulacro, el proyecto «API serverless con CI/CD» y el escenario SIM de desarrollador cloud; quedan la verificación de fuentes y datos del banco, la revisión humana y la publicación. Antes, S18 (contenido de A2 para SAA-C03) está construido y sin publicar: las 45 unidades, el banco reservado de 195 preguntas, las tres formas del simulacro y el proyecto de etapa; quedan la defensa técnica, la revisión humana y la publicación. Antes, S17 (contenido de A0 y A1 para CLF-C02) está construido y sin publicar: las 35 unidades con su paquete de ejercicios, el banco reservado de 195 preguntas, las tres formas del simulacro y los proyectos de etapa, todo pendiente de revisión humana antes de publicar. Antes, S16 (laboratorios AWS) también está cerrado:
- el arnés `@codeai/aws-harness`, con nueve evaluadores fieles a la documentación oficial, montado en el sandbox `docker` y protegido contra manipulaciones;
- laboratorios con arnés;
- `CLOUD_LAB`, con evidencia de solo lectura;
- cuatro pilotos sin publicar.

La revisión humana de los evaluadores ([`arnes-aws.md`](docs/03-arquitectura/arnes-aws.md) §4) está pendiente.

Operación (respaldos, restauración, despliegue y checklist de producción): [`docs/05-orquestacion/runbook-operacion.md`](docs/05-orquestacion/runbook-operacion.md).

Detalle y criterios de cierre en [`docs/04-plan-ejecucion/roadmap-sprints.md`](docs/04-plan-ejecucion/roadmap-sprints.md).

---

## Cómo navegar la documentación

La documentación en `docs/` es la **fuente de verdad** del proyecto. Antes de escribir código, se lee y se actualiza aquí.

| Carpeta | Contenido | Cuándo consultarla |
|---------|-----------|--------------------|
| [`docs/00-vision/`](docs/00-vision/) | Filosofía, fundamentos pedagógicos, perfil profesional de egreso | Para entender el *porqué* de cualquier decisión |
| [`docs/01-curriculo/`](docs/01-curriculo/) | Currículo maestro, mapa de competencias, prerequisitos, rúbricas | Para saber *qué se enseña* y *cómo se evalúa* |
| [`docs/02-contenido/`](docs/02-contenido/) | Banco de ejercicios, catálogo de recursos, plantilla de lección | Para producir *material didáctico* |
| [`docs/03-arquitectura/`](docs/03-arquitectura/) | Stack, modelo de datos, contratos de API, capa IA, sandbox | Para tomar decisiones *técnicas* |
| [`docs/04-plan-ejecucion/`](docs/04-plan-ejecucion/) | Roadmap de sprints y fichas de tareas atómicas | Para saber *qué se construye ahora* |
| [`docs/05-orquestacion/`](docs/05-orquestacion/) | Guía Claude-Orquestador, guía DeepSeek-Constructor, plantilla de tarea | Para saber *cómo se trabaja* |
| [`docs/06-plantillas/`](docs/06-plantillas/) | Plantillas de contenido (lección, ejercicio, ADR) — previstas | Para producir material didáctico |
| [`docs/07-flujo-operativo.md`](docs/07-flujo-operativo.md) | **Empieza aquí si eres un agente.** Flujo paso a paso por tarea | Al inicio de **cada** tarea |

> 🔎 **Ruta recomendada para una IA nueva en el proyecto:**
> `README.md` → `docs/07-flujo-operativo.md` → `docs/04-plan-ejecucion/roadmap-sprints.md` → la ficha del sprint actual → la tarea asignada.

---

## Stack tecnológico

| Capa | Tecnología |
|------|-----------|
| Frontend | Next.js 16 (App Router) + TypeScript + Tailwind CSS |
| Backend | NestJS + TypeScript |
| Base de datos | PostgreSQL + Prisma ORM |
| Contratos compartidos | `packages/shared` (tipos + esquemas Zod) |
| Autenticación | JWT + roles (student / instructor / admin) |
| Editor de código | Monaco Editor |
| Resaltado de lecciones | Shiki (en servidor, sin JS en el cliente) |
| Ejecución de código | Sandbox aislado y limitado en recursos |
| Capa de IA | Interfaz `AIProvider` intercambiable |
| Pruebas | Vitest + Testing Library + Supertest |
| Contenedores | Docker + docker-compose |
| Monorepo | npm workspaces |

Detalle y justificación en [`docs/03-arquitectura/stack-tecnologico.md`](docs/03-arquitectura/stack-tecnologico.md).

---

## Estructura del repositorio

```
CodeAI Academy/
├── apps/
│   ├── web/            # Next.js 16 — landing pública + app de estudiante
│   └── api/            # NestJS — REST API + Prisma
├── packages/
│   └── shared/         # Tipos, DTOs y esquemas Zod compartidos
├── docs/               # Documentación fuente de verdad
├── docker-compose.yml
└── package.json        # npm workspaces
```

---

## Modelo de trabajo: Orquestador + Constructor

El proyecto se desarrolla con **dos roles de IA** y un humano supervisor:

- **Claude — Orquestador:** planifica sprints, redacta fichas de tarea atómicas, revisa entregables, actualiza documentación y cierra tareas con commits atómicos. Nunca implementa código de producto directamente.
- **DeepSeek — Constructor:** implementa **una sola tarea atómica** por sesión, con contexto mínimo auto-contenido.
- **Humano:** supervisa, aprueba decisiones de producto y valida resultados finales.

El objetivo del diseño es que **cada sesión del Constructor reciba un contexto pequeño y cerrado**, de modo que no agote la ventana de contexto ni genere código inconsistente.

Detalle completo en [`docs/05-orquestacion/`](docs/05-orquestacion/).

---

## Reglas permanentes del proyecto

1. Ningún concepto del currículo sin ejercicios prácticos asociados.
2. Ningún módulo del currículo sin un entregable o proyecto.
3. La IA es herramienta **y** objeto de estudio: se usa y se audita.
4. Habrá pruebas acumulativas: los fundamentos se reevalúan después.
5. El curso termina con demostración defendible de competencias.
6. La documentación se actualiza **en el mismo commit** que el código que la afecta.

---

## Comandos

```bash
npm install            # instalar dependencias del monorepo
npm run dev            # levantar web + api en desarrollo
npm run dev:web        # solo Next.js
npm run dev:api        # solo NestJS
npm run db:up          # PostgreSQL vía docker-compose (localhost:5433)
npm run db:migrate     # aplicar migraciones Prisma (desde S1)
npm run db:seed        # cargar el currículo de forma idempotente (desde S2)
npm run db:seed:aws    # cargar el esqueleto de la ruta AWS, sin publicar (desde S13)
npm run test           # pruebas de todos los workspaces
npm run lint           # análisis estático
npm run typecheck      # verificación de tipos
```

> **Base de datos local (S1–S2):** copia `.env.example` a `apps/api/.env`, ejecuta `npm run db:up`, después `npm run db:migrate` y por último `npm run db:seed`. El puerto del host es **5433** porque el 5432 suele estar ocupado por otras bases locales. La semilla carga las 12 etapas del currículo con 48 módulos, 207 unidades y sus 207 lecciones, todo publicado, más 34 recursos; puede ejecutarse varias veces sin duplicar filas.

> **Acceso (S1):** la web expone `/register` y `/login`; la sesión se restaura con `GET /api/auth/me` y los tokens solo viven en cookies httpOnly. Si la API no está en `http://localhost:3001/api`, define `NEXT_PUBLIC_API_URL` en `apps/web/.env.local`.
>
> **CORS y puerto de la web:** `WEB_ORIGIN` de la API debe incluir el origen real de la web, porque la cookie de sesión viaja entre orígenes. Acepta una lista separada por comas (`WEB_ORIGIN=http://localhost:3000,http://localhost:3002`), útil cuando `next dev` cambia de puerto porque el 3000 está ocupado.

---

## Licencia y uso de recursos externos

Cada recurso multimedia externo (MDN, freeCodeCamp, Full Stack Open, documentación oficial) se incorpora mediante **enlace verificado con metadatos**, nunca copiando contenido con licencia incompatible. Ver [`docs/02-contenido/catalogo-recursos.md`](docs/02-contenido/catalogo-recursos.md).
