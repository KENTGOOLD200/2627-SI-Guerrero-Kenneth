# Diagrama General del Entorno Tecnológico Inicial — KENGOOLD Trends (Sección 1.5)

- **Organización:** **KENGOOLD Trends** *(ficticia/académica — matriz simulada en Loja, Ecuador)*
- **Entrega:** Entrega 01 — Fundamentos, entorno organizacional y gestión de riesgos
- **Alcance:** Sección 1.5 de la Guía de Prácticas #01 (`UEA-L-UFPTI-015`) — Entorno documental controlado
- **Archivo editable:** [diagrama_entorno_inicial_kengoold_trends.drawio](./diagrama_entorno_inicial_kengoold_trends.drawio)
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

## Diagrama General del Entorno Tecnológico Inicial (Mermaid) `🟣` / `⚪`

```mermaid
flowchart TB
    AVISO["Aviso: modelo académico, no representa la red real | Leyenda: 🟢 Público verificado · 🟣 Generado · 🟢🟣 Mixto · ⚪ Juicio del analista"]

    subgraph EXT["1. Zona Externa e Internet 🟣"]
        U_MIN["Clientes Minoristas Web\n(~1.200 usuarios simulados) 🟣"]
        U_MAY["Mayoristas y Distribuidores\n(~35 usuarios simulados) 🟣"]
        ISP["Salida a Internet — Enlace Fibra Óptica Comercial\n(SIN firewall perimetral dedicado) 🟣 / ⚪"]
    end

    subgraph NUBE["2. Plataforma Web, Nube y Pagos Externos 🟣"]
        VPS["ACT-06: Servidor Web / VPS en la Nube\n(Alojamiento e-commerce) 🟣"]
        WEB["ACT-02: Plataforma E-Commerce\n(Tienda minorista, portal mayorista y panel admin) 🟣"]
        AUTH["ACT-03: Sistema de Autenticación\n(Credenciales básicas — SIN MFA generalizado) 🟣 / ⚪"]
        BD[("ACT-01: Base de Datos Relacional Operativa\n+ ACT-04 Datos Clientes + ACT-05 Facturación 🟣")]
        PAY["ACT-07: Pasarela de Pagos Externa\n(Tercerizada — sin tarjetas locales) 🟣"]
        CLOUD["ACT-10: Suite Correo Corporativo y Nube\n(Mensajería y archivos compartidos) 🟣"]
    end

    subgraph MATRIZ["3. Oficina Matriz y Almacén — Loja, Ficticia (Red LAN Plana sin VLANs) 🟣"]
        NET_LAN["ACT-11: Router de Borde + Switch Principal\n(LAN plana — SIN VLANs ni ACLs internas) 🟣 / ⚪"]
        SRV_LOC["ACT-08: Servidor Local de Inventarios y Respaldos\n(Copias locales manuales — SIN respaldo 3-2-1 externo) 🟣 / ⚪"]
        DISENOS["ACT-09: Repositorio de Diseños Textiles\n(Patronaje digital y fichas sostenibilidad) 🟣"]
        WIFI["ACT-12: Punto de Acceso Wi-Fi Corporativo\n(Red interna + visitantes SIN aislamiento estricto) 🟣 / ⚪"]

        subgraph AREAS["5 Áreas Internas — 18 Usuarios Simulados 🟣"]
            A1["Dirección y Diseño (3)\nACT-13 Estaciones de trabajo 🟣"]
            A2["Ventas y Atención al Cliente (5)\nACT-13 Estaciones POS/Comercial + ACT-14 Móviles 🟣"]
            A3["Administración e Inventarios (4)\nACT-13 Estaciones contables/stock 🟣"]
            A4["Logística y Almacén (4)\nACT-14 Móviles (6 disp.) + ACT-15 Impresoras/Lectores 🟣"]
            A5["Soporte TI Básico (2)\nACT-13 Estaciones de soporte y administración 🟣"]
        end

        VISIT["Visitantes en Tienda Local\n(Acceso Wi-Fi compartido) 🟣"]
    end

    subgraph CONTROLES["4. Línea Base de Controles Iniciales ⚪"]
        C_EX["CONTROLES EXISTENTES ⚪\n- Pasarela externa (no guarda tarjetas)\n- Antivirus básico en estaciones\n- Usuarios/contraseñas por perfil\n- Copias de respaldo locales manuales"]
        C_NO["CONTROLES QUE NO EXISTEN AÚN ⚪\n- SIN firewall perimetral dedicado\n- SIN segmentación VLAN ni ACLs internas\n- SIN aislamiento estricto en Wi-Fi invitados\n- SIN MFA generalizado ni SSO\n- SIN respaldos automáticos 3-2-1 externos\n- SIN monitoreo centralizado ni correlación de logs"]
    end

    U_MIN -->|HTTPS| ISP
    U_MAY -->|HTTPS| ISP
    ISP --> VPS
    VPS --> WEB
    WEB --> AUTH
    WEB --> BD
    WEB -->|Redirección cobro| PAY
    ISP --> CLOUD
    ISP <-->|Enlace único sin firewall dedicado| NET_LAN

    NET_LAN --- SRV_LOC
    SRV_LOC --- DISENOS
    NET_LAN --- WIFI
    NET_LAN --- A1
    NET_LAN --- A2
    NET_LAN --- A3
    NET_LAN --- A4
    NET_LAN --- A5

    WIFI -.->|Acceso inalámbrico| A2
    WIFI -.->|Acceso inalámbrico| A4
    WIFI -.->|Sin aislamiento estricto| VISIT

    A2 -->|Gestión pedidos| WEB
    A3 -->|Conciliación y stock| SRV_LOC
    A5 -->|Soporte y administración| NET_LAN
    A1 -->|Correo y archivos| CLOUD

    AVISO ~~~ EXT
    MATRIZ ~~~ CONTROLES
```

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

> **Nota final de alcance:** **modelo académico, no representa la red real**. La representación editable equivalente se encuentra en [diagrama_entorno_inicial_kengoold_trends.drawio](./diagrama_entorno_inicial_kengoold_trends.drawio).
