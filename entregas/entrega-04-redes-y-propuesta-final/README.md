# Entrega 04: Redes LAN/Inalámbricas y Propuesta Integral Final

> **Estado:** Pendiente — sin contenido técnico aún; a la espera de definir la empresa real o ficticia con la que se va a trabajar.
>
> **Referencias:** [README principal](../../README.md) · [Guía de Prácticas #01 (PDF)](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Secciones de la Guía Cubiertas

Esta cuarta y última entrega consolida el bloque de redes y cierra el proyecto integrando todas las etapas previas. Abarca las **Fases 6, 7, 8 y 9** de la Guía de Prácticas #01 (actividades `6.1` a `9.3`):

### Fase 6: Seguridad en redes LAN e inalámbricas (`6.1` – `6.6`)
- **6.1.** Diseño o simulación de una red LAN básica relacionada con el escenario organizacional (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io u otra herramienta equivalente).
- **6.2.** Inclusión en la topología de router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall o reglas de filtrado y conexión a internet simulada.
- **6.3.** Identificación de amenazas y problemáticas de seguridad en redes LAN (acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos sin actualización, configuraciones por defecto y propagación de malware).
- **6.4.** Propuesta o aplicación de controles de seguridad LAN (segmentación VLAN, ACLs, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y hardening).
- **6.5.** Diseño o análisis de una red inalámbrica segura (SSID, autenticación, cifrado WPA2/WPA3, contraseña robusta, separación de red de invitados, ubicación de APs, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras).
- **6.6.** Comparativa entre configuraciones inalámbricas inseguras y seguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado y falta de segmentación).

### Fase 7: Análisis de tráfico, monitoreo y evidencias técnicas (`7.1` – `7.5`)
- **7.1.** Uso de Wireshark, herramientas internas del simulador, registros de sistema o equivalentes en un entorno propio, simulado o autorizado.
- **7.2.** Captura o análisis de tráfico básico (ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación si aplica y tráfico de pruebas internas del simulador).
- **7.3.** Interpretación básica de resultados (dirección origen/destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad).
- **7.4.** Complemento con monitoreo o revisión de logs (Wazuh, registros de SO, eventos del servidor web, logs de BD o equivalentes, cuando sea posible).
- **7.5.** Presentación de capturas de pantalla claras y explicación técnica de evidencias.

### Fase 8: Propuesta integral de seguridad informática (`8.1` – `8.4`)
- **8.1.** Integración de los resultados obtenidos en todas las fases previas (Entregas 01 a 04).
- **8.2.** Desarrollo de los 13 componentes obligatorios: descripción del escenario, inventario de activos, matriz de riesgos, controles físicos, controles lógicos, controles web, controles de BD, controles LAN, controles inalámbricos, políticas básicas, recomendaciones de monitoreo, respaldo/recuperación y plan básico de respuesta ante incidentes.
- **8.3.** Diagrama final de la solución de seguridad propuesta indicando los principales controles incorporados.
- **8.4.** Justificación de cómo la propuesta contribuye a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios tecnológicos.

### Fase 9: Presentación final del proyecto (`9.1` – `9.3`)
- **9.1.** Redacción del **Informe Final consolidado** de la práctica en el formato oficial de la UEA (con citas $\le 5$ años y bibliografía en Norma APA 7ma. Edición).
- **9.2.** Preparación del **video o exposición virtual de 10 a 15 minutos** cubriendo los 9 puntos obligatorios de la guía.
- **9.3.** Integración de anexos completos (diagramas, capturas, matrices de riesgo, tablas de controles, evidencias de simuladores, evidencias de análisis y enlace del video con permisos habilitados) para entrega en Aula Virtual (**Moodle**) al finalizar la Semana 16.

---

## Organización de Subcarpetas en esta Entrega

| Subcarpeta | Propósito y contenido previsto |
| :--- | :--- |
| [`documento/`](./documento/) | Informe de avance del bloque LAN/Wi-Fi + análisis de tráfico y, adicionalmente, el **Informe Final consolidado en formato UEA** integrando las Entregas 01 a 04. |
| [`presentacion/`](./presentacion/) | Diapositivas finales integrales de apoyo para la exposición virtual de 10 a 15 minutos. |
| [`guion-video/`](./guion-video/) | Guion cronometrado maestro (10–15 minutos) alineado con los 9 puntos exigidos en el numeral `9.2` de la guía y enlace final del video. |
| [`evidencias/`](./evidencias/) | Topologías de simulador (`.pkt` / archivos de GNS3/EVE-NG), configuraciones de firewall/ACL/VLAN, capturas `.pcap`/Wireshark, logs y diagrama final de la arquitectura segura. |
