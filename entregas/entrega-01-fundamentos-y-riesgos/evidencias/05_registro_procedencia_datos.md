# Registro de Procedencia de Datos — KENGOOLD Trends

- **Organización:** **KENGOOLD Trends** *(ficticia/académica — matriz simulada en Loja, Ecuador)*
- **Entrega:** Entrega 01 — Fundamentos, entorno organizacional y gestión de riesgos (Secciones 1, 2 y 3)
- **Propósito:** Garantizar trazabilidad y transparencia metodológica diferenciando qué información proviene de fuentes públicas verificables, qué elementos fueron generados de forma verosímil para el caso de estudio y qué valoraciones corresponden al criterio analítico del equipo.
- **Referencias:** [Contexto organizacional](./01_contexto_organizacional_kengoold_trends.md) · [Inventario CID](./02_inventario_y_clasificacion_activos_cid.md) · [Diagrama inicial](./03_diagrama_general_entorno_inicial.md) · [Controles y matriz de riesgos](./04_tablas_controles_y_matriz_riesgos.md) · [README Entrega 01](../README.md)

---

## Convención de Etiquetas

| Etiqueta | Significado | Criterio de uso |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Dato o marco normativo observable en fuentes abiertas oficiales o bibliográficas verificables |
| 🟣 | **Generado** | Dato ficticio creado de manera coherente y conservadora para completar el escenario académico |
| 🟢🟣 | **Mixto** | Elemento cuya existencia o marco de referencia es público, pero su detalle operativo interno es generado |
| ⚪ | **Juicio del analista** | Estimaciones técnicas propias (valoración CID, criticidad, relación con controles y evaluación `P × I`) |

---

## 1. Datos Públicos Verificados (`🟢`)

| ID | Elemento / Dato utilizado | Archivos donde se aplica | Fuente pública verificable | Etiqueta |
| :-: | :--- | :--- | :--- | :---: |
| **DP-01** | Estructura de actividades (`1.1` a `3.4`), categorías de activos (9), 8 conceptos fundamentales, 10 medidas de seguridad, 11 amenazas y 7 perfiles de atacantes | `01_...md`, `02_...md`, `03_...md`, `04_...md` | Universidad Estatal Amazónica (UEA). *Guía de Prácticas #01: Seguridad Informática (`UEA-L-UFPTI-015`)* (<code>guia/<wbr>Guia_<wbr>Practicas_<wbr>01_<wbr>Seguridad_<wbr>Informatica.pdf</code>). | 🟢 |
| **DP-02** | Principios y deberes de protección de datos personales aplicables a clientes minoristas y mayoristas | <code>01_<wbr>contexto_<wbr>organizacional_<wbr>kengoold_<wbr>trends.md</code><br><code>02_<wbr>inventario_<wbr>y_<wbr>clasificacion_<wbr>activos_<wbr>cid.md</code><br><code>04_<wbr>tablas_<wbr>controles_<wbr>y_<wbr>matriz_<wbr>riesgos.md</code> | Asamblea Nacional del Ecuador. *Ley Orgánica de Protección de Datos Personales (LOPDP)*, Registro Oficial Suplemento N.° 459, 26 de mayo de 2021. | 🟢 |
| **DP-03** | Requisitos de un SGSI y catálogo oficial de controles organizacionales, de personas, físicos y tecnológicos | <code>02_<wbr>inventario_<wbr>y_<wbr>clasificacion_<wbr>activos_<wbr>cid.md</code><br><code>04_<wbr>tablas_<wbr>controles_<wbr>y_<wbr>matriz_<wbr>riesgos.md</code> | ISO/IEC 27001:2022 (*Cláusulas 4 a 10 y Anexo A*) e ISO/IEC 27002:2022 (*controles 5.1, 5.15, 5.17, 5.18, 5.23, 5.30, 6.3, 7.2, 7.8, 8.1, 8.5, 8.7, 8.8, 8.9, 8.13, 8.15, 8.20, 8.22, 8.24, 8.28*). | 🟢 |
| **DP-04** | Funciones y subcategorías del Marco de Ciberseguridad NIST | <code>04_<wbr>tablas_<wbr>controles_<wbr>y_<wbr>matriz_<wbr>riesgos.md</code> | National Institute of Standards and Technology (NIST). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29, febrero de 2024: funciones `GV`, `ID`, `PR`, `DE`, `RS`, `RC`). | 🟢 |
| **DP-05** | Salvaguardas priorizadas de higiene cibernética esencial para PYMEs (Grupo de Implementación 1) y segmentación complementaria | <code>04_<wbr>tablas_<wbr>controles_<wbr>y_<wbr>matriz_<wbr>riesgos.md</code> | Center for Internet Security (CIS). *CIS Critical Security Controls v8 / v8.1* (salvaguardas IG1 `1.1`, `3.3`, `3.6`, `4.1`, `5.2`, `6.3`, `6.5`, `7.3`, `8.2`, `10.1`, `11.2`, `11.3`, `12.1`, `14.1` e IG2 `12.2`). | 🟢 |
| **DP-06** | Directrices metodológicas de apreciación y tratamiento del riesgo de seguridad de la información | <code>04_<wbr>tablas_<wbr>controles_<wbr>y_<wbr>matriz_<wbr>riesgos.md</code> | ISO/IEC 27005:2022 (*Guidance on managing information security risks*) e ISO 31000:2018 (*Risk management — Guidelines*). | 🟢 |
| **DP-07** | Referencia geográfica general de la ciudad de Loja, Ecuador (utilizada solo como ciudad ficticia de matriz) | <code>01_<wbr>contexto_<wbr>organizacional_<wbr>kengoold_<wbr>trends.md</code><br><code>03_<wbr>diagrama_<wbr>general_<wbr>entorno_<wbr>inicial.md</code> | División político-administrativa pública del Ecuador (referencia general sin dirección física específica). | 🟢 |

