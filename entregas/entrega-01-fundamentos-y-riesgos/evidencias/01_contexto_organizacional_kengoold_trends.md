# Contexto Organizacional — KENGOOLD Trends (Sección 1.2)

- **Entrega:** Entrega 01 — Fundamentos, entorno organizacional y gestión de riesgos
- **Alcance:** Sección 1.2 de la Guía de Prácticas #01 (`UEA-L-UFPTI-015`) — Entorno documental controlado *(sin escaneos ni pruebas sobre sistemas)*
- **Referencias:** [README de la Entrega 01](../README.md) · [Inventario CID](./02_inventario_y_clasificacion_activos_cid.md) · [Diagrama inicial](./03_diagrama_general_entorno_inicial.md) · [Controles y matriz de riesgos](./04_tablas_controles_y_matriz_riesgos.md) · [Registro de procedencia](./05_registro_procedencia_datos.md)

> **Nota académica:** **KENGOOLD Trends** es una organización **ficticia** diseñada con fines estrictamente académicos. No representa ninguna empresa real, infraestructura productiva ni ubicación física auténtica.

---

## Convención de Etiquetas de Origen de Datos

| Etiqueta | Significado | Aplicación en este documento |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Referencias geográficas generales, normativa vigente y requisitos de la guía oficial UEA |
| 🟣 | **Generado** | Datos ficticios pero verosímiles creados para modelar el caso de estudio |
| 🟢🟣 | **Mixto** | Existencia/concepto con respaldo público combinado con parámetros operativos generados |
| ⚪ | **Juicio del analista** | Criterios de seguridad, valoración de criticidad y necesidades de protección |

---

## Ficha Resumen del Contexto General (1.2)

| Aspecto (Guía 1.2) | Descripción resumida | Origen |
| :--- | :--- | :---: |
| **Nombre ficticio de la organización** | **KENGOOLD Trends** (caso de estudio académico; matriz ficticia en Loja, Ecuador) | 🟣 / 🟢 |
| **Actividad principal** | Diseño y comercialización minorista y mayorista de prendas de vestir (camisetas, pantalones y vestidos) con enfoque sostenible y empaques biodegradables, mediante tienda web y operación local | 🟣 |
| **Número aproximado de usuarios** | **18 usuarios internos simulados** y usuarios externos simulados en plataforma web (**~1.200 clientes minoristas registrados** y **~35 clientes mayoristas/distribuidores**) | 🟣 |
| **Áreas o departamentos** | Dirección y Diseño (3), Ventas y Atención al Cliente (5), Administración e Inventarios (4), Logística y Almacén (4) y Soporte TI Básico (2) | 🟣 |
| **Servicios tecnológicos utilizados** | Correo corporativo y ofimática en la nube, alojamiento web/VPS para e-commerce, pasarela de pagos externa tercerizada, enlace de Internet de fibra óptica comercial, mensajería de atención al cliente y respaldos básicos locales | 🟣 |
| **Sistemas de información principales** | Plataforma de comercio electrónico (tienda minorista, portal mayorista y panel administrativo), sistema interno de administración/inventarios/facturación, base de datos relacional operativa, repositorio de diseños textiles y sistema de autenticación de usuarios | 🟣 |
| **Conectividad interna y externa** | Red LAN Ethernet en topología plana inicial (sin VLANs activas), red Wi-Fi corporativa y red de visitantes sin aislamiento completo, y salida única a Internet sin firewall perimetral dedicado *(modelo académico)* | 🟣 |
| **Necesidades de protección de la información** | Resguardo de datos personales y pedidos (confidencialidad y cumplimiento LOPDP), exactitud de precios/stock/facturas (integridad), continuidad de ventas y despachos (disponibilidad) y trazabilidad de accesos | ⚪ / 🟢 |

---

## Desarrollo Detallado de la Sección 1.2

### 1. Nombre ficticio y ubicación del caso de estudio `🟣`
- **Organización:** **KENGOOLD Trends** (organización ficticia/académica inspirada en una PYME textil y de comercio electrónico). `🟣`
- **Ubicación de matriz simulada:** Ciudad de **Loja, Ecuador** `🟢` (tomada únicamente como referencia geográfica general para situar el caso en territorio ecuatoriano, evitando cualquier dirección física o ubicación real en el repositorio). `🟣`

### 2. Actividad principal `🟣`
**KENGOOLD Trends** se dedica al **diseño y comercialización minorista y mayorista de prendas de vestir** —principalmente camisetas, pantalones y vestidos— bajo un enfoque de producción sostenible y uso de empaques biodegradables. Opera de forma híbrida mediante:
- **Canal digital (e-commerce):** venta directa al consumidor final (B2C) y atención a pedidos por volumen de distribuidores/mayoristas (B2B). `🟣`
- **Operación local:** recepción de materia prima, control de calidad, etiquetado, empaque biodegradable, despacho de pedidos y atención presencial básica en punto de venta. `🟣`

### 3. Número aproximado de usuarios `🟣`
- **Usuarios internos simulados:** **18 colaboradores**, con distintos niveles de acceso a los sistemas internos, correo y plataforma web. `🟣`
- **Usuarios externos simulados:** aproximadamente **1.200 clientes minoristas registrados** y **35 clientes mayoristas/distribuidores** con cuentas activas en la plataforma de comercio electrónico para consulta de catálogos, precios diferenciados, pedidos y seguimiento de envíos. `🟣`

### 4. Áreas o departamentos `🟣`

