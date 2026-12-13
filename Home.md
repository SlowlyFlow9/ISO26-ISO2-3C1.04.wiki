# Introducción al Proyecto

Bienvenidos a la wiki del proyecto **Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM**, un trabajo colaborativo desarrollado por el grupo **3C1.04** como parte de la asignatura de Ingeniería del Software II (curso 2026/27).

El objetivo es desarrollar un sistema cliente-servidor que automatiza el ciclo de una prueba radiológica (solicitud, citación, realización e informe) para pacientes, médicos, personal administrativo y administradores, siguiendo el Proceso Unificado de Desarrollo (PUD).

## Guía de la wiki

- [Equipo y roles](Equipo-y-roles): quiénes somos y cómo nos organizamos.
- [Requisitos y casos de uso](Requisitos-y-casos-de-uso): los 50 requisitos funcionales.
- [Trazabilidad y calidad](Trazabilidad-y-calidad): para cada requisito, su código, sus pruebas y su medida objetiva (completitud, seguridad y fiabilidad).
- [Diagramas por caso de uso](Diagramas-de-casos-de-uso): un diagrama por cada caso de uso y los diagramas generales del cliente y del servidor.
- [Análisis y diseño](Análisis-y-diseño): diagrama de clases de análisis y de secuencia del diseño de los 10 casos de uso principales.
- [Informes de pruebas](Informes-de-pruebas): pruebas y cobertura por módulo y por paquete.
- [Gestión de configuración](Gestion-de-configuracion): ramas, quién aprueba los cambios, CI, versiones y releases.
- [Uso de IA](Uso-de-IA): reglas de uso de herramientas de IA y qué se sabe de su uso en cada pull request.
- [Planificación](Planificacion): iteraciones, horas, costes, plan de calidad, fecha de finalización y calendario de liberaciones.
- [Actas de reuniones](Acta-de-Reuniones-General): reuniones del equipo y acuerdos.
- [Decisiones](Decisiones): enlace al fichero `DECISIONS.md` del repositorio con todas las decisiones del proyecto.
- [Autoevaluación y experiencia](Autoevaluación-y-experiencia): autoevaluación y autocrítica de cada integrante.

## Equipo de Trabajo

- **Fernando Izquierdo Sánchez-Guijaldo** (Coordinador)
- **Carlos López Martín** (Secretario)
- **Natalia López Burgos** (Colaboradora)
- **Juan Moraga García** (Colaborador)
- **Aitana Nerea Macías Espinoza** (Colaboradora)
- **Adrián Gutiérrez Carrión** (Colaborador)

## Roles de trabajo

Somos seis personas sin especialidades fijas: todos participamos en todas las fases y disciplinas del PUD. Los casos de uso de cada iteración se reparten entre los integrantes en las reuniones (ver las actas). Quien desarrolla un caso de uso hace su parte de servidor y de cliente, y otro integrante revisa los cambios mediante pull request: quien implementa no es quien revisa.

- *Requisitos*: los acordamos entre todos en las reuniones del equipo.
- *Análisis y diseño*: los hace el responsable de cada caso de uso y las decisiones relevantes se registran en `DECISIONS.md`.
- *Implementación*: la hace el responsable de cada caso de uso, con herramientas de IA como apoyo y siempre con revisión humana.
- *Pruebas*: pruebas unitarias con JUnit para cada caso de uso, revisadas por otra persona.

## Tecnologías y Herramientas Utilizadas

- **Java 21:** lenguaje del sistema (servidor y cliente).
- **Maven:** construcción multimódulo, con un proyecto padre y los módulos `servidor` y `cliente`.
- **JUnit, Surefire y JaCoCo:** pruebas unitarias, informes de pruebas y cobertura.
- **Swing:** interfaz gráfica del cliente de escritorio.
- **HTTP y JSON (con Gson):** comunicación entre cliente y servidor.
- **Git y GitHub:** control de versiones, ramas, issues, pull requests, wiki y tablero de proyecto.
- **Mermaid:** diagramas UML de la wiki (un diagrama de casos de uso por caso de uso, clases de análisis y secuencia de diseño).
- **Visual Paradigm:** los dos diagramas generales de casos de uso (cliente y servidor).
- **Visual Studio Code y Eclipse:** entornos de desarrollo.
- **Herramientas de IA:** Claude Code, ChatGPT y GitHub Copilot, como apoyo bajo la responsabilidad del equipo.

## Objetivos del Proyecto

1. **Planificación y Organización:** planificar el proyecto con el PUD (iteraciones, horas, costes, fechas y liberaciones) y llevar el avance con issues y un tablero.
2. **Calidad del Software:** cuidar la adecuación funcional, la seguridad y la fiabilidad (ISO/IEC 25010) y comprobarlas con pruebas y una evaluación final (ISO/IEC 25040).
3. **Colaboración Efectiva:** trabajar con Git Flow, pull requests revisadas y reuniones documentadas en actas.
4. **Documentación:** mantener la wiki y el fichero `DECISIONS.md` al día para que el desarrollo sea trazable.

## Estructura del Repositorio

- **Código Fuente:** carpetas `servidor/` (lógica de negocio y servidor HTTP) y `cliente/` (interfaz y comunicación con el servidor), junto con el `pom.xml` del proyecto padre.
- **Pruebas:** en `src/test/java` de cada módulo, con JUnit.
- **Wiki:** esta wiki, con la documentación del proyecto; las decisiones están en `DECISIONS.md`, en la raíz del repositorio.
- **Branches:** `main` guarda las versiones estables y no recibe commits directos; `develop` es la rama de integración; cada funcionalidad se desarrolla en una rama `feature/` y se integra mediante pull request.
