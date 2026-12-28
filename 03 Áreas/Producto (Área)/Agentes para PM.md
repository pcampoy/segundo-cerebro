---
tags: [producto, agentes, ia]
estado: propuesta
---
# 🤖 Agentes para PM — descubrimiento

> Loop de **3 iteraciones** lanzado el **18/12/2026** a petición de Pilar. Objetivo: encontrar los usos
> de **agentes** (no skills) que más valor le dan como PM y responsable del equipo de Desarrollo.
> Solo investigación y propuesta: no se crea ningún agente.
>
> **Agente vs. skill:** el agente tiene **contexto propio**, **herramientas recortadas** y puede ir **en
> paralelo** o **en la nube** (con el ordenador apagado). Merece la pena cuando hace falta aislar
> permisos, repartir mucho trabajo o que corra sin depender del ordenador. Si no, basta una skill.
>
> Ya existe: `vigilante-seguridad` (avisos de CVE de Harbor → tarea y correo), creado el 18/12/2026.

## Iteración 1 · Candidatos (18/12/2026)

**Fuentes:** las 12 skills del repo Pilita, la memoria, las notas diarias del 11 al 17/12, el tablero y
la agenda de esta semana.

**Lo que más se repite en esas notas:**
- **Correos pendientes que se arrastran semanas.** Hay cuatro que llevan desde noviembre o el 01/12.
- **Agenda:** reuniones que se solapan o se quedan sin contestar, sobre todo de proveedores.
- **El cambio de sprint**, que llegó **tres días tarde**.
- **Seguimientos con proveedores (Sigma, Implemental, Tangram)**, con la pelota en su tejado sin que
  nadie lo vigile.
- **Mucho trabajo puntual en paralelo:** correcciones, DPO de 7 personas, imputación.

| # | Candidato | Qué haría | Tipo | De dónde sale | ¿Skill que ya lo cubre? |
|---|---|---|---|---|---|
| 1 | **Cazador de compromisos** | Lee los correos enviados y las actas, saca lo que *prometiste* ("te lo mando", "lo miro") y avisa cuando algo lleva más de N días sin hacerse. Prepara el borrador de respuesta | Subagente (solo lectura y borradores) | Pendientes de correo arrastrados durante semanas | Parcial: `/daily` los lista, pero no los persigue |
| 2 | **Guardián de agenda** | Detecta solapes, invitaciones sin contestar y reuniones de proveedores encima de la clase. Propone qué declinar y busca hueco cruzando tu calendario con la Sala TIC | Subagente (calendario en solo lectura) | Solapes del 14 y del 16/12, Acrelia sin contestar | Parcial: el daily lo señala, pero no propone |
| 3 | **Seguidor de proveedores** | Por cada proveedor (Sigma, Implemental, Tangram, Qualtrics…), cuál es el último hilo, quién tiene la pelota y cuántos días lleva. Te avisa a ti, sin escribirles | Subagente o nube | Tres proveedores con hilos abiertos esta semana | No |
| 4 | **Triaje de JSM** | Clasifica los tickets de SUCAM y TICAM con el catálogo de aplicaciones: si son nuestros, a quién van y si hay que escalarlos a Nivel 2 | Subagente (Jira) | Memorias `apps-del-equipo-desarrollo` y `escalado-jsm-nivel-2` | Parcial: `/tickets` solo lista |
| 5 | **Corrector en paralelo** | En época de entregas, un agente por entrega corrige la P1 con `corrige-p1` y otro revisa la coherencia de las notas | Multiagente | Skill `corrige-p1`, convocatorias de enero y julio | La skill corrige de una en una |
| 6 | **DPO del equipo en paralelo** | Un agente por persona prellena su hoja desde Jira y otro cruza y verifica las cifras | Multiagente (anual o trimestral) | Skill `dpo` y la revisión de octubre | La skill lo hace en serie |
| 7 | **De la reunión a Jira** | Acta → requisitos → épicas e historias, con un agente revisor que compara los requisitos con lo que se dijo en la transcripción | Multiagente | Skills `reunion-acta` y `reunion-requisitos` | Sí, pero sin revisor independiente |
| 8 | **Auditor de repos** | Revisa en solo lectura los repos de Bitbucket buscando secretos, dependencias vulnerables y pipelines sin análisis. Solo te informa a ti | Subagente (solo lectura, sin red de escritura) | `jav-widgets` con una clave RSA en el repo, visto el 18/12 | No |
| 9 | **Vigilantes en la nube** | El vigilante de seguridad y los vigías se ejecutan en la nube, sin depender del ordenador | Nube | Navidad, el Mac que se duerme, la memoria del PC | No (hoy dependen del PC) |
| 10 | **Dossier antes de cada reunión** | 30 minutos antes de una reunión con cliente interno o proveedor: contexto, último acta, pendientes y qué preguntar | Subagente o nube | `/cabina prepara`, que hay que pedir a mano | Parcial |
| 11 | **Informe para Dirección** | Resumen semanal o mensual para el director de TIC: avance por proyecto, riesgos y decisiones pendientes | Subagente | Reunión de responsables semanal, cabina | Parcial: `/cabina` y `/semanal` son para ti |
| 12 | **Cuadre de imputación** | Antes del cierre de la planilla, revisa la imputación de **todo el equipo**: huecos, horas en genéricas en vez de proyecto, días sin imputar | Subagente (Jira y Tempo en solo lectura) | Aprobación de planillas del equipo, `/imputa` | No: `/imputa` es solo la tuya |
| 13 | **Revisor de calidad de entregas** | Cuando una tarea pasa a TESTING, comprueba que tiene criterios de aceptación, pruebas y despliegue. Es el medidor de calidad de la DPO | Subagente (Jira) | El objetivo DPO de errores ≤ 10 % | No |
| 14 | **Cambio de sprint sin retraso** | El día de cierre prepara el cambio de sprint y te lo deja listo para el OK; si no lo das, insiste | Nube | El 2026/20 se cerró 4 días tarde | Parcial: `/inicio-sprint`, a mano |

