# Uso de IA

Qué herramientas de IA se usan en el proyecto y qué se sabe de su uso en **cada pull request fusionada**.

Generada el 30/11/2026 a partir de las PR fusionadas en `develop` y `main`.

## Reglas

- **Herramientas:** Claude Code, ChatGPT y GitHub Copilot, como apoyo y siempre con revisión humana ([Home](Home)).
- **Declaración:** toda PR incluye en su descripción la sección «Uso de IA» de la plantilla: si se ha usado, con qué herramienta, qué ha hecho la IA y qué ha revisado, probado o cambiado la persona autora. Es obligatoria desde la PR #219.
- **Commits:** se hacen con la cuenta de la universidad de la persona autora; la IA no ejecuta `git` ni sube cambios (`CLAUDE.md`).
- **Fichero de contexto:** [`CLAUDE.md`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/CLAUDE.md) da contexto y reglas a las herramientas de IA.
- **Responsabilidad:** lo que una IA escribe lo revisa la persona autora y lo aprueba además otra persona del equipo ([Gestión de configuración](Gestion-de-configuracion)).

## Estado de las declaraciones

De las 115 PR fusionadas, **59** tienen alguna información sobre el uso de IA y **56** están pendientes de declarar.

| Estado | PR |
|---|---|
| Consta en los commits o en la PR | 12 |
| Declarada en la PR | 2 |
| Declarada por la persona autora | 45 |
| Pendiente de declarar | 56 |

| Persona | PR | Con información | Pendientes |
|---|---|---|---|
| Adriaan967 | 15 | 15 | 0 |
| CarlosLM11 | 22 | 22 | 0 |
| JuanMoraga9 | 23 | 23 | 0 |
| NataliaLopez27 | 13 | 2 | 11 |
| SlowlyFlow9 | 29 | 15 | 14 |
| aitanamacias11 | 13 | 13 | 0 |

## Qué significa cada estado

| Estado | Significa |
|---|---|
| Declarada en la PR | La descripción de la PR incluye la sección «Uso de IA» |
| Declarada por la persona autora | La persona autora lo ha confirmado y se ha anotado aquí |
| Consta en los commits o en la PR | Hay una coautoría de IA en los commits, commits de Copilot o una mención en la descripción; falta que la persona autora detalle qué hizo la IA |
| Pendiente de declarar | No hay ninguna información: **la persona autora debe rellenarla** |

El estado «Pendiente» no significa que se haya usado IA ni que no: significa que no consta y que solo la persona autora lo sabe.

## Cómo rellenar una PR pendiente

Cada persona completa las filas de sus PR: edita la tabla de abajo y escribe en la última columna qué herramienta se usó y qué hizo la IA (por ejemplo: «ChatGPT propuso los casos de prueba; los revisé y añadí los de permisos» o «No se ha usado IA»). Después cambia el estado a «Declarada por la persona autora». También vale añadir un comentario con esa información en la propia PR.

## Detalle por PR

