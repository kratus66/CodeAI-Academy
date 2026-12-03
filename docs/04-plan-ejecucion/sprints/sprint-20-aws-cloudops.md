# Sprint 20 — Contenido AWS: A4, Operaciones en la nube (SOA-C03)

> **Estado:** 🔄 construido 2026-12-03 (22 unidades + banco de 195 + tres formas de 65 + proyecto + escenario SIM, sin publicar); pendientes las revisiones humanas, la verificación de fuentes y datos del banco y la publicación · **Duración prevista:** ≈ 45 sesiones · **Depende de:** S18 (A2), S16 (arnés `events`, `network`, `cfn`). Puede ejecutarse en paralelo con S19.

---

## 1. Objetivo

Las 22 unidades de A4 con lección y paquete, banco reservado de SOA-C03 con tres formas, proyecto «Operación con remediación automática» y su post-mortem.

## 2. Énfasis pedagógico

- **Diagnóstico con evidencia:** `DEBUG` y simulaciones a partir de registros (VPC Flow Logs, eventos de un stack de CloudFormation, métricas de una alarma) en lugar de código.
- **Automatizar la segunda vez:** cada tarea manual que se enseña tiene su versión automatizada (documento de SSM, regla de Config con remediación, patrón de EventBridge).
- **Laboratorio en tu cuenta** (opcional): alarma de CloudWatch con SNS y documento de SSM sobre recursos de costo cero o casi cero, con lista de limpieza.

## 3. Tareas

| ID | Tarea | Archivo | Responsable |
|----|-------|---------|-------------|
| T1 | Recursos oficiales de A4 abiertos y leídos | `aws/course.seed.json` | Orquestador + persona |
| T2 | **Unidad molde AWS-U4.1.3** (EventBridge y remediación automática) y revisión humana | `aws/units/AWS-U4.1.3.json` | Constructor + persona |
| T3–T23 | Resto de unidades (AWS-U4.1.1 … AWS-U4.7.1) | `aws/units/<código>.json` | Constructor |
| T24–T33 | Banco reservado SOA-C03: 3 × 65, lotes de ≤ 20 por dominio | `aws/exam-bank/SOA-C03-D<n>-<lote>.json` | Constructor |
| T34 | Formas A, B y C | `aws/exam-forms/SOA-C03.json` | Constructor |
| T35 | Proyecto de A4 con rúbrica (incluye post-mortem sin culpables) | `aws/projects.seed.json` | Constructor |
| T36 | Escenario SIM de CloudOps (respuesta a un incidente con registros) | semilla de entrevistas | Constructor |
| T37 | Revisión humana del lote y del banco | `revision-pedagogica.md` | Persona |

## 4. Criterios de cierre

- [x] 22 unidades cargadas; guardas en verde (con las reglas `PACKAGE_RULES` de A4).
- [x] 195 preguntas reservadas con pesos 22/22/22/16/18 (D1 43, D2 43, D3 43, D4 31, D5 35).
- [ ] Todo `CLOUD_LAB` declara costo, región, etiqueta y limpieza (pendiente de revisión humana; laboratorios no repetidos en el sandbox).
- [ ] Revisión humana registrada (molde, lotes, 100 % del banco).
- [ ] Verificación humana de las URL de fuente y de los datos puntuales del banco (ver §6).
- [ ] Simulacro A de SOA-C03 jugable de punta a punta.
- [ ] La publicación de A4 la decide el responsable. Todo el contenido con `isPublished: false`.

## 5. Documentos relacionados

- [`../../01-curriculo/curriculo-aws.md`](../../01-curriculo/curriculo-aws.md) (A4)

## 6. Registro de construcción (Orquestador, 2026-12-03)

**Unidades:** 22 de 22 en A4 (AWS-U4.1.1 … AWS-U4.7.1), todas `isPublished: false`. AWS-U4.7.1 es la de simulacros y plan de refuerzo.

**Banco reservado (T24–T33):** 195 preguntas en `aws/exam-bank/SOA-C03-D<n>-<lote>.json`, con el reparto por dominio D1 43, D2 43, D3 43, D4 31, D5 35 (pesos 22/22/22/16/18).

**Formas (T34):** `aws/exam-forms/SOA-C03.json`, tres formas A, B y C de 65 preguntas. Su generación terminó en paralelo con este cierre.

**Proyecto (T35):** «Operación con remediación automática» en `aws/projects.seed.json`, sin publicar.

**Escenario SIM (T36):** «aws-cloudops-incidente» en la semilla de entrevistas (`interviews.seed.json`). Usa el rol `backend` por una limitación del contrato compartido. La defensa técnica (T61 de S18) sigue diferida.

**Guarda de calidad:** se añadieron las reglas `PACKAGE_RULES` de A4, y `unitLib` quedó parametrizado por certificación.

**Semilla:** no aplicada, porque Docker no estaba levantado.

**Pendientes humanos (diferidos por decisión del responsable):**
- confirmar los 130 minutos del examen y las formas A/B/C, que no figuran en la guía oficial leída (los dio el orquestador sin confirmar);
- abrir las páginas oficiales de los QUIZ de los dominios 1, 2, 3 y 5 de AWS-U4.7.1;
- verificar las URL de fuente y los datos puntuales del banco: varias preguntas se redactaron solo con hechos de las unidades; en D3, `max-errors` en 0 y el corte de la ventana de mantenimiento; en D5, un posible solape temático con las unidades;
- revisar datos que cambian: Incident Manager ya no admite clientes nuevos desde 2025-11-07, y los datos de Trusted Advisor y de los planes de soporte varían;
- tener presente que los `DEBUG` de 4.4.2–4.4.4 son simulaciones simplificadas;
- aplicar la semilla con Docker levantado;
- revisión humana del molde, de los lotes y del banco (T2, T37);
- decisión de publicar A4;
- laboratorios en el sandbox y simulacro A jugable de punta a punta.

**Siguiente:** S21 (A5).