**Para la iteración 2:** puntuar los 14 por **ahorro de tiempo**, **frecuencia**, **riesgo**,
**viabilidad con sus herramientas** y **si ya lo cubre una skill**, y descartar los flojos.

## Iteración 2 · Puntuación (18/12/2026)

**Criterios, de 1 a 5, y cuanto más alto mejor:**
- **Ahorro:** tiempo que te quita cada vez.
- **Frecuencia:** cada cuánto hace falta.
- **Riesgo bajo:** puntúa más si no sale nada de tu máquina sin tu OK y no maneja datos sensibles.
- **Viabilidad:** si se puede hacer hoy con tus conectores y ficheros.
- **Hueco:** si no lo cubre ya una skill.

Se descarta lo que suma **menos de 17**.

| # | Candidato | Ahorro | Frec. | Riesgo bajo | Viable | Hueco | **Total** | Decisión |
|---|---|---|---|---|---|---|---|---|
| 3 | Seguidor de proveedores | 4 | 4 | 5 | 5 | 5 | **23** | ✅ Pasa |
| 1 | Cazador de compromisos | 4 | 5 | 4 | 5 | 3 | **21** | ✅ Pasa |
| 4 | Triaje de JSM | 4 | 5 | 4 | 4 | 4 | **21** | ✅ Pasa |
| 12 | Cuadre de imputación del equipo | 4 | 4 | 4 | 3 | 5 | **20** | ✅ Pasa |
| 13 | Revisor de calidad de entregas | 3 | 4 | 4 | 4 | 5 | **20** | ✅ Pasa |
| 2 | Guardián de agenda | 3 | 5 | 4 | 4 | 3 | **19** | 🟡 Se fusiona con el 10 |
| 10 | Dossier antes de cada reunión | 3 | 4 | 5 | 4 | 3 | **19** | 🟡 Se fusiona con el 2 |
| 8 | Auditor de repos | 4 | 2 | 4 | 4 | 5 | **19** | 🟡 Reserva: a petición, no programado |
| 5 | Corrector en paralelo | 5 | 2 | 4 | 4 | 3 | **18** | 🟡 Estacional (enero y julio) |
| 9 | Vigilantes en la nube | 3 | 5 | 3 | 2 | 5 | **18** | 🟡 Solo el vigilante de seguridad (usa solo conectores) |
| 7 | De la reunión a Jira | 3 | 3 | 4 | 4 | 2 | **16** | ❌ Mejor un paso "revisor" en la skill |
| 11 | Informe para Dirección | 3 | 3 | 3 | 4 | 3 | **16** | ❌ Sale de `/cabina` con una plantilla |
| 6 | DPO en paralelo | 4 | 1 | 3 | 4 | 3 | **15** | ❌ Anual y con datos de desempeño: basta la skill |
| 14 | Cambio de sprint sin retraso | 2 | 2 | 3 | 2 | 2 | **11** | ❌ Basta un aviso en el daily |

