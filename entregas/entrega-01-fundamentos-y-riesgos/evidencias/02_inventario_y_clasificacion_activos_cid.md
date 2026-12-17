# Inventario y Clasificación CID de Activos de Información (Secciones 1.3 y 1.4)

- **Organización:** **KENGOOLD Trends** *(ficticia/académica)*
- **Entrega:** Entrega 01 — Fundamentos, entorno organizacional y gestión de riesgos
- **Alcance:** Secciones 1.3 y 1.4 de la Guía de Prácticas #01 (`UEA-L-UFPTI-015`) — Entorno documental controlado
- **Referencias:** [Contexto organizacional](./01_contexto_organizacional_kengoold_trends.md) · [Diagrama inicial](./03_diagrama_general_entorno_inicial.md) · [Controles y matriz de riesgos](./04_tablas_controles_y_matriz_riesgos.md) · [Registro de procedencia](./05_registro_procedencia_datos.md) · [README Entrega 01](../README.md)

---

## Convención de Etiquetas y Escala de Valoración CID

### Etiquetas de origen del dato
- 🟢 **Público verificado:** observado en una fuente abierta verificable.
- 🟣 **Generado:** ficticio pero verosímil, creado para el caso académico.
- 🟢🟣 **Mixto:** existencia pública combinada con configuración generada.
- ⚪ **Juicio del analista:** valoración CID (`C`, `I`, `D`), nivel de criticidad y justificación técnica.

> **Nota metodológica:** Los **15 activos** inventariados representan componentes del entorno simulado de **KENGOOLD Trends** (`🟣`), mientras que la **valoración C/I/D, la criticidad y la justificación** reflejan el criterio técnico del equipo analista (`⚪`).

### Criterios de clasificación CID (escala 1–3 por dimensión)

| Dimensión | Nivel 1 (Bajo) | Nivel 2 (Medio) | Nivel 3 (Alto) |
| :--- | :--- | :--- | :--- |
| **Confidencialidad (C)** | Información pública o de baja sensibilidad | Información operativa interna con exposición controlada | Información crítica: datos personales, credenciales, finanzas o propiedad intelectual |
| **Integridad (I)** | Alteración tolerable o fácilmente corregible | Alteración causa reprocesos internos moderados | Alteración afecta directamente ventas, facturación, inventario o autenticidad |
| **Disponibilidad (D)** | Interrupción tolerable por más de 24 horas | Interrupción afecta parcialmente a un área operativa | Interrupción detiene la operación comercial o los despachos de forma inmediata |

- **Fórmula:** $\text{Total} = C + I + D$ (rango de `3` a `9`)
- **Escala de criticidad:** 🔴 **Crítico** (`8–9`) · 🟠 **Alto** (`6–7`) · 🟡 **Medio** (`4–5`) · 🟢 **Bajo** (`3`)

---

## Tabla Maestra: Inventario y Clasificación CID (15 Activos / 9 Categorías)

| ID | Categoría (Guía 1.3) | Activo | Propietario | C | I | D | Total | Criticidad | Justificación | Origen del dato |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :-: |
| **ACT-01** | Bases de datos | Base de datos relacional operativa (clientes, pedidos, tarifas e inventarios) | Administración e Inventarios | 3 | 3 | 3 | **9** | 🔴 Crítico | Concentra datos personales, transacciones y stock; su caída o alteración detiene toda la operación | 🟣 *(CID: ⚪)* |
| **ACT-02** | Aplicaciones web | Plataforma de comercio electrónico (tienda minorista, portal mayorista y panel administrativo) | Ventas y Atención al Cliente | 3 | 3 | 3 | **9** | 🔴 Crítico | Principal canal de ingresos e interacción externa expuesto directamente a Internet | 🟣 *(CID: ⚪)* |
| **ACT-03** | Sistemas de autenticación | Sistema de autenticación y gestión de credenciales (cuentas internas, clientes y panel admin) | Soporte TI Básico | 3 | 3 | 3 | **9** | 🔴 Crítico | Controla la identidad y los privilegios; su compromiso habilita accesos no autorizados transversales | 🟣 *(CID: ⚪)* |
| **ACT-04** | Información sensible | Datos personales y comerciales de clientes (~1.200 minoristas y ~35 mayoristas) | Ventas y Atención al Cliente | 3 | 3 | 2 | **8** | 🔴 Crítico | Sujeto a deberes de protección bajo principios LOPDP; su filtración genera impacto legal y reputacional | 🟣 *(CID: ⚪)* |
| **ACT-05** | Información sensible | Registros contables, facturación electrónica y presupuestos financieros | Administración e Inventarios | 3 | 3 | 2 | **8** | 🔴 Crítico | Contiene información tributaria y financiera sensible que exige exactitud e inviolabilidad | 🟣 *(CID: ⚪)* |
| **ACT-06** | Servidores | Servidor web / instancia VPS en la nube que aloja la tienda en línea | Soporte TI Básico | 2 | 3 | 3 | **8** | 🔴 Crítico | Sostiene la disponibilidad continua del e-commerce y su integridad evita alteraciones de sitio o catálogo | 🟣 *(CID: ⚪)* |
| **ACT-07** | Servicios en la nube | Integración con pasarela de pagos externa tercerizada | Administración e Inventarios | 3 | 3 | 2 | **8** | 🔴 Crítico | Aunque no guarda tarjetas localmente, valida cobros y confirmaciones críticas de compra | 🟣 *(CID: ⚪)* |
| **ACT-08** | Servidores | Servidor local de gestión interna de inventarios y almacenamiento de respaldos locales | Soporte TI Básico | 2 | 3 | 2 | **7** | 🟠 Alto | Centraliza el control interno de existencias y copias de seguridad locales de la operación diaria | 🟣 *(CID: ⚪)* |
| **ACT-09** | Información sensible | Repositorio de diseños textiles, patronaje digital y fichas técnicas de sostenibilidad | Dirección y Diseño | 3 | 2 | 2 | **7** | 🟠 Alto | Representa propiedad intelectual y ventaja competitiva clave de la marca sostenible | 🟣 *(CID: ⚪)* |
| **ACT-10** | Servicios en la nube | Suite de correo corporativo y almacenamiento colaborativo en la nube | Dirección y Diseño | 3 | 2 | 2 | **7** | 🟠 Alto | Canal principal de cotizaciones mayoristas, archivos compartidos y vector frecuente de phishing | 🟣 *(CID: ⚪)* |
| **ACT-11** | Redes LAN e inalámbricas | Infraestructura de red LAN interna (router de borde, switch principal y cableado estructurado) | Soporte TI Básico | 2 | 2 | 3 | **7** | 🟠 Alto | Interconecta todas las áreas y el servidor local; sin segmentación facilita la propagación interna | 🟣 *(CID: ⚪)* |
| **ACT-12** | Redes LAN e inalámbricas | Red inalámbrica Wi-Fi corporativa y punto de acceso local (corporativo/visitantes) | Soporte TI Básico | 2 | 2 | 2 | **6** | 🟠 Alto | Expone el perímetro físico cercano; sin aislamiento de invitados compromete equipos internos | 🟣 *(CID: ⚪)* |
| **ACT-13** | Equipos informáticos | Estaciones de trabajo de administración, diseño y punto de venta (12 equipos) | Soporte TI Básico | 2 | 2 | 2 | **6** | 🟠 Alto | Puntos finales utilizados diariamente por los colaboradores; puerta de entrada común para malware | 🟣 *(CID: ⚪)* |
| **ACT-14** | Dispositivos móviles | Teléfonos y tabletas corporativas para logística, almacén y ventas (6 dispositivos) | Logística y Almacén | 2 | 2 | 1 | **5** | 🟡 Medio | Consultan órdenes de despacho y mensajería comercial; riesgo moderado ante extravío o hurto | 🟣 *(CID: ⚪)* |
| **ACT-15** | Equipos informáticos | Periféricos operativos de almacén y oficina (impresoras de etiquetas biodegradables y lectores de barras) | Logística y Almacén | 1 | 1 | 1 | **3** | 🟢 Bajo | No almacenan información sensible de forma persistente y son reemplazables sin impacto crítico | 🟣 *(CID: ⚪)* |

