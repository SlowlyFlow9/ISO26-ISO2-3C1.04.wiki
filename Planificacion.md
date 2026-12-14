## Seguimiento de las iteraciones

Estado a 11/12/2026. Hay iteraciones que se han trabajado a la vez (por ejemplo, las iteraciones 4 a 8 se solapan entre el 16/11 y el 30/11), porque los casos de uso se han repartido por reuniones y no iteración a iteración.

| Iteración | Casos de uso | Inicio | Fin previsto | Fin real | Versión del módulo | Etiqueta o release |
|:--:|---|:--:|:--:|:--:|---|:--:|
| It1 | CU22, CU23, CU24 | 27/10 | 29/10 | 18/11 | 0.3.0 (compartida) | [v0.1.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.1.0) |
| It2 | CU33, CU34 | 26/10 | 29/10 | 18/11 | 0.3.0 (compartida) | [v0.2.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.2.0) |
| It3 | CU11, CU12, CU13 | 05/11 | 19/11 | 21/11 | 0.3.0 (compartida) | [v0.3.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.3.0) |
| It4 | CU35, CU14, CU26, CU29 | 16/11 | 19/11 | 27/11 | 0.4.0-SNAPSHOT (compartida) | [v0.4.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.4.0) |
| It5 | CU25, CU36 | 21/11 | 26/11 | 24/11 | 0.4.0-SNAPSHOT (compartida) | [v0.5.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.5.0) |
| It6 | CU27, CU28, CU37 | 23/11 | 03/12 | 30/11 | servidor 0.4.0, cliente 0.4.0 | [v0.6.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.6.0) |
| It7 | CU01, CU02, CU03, CU04 | 19/11 | 03/12 | 30/11 | servidor 0.4.0, cliente 0.4.0 | [v0.7.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.7.0) |
| It8 | CU19, CU20, CU17, CU18 | 27/11 | 03/12 | 30/11 | servidor 0.4.0, cliente 0.4.0 | [v0.8.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.8.0) |
| It9 | CU15, CU16 | 29/11 | 03/12 | 02/12 | servidor 0.6.0, cliente 0.8.0 | [v0.9.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.9.0) |
| It10 | CU05, CU06, CU07, CU08, CU09, CU10 | 28/11 | 07/12 | 04/12 | servidor 0.11.0, cliente 0.12.0 | [v0.10.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.10.0) |
| It11 | CU21, CU30, CU31, CU32, CU43, CU44 | — | 09/12 | 10/12 | servidor 0.18.0, cliente 0.19.0 | [v0.11.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.11.0) |
| It12 | CU38, CU39, CU40, CU41, CU42 | — | 10/12 | 10/12 | servidor 0.18.0, cliente 0.19.0 | [v0.12.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.12.0) |
| It13 | CU45, CU46, CU47, CU48 | — | 11/12 | 11/12 | servidor 0.21.0, cliente 0.20.0 | [v0.13.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.13.0) |
| It14 | CU49, CU50 | — | 12/12 | 11/12 | servidor 0.22.0, cliente 0.21.0 | [v0.14.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.14.0) |
| ItQ | Evaluación de calidad (ISO/IEC 25040) | — | 14/12 | 14/12 | — | — |
| ItN | Integración, despliegue y manual | — | 15/12 | 13/12 | servidor 0.23.0, cliente 0.22.0 | [v1.0.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v1.0.0) |

**Etiquetas `v0.1.0` a `v0.12.0`:** salvo la `v0.3.0`, que pasó por `main`, están sobre `develop` y son **marcas de iteración, no releases**. Las de la It1 a la It8 se pusieron a posteriori el 30/11/2026. Desde la It13 cada iteración se cierra con una release por `main` ([Gestión de configuración](Gestion-de-configuracion)).

**Cómo se lee la tabla**

- **Inicio:** día del primer commit de la rama del primer caso de uso de la iteración, que es el día en que se crea esa rama.
- **Fin previsto:** no se borra nunca.
  - Las de la It1 a la It9 están reconstruidas a posteriori, porque en su momento no se anotó: es la fecha de la reunión siguiente a aquella en la que se repartieron los casos de uso (columna «Próxima» de las actas). Para los casos de uso repartidos en el Acta 9, es la del Acta 10 (03/12).
  - Las de la It10 en adelante son una propuesta, a confirmar en el Acta 10: un día laborable por iteración, como indica el plan, hasta la entrega del 15/12/2026. Desde el Acta 10, el fin previsto de cada iteración se fija al abrirla.