**Notas de la puntuación:**
- **El triaje de JSM (4)** solo **propone** la clasificación y el escalado. Cambiar el ticket sigue
  siendo cosa tuya; por eso el riesgo es bajo.
- **El cuadre de imputación (12)** es menos viable porque Tempo esconde el autor cuando se imputa
  desde su app: lo que se ve en Jira es un mínimo, no el total. Aun así detecta huecos claros.
- **El guardián de agenda (2) y el dossier (10)** comparten las mismas fuentes (calendario, actas y
  correo): mejor **un solo agente de agenda** que haga las dos cosas.
- **En la nube (9)** no hay disco, así que ni vault ni `jira_api.py`. Solo tiene sentido para lo que
  funciona con conectores, como el vigilante de seguridad.

**Para la iteración 3:** diseñar los **5 finalistas**: seguidor de proveedores, cazador de
compromisos, triaje de JSM, cuadre de imputación y agenda (guardián y dossier). El revisor de calidad,
el auditor de repos y el corrector quedan como segunda tanda.

## Iteración 3 · Diseño de los 5 finalistas (18/12/2026)

> Mismo patrón que `vigilante-seguridad`. Cada uno es un fichero en `agents/` del repo Pilita, con
> **herramientas mínimas** y un **informe corto** que `/daily` pega en la nota.
> **Ninguno escribe ni envía nada a terceros**: todos proponen y decides tú. La única excepción
> sigue siendo el vigilante de seguridad.

### 1. 🚚 `seguidor-proveedores` — quién tiene la pelota *(23 puntos)*
- **Encargo:** por cada proveedor o servicio externo de la lista, localizar el **último hilo**
  y decir quién tiene que mover ficha (tú, el equipo o el proveedor) y cuántos días lleva así.
  Lista inicial: Sigma, Implemental (Darwin), Tangram, Qualtrics, Sngular, Apryse/iText.
  Avisa cuando **pasan más de 5 días hábiles sin respuesta** o cuando **tú debes una respuesta**.
- **Herramientas:** Gmail (`search_threads`, `get_thread`) y, si hace falta, Calendar en solo
  lectura. **Sin `send_message` ni borradores.**
- **Cuándo:** desde `/daily` los **lunes y jueves**, o a mano con *"¿cómo van los proveedores?"*.
- **Qué devuelve:** una tabla con proveedor, tema, última fecha, quién tiene la pelota, días y qué
  hacer. Si no hay nada pendiente, una sola línea.
- **Riesgos:** confundir hilos de dos temas del mismo proveedor (se agrupa por asunto) y avisar de
  más. Por eso solo avisa a partir de 5 días.
- **Primer paso:** fijar contigo la lista de proveedores y su dominio de correo.

### 2. 🎯 `cazador-compromisos` — lo que prometiste *(21 puntos)*
- **Encargo:** buscar en tus **enviados** y en las **actas** del vault frases de compromiso
  ("te lo mando", "lo miro", "te digo algo", "convoco…"). Comprobar si después hubo un correo,
  una reunión o una tarea que lo cerrara. Listar lo que **lleva más de 3 días hábiles abierto** y
  dejar **escrito en la nota** un borrador de respuesta, no en Gmail.
- **Herramientas:** Gmail en solo lectura, Calendar en solo lectura y lectura del vault (`Read` y
  `Grep`). **Sin envío, sin borradores en Gmail y sin escribir en el vault**: devuelve el texto y es
  `/daily` quien lo escribe.
- **Cuándo:** desde `/daily`, todos los días.
- **Qué devuelve:** una línea por compromiso, con a quién, qué, desde cuándo, la prueba (fecha del
  correo o acta) y la propuesta.
- **Riesgos:** falsos positivos con frases hechas, y **datos de alumnos en los correos**. Por eso
  solo devuelve asunto, fecha y destinatario por nombre de pila, nunca el cuerpo.
- **Encaje:** sustituye a la lista de "correos pendientes arrastrados" del daily, que ahora solo
  crece.

### 3. 🎫 `triaje-jsm` — qué es nuestro y a quién va *(21 puntos)*
- **Encargo:** con los tickets nuevos de **SUCAM y TICAM**, decir si la aplicación es nuestra (según
  el catálogo `APLICACIONES.md` y la memoria `apps-del-equipo-desarrollo`), a qué responsable
  correspondería y si toca **escalar a Nivel 2 - Desarrollo**. **Solo lo propone.**
