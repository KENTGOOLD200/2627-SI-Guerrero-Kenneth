# 2627-SI-Guerrero-Kenneth

Repositorio del proyecto de la asignatura **Seguridad Informática** (`UEA-L-UFPTI-015`), correspondiente a la carrera de **Ingeniería en Telecomunicaciones e Informática** de la **Universidad Estatal Amazónica (UEA)**.

- **Documento oficial de referencia:** [Guía de Prácticas #01 — Seguridad Informática (PDF)](./guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Estado del Proyecto

> **Estado actual:** En desarrollo (**Entrega 01 — Completada**). Se definió la organización caso de estudio ficticia/académica **KENGOOLD Trends** (matriz simulada en Loja, Ecuador; diseño y comercialización minorista/mayorista de prendas sostenibles con empaques biodegradables; `18` usuarios internos simulados en 5 áreas y canal e-commerce). Ya están completadas y organizadas las **Secciones 1, 2 y 3 (`1.1` a `3.4`)** en [`evidencias/`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/), el informe oficial UEA en [`documento/INFORME_AVANCE_01_UEA_KENNETHGUERRERO.pdf`](./entregas/entrega-01-fundamentos-y-riesgos/documento/INFORME_AVANCE_01_UEA_KENNETHGUERRERO.pdf), las 12 diapositivas en [`presentacion/Seguridad Informática — KENGOOLD Trends (Avance 01 - Kenneth Guerrero).pdf`](./entregas/entrega-01-fundamentos-y-riesgos/presentacion/Seguridad%20Inform%C3%A1tica%20%E2%80%94%20KENGOOLD%20Trends%20%28Avance%2001%20-%20Kenneth%20Guerrero%29.pdf), el guion cronometrado (`6:00 min`) en [`guion-video/guion_video_entrega_01.md`](./entregas/entrega-01-fundamentos-y-riesgos/guion-video/guion_video_entrega_01.md) y el enlace institucional al video en OneDrive UEA dentro del [`README.md` de la Entrega 01](./entregas/entrega-01-fundamentos-y-riesgos/README.md).
>
> **Siguiente etapa:** Entrega 02 — Seguridad para sistemas web (`4.1` – `4.7`).

### Resumen de Progreso por Fase

| Fase | Descripción | Entrega | Estado |
| :--- | :--- | :--- | :--- |
| **Fase 0** | Almacenamiento de guía, análisis integral, hoja de ruta y estructura de entregas | — | Completado |
| **Fase 1** | Caracterización del entorno organizacional y activos de información (`1.1` – `1.5`) | [Entrega 01](./entregas/entrega-01-fundamentos-y-riesgos/README.md) | Completado |
| **Fase 2** | Análisis de fundamentos, modelos y estándares de seguridad informática (`2.1` – `2.4`) | [Entrega 01](./entregas/entrega-01-fundamentos-y-riesgos/README.md) | Completado |
| **Fase 3** | Gestión del riesgo, amenazas y vulnerabilidades (`3.1` – `3.4`) | [Entrega 01](./entregas/entrega-01-fundamentos-y-riesgos/README.md) | Completado |
| **Fase 4** | Seguridad para sistemas web | [Entrega 02](./entregas/entrega-02-seguridad-web/README.md) | Pendiente |
| **Fase 5** | Seguridad en bases de datos | [Entrega 03](./entregas/entrega-03-seguridad-bases-de-datos/README.md) | Pendiente |
| **Fase 6** | Seguridad en redes LAN e inalámbricas | [Entrega 04](./entregas/entrega-04-redes-y-propuesta-final/README.md) | Pendiente |
| **Fase 7** | Análisis de tráfico, monitoreo y evidencias técnicas | [Entrega 04](./entregas/entrega-04-redes-y-propuesta-final/README.md) | Pendiente |
| **Fase 8** | Propuesta integral de seguridad informática | [Entrega 04](./entregas/entrega-04-redes-y-propuesta-final/README.md) | Pendiente |
| **Fase 9** | Presentación final del proyecto (Informe UEA y Video) | [Entrega 04](./entregas/entrega-04-redes-y-propuesta-final/README.md) | Pendiente |

---

## Estructura del Proyecto y Plan de Entregas Incrementales

El desarrollo de la práctica se organiza en **4 entregas parciales, incrementales y acumulativas** dentro de `entregas/`, alineadas con los cuatro bloques de la guía, de modo que cada etapa consolida lo anterior y suma el nuevo bloque hasta integrar el proyecto final en la cuarta entrega. Véase también la guía de metodología en [entregas/README.md](./entregas/README.md).

```text
2627-SI-Guerrero-Kenneth/
├── .agents/
│   ├── rules/
│   │   └── graphify.md                             # Regla activa para consultar la memoria del grafo
│   └── workflows/
│       └── graphify.md                             # Flujo /graphify para actualizar el grafo
├── .gitattributes                                  # Merge driver automático para graph.json
├── .gitignore                                      # Ignora cachés locales y archivos temporales
├── README.md                                       # Análisis completo de la guía y mapa general
├── assets/                                         # Recursos gráficos del proyecto
│   └── diagrama_entorno_inicial_kengoold_trends.jpg
├── guia/
│   └── Guia_Practicas_01_Seguridad_Informatica.pdf # Guía oficial UEA
├── entregas/
│   ├── README.md                                   # Metodología incremental y acumulativa
│   ├── entrega-01-fundamentos-y-riesgos/           # Fases 1, 2 y 3 (1.1 - 3.4)
│   │   ├── README.md
│   │   ├── documento/
│   │   │   └── INFORME_AVANCE_01_UEA_KENNETHGUERRERO.pdf
│   │   ├── presentacion/
│   │   │   └── Seguridad Informática — KENGOOLD Trends (Avance 01 - Kenneth Guerrero).pdf
│   │   ├── guion-video/
│   │   │   └── guion_video_entrega_01.md
│   │   └── evidencias/
│   │       ├── 01_contexto_organizacional_kengoold_trends.md
│   │       ├── 02_inventario_y_clasificacion_activos_cid.md
│   │       ├── 03_diagrama_general_entorno_inicial.md
│   │       ├── 04_tablas_controles_y_matriz_riesgos.md
│   │       └── 05_registro_procedencia_datos.md
│   ├── entrega-02-seguridad-web/                   # Acumulado + Fase 4 (OWASP / Web)
│   │   ├── README.md
│   │   ├── documento/
│   │   │   └── INFORME_AVANCE_01_UEA_KENNETHGUERRERO.pdf
│   │   ├── presentacion/
│   │   │   └── Seguridad Informática — KENGOOLD Trends (Avance 01 - Kenneth Guerrero).pdf
│   │   ├── guion-video/
│   │   │   └── guion_video_entrega_01.md
│   │   └── evidencias/.gitkeep
│   ├── entrega-03-seguridad-bases-de-datos/        # Acumulado + Fase 5 (SGBD / SQLi)
│   │   ├── README.md
│   │   ├── documento/
│   │   │   └── INFORME_AVANCE_01_UEA_KENNETHGUERRERO.pdf
│   │   ├── presentacion/
│   │   │   └── Seguridad Informática — KENGOOLD Trends (Avance 01 - Kenneth Guerrero).pdf
│   │   ├── guion-video/
│   │   │   └── guion_video_entrega_01.md
│   │   └── evidencias/.gitkeep
│   └── entrega-04-redes-y-propuesta-final/         # Acumulado + Fases 6, 7, 8 y 9 (Cierre)
│       ├── README.md
│       ├── documento/.gitkeep
│       ├── presentacion/.gitkeep
│       ├── guion-video/.gitkeep
│       └── evidencias/.gitkeep
└── graphify-out/                                   # Memoria persistente y grafo del proyecto
    ├── GRAPH_REPORT.md                             # Reporte de nodos y relaciones
    ├── graph.html                                  # Mapa interactivo visual
    ├── graph.json                                  # Base de conocimiento consultable
    └── wiki/
        └── index.md                                # Wiki estructurada por comunidades temáticas
```

### Mapa de Entregas Incrementales

| Entrega | Bloque temático (incremental y acumulativo) | Secciones de la guía | Estado |
| :--- | :--- | :--- | :--- |
| [Entrega 01](./entregas/entrega-01-fundamentos-y-riesgos/README.md) | Fundamentos, activos, estándares y gestión de riesgos | Fases 1, 2 y 3 (`1.1` – `3.4`) | Completado |
| [Entrega 02](./entregas/entrega-02-seguridad-web/README.md) | Acumulado + Seguridad para sistemas web (OWASP) | Fase 4 (`4.1` – `4.7`) | Pendiente |
| [Entrega 03](./entregas/entrega-03-seguridad-bases-de-datos/README.md) | Acumulado + Seguridad en bases de datos (SGBD / SQLi) | Fase 5 (`5.1` – `5.6`) | Pendiente |
| [Entrega 04](./entregas/entrega-04-redes-y-propuesta-final/README.md) | Acumulado + Redes LAN/Wi-Fi, tráfico, propuesta integral y cierre | Fases 6, 7, 8 y 9 (`6.1` – `9.3`) | Pendiente |

### Convención de Subcarpetas por Entrega

Cada entrega mantiene la misma estructura interna:
- `documento/`: Informe de avance en formato UEA (y en la Entrega 04, el Informe Final consolidado).
- `presentacion/`: Diapositivas de apoyo para la exposición de la etapa.
- `guion-video/`: Guion cronometrado para grabar el video explicativo.
- `evidencias/`: Diagramas, matrices, scripts, archivos de simuladores, capturas y registros técnicos.

---

## Ficha Técnica de la Guía de Prácticas #01

| Campo | Detalle según la guía oficial |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Unidad de Organización Curricular / Campo de estudio** | Profesional / Profesional |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **N° de Práctica** | 1 |
| **Título de la práctica** | Guía de Prácticas #01: Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado. |
| **Unidad declarada en cabecera** | Unidad N° 4.- Seguridad en Redes LAN e Inalámbricas *(con enfoque integrador de todas las unidades de la asignatura)* |
| **Tipo de práctica** | Prácticas Experimentales de Escritorio |
| **Duración estimada** | 32 horas |
| **Modalidad de trabajo** | Individual o grupal (máximo 3 personas) |
| **Escenarios de aprendizaje** | Escenarios reales/cercanos (fuente primaria si aplica) y escenarios de escritorio virtuales/simulados (fuente secundaria) |
| **Cronograma académico** | Desarrollo progresivo en todas las unidades desde la **semana 1 hasta la 15** |
| **Entrega final** | Al finalizar la **semana 16**, mediante el Aula Virtual (**Moodle**) de la asignatura (Informe en formato UEA + Video) |

---

## Objetivo y Alcance Ético-Legal

### Objetivo de la práctica
Desarrollar la Guía de Prácticas #01 tributando al aprendizaje integral de la asignatura Seguridad Informática mediante cuatro ejes principales:
1. Describir conceptos, objetivos, modelos, estándares y componentes de la seguridad informática aplicables a una organización.
2. Aplicar principios relevantes de seguridad en el diseño de sistemas web seguros.
3. Evaluar amenazas y riesgos en sistemas informáticos y bases de datos, proponiendo controles adecuados.
4. Diseñar soluciones de seguridad para redes de computadores, LAN e inalámbricas, utilizando herramientas digitales, simuladores, laboratorios virtuales y análisis técnico en entornos controlados.

### Restricción ética, académica y legal (obligatoria)
- Todo el trabajo debe ejecutarse estrictamente bajo principios éticos, académicos y legales.
- Las pruebas, simulaciones, capturas de tráfico y revisiones de vulnerabilidades deben realizarse **únicamente en entornos propios, virtuales, académicos, simulados o expresamente autorizados**.
- **Queda terminantemente prohibido** realizar pruebas, escaneos, accesos o intervenciones sobre sistemas, redes o aplicaciones reales que no cuenten con autorización expresa.

---

## Hoja de Ruta Completa (Fases 1 a 9)

### Fase 1: Caracterización del entorno organizacional y activos de información
- [x] **1.1. Seleccionar un entorno organizacional ficticio o realista** → **KENGOOLD Trends** (caso ficticio/académico en Loja, Ecuador).
- [x] **1.2. Describir el contexto general de la organización** ([`01_contexto_organizacional_kengoold_trends.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/01_contexto_organizacional_kengoold_trends.md)), considerando los 8 aspectos requeridos:
  - Nombre ficticio de la organización.
  - Actividad principal.
  - Número aproximado de usuarios.
  - Áreas o departamentos.
  - Servicios tecnológicos utilizados.
  - Sistemas de información principales.
  - Conectividad interna y externa.
  - Necesidades de protección de la información.
- [x] **1.3. Identificar los principales activos de información** (`ACT-01` a `ACT-15` en [`02_inventario_y_clasificacion_activos_cid.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/02_inventario_y_clasificacion_activos_cid.md)):
  - Equipos informáticos.
  - Servidores.
  - Bases de datos.
  - Aplicaciones web.
  - Sistemas de autenticación.
  - Información sensible.
  - Redes LAN e inalámbricas.
  - Dispositivos móviles.
  - Servicios en la nube (si aplica).
- [x] **1.4. Clasificar los activos según su importancia** para la organización, considerando criterios de **confidencialidad, integridad y disponibilidad** ([`02_inventario_y_clasificacion_activos_cid.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/02_inventario_y_clasificacion_activos_cid.md)).
- [x] **1.5. Elaborar un diagrama general del entorno tecnológico** ([`03_diagrama_general_entorno_inicial.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/03_diagrama_general_entorno_inicial.md) e imagen en [`assets/diagrama_entorno_inicial_kengoold_trends.jpg`](./assets/diagrama_entorno_inicial_kengoold_trends.jpg)).

### Fase 2: Análisis de fundamentos, modelos y estándares de seguridad informática
- [x] **2.1. Describir los conceptos básicos de seguridad informática** aplicados al escenario seleccionado ([`04_tablas_controles_y_matriz_riesgos.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md)):
  - Confidencialidad.
  - Integridad.
  - Disponibilidad.
  - Autenticación.
  - Autorización.
  - Trazabilidad.
  - No repudio.
  - Continuidad de servicios.
- [x] **2.2. Relacionar el escenario organizacional con modelos o estándares de seguridad** ([`04_tablas_controles_y_matriz_riesgos.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md)):
  - ISO/IEC 27001.
  - ISO/IEC 27002.
  - Marco de Ciberseguridad NIST (NIST CSF).
  - Buenas prácticas de gestión de riesgos.
  - Políticas internas de seguridad.
- [x] **2.3. Identificar medidas de seguridad física y lógica** aplicables al caso ([`04_tablas_controles_y_matriz_riesgos.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md)):
  - Control de acceso físico.
  - Protección de equipos.
  - Copias de seguridad.
  - Antivirus o EDR.
  - Actualización de sistemas.
  - Gestión de contraseñas.
  - Políticas de usuarios.
  - Registro de eventos.
  - Segmentación de red.
  - Cifrado de información.
- [x] **2.4. Elaborar una tabla resumen** que relacione: *Activo*, *Amenaza*, *Vulnerabilidad*, *Impacto* y *Control de seguridad recomendado* ([`04_tablas_controles_y_matriz_riesgos.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md)).

### Fase 3: Gestión del riesgo, amenazas y vulnerabilidades
- [x] **3.1. Identificar amenazas internas y externas** que podrían afectar el entorno organizacional ([`04_tablas_controles_y_matriz_riesgos.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md)):
  - Malware.
  - Phishing.
  - Accesos no autorizados.
  - Pérdida de información.
  - Robo de credenciales.
  - Ingeniería social.
  - Errores humanos.
  - Fallas de configuración.
  - Ataques a servicios web.
  - Ataques a bases de datos.
  - Interceptación en redes inalámbricas.
- [x] **3.2. Caracterizar el perfil de posibles atacantes** ([`04_tablas_controles_y_matriz_riesgos.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md)):
  - Usuario interno negligente.
  - Usuario interno malintencionado.
  - Atacante externo.
  - Ciberdelincuente.
  - Bot automatizado.
  - Competidor desleal.
  - Actor oportunista.
- [x] **3.3. Elaborar una matriz básica de riesgos** (`R-01` a `R-15` en escala 5×5 + mapa de calor en [`04_tablas_controles_y_matriz_riesgos.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md)) que incluya:
  - Activo afectado.
  - Amenaza.
  - Vulnerabilidad.
  - Probabilidad.
  - Impacto.
  - Nivel de riesgo.
  - Medida de tratamiento recomendada.
- [x] **3.4. Priorizar los riesgos identificados**, justificando cuáles requieren atención inmediata y cuáles pueden gestionarse mediante controles preventivos, correctivos o de monitoreo ([`04_tablas_controles_y_matriz_riesgos.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md)).

### Fase 4: Seguridad para sistemas web
- [ ] **4.1. Definir un escenario de aplicación web** relacionado con la organización seleccionada (portal institucional, sistema de matrículas, tienda en línea, sistema de citas, intranet, panel administrativo, API de servicios o sistema de consulta de información).
- [ ] **4.2. Describir la arquitectura web propuesta**, considerando:
  - Cliente.
  - Servidor web.
  - Servidor de aplicaciones.
  - Base de datos.
  - Autenticación de usuarios.
  - Control de sesiones.
  - API (si aplica).
  - Conexión segura mediante HTTPS.
  - Roles de usuarios.
- [ ] **4.3. Identificar la superficie de ataque** de la aplicación web:
  - Formularios de inicio de sesión.
  - Formularios de registro.
  - Panel administrativo.
  - Parámetros de URL.
  - Subida de archivos.
  - API.
  - Cookies.
  - Sesiones.
  - Conexión con base de datos.
- [ ] **4.4. Analizar vulnerabilidades críticas en aplicaciones web** (referencia OWASP):
  - Inyección.
  - Fallas de autenticación.
  - Control de acceso roto.
  - Exposición de datos sensibles.
  - Configuración insegura.
  - Cross-Site Scripting (XSS).
  - Componentes vulnerables.
  - Fallas de registro y monitoreo.
- [ ] **4.5. Utilizar (si está disponible) un entorno de práctica controlado** como OWASP Juice Shop, DVWA, WebGoat u otro laboratorio académico equivalente, estrictamente con fines educativos y en entornos propios o autorizados.
- [ ] **4.6. Aplicar una revisión básica de seguridad** usando OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales; presentar capturas de pantalla y explicación general de hallazgos (sin acciones sobre sistemas reales no autorizados).
- [ ] **4.7. Proponer controles de desarrollo seguro**:
  - Validación de entradas.
  - Uso de consultas preparadas.
  - Control de autenticación.
  - Gestión segura de sesiones.
  - Control de roles y permisos.
  - Protección de cookies.
  - Uso de HTTPS.
  - Manejo seguro de errores.
  - Registro y monitoreo de eventos.
  - Protección de API.

### Fase 5: Seguridad en bases de datos
- [ ] **5.1. Definir una base de datos** relacionada con el escenario organizacional (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- [ ] **5.2. Identificar activos, amenazas y riesgos asociados** a la base de datos:
  - Información sensible.
  - Credenciales.
  - Datos personales.
  - Registros financieros.
  - Información académica.
  - Historiales o transacciones.
  - Configuraciones críticas.
- [ ] **5.3. Diseñar un esquema básico de control de acceso**:
  - Usuarios administradores.
  - Usuarios operativos.
  - Usuarios de consulta.
  - Roles y privilegios.
  - Principio de mínimo privilegio.
  - Restricción de permisos innecesarios.
- [ ] **5.4. Implementar o describir controles básicos** en MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin u otra herramienta equivalente:
  - Creación de usuarios.
  - Asignación de privilegios.
  - Revocación de permisos.
  - Contraseñas seguras.
  - Copias de seguridad.
  - Restauración básica.
  - Registro de accesos o auditoría.
- [ ] **5.5. Analizar el riesgo de inyección SQL (SQLi) desde un enfoque preventivo**, explicando conceptualmente cómo se produce y proponiendo medidas de mitigación:
  - Validación de entradas.
  - Consultas preparadas.
  - Procedimientos almacenados seguros.
  - Control de errores.
  - Limitación de privilegios.
  - Monitoreo de consultas sospechosas.
- [ ] **5.6. Proponer controles avanzados de protección**:
  - Cifrado de datos sensibles.
  - Integridad de registros.
  - Auditoría.
  - Monitoreo.
  - Respaldo periódico.
  - Recuperación ante fallos.
  - Hardening del motor de base de datos.
  - Separación de ambientes de desarrollo y producción.

### Fase 6: Seguridad en redes LAN e inalámbricas
- [ ] **6.1. Diseñar o simular una red LAN básica** relacionada con el escenario organizacional utilizando Cisco Packet Tracer, GNS3, EVE-NG, Draw.io u otra herramienta equivalente.
- [ ] **6.2. Incluir en la topología** (según alcance del trabajo):
  - Router.
  - Switch.
  - Equipos finales.
  - Servidor.
  - Punto de acceso inalámbrico.
  - Segmentos de red.
  - VLAN (si aplica).
  - Firewall o reglas de filtrado.
  - Conexión a internet simulada.
- [ ] **6.3. Identificar amenazas y problemáticas de seguridad en redes LAN**:
  - Acceso no autorizado.
  - Conexiones no controladas.
  - Puertos inseguros.
  - Falta de segmentación.
  - Tráfico no monitoreado.
  - Uso de contraseñas débiles.
  - Equipos sin actualización.
  - Configuraciones por defecto.
  - Riesgos de propagación de malware.
- [ ] **6.4. Proponer o aplicar controles de seguridad en la red LAN**:
  - Segmentación mediante VLAN.
  - Listas de control de acceso (ACL).
  - Contraseñas seguras.
  - Desactivación de servicios innecesarios.
  - Seguridad de puertos (Port Security).
  - Monitoreo de tráfico.
  - Registro de eventos.
  - Buenas prácticas de hardening.
- [ ] **6.5. Diseñar o analizar una red inalámbrica segura**, considerando:
  - SSID.
  - Autenticación.
  - Cifrado WPA2 o WPA3.
  - Contraseña robusta.
  - Separación de red de invitados.
  - Ubicación de puntos de acceso.
  - Control de cobertura.
  - Actualización de firmware.
  - Desactivación de configuraciones inseguras.
- [ ] **6.6. Comparar configuraciones inalámbricas inseguras y seguras**, explicando riesgos asociados a redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado o falta de segmentación.

### Fase 7: Análisis de tráfico, monitoreo y evidencias técnicas
- [ ] **7.1. Utilizar Wireshark, herramientas internas del simulador, registros de sistema o equivalentes** para observar tráfico de red en un entorno propio, simulado o autorizado.
- [ ] **7.2. Capturar o analizar tráfico básico**:
  - ARP.
  - ICMP.
  - DNS.
  - HTTP.
  - HTTPS/TLS.
  - DHCP.
  - Tráfico de autenticación (si aplica).
  - Tráfico generado por pruebas internas del simulador.
- [ ] **7.3. Interpretar de forma básica los resultados observados**, documentando:
  - Dirección origen.
  - Dirección destino.
  - Protocolo.
  - Tipo de paquete.
  - Puerto utilizado.
  - Posible riesgo asociado.
  - Recomendación de seguridad.
- [ ] **7.4. Complementar el análisis (cuando sea posible)** con herramientas de monitoreo o revisión de logs como Wazuh, registros del sistema operativo, eventos del servidor web, logs de base de datos o equivalentes.
- [ ] **7.5. Presentar capturas de pantalla claras y una explicación técnica** de las evidencias obtenidas.

### Fase 8: Propuesta integral de seguridad informática
- [ ] **8.1. Integrar los resultados obtenidos** en las fases anteriores y elaborar una propuesta integral de seguridad informática para la organización seleccionada.
- [ ] **8.2. Incluir los 13 componentes obligatorios en la propuesta**:
  1. Descripción del escenario.
  2. Inventario básico de activos.
  3. Matriz de riesgos.
  4. Controles físicos.
  5. Controles lógicos.
  6. Controles para aplicación web.
  7. Controles para base de datos.
  8. Controles para red LAN.
  9. Controles para red inalámbrica.
  10. Políticas básicas de seguridad.
  11. Recomendaciones de monitoreo.
  12. Recomendaciones de respaldo y recuperación.
  13. Plan básico de respuesta ante incidentes.
- [ ] **8.3. Elaborar un diagrama final de la solución de seguridad propuesta**, indicando los principales controles incorporados.
- [ ] **8.4. Justificar cómo la propuesta contribuye** a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios tecnológicos de la organización.

### Fase 9: Presentación final del proyecto
- [ ] **9.1. Redactar el informe final de la práctica** en el formato correspondiente de la Universidad Estatal Amazónica.
- [ ] **9.2. Preparar un video o exposición virtual de 10 a 15 minutos** donde se muestre:
  - El escenario organizacional seleccionado.
  - Los activos de información identificados.
  - La matriz de riesgos.
  - El análisis de seguridad web.
  - El análisis de seguridad en base de datos.
  - El diseño o simulación de seguridad LAN e inalámbrica.
  - Las evidencias de herramientas utilizadas.
  - La propuesta integral de seguridad.
  - Las conclusiones generales.
- [ ] **9.3. Incluir en anexos**:
  - Diagramas.
  - Capturas de pantalla.
  - Matrices de riesgo.
  - Tablas de controles.
  - Evidencias de simuladores.
  - Evidencias de herramientas de análisis.
  - Enlace del video con permisos de acceso habilitados.

---

## Ecosistema de Herramientas Sugeridas en la Guía

| Categoría | Herramientas referenciadas en la guía |
| :--- | :--- |
| **Diagramación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva o similares |
| **Simulación de redes** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Seguridad web y laboratorios** | OWASP ZAP, Burp Suite Community, herramientas del navegador, OWASP Juice Shop, DVWA, WebGoat, Kali Linux |
| **Bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Análisis de tráfico** | Wireshark, analizadores internos del simulador |
| **Monitoreo y auditoría (logs)** | Wazuh, registros del sistema operativo, eventos de servidor web y logs de base de datos |

---

## Requisitos de Entrega y Formato del Informe (UEA)

El informe final deberá seguir estrictamente el **Formato de la UEA para el Componente de Aplicación y Experimentación** e incluir las siguientes secciones:

1. **Introducción:** Fundamentación teórica (conceptualizaciones), antecedentes y justificación del tema. *Debe contener citas bibliográficas con autores de no más de 5 años de publicación.*
2. **Desarrollo:** Descripción de las actividades desarrolladas, escenarios empleados (escritorio, espacios abiertos, instalaciones), ubicación, características importantes y procedimientos aplicados.
3. **Resultados:** Resultados obtenidos de la investigación, indagación o aplicación en dependencia de cada actividad de la guía.
4. **Conclusiones:** Hallazgos o resultados más relevantes, con redacción precisa, concisa y clara respecto al objetivo de la práctica.
5. **Bibliografía:** Referencias basadas en la documentación recabada bajo **Norma APA 7ma. Edición** *(solo en casos excepcionales utilizar referencias con más de 5 años de antigüedad)*.
6. **Anexos:** Fotografías, capturas de pantalla, diagramas, matrices, tablas de controles, evidencias de simuladores/herramientas y enlace al video (con permisos habilitados) para evidenciar el trabajo realizado.

---

## Próximo Paso Inmediato

Completar los materiales finales de presentación de la **Entrega 01** tomando como fuente las evidencias ya consolidadas en [`entregas/entrega-01-fundamentos-y-riesgos/evidencias/`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/):
1. Redactar y exportar el **Informe de Avance 01** en formato oficial UEA (`documento/`).
2. Elaborar las **diapositivas de exposición** (`presentacion/`) y el **guion cronometrado** (`guion-video/`).
3. Grabar el **video explicativo** y registrar su enlace con permisos de visualización habilitados en el `README.md` de la Entrega 01.
