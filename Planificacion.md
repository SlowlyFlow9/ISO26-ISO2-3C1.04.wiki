_**Planificación**_
| Fase | Hito | En este proyecto |
|---|---|---|
| Inicio | Objetivo de ciclo de vida y plan de proyecto | It0, con visión, casos de uso y plan |
| Elaboración | Línea base de la arquitectura | Los CU que crean las entidades centrales (Paciente, Tipo de prueba y protocolo, Solicitud y prueba) y los adaptadores: It1 a It3 |
| Construcción | Capacidad operacional inicial | El resto de casos de uso: It4 a It12 |
| Transición | Entrega del producto final | ItN: integración, despliegue y manual |


| It. | Fase | Caso de uso (prioridad) | R | A | D | I | P | Horas | Días | Coste (€) |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Inicio | Visión, casos de uso y plan | — | — | — | — | — | — | 5 | 1.000 |
| 1 | Elaboración | **Pacientes (1)**<br>CU22 Dar de alta a pacientes<br>CU23 Modificar los datos del paciente<br>CU24 Dar de baja a pacientes | 4 | 6 | 10 | 16 | 6 | 42 | 2 | 1.050 |
| 2 | Elaboración | **Pruebas y protocolos (2)**<br>CU33 Gestionar los tipos de pruebas diagnósticas<br>CU34 Gestionar los protocolos de pruebas | 3 | 4 | 7 | 12 | 4 | 30 | 1 | 750 |
| 3 | Elaboración | **Prescripción y solicitudes (3)**<br>CU11 Prescribir pruebas diagnósticas<br>CU12 Prescribir pruebas de seguimiento<br>CU13 Gestionar solicitudes | 4 | 6 | 9 | 15 | 6 | 40 | 2 | 1.000 |
| 4 | Construcción | **Horarios y agendas (4)**<br>CU35 Configurar los horarios del servicio<br>CU14 Gestionar agendas de realización<br>CU26 Gestionar la agenda médica diaria<br>CU29 Gestionar huecos de agenda | 4 | 6 | 10 | 17 | 7 | 44 | 2 | 1.100 |
| 5 | Construcción | **Citas desde administración (5)**<br>CU25 Gestionar las citas de un paciente<br>CU36 Configurar las políticas de citación | 2 | 3 | 6 | 9 | 4 | 24 | 1 | 600 |
| 6 | Construcción | **Listas de espera y prioridades (6)**<br>CU27 Gestionar listas de espera<br>CU28 Gestionar prioridades<br>CU37 Configurar las reglas de prioridad | 3 | 4 | 7 | 12 | 4 | 30 | 1 | 750 |
| 7 | Construcción | **Citas del paciente (7)**<br>CU01 Consultar cita<br>CU02 Confirmar cita<br>CU03 Cambiar cita<br>CU04 Cancelar cita | 4 | 6 | 9 | 15 | 6 | 40 | 2 | 1.000 |
| 8 | Construcción | **Realización de pruebas (8)**<br>CU19 Marcar una prueba como realizada<br>CU20 Registrar incidencias en una prueba<br>CU17 Consultar imágenes de pruebas<br>CU18 Crear imágenes de pruebas | 4 | 5 | 9 | 16 | 6 | 40 | 2 | 1.000 |
| 9 | Construcción | **Informes de paciente (9)**<br>CU15 Crear informes de paciente<br>CU16 Consultar informes de pacientes | 2 | 3 | 4 | 8 | 3 | 20 | 1 | 500 |
| 10 | Construcción | **Seguimiento y comunicación del paciente (10)**<br>CU05 Consultar notificaciones<br>CU06 Consultar historial de pruebas<br>CU07 Comunicar incidencias<br>CU08 Hacer encuesta de satisfacción<br>CU09 Ver pruebas de seguimiento<br>CU10 Ver revisiones periódicas | 4 | 5 | 7 | 14 | 6 | 36 | 2 | 900 |
| 11 | Construcción | **Informes y estadísticas (11)**<br>CU21 Consultar estadísticas de solicitudes<br>CU30 Generar informes de ocupación de agendas<br>CU31 Generar informes de tiempos de espera<br>CU32 Generar informes de cancelaciones de citas<br>CU43 Generar estadísticas globales del sistema<br>CU44 Generar reportes de uso | 4 | 6 | 8 | 16 | 6 | 40 | 2 | 1.000 |
| 12 | Construcción | **Seguridad e integraciones (12)**<br>CU38 Gestionar roles<br>CU39 Gestionar permisos<br>CU40 Auditar las actividades de los usuarios<br>CU41 Auditar los accesos a datos clínicos<br>CU42 Configurar otros sistemas hospitalarios | 4 | 6 | 9 | 15 | 6 | 40 | 2 | 1.000 |
| N | Transición | Integración, despliegue y manual | — | — | — | — | — | — | 5 | 2.000 |
| | **Total** | | | | | | | **426** | **30** | **13.650** |