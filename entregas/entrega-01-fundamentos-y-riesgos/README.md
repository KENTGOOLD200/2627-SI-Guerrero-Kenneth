# Entrega 01: Fundamentos y Gestión de Riesgos

> **Estado:** En progreso (Avance 1 parcial) — **Secciones 1, 2 y 3 (`1.1` a `3.4`) completadas en [`evidencias/`](./evidencias/)** para la organización ficticia/académica **KENGOOLD Trends** (matriz simulada en Loja, Ecuador). Quedan pendientes el informe formal en [`documento/`](./documento/), las diapositivas en [`presentacion/`](./presentacion/), el guion cronometrado en [`guion-video/`](./guion-video/) y el enlace del video.
>
> **Referencias:** [README principal](../../README.md) · [Metodología de entregas](../README.md) · [Guía de Prácticas #01 (PDF)](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Índice de Evidencias Desarrolladas (`evidencias/`)

| Archivo | Secciones cubiertas | Contenido principal | Estado |
| :--- | :---: | :--- | :---: |
| [`evidencias/01_contexto_organizacional_kengoold_trends.md`](./evidencias/01_contexto_organizacional_kengoold_trends.md) | `1.1`, `1.2` | Caracterización de **KENGOOLD Trends** (`18` usuarios internos en 5 áreas, `~1.200` minoristas, `~35` mayoristas, servicios, sistemas, conectividad inicial y necesidades de protección). | Completado |
| [`evidencias/02_inventario_y_clasificacion_activos_cid.md`](./evidencias/02_inventario_y_clasificacion_activos_cid.md) | `1.3`, `1.4` | Inventario de **15 activos (`ACT-01` a `ACT-15`)** en las 9 categorías obligatorias con valoración CID (`1–3`): 7 Críticos, 6 Altos, 1 Medio y 1 Bajo. | Completado |
| [`evidencias/03_diagrama_general_entorno_inicial.md`](./evidencias/03_diagrama_general_entorno_inicial.md) | `1.5` | Diagrama general inicial en Mermaid (4 zonas), mapeo a `ACT-01`–`ACT-15`, controles existentes vs. ausentes, leyenda de procedencia y advertencia *"modelo académico, no representa la red real"*. | Completado |
| [`evidencias/diagrama_entorno_inicial_kengoold_trends.drawio`](./evidencias/diagrama_entorno_inicial_kengoold_trends.drawio) | `1.5` | Versión editable en Draw.io / diagrams.net del entorno tecnológico inicial de KENGOOLD Trends con alto contraste y leyenda completa. | Completado |
| [`evidencias/04_tablas_controles_y_matriz_riesgos.md`](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | `2.1`–`2.4`, `3.1`–`3.4` | 8 conceptos aplicados, mapeo verificado a ISO/IEC 27001/27002:2022, NIST CSF 2.0 y CIS v8 IG1, 10 medidas físicas/lógicas, tabla relacional de 15 activos, justificación de controles, 11 amenazas, 7 perfiles de atacantes, matriz 5×5 de **15 riesgos (`R-01` a `R-15`)**, mapa de calor y hoja de ruta en 3 horizontes (`0–30 d`, `1–3 m`, `3–6 m`). | Completado |
| [`evidencias/05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md) | Transversal (`1`–`3`) | Registro de procedencia (`🟢` público verificado, `🟣` generado, `🟢🟣` mixto, `⚪` juicio del analista) y 5 reglas aplicadas para generación de datos ficticios. | Completado |

---

## Secciones de la Guía Cubiertas

Esta primera entrega parcial e incremental abarca las **Fases 1, 2 y 3** de la Guía de Prácticas #01 (actividades `1.1` a `3.4`):

### Fase 1: Caracterización del entorno organizacional y activos de información (`1.1` – `1.5`)
- [x] **1.1.** Selección del entorno organizacional: **KENGOOLD Trends** (ficticio/académico).
- [x] **1.2.** Descripción del contexto general de la organización (nombre, actividad principal, usuarios, áreas/departamentos, servicios tecnológicos, sistemas de información, conectividad interna/externa y necesidades de protección).
- [x] **1.3.** Identificación de los principales activos de información (`ACT-01` a `ACT-15` en las 9 categorías).
- [x] **1.4.** Clasificación de activos según importancia organizacional bajo criterios de confidencialidad, integridad y disponibilidad (CID).
- [x] **1.5.** Diagrama general del entorno tecnológico en Mermaid y `.drawio`.

### Fase 2: Análisis de fundamentos, modelos y estándares de seguridad informática (`2.1` – `2.4`)
- [x] **2.1.** Descripción de los 8 conceptos básicos aplicados al escenario.
- [x] **2.2.** Relación del escenario organizacional con modelos y estándares de seguridad (ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0, CIS Controls v8 IG1, gestión de riesgos y políticas internas).
- [x] **2.3.** Identificación de las 10 medidas de seguridad física y lógica aplicables.
- [x] **2.4.** Tabla resumen relacional (*Activo → Amenaza → Vulnerabilidad → Impacto → Control recomendado*) y justificación de controles prioritarios.

### Fase 3: Gestión del riesgo, amenazas y vulnerabilidades (`3.1` – `3.4`)
- [x] **3.1.** Identificación de las 11 amenazas internas y externas aplicadas al caso.
- [x] **3.2.** Caracterización de los 7 perfiles de posibles atacantes.
- [x] **3.3.** Elaboración de la matriz de riesgos 5×5 (`R-01` a `R-15`), justificación `(P, I)` y mapa de calor.
- [x] **3.4.** Priorización de riesgos (atención inmediata vs. controles preventivos, detectivos/monitoreo y correctivos) y hoja de ruta en 3 horizontes (`0–30 días`, `1–3 meses`, `3–6 meses`).

---

## Estado Actual por Subcarpeta en esta Entrega

| Subcarpeta | Propósito y contenido | Estado actual |
| :--- | :--- | :---: |
| [`evidencias/`](./evidencias/) | Contexto organizacional, inventario CID, diagrama general (Mermaid + `.drawio`), tablas de controles, matriz de riesgos 5×5 y registro de procedencia. | Completado (6 archivos) |
| [`documento/`](./documento/) | Informe de avance en formato oficial UEA (con citas $\le 5$ años en formato APA 7ma. ed.). | Pendiente |
| [`presentacion/`](./presentacion/) | Diapositivas de apoyo para exponer el escenario, activos, estándares y matriz de riesgos priorizada. | Pendiente |
| [`guion-video/`](./guion-video/) | Guion cronometrado para grabar la exposición en video (5 a 7 minutos) y enlace de acceso para el docente. | Pendiente |
