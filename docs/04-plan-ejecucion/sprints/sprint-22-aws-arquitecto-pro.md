# Sprint 22 — Contenido AWS: A6, Arquitectura de soluciones profesional (SAP-C03)

> **Estado:** ✅ construido (2026-12-04, sin publicar) · **Duración prevista:** ≈ 52 sesiones · **Depende de:** S18 (A2) y uno de S19/S20.
> **Versión objetivo:** **SAP-C03** (GA 2026-11-17; SAP-C02 hasta 2026-11-16). Los cinco dominios son nuevos respecto a SAP-C02: **no se reutiliza material organizado por los dominios de C02**. Los pesos no venían en el anuncio: se toman de la guía (S14-T0).

---

## 1. Objetivo

Las 24 unidades de A6 con lección y paquete, banco reservado de SAP-C03 con tres formas de 75 preguntas, proyecto «Plataforma empresarial con migración» y su defensa ante panel.

## 2. Énfasis pedagógico

- **Requisitos en conflicto:** cada módulo tiene al menos un caso donde cumplir una restricción empeora otra (RTO frente a costo, regulación frente a operación, latencia frente a residencia de datos). La reflexión ADR pide la compensación explícita.
- **Escala organizativa:** multi-cuenta, perímetros de datos (SCP, RCP, políticas de endpoint), redes compartidas y gobierno de costos.
- **IA generativa como componente** (AWS-U6.2.5): cuotas, costos por token y privacidad como factores de arquitectura, no como tema de IA.
- **Lectura de escenarios largos** (AWS-U6.7.1) y simulacros con gestión de tiempo de 180 minutos.

## 3. Tareas

| ID | Tarea | Archivo | Responsable |
|----|-------|---------|-------------|
| T1 | Recursos oficiales de A6 abiertos y leídos (incluida la guía SAP-C03) | `aws/course.seed.json` | Orquestador + persona |
| T2 | **Unidad molde AWS-U6.1.3** (redes multi-cuenta) y revisión humana | `aws/units/AWS-U6.1.3.json` | Constructor + persona |
| T3–T25 | Resto de unidades (AWS-U6.1.1 … AWS-U6.7.2) | `aws/units/<código>.json` | Constructor |
| T26–T37 | Banco reservado SAP-C03: 3 × 75, lotes de ≤ 20 por dominio | `aws/exam-bank/SAP-C03-D<n>-<lote>.json` | Constructor |
| T38 | Formas A, B y C | `aws/exam-forms/SAP-C03.json` | Constructor |
| T39 | Proyecto de A6 con rúbrica y requisitos en conflicto | `aws/projects.seed.json` | Constructor |
| T40 | Escenario SIM de defensa ante panel (arquitecto profesional) | semilla de entrevistas | Constructor |
| T41 | Revisión humana del lote y del banco | `revision-pedagogica.md` | Persona |

## 4. Criterios de cierre

- [ ] 24 unidades cargadas; guardas en verde.
- [ ] 225 preguntas reservadas repartidas por los pesos de la guía SAP-C03.
- [ ] Ninguna pregunta organizada por dominios de SAP-C02.
- [ ] Revisión humana registrada.

## 5. Documentos relacionados

- [`../../01-curriculo/curriculo-aws.md`](../../01-curriculo/curriculo-aws.md) (A6)

---

## 6. Cierre (2026-12-04)

S22 construido con Claude como orquestador. Las 10 primeras unidades (U6.2.5–U6.5.3) las ejecutó **DeepSeek** (`deepseek-v4-pro`, vía OpenCode, una terminal por tarea); al agotarse su saldo, el resto (U6.5.4 en adelante, banco, formas, proyecto y SIM) lo ejecutaron **subagentes Claude Sonnet 5.5**, uno por tarea. Cada tarea se verificó con el orquestador: `npx vitest run src/modules/content/seed-course-quality.spec.ts` (**53/53**) y `npm run db:seed:aws` sobre la base de trabajo `codeai-s16-db` (puerto 5442). Todo `isPublished:false`.

