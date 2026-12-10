# Análisis y diseño

Para los **10 casos de uso principales**, un diagrama de clases de **análisis** y un diagrama de secuencia de **diseño**. Los diagramas de casos de uso están en [Diagramas por caso de uso](Diagramas-de-casos-de-uso).

Se han elegido los casos de uso que recorren el proceso principal del servicio y que están implementados de extremo a extremo (pantalla, HTTP y servidor):

| Orden en el proceso | Caso de uso | Actor |
|:--:|---|---|
| 1 | [CU22 Dar de alta a pacientes](#cu22-dar-de-alta-a-pacientes) | Personal administrativo |
| 2 | [CU11 Prescribir pruebas diagnósticas](#cu11-prescribir-pruebas-diagnósticas) | Médico |
| 3 | [CU13 Gestionar solicitudes](#cu13-gestionar-solicitudes) | Médico |
| 4 | [CU14 Gestionar agendas de realización](#cu14-gestionar-agendas-de-realización) | Médico |
| 5 | [CU29 Gestionar huecos de agenda](#cu29-gestionar-huecos-de-agenda) | Personal administrativo |
| 6 | [CU02 Confirmar cita](#cu02-confirmar-cita) | Paciente |
| 7 | [CU03 Cambiar cita](#cu03-cambiar-cita) | Paciente |
| 8 | [CU19 Marcar una prueba como realizada](#cu19-marcar-una-prueba-como-realizada) | Médico |
| 9 | [CU18 Crear imágenes de pruebas](#cu18-crear-imágenes-de-pruebas) | Médico |
| 10 | [CU15 Crear informes de paciente](#cu15-crear-informes-de-paciente) | Médico |

**Cómo leerlos**

- **Análisis:** clases conceptuales con su estereotipo: `boundary` (interacción con el actor), `control` (lógica del caso de uso) y `entity` (información que se conserva). No dependen de la tecnología.
- **Diseño:** clases reales del código. La pantalla Swing llama al servicio HTTP del cliente, que envía la petición JSON al servidor ([D-022](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/DECISIONS.md)); el servicio del servidor aplica las reglas y usa los repositorios en memoria. No se dibujan los filtros de auditoría.

---

## CU22 Dar de alta a pacientes

### Análisis

```mermaid
classDiagram
  class InterfazAltaPaciente {
    <<boundary>>
    introducirDatos()
    mostrarResultado()
  }
  class GestorPacientes {
    <<control>>
    darDeAlta()
    comprobarDuplicado()
  }
  class Paciente {
    <<entity>>
    nombre
    apellidos
    dni
    fechaNacimiento
    telefono
    tarjetaSanitaria
    fechaAlta
    activo
  }
  InterfazAltaPaciente --> GestorPacientes
  GestorPacientes --> "*" Paciente : registra
```

### Diseño

```mermaid
sequenceDiagram
  actor A as Personal administrativo
  participant P as PantallaAltaPaciente
  participant C as PacientesServiceHttp
  participant H as PacientesServidorHttp
  participant S as PacientesServiceImpl
  participant R as PacientesRepositorio
  A->>P: rellena los datos y guarda
  P->>P: ValidadorPaciente.validar(p)
  P->>C: crear(usuario, p)
  C->>H: POST /pacientes
  H->>S: crear(usuario, datos)
  S->>S: exigir rol y validar(datos)
  S->>R: buscarPorDni(dni)
  S->>R: buscarPorTarjeta(tarjeta)
  alt DNI o tarjeta ya registrados
    S-->>H: PacienteDuplicadoException
    H-->>C: 409
    C-->>P: PacienteDuplicadoException
    P-->>A: avisa del duplicado
  else datos correctos
    S->>R: guardar(paciente)
    R-->>S: paciente con id
    S-->>H: paciente
    H-->>C: 201
    C-->>P: paciente registrado
    P-->>A: confirma el alta
  end
```

---

## CU11 Prescribir pruebas diagnósticas

### Análisis

```mermaid
classDiagram
  class InterfazPrescripcion {
    <<boundary>>
    elegirPrueba()
    introducirDatosClinicos()
  }
  class GestorSolicitudes {
    <<control>>
    prescribir()
    comprobarPacienteYPrueba()
  }
  class Paciente {
    <<entity>>
    activo
  }
  class TipoPrueba {
    <<entity>>
    nombre
    activo
  }
  class SolicitudPrueba {
    <<entity>>
    indicacionClinica
    justificacion
    prioridad
    fechaSolicitud
    estado
  }
  InterfazPrescripcion --> GestorSolicitudes
  GestorSolicitudes --> SolicitudPrueba : crea
  SolicitudPrueba "*" --> "1" Paciente
  SolicitudPrueba "*" --> "1" TipoPrueba
```

### Diseño

```mermaid
sequenceDiagram
  actor M as Médico
  participant P as PantallaPrescribirPrueba
  participant C as SolicitudesServiceHttp
  participant H as SolicitudesServidorHttp
  participant S as SolicitudesServiceImpl
  participant RP as PacientesRepositorio
  participant RT as RepositorioTiposPrueba
  participant RS as SolicitudesRepositorio
  P->>C: consultarTiposPrueba(medico)
  C->>H: GET /solicitudes/tipos
  H-->>C: tipos de prueba
  M->>P: elige prueba y escribe los datos
  P->>C: crearSolicitud(medico, datos)
  C->>H: POST /solicitudes
  H->>S: crearSolicitud(usuario, datos)
  S->>S: exigir rol médico y validar datos
  S->>RP: buscarPorId(pacienteId)
  S->>RT: buscarPorId(tipoPruebaId)
  alt paciente o tipo inexistente
    S-->>H: NoSuchElementException
    H-->>C: 404
  else paciente o tipo dado de baja
    S-->>H: IllegalArgumentException
    H-->>C: 400
  else datos correctos
    S->>RS: guardar(solicitud)
    RS-->>S: solicitud con id
    H-->>C: 201
    C-->>P: solicitud creada
    P-->>M: confirma la prescripción
  end
```

---

## CU13 Gestionar solicitudes

### Análisis

```mermaid
classDiagram
  class InterfazGestionSolicitudes {
    <<boundary>>
    buscar()
    modificar()
    anular()
  }
  class GestorSolicitudes {
    <<control>>
    consultar()
    modificar()
    anular()
    comprobarQueEsGestionable()
  }
  class SolicitudPrueba {
    <<entity>>
    indicacionClinica
    justificacion
    prioridad
    estado
    motivoAnulacion
    fechaAnulacion
  }
  InterfazGestionSolicitudes --> GestorSolicitudes
  GestorSolicitudes --> "*" SolicitudPrueba : gestiona
```

### Diseño

```mermaid
sequenceDiagram
  actor M as Médico
  participant P as PantallaGestionSolicitudes
  participant C as SolicitudesServiceHttp
  participant H as SolicitudesServidorHttp
  participant S as SolicitudesServiceImpl
  participant R as SolicitudesRepositorio
  M->>P: busca sus solicitudes
  P->>C: consultarSolicitudes(medico, filtro)
  C->>H: GET /solicitudes
  H->>S: consultarSolicitudes(usuario, filtro)
  S-->>H: solicitudes
  H-->>C: 200
  M->>P: anula una solicitud con un motivo
  P->>C: anularSolicitud(medico, id, motivo)
  C->>H: POST /solicitudes/{id}/anulacion
  H->>S: anularSolicitud(usuario, id, motivo)
  S->>R: buscar la solicitud gestionable
  alt no se puede gestionar
    S-->>H: SolicitudNoGestionableException
    H-->>C: 409
    C-->>P: error
  else pendiente de citación
    S->>R: guardar(solicitud anulada)
    H-->>C: 200
    C-->>P: solicitud anulada
    P-->>M: actualiza la lista
  end
  Note over P,S: Modificar sigue el mismo camino con PUT /solicitudes/{id}
```

---

## CU14 Gestionar agendas de realización

### Análisis

```mermaid
classDiagram
  class InterfazAgendas {
    <<boundary>>
    crear()
    modificar()
    eliminar()
  }
  class GestorAgendas {
    <<control>>
    crearAgenda()
    validarHorario()
  }
  class AgendaMedica {
    <<entity>>
    medico
    fecha
    horaInicio
    horaFin
    observaciones
    activa
  }
  InterfazAgendas --> GestorAgendas
  GestorAgendas --> "*" AgendaMedica : mantiene
```

### Diseño

```mermaid
sequenceDiagram
  actor M as Médico
  participant P as PantallaAgendasRealizacion
  participant C as AgendasServiceHttp
  participant H as AgendasServidorHttp
  participant S as AgendasServiceImpl
  participant R as AgendasRepositorio
  M->>P: indica fecha y horario
  P->>P: ValidadorAgendaMedica.validar(agenda)
  P->>C: crearPropia(usuario, agenda)
  C->>H: POST /agendas-realizacion
  H->>S: crearPropia(usuario, datos)
  S->>S: exigirIdentidadMedico(usuario)
  S->>S: asigna el médico y validar(agenda)
  alt datos no válidos
    S-->>H: DatosAgendaInvalidosException
    H-->>C: 400
    C-->>P: error
  else agenda correcta
    S->>R: guardar(agenda)
    R-->>S: agenda con id
    H-->>C: 201
    C-->>P: agenda creada
    P-->>M: actualiza la lista
  end
```

---

## CU29 Gestionar huecos de agenda

### Análisis

```mermaid
classDiagram
  class InterfazHuecos {
    <<boundary>>
    crear()
    bloquear()
    liberar()
  }
  class GestorHuecos {
    <<control>>
    crearHueco()
    comprobarSolapamiento()
  }
  class AgendaMedica {
    <<entity>>
    fecha
    horaInicio
    horaFin
    activa
  }
  class HuecoAgenda {
    <<entity>>
    horaInicio
    horaFin
    bloqueado
  }
  InterfazHuecos --> GestorHuecos
  GestorHuecos --> HuecoAgenda : mantiene
  AgendaMedica "1" *-- "*" HuecoAgenda
```

### Diseño

```mermaid
sequenceDiagram
  actor A as Personal administrativo
  participant P as PantallaHuecosAgenda
  participant C as HuecosAgendaServiceHttp
  participant H as HuecosAgendaServidorHttp
  participant S as HuecosAgendaServiceImpl
  participant RA as AgendasRepositorio
  participant RH as HuecosAgendaRepositorio
  A->>P: indica agenda y horario del hueco
  P->>P: ValidadorHuecoAgenda.validar(datos)
  P->>C: crear(usuario, datos)
  C->>H: POST /huecos
  H->>S: crear(usuario, datos)
  S->>S: exigir rol administrativo
  S->>RA: buscar la agenda y comprobar que está activa
  S->>RH: listarPorAgenda(agendaId)
  alt fuera de horario o solapado
    S-->>H: DatosHuecoInvalidosException
    H-->>C: 400
    C-->>P: error
  else hueco válido
    S->>RH: guardar(hueco)
    H-->>C: 201
    C-->>P: hueco creado
    P-->>A: actualiza la lista
  end
  Note over P,S: Bloquear y liberar usan POST /huecos/{id}/bloquear y /liberar
```

---

## CU02 Confirmar cita

### Análisis

```mermaid
classDiagram
  class InterfazCitasPaciente {
    <<boundary>>
    verCitas()
    confirmar()
  }
  class GestorCitasPaciente {
    <<control>>
    comprobarPropietario()
    confirmarCita()
  }
  class Paciente {
    <<entity>>
  }
  class Cita {
    <<entity>>
    fechaHora
    estado
  }
  InterfazCitasPaciente --> GestorCitasPaciente
  GestorCitasPaciente --> Cita : confirma
  Paciente "1" --> "*" Cita
```

### Diseño

```mermaid
sequenceDiagram
  actor U as Paciente
  participant P as PantallaCitasPaciente
  participant C as CitasServiceHttp
  participant H as CitasServidorHttp
  participant S as CitasServiceImpl
  participant I as IdentidadPaciente
  participant R as CitasRepositorio
  U->>P: selecciona una cita y confirma
  P->>C: confirmarMiCita(usuario, citaId)
  C->>H: POST /citas/{id}/confirmar
  H->>S: confirmarMiCita(usuario, citaId)
  S->>I: obtenerPacienteId(usuario)
  S->>R: buscarPorId(citaId)
  alt no existe o es de otro paciente
    S-->>H: CitaNoEncontradaException
    H-->>C: 404
  else la cita no está programada
    S-->>H: CitaNoConfirmableException
    H-->>C: 409
  else cita programada
    S->>R: guardar(cita CONFIRMADA)
    H-->>C: 200
    C-->>P: cita confirmada
    P-->>U: muestra el nuevo estado
  end
```

---

## CU03 Cambiar cita

### Análisis

```mermaid
classDiagram
  class InterfazCitasPaciente {
    <<boundary>>
    verHuecosLibres()
    cambiar()
  }
  class GestorCitasPaciente {
    <<control>>
    comprobarPolitica()
    cambiarCita()
  }
  class Cita {
    <<entity>>
    fechaHora
    estado
  }
  class HuecoAgenda {
    <<entity>>
    horaInicio
    horaFin
    bloqueado
  }
  class PoliticaCita {
    <<entity>>
  }
  InterfazCitasPaciente --> GestorCitasPaciente
  GestorCitasPaciente --> Cita : reprograma
  GestorCitasPaciente ..> PoliticaCita : consulta
  Cita "0..1" --> "0..1" HuecoAgenda : ocupa
```

### Diseño

```mermaid
sequenceDiagram
  actor U as Paciente
  participant P as PantallaCitasPaciente
  participant C as CitasServiceHttp
  participant H as CitasServidorHttp
  participant S as CitasServiceImpl
  participant AD as CitasAdministracionServiceImpl
  participant R as CitasRepositorio
  P->>C: listarHuecosLibres(usuario)
  C->>H: GET /citas/huecos-libres
  H-->>C: huecos libres
  U->>P: elige un hueco
  P->>C: cambiarMiCita(usuario, citaId, huecoId)
  C->>H: POST /citas/{id}/cambiar
  H->>S: cambiarMiCita(usuario, citaId, huecoId)
  S->>S: consultarMiCita(usuario, citaId)
  S->>AD: fechaHoraDeHuecoLibre(huecoId)
  alt el hueco no está libre
    AD-->>S: HuecoNoDisponibleException
    S-->>H: HuecoNoDisponibleException
    H-->>C: 409
  else hueco libre
    S->>S: exigirPoliticaDeCambio(cita, nuevaFecha)
    alt fuera de la política de citación
      S-->>H: CambioFueraDePoliticaException
      H-->>C: 409
    else cambio permitido
      S->>AD: reprogramarCita(citaId, huecoId)
      AD->>R: guardar(cita PROGRAMADA)
      H-->>C: 200
      C-->>P: cita reprogramada
      P-->>U: muestra la nueva fecha
    end
  end
```

---

## CU19 Marcar una prueba como realizada

### Análisis

```mermaid
classDiagram
  class InterfazRealizacion {
    <<boundary>>
    marcarRealizada()
  }
  class GestorRealizacion {
    <<control>>
    comprobarCitaPropia()
    marcarRealizada()
  }
  class Cita {
    <<entity>>
    fechaHora
    estado
  }
  class SolicitudPrueba {
    <<entity>>
    estado
  }
  InterfazRealizacion --> GestorRealizacion
  GestorRealizacion --> Cita : actualiza
  GestorRealizacion --> SolicitudPrueba : actualiza
  Cita "0..1" --> "0..1" SolicitudPrueba : atiende
```

### Diseño

```mermaid
sequenceDiagram
  actor M as Médico
  participant P as PantallaRealizarPrueba
  participant C as CitasRealizacionServiceHttp
  participant H as CitasServidorHttp
  participant S as CitasRealizacionServiceImpl
  participant RC as CitasRepositorio
  participant RS as SolicitudesRepositorio
  M->>P: indica la cita realizada
  P->>C: marcarRealizada(usuario, citaId)
  C->>H: POST /citas/{id}/realizar
  H->>S: marcarRealizada(usuario, citaId)
  S->>RC: buscar la cita propia del médico
  S->>RS: buscarPorId(solicitudId)
  alt cita o solicitud en un estado no permitido
    S-->>H: CitaNoRealizableException
    H-->>C: 409
    C-->>P: error
  else cita realizable
    S->>RS: guardar(solicitud REALIZADA)
    S->>RC: guardar(cita REALIZADA)
    H-->>C: 200
    C-->>P: cita realizada
    P-->>M: confirma la operación
  end
```

---

## CU18 Crear imágenes de pruebas

### Análisis

```mermaid
classDiagram
  class InterfazCrearImagen {
    <<boundary>>
    elegirFichero()
    guardar()
  }
  class GestorImagenes {
    <<control>>
    validarImagen()
    registrarImagen()
  }
  class SolicitudPrueba {
    <<entity>>
  }
  class ImagenPrueba {
    <<entity>>
    nombre
    tipoContenido
    contenido
    medico
    fechaCreacion
  }
  InterfazCrearImagen --> GestorImagenes
  GestorImagenes --> ImagenPrueba : crea
  SolicitudPrueba "1" --> "*" ImagenPrueba
```

### Diseño

```mermaid
sequenceDiagram
  actor M as Médico
  participant P as PantallaCrearImagenes
  participant C as ImagenesServiceHttp
  participant H as ImagenesServidorHttp
  participant S as ImagenesServiceImpl
  participant RS as SolicitudesRepositorio
  participant RI as ImagenesRepositorio
  M->>P: elige el fichero de imagen
  P->>P: CargadorImagen.cargar(ruta)
  M->>P: guarda
  P->>C: crear(usuario, datos)
  C->>H: POST /imagenes
  H->>S: crear(usuario, datos)
  S->>S: exigir médico identificado
  S->>S: ValidadorImagen.validar(datos)
  S->>RS: buscarPorId(solicitudId)
  alt imagen no válida
    S-->>H: DatosImagenInvalidosException
    H-->>C: 400
  else la solicitud no existe
    S-->>H: SolicitudImagenNoEncontradaException
    H-->>C: 404
  else datos correctos
    S->>RI: guardar(imagen)
    H-->>C: 201
    C-->>P: resumen de la imagen
    P-->>M: confirma el guardado
  end
```

---

## CU15 Crear informes de paciente

### Análisis

```mermaid
classDiagram
  class InterfazCrearInforme {
    <<boundary>>
    elegirPruebaPendiente()
    redactar()
  }
  class GestorInformes {
    <<control>>
    listarPendientes()
    crearInforme()
  }
  class SolicitudPrueba {
    <<entity>>
    estado
  }
  class InformePrueba {
    <<entity>>
    hallazgos
    conclusion
    recomendaciones
    realizadoPor
    fechaCreacion
  }
  InterfazCrearInforme --> GestorInformes
  GestorInformes --> InformePrueba : crea
  SolicitudPrueba "1" --> "0..1" InformePrueba
```

### Diseño

```mermaid
sequenceDiagram
  actor M as Médico
  participant P as PantallaCrearInforme
  participant C as InformesServiceHttp
  participant H as InformesServidorHttp
  participant S as InformesServiceImpl
  participant RS as SolicitudesRepositorio
  participant RI as InformesRepositorio
  P->>C: consultarPendientes(usuario)
  C->>H: GET /informes/pendientes
  H-->>C: pruebas realizadas sin informe
  M->>P: elige una prueba y redacta
  P->>P: ValidadorInforme.validar(datos)
  P->>C: crear(usuario, datos)
  C->>H: POST /informes
  H->>S: crear(usuario, datos)
  S->>RS: buscarPorId(solicitudId)
  S->>RI: buscarPorSolicitud(solicitudId)
  alt prueba no realizada o ya informada
    S-->>H: SolicitudNoInformableException
    H-->>C: 409
    C-->>P: error
  else prueba informable
    S->>RI: guardar(informe)
    H-->>C: 201
    C-->>P: informe creado
    P-->>M: confirma el guardado
  end
```
