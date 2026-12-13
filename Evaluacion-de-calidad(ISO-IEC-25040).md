# Evaluación de calidad del producto (ISO/IEC 25040)


**Producto evaluado:** `develop` en el commit `17ad438` (PR #341, versiones `1.0.0-SNAPSHOT`), con los 50 casos de uso implementados.
**Fecha de la medición:** 13/12/2026, con `mvn clean verify` (Java 21, JUnit 5, Surefire y JaCoCo).
**Relación con otras páginas:** [Trazabilidad y calidad](Trazabilidad-y-calidad) recoge la medida **de cada requisito** y [Informes de pruebas](Informes-de-pruebas) los informes de cada módulo. Esta página aplica los cinco pasos de ISO/IEC 25040 y da el resultado **del producto completo**.

## Paso 1. Establecer los requisitos de la evaluación

- **Propósito:** decidir si el producto final cumple el plan de calidad antes de la entrega del 15/12/2026 (release `v1.0.0`) y detectar las acciones correctivas pendientes.
- **Producto:** sistema de gestión de radiodiagnóstico e imagen médica: módulo `servidor` (servicios y rutas HTTP/JSON) y módulo `cliente` (pantallas Swing).
- **Modelo de calidad:** ISO/IEC 25010, con las tres características elegidas en la decisión D-025 y en el plan de calidad de la [Planificación](Planificacion).
- **Partes interesadas:** pacientes, médicos, personal administrativo y administradores (los cuatro roles del sistema), y la profesora como cliente del proyecto.

## Paso 2. Especificar la evaluación

| Característica | Subcaracterística | Medida | Criterio de aceptación | Fuente |
|---|---|---|---|---|
| Adecuación funcional | Completitud funcional | Requisitos (RF01 a RF50) con código y pruebas | 50 de 50 | [Trazabilidad y calidad](Trazabilidad-y-calidad) |
| Adecuación funcional | Corrección funcional | Pruebas automáticas que fallan | 0 fallos y 0 errores | Surefire (`mvn clean verify`) |
| Seguridad | Confidencialidad | Casos de uso con un actor humano cuya operación devuelve **403** a un rol no autorizado, con su prueba | Todos | Pruebas de permisos del servicio y de las rutas HTTP |
| Seguridad | Responsabilidad | Actividades y accesos a datos clínicos registrados y consultables por el administrador | CU40 y CU41 implementados y probados | Pruebas de auditoría |
| Seguridad | Autenticidad | Identidad validada contra el Sistema SSO | CU45 implementado y probado | Pruebas de `IdentidadSso` |
| Fiabilidad | Madurez | Cobertura de líneas de cada módulo | **≥ 75 %** (lo exige la construcción) | JaCoCo |
| Fiabilidad | Madurez | Cobertura de líneas de las clases de cada caso de uso | ≥ 75 % | [Trazabilidad y calidad](Trazabilidad-y-calidad) |
| Fiabilidad | Tolerancia a fallos | Un fallo de un sistema externo (HCE, RIS, admisión, SSO) no detiene el servidor y se informa con un código de error | Respuesta controlada y probada | Pruebas de `integracion` |
| Fiabilidad | Disponibilidad | Los temporizadores (CU49 y CU50) siguen funcionando aunque una ejecución falle | Sin parada del temporizador | Revisión del código y pruebas |

## Paso 3. Diseñar la evaluación

- **Medición automática:** una ejecución de `mvn clean verify` sobre `develop` limpio. Da las pruebas, los fallos y la cobertura de los dos módulos. El CI (`build`) ejecuta lo mismo en cada PR.
- **Medición por requisito:** se cruzan las PR de cada caso de uso con los informes de Surefire y JaCoCo para obtener sus pruebas y la cobertura de sus clases ([Trazabilidad y calidad](Trazabilidad-y-calidad)).
- **Revisión:** se buscan en las pruebas del servidor las comprobaciones de 403, y se revisa el código de las integraciones y de los temporizadores.
- **Prueba manual:** se arranca el servidor con datos de demostración (`--demo`) y se consulta una ruta con y sin rol.
- **Reparto:** *(pendiente de completar por el equipo: quién revisa cada característica.)*

## Paso 4. Llevar a cabo la evaluación

### Resultados globales

| Módulo | Pruebas | Fallos | Errores | Clases de prueba | Cobertura de líneas | Cobertura de ramas |
|---|---|---|---|---|---|---|
| servidor | 1.496 | 0 | 0 | 110 | **92,36 %** (5.800 / 6.280) | 86,58 % |
| cliente | 1.687 | 0 | 0 | 158 | **88,69 %** (9.988 / 11.262) | 79,68 % |
| **Total** | **3.183** | **0** | **0** | 268 | **90,00 %** (15.788 / 17.542) | — |

### Adecuación funcional

- **Completitud: cumple.** Los 50 requisitos tienen código y pruebas: 44 con servidor y cliente, y 6 solo con servidor porque su actor es un sistema externo o el temporizador (CU45 a CU50).
- **Corrección: cumple.** 3.183 pruebas, 0 fallos y 0 errores.
- **Observación:** las pantallas de CU25 (`AppGestionCitas`), CU33 (`AppTiposPrueba`) y CU34 (`PantallaProtocolosPrueba`) solo arrancan con datos simulados. Sus servicios HTTP existen y están probados, pero estas pantallas no se conectan al servidor.

### Seguridad

- **Confidencialidad: cumple.** Cada caso de uso con un actor humano exige su rol con `ControlAcceso.exigir`, y su fila de [Trazabilidad y calidad](Trazabilidad-y-calidad) registra la respuesta 403 a los demás roles. Hay comprobaciones de 403 o de `SinPermisoException` en 82 clases de prueba del servidor. En la prueba manual, `GET /citas` responde 200 con `X-Rol: PACIENTE` y **403 sin rol**.
- **Responsabilidad: cumple.** CU40 registra cada operación (usuario, rol, recurso y resultado, incluidos los intentos `DENEGADA`). CU41 registra los accesos a datos clínicos. Solo el `ADMINISTRADOR` los consulta.
- **Autenticidad: cumple, con una limitación.** CU45 valida la identidad contra el SSO. Fuera de esa operación, la identidad viaja en las cabeceras `X-Usuario` y `X-Rol` sin autenticación real (D-023), algo aceptado para el alcance del proyecto.

### Fiabilidad

- **Madurez, por módulo: cumple.** Servidor 92,36 % y cliente 88,69 %, por encima del 75 %.
- **Madurez, por caso de uso: cumple en 48 de 50.** No llegan al 75 %:
  - **CU41, cliente (71,21 %):** el lanzador `AppAuditoriaAccesos` y `AuditoriaAccesosServiceSimulado` no tienen pruebas.
  - **CU50 (73,00 %):** `TemporizadorNecesidadesCitas` no tiene pruebas.
- **Clases por debajo del 75 %:**
  - **Servidor (5):** `Servidor` y `TemporizadorNecesidadesCitas` (0 %), `SinPruebasPendientes` (0 %), `DatosReglaPrioridad` (62 %) y `ProtocoloPrueba` (73 %).
  - **Cliente (29):** 24 son los lanzadores `App…`, que las pruebas no ejecutan; el resto son `AuditoriaAccesosServiceSimulado` (0 %), `IntervaloHorario` (67 %), `HorarioServicioServiceHttp` (71 %), `PoliticaCitaServiceHttp` (73 %) y `PantallaIncidenciasCita` (74 %).
- **Tolerancia a fallos: cumple.** Los clientes HTTP de HCE, RIS y admisión tienen tiempos de espera (3 s para conectar y 5 s por petición). Si el sistema externo falla o no responde, el servidor devuelve **502** con un mensaje y sigue funcionando. Hay pruebas de estos casos en el paquete `integracion`.
- **Disponibilidad de los temporizadores: no cumple en CU50.**
  - El temporizador de CU49 captura las excepciones de cada ejecución y sigue funcionando.
  - El de CU50 (`TemporizadorNecesidadesCitas`) no las captura. Con `ScheduledExecutorService`, si una ejecución lanza una excepción, **las siguientes no se ejecutan** y el servidor deja de generar necesidades de citas sin avisar.

## Paso 5. Finalizar la evaluación

### Resultado

| Característica | Resultado | Comentario |
|---|---|---|
| Adecuación funcional | **Cumple** | 50 de 50 requisitos y 0 fallos en 3.183 pruebas |
| Seguridad | **Cumple** | 403 probado en todos los casos de uso con rol; auditoría y SSO implementados |
| Fiabilidad | **Cumple con observaciones** | Cobertura del 92 % y el 89 %; dos casos de uso por debajo del 75 % y un riesgo de parada en el temporizador de CU50 |

**Conclusión:** el producto cumple el plan de calidad para la entrega. Las acciones siguientes corrigen las observaciones de fiabilidad.

### Acciones correctivas

| # | Acción | Característica | Responsable | Estado |
|---|---|---|---|---|
| 1 | Capturar las excepciones en `TemporizadorNecesidadesCitas`, como en `TemporizadorRecordatorios`, y añadir sus pruebas | Fiabilidad | *(CU50)* | Pendiente |
| 2 | Añadir pruebas a `AuditoriaAccesosServiceSimulado` para que el cliente de CU41 supere el 75 % | Fiabilidad | *(CU41)* | Pendiente |
| 3 | Conectar al servidor las pantallas de CU25, CU33 y CU34, o documentar que solo funcionan con datos simulados | Adecuación funcional | *(equipo)* | Pendiente |
| 4 | Revisar las clases del servidor por debajo del 75 % (`DatosReglaPrioridad`, `ProtocoloPrueba`) | Fiabilidad | *(equipo)* | Pendiente |

*(Responsables y fechas pendientes de acordar en el acta final.)*
