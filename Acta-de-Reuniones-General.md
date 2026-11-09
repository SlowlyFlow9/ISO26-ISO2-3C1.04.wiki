[Decision.md](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/DECISIONS.md)

# Acta 1 : Configuración del entorno de GitHub y reparto de requisitos

*Reunión convocada por: [Fernando Izquierdo Sánchez-Guijaldo] ([Coordinador])*

**Fecha:** 08/10/2026

**Hora:** [11:30]

**Asistentes:**

- Adrián
- Aitana
- Juan
- Carlos
- Natalia
- Fernando

**Duración de la reunión:** [1,5 h]

**Detalles de la reunión:** Hemos finalizado la configuración del entorno de trabajo de GitHub y, para comprobarlo, hemos hecho un ejemplo. Después hemos repartido la especificación de requisitos:

- Pacientes: Natalia
- Médicos: Carlos y Juan
- Personal administrativo/admisión: Adrián y Aitana
- Administradores del Sistema: Aitana y Fernando

**Próxima reunión:** [15/10/2026]


# Acta 2 : Consenso de requisitos funcionales

*Reunión convocada por: [Fernando Izquierdo Sánchez-Guijaldo] ([Coordinador])*

**Fecha:** 15/10/2026

**Hora:** [11:30]

**Asistentes:**

- Natalia
- Fernando
- Adrián
- Aitana
- Carlos
- Juan

**Duración de la reunión:** [1,5 h]

**Detalles de la reunión:** Hoy hemos consensuado los requisitos funcionales del sistema, elaborados previamente por todos los miembros del equipo.

**Tareas planificadas:**

- Actualizar la tabla de requisitos definitivos dentro de la wiki.
- Hacer el diagrama de casos de uso general con Visual Paradigm, entre todos los componentes del equipo y de manera incremental.

**Próxima reunión:** [20/10/2026]

# Acta 3 : Tutoría con la profesora

*Reunión convocada por: [Carlos López Martín] ([Secretario])*

**Fecha:** 20/10/2026

**Hora:** [11:30]

**Asistentes:**

- Carlos
- Juan
- Aitana
- Natalia
- Fernando
- Adrián

**Duración de la reunión:** [1,5 h]

**Detalles de la reunión:** Hemos realizado una tutoría vía Teams con la profesora para resolver algunas de las dudas que teníamos, como la metodología de cada caso de uso o el diagrama de la parte del servidor.

**Tareas para la próxima reunión:** cada uno tiene que:

- Modificar los requisitos dentro de la wiki.
- Modificar el diagrama de casos de uso del cliente.
- Hacer el diagrama de casos de uso del servidor.

Además, hay que cambiar el formato de `DECISIONS.md`.

**Próxima reunión:** [22/10/2026]. En ella organizaremos la planificación de las iteraciones.


# Acta 4 : Planificación del proyecto y reparto de casos de uso

*Reunión convocada por: [Fernando Izquierdo Sánzhez-Guijaldo] ([Coordinador])*

**Fecha:** 22/10/2026

**Hora:** [11:30]

**Asistentes:**

- Aitana
- Juan
- Carlos
- Natalia
- Fernando
- Adrián

**Duración de la reunión:** [ 1 h]

**Detalles de la reunión:** Hemos realizado la planificación del proyecto y la hemos añadido a su apartado de la wiki. También hemos añadido la imagen del diagrama de casos de uso del cliente. Queda pendiente terminar el diagrama de casos de uso del servidor y adjuntarlo a la wiki.

**Tareas para la próxima reunión:**

- Dejar zanjado el diagrama de casos de uso del servidor.
- Empezar con las issues correspondientes, teniendo en cuenta la planificación:
  - Fernando: CU22
  - Carlos: CU23
  - Juan: CU24
  - Natalia: CU33
  - Adrián: CU34
  - Aitana: CU11

**Decisiones tomadas** (recogidas en [DECISIONS.md](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/DECISIONS.md)):

*Planificación*

- D-019: agrupar varios casos de uso en una iteración, porque no hay tiempo para una iteración por caso de uso.

*Pacientes (CU22, CU23, CU24)*

- D-005: la entidad Paciente tiene los mismos atributos en los tres casos de uso, y la baja es lógica con `activo`.
- D-006: el DNI/NIE y la tarjeta sanitaria son únicos.
- D-007: el alta de paciente no crea cuenta de acceso.
- D-010: la baja de paciente es un borrado lógico y no hay reactivación en ese caso de uso.

*Pruebas y protocolos (CU33, CU34)*

- D-008: los tipos de prueba se desactivan con baja lógica, sin borrado físico.
- D-009: el nombre del tipo de prueba es único, sin distinguir mayúsculas ni espacios sobrantes.
- D-011: cada protocolo se asocia a un tipo de prueba existente.
- D-012: los datos generales se quedan en el tipo de prueba y el protocolo guarda la información de realización.
- D-013: el cliente valida el formato y el servidor valida siempre las reglas de negocio.
- D-014: desactivar un tipo de prueba pide confirmación en un diálogo.

*Transversales y prescripción (CU11)*

- D-016: control de rol sencillo hasta la iteración 12.
- D-017: cada modificación guarda quién la hizo y cuándo.
- D-018: la solicitud de prueba es la entidad `SolicitudPrueba`, y el médico prescribe mientras administración gestiona la cita.

*Pendiente de cerrar*

- D-015: los textos de los mensajes de error de la interfaz.
- D-018: el estado inicial de la solicitud y los campos definitivos de `SolicitudPrueba`, que se concretan en la iteración 3.

**Próxima reunión:** [/mm/aaaa]
