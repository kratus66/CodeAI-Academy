# Sprint 21 — Contenido AWS: A5, DevOps profesional (DOP-C02)

> **Estado:** 🔄 construido 2026-12-03 (23 unidades + banco de 225 + tres formas de 75 + proyecto + escenario SIM, sin publicar); pendientes las revisiones humanas, la verificación de fuentes y datos del banco y la publicación · **Duración prevista:** ≈ 50 sesiones · **Depende de:** S19 (A3) y S20 (A4).

---

## 1. Objetivo

Las 23 unidades de A5 con lección y paquete, banco reservado de DOP-C02 con tres formas de 75 preguntas, proyecto «Plataforma de entrega multi-cuenta» y su defensa.

## 2. Énfasis pedagógico

- **Escenarios largos de nivel profesional:** enunciados de hasta diez frases con varias restricciones; distractores que cumplen todo menos una. La unidad AWS-U5.7.1 entrena explícitamente a separar requisitos, restricciones y ruido.
- **Pipelines como código revisable:** `AUDIT` de `buildspec`, `appspec` y plantillas generadas por IA (secretos impresos, dependencias sin fijar, roles excesivos).
- **Reversión probada:** todo despliegue que se enseña tiene su condición de reversión (alarma asociada, hooks de validación).
- **Repaso acumulativo:** conceptos de A3 y A4 en la cola diaria.

## 3. Tareas

| ID | Tarea | Archivo | Responsable |
|----|-------|---------|-------------|
| T1 | Recursos oficiales de A5 abiertos y leídos | `aws/course.seed.json` | Orquestador + persona |
| T2 | **Unidad molde AWS-U5.1.4** (despliegues avanzados) y revisión humana | `aws/units/AWS-U5.1.4.json` | Constructor + persona |
| T3–T24 | Resto de unidades (AWS-U5.1.1 … AWS-U5.7.2) | `aws/units/<código>.json` | Constructor |
| T25–T36 | Banco reservado DOP-C02: 3 × 75, lotes de ≤ 20 por dominio | `aws/exam-bank/DOP-C02-D<n>-<lote>.json` | Constructor |
| T37 | Formas A, B y C | `aws/exam-forms/DOP-C02.json` | Constructor |
| T38 | Proyecto de A5 con rúbrica | `aws/projects.seed.json` | Constructor |
| T39 | Escenario SIM de DevOps Engineer | semilla de entrevistas | Constructor |
| T40 | Revisión humana del lote y del banco | `revision-pedagogica.md` | Persona |

## 4. Criterios de cierre

- [x] 23 unidades cargadas; guardas en verde (con las reglas `PACKAGE_RULES` de A5).
- [x] 225 preguntas reservadas con pesos 22/17/15/15/14/17 (D1 50, D2 38, D3 34, D4 34, D5 31, D6 38); enunciados de nivel profesional (≥ 200 caracteres, ≥ 2 restricciones) en el 100 % del banco reservado.
- [ ] Todo `CLOUD_LAB` declara costo, región, etiqueta y limpieza (pendiente de revisión humana; laboratorios no repetidos en el sandbox).
- [ ] Revisión humana registrada (molde, lotes, 100 % del banco).
- [ ] Verificación humana de las URL de fuente y de los datos puntuales del banco (ver §6).
- [ ] Simulacro A de DOP-C02 jugable de punta a punta.
- [ ] La publicación de A5 la decide el responsable. Todo el contenido con `isPublished: false`.

## 5. Documentos relacionados

- [`../../01-curriculo/curriculo-aws.md`](../../01-curriculo/curriculo-aws.md) (A5)

## 6. Registro de construcción (Orquestador, 2026-12-03)

**Unidades:** 23 de 23 en A5 (AWS-U5.1.1 … AWS-U5.7.2), todas `isPublished: false`. AWS-U5.7.1 es la de lectura de escenarios largos y AWS-U5.7.2 la de simulacros.

**Banco reservado (T25–T36):** 225 preguntas en `aws/exam-bank/DOP-C02-D<n>-<lote>.json`, con el reparto por dominio D1 50, D2 38, D3 34, D4 34, D5 31, D6 38 (pesos 22/17/15/15/14/17). Los enunciados son de nivel profesional (≥ 200 caracteres y ≥ 2 restricciones); la regla 8, añadida a la guarda de calidad, lo exige en las etapas desde la 105.

**Formas (T37):** `aws/exam-forms/DOP-C02.json`, tres formas A, B y C de 75 preguntas. Su generación terminaba en paralelo con este cierre; el reparto exacto por forma no se afirma aquí.

**Proyecto (T38):** «Plataforma de entrega multi-cuenta» en `aws/projects.seed.json`, sin publicar.

**Escenario SIM (T39):** «aws-devops-despliegue-fallido» en la semilla de entrevistas (`interviews.seed.json`). Usa el rol `backend` por una limitación del contrato compartido. La defensa técnica (T61 de S18) sigue diferida.

**Guarda de calidad:** se añadieron las reglas `PACKAGE_RULES` de A5, y la regla 8 de enunciados de nivel profesional.

**Datos del examen (guía oficial leída):** 75 preguntas (65 puntuadas y 10 sin puntuar), puntuación mínima de 750 en la escala de 100 a 1000, modelo compensatorio. Los 180 minutos no figuran en la guía HTML leída; vienen de `docs/02-contenido/aws-guias-examen.md` y del esquema compartido.

**Semilla:** no aplicada, porque Docker no estaba levantado.

**Pendientes humanos (diferidos por decisión del responsable):**
- verificar las URL de fuente y los datos puntuales del banco: varias preguntas se redactaron solo con hechos de las unidades;
  - D1: el despliegue in situ por lotes en servidores locales y el patrón `prod/*` de los filtros de escaneo;
  - D2: el orden de las macros `Fn::Transform` antes de `Transform` y `cdk.context.json` en el repositorio;
  - D4: los grupos de X-Ray con métricas alarmables, la supresión de anomalías, el filtro de suscripción a nivel de cuenta y la clase Infrequent Access sin suscripciones ni anomalías;
- revisar deducciones y datos de unidades concretas:
  - U5.1.4: la reversión por alarma (se dedujo que, sin la opción de reversión, una alarma solo detiene);
  - U5.1.3: el límite de tiempo de Lambda en una pregunta de carga;
  - U5.1.5: la regla de ciclo de vida de ECR de mayor prioridad;
  - U5.2.1: `ServiceTimeout` como entero de 1 a 3600;
  - U5.2.3: los conjuntos de cambios con macros de StackSets;
- tener presente que los `DEBUG` de U5.3.x (`estadoDestino`, `evaluarPlan`) son simulaciones simplificadas;
- en U5.6.x: Security Hub (configuración central heredada frente a políticas declarativas, no registrada), la SCP de Regiones escrita desde páginas generales y el OIDC simulado;
- revisar datos que cambian: Incident Manager ya no admite clientes nuevos desde 2025-11-07;
- aplicar la semilla con Docker levantado;
- revisión humana del molde, de los lotes y del banco (T2, T40);
- decisión de publicar A5;
- laboratorios en el sandbox y simulacro A jugable de punta a punta.

**Siguiente:** S22 (A6).
