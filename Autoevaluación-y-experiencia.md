# Autoevaluación y experiencia

1. [Diario del proyecto](#1-diario-del-proyecto)
2. [Autoevaluación como grupo](#2-autoevaluación-como-grupo)
3. [Autoevaluación personal](#3-autoevaluación-personal)
4. [Evaluación de la asignatura](#4-evaluación-de-la-asignatura)
5. [Consejos para el año que viene](#5-consejos-para-el-año-que-viene)

## 1. Diario del proyecto

| Fecha | Qué pasó | Qué cambiamos |
|---|---|---|
| 26–27/10 | Empiezan los primeros casos de uso, con el proyecto Maven multimódulo `servidor` y `cliente` ([#15](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/15)) | Cada caso de uso se divide en servidor y cliente, cada uno con su PR |
| 06–09/11 | CU15 a CU21 se implementaron por adelantado, fuera del orden del plan | Ese código se retiró ([#84](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/84), D-048) y se volvió a hacer en sus iteraciones |
| 16–30/11 | Los casos de uso se repartieron por reuniones y varias iteraciones se solaparon (de la 4 a la 8) | La [planificación](Planificacion) pasó a registrar fin previsto y fin real; parte de las fechas hubo que reconstruirlas |
| 18/11 | Primera release por `main`: línea base de la arquitectura, [v0.3.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.3.0) | — |
| 30/11 | Las iteraciones 1 a 8 no tenían etiqueta y servidor y cliente compartían versión | Etiquetas puestas a posteriori y versión propia por módulo ([#220](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/220)) |
| 10/12 | La profesora revisó el versionado: las «releases» eran etiquetas sobre `develop` y los `pom.xml` no reflejaban el estado real | D-071 ([#323](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/323)): `-SNAPSHOT` en `develop` y cada iteración se cierra con una release por `main` |
| 11/12 | La PR de la release v0.14.0 se abrió por error contra `develop` ([#339](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/339)) | Se repitió contra `main` ([#340](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/340)); desde entonces se comprueba la rama base antes de fusionar |
| 13/12 | Entrega final | [v1.0.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v1.0.0) por `main` |

### GitHub

- **Conflictos:** `Servidor.java`, `DECISIONS.md` y los `pom.xml` los tocábamos todos a la vez y fueron la fuente principal de conflictos.
- **Decisiones con número repetido:** dos ramas cogían el mismo número de `DECISIONS.md` y había que renumerar.
- **Controles:** CI en verde y aprobación de otra persona para fusionar, y plantilla de PR ([#219](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/219)).

### Maven

- El multimódulo permitió compilar y probar `servidor` y `cliente` por separado o juntos con `mvn clean verify`.
- JaCoCo hace fallar la construcción por debajo del 75 % de cobertura, así que las pruebas no se podían dejar sin hacer.
- Gestionar las versiones de tres `pom.xml` fue más delicado de lo que esperábamos hasta fijar la D-071.

## 2. Autoevaluación como grupo

**Nota que creemos que vamos a sacar:** 8

### Justificación

- Proceso: iteraciones cerradas con releases, decisiones registradas en `DECISIONS.md`, actas, [trazabilidad](Trazabilidad-y-calidad) y [evaluación de calidad](Evaluacion-de-calidad(ISO-IEC-25040)).
- Producto: versión final [v1.0.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v1.0.0) con las pruebas en verde y cobertura por encima del 75 % exigido ([informes](Informes-de-pruebas)).
- A mejorar: la documentación fue por detrás del código, el versionado no estuvo bien hasta la iteración 13 y no apuntamos las horas reales desde el principio.

### Traza de un requisito: RF22 / CU22, dar de alta a pacientes

| Paso | Evidencia |
|---|---|
| Requisito | [RF22 / CU22](Requisitos-y-casos-de-uso): el personal administrativo da de alta a pacientes. Issue [#20](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/issues/20) |
| Tareas | Servidor [#36](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/issues/36) y cliente [#37](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/issues/37) |
| Planificación | Iteración 1, inicio el 27/10 ([planificación](Planificacion)) |
| Decisiones | D-020 a D-024: interfaz Swing, validaciones, comunicación, roles y almacenamiento ([#48](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/48)) |
| Implementación | Servidor [#47](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/47) y cliente [#46](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/46), paquete `paciente` |
| Pruebas | 93 pruebas del caso de uso sin fallos; reestructuradas en [#91](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/91) |
| Calidad | Solo el personal administrativo puede usarlo (403 para el resto); cobertura de líneas del 97 % en servidor y 98 % en cliente ([trazabilidad](Trazabilidad-y-calidad)) |
| Release | Marca de iteración [v0.1.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.1.0); publicado por `main` en [v0.3.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.3.0) y en la final [v1.0.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v1.0.0) |

## 3. Autoevaluación personal

### Fernando Izquierdo (coordinador)

#### Qué he hecho

| Área | Trabajo |
|---|---|
| Casos de uso (servidor y cliente) | CU03, CU04, CU08, CU09, CU10, CU12, CU22 y CU25 |
| Casos de uso (solo servidor) | CU45 |
| Configuración del repositorio | CI, aprobaciones y plantilla de PR ([#219](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/219)), versiones por módulo ([#220](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/220)) y versionado actual, D-071 ([#323](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/323)) |
| Releases | Línea base de la arquitectura, v0.3.0 ([#113](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/113), [#114](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/114)) |
| Pruebas | Informes de pruebas y cobertura con Surefire y JaCoCo ([#101](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/101)) |
| Decisiones y documentación | Mantenimiento de `DECISIONS.md` y de la wiki |

#### Qué ha ido bien

- Separar cada caso de uso en servidor y cliente, con su propia PR, hizo más fácil repartir el trabajo y revisarlo.
- Exigir el CI en verde, una cobertura mínima del 75 % y la aprobación de otra persona evita que llegue a `develop` algo roto.
- Apuntar las decisiones en `DECISIONS.md` permite saber por qué algo está hecho así.

#### Qué ha ido mal

- El versionado: las releases de iteración fueron etiquetas sobre `develop` y las versiones de los `pom.xml` no reflejaban el estado real del proyecto.
- La wiki se quedó atrás respecto al código.
- Varias decisiones acabaron con números repetidos y hubo que renumerarlas.

#### Qué cambiaría

- Hacer cada release por `main` desde la primera iteración.
- Actualizar la wiki al cerrar cada iteración, no al final.
- Apuntar las horas reales desde el principio para compararlas con las previstas.

#### Nota que creo merecer

9

#### Qué he aprendido o en qué he mejorado

- A llevar el flujo completo de GitHub: ramas, PR con revisión, CI y releases con versionado semántico.
- A coordinar un equipo de seis: repartir casos de uso, integrar el trabajo y dejar las decisiones registradas.
- A medir la calidad con datos: pruebas con JUnit, cobertura con JaCoCo y trazabilidad desde el requisito hasta la release.

### Carlos López (secretario)

#### Qué he hecho

| Área | Trabajo |
|---|---|
| Casos de uso (servidor y cliente) | CU23, CU35, CU36, CU37, CU05, CU21, CU30 y CU31 |
| Casos de uso (solo servidor) | CU46 |
| Pruebas | Desarrollo y reestructuración de pruebas de CU23 siguiendo clases de equivalencia y valores límite de JUnit, además de las pruebas de los demás casos de uso desarrollados |
| Decisiones | D-025 sobre las características de calidad ISO 25010, D-033 y D-034 para CU35 y CU36, documentación de CU37 y CU05, D-061 a D-063 y D-074 para CU46 |
| Pull requests | Creación de las PR de los casos de uso asignados y documentación relacionada, incluyendo las de CU21, CU30, CU31, CU35, CU36, CU37, CU05 y CU46 |
| Actas de reuniones | Elaboración y mantenimiento de las actas de las reuniones del equipo en la wiki |
| Gestión de configuración | Creación de issues y ramas, actualización de `develop`, resolución de conflictos y comprobación del CI |
| Configuración del proyecto | Creación de la estructura Maven multimódulo ([#15]( https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/15)) |
| Documentación | Elaboración de contratos e interfaces, actualización de `DECISIONS.md` y revisión de decisiones relacionadas con CU21, CU30 y CU31 |

#### Qué ha ido bien

* Separar cada caso de uso en servidor y cliente hizo que el trabajo fuera más fácil de organizar, implementar y revisar mediante pull requests.
* Las pruebas con JUnit, incluyendo las de CU23, permitieron validar las reglas de negocio y detectar errores antes de integrar los cambios.
* Definir contratos, interfaces y decisiones antes de empezar algunos casos de uso ayudó a evitar ambigüedades.
* La reutilización de servicios, repositorios y entidades existentes facilitó el desarrollo de casos de uso posteriores.
* La elaboración de las actas permitió dejar registrados los acuerdos del equipo, las decisiones adoptadas y la asignación de tareas.
* He mejorado mi manejo de Git, GitHub y Maven, especialmente en la creación de ramas, la elaboración de PR y la resolución de conflictos.
* El uso de herramientas de inteligencia artificial me ha servido como apoyo para resolver dudas y desarrollar código y pruebas, revisando siempre los resultados antes de integrarlos.

#### Qué ha ido mal

* Al principio tuve dificultades con la separación de ramas y el procedimiento para integrar servidor y cliente mediante PR.
* Las modificaciones simultáneas de archivos compartidos, como `Servidor.java` y `DECISIONS.md`, provocaron conflictos que hicieron más lento el proceso de integración.
* En algunos casos tuve que volver sobre pruebas o documentación que inicialmente habían quedado incompletas.
* Algunas decisiones y tareas de documentación se actualizaron tarde respecto al avance del código.
* El uso del repositorio en memoria y de integraciones simuladas supone una limitación frente a integraciones reales con sistemas externos.

#### Qué cambiaría

* Dedicaría más tiempo al aprendizaje inicial de Git, GitHub y Maven antes de comenzar la implementación.
* Actualizaría las ramas desde `develop` con mayor frecuencia para reducir los conflictos.
* Definiría los contratos cliente-servidor y las reglas de prueba antes de comenzar la implementación.
* Desarrollaría las pruebas de forma paralela al código, en lugar de dejar ampliaciones para el final.
* Comprobaría el estado de las ramas y los cambios pendientes antes de cada commit.
* Mantendría las actas, `DECISIONS.md` y la wiki actualizadas al finalizar cada caso de uso.

#### Nota que creo merecer

8,5

#### Qué he aprendido o en qué he mejorado

- Integración completa cliente-servidor: Swing, servicios HTTP, repositorios en memoria y control de errores.
- Calidad mediante pruebas: JUnit, pruebas HTTP, pruebas de interfaz y cobertura con JaCoCo.
- Trabajo en equipo y Git: Git Flow, ramas por caso de uso, PR, decisiones técnicas, CI y releases.

### Natalia López
#### Qué he hecho

| Área | Trabajo |
|---|---|
| Casos de uso (servidor y cliente) | CU13, CU15, CU16, CU28, CU33, CU39 y CU40 |
| Casos de uso (solo servidor) | CU49 |
| Decisiones | CU13 (D-036 y D-037), CU28 (D-038 y D-039), CU15 y CU16 (D-049 a D-051), CU39 (D-066), CU40 (D-072) y CU49 (D-073) |
| Releases | Cierre de la iteración 9, v0.9.0 (CU15 y CU16) |
| Revisión de PR | Revisión de las PR de otros casos de uso antes de aprobarlas, entre ellas las de CU37 ([#198](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/198), [#199](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/199)) |
| Documentación | Issues de mis casos de uso con sus contratos e interfaces, y actualización de la wiki (actas, trazabilidad y uso de IA) |

#### Qué ha ido bien

- Escribir en cada issue los contratos e interfaces (entidades, operaciones del servicio, rutas HTTP y errores) antes de programar hizo que el cliente y el servidor encajaran a la primera.
- Diseñar las pruebas con clases de equivalencia y valores límite, como en las prácticas de JUnit, encontró errores que con pruebas sueltas no habría visto.
- Tener un servicio simulado en el cliente me permitió hacer y probar la pantalla antes de que estuviera el servidor.
- Probar el cliente contra el servidor real antes de abrir la PR confirmó que los dos lados usaban las mismas rutas y los mismos datos.

#### Qué ha ido mal

- Los números de las decisiones: la del CU40 acabó con un número ya usado y hubo que cambiarla y corregir las citas en el código.
- Algún despiste con Git: un cambio de versión que no llegó a guardarse y falló el CI, y unos tests que pasaron a la rama equivocada antes de hacer el commit.
- Algunos casos de uso necesitaban tocar código de otros compañeros (la auditoría de CU41 o las notificaciones de CU05), lo que obliga a coordinarse más.
- Una issue se quedó con el texto de otro caso de uso y hubo que corregirla.

#### Qué cambiaría

- Comprobar el último número de `DECISIONS.md` justo antes de fusionar, no solo al empezar.
- Revisar `git status` y la rama en la que estoy antes de cada commit.
- Avisar al autor de un caso de uso antes de modificar su código y pedirle que revise la PR.
- Apuntar las horas reales de cada caso de uso según los voy haciendo.

#### Nota que creo merecer

9

#### Qué he aprendido o en qué he mejorado

He aprendido a aplicar la teoría dada en clase sobre el PUD y el testing, a utilizar las funcionalidades de GitHub y a trabajar en equipo a la hora de organizarnos y desarrollar el proyecto.

### Juan Moraga

#### Qué he hecho

| Área | Trabajo |
| --- | --- |
| Casos de uso (servidor y cliente) | CU14, CU19, CU20, CU27, CU41 y CU42 |
| Casos de uso (solo servidor) | CU50 |
| Pruebas | Pruebas de los casos asignados y ampliación de las pruebas de CU14 ([#226](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/226)) |
| Decisiones y documentación | Actualización de D-070 para CU50 y documentación de las PR |

#### Qué ha ido bien

* Separar cada caso de uso en servidor y cliente, con su propia PR, facilitó el trabajo y la revisión.
* Las pruebas y la revisión de otras personas ayudaron a detectar errores antes de integrar los cambios.
* He mejorado mi manejo de Git, GitHub y Maven.

#### Qué ha ido mal

* Al principio tuve dudas al separar las ramas y PR de cliente y servidor.
* La actualización desde `develop` provocó conflictos en archivos compartidos.
* En CU50 la revisión detectó un caso límite que hubo que corregir y probar.

#### Qué cambiaría

* Aclarar los criterios y las pruebas antes de empezar cada caso de uso.
* Actualizar las ramas desde `develop` con más frecuencia.
* Mantener la wiki y la documentación al día al terminar cada caso de uso.

#### Nota que creo merecer

7

#### Qué he aprendido o en qué he mejorado

- Trabajo con Git Flow: actualización de ramas, integración de cambios y trabajo por casos de uso.
- Arquitectura cliente-servidor: separación de responsabilidades y comunicación mediante HTTP/JSON.
- Verificación del software: uso de Maven, JUnit y JaCoCo para validar el resultado antes de entregar.

### Aitana Macías

#### Qué he hecho

| Área | Trabajo |
|---|---|
| Casos de uso (servidor y cliente) | CU02, CU06, CU07, CU11, CU29, CU32 y CU43 |
| Casos de uso (solo servidor) | CU47 |
| Análisis y diseño | Participación en la elaboración de los diagramas de casos de uso y definición de los requisitos, contratos e interfaces de los casos asignados |
| Pruebas | Desarrollo de pruebas unitarias, de integración y de interfaces gráficas. Mejora de la cobertura del CU11 ([#115](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/115)) y del CU29 ([#236](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/236)) |
| Decisiones y documentación | Elaboración y actualización de decisiones en `DECISIONS.md`, especialmente las relativas al estado inicial de las solicitudes, los informes de cancelaciones y la sincronización con el Sistema de admisión ([#78](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/78), [#304](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/304) y [#331](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/331)) |
| Gestión de configuración | Creación de ramas e issues, elaboración de PR, resolución de conflictos y revisión de las comprobaciones del CI |

#### Qué ha ido bien

- La separación de los casos de uso en servidor y cliente ha facilitado la implementación, la realización de pruebas y la integración del código con el trabajo de mis compañeros.
- El uso de Maven, JUnit y JaCoCo me ha permitido comprobar el funcionamiento de los casos de uso y detectar errores antes de integrar los cambios.
- La reutilización de clases, servicios y repositorios existentes ha facilitado el desarrollo de los casos de uso de las últimas iteraciones.
- He mejorado mi manejo de Git y GitHub a lo largo del proyecto, especialmente en la gestión de ramas, pull requests y resolución de conflictos.

#### Qué ha ido mal

- Al principio tuve dificultades con Git y la configuración del entorno de desarrollo, lo que hizo que algunas tareas requirieran más tiempo del que tenía previsto.
- La modificación simultánea de archivos compartidos, como `Servidor.java`, `DECISIONS.md` y los `pom.xml`, provocó conflictos que hubo que resolver antes de integrar los cambios.
- En algunos casos fue necesario ampliar las pruebas después de la implementación inicial para mejorar la cobertura del código.
- Algunas decisiones y tareas de documentación quedaron pendientes de actualizar mientras avanzaba el desarrollo.

#### Qué cambiaría

- Definiría los contratos entre cliente y servidor antes de comenzar la implementación para evitar modificaciones posteriores.
- Desarrollaría las pruebas de forma paralela al código, en lugar de dejar parte de ellas para el final.
- Actualizaría las ramas con mayor frecuencia para reducir los conflictos de integración.
- Mantendría la documentación y las decisiones actualizadas al finalizar cada caso de uso, sin acumular trabajo para las últimas iteraciones.

#### Nota que creo merecer

8,5

#### Qué he aprendido o en qué he mejorado

Al comenzar esta asignatura pensaba que el proyecto estaría más centrado en la programación y el desarrollo de los casos de uso. Sin embargo, a medida que hemos avanzado me he dado cuenta de que la ingeniería del software abarca mucho más, y que la planificación, la documentación, las pruebas y la coordinación del equipo son igual de importantes que la propia implementación.

He aprendido y mejorado principalmente en tres aspectos:

- **Gestión de la configuración:** he mejorado considerablemente mi manejo de Git y GitHub, especialmente en la gestión de ramas, pull requests, resolución de conflictos e integración de cambios de otros compañeros.
- **Pruebas y calidad del software:** he aprendido a diseñar pruebas unitarias y de integración con JUnit, utilizar Maven y analizar los informes de cobertura de JaCoCo. Ahora entiendo mejor la importancia de comprobar que las nuevas funcionalidades no afectan negativamente al resto del sistema.
- **Trabajo en equipo y organización:** he aprendido a coordinarme con mis compañeros, respetar las decisiones acordadas, documentar los cambios realizados y adaptar mi trabajo a las necesidades del proyecto.

Aunque en algunos momentos me ha resultado complicado compaginar el proyecto con el resto de las asignaturas, considero que he cumplido con las tareas que tenía asignadas y he sabido corregir los errores que han surgido. Como aspecto a mejorar, intentaría organizar mejor mi tiempo y mantener la documentación actualizada desde el principio de cada iteración.

En general, estoy satisfecha con mi aportación al proyecto y con los conocimientos adquiridos, ya que esta experiencia me ha permitido acercarme a una forma de trabajo más profesional.

### Adrián Gutiérrez

#### Qué he hecho

| Área | Trabajo |
|---|---|
| Casos de uso (servidor y cliente) | CU01, CU17, CU18, CU26, CU34, CU38 y CU44 |
| Casos de uso (solo servidor) | CU48 |
| Análisis y diseño | Participación en la elaboración de los diagramas de casos de uso y definición de los contratos e interfaces de los casos asignados |
| Pruebas | Desarrollo de pruebas unitarias, de integración y de interfaces gráficas. Mejora de la cobertura del cliente y ampliación de las pruebas de CU26 ([#227](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/227)) y CU34 ([#228](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/228)) |
| Decisiones | Elaboración del documento inicial DECISIONS.md, documentación de decisiones de los casos asignados y revisión y ratificación de decisiones anteriores ([#239](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/239)) |
| Gestión de configuración | Creación de ramas, commits y PR, actualización de versiones de los módulos, resolución de conflictos y comprobación del CI |
| Documentación | Elaboración de issues y actualización de la wiki de trazabilidad y uso de IA |

#### Qué ha ido bien

- He mejorado considerablemente mi manejo de Git y GitHub, especialmente en la gestión de ramas, la creación de PR y la integración del código con el de mis compañeros.
- El uso de JUnit y JaCoCo me ha permitido detectar errores y mejorar la cobertura de las pruebas, llegando al 100 % de cobertura de líneas en la pantalla del CU26.
- La reutilización de clases y servicios desarrollados en iteraciones anteriores ha facilitado la implementación de los últimos casos de uso.
- El uso de la inteligencia artificial me ha ayudado a resolver dudas, desarrollar código y preparar pruebas, revisando y comprobando los resultados antes de integrarlos.
- A medida que avanzaba el proyecto, he adquirido más autonomía y he comprendido mejor la importancia de seguir un proceso de desarrollo organizado.

#### Qué ha ido mal

- Al principio tuve dificultades con Git y con el procedimiento que debíamos seguir para desarrollar e integrar cada caso de uso.
- Algunos conflictos entre ramas y archivos compartidos hicieron que determinadas tareas llevaran más tiempo del previsto.
- En los casos de uso CU26 y CU34 fue necesario volver a trabajar sobre las pruebas del cliente para mejorar la cobertura obtenida inicialmente.
- Parte de la documentación y de la ratificación de decisiones quedó pendiente hasta las últimas iteraciones, lo que supuso trabajo adicional.

#### Qué cambiaría

- Dedicaría más tiempo al aprendizaje de las herramientas y al flujo de trabajo con Git antes de comenzar la implementación.
- Realizaría pruebas más completas desde el principio, especialmente en las interfaces gráficas.
- Mantendría las ramas actualizadas con mayor frecuencia para evitar conflictos durante la integración.
- Actualizaría las decisiones y la wiki al finalizar cada caso de uso, en lugar de acumular tareas de documentación.
- Llevaría un mejor control del tiempo empleado en cada tarea para mejorar las estimaciones de futuras iteraciones.

#### Nota que creo merecer

8

#### Qué he aprendido o en qué he mejorado

- Organizar mejor un proyecto Maven y trabajar con ramas y pull requests en GitHub.
- Diseñar casos de prueba utilizando técnicas como each use, pairwise y MC/DC.
- Implementar pruebas JUnit y comprobar su funcionamiento y cobertura con Surefire y JaCoCo.


## 4. Evaluación de la asignatura

**Qué nos ha parecido:** un proyecto completo, desde los requisitos hasta la release, que obliga a usar las herramientas de verdad.

**Lo que nos ha gustado**

- Trabajar con Git, GitHub, Maven, JUnit y JaCoCo sobre un proyecto propio.
- Las revisiones por PR: se aprende del código de los demás.
- Aplicar en las prácticas de pruebas las técnicas vistas en teoría.

**Lo que no nos ha gustado**

- La carga de trabajo se concentra al final del cuatrimestre.
- Parte de lo que se pide (versionado, releases, documentación) solo lo entendimos bien cuando ya íbamos avanzados.

**Qué cambiaríamos**

- Una práctica corta al principio sobre ramas, PR y releases.
- Una revisión intermedia obligatoria del repositorio, para corregir a tiempo cosas como el versionado.

## 5. Consejos para el año que viene

1. Haced cada release por `main` desde la primera iteración y con `-SNAPSHOT` en `develop`.
2. Activad el CI y la aprobación obligatoria antes de escribir código.
3. Acordad los contratos entre cliente y servidor antes de programar.
4. Ramas pequeñas y actualizadas a menudo desde `develop`.
5. Escribid las pruebas a la vez que el código.
6. Actualizad la wiki y las decisiones al cerrar cada caso de uso.
7. Apuntad las horas reales desde el primer día.
8. Comprobad la rama base antes de fusionar una PR.

---

_El diario, la traza y el borrador de las secciones 2, 4 y 5 se redactaron con apoyo de Claude Code a partir del repositorio y de la wiki._
