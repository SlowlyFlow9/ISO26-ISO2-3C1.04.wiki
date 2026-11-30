> Cada requisito (RFxx) corresponde al caso de uso CUxx. Su código, sus pruebas y la medida objetiva con la que se comprueba están en [Trazabilidad y calidad](Trazabilidad-y-calidad).

_**Paciente**_

| RF   | Descripción                                                                                   |
|------|-----------------------------------------------------------------------------------------------|
| RF01 | El sistema debe permitir al paciente consultar sus citas.                                     |
| RF02 | El sistema debe permitir al paciente confirmar sus citas.                                     |
| RF03 | El sistema debe permitir al paciente solicitar el cambio de una cita.                         |
| RF04 | El sistema debe permitir al paciente cancelar sus citas.                                      |
| RF05 | El sistema debe permitir al paciente consultar sus notificaciones.                            |
| RF06 | El sistema debe permitir al paciente consultar el historial de pruebas realizadas.            |
| RF07 | El sistema debe permitir al paciente comunicar incidencias.                                   |
| RF08 | El sistema debe permitir al paciente realizar encuestas de satisfacción.                      |
| RF09 | El sistema debe permitir al paciente ver sus pruebas de seguimiento.                          |
| RF10 | El sistema debe permitir al paciente ver sus revisiones periódicas.                           |

_**Médicos**_

| RF   | Descripción                                                                                   |
|------|-----------------------------------------------------------------------------------------------|
| RF11 | El sistema debe permitir al médico prescribir pruebas diagnósticas.                           |
| RF12 | El sistema debe permitir al médico prescribir pruebas de seguimiento.                         |
| RF13 | El sistema debe permitir al médico gestionar solicitudes.                                     |
| RF14 | El sistema debe permitir al médico gestionar agendas de realización.                          |
| RF15 | El sistema debe permitir al médico crear informes de paciente.                                |
| RF16 | El sistema debe permitir al médico consultar informes de pacientes.                           |
| RF17 | El sistema debe permitir al médico consultar imágenes de pruebas.                             |
| RF18 | El sistema debe permitir al médico crear imágenes de pruebas.                                 |
| RF19 | El sistema debe permitir al médico marcar una prueba como realizada.                          |
| RF20 | El sistema debe permitir al médico registrar incidencias en una prueba.                       |
| RF21 | El sistema debe permitir al médico consultar estadísticas de solicitudes.                     |

_**Personal Administrativo**_

| RF   | Descripción                                                                                   |
|------|-----------------------------------------------------------------------------------------------|
| RF22 | El sistema debe permitir al personal administrativo dar de alta a pacientes.                  |
| RF23 | El sistema debe permitir al personal administrativo modificar los datos del paciente.         |
| RF24 | El sistema debe permitir al personal administrativo dar de baja a pacientes.                  |
| RF25 | El sistema debe permitir al personal administrativo gestionar las citas de un paciente.        |
| RF26 | El sistema debe permitir al personal administrativo gestionar la agenda médica diaria.        |
| RF27 | El sistema debe permitir al personal administrativo gestionar listas de espera.             |
| RF28 | El sistema debe permitir al personal administrativo gestionar prioridades.             |
| RF29 | El sistema debe permitir al personal administrativo gestionar huecos de agenda.             |
| RF30 | El sistema debe permitir al personal administrativo generar informes de ocupación de agendas. |
| RF31 | El sistema debe permitir al personal administrativo generar informes de tiempos de espera.    |
| RF32 | El sistema debe permitir al personal administrativo generar informes de cancelaciones de citas.|

_**Administrador**_

| RF   | Descripción                                                                                   |
|------|-----------------------------------------------------------------------------------------------|
| RF33 | El sistema debe permitir al administrador gestionar los tipos de pruebas diagnósticas.        |
| RF34 | El sistema debe permitir al administrador gestionar los protocolos de pruebas.                |
| RF35 | El sistema debe permitir al administrador configurar los horarios del servicio.               |
| RF36 | El sistema debe permitir al administrador configurar las políticas de citación.               |
| RF37 | El sistema debe permitir al administrador configurar las reglas de prioridad.                 |
| RF38 | El sistema debe permitir al administrador gestionar roles.                                       |
| RF39 | El sistema debe permitir al administrador gestionar permisos.                                    |
| RF40 | El sistema debe permitir al administrador auditar las actividades de los usuarios.            |
| RF41 | El sistema debe permitir al administrador auditar los accesos a datos clínicos.               |
| RF42 | El sistema debe permitir al administrador configurar otros sistemas hospitalarios.            |
| RF43 | El sistema debe permitir al administrador generar estadísticas globales del sistema.          |
| RF44 | El sistema debe permitir al administrador generar reportes de uso.                            |

Los requisitos que tiene el servidor además de los anteriores son los siguientes

_**Sistema SSO**_

| RF   | Descripción                                                                                  |
|------|-----------------------------------------------------------------------------------------------|
| RF45 | El sistema debe permitir validar la identidad operativa a través del Sistema SSO.             |

_**Historia clínica electrónica**_

| RF   | Descripción                                                                                  |
|------|-----------------------------------------------------------------------------------------------|
| RF46 | El sistema debe permitir el intercambio de información clínica con la Historia clínica electrónica. |

_**Sistema de admisión**_

| RF   | Descripción                                                                                  |
|------|-----------------------------------------------------------------------------------------------|
| RF47 | El sistema debe permitir sincronizar los datos de los pacientes con el Sistema de admisión. |

_**Sistema RIS**_

| RF   | Descripción                                                                                  |
|------|-----------------------------------------------------------------------------------------------|
| RF48 | El sistema debe permitir el intercambio de estudios e imágenes con el Sistema RIS.   |

_**Temporizador**_

| RF   | Descripción                                                                                  |
|------|-----------------------------------------------------------------------------------------------|
| RF49 | El sistema debe permitir al temporizador generar recordatorios automáticos.                  |
| RF50 | El sistema debe permitir al temporizador generar las necesidades de citas periódicas.        |

**DIAGRAMA DEL CLIENTE**

<img width="1289" height="934" alt="Diagrama_trabajo" src="https://github.com/user-attachments/assets/36a49343-423d-4dfe-a6c2-080b7d42d5f6" />

**DIAGRAMA DEL SERVIDOR**

<img width="1798" height="1166" alt="Use Case Diagram1" src="https://github.com/user-attachments/assets/8eea68ba-6931-4e8f-818a-e8a3ab7ea4d7" />





