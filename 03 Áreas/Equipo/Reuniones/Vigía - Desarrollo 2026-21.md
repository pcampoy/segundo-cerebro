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

## 2026-12-30 12:20 — miércoles (último día del turno B)

**Situación:** 129 tareas, 12 de ellas genéricas. **54 cerradas de 117, un 46 %**; otras 16 en TESTING. Desde el 23/12 solo hay cierres el 28/12 (7, de Alex). Quedan el 4 y 5/01 (turno A) y el 7, 8 y 11/01. Pilar vuelve el 11, día del cierre.

**🔴 Actúa ya**
- **Máster de Profesorado: asignación sin lanzar por la caída de PRADO.** No responde desde el 28/12 (la Comunidad paró sus servidores). Educación pide tenerla hecha **antes del 31/12**, cuando entran las otras universidades. Último correo: 29/12 a las 09:01, sin respuesta. Sin tarea en Jira. → Palanca: cerrar hoy con Alex y Dolo quién la lanza si vuelve en festivo, y pedir ampliación a la Comunidad.
- **`TICAM-16922`: listados de asistencia para un examen del 7/01.** La aplicación antigua no carga y su servidor, `aplicaciones.ucam.edu`, está apagado (`TICAM-16885`). Escalado a Desarrollo hoy a las 08:26, sin asignar. → Palanca: asignarlo hoy y contestar al profesor.

**🟠 Vigila**
- `jav-app-recos-oficiales` (`1.0.0-dev.7`, imagen de desarrollo): 27 CVE críticos y 72 altos, sin tarea. Conviene no pasarla a producción así.
- `GESTDOC-28`: vence hoy y sigue sin empezar. No encuentro el TICAM que hay que pedir a Sistemas por los permisos de Alfresco.
- `CAN-383`: parada por `TICAM-16783`, abierto desde el 18/12, sin asignar y con prioridad Muy Baja. Sube de ruido a ámbar.
- `RDC-113` (Urgente): sigue igual que el 23/12, por hacer en Jira.
- `ED-2237`: vence hoy; falta confirmar en Harbor y ArgoCD que los CVE del 23/12 están limpios.

**⚪ Ruido**
- **Resuelto el rojo del 23/12:** Paco, Juanma y Jesús corrigieron las 19 imágenes ese mismo día, según el correo de Paco (no comprobado en Harbor).
- `MIG-50`: la copia de Sigma (`313590`) está pedida para el 11/01, así que no se cierra en este sprint. Ya decidido.
- Jesús: siguen 13 en TESTING; las que he visto no se mueven desde el 23/12, normal por los turnos.
- `RDCO-182`…`188`: siguen sin dueño. `GES-305` espera al SMS y a PRADO.
- Entradas desde el 23/12: 3 de Paco creadas el 29/12, 2 de Pablo y varias de Alex creadas el 28/12, la mayoría ya cerradas.

**No mirado:** `EQUIPO.md` (sigue sin montarse `G:`), así que no sé quién está en el turno A. Sin nota de Seguimiento del 21 ni del 28/12. La cabina es del 18/12. Calendarios de las salas, sin abrir. El estado de PRADO lo sé solo por correo.
