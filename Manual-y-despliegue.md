# Manual de instalación, despliegue y uso


El sistema tiene dos programas:
- el **servidor**, que guarda los datos en memoria y atiende las peticiones HTTP/JSON;
- el **cliente**, con las pantallas Swing de cada caso de uso, que se conectan al servidor.

## 1. Requisitos

| Necesitas | Versión | Para qué |
|---|---|---|
| JDK | 21 | Compilar y ejecutar |
| Maven | 3.9 o superior | Compilar, probar y descargar Gson y JUnit |
| Git | cualquiera | Descargar el código |
| Pantalla | — | Las ventanas del cliente (en Linux sin pantalla, usar `xvfb-run`) |

## 2. Descargar y compilar

```
git clone https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04.git
cd ISO26-ISO2-3C1.04
git checkout v1.0.0
mvn clean verify
```

`mvn clean verify` compila los dos módulos, ejecuta las pruebas y comprueba que la cobertura de líneas sea al menos del 75 %. Si termina con `BUILD SUCCESS`, las clases quedan en `servidor/target/classes` y `cliente/target/classes`.

> **Aviso:** JaCoCo falla si la ruta de la carpeta tiene caracteres como `º`. En ese caso, clona el proyecto en una ruta sin acentos ni símbolos.

Los dos módulos usan **Gson**, que Maven descarga en el repositorio local. Para ejecutarlos hay que añadirlo al classpath. En Windows (PowerShell):

```
$GSON = "$env:USERPROFILE\.m2\repository\com\google\code\gson\gson\2.11.0\gson-2.11.0.jar"
```

En Linux o macOS:

```
GSON=~/.m2/repository/com/google/code/gson/gson/2.11.0/gson-2.11.0.jar
```

En Linux y macOS, en los comandos siguientes el separador del classpath es `:` en lugar de `;`.

## 3. Arrancar el servidor

```
java -cp "servidor/target/classes;$GSON" paciente.Servidor 8080 --demo
```

- **Primer argumento:** el puerto. Por defecto es 8080.
- **`--demo`:** carga datos de demostración:
  - un tipo de prueba;
  - una agenda del médico 1;
  - el paciente `paciente-demo` (id 1);
  - una cita y una notificación de ese paciente.

  Sin `--demo` el servidor arranca vacío.
- **Al arrancar,** el servidor escribe `Servidor escuchando en http://localhost:8080` y la lista de rutas. También pone en marcha los dos temporizadores:
  - **CU49:** recordatorios de cita, cada hora;
  - **CU50:** necesidades de citas periódicas, cada día.
- **Datos:** se guardan **en memoria** (D-024). Al parar el servidor (Ctrl+C) se pierden.

Comprobación rápida, con el servidor arrancado con `--demo`:

```
curl -H "X-Usuario: paciente-demo" -H "X-Rol: PACIENTE" "http://localhost:8080/citas?pacienteId=1"
```

Devuelve la cita de demostración. Sin las cabeceras, el servidor responde **403**.

## 4. Arrancar el cliente

**Cómo se arranca.** Cada caso de uso (o grupo de casos de uso) tiene su propia ventana, que se lanza con su clase `main`:

```
java -cp "cliente/target/classes;$GSON" <clase> <argumentos>
```

**Identidad y roles.** La identidad del usuario se manda al servidor en las cabeceras `X-Usuario` y `X-Rol` (D-023). No hay inicio de sesión: cada ventana usa el rol de su actor. Por ejemplo, abrir la ventana de un médico es entrar como `MEDICO`.

**Argumentos.** Hay dos formas, según la ventana. La columna «Argumentos» de las tablas dice cuál usa cada una:
- **A:** `[url] [usuario]`.
  - `url` es la dirección del servidor, por defecto `http://localhost:8080`.
  - `usuario` es el nombre del usuario, por defecto el usuario del sistema operativo.
  - Las ventanas del paciente piden su usuario. Con `--demo` es `paciente-demo`.
- **B:** `[ROL] [url]`.
  - El rol va primero (`MEDICO`, `PACIENTE`…), y con un rol que no es el del actor, la ventana avisa de que no tiene permiso.
  - **Sin `url`, la ventana usa datos simulados**, sin servidor.

### Paciente

| Casos de uso | Clase | Argumentos |
|---|---|---|
| CU01 a CU04 Mis citas | `cita.AppCitasPaciente` | A |
| CU05 Mis notificaciones | `notificacion.AppNotificacionesPaciente` | A |
| CU06 Mi historial de pruebas | `cita.AppHistorialPruebas` | A |
| CU07 Comunicar incidencias | `incidencia.AppComunicarIncidencia` | A |
| CU08 Encuesta de satisfacción | `encuesta.AppEncuestaSatisfaccion` | A |
| CU09 Mis pruebas de seguimiento | `solicitud.AppPruebasSeguimiento` | A |
| CU10 Mis revisiones periódicas | `solicitud.AppRevisionesPeriodicas` | A |

### Médico

