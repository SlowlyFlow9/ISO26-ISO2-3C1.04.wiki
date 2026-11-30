# Diagramas por caso de uso

Un diagrama por cada caso de uso (CU), con su actor y, cuando existen, sus relaciones de extensión. Salen de los dos [diagramas generales](#diagramas-generales) del final de la página. Cada requisito `RFxx` corresponde al caso de uso `CUxx` ([Requisitos y casos de uso](Requisitos-y-casos-de-uso)), y su código, sus pruebas y su medida objetiva están en [Trazabilidad y calidad](Trazabilidad-y-calidad).

**Cómo leerlos**

- Un círculo es el actor y un óvalo, el caso de uso. Una flecha discontinua `«extend»` indica que el caso de uso de origen amplía al de destino.
- **No se repite el diagrama del servidor.** En el servidor, los casos de uso CU01 a CU44 son los mismos y los invoca el actor «Aplicación cliente» en nombre de la persona. Solo se dibujan aparte los que no existen en el cliente: CU45 a CU50, con los sistemas externos y el temporizador.

## Paciente

### CU01: Consultar cita

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente consultar sus citas.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU01(["CU01 Consultar cita"])
  CU02(["CU02 Confirmar cita"]) -. "«extend»" .-> CU01
  CU03(["CU03 Cambiar cita"]) -. "«extend»" .-> CU01
  CU04(["CU04 Cancelar cita"]) -. "«extend»" .-> CU01
```

### CU02: Confirmar cita

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente confirmar sus citas.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU02(["CU02 Confirmar cita"])
  CU02 -. "«extend»" .-> CU01(["CU01 Consultar cita"])
```

### CU03: Cambiar cita

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente solicitar el cambio de una cita.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU03(["CU03 Cambiar cita"])
  CU03 -. "«extend»" .-> CU01(["CU01 Consultar cita"])
```

### CU04: Cancelar cita

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente cancelar sus citas.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU04(["CU04 Cancelar cita"])
  CU04 -. "«extend»" .-> CU01(["CU01 Consultar cita"])
```

### CU05: Consultar notificaciones

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente consultar sus notificaciones.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU05(["CU05 Consultar notificaciones"])
```

### CU06: Consultar historial de pruebas

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente consultar el historial de pruebas realizadas.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU06(["CU06 Consultar historial de pruebas"])
```

### CU07: Comunicar incidencias

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente comunicar incidencias.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU07(["CU07 Comunicar incidencias"])
```

### CU08: Hacer encuesta de satisfacción

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente realizar encuestas de satisfacción.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU08(["CU08 Hacer encuesta de satisfacción"])
```

### CU09: Ver pruebas de seguimiento

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente ver sus pruebas de seguimiento.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU09(["CU09 Ver pruebas de seguimiento"])
```

### CU10: Ver revisiones periódicas

**Actor:** Paciente. **Requisito:** El sistema debe permitir al paciente ver sus revisiones periódicas.

```mermaid
flowchart LR
  A(("Paciente"))
  A --- CU10(["CU10 Ver revisiones periódicas"])
```

## Médico

### CU11: Prescribir pruebas diagnósticas

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico prescribir pruebas diagnósticas.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU11(["CU11 Prescribir pruebas diagnósticas"])
```

### CU12: Prescribir pruebas de seguimiento

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico prescribir pruebas de seguimiento.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU12(["CU12 Prescribir pruebas de seguimiento"])
```

### CU13: Gestionar solicitudes

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico gestionar solicitudes.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU13(["CU13 Gestionar solicitudes"])
```

### CU14: Gestionar agendas de realización

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico gestionar agendas de realización.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU14(["CU14 Gestionar agendas de realización"])
```

### CU15: Crear informes de paciente

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico crear informes de paciente.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU15(["CU15 Crear informes de paciente"])
```

### CU16: Consultar informes de pacientes

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico consultar informes de pacientes.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU16(["CU16 Consultar informes de pacientes"])
```

### CU17: Consultar imágenes de pruebas

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico consultar imágenes de pruebas.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU17(["CU17 Consultar imágenes de pruebas"])
```

### CU18: Crear imágenes de pruebas

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico crear imágenes de pruebas.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU18(["CU18 Crear imágenes de pruebas"])
```

### CU19: Marcar una prueba como realizada

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico marcar una prueba como realizada.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU19(["CU19 Marcar una prueba como realizada"])
  CU20(["CU20 Registrar incidencias en una prueba"]) -. "«extend»" .-> CU19
```

### CU20: Registrar incidencias en una prueba

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico registrar incidencias en una prueba.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU20(["CU20 Registrar incidencias en una prueba"])
  CU20 -. "«extend»" .-> CU19(["CU19 Marcar una prueba como realizada"])
```

### CU21: Consultar estadísticas de solicitudes

**Actor:** Médico. **Requisito:** El sistema debe permitir al médico consultar estadísticas de solicitudes.

```mermaid
flowchart LR
  A(("Médico"))
  A --- CU21(["CU21 Consultar estadísticas de solicitudes"])
```

## Personal administrativo

### CU22: Dar de alta a pacientes

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo dar de alta a pacientes.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU22(["CU22 Dar de alta a pacientes"])
```

### CU23: Modificar los datos del paciente

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo modificar los datos del paciente.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU23(["CU23 Modificar los datos del paciente"])
```

### CU24: Dar de baja a pacientes

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo dar de baja a pacientes.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU24(["CU24 Dar de baja a pacientes"])
```

### CU25: Gestionar las citas de un paciente

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo gestionar las citas de un paciente.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU25(["CU25 Gestionar las citas de un paciente"])
```

### CU26: Gestionar la agenda médica diaria

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo gestionar la agenda médica diaria.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU26(["CU26 Gestionar la agenda médica diaria"])
```

### CU27: Gestionar listas de espera

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo gestionar listas de espera.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU27(["CU27 Gestionar listas de espera"])
```

### CU28: Gestionar prioridades

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo gestionar prioridades.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU28(["CU28 Gestionar prioridades"])
```

### CU29: Gestionar huecos de agenda

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo gestionar huecos de agenda.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU29(["CU29 Gestionar huecos de agenda"])
```

### CU30: Generar informes de ocupación de agendas

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo generar informes de ocupación de agendas.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU30(["CU30 Generar informes de ocupación de agendas"])
```

### CU31: Generar informes de tiempos de espera

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo generar informes de tiempos de espera.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU31(["CU31 Generar informes de tiempos de espera"])
```

### CU32: Generar informes de cancelaciones de citas

**Actor:** Personal Administrativo. **Requisito:** El sistema debe permitir al personal administrativo generar informes de cancelaciones de citas.

```mermaid
flowchart LR
  A(("Personal Administrativo"))
  A --- CU32(["CU32 Generar informes de cancelaciones de citas"])
```

## Administrador

### CU33: Gestionar los tipos de pruebas diagnósticas

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador gestionar los tipos de pruebas diagnósticas.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU33(["CU33 Gestionar los tipos de pruebas diagnósticas"])
```

### CU34: Gestionar los protocolos de pruebas

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador gestionar los protocolos de pruebas.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU34(["CU34 Gestionar los protocolos de pruebas"])
```

### CU35: Configurar los horarios del servicio

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador configurar los horarios del servicio.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU35(["CU35 Configurar los horarios del servicio"])
```

### CU36: Configurar las políticas de citación

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador configurar las políticas de citación.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU36(["CU36 Configurar las políticas de citación"])
```

### CU37: Configurar las reglas de prioridad

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador configurar las reglas de prioridad.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU37(["CU37 Configurar las reglas de prioridad"])
```

### CU38: Gestionar roles

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador gestionar roles.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU38(["CU38 Gestionar roles"])
```

### CU39: Gestionar permisos

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador gestionar permisos.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU39(["CU39 Gestionar permisos"])
```

### CU40: Auditar las actividades de los usuarios

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador auditar las actividades de los usuarios.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU40(["CU40 Auditar las actividades de los usuarios"])
```

### CU41: Auditar los accesos a datos clínicos

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador auditar los accesos a datos clínicos.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU41(["CU41 Auditar los accesos a datos clínicos"])
```

### CU42: Configurar otros sistemas hospitalarios

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador configurar otros sistemas hospitalarios.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU42(["CU42 Configurar otros sistemas hospitalarios"])
```

### CU43: Generar estadísticas globales del sistema

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador generar estadísticas globales del sistema.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU43(["CU43 Generar estadísticas globales del sistema"])
```

### CU44: Generar reportes de uso

**Actor:** Administrador del Sistema. **Requisito:** El sistema debe permitir al administrador generar reportes de uso.

```mermaid
flowchart LR
  A(("Administrador del Sistema"))
  A --- CU44(["CU44 Generar reportes de uso"])
```

## Sistemas externos y temporizador (solo en el servidor)

### CU45: Validar identidad operativa

**Actor:** Sistema SSO. **Requisito:** El sistema debe permitir validar la identidad operativa a través del Sistema SSO.

```mermaid
flowchart LR
  A(("Sistema SSO"))
  A --- CU45(["CU45 Validar identidad operativa"])
```

### CU46: Intercambiar información clínica

**Actor:** Historia clínica electrónica. **Requisito:** El sistema debe permitir el intercambio de información clínica con la Historia clínica electrónica.

```mermaid
flowchart LR
  A(("Historia clínica electrónica"))
  A --- CU46(["CU46 Intercambiar información clínica"])
```

### CU47: Sincronizar datos de pacientes

**Actor:** Sistema de admisión. **Requisito:** El sistema debe permitir sincronizar los datos de los pacientes con el Sistema de admisión.

```mermaid
flowchart LR
  A(("Sistema de admisión"))
  A --- CU47(["CU47 Sincronizar datos de pacientes"])
```

### CU48: Intercambiar estudios e imágenes

**Actor:** Sistema RIS. **Requisito:** El sistema debe permitir el intercambio de estudios e imágenes con el Sistema RIS.

```mermaid
flowchart LR
  A(("Sistema RIS"))
  A --- CU48(["CU48 Intercambiar estudios e imágenes"])
```

### CU49: Generar recordatorios automáticos

**Actor:** Temporizador. **Requisito:** El sistema debe permitir al temporizador generar recordatorios automáticos.

```mermaid
flowchart LR
  A(("Temporizador"))
  A --- CU49(["CU49 Generar recordatorios automáticos"])
```

### CU50: Generar necesidades de citas periódicas

**Actor:** Temporizador. **Requisito:** El sistema debe permitir al temporizador generar las necesidades de citas periódicas.

```mermaid
flowchart LR
  A(("Temporizador"))
  A --- CU50(["CU50 Generar necesidades de citas periódicas"])
```

## Diagramas generales

Los diagramas de los que salen los anteriores, hechos con Visual Paradigm.

**Diagrama del cliente**

<img width="1289" height="934" alt="Diagrama del cliente" src="https://github.com/user-attachments/assets/36a49343-423d-4dfe-a6c2-080b7d42d5f6" />

**Diagrama del servidor**

<img width="1798" height="1166" alt="Diagrama del servidor" src="https://github.com/user-attachments/assets/8eea68ba-6931-4e8f-818a-e8a3ab7ea4d7" />
