---
tags: [producto, kubernetes, correo]
fecha: 2026-12-28
---
# 🐳 Migración de aplicaciones a Kubernetes · reparto

> Correo de Pilar al equipo del **28/12/2026**. Asunto: *Aplicaciones de inf.ucam.edu pendientes de pasar a Kubernetes*.
> **Para:** Juanma, Alejandro, Pablo, Paco, Alex y Jesús.
> ❓ Al guardar esta nota, el correo seguía en Borradores de Gmail: confirmar que salió.

## 👥 Reparto

| Persona | Aplicaciones |
|---|---|
| **Juanma** | Learning Agreement (gestión y alumnos) · Facturas · TFG/TFM · HEP |
| **Alex** | Buscador de personas · Talleres · Asignación Sede |
| **Paco** | Asistencia y Exención |
| **Pablo y Paco** | Reconocimientos oficiales (es de Paco; Pablo le echa una mano) · Visor de procesados · Toolbox |
| **Alejandro** | Flexi Lab |
| **Jesús** | Ninguna asignada; puede echar una mano |

### Fuera de este reparto
- **personasucam** (Personas UCAM): la va a rehacer **Alejandro** en una **aplicación nueva**, que de momento está en pruebas. Nombre propuesto, provisional: **personasManager** *(Pilar, 28/12/2026)*. No es el Buscador de personas, que lo lleva Alex.
  - **Decisión (Pilar, 28/12/2026):** mientras tanto, Alex **sigue** con la modernización de la personasucam actual para pasarla a Kubernetes (`ED-2232`).

## ⏳ Pendiente
- [ ] **Encuestas**: hablar con Álvaro Sancho el plazo. Si es de más de 1 mes, la migramos nosotros
- [ ] **TFG/TFM** (Juanma): ¿está en producción o falta algún paso? (`TFGTFM-70`)
- [ ] **Asistencia y Exención** (Paco): qué falta y para cuándo

## ✉️ Texto del correo

> Hola a todos:
>
> Estoy cerrando la lista de aplicaciones que hay que pasar a Kubernetes ó alguna de ellas (como Asistencia) terminar de completar. Os digo las que lleva cada uno y lo que necesito confirmar:
>
> Juanma
> - Learning Agreement (gestión y alumnos)
> - Facturas
> - TFG/TFM: la TFGTFM-70 está finalizada e incluye el despliegue en Kubernetes. ¿Está ya en producción o falta algún paso?
> - HEP
>
> Alex
> - Buscador de personas
> - Talleres
> - Asignación Sede
>
> Paco
> - Asistencia y Exención: pendiente de terminar. ¿Qué falta y para cuándo la ves?
>
> Pablo y Paco
> - Reconocimientos oficiales: Paco, es tuya, pero Pablo te va a echar una mano.
> - Visor de procesados
> - Toolbox
>
> Alejandro
> - Flexi Lab
>
> Pendiente hablar con Álvaro Sancho plazo para la aplicación de encuestas. Si el plazo es >1 mes la migramos nosostros.
>
> Si sabéis de alguna otradecídmelo y la incluyo.
>
> Es prioritaria la migración a la nueva infraestructura...por nuestro bien....
>
> Jesús, no tienes asignada ninguna pero puedes echar una mano.....😉😉
>
> Gracias,
> Pilar

## 🔗 Relacionado
- [[Producto (Área)]] · [[Reconocimientos]] · [[28-12-2026]]