---

## 2. Datos Generados (`🟣`)

| ID | Conjunto de datos generados | Archivos donde se aplica | Razón de plausibilidad | Etiqueta |
| :-: | :--- | :--- | :--- | :---: |
| **DG-01** | Identidad organizacional ficticia (**KENGOOLD Trends**), giro textil sostenible con empaques biodegradables y ciudad matriz simulada (Loja) | `01_...md`, `02_...md`, `03_...md`, `04_...md` | Modela una PYME ecuatoriana de comercio electrónico y confección/diseño sostenible sin exponer ninguna empresa real ni direcciones auténticas. | 🟣 |
| **DG-02** | Plantilla de **18 usuarios internos simulados** distribuidos en 5 áreas (Dirección/Diseño 3, Ventas/Atención 5, Administración/Inventarios 4, Logística/Almacén 4, Soporte TI Básico 2) | <code>01_<wbr>contexto_<wbr>organizacional_<wbr>kengoold_<wbr>trends.md</code><br><code>03_<wbr>diagrama_<wbr>general_<wbr>entorno_<wbr>inicial.md</code> | Proporción realista para una comercializadora pequeña con venta presencial, bodega, diseño propio y soporte TI reducido de 2 técnicos. | 🟣 |
| **DG-03** | Escala de usuarios externos simulados (**~1.200 clientes minoristas registrados** y **~35 mayoristas/distribuidores**) | `01_...md`, `02_...md`, `03_...md`, `04_...md` | Volumen verosímil para una tienda web consolidada a nivel regional/nacional con cartera B2C y B2B activa. | 🟣 |
| **DG-04** | Servicios tecnológicos y sistemas de información (VPS e-commerce, pasarela externa, correo en la nube, sistema local de inventarios, BD relacional y repositorio de diseños) | <code>01_<wbr>contexto_<wbr>organizacional_<wbr>kengoold_<wbr>trends.md</code><br><code>03_<wbr>diagrama_<wbr>general_<wbr>entorno_<wbr>inicial.md</code> | Corresponde al stack típico y de bajo costo de una PYME comercial que terceriza el cobro con tarjeta en una pasarela externa para reducir riesgo operativo. | 🟣 |
| **DG-05** | Brechas iniciales conservadoras (red LAN plana sin VLAN, Wi-Fi visitantes sin aislamiento total, ausencia de MFA generalizado, respaldos locales manuales sin esquema 3-2-1 y sin firewall perimetral dedicado) | `01_...md`, `03_...md`, `04_...md` | Refleja la madurez inicial habitual en PYMEs en crecimiento y permite justificar controles incrementales en las Secciones 2 y 3 sin inventar infraestructuras irreales. | 🟣 |
| **DG-06** | Inventario de **15 activos de información (`ACT-01` a `ACT-15`)** cubriendo las 9 categorías de la guía (12 estaciones, 6 móviles, periféricos, servidores, BD, web, autenticación, redes y nube) | <code>02_<wbr>inventario_<wbr>y_<wbr>clasificacion_<wbr>activos_<wbr>cid.md</code><br>`03_...md`, `04_...md` | Coincide exactamente con el personal (18 usuarios internos con puestos compartidos o móviles en bodega) y con los sistemas declarados en el contexto organizacional. | 🟣 |
| **DG-07** | Topología lógica inicial en 4 zonas (Externa/Internet, Nube/E-commerce, Oficina Matriz LAN plana en Loja y Línea base de controles) en formato gráfico (<code>assets/<wbr>diagrama_<wbr>entorno_<wbr>inicial_<wbr>kengoold_<wbr>trends.jpg</code>) | <code>03_<wbr>diagrama_<wbr>general_<wbr>entorno_<wbr>inicial.md</code><br><code>assets/<wbr>diagrama_<wbr>entorno_<wbr>inicial_<wbr>kengoold_<wbr>trends.jpg</code> | Representa un modelo académico conceptual sin direccionamiento IP real ni datos productivos, fiel al inventario de activos y a las brechas iniciales definidas. | 🟣 |
| **DG-08** | Escenarios operativos simulados para las 11 amenazas, los 7 perfiles de atacantes y los **15 riesgos (`R-01` a `R-15`)** | <code>04_<wbr>tablas_<wbr>controles_<wbr>y_<wbr>matriz_<wbr>riesgos.md</code> | Articula situaciones verosímiles en e-commerce y operación local textil (ransomware, fuerza bruta, BEC, SQLi, Wi-Fi compartido, extravío de móviles y errores de catálogo). | 🟣 |

