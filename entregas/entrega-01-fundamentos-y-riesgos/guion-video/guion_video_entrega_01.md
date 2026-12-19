# Guion Cronometrado de Exposición — Entrega 01 (KENGOOLD Trends)

- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)
- **Equipo:** Kenneth Rafael Guerrero Rojas · David Leonel Suarez Suarez · Michael José Bagui Muñoz
- **Fecha:** 20 de diciembre de 2026
- **Duración total:** 6:00 minutos *(rango requerido: 5 a 7 minutos · 12 diapositivas)*
- **Referencias:** [README Entrega 01](../README.md) · [Informe UEA (PDF)](../documento/INFORME_AVANCE_01_UEA_KENNETHGUERRERO.pdf) · [Diapositivas (PDF)](../presentacion/Seguridad%20Inform%C3%A1tica%20%E2%80%94%20KENGOOLD%20Trends%20%28Avance%2001%20-%20Kenneth%20Guerrero%29.pdf)

---

## Diapositiva 1 — Portada (0:00 – 0:25)

Hola a todos. Soy estudiante de la Universidad Estatal Amazónica, en séptimo semestre, y voy a exponer el Avance 1 del componente práctico experimental de la materia de Seguridad Informática. Presentamos el esquema integral de seguridad informática aplicado al caso académico KENGOOLD Trends, elaborado por Kenneth Rafael Guerrero Rojas, David Leonel Suarez Suarez y Michael José Bagui Muñoz con fecha 20 de diciembre de 2026.

## Diapositiva 2 — Fundamentación teórica (0:25 – 0:55)

En la introducción y marco conceptual partimos de un enfoque estrictamente documental y controlado. La fundamentación se apoya en la tríada CID para garantizar confidencialidad, integridad y disponibilidad; en un Sistema de Gestión de Seguridad de la Información bajo ISO/IEC 27001:2022 orientado a la mejora continua alineada al negocio; en la valoración continua de riesgos con NIST CSF 2.0; y en el control de accesos con mínimo privilegio y autenticación multifactor.

## Diapositiva 3 — Perfil operativo de KENGOOLD Trends (0:55 – 1:25)

KENGOOLD Trends es una PYME ficticia ubicada en Loja, dedicada al comercio electrónico de moda sostenible con empaques biodegradables. Opera con 18 usuarios internos distribuidos en cinco áreas, dos técnicos de soporte TI básico, 12 estaciones de trabajo y seis dispositivos móviles, además de una base simulada de cerca de 1.200 clientes minoristas y 35 mayoristas.

## Diapositiva 4 — Etiquetas de procedencia de datos (1:25 – 1:55)

Para mantener trazabilidad metodológica, separamos el origen de la información de los niveles de criticidad y riesgo. Usamos verde para datos públicos verificados como normas ISO, NIST, CIS, LOPDP y la guía de la UEA; morado para datos generados del caso en Loja; verde-morado para estándares públicos aplicados a un activo simulado; y blanco para el juicio del analista en criticidad CID, controles, probabilidad, impacto y nivel de riesgo.

## Diapositiva 5 — Concentración de activos críticos (1:55 – 2:25)

En el inventario y clasificación CID, el 46,7 % de los activos —siete de 15— alcanza criticidad crítica con puntajes entre 8 y 9. Este núcleo comprende ACT-01 base de datos, ACT-02 e-commerce, ACT-03 autenticación, ACT-04 clientes, ACT-05 contabilidad, ACT-06 servidor VPS y ACT-07 pasarela de pagos.

## Diapositiva 6 — Distribución CID de los 15 activos (2:25 – 2:55)

Al distribuir los 15 activos en nueve categorías, siete corresponden a criticidad crítica (46,7 %), seis a nivel alto entre 6 y 7 (40,0 %), uno a nivel medio entre 4 y 5 (6,7 %) y uno a nivel bajo con puntaje 3 (6,7 %). Esto confirma que la mayor exposición se concentra en el eje digital y en la infraestructura intermedia.

## Diapositiva 7 — Línea base tecnológica y brechas (2:55 – 3:30)

En el entorno inicial, representado como modelo académico sin direcciones IP reales ni contraseñas, contamos con controles base como pasarela externa tercerizada, cuentas por perfil operativo, antivirus básico en estaciones y copias locales manuales. Sin embargo, persisten brechas críticas: ausencia de firewall dedicado, red LAN plana sin VLAN ni ACL, Wi-Fi de invitados sin aislamiento estricto, falta de MFA generalizado y ausencia de respaldo 3-2-1 ni monitoreo centralizado.

## Diapositiva 8 — Controles prioritarios para la PYME (3:30 – 4:10)

Considerando la capacidad de dos técnicos de soporte, seleccionamos cinco controles proporcionales: MFA con gestor de claves bajo ISO 27002 5.17 y 8.5 y CIS IG1; respaldos 3-2-1 cifrados con prueba mensual; segmentación con VLANs y Wi-Fi aislado; endurecimiento del VPS con consultas SQL parametrizadas; y bitácoras con capacitación antiphishing.

## Diapositiva 9 — Panorama de riesgos 5×5 (4:10 – 4:40)

La matriz 5×5 evalúa 15 riesgos mediante NR igual a probabilidad por impacto. El panorama reúne tres riesgos críticos entre 16 y 25 (20,0 %), seis altos entre 10 y 15 (40,0 %), cinco moderados entre 5 y 9 (33,3 %) y uno bajo entre 1 y 4 (6,7 %).

## Diapositiva 10 — Riesgo prioritario R-01 (4:40 – 5:15)

El riesgo prioritario número uno es R-01, con nivel 20 y clasificación crítica por probabilidad 4 e impacto 5, asociado a ransomware y pérdida local sobre ACT-08 y ACT-05. Su brecha principal es mantener copias locales sin respaldo 3-2-1 externo, por lo que se mitiga con respaldo 3-2-1 cifrado, prueba mensual de restauración y antimalware en un plazo de 0 a 30 días.

## Diapositiva 11 — Hoja de ruta escalonada (5:15 – 5:45)

El plan de tratamiento se organiza en tres horizontes: de 0 a 30 días para contención inmediata de R-01, R-02, R-03, R-04 y R-07; de 1 a 3 meses para endurecimiento y red con R-05, R-06, R-08, R-09, R-10, R-11, R-12 y R-14; y de 3 a 6 meses para madurez y monitoreo con R-13, R-15, piloto Wazuh y simulacros.

## Diapositiva 12 — Conclusiones y cierre (5:45 – 6:00)

En conclusión, el avance integra controles proporcionales basados en ISO/IEC 27001 y 27002:2022, NIST CSF 2.0 y CIS Controls v8.1 IG1, manteniendo trazabilidad completa en nuestro repositorio de GitHub y la carpeta de exposición en OneDrive. Muchas gracias.
