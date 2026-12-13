# Entrega 03: Seguridad en Bases de Datos

> **Estado:** Pendiente — sin contenido técnico aún; a la espera de definir la empresa real o ficticia con la que se va a trabajar.
>
> **Referencias:** [README principal](../../README.md) · [Guía de Prácticas #01 (PDF)](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Secciones de la Guía Cubiertas

Esta tercera entrega parcial e incremental abarca la **Fase 5** de la Guía de Prácticas #01 (actividades `5.1` a `5.6`):

### Fase 5: Seguridad en bases de datos (`5.1` – `5.6`)
- **5.1.** Definición de una base de datos relacionada con el escenario organizacional (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2.** Identificación de activos, amenazas y riesgos asociados a la base de datos (información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas).
- **5.3.** Diseño de un esquema básico de control de acceso (usuarios administradores, operativos y de consulta; roles y privilegios; principio de mínimo privilegio y restricción de permisos innecesarios).
- **5.4.** Implementación o descripción de controles básicos en MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin u otra herramienta equivalente (creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría).
- **5.5.** Análisis del riesgo de inyección SQL (SQLi) desde un enfoque preventivo: explicación conceptual de cómo se produce y medidas de mitigación (validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6.** Propuesta de controles avanzados de protección (cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor de base de datos y separación de ambientes de desarrollo y producción).

---

## Organización de Subcarpetas en esta Entrega

| Subcarpeta | Propósito y contenido previsto |
| :--- | :--- |
| [`documento/`](./documento/) | Informe de avance en formato UEA con el modelo de base de datos, análisis de riesgos, esquema de mínimo privilegio, análisis preventivo de SQLi y controles avanzados de hardening. |
| [`presentacion/`](./presentacion/) | Diapositivas de apoyo para exponer los activos de datos, matriz de roles/permisos, prevención de SQLi y estrategia de respaldo/recuperación. |
| [`guion-video/`](./guion-video/) | Guion cronometrado para grabar la explicación técnica y demostración de controles en el motor de base de datos seleccionado. |
| [`evidencias/`](./evidencias/) | Scripts SQL de creación de usuarios/roles/privilegios, ejemplos de consultas preparadas, diagramas ER, pruebas de backup/restore y capturas de ejecución en entorno local/controlado. |
