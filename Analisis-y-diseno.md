# Análisis y diseño

Diagramas de análisis y de diseño del sistema, dibujados a partir del código de `develop`. Se pueden pasar a Visual Paradigm si se prefiere ese formato. Las decisiones que los justifican están en [DECISIONS.md](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/DECISIONS.md), y cada requisito con su código y sus pruebas en [Trazabilidad y calidad](Trazabilidad-y-calidad).

## 1. Análisis

### 1.1 Ciclo de una prueba radiológica
Flujo principal del negocio y los casos de uso que lo realizan.

```mermaid
flowchart LR
    A["Médico prescribe la prueba<br/>CU11 · CU12"] --> B["Solicitud<br/>PENDIENTE_CITACION"]
    B --> C["Administración da cita<br/>CU25"]
    C --> D["Solicitud CITADA<br/>Cita PROGRAMADA"]
    D --> E["Paciente confirma<br/>CU02"]
    D --> F["Paciente cambia<br/>CU03"]
    D --> G["Paciente cancela<br/>CU04"]
    E --> H["Cita CONFIRMADA"]
    F --> D
    G --> B
    H --> I["Médico marca la prueba realizada<br/>CU19"]
    D --> I
    I --> J["Solicitud REALIZADA<br/>Cita REALIZADA"]
    J --> K["Incidencias CU20 · Imágenes CU17 y CU18<br/>Historial del paciente CU06"]
    B --> L["Médico anula la solicitud<br/>CU13"]
    L --> M["Solicitud ANULADA"]
```

### 1.2 Modelo de dominio
Entidades del sistema. Se relacionan por identificador (`pacienteId`, `solicitudId`, `huecoId`…), no por referencia entre objetos, porque los repositorios son en memoria (D-024).

```mermaid
classDiagram
    class Paciente {
        +Long id
        +String nombre
        +String apellidos
        +String dni
        +LocalDate fechaNacimiento
        +String telefono
        +String email
        +String direccion
        +String numeroTarjetaSanitaria
        +LocalDate fechaAlta
        +boolean activo
    }
    class TipoPrueba {
        +long id
        +String nombre
        +String descripcion
        +int duracionEstimada
        +boolean requierePreparacion
        +String instruccionesPaciente
        +boolean activo
    }
    class ProtocoloPrueba {
        +Long id
        +String nombre
        +Long tipoPruebaId
        +String instruccionesRealizacion
        +boolean requiereContraste
        +boolean requiereConsentimiento
        +String requisitosSeguridad
    }
    class SolicitudPrueba {
        +long id
        +long pacienteId
        +long medicoId
        +long tipoPruebaId
        +String indicacionClinica
        +String justificacion
        +Prioridad prioridad
        +LocalDateTime fechaSolicitud
        +EstadoSolicitud estado
        +Integer intervalo
        +UnidadPeriodicidad unidad
        +Integer numeroRepeticiones
        +Long solicitudOrigenId
        +String motivoAnulacion
    }
    class Cita {
        +Long id
        +long pacienteId
        +long medicoId
        +long tipoPruebaId
        +LocalDateTime fechaHora
        +EstadoCita estado
        +Long huecoId
        +Long solicitudId
    }
    class AgendaMedica {
        +Long id
        +long medicoId
        +LocalDate fecha
        +LocalTime horaInicio
        +LocalTime horaFin
        +boolean activo
    }
    class HuecoAgenda {
        +Long id
        +long agendaId
        +LocalTime horaInicio
        +LocalTime horaFin
        +boolean bloqueado
    }
    class ReglaPrioridad {
        +long id
        +String nombre
        +int orden
        +boolean activo
    }
    class CambioPrioridad {
        +long id
        +long solicitudId
        +Prioridad prioridadAnterior
        +Prioridad prioridadNueva
        +long reglaPrioridadId
        +String motivo
        +String realizadoPor
    }
    class IncidenciaCita {
        +Long id
        +long citaId
        +long medicoId
        +LocalDateTime fechaHora
        +String descripcion
    }
    class IncidenciaPaciente {
        +Long id
        +long pacienteId
        +String descripcion
        +Long citaId
    }
    class ImagenPrueba {
        +long id
        +long solicitudId
        +String nombre
        +String tipoContenido
        +long medicoId
    }
    class Notificacion {
        +long id
        +long pacienteId
        +String titulo
        +String mensaje
        +boolean leida
    }
    class PoliticaCita {
        +Integer antelacionMinimaHoras
        +Integer antelacionMaximaDias
        +Integer cancelacionMinimaHoras
        +Integer maxCitasActivasPorPaciente
    }
    class HorarioServicio {
        +List dias
    }

    Paciente "1" --> "0..*" SolicitudPrueba
    TipoPrueba "1" --> "0..*" SolicitudPrueba
    TipoPrueba "1" --> "0..*" ProtocoloPrueba
    SolicitudPrueba "1" --> "0..*" Cita : nace de
    SolicitudPrueba "1" --> "0..*" CambioPrioridad
    ReglaPrioridad "1" --> "0..*" CambioPrioridad
    SolicitudPrueba "1" --> "0..*" ImagenPrueba
    AgendaMedica "1" --> "0..*" HuecoAgenda
    HuecoAgenda "1" --> "0..1" Cita : ocupa
    Paciente "1" --> "0..*" Cita
    Cita "1" --> "0..*" IncidenciaCita
    Paciente "1" --> "0..*" IncidenciaPaciente
    Paciente "1" --> "0..*" Notificacion
```

