# Sprint 19 — Contenido AWS: A3, Desarrollo en AWS (DVA-C03)

> **Estado:** 🔄 construido 2026-12-02 (32 unidades + banco de 198 + tres formas + proyecto + escenario SIM, sin publicar); pendientes las revisiones humanas, la verificación de fuentes y datos del banco y la publicación · **Duración prevista:** ≈ 60 sesiones · **Depende de:** S18 (A2 publicada), S16 (arnés `dynamodb`, `events`, `asl`, `cfn`).
> **Versión objetivo:** **DVA-C03** (GA 2026-12-01; DVA-C02 se puede presentar hasta 2026-11-30). Dominios y pesos ✅ del anuncio oficial; la tarea 2.3 (seguridad de IA) se escribe sólo con el texto de la guía (S14-T0).

---

## 1. Objetivo

Las 32 unidades de A3 con lección y paquete, banco reservado de DVA-C03 con tres formas, proyecto «API serverless con CI/CD» y su defensa.

## 2. Énfasis pedagógico

- **Se programa de verdad:** los `LAB` de A3 son manejadores Lambda en TypeScript con dependencias inyectadas (clientes de DynamoDB, SQS o S3 sustituidos por dobles del arnés), probados con eventos de API Gateway, SQS y DynamoDB Streams. Reutiliza E2 y E7 del currículo maestro.
- **Errores reales del desarrollador:** reintentos sin idempotencia, `Scan` en lugar de `Query`, secretos en variables o logs, tiempo de visibilidad menor que la duración del proceso, permisos `*` en roles de ejecución.
- **Despliegue como decisión:** preguntas y retos que eligen estrategia (canary, lineal, azul/verde) según el riesgo descrito.

## 3. Tareas

| ID | Tarea | Archivo | Responsable |
|----|-------|---------|-------------|
| T1 | Recursos oficiales de A3 abiertos y leídos | `aws/course.seed.json` | Orquestador + persona |
| T2 | Dobles de prueba del arnés para el SDK (DynamoDB, SQS, S3, Secrets Manager) con la misma forma de comando que el SDK v3, si el ADR de S16 los ubica en el arnés | según ADR de S16 | Constructor |
| T3 | **Unidad molde AWS-U3.2.5** (manejadores que se pueden probar) y revisión humana | `aws/units/AWS-U3.2.5.json` | Constructor + persona |
| T4–T34 | Resto de unidades (AWS-U3.1.1 … AWS-U3.8.1) | `aws/units/<código>.json` | Constructor |
| T35–T44 | Banco reservado DVA-C03: 3 × 65, lotes de ≤ 20 por dominio | `aws/exam-bank/DVA-C03-D<n>-<lote>.json` | Constructor |
| T45 | Formas A, B y C | `aws/exam-forms/DVA-C03.json` | Constructor |
| T46 | Proyecto de A3 con rúbrica | `aws/projects.seed.json` | Constructor |
| T47 | Escenario SIM de desarrollador cloud | semilla de entrevistas | Constructor |
| T48 | Revisión humana del lote y del banco | `revision-pedagogica.md` | Persona |

## 4. Criterios de cierre

- [x] 32 unidades cargadas; guardas en verde; `LAB` con solución que pasa y código inicial que falla (comprobado en proceso; no repetido en el sandbox `docker`).
- [x] Banco reservado con pesos 30/26/22/22: 198 preguntas (D1 63, D2 51, D3 42, D4 42), de las que las tres formas de 65 usan 195.
- [x] Ninguna pregunta de DVA-C02 retirada mezclada en las formas de C03.
- [ ] Revisión humana registrada (molde, lotes, 100 % del banco).
- [ ] Verificación humana de las URL de fuente y de los datos puntuales del banco (ver §6).
- [ ] Simulacro A de DVA-C03 jugable de punta a punta.
- [ ] La publicación de A3 la decide el responsable. Todo el contenido con `isPublished: false`.

## 5. Documentos relacionados

- [`../../01-curriculo/curriculo-aws.md`](../../01-curriculo/curriculo-aws.md) (A3)
- [`sprint-18-aws-arquitecto-asociado.md`](sprint-18-aws-arquitecto-asociado.md) (guardas y registro de construcción de A2)

## 6. Registro de construcción (Orquestador, 2026-12-02)

**Unidades:** 32 de 32 en A3 (AWS-U3.1.1 … AWS-U3.8.1), todas `isPublished: false`. AWS-U3.8.1 es la de simulacros y plan de refuerzo.

**Banco reservado (T35–T44):** 198 preguntas en 10 archivos `aws/exam-bank/DVA-C03-D<n>-<lote>.json`, con el reparto por dominio D1 63, D2 51, D3 42, D4 42 (pesos 30/26/22/22).

**Formas (T45):** `aws/exam-forms/DVA-C03.json`, tres formas A, B y C de 65 preguntas disjuntas, con el reparto 20/17/14/14.

**Proyecto (T46):** «API serverless con CI/CD» en `aws/projects.seed.json`, sin publicar.

**Escenario SIM (T47):** «aws-desarrollador-cloud» en la semilla de entrevistas (`interviews.seed.json`). Usa el rol `backend` por una limitación del contrato compartido, que no admite un rol de desarrollador cloud. La defensa técnica de A2 y A3 (T61 de S18) sigue diferida.

**Versión del examen:** DVA-C03, GA 2026-12-01, con dominios 30/26/22/22.

**Pendientes humanos (diferidos por decisión del responsable):**
- verificar las URL de fuente de las preguntas del banco, que se escribieron de memoria;
- verificar datos puntuales del banco: EventBridge (24 h y 185 reintentos), muestreo de X-Ray (1 rps + 5 %), S3 (5.500 GET/s por prefijo), Kinesis (1 MB/s y 2 MB/s), permisos de X-Ray para Lambda, y que la DLQ de una cola FIFO debe ser FIFO;
- revisión humana del molde, de los lotes y del banco (T3, T48);
- decisión de publicar A3;
- laboratorios en el sandbox `docker` y simulacro A jugable de punta a punta.
