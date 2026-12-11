# Informes de pruebas

Resultados de las pruebas automáticas y de la cobertura del proyecto. Cada dato sale del informe de **Surefire** (pruebas) y de **JaCoCo** (cobertura de líneas) que genera `mvn clean verify`.

Generada el 11/12/2026 sobre el commit `2f5b2de` de la rama `develop`. Se ha construido en la rama `chore/versiones-0.14.0-snapshot`, que solo se diferencia de ese commit en las versiones de los `pom.xml`.

## Resumen

| Módulo | Clases de prueba | Pruebas | Fallos | Errores | Omitidas | Tiempo (s) | Cobertura de líneas | Umbral del 75 % |
|---|---|---|---|---|---|---|---|---|
| servidor | 107 | 1466 | 0 | 0 | 0 | 2 | 5719 de 6210 (92.1 %) | Cumple |
| cliente | 158 | 1687 | 0 | 0 | 0 | 36 | 9988 de 11262 (88.7 %) | Cumple |
| **Proyecto** | 265 | **3153** | **0** | **0** | **0** | | **15707 de 17472 (89.9 %)** | |

El umbral de cobertura (líneas ≥ 75 %) lo exige la construcción de Maven: si un módulo no lo cumple, `mvn verify` falla.

## Resultados por paquete funcional

| Paquete | Pruebas servidor | Cobertura servidor | Pruebas cliente | Cobertura cliente |
|---|---|---|---|---|
| `agenda` | 81 | 89.9 % | 111 | 85.2 % |
| `auditoria` | 99 | 95.5 % | 111 | 84.3 % |
| `cita` | 228 | 92.0 % | 256 | 84.2 % |
| `encuesta` | 61 | 98.7 % | 27 | 87.2 % |
| `imagen` | 109 | 98.3 % | 98 | 85.5 % |
| `incidencia` | 29 | 94.5 % | 21 | 75.3 % |
| `informe` | 114 | 97.1 % | 169 | 94.0 % |
| `integracion` | 112 | 94.7 % | 30 | 92.9 % |
| `notificacion` | 12 | 94.0 % | 14 | 80.0 % |
| `paciente` | 106 | 56.7 % | 124 | 96.6 % |
| `permiso` | 81 | 98.7 % | 75 | 91.6 % |
| `protocolo` | 25 | 89.8 % | 60 | 95.5 % |
| `reporte` | 142 | 98.7 % | 200 | 90.2 % |
| `rol` | 38 | 98.4 % | 53 | 92.6 % |
| `solicitud` | 215 | 93.6 % | 283 | 89.9 % |
| `tipoprueba` | 14 | 94.6 % | 55 | 97.5 % |

El paquete de una prueba es el mismo que el del código que prueba.

## Pruebas por tipo

Clasificadas por el nombre de la clase de prueba: `Validador` → validación de formato; `Repositorio` → repositorios; `Http` → comunicación HTTP; `Pantalla`, `Ui` o `App` → interfaz Swing; el resto → servicios y modelo.

| Tipo | Servidor | Cliente |
|---|---|---|
| Comunicación HTTP | 500 | 487 |
| Interfaz Swing | 0 | 511 |
| Repositorios | 106 | 0 |
| Servicios y modelo | 828 | 446 |
| Validación de formato | 32 | 243 |

## Clases por debajo del umbral