**Estado de la base 5442 al cierre:** 13 etapas (0 publicadas), 77 módulos, 262 unidades, **4566 ejercicios**; **18 formas** de simulacro; `db:seed:projects` = 11 proyectos (7 de AWS); `db:seed:interviews` = 13 escenarios.

### 6.1 Dominios SAP-C03 (confirmados por las guías oficiales de docs.aws.amazon.com)

| Dominio | Peso | Banco (de 225) |
|---|---|---|
| D1 Architecture Design and Implementation Built for the Cloud | 25 % | 56 |
| D2 Security, Compliance, and Governance | 25 % | 56 |
| D3 Cost-Optimized Architecture Design | 15 % | 34 |
| D4 Resilience, Migration, and Business Continuity | 15 % | 34 |
| D5 Operational Excellence and Automation | 20 % | 45 |

### 6.2 Commits

- **Unidades (24/24).** Módulo 6.1 y U6.2.1–6.2.4 venían de antes. Esta tanda: U6.2.5 `91c34bc`, U6.3.1 `8504c48`, U6.3.2 `d6da263`, U6.3.3 `46ea4de`, U6.4.1 `b272634`, U6.4.2 `8604c61`, U6.4.3 `d5dccbe`, U6.5.1 `161ebd5`, U6.5.2 `d81eaf7`, U6.5.3 `6152879`, U6.5.4 `dc3949e`, U6.6.1 `0af006f`, U6.6.2 `3ecd85b`, U6.6.3 `7bf8370`, U6.7.1 `ab05364`, U6.7.2 `305ae9e`.
- **Banco reservado SAP-C03 (225, `pool:"reserved"`).** D1 `6f15ce4`, D2 `7ea742a`, D3 `6025e57`, D4 `88de1b5`, D5 `5bb9b18`.
- **Formas A/B/C** (3 × 75, sin repetición, los 225 usados): `13c167b`.
- **Proyecto A6** «Plataforma empresarial con migración» (stageId 106) + saneo del seed de proyectos: `c23138a`.
- **SIM** «Arquitecto profesional: defensa de arquitectura ante panel»: `c8804fe`.

### 6.3 Revisiones humanas y decisiones DIFERIDAS

Notas detalladas en el scratchpad `s22-notas-revision.md`. Pendiente para la persona:

1. **Decisión de publicar.** Todo está en `isPublished:false`. Falta la revisión pedagógica y el cambio a publicado.
2. **Etiquetas `exam.task`.** Deducidas por los constructores; revisar coherencia con los 5 dominios (hubo un vaivén del orquestador sobre si eran 4 o 5 dominios; es 5, ya corregido en el contenido, pero conviene auditar las etiquetas de U6.6.1/6.6.3/6.7.1).
3. **Fuentes.** Dos fuentes de U6.6.1 quedaron por debajo del mínimo de 800 caracteres; varias páginas oficiales en español son traducción automática. Las URLs del banco no se abrieron una a una.
4. **Saneo de proyectos.** Para dejar `db:seed:projects` en verde se condensaron los requisitos de los proyectos A3, `api-serverless-con-ci-cd`, A4 y A5 (de 10–13 a ≤8 de ≤200 chars); se perdió algo de detalle fino. Revisar que no falte nada esencial.
5. **Rol del SIM.** El contrato de entrevistas (`INTERVIEW_ROLES`) no tiene «architect»; la defensa usa `role:"fullstack"` y `language:"py"`. Si se quiere un rol de arquitecto propio, hay que ampliar el enum.
6. **Base de validación.** El contenido vive en 5442 (`codeai-s16-db`, recreada esta sesión). La base del responsable (5433) necesita `db:migrate` + `db:seed` + `db:seed:aws` + `db:seed:projects` + `db:seed:interviews` para ponerse al día.

### 6.4 Siguiente en la ruta

S23 (A7, IA — AIF/MLA) según el roadmap.