---

## 3. Juicios del Analista (`⚪`)

| ID | Criterio o valoración | Archivos donde se aplica | Fundamento analítico | Etiqueta |
| :-: | :--- | :--- | :--- | :---: |
| **JA-01** | Necesidades de protección de la información (confidencialidad de clientes/diseños, integridad de precios/stock y disponibilidad comercial) | <code>01_<wbr>contexto_<wbr>organizacional_<wbr>kengoold_<wbr>trends.md</code> | Derivado de la dependencia del canal web, el manejo de datos personales y el valor de la propiedad intelectual textil. | ⚪ |
| **JA-02** | Asignación de puntajes `C`, `I`, `D` (1–3), umbrales de criticidad (`8–9` Crítico, `6–7` Alto, `4–5` Medio, `3` Bajo) y justificación de cada activo | <code>02_<wbr>inventario_<wbr>y_<wbr>clasificacion_<wbr>activos_<wbr>cid.md</code> | Evaluación cualitativa-cuantitativa basada en impacto operativo, exposición a Internet, sensibilidad del dato y sustituibilidad del activo. | ⚪ |
| **JA-03** | Contraste entre controles existentes y controles ausentes en la línea base tecnológica | <code>03_<wbr>diagrama_<wbr>general_<wbr>entorno_<wbr>inicial.md</code> | Identifica brechas realistas de partida que conectan directamente la topología inicial con el diseño de controles (Sección 2) y riesgos (Sección 3). | ⚪ |
| **JA-04** | Selección proporcional de controles, justificación costo/esfuerzo PYME, valoración `P × I` de `R-01` a `R-15`, mapa de calor 5×5 y hoja de ruta en 3 horizontes (`0–30 d`, `1–3 m`, `3–6 m`) | <code>04_<wbr>tablas_<wbr>controles_<wbr>y_<wbr>matriz_<wbr>riesgos.md</code> | Prioriza victorias rápidas de bajo costo y alto impacto asumibles por 2 técnicos de Soporte TI Básico antes de inversiones moderadas en red e infraestructura física. | ⚪ |

---

## 4. Reglas Aplicadas para la Generación de Datos Ficticios

Para preservar el rigor académico, la ética profesional y la seguridad del repositorio público, toda la información generada en la Entrega 01 cumple estrictamente estas cinco reglas:

1. **Generar solo lo no público:** Lo respaldado por normativa, estándares internacionales, guías oficiales o referencias abiertas se cita con códigos reales verificados (`🟢`); únicamente se generan los parámetros internos del caso ficticio (`🟣`).
2. **Coherencia estructural y presupuestaria:** Cada cifra (`18` usuarios internos, `~1.200` minoristas, `~35` mayoristas, `15` activos, `12` estaciones, `6` dispositivos móviles, `2` técnicos de TI y `15` riesgos) guarda consistencia exacta entre todos los documentos y responde a la realidad de una PYME.
3. **Realismo conservador:** No se asumen controles costosos ni arquitecturas empresariales sobredimensionadas (como SOC 24/7 contratado, alta disponibilidad geográfica activo-activo o IAM dedicado) cuando el presupuesto y tamaño de la organización simulada no los justifican.
4. **Exclusión absoluta de información sensible o real:** No se incluyen secretos de acceso, llaves programáticas de integración, identificadores tributarios reales, direcciones de correo personal, nombres de personas reales, direccionamiento IP real, información reservada ni diagramas internos de redes reales.
5. **Trazabilidad mediante columna de origen:** Toda tabla de contexto, inventario, diagrama, controles o matriz de riesgos incorpora la columna de origen (`🟢`, `🟣`, `🟢🟣` o `⚪`) y se vincula con este registro de procedencia.
