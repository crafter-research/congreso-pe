# Cómo contribuir a `congreso-pe`

Este repositorio es un espejo público de solo lectura operado automáticamente por `leyes-pe[bot]` a partir de los documentos oficiales del Portal de Proyectos de Ley del Congreso del Perú (SPLey) y del motor determinista [`crafter-research/leyes-pe`](https://github.com/crafter-research/leyes-pe).

## Qué está reservado al bot
- Todos los commits en `2026-2031/` y los GitHub Issues de seguimiento son escritos exclusivamente por el bot desde los datos verificados en `leyes-pe`.
- Ningún comentario ni issue externo modifica automáticamente la fuente de verdad.

## Cómo aportar revisiones jurídicas o preguntas del debate
Abre un hilo en **GitHub Discussions** usando una de estas dos plantillas:

### 1. Revisión jurídica de un choque (`#01..#N`)
- **Expediente:** p. ej. `00040-2026-2031-S`
- **Identificador del choque:** p. ej. `#01` / `PL_MAPE_4`
- **Archivo oficial SPLey (`archivo_id` y enlace PDF)**
- **Artículo y cita literal anterior**
- **Artículo y cita literal vigente o corregida**

### 2. Pregunta verificable del debate ciudadano
- **Expediente:**
- **Pregunta concreta:**
- **Artículo exacto del PDF oficial:**
- **Cita literal palabra por palabra:**
- **Enlace al PDF oficial SPLey:**

Un mantenedor verificará el hash `SHA-256` y la subcadena literal contra el PDF oficial e incorporará la revisión vía PR en `crafter-research/leyes-pe` (`data/congreso_issue_reviews.json` o `data/congreso_qa.json`).

## Reglas editoriales y de conducta
- Solo hechos verificables con número de artículo y enlace a PDF oficial del SPLey o norma del SPIJ.
- Sin adjetivos calificativos, propaganda, ataques personales ni debate partidario.
- Los aportes sin fuente oficial o que incumplan estas reglas serán ocultados o moderados.
- **Aviso:** iniciativa técnica independiente y de código abierto (MIT). No es oficial ni constituye asesoría legal.
