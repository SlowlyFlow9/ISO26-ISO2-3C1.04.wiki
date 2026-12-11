# Autoevaluación y experiencia

Cada integrante escribe su apartado: qué ha hecho, qué ha ido bien, qué ha ido mal y qué cambiaría.

## Fernando Izquierdo (coordinador)

### Qué he hecho

| Área | Trabajo |
|---|---|
| Casos de uso (servidor y cliente) | CU03, CU04, CU08, CU09, CU10, CU12, CU22 y CU25 |
| Casos de uso (solo servidor) | CU45 |
| Configuración del repositorio | CI, aprobaciones y plantilla de PR ([#219](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/219)), versiones por módulo ([#220](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/220)) y versionado actual, D-071 ([#323](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/323)) |
| Releases | Línea base de la arquitectura, v0.3.0 ([#113](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/113), [#114](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/114)) |
| Pruebas | Informes de pruebas y cobertura con Surefire y JaCoCo ([#101](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/101)) |
| Decisiones y documentación | Mantenimiento de `DECISIONS.md` y de la wiki |

### Qué ha ido bien

- Separar cada caso de uso en servidor y cliente, con su propia PR, hizo más fácil repartir el trabajo y revisarlo.
- Exigir el CI en verde, una cobertura mínima del 75 % y la aprobación de otra persona evita que llegue a `develop` algo roto.
- Apuntar las decisiones en `DECISIONS.md` permite saber por qué algo está hecho así.

### Qué ha ido mal

- El versionado: las releases de iteración fueron etiquetas sobre `develop` y las versiones de los `pom.xml` no reflejaban el estado real del proyecto.
- La wiki se quedó atrás respecto al código.
- Varias decisiones acabaron con números repetidos y hubo que renumerarlas.

### Qué cambiaría

- Hacer cada release por `main` desde la primera iteración.
- Actualizar la wiki al cerrar cada iteración, no al final.
- Apuntar las horas reales desde el principio para compararlas con las previstas.

## Carlos López (secretario)

## Natalia López
### Qué he hecho

| Área | Trabajo |
|---|---|
| Casos de uso (servidor y cliente) | CU13, CU15, CU16, CU28, CU33, CU39 y CU40 |
| Casos de uso (solo servidor) | CU49 |
| Decisiones | CU13 (D-036 y D-037), CU28 (D-038 y D-039), CU15 y CU16 (D-049 a D-051), CU39 (D-066), CU40 (D-072) y CU49 (D-073) |
| Releases | Cierre de la iteración 9, v0.9.0 (CU15 y CU16) |
| Revisión de PR | Revisión de las PR de otros casos de uso antes de aprobarlas, entre ellas las de CU37 ([#198](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/198), [#199](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/199)) |
| Documentación | Issues de mis casos de uso con sus contratos e interfaces, y actualización de la wiki (actas, trazabilidad y uso de IA) |

### Qué ha ido bien

- Escribir en cada issue los contratos e interfaces (entidades, operaciones del servicio, rutas HTTP y errores) antes de programar hizo que el cliente y el servidor encajaran a la primera.
- Diseñar las pruebas con clases de equivalencia y valores límite, como en las prácticas de JUnit, encontró errores que con pruebas sueltas no habría visto.
- Tener un servicio simulado en el cliente me permitió hacer y probar la pantalla antes de que estuviera el servidor.
- Probar el cliente contra el servidor real antes de abrir la PR confirmó que los dos lados usaban las mismas rutas y los mismos datos.

### Qué ha ido mal

- Los números de las decisiones: la del CU40 acabó con un número ya usado y hubo que cambiarla y corregir las citas en el código.
- Algún despiste con Git: un cambio de versión que no llegó a guardarse y falló el CI, y unos tests que pasaron a la rama equivocada antes de hacer el commit.
- Algunos casos de uso necesitaban tocar código de otros compañeros (la auditoría de CU41 o las notificaciones de CU05), lo que obliga a coordinarse más.
- Una issue se quedó con el texto de otro caso de uso y hubo que corregirla.

### Qué cambiaría

- Comprobar el último número de `DECISIONS.md` justo antes de fusionar, no solo al empezar.
- Revisar `git status` y la rama en la que estoy antes de cada commit.
- Avisar al autor de un caso de uso antes de modificar su código y pedirle que revise la PR.
- Apuntar las horas reales de cada caso de uso según los voy haciendo.

## Juan Moraga

### Qué he hecho

| Área | Trabajo |
| --- | --- |
| Casos de uso (servidor y cliente) | CU14, CU15, CU16, CU17, CU18, CU19, CU20, CU24, CU27, CU41 y CU42. |
| Casos de uso (solo cliente) | CU21, consulta de estadísticas. |
| Casos de uso (solo servidor) | CU50, generación de necesidades de citas periódicas. |
| Pull requests | CU14: cliente ([#149](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/149)) y servidor ([#150](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/150)); ampliación de pruebas del cliente ([#226](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/226)). CU15: [#56](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/56) y [#57](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/57); CU16: [#61](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/61) y [#62](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/62); CU17: [#63](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/63) y [#64](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/64); CU18: [#65](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/65) y [#66](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/66). |
| Pull requests | CU19: [#67](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/67), [#71](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/71), [#177](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/177) y [#178](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/178); CU20: [#75](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/75), [#77](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/77), [#179](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/179) y [#180](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/180). |
| Pull requests | CU21 cliente: [#83](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/83); CU24: [#87](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/87) y [#88](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/88); CU27: [#151](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/151) y [#152](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/152). |
| Pull requests | CU41: [#284](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/284) y [#285](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/285); CU42: [#289](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/289) y [#290](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/290); CU50 servidor: [#322](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/322). |
| Pruebas | He trabajado en las pruebas de los casos de uso de servidor y cliente y en su validación con Maven. En CU14 amplié las pruebas de la pantalla de agendas de realización. Para CU50 se añadió una prueba de regresión para el comportamiento de las necesidades periódicas anuladas. |
| Decisiones y documentación | He participado en la documentación de las decisiones relacionadas con los casos de uso. En CU50 se actualizó D-070 para reflejar las issues y el comportamiento acordado. |
| Gestión de configuración | He creado ramas y pull requests separadas para servidor y cliente cuando correspondía, y he trabajado con issues, actualizaciones desde `develop`, versiones de los módulos y resolución de conflictos. |
| Uso de IA | He utilizado GitHub Copilot como apoyo para preparar código y pruebas. He revisado los cambios y participado en la ejecución de pruebas y en la gestión de las pull requests; el uso de IA se ha declarado en las PR correspondientes. |

### Qué ha ido bien

* Separar el trabajo de servidor y cliente en pull requests distintas ha facilitado revisar e integrar cada parte.
* Seguir la estructura de pruebas del proyecto y utilizar Maven me ha ayudado a comprobar el comportamiento de los casos de uso y a detectar errores antes de integrarlos.
* La revisión de otras personas del equipo ha permitido encontrar aspectos que necesitaban corregirse, como el comportamiento de las solicitudes periódicas anuladas en CU50.
* He mejorado mi manejo de Git y GitHub, especialmente al crear ramas, abrir pull requests, actualizarme desde `develop` y resolver conflictos.

### Qué ha ido mal

* Al principio tuve dudas sobre cómo separar las issues, ramas y pull requests de cliente y servidor. En CU14 se abrió una primera pull request que se cerró antes de completar la separación en las PR de cliente y servidor.
* La integración con `develop` provocó conflictos en archivos compartidos, como `Servidor.java`, `DECISIONS.md` y los `pom.xml`. También tuve que revisar las versiones de los módulos antes de completar algunas PR.
* En CU14 fue necesario ampliar las pruebas de la pantalla después de la implementación inicial.
* En CU50 la revisión detectó un caso límite relacionado con las solicitudes periódicas anuladas. También hubo que corregir detalles de la descripción de la PR y completar la información de decisión, versión y uso de IA.

### Qué cambiaría

* Antes de empezar cada caso de uso, dejaría confirmados el alcance, las issues de cliente y servidor y sus criterios de aceptación.
* Actualizaría la rama desde `develop` con más frecuencia y revisaría los conflictos y las versiones antes de llegar al momento de abrir la PR.
* Prepararía las pruebas junto con la implementación, incluyendo desde el principio los casos límite y las reglas de negocio.
* Antes de solicitar revisión, comprobaría la plantilla completa de la PR, el texto y sus acentos, los enlaces a las issues, la decisión correspondiente y la declaración del uso de IA.
* Actualizaría la wiki y la documentación al terminar cada caso de uso para no dejar esas tareas para más adelante.

## Aitana Macías

### Qué he hecho

| Área | Trabajo |
|---|---|
| Casos de uso (servidor y cliente) | CU02, CU06, CU07, CU11, CU29, CU32 y CU43 |
| Casos de uso (solo servidor) | CU47 |
| Análisis y diseño | Participación en la elaboración de los diagramas de casos de uso y definición de los requisitos, contratos e interfaces de los casos asignados |
| Pruebas | Desarrollo de pruebas unitarias, de integración y de interfaces gráficas. Mejora de la cobertura del CU11 ([#115](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/115)) y del CU29 ([#236](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/236)) |
| Decisiones y documentación | Elaboración y actualización de decisiones en `DECISIONS.md`, especialmente las relativas al estado inicial de las solicitudes, los informes de cancelaciones y la sincronización con el Sistema de admisión ([#78](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/78), [#304](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/304) y [#331](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/331)) |
| Gestión de configuración | Creación de ramas e issues, elaboración de PR, resolución de conflictos y revisión de las comprobaciones del CI |

### Qué ha ido bien

- La separación de los casos de uso en servidor y cliente ha facilitado la implementación, la realización de pruebas y la integración del código con el trabajo de mis compañeros.
- El uso de Maven, JUnit y JaCoCo me ha permitido comprobar el funcionamiento de los casos de uso y detectar errores antes de integrar los cambios.
- La reutilización de clases, servicios y repositorios existentes ha facilitado el desarrollo de los casos de uso de las últimas iteraciones.
- He mejorado mi manejo de Git y GitHub a lo largo del proyecto, especialmente en la gestión de ramas, pull requests y resolución de conflictos.

### Qué ha ido mal

- Al principio tuve dificultades con Git y la configuración del entorno de desarrollo, lo que hizo que algunas tareas requirieran más tiempo del que tenía previsto.
- La modificación simultánea de archivos compartidos, como `Servidor.java`, `DECISIONS.md` y los `pom.xml`, provocó conflictos que hubo que resolver antes de integrar los cambios.
- En algunos casos fue necesario ampliar las pruebas después de la implementación inicial para mejorar la cobertura del código.
- Algunas decisiones y tareas de documentación quedaron pendientes de actualizar mientras avanzaba el desarrollo.

### Qué cambiaría

- Definiría los contratos entre cliente y servidor antes de comenzar la implementación para evitar modificaciones posteriores.
- Desarrollaría las pruebas de forma paralela al código, en lugar de dejar parte de ellas para el final.
- Actualizaría las ramas con mayor frecuencia para reducir los conflictos de integración.
- Mantendría la documentación y las decisiones actualizadas al finalizar cada caso de uso, sin acumular trabajo para las últimas iteraciones.

## Adrián Gutiérrez