- **Herramientas:** Jira en solo lectura (`searchJiraIssuesUsingJql`, `getJiraIssue`) y lectura de
  `APLICACIONES.md`. **Sin editar ni comentar tickets.**
- **Cuándo:** desde `/daily`, o a mano con *"tría los JSM"*.
- **Qué devuelve:** una tabla con ticket, aplicación, ¿es nuestra?, responsable propuesto,
  ¿escalar? y motivo. Aparte, los que no sabe clasificar.
- **Riesgos:** los tickets traen **datos de alumnos**, así que devuelve la clave y nunca el texto, y
  puede clasificar mal una aplicación que no está en el catálogo. En ese caso pregunta.
- **Más adelante**, con tu OK expreso: aplicar el escalado elegido (cambiar el campo de escalado).

### 4. ⏱️ `cuadre-imputacion` — la planilla del equipo antes del cierre *(20 puntos)*
- **Encargo:** el **viernes por la tarde o el lunes por la mañana**, antes de aprobar planillas,
  revisar por persona del equipo:
  - días con menos de 7 h 30 m,
  - horas en genéricas que deberían ir a proyecto,
  - tareas cerradas sin horas,
  - genéricas del mes que no existen.
- **Herramientas:** Jira en solo lectura (worklogs y búsqueda). **Sin escribir en Jira ni en Tempo.**
- **Cuándo:** tarea programada el viernes a las 13:00, o a mano con *"cuadra las planillas"*.
- **Qué devuelve:** una tabla con persona, horas de la semana, días cojos y avisos. Solo con nombres
  de pila.
- **Riesgos:**
  - Lo imputado **desde la app de Tempo** no sale a nombre de la persona en Jira, así que las cifras
    son un mínimo, y el informe lo dice.
  - Son **datos laborales de terceros**: el informe va **solo al chat y nunca al vault**, que se sube
    a GitHub.

### 5. 📅 `agenda` — guardián y dossier en uno *(19 puntos)*
- **Encargo:**
  1. **Por la mañana:** solapes del día y de mañana, invitaciones **sin contestar** y reuniones
     encima de la clase o de la Revisión de Sprint. Para cada una, propone qué declinar o mover y un
     hueco alternativo **libre en tu calendario y en la Sala TIC**.
  2. **Antes de cada reunión con cliente interno o proveedor:** un **dossier**: última acta, ficha de
     la cabina, pendientes, último correo y qué preguntar.
- **Herramientas:** Calendar en solo lectura (los tres calendarios), lectura del vault y Gmail en
  solo lectura. **Sin aceptar, declinar ni crear eventos.**
- **Cuándo:** la parte 1, desde `/daily`. La parte 2, a mano (*"prepárame la de las 12"*) o, más
  adelante, como tarea programada 30 minutos antes.
- **Qué devuelve:** la lista de conflictos con su propuesta, o el dossier en una pantalla.
- **Riesgos:** los títulos de las reservas de sala no coinciden con los de tu calendario (ya pasó),
  así que se deduplica por creador y hora, como el daily.

### Segunda tanda (cuando estos funcionen)
- **Revisor de calidad de entregas:** comprueba las tareas que pasan a TESTING.
- **Auditor de repos:** Bitbucket en solo lectura, a petición tuya.
- **Corrector en paralelo:** para las convocatorias de enero y julio.
- **Vigilante de seguridad en la nube:** para que no dependa del ordenador.

### Orden recomendado
1. **`seguidor-proveedores`:** el que más puntúa, sin riesgo y con una sola herramienta.
2. **`cazador-compromisos`:** ataca el problema que más se repite en tus notas.
3. **`triaje-jsm`.**
4. **`agenda`.**
5. **`cuadre-imputacion`:** necesita una decisión tuya sobre qué datos del equipo se pueden manejar.

> **Estado:** loop terminado tras 3 iteraciones (18/12/2026). Siguiente paso, decisión de Pilar:
> qué agente se construye primero.

## Construidos

| Fecha | Agente | Estado |
|---|---|---|
| 18/12/2026 | `vigilante-seguridad` | En uso: avisos de CVE de Harbor → tarea Urgente y correo al responsable |
| 21/12/2026 | `cazador-compromisos` | Probado en seco con datos reales: 12 abiertos, 2 cumplidos y 2 esperando a otros. Lo lanza `/daily` para la sección de correos pendientes |
| 21/12/2026 | `triaje-jsm` | Probado en seco con datos reales (del 18 al 21/12): 2 para asignar, 1 para devolver, 2 para escalar y 6 sin clasificar. Lo lanza `/daily` |