| Módulo | Clase | Líneas cubiertas |
|---|---|---|
| servidor | `paciente.Servidor` | 0 de 159 (0.0 %) |
| servidor | `solicitud.TemporizadorNecesidadesCitas` | 0 de 18 (0.0 %) |
| servidor | `tipoprueba.SinPruebasPendientes` | 0 de 2 (0.0 %) |
| servidor | `solicitud.DatosReglaPrioridad` | 10 de 16 (62.5 %) |
| servidor | `protocolo.ProtocoloPrueba` | 30 de 41 (73.2 %) |
| cliente | `agenda.AppAgendasRealizacion` | 0 de 27 (0.0 %) |
| cliente | `agenda.AppHuecosAgenda` | 0 de 15 (0.0 %) |
| cliente | `auditoria.AppAuditoriaAccesos` | 0 de 17 (0.0 %) |
| cliente | `auditoria.AuditoriaAccesosServiceSimulado` | 0 de 13 (0.0 %) |
| cliente | `cita.AppCitasPaciente` | 0 de 17 (0.0 %) |
| cliente | `cita.AppGestionCitas` | 0 de 36 (0.0 %) |
| cliente | `cita.AppHistorialPruebas` | 0 de 17 (0.0 %) |
| cliente | `cita.AppPoliticasCita` | 0 de 15 (0.0 %) |
| cliente | `encuesta.AppEncuestaSatisfaccion` | 0 de 17 (0.0 %) |
| cliente | `imagen.AppConsultarImagenes` | 0 de 21 (0.0 %) |
| cliente | `imagen.AppCrearImagenes` | 0 de 24 (0.0 %) |
| cliente | `incidencia.AppComunicarIncidencia` | 0 de 18 (0.0 %) |
| cliente | `integracion.AppSistemasHospitalarios` | 0 de 17 (0.0 %) |
| cliente | `notificacion.AppNotificacionesPaciente` | 0 de 17 (0.0 %) |
| cliente | `reporte.AppCancelaciones` | 0 de 15 (0.0 %) |
| cliente | `reporte.AppEstadisticasGlobales` | 0 de 15 (0.0 %) |
| cliente | `reporte.AppOcupacionAgendas` | 0 de 19 (0.0 %) |
| cliente | `reporte.AppReportesUso` | 0 de 17 (0.0 %) |
| cliente | `rol.AppRoles` | 0 de 17 (0.0 %) |
| cliente | `solicitud.AppEstadisticasSolicitudes` | 0 de 20 (0.0 %) |
| cliente | `solicitud.AppListaEspera` | 0 de 14 (0.0 %) |
| cliente | `solicitud.AppPruebasSeguimiento` | 0 de 17 (0.0 %) |
| cliente | `solicitud.AppReglasPrioridad` | 0 de 14 (0.0 %) |
| cliente | `solicitud.AppRevisionesPeriodicas` | 0 de 17 (0.0 %) |
| cliente | `agenda.IntervaloHorario` | 8 de 12 (66.7 %) |
| cliente | `agenda.HorarioServicioServiceHttp` | 57 de 80 (71.2 %) |
| cliente | `cita.PoliticaCitaServiceHttp` | 55 de 75 (73.3 %) |
| cliente | `cita.PantallaIncidenciasCita` | 66 de 89 (74.2 %) |
| cliente | `agenda.PantallaHuecosAgenda` | 129 de 173 (74.6 %) |

Las clases `App…` y `Servidor` son los puntos de arranque (`main`): las pruebas automáticas no los ejecutan. El resto son pantallas y clases sin pruebas suficientes, entre ellas el temporizador de CU50, y conviene cubrirlas antes de la evaluación de calidad.

## Dónde ver los informes
- **En la construcción local:** tras `mvn clean verify`, las pruebas están en `servidor/target/surefire-reports` y `cliente/target/surefire-reports`, y la cobertura en `servidor/target/site/jacoco/index.html` y `cliente/target/site/jacoco/index.html`.
- **En GitHub:** cada PR ejecuta el CI (job `build`) y guarda los dos informes como artefacto `informes` en la página de la ejecución, en la pestaña [Actions](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/actions).
- **Por requisito:** [Trazabilidad y calidad](Trazabilidad-y-calidad) indica qué pruebas verifican cada requisito y su cobertura.

## Pendiente
- La **evaluación de calidad del producto final** (ISO/IEC 25040, iteración ItQ) está pendiente. Estos informes son la base de su paso 4, «llevar a cabo la evaluación» ([Planificación](Planificacion)).
- Los segundos ejercicios de testing (ver [Testing](Testing)) tienen sus propios repositorios y sus propios informes, que no se incluyen aquí.