| Casos de uso | Clase | Argumentos |
|---|---|---|
| CU11 y CU12 Prescribir pruebas | `solicitud.PantallaPrescribirPrueba` | B (con `url` por defecto) |
| CU13 Gestionar solicitudes | `solicitud.PantallaGestionSolicitudes` | B |
| CU14, CU19 y CU20 Agendas de realización, marcar la prueba como realizada e incidencias de la prueba | `agenda.AppAgendasRealizacion` | `[url] [idMédico]` |
| CU15 Crear informes | `informe.PantallaCrearInforme` | B |
| CU16 Consultar informes | `informe.PantallaConsultarInformes` | B |
| CU17 Consultar imágenes | `imagen.AppConsultarImagenes` | A, más `[idMédico]` |
| CU17 y CU18 Gestión de imágenes | `imagen.AppCrearImagenes` | A, más `[idMédico]` |
| CU21 Estadísticas de solicitudes | `solicitud.AppEstadisticasSolicitudes` | `[url]` o `--simulado` |

### Personal administrativo

| Casos de uso | Clase | Argumentos |
|---|---|---|
| CU22 Alta de pacientes | `paciente.PantallaAltaPaciente` | B (con `url` por defecto) |
| CU23 y CU24 Modificar y dar de baja | `paciente.PantallaModificarPaciente` | B (con `url` por defecto) |
| CU25 Citas de un paciente | `cita.AppGestionCitas` | `[url]` |
| CU26 Agenda médica diaria | `agenda.AppAgendasMedicas` | `[url]` |
| CU27 Lista de espera | `solicitud.AppListaEspera` | `[url]` |
| CU28 Prioridades | `solicitud.PantallaGestionPrioridades` | B |
| CU29 Huecos de agenda | `agenda.AppHuecosAgenda` | `[url]` |
| CU30 Ocupación de agendas | `reporte.AppOcupacionAgendas` | `[url]` o `--simulado` |
| CU31 Tiempos de espera | `reporte.AppTiemposEspera` | `[url]` o `--simulado` |
| CU32 Cancelaciones de citas | `reporte.AppCancelaciones` | `[url]` |

### Administrador

| Casos de uso | Clase | Argumentos |
|---|---|---|
| CU33 Tipos de pruebas | `tipoprueba.AppTiposPrueba` | `[url]` |
| CU34 Protocolos de pruebas | `protocolo.PantallaProtocolosPrueba` | `[url]` |
| CU35 Horarios del servicio | `agenda.AppHorarioServicio` | `[url]` |
| CU36 Políticas de citación | `cita.AppPoliticasCita` | `[url]` |
| CU37 Reglas de prioridad | `solicitud.AppReglasPrioridad` | `[url]` |
| CU38 Roles | `rol.AppRoles` | `[url]` |
| CU39 Permisos | `permiso.PantallaGestionPermisos` | B |
| CU40 Auditoría de actividades | `auditoria.PantallaAuditoriaActividades` | B |
| CU41 Auditoría de accesos clínicos | `auditoria.AppAuditoriaAccesos` | `[url]` |
| CU42 Sistemas hospitalarios | `integracion.AppSistemasHospitalarios` | `[url]` |
| CU43 Estadísticas globales | `reporte.AppEstadisticasGlobales` | `[url]` |
| CU44 Reportes de uso | `reporte.AppReportesUso` | `[url]` |

**Datos para CU25.** `--demo` no crea solicitudes pendientes de citación ni huecos libres. Antes de dar una cita hay que prescribir una prueba (CU11) y crear un hueco (CU29).

**Sin ventana.** Los casos de uso **CU45 a CU50** no tienen ventana:
- **CU45 a CU48** son intercambios con sistemas externos (SSO, HCE, admisión y RIS) y se usan por sus rutas HTTP del servidor.
- **CU49 y CU50** los ejecutan los temporizadores del servidor.

**Ejemplo con el servidor en marcha con `--demo`:**

```
java -cp "cliente/target/classes;$GSON" cita.AppCitasPaciente http://localhost:8080 paciente-demo
java -cp "cliente/target/classes;$GSON" informe.PantallaCrearInforme MEDICO http://localhost:8080
```

## 5. Despliegue

- **En un solo equipo:** se arranca el servidor y, en otra terminal, las ventanas del cliente con la `url` por defecto.
- **En red:** el servidor se arranca en una máquina accesible y cada cliente recibe su dirección como `url`, por ejemplo `http://192.168.1.20:8080`. El puerto tiene que estar abierto en el cortafuegos.
- **Sistemas externos (CU42 a CU48):** las direcciones de HCE, RIS, admisión y SSO se configuran como administrador en el catálogo de sistemas hospitalarios (CU42). En esta versión son integraciones de prueba (D-074).
- **Limitaciones de esta versión:**
  - los datos se pierden al parar el servidor (memoria, D-024);
  - la identidad se manda en cabeceras sin contraseña (D-023);

## 6. Problemas frecuentes

| Problema | Solución |
|---|---|
| `ClassNotFoundException: com.google.gson…` | Falta Gson en el classpath. Revisa la variable `GSON` del apartado 2 |
| `Address already in use` al arrancar el servidor | El puerto está ocupado. Usa otro: `paciente.Servidor 8081 --demo` |
| La ventana muestra «No se pudo conectar con el servidor» | El servidor no está arrancado o la `url` es otra |
| La ventana avisa de que no tiene permiso (o el servidor responde 403) | El rol de la ventana no es el del actor del caso de uso |
| `mvn verify` falla en JaCoCo | La ruta tiene caracteres especiales. Mueve el proyecto a otra carpeta |