- **Fin real:** día en que se fusiona el último PR de la iteración, incluidos los PR de pruebas de sus casos de uso. Queda vacío mientras la iteración no está completa.
- **Versión del módulo:** la que había en los `pom.xml` al cerrar la iteración. Hasta el 30/11 servidor y cliente compartían versión («compartida»); desde la PR #220 cada módulo tiene la suya y subía en cada caso de uso, y desde el 10/12 sube una vez por iteración y en `develop` lleva `-SNAPSHOT`.
- **Etiqueta o release:** hasta la It12, la etiqueta `v0.N.0` que marca el cierre sobre `develop` (la `v0.3.0` sí es una release). Desde la It13, la release `v0.N.0` publicada en `main`.

**Notas**

- **CU15 a CU21:** se implementaron por adelantado el 06 y 07/11, y ese código se retiró el 09/11 (PR #84, decisión D-048). Las fechas de CU15 a CU20 corresponden a su nueva implementación, tras el Acta 9 (CU15 y CU16: PR #225, #229, #234 y #235).
- **It10:** CU05, CU06 y CU07 se asignaron en el Acta 9, y CU08, CU09 y CU10 en el Acta 11 (Fernando). Cerrada el 04/12 con la etiqueta v0.10.0.
- **It11 e It12:** se desarrollaron en paralelo y se cerraron el 10/12 con las etiquetas v0.11.0 y v0.12.0, por eso comparten las versiones de módulo.
- **It13:** cerrada el 11/12 con la primera release por `main`, la v0.13.0. CU50 (It14) ya estaba fusionado en `develop` y se dejó fuera de la release (ver [Gestión de configuración](Gestion-de-configuracion)).
- **It14:** cerrada el 11/12 con la release v0.14.0 por `main` (CU49 y CU50). Después `develop` pasa a 1.0.0-SNAPSHOT para la entrega del 15/12.

---

_**Planificación inicial**_
| Fase | Hito | En este proyecto |
|---|---|---|
| Inicio | Objetivo de ciclo de vida y plan de proyecto | It0, con visión, casos de uso y plan |
| Elaboración | Línea base de la arquitectura | Los CU que crean las entidades centrales (Paciente, Tipo de prueba y protocolo, Solicitud y prueba) y los adaptadores: It1 a It3 |
| Construcción | Capacidad operacional inicial | El resto de casos de uso: It4 a It12 |
| Transición | Entrega del producto final | ItN: integración, despliegue y manual |


| It. | Fase | Casos de uso (prioridad) |
|---|---|---|
| 0 | Inicio | Visión, casos de uso y plan |
| 1 | Elaboración | CU22 Dar de alta a pacientes<br>CU23 Modificar los datos del paciente<br>CU24 Dar de baja a pacientes |
| 2 | Elaboración | CU33 Gestionar los tipos de pruebas diagnósticas<br>CU34 Gestionar los protocolos de pruebas |
| 3 | Elaboración | CU11 Prescribir pruebas diagnósticas<br>CU12 Prescribir pruebas de seguimiento<br>CU13 Gestionar solicitudes |
| 4 | Construcción | CU35 Configurar los horarios del servicio<br>CU14 Gestionar agendas de realización<br>CU26 Gestionar la agenda médica diaria<br>CU29 Gestionar huecos de agenda |
| 5 | Construcción | CU25 Gestionar las citas de un paciente<br>CU36 Configurar las políticas de citación |
| 6 | Construcción | CU27 Gestionar listas de espera<br>CU28 Gestionar prioridades<br>CU37 Configurar las reglas de prioridad |
| 7 | Construcción | CU01 Consultar cita<br>CU02 Confirmar cita<br>CU03 Cambiar cita<br>CU04 Cancelar cita |
| 8 | Construcción | CU19 Marcar una prueba como realizada<br>CU20 Registrar incidencias en una prueba<br>CU17 Consultar imágenes de pruebas<br>CU18 Crear imágenes de pruebas |
| 9 | Construcción |CU15 Crear informes de paciente<br>CU16 Consultar informes de pacientes |
| 10 | Construcción |CU05 Consultar notificaciones<br>CU06 Consultar historial de pruebas<br>CU07 Comunicar incidencias<br>CU08 Hacer encuesta de satisfacción<br>CU09 Ver pruebas de seguimiento<br>CU10 Ver revisiones periódicas |
| 11 | Construcción | CU21 Consultar estadísticas de solicitudes<br>CU30 Generar informes de ocupación de agendas<br>CU31 Generar informes de tiempos de espera<br>CU32 Generar informes de cancelaciones de citas<br>CU43 Generar estadísticas globales del sistema<br>CU44 Generar reportes de uso |
| 12 | Construcción |CU38 Gestionar roles<br>CU39 Gestionar permisos<br>CU40 Auditar las actividades de los usuarios<br>CU41 Auditar los accesos a datos clínicos<br>CU42 Configurar otros sistemas hospitalarios |
| N | Transición | Integración, despliegue y manual |


| It. | Fase | Caso de uso (prioridad) | R | A | D | I | P | Horas | Días | Coste (€) |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Inicio | Visión, casos de uso y plan | — | — | — | — | — | — | 5 | 1.000 |
| 1 | Elaboración | **Pacientes (1)**<br>CU22 Dar de alta a pacientes<br>CU23 Modificar los datos del paciente<br>CU24 Dar de baja a pacientes | 4 | 6 | 10 | 16 | 6 | 42 | 1 | 1.050 |
| 2 | Elaboración | **Pruebas y protocolos (2)**<br>CU33 Gestionar los tipos de pruebas diagnósticas<br>CU34 Gestionar los protocolos de pruebas | 3 | 4 | 7 | 12 | 4 | 30 | 1 | 750 |
| 3 | Elaboración | **Prescripción y solicitudes (3)**<br>CU11 Prescribir pruebas diagnósticas<br>CU12 Prescribir pruebas de seguimiento<br>CU13 Gestionar solicitudes | 4 | 6 | 9 | 15 | 6 | 40 | 1 | 1.000 |
| 4 | Construcción | **Horarios y agendas (4)**<br>CU35 Configurar los horarios del servicio<br>CU14 Gestionar agendas de realización<br>CU26 Gestionar la agenda médica diaria<br>CU29 Gestionar huecos de agenda | 4 | 6 | 10 | 17 | 7 | 44 | 1 | 1.100 |
| 5 | Construcción | **Citas desde administración (5)**<br>CU25 Gestionar las citas de un paciente<br>CU36 Configurar las políticas de citación | 2 | 3 | 6 | 9 | 4 | 24 | 1 | 600 |
| 6 | Construcción | **Listas de espera y prioridades (6)**<br>CU27 Gestionar listas de espera<br>CU28 Gestionar prioridades<br>CU37 Configurar las reglas de prioridad | 3 | 4 | 7 | 12 | 4 | 30 | 1 | 750 |
| 7 | Construcción | **Citas del paciente (7)**<br>CU01 Consultar cita<br>CU02 Confirmar cita<br>CU03 Cambiar cita<br>CU04 Cancelar cita | 4 | 6 | 9 | 15 | 6 | 40 | 1 | 1.000 |
| 8 | Construcción | **Realización de pruebas (8)**<br>CU19 Marcar una prueba como realizada<br>CU20 Registrar incidencias en una prueba<br>CU17 Consultar imágenes de pruebas<br>CU18 Crear imágenes de pruebas | 4 | 5 | 9 | 16 | 6 | 40 | 1 | 1.000 |
| 9 | Construcción | **Informes de paciente (9)**<br>CU15 Crear informes de paciente<br>CU16 Consultar informes de pacientes | 2 | 3 | 4 | 8 | 3 | 20 | 1 | 500 |
| 10 | Construcción | **Seguimiento y comunicación del paciente (10)**<br>CU05 Consultar notificaciones<br>CU06 Consultar historial de pruebas<br>CU07 Comunicar incidencias<br>CU08 Hacer encuesta de satisfacción<br>CU09 Ver pruebas de seguimiento<br>CU10 Ver revisiones periódicas | 4 | 5 | 7 | 14 | 6 | 36 | 1 | 900 |
| 11 | Construcción | **Informes y estadísticas (11)**<br>CU21 Consultar estadísticas de solicitudes<br>CU30 Generar informes de ocupación de agendas<br>CU31 Generar informes de tiempos de espera<br>CU32 Generar informes de cancelaciones de citas<br>CU43 Generar estadísticas globales del sistema<br>CU44 Generar reportes de uso | 4 | 6 | 8 | 16 | 6 | 40 | 1 | 1.000 |
| 12 | Construcción | **Seguridad e integraciones (12)**<br>CU38 Gestionar roles<br>CU39 Gestionar permisos<br>CU40 Auditar las actividades de los usuarios<br>CU41 Auditar los accesos a datos clínicos<br>CU42 Configurar otros sistemas hospitalarios | 4 | 6 | 9 | 15 | 6 | 40 | 1 | 1.000 |
| N | Transición | Integración, despliegue y manual | — | — | — | — | — | — | 5 | 2.000 |
| | **Total** | | | | | | | **426** | **22** | **13.650** |




_**Planificación actualizada (con características de calidad ISO/IEC 25010)**_

Esta versión mantiene la planificación anterior y la amplía con tres características de calidad del modelo ISO/IEC 25010 (Adecuación funcional, Seguridad y Fiabilidad), según la decisión D-025:

- Se añade la columna **Calidad**, con la característica de foco de cada iteración, y el plan de calidad.
- Se añaden las iteraciones **It13** (integración con sistemas externos) e **It14** (procesos automáticos) para los requisitos RF45 a RF50.
- Se añade la iteración **ItQ**, de evaluación de calidad según ISO/IEC 25040.
- El total pasa de 426 h, 22 días y 13.650 € a **511 h, 25 días y 15.775 €**.

| Fase         | Hito                                         | Iteraciones                                                                                                                 |
|--------------|----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Inicio       | Objetivo de ciclo de vida y plan de proyecto | It0, con visión, casos de uso y plan                                                                                             |
| Elaboración  | Línea base de la arquitectura                | Los CU que crean las entidades centrales (Paciente, Tipo de prueba y protocolo, Solicitud y prueba) y los adaptadores: It1 a It3 |
| Construcción | Capacidad operacional inicial                | El resto de casos de uso, incluidas las integraciones externas y los procesos automáticos: It4 a It14                            |
| Transición   | Entrega del producto final                   | ItQ: evaluación de calidad del producto. ItN: integración, despliegue y manual                                                   |

| It. | Fase         | Caso de uso (prioridad)                                                                                                                                                                                                                                                                                            | Calidad | R | A | D  | I  | P | Horas   | Días   | Coste (€)  |
|-----|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|---|---|----|----|---|---------|--------|------------|
| 0   | Inicio       | Visión, casos de uso y plan                                                                                                                                                                                                                                                                                        | —       | — | — | —  | —  | — | —       | 5      | 1.000      |
| 1   | Elaboración  | **Pacientes (1)**<br>CU22 Dar de alta a pacientes<br>CU23 Modificar los datos del paciente<br>CU24 Dar de baja a pacientes                                                                                                                                                                                         | SEG     | 4 | 6 | 10 | 16 | 6 | 42      | 1      | 1.050      |
| 2   | Elaboración  | **Pruebas y protocolos (2)**<br>CU33 Gestionar los tipos de pruebas diagnósticas<br>CU34 Gestionar los protocolos de pruebas                                                                                                                                                                                       | AF      | 3 | 4 | 7  | 12 | 4 | 30      | 1      | 750        |
| 3   | Elaboración  | **Prescripción y solicitudes (3)**<br>CU11 Prescribir pruebas diagnósticas<br>CU12 Prescribir pruebas de seguimiento<br>CU13 Gestionar solicitudes                                                                                                                                                                 | AF      | 4 | 6 | 9  | 15 | 6 | 40      | 1      | 1.000      |
| 4   | Construcción | **Horarios y agendas (4)**<br>CU35 Configurar los horarios del servicio<br>CU14 Gestionar agendas de realización<br>CU26 Gestionar la agenda médica diaria<br>CU29 Gestionar huecos de agenda                                                                                                                      | FIA     | 4 | 6 | 10 | 17 | 7 | 44      | 1      | 1.100      |
| 5   | Construcción | **Citas desde administración (5)**<br>CU25 Gestionar las citas de un paciente<br>CU36 Configurar las políticas de citación                                                                                                                                                                                         | FIA     | 2 | 3 | 6  | 9  | 4 | 24      | 1      | 600        |
| 6   | Construcción | **Listas de espera y prioridades (6)**<br>CU27 Gestionar listas de espera<br>CU28 Gestionar prioridades<br>CU37 Configurar las reglas de prioridad                                                                                                                                                                 | AF      | 3 | 4 | 7  | 12 | 4 | 30      | 1      | 750        |
| 7   | Construcción | **Citas del paciente (7)**<br>CU01 Consultar cita<br>CU02 Confirmar cita<br>CU03 Cambiar cita<br>CU04 Cancelar cita                                                                                                                                                                                                | FIA     | 4 | 6 | 9  | 15 | 6 | 40      | 1      | 1.000      |
| 8   | Construcción | **Realización de pruebas (8)**<br>CU19 Marcar una prueba como realizada<br>CU20 Registrar incidencias en una prueba<br>CU17 Consultar imágenes de pruebas<br>CU18 Crear imágenes de pruebas                                                                                                                        | SEG     | 4 | 5 | 9  | 16 | 6 | 40      | 1      | 1.000      |
| 9   | Construcción | **Informes de paciente (9)**<br>CU15 Crear informes de paciente<br>CU16 Consultar informes de pacientes                                                                                                                                                                                                            | SEG     | 2 | 3 | 4  | 8  | 3 | 20      | 1      | 500        |
| 10  | Construcción | **Seguimiento y comunicación del paciente (10)**<br>CU05 Consultar notificaciones<br>CU06 Consultar historial de pruebas<br>CU07 Comunicar incidencias<br>CU08 Hacer encuesta de satisfacción<br>CU09 Ver pruebas de seguimiento<br>CU10 Ver revisiones periódicas                                                 | AF      | 4 | 5 | 7  | 14 | 6 | 36      | 1      | 900        |
| 11  | Construcción | **Informes y estadísticas (11)**<br>CU21 Consultar estadísticas de solicitudes<br>CU30 Generar informes de ocupación de agendas<br>CU31 Generar informes de tiempos de espera<br>CU32 Generar informes de cancelaciones de citas<br>CU43 Generar estadísticas globales del sistema<br>CU44 Generar reportes de uso | AF      | 4 | 6 | 8  | 16 | 6 | 40      | 1      | 1.000      |
| 12  | Construcción | **Seguridad e integraciones (12)**<br>CU38 Gestionar roles<br>CU39 Gestionar permisos<br>CU40 Auditar las actividades de los usuarios<br>CU41 Auditar los accesos a datos clínicos<br>CU42 Configurar otros sistemas hospitalarios                                                                                 | SEG     | 4 | 6 | 9  | 15 | 6 | 40      | 1      | 1.000      |
| 13  | Construcción | **Integración con sistemas externos (13)**<br>CU45 Validar identidad operativa (Sistema SSO)<br>CU46 Intercambiar información clínica (Historia clínica electrónica)<br>CU47 Sincronizar datos de pacientes (Sistema de admisión)<br>CU48 Intercambiar estudios e imágenes (Sistema RIS)                            | SEG     | 3 | 5 | 8  | 16 | 6 | 38      | 1      | 950        |
| 14  | Construcción | **Procesos automáticos (14)**<br>CU49 Generar recordatorios automáticos (Temporizador)<br>CU50 Generar necesidades de citas periódicas (Temporizador)                                                                                                                                                              | FIA     | 2 | 3 | 5  | 9  | 4 | 23      | 1      | 575        |
| Q   | Transición   | **Evaluación de calidad del producto (ISO 25040)**<br>Evaluar Adecuación funcional, Seguridad y Fiabilidad según el plan de calidad                                                                                                                                                                                | AF, SEG, FIA | — | — | —  | —  | — | 24      | 1      | 600        |
| N   | Transición   | Integración, despliegue y manual                                                                                                                                                                                                                                                                                   | —       | — | — | —  | —  | — | —       | 5      | 2.000      |
|     | **Total**    |                                                                                                                                                                                                                                                                                                                    |         |   |   |    |    |   | **511** | **25** | **15.775** |

**Nota sobre la iteración ItQ:** las 24 horas de la evaluación de calidad no se reparten entre las disciplinas R, A, D, I y P porque esas columnas describen el esfuerzo de desarrollo de casos de uso (requisitos, análisis, diseño, implementación y pruebas). ItQ no desarrolla ningún caso de uso: es una actividad transversal del equipo que evalúa el producto ya construido siguiendo los cinco pasos de ISO/IEC 25040 (ver la tabla de evaluación de calidad). Esos pasos no se corresponden con las disciplinas de desarrollo, por lo que se estima el esfuerzo total de la actividad (24 horas, 1 día, 600 €) sin forzar un reparto artificial. Las horas sí se incluyen en el total de 511 h. Por la misma razón, las iteraciones It0 e ItN tampoco desglosan horas por disciplina.

***Cómo se calculan los días, el coste y las fechas***

- **Capacidad:** 6 personas × 40 h/semana = 240 h/semana, es decir, 48 h por día laborable. Los días de cada iteración son sus horas entre 48 h, redondeado hacia arriba; como ninguna iteración supera las 44 h, cada una ocupa 1 día (la It0 y la ItN son fijas, de 5 días). Es una duración teórica: el calendario real depende de la dedicación efectiva.
- **Coste:** horas × 25 €/h, con la It0 en 1.000 € y la ItN en 2.000 €. A los 15.775 € de personal se suman las licencias de IA (Claude Pro 22 €/mes y ChatGPT Pro 24 €/mes durante 3 meses = 138 €), lo que da **15.913 €**.
- **Fecha de finalización:** con la capacidad teórica, las 25 jornadas terminarían el 12/11/2026. Como la dedicación efectiva es menor, la fecha de finalización es la de entrega, el **15/12/2026**.
- **Calendario de liberaciones (Semantic Versioning):** una release por iteración, `v0.N.0` (la It3, línea base de la arquitectura, es la v0.3.0 y la It14, capacidad operacional inicial, la v0.14.0), y la entrega del producto final (ItN) es la v1.0.0, el 15/12/2026. Desde la It13 cada release pasa por `main`; las etiquetas anteriores sobre `develop`, salvo la v0.3.0, son marcas de iteración.

***Plan de calidad (ISO/IEC 25010)***

Leyenda de la columna "Calidad": **AF** = Adecuación funcional, **SEG** = Seguridad, **FIA** = Fiabilidad. La columna indica la característica en la que se pone más foco en cada iteración; la Adecuación funcional se comprueba en todas.

| Característica          | Subcaracterísticas                                                         | Iteraciones con más foco | Qué se comprobará                                                                                                                                      |
|-------------------------|----------------------------------------------------------------------------|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Adecuación funcional    | Completitud funcional, corrección funcional, adecuación funcional          | It2, It3, It6, It10, It11 (y todas) | Que cada caso de uso implementado cubre su requisito (RF), que los resultados son correctos y que las funciones facilitan las tareas del usuario.     |
| Seguridad               | Confidencialidad, integridad, no repudio, responsabilidad, autenticidad    | It1, It8, It9, It12, It13 | Acceso a datos de pacientes, imágenes e informes solo con el rol y permiso adecuados; registro de actividades y accesos; validación de identidad (SSO). |
| Fiabilidad              | Madurez, disponibilidad, tolerancia a fallos, capacidad de recuperación    | It4, It5, It7, It14      | Que agendas, citas y procesos automáticos funcionen sin fallos, que el sistema tolere errores en los intercambios externos y se recupere de ellos.     |

***Evaluación de calidad (ItQ), pasos de ISO/IEC 25040***

| Paso | Actividad                          | En este proyecto                                                                                      |
|------|------------------------------------|-------------------------------------------------------------------------------------------------------|
| 1    | Establecer requisitos de evaluación | Fijar el objetivo: evaluar Adecuación funcional, Seguridad y Fiabilidad del producto final            |
| 2    | Especificar la evaluación          | Elegir las subcaracterísticas y las medidas a aplicar de cada una                                     |
| 3    | Diseñar la evaluación              | Definir las pruebas y el reparto de tareas entre el equipo                                            |
| 4    | Llevar a cabo la evaluación        | Ejecutar las pruebas y registrar los resultados                                                       |
| 5    | Finalizar la evaluación            | Redactar el informe con resultados y acciones correctivas                                             |

## Tiempos finales
A continuación adjuntamos el excel con los tiempos finales de lo que realmente hemos tardado en cada caso de uso:

[Tiempos Casos de Uso.xlsx](https://github.com/user-attachments/files/36280292/Tiempos.Casos.de.Uso.xlsx)



