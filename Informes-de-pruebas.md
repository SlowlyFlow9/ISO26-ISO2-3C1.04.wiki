# Informes de pruebas

Resultados de las pruebas automáticas y de la cobertura del proyecto. Cada dato sale del informe de **Surefire** (pruebas) y de **JaCoCo** (cobertura de líneas) que genera `mvn clean verify`.

Generada el 30/11/2026 sobre el commit `3aadb8e` de la rama `develop`.

## Resumen

| Módulo | Clases de prueba | Pruebas | Fallos | Errores | Omitidas | Tiempo (s) | Cobertura de líneas | Umbral del 75 % |
|---|---|---|---|---|---|---|---|---|
| servidor | 58 | 770 | 0 | 0 | 0 | 1 | 3044 de 3381 (90.0 %) | Cumple |
| cliente | 96 | 899 | 0 | 0 | 0 | 22 | 5759 de 6871 (83.8 %) | Cumple |
| **Proyecto** | 154 | **1669** | **0** | **0** | **0** | | **8803 de 10252 (85.9 %)** | |

El umbral de cobertura (líneas ≥ 75 %) lo exige la construcción de Maven: si un módulo no lo cumple, `mvn verify` falla.

## Resultados por paquete funcional

| Paquete | Pruebas servidor | Cobertura servidor | Pruebas cliente | Cobertura cliente |
|---|---|---|---|---|
| `agenda` | 81 | 89.9 % | 74 | 66.2 % |
| `cita` | 222 | 91.9 % | 256 | 84.2 % |
| `imagen` | 109 | 98.3 % | 98 | 85.5 % |
| `incidencia` | 29 | 94.5 % | 21 | 75.3 % |
| `notificacion` | 12 | 94.0 % | 14 | 80.0 % |
| `paciente` | 101 | 62.3 % | 124 | 96.6 % |
| `protocolo` | 25 | 89.8 % | 32 | 66.6 % |
| `solicitud` | 177 | 94.8 % | 225 | 92.9 % |
| `tipoprueba` | 14 | 94.6 % | 55 | 97.5 % |

El paquete de una prueba es el mismo que el del código que prueba.

## Pruebas por tipo

Clasificadas por el nombre de la clase de prueba.

| Tipo | Servidor | Cliente |
|---|---|---|
| Comunicación HTTP | 225 | 239 |
| Interfaz Swing | 0 | 270 |
| Repositorios | 48 | 0 |
| Servicios y modelo | 465 | 271 |
| Validación de formato | 32 | 119 |

## Clases por debajo del umbral

| Módulo | Clase | Líneas cubiertas |
|---|---|---|
| servidor | `paciente.Servidor` | 0 de 115 (0.0 %) |
| servidor | `solicitud.DatosReglaPrioridad` | 10 de 16 (62.5 %) |
| servidor | `protocolo.ProtocoloPrueba` | 30 de 41 (73.2 %) |
| cliente | `agenda.AppAgendasRealizacion` | 0 de 27 (0.0 %) |
| cliente | `agenda.AppHuecosAgenda` | 0 de 15 (0.0 %) |
| cliente | `agenda.PantallaAgendasMedicas` | 0 de 121 (0.0 %) |
| cliente | `cita.AppCitasPaciente` | 0 de 17 (0.0 %) |
| cliente | `cita.AppGestionCitas` | 0 de 36 (0.0 %) |
| cliente | `cita.AppHistorialPruebas` | 0 de 17 (0.0 %) |
| cliente | `cita.AppPoliticasCita` | 0 de 15 (0.0 %) |
| cliente | `imagen.AppConsultarImagenes` | 0 de 21 (0.0 %) |
| cliente | `imagen.AppCrearImagenes` | 0 de 24 (0.0 %) |
| cliente | `incidencia.AppComunicarIncidencia` | 0 de 18 (0.0 %) |
| cliente | `notificacion.AppNotificacionesPaciente` | 0 de 17 (0.0 %) |
| cliente | `solicitud.AppListaEspera` | 0 de 14 (0.0 %) |
| cliente | `solicitud.AppReglasPrioridad` | 0 de 14 (0.0 %) |
| cliente | `protocolo.PantallaProtocolosPrueba` | 106 de 223 (47.5 %) |
| cliente | `agenda.PantallaAgendasRealizacion` | 61 de 117 (52.1 %) |
| cliente | `agenda.PantallaHuecosAgenda` | 93 de 173 (53.8 %) |
| cliente | `agenda.IntervaloHorario` | 8 de 12 (66.7 %) |
| cliente | `agenda.HorarioServicioServiceHttp` | 53 de 72 (73.6 %) |
| cliente | `cita.PantallaIncidenciasCita` | 66 de 89 (74.2 %) |
| cliente | `cita.PoliticaCitaServiceHttp` | 53 de 71 (74.6 %) |

Las clases `App…` y `Servidor` son los puntos de arranque (`main`): las pruebas automáticas no los ejecutan. El resto son pantallas o clases sin pruebas suficientes, y conviene cubrirlas antes de la evaluación de calidad.

## Dónde ver los informes
- **En la construcción local:** tras `mvn clean verify`, las pruebas están en `servidor/target/surefire-reports` y `cliente/target/surefire-reports`, y la cobertura en `servidor/target/site/jacoco/index.html` y `cliente/target/site/jacoco/index.html`.
- **En GitHub:** cada PR ejecuta el CI (job `build`) y guarda los dos informes como artefacto `informes` en la página de la ejecución, en la pestaña [Actions](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/actions).
- **Por requisito:** [Trazabilidad y calidad](Trazabilidad-y-calidad) indica qué pruebas verifican cada requisito y su cobertura.

## Pendiente
- La **evaluación de calidad del producto final** (ISO/IEC 25040, iteración ItQ) está pendiente. Estos informes son la base de su paso 4, «llevar a cabo la evaluación» ([Planificación](Planificacion)).
- Los segundos ejercicios de testing (ver [Testing](Testing)) tienen sus propios repositorios y sus propios informes, que no se incluyen aquí.