| Área / Departamento | Roles principales simulados | N.° de usuarios | Nivel de acceso tecnológico esperado | Origen |
| :--- | :--- | :---: | :--- | :---: |
| **Dirección y Diseño** | Gerencia general y diseñadores textiles | 3 | Acceso a repositorio de diseños, reportes gerenciales y correo | 🟣 |
| **Ventas y Atención al Cliente** | Asesores comerciales (minorista/mayorista) y soporte posventa | 5 | Panel de pedidos web, mensajería y punto de venta local | 🟣 |
| **Administración e Inventarios** | Contabilidad, facturación y control de existencias | 4 | Sistema interno de inventarios/facturación y reportes | 🟣 |
| **Logística y Almacén** | Despacho, empaque biodegradable y control de bodega | 4 | Módulo de órdenes de envío, tabletas de bodega e impresoras de etiquetas | 🟣 |
| **Soporte TI Básico** | Técnicos encargados de mantenimiento operativo | 2 | Administración de equipos, red local, copias de seguridad y cuentas | 🟣 |
| **Total interno** | — | **18** | — | 🟣 |

### 5. Servicios tecnológicos utilizados `🟣`
Acorde con una organización comercial de escala pequeña y presupuesto conservador, **KENGOOLD Trends** utiliza:
- **Correo electrónico corporativo y ofimática en la nube:** comunicación interna, cotizaciones mayoristas y carpetas compartidas. `🟣`
- **Alojamiento web (VPS administrado de forma básica):** hospedaje de la tienda en línea y portal mayorista. `🟣`
- **Pasarela de pagos externa tercerizada:** procesamiento de pagos con tarjeta o transferencia fuera del servidor propio *(la organización no almacena números de tarjetas ni datos bancarios sensibles localmente)*. `🟣`
- **Enlace de conectividad de fibra óptica comercial:** provisión de acceso a Internet para las 5 áreas. `🟣`
- **Mensajería de atención al cliente:** canal digital de consultas, confirmaciones de despacho y soporte posventa. `🟣`
- **Respaldos básicos locales:** copias manuales periódicas en almacenamiento local del servidor de inventarios, aún sin estrategia formal 3-2-1 ni copias fuera de sitio automatizadas. `🟣`

### 6. Sistemas de información principales `🟣`
1. **Plataforma de comercio electrónico (Web):** integra catálogo de prendas sostenibles, carrito minorista, módulo de precios mayoristas y panel administrativo de pedidos. `🟣`
2. **Sistema interno de administración, facturación e inventarios:** gestiona stock de tallas/colores, órdenes de compra, comprobantes electrónicos y conciliación contable. `🟣`
3. **Base de datos relacional operativa:** almacena registros de clientes, cuentas de acceso, pedidos, inventario y transacciones comerciales. `🟣`
4. **Repositorio de diseños y fichas técnicas de sostenibilidad:** archivos de patronaje digital, fichas de materiales reciclados/orgánicos y especificaciones de empaques biodegradables. `🟣`
5. **Sistema de autenticación y control de accesos:** gestión básica de usuarios y credenciales para la plataforma web y el sistema administrativo interno *(estado inicial sin autenticación multifactor generalizada ni inicio de sesión único)*. `🟣`

### 7. Conectividad interna y externa `🟣`
> **Advertencia académica:** La descripción siguiente corresponde a un **modelo académico** diseñado para identificar brechas iniciales; **no representa una red real ni incluye direccionamiento IP real**.

- **Conectividad interna (LAN):** red Ethernet cableada en un esquema **plano inicial** que interconecta router de borde, un switch principal, el servidor local de inventarios, 12 estaciones de trabajo y periféricos de oficina/almacén, sin segmentación mediante VLAN ni listas de control de acceso (ACL) internas. `🟣`
- **Conectividad inalámbrica (Wi-Fi):** punto de acceso corporativo que da cobertura a dispositivos móviles de bodega/ventas y ofrece acceso Wi-Fi compartido para visitantes sin aislamiento estricto frente a la red interna. `🟣`
- **Conectividad externa (WAN / Nube):** salida única a Internet mediante enlace comercial de fibra óptica hacia el proveedor VPS de la tienda web, el correo en la nube y la pasarela de pagos, sin un firewall perimetral dedicado ni inspección centralizada de tráfico en la situación inicial. `🟣`

### 8. Necesidades de protección de la información `⚪` / `🟢`
Considerando el modelo operativo de **KENGOOLD Trends** `🟣`, el análisis de seguridad identifica cuatro necesidades prioritarias `⚪` respaldadas por normativa ecuatoriana vigente `🟢`:

1. **Confidencialidad `⚪` / `🟢`:**
   - Proteger los datos personales de ~1.200 clientes minoristas y ~35 mayoristas (nombres de usuario en plataforma, teléfonos, direcciones de entrega e historial de compras) conforme a los principios de la **Ley Orgánica de Protección de Datos Personales (LOPDP)** de Ecuador (`🟢`).
   - Resguardar credenciales de acceso administrativo, registros contables y diseños textiles exclusivos frente a accesos no autorizados o filtraciones (`⚪`).
2. **Integridad `⚪`:**
   - Garantizar que precios de catálogo, tarifas mayoristas, niveles de inventario, pedidos y registros de facturación no sufran alteraciones accidentales o maliciosas (errores humanos, manipulación de parámetros web o inyección SQL) (`⚪`).
3. **Disponibilidad `⚪`:**
   - Mantener operativos la tienda web, el sistema de inventarios y el enlace de conectividad para evitar pérdidas de ventas, retrasos en despachos y parálisis operativa ante fallos eléctricos, caídas del servidor o ransomware (`⚪`).
4. **Trazabilidad y control de accesos `⚪`:**
   - Establecer registros de eventos (auditoría de accesos e inicios de sesión), separación de roles bajo el principio de mínimo privilegio y políticas básicas de contraseñas que permitan responder ante incidentes sin frenar la operación diaria (`⚪`).
