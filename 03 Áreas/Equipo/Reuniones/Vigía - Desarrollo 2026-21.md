---
tipo: seguimiento
sprint: Desarrollo 2026/21
tags: [sprint, equipo, vigía]
---
# Vigía — Desarrollo 2026/21

Bitácora del agente [[vigia-sprint]]: lo que ha visto en cada pasada y de qué hilos ha tirado.
Sprint `2026/21` (id 3178): **mar 15/12 → lun 11/01/2027**, largo por Navidad. Turnos: A = 23/12, 4 y 5/01 · B = 28, 29 y 30/12. **Con todo el equipo solo quedan el 7, el 8 y el 11/01.**
Anterior: [[Vigía - Desarrollo 2026-20]].

## 2026-12-23 15:30 — miércoles (primera pasada del sprint)

**Situación:** 117 tareas (12 genéricas de diciembre y enero). **47 cerradas de 105, un 45 %**; otras 18 en TESTING. Casi todos los cierres son del 21/12.

**🔴 Actúa ya**
- **CVE crítico de Tomcat (`CVE-2026-118028`, CVSS 9.1) en 13 imágenes, sin tarea en Jira.** Aviso de Harbor de hoy 01:03, sin leer. Imágenes: `acceso`, `docentia`,
  `extraccion-canvas-vertica`, `gestor-docente`, `jav-alfresco`, `jav-des-appcron`, `jav-gestion-permisos`, `jav-jira`, `jav-tramita`, `mis-notas`,
  `mis-planillas`, `msv-cursos-academicos` y `personas`. Se corrige subiendo Tomcat a 11.0.29. `jav-micalendario` ya lo subió el 22/12 (`AS-626`).
  Según el aviso afecta a `RedirectValve`: falta comprobar qué aplicaciones lo usan. → Palanca: crear las tareas (vigilante de seguridad) y que las coja el turno B desde el 28.

**🟠 Vigila**
- `RDC-113` (CVE altos en Reconocimientos previos, Urgente): por hacer desde el 18/12, sin comentarios, con 2 CVE nuevos desde el 19/12.
- **Máster de Profesorado:** la asignación se puede lanzar desde el **28/12** y el volcado a Laurea empieza el **08/01**. Sigue **sin tarea en Jira** (avisado el 11 y el 14/12) y no consta quién la lanza.
- `GESTDOC-28`: error 403 al subir documentos en producción. Falta pedir el permiso de Alfresco a Sistemas; no encuentro el TICAM. Vence el 30/12.
- **Migraciones Sigma** (`MIG-50`): Sigma propuso el 22/12 pedir una copia para el **jueves 24** y hacer la carga limpia. No veo respuesta en el hilo.

**⚪ Ruido**
- Jesús: 13 en TESTING, la mayoría movidas el 21/12. `MIG-50` está ahí desde el 23/09.
- Pablo, Alejandro y Juanma cierran en bloque el 21/12 (8, 9 y 5): mismo patrón ya avisado el 14/12.
- `CAN-383` espera a Sistemas (`TICAM-16783`). `RDCO-182`…`188` siguen sin dueño. Paco: 3 abiertas, muy descargado respecto al sprint anterior.
- Educación: incidencias de la apertura del 22–24/12 atendidas por Juanma; hay una petición del 22/12 a las 13:15 cuya respuesta no he visto en los mensajes consultados.

**No mirado:** `EQUIPO.md` (la unidad `G:` no está montada), así que no cruzo turnos con tareas. Sin nota de Seguimiento del 21/12. Calendarios de las salas y ficha de Alfresco, sin abrir.