`PoliticaCita` y `HorarioServicio` son configuraciones únicas del sistema (CU36 y CU35), por eso no se relacionan con otras entidades.

### 1.3 Estados de la cita
Transiciones de `EstadoCita` y el caso de uso que las provoca.

```mermaid
stateDiagram-v2
    [*] --> PROGRAMADA : CU25 asignar
    PROGRAMADA --> CONFIRMADA : CU02 confirmar
    PROGRAMADA --> PROGRAMADA : CU03 y CU25 cambiar de hueco
    CONFIRMADA --> PROGRAMADA : CU03 y CU25 cambiar de hueco
    PROGRAMADA --> CANCELADA : CU04 y CU25 cancelar
    CONFIRMADA --> CANCELADA : CU04 y CU25 cancelar
    PROGRAMADA --> REALIZADA : CU19 marcar realizada
    CONFIRMADA --> REALIZADA : CU19 marcar realizada
    CANCELADA --> [*]
    REALIZADA --> [*]
```

### 1.4 Estados de la solicitud
Transiciones de `EstadoSolicitud` (D-026).

```mermaid
stateDiagram-v2
    [*] --> PENDIENTE_CITACION : CU11 y CU12 prescribir
    PENDIENTE_CITACION --> CITADA : CU25 asignar cita
    CITADA --> PENDIENTE_CITACION : cancelar la cita (CU04 y CU25)
    CITADA --> REALIZADA : CU19 marcar realizada
    PENDIENTE_CITACION --> ANULADA : CU13 anular
    ANULADA --> [*]
    REALIZADA --> [*]
```

## 2. Diseño

### 2.1 Arquitectura cliente-servidor
Comunicación HTTP con JSON (D-022). La identidad del usuario viaja en las cabeceras `X-Usuario` y `X-Rol` (D-023).

```mermaid
flowchart LR
    subgraph Cliente["Módulo cliente · Swing (D-020)"]
        P["Pantalla"] --> S["Service (interfaz)"]
        S --> SH["ServiceHttp<br/>HttpClient y Gson"]
        S -.-> SS["ServiceSimulado<br/>pruebas y demos"]
    end
    subgraph Servidor["Módulo servidor · HttpServer del JDK y Gson"]
        H["ServidorHttp<br/>rutas y códigos HTTP"] --> SV["Service (interfaz)"]
        SV --> SI["ServiceImpl<br/>reglas de negocio"]
        SI --> CA["ControlAcceso<br/>rol del solicitante (D-016)"]
        SI --> R["Repositorio (interfaz)"]
        R --> RM["RepositorioMemoria (D-024)"]
    end
    SH -- "HTTP y JSON" --> H
```

Validación de formato en el cliente y reglas de negocio en el servidor (D-013).

### 2.2 Diseño del paquete `cita` (servidor)
Los servicios del paciente reutilizan la lógica de CU25 (D-045 y D-046).