---

## Cobertura de Categorías (Sección 1.3) y Distribución de Criticidad

### Verificación de cobertura de las 9 categorías obligatorias

| N.° | Categoría de la Guía (1.3) | Activos asignados | Estado |
| :-: | :--- | :--- | :---: |
| 1 | Equipos informáticos | `ACT-13`, `ACT-15` | Cubierta |
| 2 | Servidores | `ACT-06`, `ACT-08` | Cubierta |
| 3 | Bases de datos | `ACT-01` | Cubierta |
| 4 | Aplicaciones web | `ACT-02` | Cubierta |
| 5 | Sistemas de autenticación | `ACT-03` | Cubierta |
| 6 | Información sensible | `ACT-04`, `ACT-05`, `ACT-09` | Cubierta |
| 7 | Redes LAN e inalámbricas | `ACT-11`, `ACT-12` | Cubierta |
| 8 | Dispositivos móviles | `ACT-14` | Cubierta |
| 9 | Servicios en la nube | `ACT-07`, `ACT-10` | Cubierta |

### Distribución por nivel de criticidad `⚪`

| Nivel de criticidad | Rango de puntaje | Cantidad de activos | Porcentaje | Activos incluidos |
| :--- | :---: | :---: | :---: | :--- |
| 🔴 **Crítico** | 8 – 9 | **7** | 46,7 % | `ACT-01`, `ACT-02`, `ACT-03`, `ACT-04`, `ACT-05`, `ACT-06`, `ACT-07` |
| 🟠 **Alto** | 6 – 7 | **6** | 40,0 % | `ACT-08`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13` |
| 🟡 **Medio** | 4 – 5 | **1** | 6,7 % | `ACT-14` |
| 🟢 **Bajo** | 3 | **1** | 6,7 % | `ACT-15` |
| **Total** | — | **15** | **100 %** | `ACT-01` a `ACT-15` |

---

## Lectura Analítica Preliminar `⚪`

1. **Concentración del riesgo en el núcleo digital:** El **46,7 %** de los activos (`7` de `15`) alcanza criticidad **Crítica** (`ACT-01` a `ACT-07`), concentrándose en el eje **web–autenticación–base de datos–datos de clientes/facturación** y la pasarela de pagos. Cualquier falla en este núcleo impacta simultáneamente la continuidad del negocio y el cumplimiento legal de protección de datos.
2. **Exposición de la capa intermedia y de red:** El **40,0 %** (`6` activos de criticidad **Alta**) corresponde al servidor local de inventarios (`ACT-08`), la propiedad intelectual de diseños (`ACT-09`), el correo en la nube (`ACT-10`) y los componentes de red y endpoints (`ACT-11`, `ACT-12`, `ACT-13`). Aunque su exposición individual sea menor que la de la tienda web, la ausencia inicial de segmentación VLAN y de copias de respaldo externas amplifica el riesgo de propagación lateral.
3. **Prioridad para las siguientes actividades:** El diagrama del entorno tecnológico (Sección 1.5) y la matriz de riesgos (Sección 3.3) deberán dar cobertura explícita a los **7 activos críticos** y a los **6 activos altos** como prioridad de diseño y tratamiento.
