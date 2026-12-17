# Graph Report - 2627-SI-Guerrero-Kenneth  (2026-12-17)

## Corpus Check
- Corpus is ~22,077 words - fits in a single context window. You may not need a graph.

## Summary
- 154 nodes · 219 edges · 13 communities (12 shown, 1 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 7 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Entrega 04: Redes LAN/Wi-Fi y Tráfico
- Índice y Alcance de Entrega 01
- Procedencia y Trazabilidad de Datos
- Sección 1.5: Diagrama Inicial y Brechas
- Estándares ISO/NIST/CIS y Metodología
- Entregas 02 y 03: Web y Bases de Datos
- Estructura General y Hoja de Ruta
- Sección 1.2: Contexto Organizacional
- Sección 3: Riesgos y Matriz 5×5
- Sección 2: Fundamentos y Controles
- Secciones 1.3–1.4: Activos y CID
- Caso KENGOOLD Trends y Bloques

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01 (UEA-L-UFPTI-015)` - 19 edges
2. `Hoja de Ruta Completa (Fases 1 a 9)` - 10 edges
3. `2627-SI-Guerrero-Kenneth` - 9 edges
4. `Desarrollo Detallado de la Sección 1.2` - 9 edges
5. `Bloque 1: Fundamentos, Activos y Riesgos (Fases 1-3)` - 8 edges
6. `Inventario de 15 activos (ACT-01 a ACT-15) en 9 categorías CID` - 8 edges
7. `Matriz de riesgos 5×5 (R-01 a R-15: 3 Críticos, 6 Altos, 5 Moderados, 1 Bajo) y mapa de calor` - 7 edges
8. `Registro de Procedencia de Datos — KENGOOLD Trends` - 6 edges
9. `1. Sección 2 — Análisis de Fundamentos, Modelos, Estándares y Controles` - 6 edges
10. `Bloque 4: Redes LAN/Wi-Fi, Tráfico y Propuesta Final (Fases 6-9)` - 6 edges

## Surprising Connections (you probably didn't know these)
- `Fase 6: Seguridad en redes LAN e inalámbricas (`6.1` – `6.6`)` --references--> `Simuladores y diagramación (Packet Tracer, GNS3, EVE-NG, Draw.io)`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Fase 6: Seguridad en redes LAN e inalámbricas (`6.1` – `6.6`)` --references--> `Seguridad inalámbrica (WPA2/WPA3, red invitados, sin WPS)`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Fase 9: Presentación final del proyecto (`9.1` – `9.3`)` --references--> `Entrega final Moodle (Semana 16: Informe UEA + Video 10-15 min)`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Pilares CID, trazabilidad y continuidad` --implements--> `Inventario de 15 activos (ACT-01 a ACT-15) en 9 categorías CID`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica.pdf → entregas/entrega-01-fundamentos-y-riesgos/evidencias/02_inventario_y_clasificacion_activos_cid.md
- `Diagrama general inicial en 4 zonas (Mermaid y .drawio — modelo académico)` --implements--> `Principio ético-legal y entorno controlado`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/evidencias/03_diagrama_general_entorno_inicial.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Cadena documental completa de Entrega 01 (Contexto -> Activos CID -> Diagrama -> Controles y Riesgos -> Procedencia)** — ev01_kengoold_trends_organizacion, ev02_inventario_15_activos_cid, ev03_diagrama_entorno_inicial_mermaid_drawio, ev04_matriz_riesgos_5x5_15_riesgos, ev05_registro_procedencia_etiquetas [EXTRACTED 1.00]
- **Capas de defensa en profundidad (Organización, Web, BD, LAN/Wi-Fi)** — guia_guia_practicas_01_seguridad_informatica_iso_iec_27001_27002, guia_guia_practicas_01_seguridad_informatica_owasp_seguridad_web, guia_guia_practicas_01_seguridad_informatica_control_acceso_y_sqli_bd, guia_guia_practicas_01_seguridad_informatica_seguridad_lan_vlan_acl, guia_guia_practicas_01_seguridad_informatica_seguridad_wifi_wpa2_wpa3 [INFERRED 0.85]

## Communities (13 total, 1 thin omitted)

### Community 0 - "Entrega 04: Redes LAN/Wi-Fi y Tráfico"
Cohesion: 0.10
Nodes (23): Entrega 04: Redes LAN/Inalámbricas y Propuesta Integral Final, Fase 6: Seguridad en redes LAN e inalámbricas (`6.1` – `6.6`), Fase 7: Análisis de tráfico, monitoreo y evidencias técnicas (`7.1` – `7.5`), Fase 8: Propuesta integral de seguridad informática (`8.1` – `8.4`), Fase 9: Presentación final del proyecto (`9.1` – `9.3`), Organización de Subcarpetas en esta Entrega, Secciones de la Guía Cubiertas, Fase 1: Caracterización del entorno organizacional y activos de información (+15 more)

### Community 10 - "Índice y Alcance de Entrega 01"
Cohesion: 0.29
Nodes (7): Entrega 01: Fundamentos y Gestión de Riesgos, Estado Actual por Subcarpeta en esta Entrega, Fase 1: Caracterización del entorno organizacional y activos de información (`1.1` – `1.5`), Fase 2: Análisis de fundamentos, modelos y estándares de seguridad informática (`2.1` – `2.4`), Fase 3: Gestión del riesgo, amenazas y vulnerabilidades (`3.1` – `3.4`), Secciones de la Guía Cubiertas, Índice de Evidencias Desarrolladas (`evidencias/`)

### Community 11 - "Procedencia y Trazabilidad de Datos"
Cohesion: 0.33
Nodes (6): 1. Datos Públicos Verificados (`🟢`), 2. Datos Generados (`🟣`), 3. Juicios del Analista (`⚪`), 4. Reglas Aplicadas para la Generación de Datos Ficticios, Convención de Etiquetas, Registro de Procedencia de Datos — KENGOOLD Trends

### Community 12 - "Sección 1.5: Diagrama Inicial y Brechas"
Cohesion: 0.40
Nodes (5): Correspondencia entre Componentes del Diagrama y los 15 Activos (Sección 1.3) `🟣`, Diagrama General del Entorno Tecnológico Inicial — KENGOOLD Trends (Sección 1.5), Diagrama General del Entorno Tecnológico Inicial (Mermaid) `🟣` / `⚪`, Leyenda de Procedencia de Datos, Resumen de Controles Existentes vs. Controles Ausentes (`⚪`)

### Community 2 - "Estándares ISO/NIST/CIS y Metodología"
Cohesion: 0.14
Nodes (13): Entregas Parciales e Incrementales, Estructura Estándar por Entrega, Metodología Incremental y Acumulativa, 10 medidas físicas y lógicas + justificación costo/esfuerzo PYME, Mapeo normativo verificado (ISO/IEC 27001/27002:2022, NIST CSF 2.0, CIS Controls v8 IG1 y 5 políticas internas), 11 amenazas (3.1) y 7 perfiles de atacantes (3.2) en KENGOOLD Trends, Entrega final Moodle (Semana 16: Informe UEA + Video 10-15 min), Formato UEA y Norma APA 7ma Edición (+5 more)

### Community 3 - "Entregas 02 y 03: Web y Bases de Datos"
Cohesion: 0.18
Nodes (13): Entrega 02: Seguridad para Sistemas Web, Fase 4: Seguridad para sistemas web (`4.1` – `4.7`), Organización de Subcarpetas en esta Entrega, Secciones de la Guía Cubiertas, Entrega 03: Seguridad en Bases de Datos, Fase 5: Seguridad en bases de datos (`5.1` – `5.6`), Organización de Subcarpetas en esta Entrega, Secciones de la Guía Cubiertas (+5 more)

### Community 4 - "Estructura General y Hoja de Ruta"
Cohesion: 0.15
Nodes (13): 2627-SI-Guerrero-Kenneth, Convención de Subcarpetas por Entrega, Ecosistema de Herramientas Sugeridas en la Guía, Estado del Proyecto, Estructura del Proyecto y Plan de Entregas Incrementales, Ficha Técnica de la Guía de Prácticas #01, Mapa de Entregas Incrementales, Objetivo de la práctica (+5 more)

### Community 5 - "Sección 1.2: Contexto Organizacional"
Cohesion: 0.17
Nodes (12): 1. Nombre ficticio y ubicación del caso de estudio `🟣`, 2. Actividad principal `🟣`, 3. Número aproximado de usuarios `🟣`, 4. Áreas o departamentos `🟣`, 5. Servicios tecnológicos utilizados `🟣`, 6. Sistemas de información principales `🟣`, 7. Conectividad interna y externa `🟣`, 8. Necesidades de protección de la información `⚪` / `🟢` (+4 more)

### Community 6 - "Sección 3: Riesgos y Matriz 5×5"
Cohesion: 0.17
Nodes (12): 2.1. Identificación de amenazas internas y externas aplicadas a KENGOOLD Trends (Sección 3.1), 2.2. Caracterización del perfil de posibles atacantes (Sección 3.2), 2.3. Matriz de riesgos 5×5 y mapa de calor (Sección 3.3), 2.4. Priorización justificada de riesgos y hoja de ruta de tratamiento (Sección 3.4), 2. Sección 3 — Gestión del Riesgo, Amenazas y Vulnerabilidades, A. Criterios de priorización aplicados (`⚪`), A. Escalas de valoración de Probabilidad (`P`), Impacto (`I`) y Nivel de Riesgo (`NR = P × I`) (`🟢` / `⚪`), B. Matriz de riesgos 5×5 de KENGOOLD Trends (15 riesgos identificados) (+4 more)

### Community 7 - "Sección 2: Fundamentos y Controles"
Cohesion: 0.20
Nodes (10): 1.1. Aplicación de los 8 conceptos básicos de seguridad informática (Sección 2.1), 1.2. Relación del escenario organizacional con modelos, estándares y políticas (Sección 2.2), 1.3. Medidas de seguridad física y lógica aplicables al caso (Sección 2.3), 1.4. Tabla relacional Activo → Amenaza → Vulnerabilidad → Impacto → Control recomendado (Sección 2.4), 1.5. Justificación de controles prioritarios (`⚪`), 1. Sección 2 — Análisis de Fundamentos, Modelos, Estándares y Controles, A. Marco comparativo de estándares y modelos aplicables, B. Conjunto mínimo de políticas internas de seguridad propuestas para KENGOOLD Trends (`⚪`) (+2 more)

### Community 8 - "Secciones 1.3–1.4: Activos y CID"
Cohesion: 0.22
Nodes (9): Cobertura de Categorías (Sección 1.3) y Distribución de Criticidad, Convención de Etiquetas y Escala de Valoración CID, Criterios de clasificación CID (escala 1–3 por dimensión), Distribución por nivel de criticidad `⚪`, Etiquetas de origen del dato, Inventario y Clasificación CID de Activos de Información (Secciones 1.3 y 1.4), Lectura Analítica Preliminar `⚪`, Tabla Maestra: Inventario y Clasificación CID (15 Activos / 9 Categorías) (+1 more)

### Community 1 - "Caso KENGOOLD Trends y Bloques"
Cohesion: 0.24
Nodes (13): Bloque 1: Fundamentos, Activos y Riesgos (Fases 1-3), Bloque 2: Seguridad en Sistemas Web (Fase 4), Bloque 3: Seguridad en Bases de Datos (Fase 5), Bloque 4: Redes LAN/Wi-Fi, Tráfico y Propuesta Final (Fases 6-9), Estructura interna: 5 áreas y 18 usuarios (2 técnicos Soporte TI), Ley Orgánica de Protección de Datos Personales (LOPDP — Ecuador), KENGOOLD Trends (PYME textil sostenible y e-commerce — Loja, ficticia), Infraestructura local (ACT-08 Servidor local, ACT-09 Diseños, ACT-10 Nube, ACT-11 LAN, ACT-12 Wi-Fi, ACT-13/14/15 Endpoints) (+5 more)

## Knowledge Gaps
- **2 isolated node(s):** `8 conceptos fundamentales aplicados (CID, Autenticación, Autorización, Trazabilidad, No repudio, Continuidad)`, `Universidad Estatal Amazónica (UEA)`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 67 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Prácticas #01 (UEA-L-UFPTI-015)` connect `Estándares ISO/NIST/CIS y Metodología` to `Entrega 04: Redes LAN/Wi-Fi y Tráfico`, `Referencias Cruzadas de Evidencias`, `Entregas 02 y 03: Web y Bases de Datos`?**
  _High betweenness centrality (0.441) - this node is a cross-community bridge._
- **What connects `8 conceptos fundamentales aplicados (CID, Autenticación, Autorización, Trazabilidad, No repudio, Continuidad)`, `Universidad Estatal Amazónica (UEA)` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Entrega 04: Redes LAN/Wi-Fi y Tráfico` be split into smaller, more focused modules?**
  _Cohesion score 0.10276679841897234 - nodes in this community are weakly interconnected._
- **Why does `Fundamentos, Estándares, Controles y Matriz de Riesgos — KENGOOLD Trends (Secciones 2 y 3)` connect `Sección 2: Fundamentos y Controles` to `Referencias Cruzadas de Evidencias`, `Sección 3: Riesgos y Matriz 5×5`?**
  _High betweenness centrality (0.248) - this node is a cross-community bridge._
- **Should `Estándares ISO/NIST/CIS y Metodología` be split into smaller, more focused modules?**
  _Cohesion score 0.1437908496732026 - nodes in this community are weakly interconnected._
- **Why does `2627-SI-Guerrero-Kenneth` connect `Estructura General y Hoja de Ruta` to `Entrega 04: Redes LAN/Wi-Fi y Tráfico`, `Referencias Cruzadas de Evidencias`?**
  _High betweenness centrality (0.212) - this node is a cross-community bridge._