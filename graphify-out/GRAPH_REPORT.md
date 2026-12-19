# Graph Report - 2627-SI-Guerrero-Kenneth  (2026-12-18)

## Corpus Check
- 13 files · ~21,609 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 155 nodes · 222 edges · 12 communities
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 7 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Fundamentos, Estándares ISO/NIST/CIS y Controles
- Diagrama Tecnológico Inicial y Brechas
- Metodología y Plan de Entregas
- Entrega 03: Seguridad en Bases de Datos
- Estructura General y Hoja de Ruta
- Contexto Organizacional KENGOOLD Trends
- Matriz de Riesgos 5×5 y Tratamiento
- 1.1. Aplicación de los
- Inventario y Clasificación CID de Activos
- Entrega 01: Fundamentos y
- Procedencia y Trazabilidad de Datos
- Correspondencia entre Componentes del

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01 (UEA-L-UFPTI-015)` - 19 edges
2. `Hoja de Ruta Completa (Fases 1 a 9)` - 10 edges
3. `Desarrollo Detallado de la Sección 1.2` - 9 edges
4. `2627-SI-Guerrero-Kenneth` - 9 edges
5. `Bloque 1: Fundamentos, Activos y Riesgos (Fases 1-3)` - 8 edges
6. `Inventario de 15 activos (ACT-01 a ACT-15) en 9 categorías CID` - 8 edges
7. `Matriz de riesgos 5×5 (R-01 a R-15: 3 Críticos, 6 Altos, 5 Moderados, 1 Bajo) y mapa de calor` - 7 edges
8. `1. Sección 2 — Análisis de Fundamentos, Modelos, Estándares y Controles` - 6 edges
9. `Bloque 4: Redes LAN/Wi-Fi, Tráfico y Propuesta Final (Fases 6-9)` - 6 edges
10. `KENGOOLD Trends (PYME textil sostenible y e-commerce — Loja, ficticia)` - 6 edges

## Surprising Connections (you probably didn't know these)
- `Fase 6: Seguridad en redes LAN e inalámbricas (`6.1` – `6.6`)` --references--> `Seguridad inalámbrica (WPA2/WPA3, red invitados, sin WPS)`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Fase 6: Seguridad en redes LAN e inalámbricas (`6.1` – `6.6`)` --references--> `Simuladores y diagramación (Packet Tracer, GNS3, EVE-NG, Draw.io)`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Pilares CID, trazabilidad y continuidad` --implements--> `Inventario de 15 activos (ACT-01 a ACT-15) en 9 categorías CID`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica.pdf → entregas/entrega-01-fundamentos-y-riesgos/evidencias/02_inventario_y_clasificacion_activos_cid.md
- `Diagrama general inicial en 4 zonas (imagen JPG en assets/ — modelo académico)` --implements--> `Principio ético-legal y entorno controlado`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/evidencias/03_diagrama_general_entorno_inicial.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Fase 6: Seguridad en redes LAN e inalámbricas (`6.1` – `6.6`)` --references--> `Seguridad LAN (VLAN, ACL, Port Security, Hardening)`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Capas de defensa en profundidad (Organización, Web, BD, LAN/Wi-Fi)** — guia_guia_practicas_01_seguridad_informatica_iso_iec_27001_27002, guia_guia_practicas_01_seguridad_informatica_owasp_seguridad_web, guia_guia_practicas_01_seguridad_informatica_control_acceso_y_sqli_bd, guia_guia_practicas_01_seguridad_informatica_seguridad_lan_vlan_acl, guia_guia_practicas_01_seguridad_informatica_seguridad_wifi_wpa2_wpa3 [INFERRED 0.85]
- **Cadena documental completa de Entrega 01 (Contexto -> Activos CID -> Diagrama -> Controles y Riesgos -> Procedencia)** — ev01_kengoold_trends_organizacion, ev02_inventario_15_activos_cid, ev03_diagrama_entorno_inicial, assets_diagrama_entorno_inicial_jpg, ev04_matriz_riesgos_5x5_15_riesgos, ev05_registro_procedencia_etiquetas [EXTRACTED 1.00]

## Communities (12 total, 0 thin omitted)

