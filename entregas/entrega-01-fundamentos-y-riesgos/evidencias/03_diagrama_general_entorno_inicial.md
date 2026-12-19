# Diagrama General del Entorno Tecnológico Inicial — KENGOOLD Trends (Sección 1.5)

- **Organización:** **KENGOOLD Trends** *(ficticia/académica — matriz simulada en Loja, Ecuador)*
- **Entrega:** Entrega 01 — Fundamentos, entorno organizacional y gestión de riesgos
- **Alcance:** Sección 1.5 de la Guía de Prácticas #01 (`UEA-L-UFPTI-015`) — Entorno documental controlado
- **Referencias:** [Contexto organizacional](./01_contexto_organizacional_kengoold_trends.md) · [Inventario CID](./02_inventario_y_clasificacion_activos_cid.md) · [Registro de procedencia](./05_registro_procedencia_datos.md) · [README Entrega 01](../README.md)

> **Advertencia obligatoria:** **modelo académico, no representa la red real**. Este diagrama ilustra un escenario ficticio de línea base sin direcciones IP reales, contraseñas ni datos sensibles, con el propósito exclusivo de identificar activos y brechas iniciales de seguridad.

---

## Leyenda de Procedencia de Datos

| Etiqueta | Significado | Uso en el diagrama y tablas |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Referencias externas abiertas o marco conceptual público |
| 🟣 | **Generado** | Topología, nodos, usuarios y activos ficticios de KENGOOLD Trends |
| 🟢🟣 | **Mixto** | Componente basado en estándares públicos con parámetros generados |
| ⚪ | **Juicio del analista** | Clasificación de controles existentes, controles ausentes y brechas iniciales |

---

## Diagrama General del Entorno Tecnológico Inicial `🟣` / `⚪`

![Diagrama General del Entorno Tecnológico Inicial — KENGOOLD Trends](../../../assets/diagrama_entorno_inicial_kengoold_trends.jpg)

---

## Correspondencia entre Componentes del Diagrama y los 15 Activos (Sección 1.3) `🟣`

| Elemento en el diagrama | ID de Activo | Descripción resumida | Criticidad (`⚪`) | Origen |
| :--- | :---: | :--- | :---: | :---: |
| Base de datos relacional | `ACT-01` | Base de datos operativa (clientes, pedidos, tarifas y stock) | 🔴 Crítico | 🟣 |
| Plataforma E-Commerce | `ACT-02` | Tienda minorista, portal mayorista y panel administrativo | 🔴 Crítico | 🟣 |
| Sistema de Autenticación | `ACT-03` | Gestión de identidades y credenciales internas/externas | 🔴 Crítico | 🟣 |
| Datos almacenados en BD | `ACT-04` | Datos personales y comerciales de ~1.200 minoristas y ~35 mayoristas | 🔴 Crítico | 🟣 |
| Datos financieros en BD/local | `ACT-05` | Registros contables, facturación electrónica y presupuestos | 🔴 Crítico | 🟣 |
| Servidor Web / VPS | `ACT-06` | Instancia VPS en la nube que aloja la plataforma web | 🔴 Crítico | 🟣 |
| Pasarela de Pagos Externa | `ACT-07` | Servicio tercerizado de validación de cobros | 🔴 Crítico | 🟣 |
| Servidor Local | `ACT-08` | Servidor interno de inventarios y copias de respaldo locales | 🟠 Alto | 🟣 |
| Repositorio de Diseños | `ACT-09` | Patronaje digital y fichas técnicas de sostenibilidad | 🟠 Alto | 🟣 |
| Suite Correo y Nube | `ACT-10` | Correo corporativo y almacenamiento colaborativo en la nube | 🟠 Alto | 🟣 |
| Router de Borde y Switch | `ACT-11` | Red LAN Ethernet interna plana (sin VLANs activas) | 🟠 Alto | 🟣 |
| Punto de Acceso Wi-Fi | `ACT-12` | Red inalámbrica corporativa y acceso compartido a visitantes | 🟠 Alto | 🟣 |
| Estaciones de Trabajo | `ACT-13` | 12 equipos de oficina, diseño, ventas, administración y TI | 🟠 Alto | 🟣 |
| Dispositivos Móviles | `ACT-14` | 6 teléfonos/tabletas de logística, almacén y ventas | 🟡 Medio | 🟣 |
| Periféricos de Almacén | `ACT-15` | Impresoras de etiquetas biodegradables y lectores de barras | 🟢 Bajo | 🟣 |

---

## Resumen de Controles Existentes vs. Controles Ausentes (`⚪`)

| Estado | Controles identificados en la línea base | Impacto en la exposición inicial | Origen |
| :--- | :--- | :--- | :---: |
| **Existentes** | Tercerización de pagos en pasarela externa (`ACT-07`); cuentas por usuario (`ACT-03`); antivirus básico en estaciones (`ACT-13`); copias locales manuales (`ACT-08`). | Reduce el alcance directo sobre tarjetas bancarias y ofrece protección básica contra malware conocido, pero es insuficiente frente a ataques dirigidos o fallos graves. | ⚪ |
| **No existen aún** | Firewall perimetral dedicado; segmentación VLAN y ACLs en LAN (`ACT-11`); aislamiento de Wi-Fi para invitados (`ACT-12`); MFA generalizado (`ACT-03`); respaldo automático 3-2-1 fuera de sitio (`ACT-08`); monitoreo centralizado y gestión formal de logs. | Incrementa la superficie de ataque en el perímetro web/ISP, permite movimiento lateral en una red LAN plana y eleva el riesgo de pérdida de información ante ransomware o intrusiones. | ⚪ |

---

> **Nota final de alcance:** **modelo académico, no representa la red real**.