```mermaid
classDiagram
    class CitasServidorHttp {
        +registrar(HttpServer, CitasService, CitasRealizacionService, CitasIncidenciasService)
    }
    class CitasService {
        <<interface>>
        +listarMisCitas()
        +consultarMiCita()
        +confirmarMiCita()
        +cancelarMiCita()
        +listarHuecosLibres()
        +cambiarMiCita()
    }
    class CitasServiceImpl
    class CitasAdministracionService {
        <<interface>>
        +asignar()
        +reprogramar()
        +cancelar()
        +listarCitasDePaciente()
        +consultarCita()
    }
    class CitasAdministracionServiceImpl {
        ~cancelarCita()
        ~reprogramarCita()
        ~huecosLibres()
    }
    class CitasRepositorio {
        <<interface>>
    }
    class PoliticaCitaRepositorio {
        <<interface>>
    }
    class IdentidadPaciente {
        <<interface>>
    }

    CitasServidorHttp --> CitasService
    CitasService <|.. CitasServiceImpl
    CitasAdministracionService <|.. CitasAdministracionServiceImpl
    CitasServiceImpl --> CitasAdministracionServiceImpl : reutiliza
    CitasServiceImpl --> CitasRepositorio
    CitasServiceImpl --> PoliticaCitaRepositorio
    CitasServiceImpl --> IdentidadPaciente
    CitasAdministracionServiceImpl --> CitasRepositorio
```

### 2.3 Secuencia de CU04: el paciente cancela una cita

```mermaid
sequenceDiagram
    actor Paciente
    participant Pantalla as PantallaCitasPaciente
    participant Http as CitasServiceHttp
    participant Rutas as CitasServidorHttp
    participant Serv as CitasServiceImpl
    participant Adm as CitasAdministracionServiceImpl
    participant Repo as Repositorios

    Paciente->>Pantalla: pulsa "Cancelar cita" y confirma
    Pantalla->>Http: cancelarMiCita(usuario, citaId)
    Http->>Rutas: POST /citas/{id}/cancelar (X-Usuario, X-Rol)
    Rutas->>Serv: cancelarMiCita(usuario, citaId)
    Serv->>Repo: comprobar rol, vinculación y propiedad de la cita
    Serv->>Repo: leer la política de citación
    alt faltan menos horas que cancelacionMinimaHoras
        Serv-->>Rutas: CancelacionFueraDePlazoException
        Rutas-->>Http: 409 FUERA_DE_PLAZO
    else dentro de plazo
        Serv->>Adm: cancelarCita(citaId)
        Adm->>Repo: cita CANCELADA, hueco libre
        Adm->>Repo: solicitud vuelve a PENDIENTE_CITACION
        Adm-->>Serv: cita cancelada
        Serv-->>Rutas: cita cancelada
        Rutas-->>Http: 200 con la cita en JSON
    end
    Http-->>Pantalla: cita o error
    Pantalla-->>Paciente: lista actualizada o mensaje de error
```

### 2.4 Secuencia de CU03: el paciente cambia una cita

```mermaid
sequenceDiagram
    actor Paciente
    participant Pantalla as PantallaCitasPaciente
    participant Http as CitasServiceHttp
    participant Rutas as CitasServidorHttp
    participant Serv as CitasServiceImpl
    participant Adm as CitasAdministracionServiceImpl

    Paciente->>Pantalla: pulsa "Cambiar cita"
    Pantalla->>Http: listarHuecosLibres(usuario)
    Http->>Rutas: GET /citas/huecos-libres
    Rutas->>Serv: listarHuecosLibres(usuario)
    Serv->>Adm: huecosLibres()
    Serv-->>Pantalla: huecos que cumplen la política
    Paciente->>Pantalla: elige un hueco
    Pantalla->>Http: cambiarMiCita(usuario, citaId, huecoId)
    Http->>Rutas: POST /citas/{id}/cambiar con huecoId
    Rutas->>Serv: cambiarMiCita(usuario, citaId, huecoId)
    Serv->>Adm: fechaHoraDeHuecoLibre(huecoId)
    Serv->>Serv: comprobar la política de citación
    Serv->>Adm: reprogramarCita(citaId, huecoId)
    Adm-->>Serv: cita PROGRAMADA en el hueco nuevo
    Serv-->>Rutas: cita
    Rutas-->>Http: 200 con la cita en JSON
    Http-->>Pantalla: cita actualizada
    Pantalla-->>Paciente: lista actualizada
```

Los errores de las dos secuencias se traducen a códigos HTTP: 400 (datos inválidos), 403 (sin permiso), 404 (cita u hueco inexistente), 409 (estado, hueco o política que lo impiden).