### Community 0 - "Fundamentos, Estándares ISO/NIST/CIS y Controles"
Cohesion: 0.08
Nodes (33): Entrega 04: Redes LAN/Inalámbricas y Propuesta Integral Final, Fase 6: Seguridad en redes LAN e inalámbricas (`6.1` – `6.6`), Fase 7: Análisis de tráfico, monitoreo y evidencias técnicas (`7.1` – `7.5`), Fase 8: Propuesta integral de seguridad informática (`8.1` – `8.4`), Fase 9: Presentación final del proyecto (`9.1` – `9.3`), Organización de Subcarpetas en esta Entrega, Secciones de la Guía Cubiertas, 10 medidas físicas y lógicas + justificación costo/esfuerzo PYME (+25 more)

### Community 1 - "Diagrama Tecnológico Inicial y Brechas"
Cohesion: 0.21
Nodes (14): Diagrama gráfico del entorno inicial KENGOOLD Trends (assets/diagrama_entorno_inicial_kengoold_trends.jpg), Bloque 1: Fundamentos, Activos y Riesgos (Fases 1-3), Bloque 2: Seguridad en Sistemas Web (Fase 4), Bloque 3: Seguridad en Bases de Datos (Fase 5), Bloque 4: Redes LAN/Wi-Fi, Tráfico y Propuesta Final (Fases 6-9), Estructura interna: 5 áreas y 18 usuarios (2 técnicos Soporte TI), Ley Orgánica de Protección de Datos Personales (LOPDP — Ecuador), KENGOOLD Trends (PYME textil sostenible y e-commerce — Loja, ficticia) (+6 more)

### Community 2 - "Metodología y Plan de Entregas"
Cohesion: 0.34
Nodes (3): Entregas Parciales e Incrementales, Estructura Estándar por Entrega, Metodología Incremental y Acumulativa

### Community 3 - "Entrega 03: Seguridad en Bases de Datos"
Cohesion: 0.18
Nodes (13): Entrega 02: Seguridad para Sistemas Web, Fase 4: Seguridad para sistemas web (`4.1` – `4.7`), Organización de Subcarpetas en esta Entrega, Secciones de la Guía Cubiertas, Entrega 03: Seguridad en Bases de Datos, Fase 5: Seguridad en bases de datos (`5.1` – `5.6`), Organización de Subcarpetas en esta Entrega, Secciones de la Guía Cubiertas (+5 more)

### Community 4 - "Estructura General y Hoja de Ruta"
Cohesion: 0.15
Nodes (13): 2627-SI-Guerrero-Kenneth, Convención de Subcarpetas por Entrega, Ecosistema de Herramientas Sugeridas en la Guía, Estado del Proyecto, Estructura del Proyecto y Plan de Entregas Incrementales, Ficha Técnica de la Guía de Prácticas #01, Mapa de Entregas Incrementales, Objetivo de la práctica (+5 more)

### Community 5 - "Contexto Organizacional KENGOOLD Trends"
Cohesion: 0.17
Nodes (12): 1. Nombre ficticio y ubicación del caso de estudio `🟣`, 2. Actividad principal `🟣`, 3. Número aproximado de usuarios `🟣`, 4. Áreas o departamentos `🟣`, 5. Servicios tecnológicos utilizados `🟣`, 6. Sistemas de información principales `🟣`, 7. Conectividad interna y externa `🟣`, 8. Necesidades de protección de la información `⚪` / `🟢` (+4 more)

### Community 6 - "Matriz de Riesgos 5×5 y Tratamiento"
Cohesion: 0.17
Nodes (12): 2.1. Identificación de amenazas internas y externas aplicadas a KENGOOLD Trends (Sección 3.1), 2.2. Caracterización del perfil de posibles atacantes (Sección 3.2), 2.3. Matriz de riesgos 5×5 y mapa de calor (Sección 3.3), 2.4. Priorización justificada de riesgos y hoja de ruta de tratamiento (Sección 3.4), 2. Sección 3 — Gestión del Riesgo, Amenazas y Vulnerabilidades, A. Criterios de priorización aplicados (`⚪`), A. Escalas de valoración de Probabilidad (`P`), Impacto (`I`) y Nivel de Riesgo (`NR = P × I`) (`🟢` / `⚪`), B. Matriz de riesgos 5×5 de KENGOOLD Trends (15 riesgos identificados) (+4 more)

