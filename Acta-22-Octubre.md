_**Reunión 22 Octubre**_

Hemos realizado la planificación del proyecto y lo hemos añadido en su respectivo apartado de la wiki.

Personas que han asistido: Aitana, Juan, Carlos, Natalia, Fernando y Adrián.

Por otro lado, hemos añadido la imagen del diagrama de casos de uso del cliente. A falta de terminar el diagrama de casos de uso del servidor y por tanto, adjuntarlo en la wiki.
Para la siguiente reunión tenemos que:
- Dejar zanjado el diagrama de casos de uso del servidor
- Empezar con las issues correspondientes teniendo en cuenta la planificación:
    - Fernando --> CU22
    - Carlos --> CU23
    - Juan --> CU24
    - Natalia --> CU33
    - Adrian --> CU34
    - Aitana --> CU11

**Decisiones tomadas** (recogidas en [DECISIONS.md](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/DECISIONS.md))

Planificación
- D-019: agrupar varios casos de uso en una iteración, porque no hay tiempo para una iteración por caso de uso.

Pacientes (CU22, CU23, CU24)
- D-005: la entidad Paciente tiene los mismos atributos en los tres casos de uso, y la baja es lógica con `activo`.
- D-006: el DNI/NIE y la tarjeta sanitaria son únicos.
- D-007: el alta de paciente no crea cuenta de acceso.
- D-010: la baja de paciente es un borrado lógico y no hay reactivación en ese caso de uso.

Pruebas y protocolos (CU33, CU34)
- D-008: los tipos de prueba se desactivan con baja lógica, sin borrado físico.
- D-009: el nombre del tipo de prueba es único, sin distinguir mayúsculas ni espacios sobrantes.
- D-011: cada protocolo se asocia a un tipo de prueba existente.
- D-012: los datos generales se quedan en el tipo de prueba y el protocolo guarda la información de realización.
- D-013: el cliente valida el formato y el servidor valida siempre las reglas de negocio.
- D-014: desactivar un tipo de prueba pide confirmación en un diálogo.

Transversales y prescripción (CU11)
- D-016: control de rol sencillo hasta la iteración 12.
- D-017: cada modificación guarda quién la hizo y cuándo.
- D-018: la solicitud de prueba es la entidad `SolicitudPrueba`, y el médico prescribe mientras administración gestiona la cita.

Pendiente de cerrar
- D-015: los textos de los mensajes de error de la interfaz.
- D-018: el estado inicial de la solicitud y los campos definitivos de `SolicitudPrueba`, que se concretan en la iteración 3.
