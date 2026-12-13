# Entrega 02: Seguridad para Sistemas Web

> **Estado:** Pendiente — sin contenido técnico aún; a la espera de definir la empresa real o ficticia con la que se va a trabajar.
>
> **Referencias:** [README principal](../../README.md) · [Guía de Prácticas #01 (PDF)](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Secciones de la Guía Cubiertas

Esta segunda entrega parcial e incremental abarca la **Fase 4** de la Guía de Prácticas #01 (actividades `4.1` a `4.7`):

### Fase 4: Seguridad para sistemas web (`4.1` – `4.7`)
- **4.1.** Definición de un escenario de aplicación web vinculado con la organización seleccionada (portal institucional, sistema de matrículas, tienda en línea, sistema de citas, intranet, panel administrativo, API de servicios o sistema de consulta).
- **4.2.** Descripción de la arquitectura web propuesta (cliente, servidor web, servidor de aplicaciones, base de datos, autenticación de usuarios, control de sesiones, API si aplica, conexión segura HTTPS y roles de usuarios).
- **4.3.** Identificación de la superficie de ataque de la aplicación web (formularios de login y registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos).
- **4.4.** Análisis de vulnerabilidades críticas en aplicaciones web tomando como referencia buenas prácticas de OWASP (inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting, componentes vulnerables y fallas de registro y monitoreo).
- **4.5.** Uso (si está disponible) de un entorno de práctica controlado (OWASP Juice Shop, DVWA, WebGoat u otro laboratorio académico equivalente) estrictamente con fines educativos y en entornos propios o autorizados.
- **4.6.** Aplicación de una revisión básica de seguridad con OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales, documentando hallazgos con capturas de pantalla *(sin acciones sobre sistemas reales no autorizados)*.
- **4.7.** Propuesta de controles de desarrollo seguro (validación de entradas, consultas preparadas, control de autenticación, gestión segura de sesiones, control de roles y permisos, protección de cookies, HTTPS, manejo seguro de errores, registro/monitoreo y protección de API).

> **Recordatorio ético-legal:** Todas las pruebas y revisiones de esta etapa se ejecutarán exclusivamente sobre entornos propios, locales, simulados o laboratorios académicos autorizados.

---

## Organización de Subcarpetas en esta Entrega

| Subcarpeta | Propósito y contenido previsto |
| :--- | :--- |
| [`documento/`](./documento/) | Informe de avance en formato UEA detallando la arquitectura web, superficie de ataque, análisis OWASP, metodología de revisión en entorno controlado y controles de desarrollo seguro. |
| [`presentacion/`](./presentacion/) | Diapositivas de apoyo para exponer la arquitectura propuesta, los vectores de ataque identificados, los hallazgos de revisión y las medidas de mitigación. |
| [`guion-video/`](./guion-video/) | Guion cronometrado para grabar la demostración y explicación del análisis de seguridad web y pruebas controladas. |
| [`evidencias/`](./evidencias/) | Diagrama de arquitectura web, listas de verificación, reportes/exportaciones de OWASP ZAP o Burp Suite Community y capturas de pantalla del laboratorio controlado. |