### Community 7 - "1.1. Aplicación de los"
Cohesion: 0.20
Nodes (10): 1.1. Aplicación de los 8 conceptos básicos de seguridad informática (Sección 2.1), 1.2. Relación del escenario organizacional con modelos, estándares y políticas (Sección 2.2), 1.3. Medidas de seguridad física y lógica aplicables al caso (Sección 2.3), 1.4. Tabla relacional Activo → Amenaza → Vulnerabilidad → Impacto → Control recomendado (Sección 2.4), 1.5. Justificación de controles prioritarios (`⚪`), 1. Sección 2 — Análisis de Fundamentos, Modelos, Estándares y Controles, A. Marco comparativo de estándares y modelos aplicables, B. Conjunto mínimo de políticas internas de seguridad propuestas para KENGOOLD Trends (`⚪`) (+2 more)

### Community 8 - "Inventario y Clasificación CID de Activos"
Cohesion: 0.22
Nodes (9): Cobertura de Categorías (Sección 1.3) y Distribución de Criticidad, Convención de Etiquetas y Escala de Valoración CID, Criterios de clasificación CID (escala 1–3 por dimensión), Distribución por nivel de criticidad `⚪`, Etiquetas de origen del dato, Inventario y Clasificación CID de Activos de Información (Secciones 1.3 y 1.4), Lectura Analítica Preliminar `⚪`, Tabla Maestra: Inventario y Clasificación CID (15 Activos / 9 Categorías) (+1 more)

### Community 9 - "Entrega 01: Fundamentos y"
Cohesion: 0.29
Nodes (7): Entrega 01: Fundamentos y Gestión de Riesgos, Estado Actual por Subcarpeta en esta Entrega, Fase 1: Caracterización del entorno organizacional y activos de información (`1.1` – `1.5`), Fase 2: Análisis de fundamentos, modelos y estándares de seguridad informática (`2.1` – `2.4`), Fase 3: Gestión del riesgo, amenazas y vulnerabilidades (`3.1` – `3.4`), Secciones de la Guía Cubiertas, Índice de Evidencias Desarrolladas (`evidencias/`)

### Community 10 - "Procedencia y Trazabilidad de Datos"
Cohesion: 0.33
Nodes (6): 1. Datos Públicos Verificados (`🟢`), 2. Datos Generados (`🟣`), 3. Juicios del Analista (`⚪`), 4. Reglas Aplicadas para la Generación de Datos Ficticios, Convención de Etiquetas, Registro de Procedencia de Datos — KENGOOLD Trends

### Community 11 - "Correspondencia entre Componentes del"
Cohesion: 0.40
Nodes (5): Correspondencia entre Componentes del Diagrama y los 15 Activos (Sección 1.3) `🟣`, Diagrama General del Entorno Tecnológico Inicial `🟣` / `⚪`, Diagrama General del Entorno Tecnológico Inicial — KENGOOLD Trends (Sección 1.5), Leyenda de Procedencia de Datos, Resumen de Controles Existentes vs. Controles Ausentes (`⚪`)

## Knowledge Gaps
- **2 isolated node(s):** `8 conceptos fundamentales aplicados (CID, Autenticación, Autorización, Trazabilidad, No repudio, Continuidad)`, `Universidad Estatal Amazónica (UEA)`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 67 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Prácticas #01 (UEA-L-UFPTI-015)` connect `Fundamentos, Estándares ISO/NIST/CIS y Controles` to `Metodología y Plan de Entregas`, `Entrega 03: Seguridad en Bases de Datos`?**
  _High betweenness centrality (0.444) - this node is a cross-community bridge._
- **What connects `8 conceptos fundamentales aplicados (CID, Autenticación, Autorización, Trazabilidad, No repudio, Continuidad)`, `Universidad Estatal Amazónica (UEA)` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Fundamentos, Estándares ISO/NIST/CIS y Controles` be split into smaller, more focused modules?**
  _Cohesion score 0.08143939393939394 - nodes in this community are weakly interconnected._
- **Why does `Fundamentos, Estándares, Controles y Matriz de Riesgos — KENGOOLD Trends (Secciones 2 y 3)` connect `1.1. Aplicación de los` to `Metodología y Plan de Entregas`, `Matriz de Riesgos 5×5 y Tratamiento`?**
  _High betweenness centrality (0.247) - this node is a cross-community bridge._
- **Why does `2627-SI-Guerrero-Kenneth` connect `Estructura General y Hoja de Ruta` to `Fundamentos, Estándares ISO/NIST/CIS y Controles`, `Metodología y Plan de Entregas`?**
  _High betweenness centrality (0.211) - this node is a cross-community bridge._