| PR | Autor/a | Título | Estado | Herramienta y qué hizo la IA |
|---|---|---|---|---|
| [#1](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/1) | Adriaan967 | docs: add initial DECISIONS.md | Declarada por la persona autora | ChatGPT ayudó a preparar la estructura y el contenido inicial de DECISIONS.md; la persona autora incorporó el documento al repositorio. |
| [#2](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/2) | CarlosLM11 | Agregar archivo Decisions.md con plantilla de decisiones del proyecto | Declarada por la persona autora | No se utilizó IA |
| [#3](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/3) | CarlosLM11 | Delete DECISIONS.md | Declarada por la persona autora | No se utilizó IA |
| [#4](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/4) | CarlosLM11 | Rename Decisions.md to DECISIONS.md | Declarada por la persona autora | No se utilizó IA |
| [#6](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/6) | CarlosLM11 | Delete DECISIONS.md | Declarada por la persona autora | No se utilizó IA |
| [#7](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/7) | CarlosLM11 | Create DECISIONS.md | Declarada por la persona autora | No se utilizó IA |
| [#8](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/8) | SlowlyFlow9 | Add issue template for use case documentation | Pendiente de declarar |  |
| [#10](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/10) | CarlosLM11 | Añadir requisitos para las funcionalidades de citas de pacientes. | Declarada por la persona autora | Claude ayudó a formular los requisitos para consultar, confirmar, cancelar y cambiar citas de pacientes; revisé la propuesta e incorporé los requisitos al proyecto. |
| [#11](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/11) | NataliaLopez27 | Decisiones 15/10/2026 | Pendiente de declarar |  |
| [#15](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/15) | CarlosLM11 | build(maven): estructura multimódulo (#12) | Declarada por la persona autora | No se utilizó IA |
| [#16](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/16) | SlowlyFlow9 | Nuevo formato del DECISIONS.md, (es una prueba) | Pendiente de declarar |  |
| [#17](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/17) | SlowlyFlow9 | Actualizar decisiones del proyecto y unificar requisitos | Pendiente de declarar |  |
| [#18](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/18) | NataliaLopez27 | Update decisions on requirements and use cases | Pendiente de declarar |  |
| [#21](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/21) | SlowlyFlow9 | Add decisions D-005 to D-007 regarding patient entity | Pendiente de declarar |  |
| [#22](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/22) | NataliaLopez27 | Update decision entries and add new decisions | Pendiente de declarar |  |
| [#27](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/27) | Adriaan967 | docs: add CU34 protocol decisions (#25) | Declarada por la persona autora | ChatGPT ayudó a redactar las decisiones D-011 y D-012 de CU34; la persona autora las incorporó a DECISIONS.md. |
| [#30](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/30) | NataliaLopez27 | Decisiones CU33 | Pendiente de declarar |  |
| [#31](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/31) | NataliaLopez27 | Decisiones CU33 | Consta en los commits o en la PR | Herramienta: Claude Sonnet 5.5. Falta que la persona autora detalle qué hizo. |
| [#32](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/32) | NataliaLopez27 | He creado la clase TipoPrueba  | Pendiente de declarar |  |
| [#33](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/33) | SlowlyFlow9 | Reconciliar DECISIONS.md con las issues (D-010, D-016 a D-018) | Consta en los commits o en la PR | Herramienta: Claude Sonnet 5.5. Falta que la persona autora detalle qué hizo. |
| [#34](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/34) | SlowlyFlow9 | DECISIONS.md: renumerar D-004 duplicado como D-019 | Consta en los commits o en la PR | Herramienta: Claude Sonnet 5.5. Falta que la persona autora detalle qué hizo. |
| [#35](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/35) | SlowlyFlow9 | DECISIONS.md: citar el Acta 22 en D-005 a D-019 | Consta en los commits o en la PR | Herramienta: Claude Sonnet 5.5. Falta que la persona autora detalle qué hizo. |
| [#46](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/46) | SlowlyFlow9 | CU22 Cliente: alta de pacientes | Consta en los commits o en la PR | Herramienta: Claude Sonnet 5.5. Falta que la persona autora detalle qué hizo. |
| [#47](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/47) | SlowlyFlow9 | CU22 Servidor: alta de pacientes | Pendiente de declarar |  |
| [#48](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/48) | SlowlyFlow9 | Decisiones D-020 a D-024: alta de pacientes (CU22) | Pendiente de declarar |  |
| [#49](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/49) | CarlosLM11 | feature/CU23-Servidor | Declarada por la persona autora | Claude ayudó a implementar el servidor de CU23 para buscar, consultar y modificar pacientes, y sus pruebas; revisé los cambios y ejecuté las pruebas con Maven. |
| [#50](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/50) | CarlosLM11 | feature/CU23-Cliente | Declarada por la persona autora | Claude ayudó a implementar el cliente de CU23 para buscar, consultar y modificar pacientes, y sus pruebas; revisé los cambios y ejecuté las pruebas con Maven. |
| [#51](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/51) | CarlosLM11 | Documentar la decisión sobre las características de calidad ISO 25010 | Declarada por la persona autora | Claude ayudó a redactar la decisión D-025 sobre las características de calidad ISO 25010; revisé el texto y lo incorporé a DECISIONS.md. |
| [#52](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/52) | Adriaan967 | CU34 Servidor: gestionar protocolos de pruebas | Declarada por la persona autora | ChatGPT ayudó a generar el código del servidor de CU34 y sus pruebas unitarias; la persona autora incorporó el código y ejecutó las pruebas con Maven. |
| [#53](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/53) | Adriaan967 | CU34 Cliente: gestionar protocolos de pruebas | Declarada por la persona autora | ChatGPT ayudó a generar el código del cliente de CU34, la interfaz Swing y sus pruebas; la persona autora incorporó el código y ejecutó Maven. |
| [#54](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/54) | NataliaLopez27 | CU33 cliente: pantalla de gestión de tipos de prueba (#28) | Pendiente de declarar |  |
| [#55](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/55) | NataliaLopez27 | CU33 del servidor terminada y compilada | Pendiente de declarar |  |
| [#56](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/56) | JuanMoraga9 | CU15 Servidor: crear informes de paciente | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del servidor de CU15 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#57](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/57) | JuanMoraga9 | CU15 Cliente: pantalla crear informe | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del cliente Swing de CU15 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#61](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/61) | JuanMoraga9 | CU16 Servidor: consultar informes | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del servidor de CU16 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#62](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/62) | JuanMoraga9 | CU16 Cliente: pantalla consultar informes | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del cliente Swing de CU16 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#63](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/63) | JuanMoraga9 | CU17 Servidor: consultar imágenes | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del servidor de CU17 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#64](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/64) | JuanMoraga9 | CU17 Cliente: pantalla consultar imágenes | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del cliente Swing de CU17 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#65](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/65) | JuanMoraga9 | CU18 Servidor: crear imágenes | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del servidor de CU18 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#66](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/66) | JuanMoraga9 | CU18 Cliente: pantalla crear imágenes | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del cliente Swing de CU18 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#67](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/67) | JuanMoraga9 | CU19 Servidor: marcar prueba como realizada | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del servidor de CU19 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#71](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/71) | JuanMoraga9 | CU19 Cliente: pantalla marcar prueba | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del cliente Swing de CU19 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#75](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/75) | JuanMoraga9 | CU20 Servidor: registrar incidencia | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del servidor de CU20 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#77](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/77) | JuanMoraga9 | CU20 Cliente: pantalla registrar incidencia | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del cliente Swing de CU20 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#78](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/78) | aitanamacias11 | Add decision D-026 for initial state of test requests | Declarada por la persona autora | ChatGPT ayudó a preparar y revisar la redacción de la decisión D-026 y la autora incorporó el documento al repositorio. |
| [#79](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/79) | aitanamacias11 | CU11-Servidor: Prescribir pruebas diagnósticas | Declarada por la persona autora | ChatGPT ayudó a desarrollar el servicio de prescripción de pruebas, sus validaciones y pruebas JUnit y la autora incorporó los cambios y ejecutó las comprobaciones. |
| [#80](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/80) | aitanamacias11 | Revise initial state decision for diagnostic test requests | Declarada por la persona autora | ChatGPT ayudó a revisar la redacción de la decisión sobre el estado inicial de las solicitudes y la autora actualizó la documentación. |
| [#81](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/81) | aitanamacias11 | CU11-Cliente: Prescribir pruebas diagnósticas | Declarada por la persona autora | ChatGPT ayudó a desarrollar el cliente de prescripción de pruebas, la interfaz Swing y las pruebas y la autora integró el código y comprobó su funcionamiento. |
| [#83](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/83) | JuanMoraga9 | CU21 Cliente: pantalla consultar estadísticas | Declarada por la persona autora | GitHub Copilot ayudó a generar el código del cliente Swing de CU21 y sus pruebas; la persona autora revisó, incorporó los cambios y gestionó los commits y la PR. |
| [#84](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/84) | SlowlyFlow9 | Quitar el código de CU15 a CU21 (fuera de alcance) | Pendiente de declarar |  |
| [#87](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/87) | JuanMoraga9 | CU24 Cliente: dar de baja a pacientes | Declarada por la persona autora | GitHub Copilot preparó el código del cliente de CU24 y sus pruebas; la persona autora revisó los cambios, ejecutó Maven y gestionó la integración en Git. |
| [#88](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/88) | JuanMoraga9 | CU24 Servidor: dar de baja a pacientes | Declarada por la persona autora | GitHub Copilot preparó el código del servidor de CU24 y sus pruebas; la persona autora revisó los cambios, ejecutó Maven y gestionó la integración en Git. |
| [#89](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/89) | Adriaan967 | CU34 Pruebas: mejorar tests de gestión de protocolos | Declarada por la persona autora | ChatGPT propuso los casos de prueba de CU34 y ayudó a escribir los tests JUnit; la persona autora aplicó los cambios y comprobó los resultados con Maven. |
| [#90](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/90) | SlowlyFlow9 | DECISIONS.md: actualizar D-025 y registrar D-027 a D-029 | Pendiente de declarar |  |
| [#91](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/91) | SlowlyFlow9 | Reestructurar los tests del alta de paciente | Pendiente de declarar |  |
| [#93](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/93) | SlowlyFlow9 | Registrar D-030: modelado de las pruebas de seguimiento | Pendiente de declarar |  |
| [#97](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/97) | SlowlyFlow9 | CU12 Cliente: prescribir pruebas de seguimiento | Pendiente de declarar |  |
| [#98](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/98) | SlowlyFlow9 | CU12 Servidor: prescribir pruebas de seguimiento | Pendiente de declarar |  |
| [#101](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/101) | SlowlyFlow9 | Añadir informes de pruebas y cobertura (surefire, JaCoCo, site) | Consta en los commits o en la PR | Herramienta: Claude Sonnet 5.5. Falta que la persona autora detalle qué hizo. |
| [#105](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/105) | Adriaan967 | CU26 Servidor: gestionar la agenda médica diaria | Declarada por la persona autora | ChatGPT ayudó a generar el código del servidor de CU26, el repositorio, el servicio y sus pruebas; la persona autora incorporó el código y ejecutó Maven. |
| [#106](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/106) | Adriaan967 | CU26 Cliente: gestionar la agenda médica diaria | Declarada por la persona autora | ChatGPT ayudó a generar el código del cliente de CU26, la pantalla de agendas, el servicio simulado y sus pruebas; la persona autora incorporó el código y ejecutó Maven. |
| [#107](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/107) | Adriaan967 | Testing cliente: ampliar cobertura de pruebas | Declarada por la persona autora | ChatGPT ayudó a analizar la cobertura y generar pruebas adicionales del cliente; la persona autora ejecutó Maven y comprobó la cobertura con JaCoCo. |
| [#108](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/108) | CarlosLM11 | CU23: reestructura las pruebas de buscar, consultar y modificar según  | Declarada por la persona autora | Claude ayudó a reorganizar las pruebas de CU23 para buscar, consultar y modificar pacientes; revisé los cambios y ejecuté las pruebas con Maven. |
| [#111](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/111) | NataliaLopez27 | CU13 Servidor: gestionar solicitudes | Pendiente de declarar |  |
| [#112](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/112) | NataliaLopez27 | Feature/cu13 cliente | Pendiente de declarar |  |
| [#113](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/113) | SlowlyFlow9 | Release 0.3.0: línea base de la arquitectura | Consta en los commits o en la PR | Herramienta: Claude Sonnet 5.5, Copilot. Falta que la persona autora detalle qué hizo. |
| [#114](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/114) | SlowlyFlow9 | Volver la release 0.3.0 a develop y pasar a 0.4.0-SNAPSHOT | Pendiente de declarar |  |
| [#115](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/115) | aitanamacias11 | CU11 – Pruebas: Mejorar tests del repositorio y servicio | Declarada por la persona autora | ChatGPT ayudó a ampliar los casos de prueba JUnit del repositorio y del servicio de solicitudes y la autora ejecutó las pruebas y verificó los resultados. |
| [#119](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/119) | aitanamacias11 | CU29 – Servidor: Gestión de huecos de agenda | Declarada por la persona autora | ChatGPT ayudó a desarrollar el servidor de gestión de huecos, sus validaciones y pruebas y la autora incorporó el código y comprobó su funcionamiento. |
| [#120](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/120) | aitanamacias11 | CU29 – Cliente: Gestión de huecos de agenda | Declarada por la persona autora | ChatGPT ayudó a desarrollar la pantalla Swing de gestión de huecos, la comunicación HTTP y las pruebas y la autora incorporó los cambios y realizó las comprobaciones. |
| [#124](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/124) | Adriaan967 | CU01 Servidor: consultar citas | Declarada por la persona autora | ChatGPT ayudó a generar el código del servidor de CU01 y sus pruebas de consulta, identidad y permisos; la persona autora incorporó el código y ejecutó Maven. |
| [#125](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/125) | Adriaan967 | CU01 Cliente: consultar citas | Declarada por la persona autora | ChatGPT ayudó a generar el código del cliente de CU01, la pantalla de consulta de citas y sus pruebas; la persona autora incorporó el código y comprobó los resultados de Maven y JaCoCo. |
| [#129](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/129) | SlowlyFlow9 | CU25 Servidor: gestionar las citas de un paciente | Declarada por la persona autora | Claude Code escribió el servidor de CU25 y sus pruebas; la persona autora lo revisó y lo subió. |
| [#130](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/130) | SlowlyFlow9 | CU25 Cliente: gestionar las citas de un paciente | Declarada por la persona autora | Claude Code escribió el cliente de CU25 y sus pruebas; la persona autora lo revisó y lo subió. |
| [#140](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/140) | SlowlyFlow9 | Ignorar target/ y quitar sus ficheros del repositorio | Pendiente de declarar |  |
| [#141](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/141) | aitanamacias11 | CU02 – Servidor: Confirmar citas | Declarada por la persona autora | ChatGPT ayudó a desarrollar la confirmación de citas en el servidor, sus validaciones y pruebas y la autora incorporó el código y comprobó los resultados. |
| [#149](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/149) | JuanMoraga9 | CU14 cliente: gestionar agendas de realización | Declarada por la persona autora | GitHub Copilot preparó la implementación del cliente de CU14 y sus pruebas; la persona autora revisó los cambios, ejecutó Maven y gestionó la PR. |
| [#150](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/150) | JuanMoraga9 | CU14 servidor: gestionar agendas de realización | Declarada por la persona autora | GitHub Copilot preparó la implementación del servidor de CU14 y sus pruebas; la persona autora revisó los cambios, resolvió manualmente los conflictos con develop (Servidor.java y DECISIONS.md) y ejecutó Maven. |
| [#151](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/151) | JuanMoraga9 | CU27 servidor: gestionar listas de espera | Declarada por la persona autora | GitHub Copilot preparó la implementación del servidor de CU27 y sus pruebas; la persona autora revisó los cambios, resolvió manualmente el conflicto con develop en Servidor.java y ejecutó Maven. |
| [#152](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/152) | JuanMoraga9 | CU27 cliente: gestionar listas de espera | Declarada por la persona autora | GitHub Copilot preparó la implementación del cliente de CU27 y sus pruebas; la persona autora revisó los cambios, ejecutó Maven y gestionó la PR. |
| [#153](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/153) | aitanamacias11 | CU02 – Cliente: Confirmar citas | Declarada por la persona autora | ChatGPT ayudó a implementar la confirmación de citas en el cliente, la interfaz Swing y las pruebas y la autora integró el código y realizó las comprobaciones. |
| [#154](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/154) | CarlosLM11 | CU35 servidor: configurar horario del servicio en servidor | Consta en los commits o en la PR | GitHub Copilot ayudó a implementar el servidor de CU35 y sus pruebas; revisé e incorporé los cambios y ejecuté las pruebas con Maven |
| [#155](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/155) | CarlosLM11 | CU35 – Cliente: Configurar los horarios del servicio | Consta en los commits o en la PR | GitHub Copilot ayudó a implementar el cliente Swing de CU35 y sus pruebas; revisé e incorporé los cambios y ejecuté las pruebas con Maven |
| [#156](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/156) | CarlosLM11 | D-033 - Documentar decisión del horario del servicio | Declarada por la persona autora | GitHub Copilot ayudó a redactar la decisión D-033 sobre la configuración de los horarios del servicio; revisé y ajusté el texto antes de incorporarlo a DECISIONS.md. |
| [#157](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/157) | CarlosLM11 | D-034 - Documentar políticas de citación | Declarada por la persona autora | GitHub Copilot ayudó a redactar la decisión D-034 sobre las políticas de citación; revisé y ajusté el texto antes de incorporarlo a DECISIONS.md. |
| [#158](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/158) | CarlosLM11 | CU36 – Servidor: Configurar las políticas de citación | Consta en los commits o en la PR | GitHub Copilot ayudó a implementar el servidor de CU36 y sus pruebas; revisé e incorporé los cambios y ejecuté las pruebas con Maven. |
| [#159](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/159) | CarlosLM11 | CU36 – Cliente: Configurar las políticas de citación | Consta en los commits o en la PR | GitHub Copilot ayudó a implementar el cliente Swing de CU36 y sus pruebas; revisé e incorporé los cambios y ejecuté las pruebas con Maven. |
| [#160](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/160) | SlowlyFlow9 | Corregir la numeración de decisiones: registrar CU13 y renumerar CU14 | Declarada por la persona autora | Claude Code redactó las decisiones de CU13 y corrigió las referencias; la persona autora lo revisó. |
| [#167](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/167) | SlowlyFlow9 | CU04 servidor: cancelar cita | Declarada por la persona autora | Claude Code escribió el servidor de CU04, sus pruebas y la decisión D-045; la persona autora lo revisó. |
| [#168](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/168) | SlowlyFlow9 | CU04 cliente: cancelar cita | Declarada por la persona autora | Claude Code escribió el cliente de CU04 y sus pruebas; la persona autora lo revisó. |
| [#173](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/173) | SlowlyFlow9 | CU03 servidor: cambiar cita | Declarada por la persona autora | Claude Code escribió el servidor de CU03, sus pruebas y la decisión D-046; la persona autora lo revisó. |
| [#176](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/176) | SlowlyFlow9 | CU03 cliente: cambiar cita | Declarada por la persona autora | Claude Code escribió el cliente de CU03 y sus pruebas; la persona autora lo revisó. |
| [#177](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/177) | JuanMoraga9 | CU19 servidor: marcar una prueba como realizada | Declarada por la persona autora | GitHub Copilot guió y preparó parte de la implementación del servidor de CU19 y sus pruebas; la persona autora creó el commit, resolvió conflictos al fusionar develop y comprobó los tests con Maven. |
| [#178](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/178) | JuanMoraga9 | CU19 cliente: marcar una prueba como realizada | Declarada por la persona autora | GitHub Copilot preparó el código del cliente de CU19 y sus pruebas; la persona autora revisó los cambios, creó el commit y comprobó los tests con Maven. |
| [#179](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/179) | JuanMoraga9 | CU20 servidor: Registrar incidencias en pruebas  | Declarada por la persona autora | GitHub Copilot preparó el código del servidor de CU20 y sus pruebas; la persona autora creó el commit inicial, se resolvieron conflictos con DECISIONS.md y Servidor.java, y se comprobaron los tests con Maven. |
| [#180](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/180) | JuanMoraga9 | CU20 cliente: Registrar incidencias en pruebas | Declarada por la persona autora | GitHub Copilot preparó el código del cliente de CU20 y sus pruebas; la persona autora revisó los cambios, creó el commit y comprobó los tests con Maven. |
| [#187](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/187) | Adriaan967 | CU17 Servidor: consultar imágenes de pruebas | Declarada por la persona autora | ChatGPT generó el código del servidor de CU17 y sus pruebas de repositorio, servicio y HTTP; la persona autora incorporó el código y comprobó los resultados de Maven y JaCoCo. |
| [#188](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/188) | Adriaan967 | CU17 Cliente: consultar imágenes de pruebas | Declarada por la persona autora | ChatGPT generó el código del cliente de CU17, el visor de imágenes y sus pruebas; la persona autora incorporó el código y comprobó los resultados de Maven y JaCoCo. |
| [#189](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/189) | Adriaan967 | CU18 Servidor: crear imágenes de pruebas | Declarada por la persona autora | ChatGPT generó el código del servidor de CU18 y sus pruebas, y ayudó a corregir los fallos de validación de Content-Type; la persona autora aplicó la corrección y volvió a ejecutar Maven. |
| [#190](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/190) | Adriaan967 | CU18 Cliente: crear imágenes de pruebas | Declarada por la persona autora | ChatGPT generó el código del cliente de CU18, el selector y cargador de imágenes y sus pruebas; la persona autora incorporó el código y comprobó los resultados de Maven y JaCoCo. |
| [#191](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/191) | Adriaan967 | CU17 y CU18: decisiones de diseño y gestión de imágenes | Declarada por la persona autora | ChatGPT ayudó a redactar las decisiones D-043 y D-044 de CU17 y CU18; la persona autora las incorporó a DECISIONS.md y creó la PR. |
| [#198](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/198) | CarlosLM11 | CU37 Cliente: gestionar reglas de prioridad | Declarada por la persona autora | GitHub Copilot ayudó a implementar el cliente de CU37 y sus pruebas; revisé e incorporé los cambios y ejecuté las pruebas con Maven. |
| [#199](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/199) | CarlosLM11 | CU37 Servidor: administrar reglas de prioridad | Declarada por la persona autora | GitHub Copilot ayudó a implementar el servidor de CU37 y sus pruebas; revisé e incorporé los cambios y ejecuté las pruebas con Maven. |
| [#200](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/200) | CarlosLM11 | CU05 Servidor: consultar notificaciones del paciente | Declarada por la persona autora | GitHub Copilot ayudó a implementar el servidor de CU05 y sus pruebas; revisé e incorporé los cambios y ejecuté las pruebas con Maven. |
| [#201](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/201) | CarlosLM11 | CU05 Cliente: consultar notificaciones del paciente | Declarada por la persona autora | GitHub Copilot ayudó a implementar el cliente de CU05 y sus pruebas; revisé e incorporé los cambios y ejecuté las pruebas con Maven. |
| [#205](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/205) | NataliaLopez27 | Add decisions D-038 and D-039 for priority management | Pendiente de declarar |  |
| [#206](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/206) | NataliaLopez27 | Realizacion implementacion de la gestion de prioridades | Pendiente de declarar |  |
| [#207](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/207) | NataliaLopez27 | CU28- Servidor gestion de prioridades | Consta en los commits o en la PR | Herramienta: Claude Opus 5.5. Falta que la persona autora detalle qué hizo. |
| [#214](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/214) | aitanamacias11 | CU06 – Servidor: Consultar historial de pruebas realizadas | Declarada por la persona autora | ChatGPT generó borradores del servicio, la comunicación HTTP y las pruebas de CU06 Servidor y la autora incorporó el código, ejecutó los tests y comprobó Maven y Git. |
| [#215](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/215) | aitanamacias11 | CU06 – Cliente: Consultar historial de pruebas realizadas | Declarada por la persona autora  | ChatGPT generó borradores del servicio HTTP, la pantalla Swing y las pruebas de CU06 Cliente y la autora incorporó los archivos y ejecutó las comprobaciones. |
| [#216](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/216) | aitanamacias11 | CU07 – Servidor: Comunicar incidencias | Declarada por la persona autora | ChatGPT generó borradores de los modelos, servicios, repositorio, HTTP y pruebas de CU07 Servidor y la autora incorporó el código y verificó las pruebas. | 
| [#217](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/217) | aitanamacias11 | CU07 – Cliente: Comunicar incidencias | Declarada por la persona autora | ChatGPT generó borradores del formulario Swing, el servicio HTTP y las pruebas de CU07 Cliente y la autora incorporó los cambios y comprobó los resultados. |
| [#218](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/218) | CarlosLM11 | Documenta decisiones de CU37 y CU05 | Declarada por la persona autora | GitHub Copilot ayudó a redactar las decisiones D-042 (CU37) y D-047 (CU05), y a actualizar D-038 para reflejar que se pueden subir y bajar prioridades; revisé e incorporé los cambios en DECISIONS.md. |
| [#219](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/219) | SlowlyFlow9 | Configuración del repositorio: CI, aprobaciones, plantilla de PR y fic | Declarada en la PR | Claude (Claude Code) ha redactado el workflow, la plantilla, CODEOWNERS, el README, CLAUDE.md y la decisión D-048. |
| [#220](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/220) | SlowlyFlow9 | Versiones independientes por módulo y aviso en el CI | Declarada en la PR | Claude (Claude Code) ha escrito el job del CI, la documentación y ha probado el procedimiento de versiones. |
## Actualización de Adrián - 10/12/2026

| PR | Autor/a | Título | Estado | Herramienta y qué hizo la IA |
|---|---|---|---|---|
| #227 | Adriaan967 | CU26 Cliente: mejorar pruebas de agendas | Declarada en la PR | ChatGPT ayudó a adaptar la pantalla y ampliar las pruebas JUnit. |
| #228 | Adriaan967 | CU34 Cliente: mejorar pruebas de protocolos | Declarada en la PR | ChatGPT ayudó a adaptar la pantalla y ampliar las pruebas JUnit. |
| #239 | Adriaan967 | Ratificación de decisiones | Declarada en la PR | ChatGPT ayudó a revisar las decisiones y las actas. |
| #246 | Adriaan967 | CU38 Servidor: gestionar roles | Declarada en la PR | ChatGPT ayudó a implementar el servidor, las decisiones y las pruebas. |
| #247 | Adriaan967 | CU38 Cliente: gestionar roles | Declarada en la PR | ChatGPT ayudó a implementar los servicios, la interfaz Swing y las pruebas. |
| #248 | Adriaan967 | CU44 Servidor: generar reportes de uso | Declarada en la PR | ChatGPT ayudó a implementar el servidor, los servicios y las pruebas. |
| #249 | Adriaan967 | CU44 Cliente: generar reportes de uso | Declarada en la PR | ChatGPT ayudó a implementar la interfaz Swing, los servicios y las pruebas. |
| #259 | Adriaan967 | CU44: corrección de iteración | Declarada en la PR | ChatGPT ayudó a revisar las decisiones y la planificación. |