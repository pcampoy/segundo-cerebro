---
tipo: área
tags: [área, producto]
---
# 🧭 Producto (Área)

> Producto y aplicaciones de gestión integradas con el SIS (**LAUREA**): visión, roadmap, requisitos y decisiones.

## 🔗 Proyectos y notas
- [[Inicio de curso 2026-27 (MOC)]]

## 🗺️ Roadmap / prioridades
- **Q1 2027 (enero–marzo)** — *apuntado el 10/12/2026; fechas fijadas el 14/12/2026*
  - [ ] **Descarga de documentos de Sigma** — planificada para el **31/03/2027**
  - [ ] **Integración de las notas con Sigma** — planificada para el **31/03/2027**
  - 📄 **Fuente de las dos fechas:** el documento que mandó **Blanca Gómez** (consultora de Sigma) —
    *Informe de Consultoría UCAM – 10 de diciembre de 2026*, enviado el 09/12, y el **acta** de esa
    reunión, que circuló el 14/12. *(No he abierto los adjuntos: la fecha la da Pilar.)*
  - ❓ *Falta:* alcance, cliente interno, clave de Jira y responsable de cada uno; aún sin nota de proyecto.
    ⚠️ Las dos caen **el mismo día** y en el mismo trimestre que el cierre de [[Cierre de Infucam]]
    y el deadline de [[Remediación Protocolo]]: **cuatro fechas el 31/03/2027**.

### 📅 Hitos de proyectos sin ficha
> Los lee el **vigía de proyectos**. Mismo formato que en las fichas (ver la plantilla de proyecto),
> con una columna más: el proyecto, tal como está escrito arriba. Cuando el proyecto tenga ficha,
> sus hitos se mudan a ella.

| Fecha | Proyecto | Hito | Tipo | Preparar | Estado |
|---|---|---|---|---|---|
| 31/03/2027 | Descarga de documentos de Sigma | Entrega planificada | entrega | 1 mes | pendiente |
| 31/03/2027 | Integración de las notas con Sigma | Entrega planificada | entrega | 1 mes | pendiente |

## 📋 Requisitos y decisiones de producto
- 

## 🧩 Aplicaciones
- **Campus virtual · no se crean los usuarios de un curso** — *patrón de diagnóstico, de un caso real
  de **PGO** resuelto el 07/10/2026*. El fallo **puede ser doble, y hay que mirar las dos cosas**:

  0. **¿El alumno está dado de alta y matriculado en Laurea?** Si no existe en origen, no hay nada
     que sincronizar. *(Caso del 08/10/2026 con PGO: ~1,5 h para acabar en esto.)* **Comprobar esto
     primero: es lo más barato de descartar y lo que más tiempo hace perder.**
  1. **¿Ha marcado Partner el check** para que el curso se cree en el campus virtual? Si el curso no
     se crea, **los usuarios no se crean**. No es nuestra casilla.
  2. Si ya está marcado, **¿ha fallado algún nodo de sincronización?** En este caso se había marcado
     el check, pero **uno de los nodos falló** y las altas se quedaron sin hacer por nuestro lado.

  ⚠️ **Lo engañoso es que el síntoma es idéntico en los tres casos** —"no aparecen los alumnos"—,
  pero la causa 0 es de matrícula, la 1 es de Partner y la 2 es nuestra. **Ir en ese orden.**

  🔴 **Y no es un curso cualquiera:** **PGO** son los **másteres de Odontología**, que son **título
  propio** y los gestiona directamente **Enrique Palenzuela** (Director de Marketing Nacional).
  Es **el Partner más importante que tiene la UCAM** *(aclarado por Pilar el 07/10/2026)*. Una
  incidencia de altas en PGO no es una incidencia más: trátala con esa prioridad.
- **Prado y PradoJS — los dos entornos de la CARM** *(apuntado el 05/10/2026)*
  La **CARM** ofrece **dos entornos** para interactuar con **su aplicación de mapa docente, oferta de
  plazas y asignación**:

  | Entorno | Para qué |
  |---|---|
  | **PradoJS** | Titulaciones **sanitarias** |
  | **Prado** | Facultad de **Educación** |

  📌 **"La oferta" es el mapa docente**: son la misma cosa, no dos asuntos distintos.
  🟢 *05/10: contactado por fin con la CARM y **acceso concedido al entorno de pruebas**; resuelta la
  visualización del mapa docente de Prado.*
- ⛔ **`aplicaciones.ucam.edu` y `apptest.ucam.edu` — apagadas hasta siguiente aviso** *(22/12/2026)* → detalle en [[Seguridad (Área)]], *Frentes abiertos*
- 🐳 **Migración a Kubernetes de lo que queda en `inf.ucam.edu`** *(28/12/2026)* → reparto por persona en [[2026-12-28 - Migración de aplicaciones a Kubernetes - reparto]]
- ⛔ **`inf.ucam.edu` — máquina apagada por Sistemas** *(Pilar, 28/12/2026)*: detalle en [[Seguridad (Área)]], *Frentes abiertos*
- 🔑 **Login de Microsoft — lo que queda** *(según Pilar, 28/12/2026)*
  - [ ] **Encuestas**: pendiente de la conversación con Álvaro Sancho → [[2026-12-28 - Migración de aplicaciones a Kubernetes - reparto]]
  - [ ] **Cuaderno de doctorado**: se usa muy esporádicamente, así que **hay que pasarla** *(Pilar, 28/12/2026)*. `ED-1971`, de Paco, sin empezar. ❓ La tarea pide un formulario contra LDAP, no Microsoft: aclarar cuál de los dos
  - [ ] **Asistencia**: la nueva de Paco, que se está haciendo en Kubernetes y a la que le queda poco
  - 🔄 **Documentación de Secretaría**: no se migra; la sustituirá el **gestor documental** que está haciendo Jesús (`GESTDOC`) *(Pilar, 28/12/2026)*
  - ✅ **MFA de `inf`**: ya no se usa; la ha sustituido `jav-reset-doblefactor`, que está en Kubernetes *(Pilar, 28/12/2026)*
    - [ ] **Hablar con Ignacio Ros** (Comunicaciones) para que los usuarios que entren con MFA se redirijan a Microsoft
    - [ ] **Quitar el MFA antiguo de `inf`**, cuando la redirección esté hecha *(Pilar, 28/12/2026)*
- **Gestión de permisos** — se accede por <https://gestionpermisos.ucam.edu/> *(apuntado el 22/09/2026)*
- **Tramita** — la **sede electrónica**. Proyecto de Jira `ET`, lo lleva **Jesús March**.
  📌 **Toda tarea de sede va a `ET` y a Jesús**, y su documentación al espacio `ESE` de
  Confluence → [[Proyectos y claves Jira]]
 
