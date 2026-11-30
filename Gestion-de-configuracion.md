# Gestión de configuración

Cómo se controlan los cambios del proyecto: qué se versiona, quién aprueba cada cambio, cómo se numeran las versiones y cómo se publica una release.

Generada el 30/11/2026 (commit `3aadb8e`).

## 1. Elementos de configuración

| Elemento | Dónde está | Cómo se cambia |
|---|---|---|
| Código (`servidor` y `cliente`) y pruebas | Repositorio, ramas `develop` y `main` | Pull request con CI en verde y aprobación |
| Decisiones de diseño | `DECISIONS.md` | Pull request; las aprueba el coordinador o el secretario |
| Configuración del repositorio (CI, plantilla de PR, aprobadores) | `.github/` | Pull request; las aprueba el coordinador o el secretario |
| Versiones | `pom.xml` raíz y de cada módulo | Pull request; las aprueba el coordinador o el secretario |
| Contexto para asistentes de IA | `CLAUDE.md` | Pull request; las aprueba el coordinador o el secretario |
| Documentación (planificación, actas, requisitos, diagramas, informes) | Esta wiki | `git push` a la wiki (ver el apartado 3) |

## 2. Ramas y flujo de trabajo

Seguimos Git Flow.

| Rama | Para qué | Quién escribe en ella |
|---|---|---|
| `main` | Versiones estables, las releases | Solo mediante PR desde una rama `release/x.y.z` |
| `develop` | Integración | Solo mediante PR |
| `feature/CUxx-servidor`, `feature/CUxx-cliente` | Un caso de uso en un módulo | La persona responsable del caso de uso |
| `release/x.y.z` | Preparar una release | Quien la prepara (hasta ahora, el coordinador) |
| `chore/…`, `docs/…` | Configuración y documentación | Cualquier miembro |

Cada caso de uso tiene una issue padre y dos hijas (servidor y cliente), y cada una se cierra con su PR (`Closes #n`).

## 3. Quién aprueba los cambios

| Qué se cambia | Quién lo aprueba | Cómo se hace cumplir |
|---|---|---|
| Cualquier PR a `develop` o `main` | **Al menos otra persona del equipo**, distinta de quien la escribió | Protección de rama: 1 aprobación obligatoria, también para administradores |
| Código con pruebas en rojo o con la cobertura de líneas por debajo del 75 % | Nadie: no se puede fusionar | Protección de rama: el check `build` del CI debe estar en verde |
| `.github/`, los `pom.xml`, `DECISIONS.md`, `CLAUDE.md` | **El coordinador (Fernando Izquierdo) o el secretario (Carlos López)** | `.github/CODEOWNERS` con revisión obligatoria de propietarios de código |
| Una release en `main` | Aprobación de otra persona y CI en verde | Protección de `main` (igual que `develop`) |
| Esta wiki | Propuesta, a confirmar en el Acta 10: el coordinador o el secretario revisan los cambios de planificación, actas y configuración antes de publicarlos | La wiki no admite PR: lo que se sube con `git push` queda publicado |

Las protecciones están activas en `develop` y en `main`: 1 aprobación, el check `build`, revisión de propietarios de código y sin excepciones para administradores.

## 4. Integración continua

El workflow `.github/workflows/ci.yml` se ejecuta en cada PR hacia `develop` o `main` y en cada fusión:

| Job | Qué hace | ¿Bloquea la fusión? |
|---|---|---|
| `build` | Compila y ejecuta `mvn clean verify` con pantalla virtual; falla si una prueba falla o si la cobertura de líneas baja del 75 % | Sí |
| `version-del-modulo` | Avisa si la PR modifica `src/main` de un módulo sin subir su versión | No: solo avisa |

## 5. Versiones

Usamos versionado semántico (`x.y.z`).

- **Cada módulo tiene su propia versión** en su `pom.xml`. Toda PR de un caso de uso que modifica el código de un módulo sube el *minor* de la versión de ese módulo (`0.4.0` pasa a `0.5.0`). La versión que queda al fusionar se anota en la tabla de iteraciones de [Planificación](Planificacion).
- **El proyecto** tiene la versión del `pom.xml` raíz, que solo cambia en las releases (`v0.3.0`, `v0.14.0`, `v1.0.0`).

### Versiones actuales

| Elemento | Versión |
|---|---|
| Proyecto (`pom.xml` raíz) | 0.4.0-SNAPSHOT |
| `servidor` | 0.4.0 |
| `cliente` | 0.4.0 |

### Releases

| Release | Fecha | Hito |
|---|---|---|
| v0.3.0 | 18/11/2026 | Línea base de la arquitectura (It3) |
| v0.14.0 | Prevista | Capacidad operacional inicial (It14) |
| v1.0.0 | Prevista, 15/12/2026 | Entrega del producto final (ItN) |

### Procedimiento de release

1. Crear `release/x.y.z` desde `develop`.
2. Subir la versión del proyecto, en la raíz: `mvn versions:set -DnewVersion=x.y.z -DgenerateBackupPoms=false`. Actualiza el `pom.xml` raíz y la referencia al padre de los módulos, y **deja intactas las versiones de los módulos**.
3. Abrir una PR de `release/x.y.z` a `main`; necesita el CI en verde y la aprobación de otra persona.
4. Crear la etiqueta `vx.y.z` sobre `main`.
5. Volver a `develop` mediante una PR que pase el proyecto a la siguiente versión `-SNAPSHOT`.

### Historial de versiones por caso de uso

Hasta el 30/11/2026, `servidor` y `cliente` compartían la versión del proyecto (`0.4.0-SNAPSHOT`), así que **no existió una versión propia por módulo** para los casos de uso siguientes. La PR #220 separó las versiones: `servidor` y `cliente` valen `0.4.0` cada uno y suben un *minor* con cada caso de uso fusionado.

<details>
<summary>Casos de uso fusionados desde la release v0.3.0</summary>

| Fecha de merge | Caso de uso | Módulo | PR | Autor/a | Versión del módulo al fusionar |
|---|---|---|---|---|---|
| 18/11/2026 | CU26 | servidor | #105 | Adriaan967 | 0.4.0-SNAPSHOT (compartida) |
| 18/11/2026 | CU26 | cliente | #106 | Adriaan967 | 0.4.0-SNAPSHOT (compartida) |
| 21/11/2026 | CU29 | servidor | #119 | aitanamacias11 | 0.4.0-SNAPSHOT (compartida) |
| 21/11/2026 | CU01 | cliente | #125 | Adriaan967 | 0.4.0-SNAPSHOT (compartida) |
| 21/11/2026 | CU29 | cliente | #120 | aitanamacias11 | 0.4.0-SNAPSHOT (compartida) |
| 21/11/2026 | CU01 | servidor | #124 | Adriaan967 | 0.4.0-SNAPSHOT (compartida) |
| 23/11/2026 | CU25 | servidor | #129 | SlowlyFlow9 | 0.4.0-SNAPSHOT (compartida) |
| 23/11/2026 | CU25 | cliente | #130 | SlowlyFlow9 | 0.4.0-SNAPSHOT (compartida) |
| 23/11/2026 | CU02 | servidor | #141 | aitanamacias11 | 0.4.0-SNAPSHOT (compartida) |
| 23/11/2026 | CU14 | cliente | #149 | JuanMoraga9 | 0.4.0-SNAPSHOT (compartida) |
| 23/11/2026 | CU02 | cliente | #153 | aitanamacias11 | 0.4.0-SNAPSHOT (compartida) |
| 24/11/2026 | CU35 | servidor | #154 | CarlosLM11 | 0.4.0-SNAPSHOT (compartida) |
| 24/11/2026 | CU35 | cliente | #155 | CarlosLM11 | 0.4.0-SNAPSHOT (compartida) |
| 24/11/2026 | CU36 | servidor | #158 | CarlosLM11 | 0.4.0-SNAPSHOT (compartida) |
| 24/11/2026 | CU36 | cliente | #159 | CarlosLM11 | 0.4.0-SNAPSHOT (compartida) |
| 27/11/2026 | CU27 | servidor | #151 | JuanMoraga9 | 0.4.0-SNAPSHOT (compartida) |
| 27/11/2026 | CU27 | cliente | #152 | JuanMoraga9 | 0.4.0-SNAPSHOT (compartida) |
| 27/11/2026 | CU14 | servidor | #150 | JuanMoraga9 | 0.4.0-SNAPSHOT (compartida) |
| 28/11/2026 | CU04 | cliente | #168 | SlowlyFlow9 | 0.4.0-SNAPSHOT (compartida) |
| 28/11/2026 | CU03 | cliente | #176 | SlowlyFlow9 | 0.4.0-SNAPSHOT (compartida) |
| 28/11/2026 | CU37 | cliente | #198 | CarlosLM11 | 0.4.0-SNAPSHOT (compartida) |
| 28/11/2026 | CU37 | servidor | #199 | CarlosLM11 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU05 | cliente | #201 | CarlosLM11 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU06 | cliente | #215 | aitanamacias11 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU07 | cliente | #217 | aitanamacias11 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU19 | cliente | #178 | JuanMoraga9 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU17 | cliente | #188 | Adriaan967 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU28 | cliente | #206 | NataliaLopez27 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU05 | servidor | #200 | CarlosLM11 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU28 | servidor | #207 | NataliaLopez27 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU20 | cliente | #180 | JuanMoraga9 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU18 | cliente | #190 | Adriaan967 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU06 | servidor | #214 | aitanamacias11 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU07 | servidor | #216 | aitanamacias11 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU19 | servidor | #177 | JuanMoraga9 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU20 | servidor | #179 | JuanMoraga9 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU17 | servidor | #187 | Adriaan967 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU18 | servidor | #189 | Adriaan967 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU04 | servidor | #167 | SlowlyFlow9 | 0.4.0-SNAPSHOT (compartida) |
| 30/11/2026 | CU03 | servidor | #173 | SlowlyFlow9 | 0.4.0-SNAPSHOT (compartida) |

</details>

## 6. Uso de IA y autoría de los cambios

- Cada PR declara en su descripción si se ha usado IA, qué ha hecho y qué ha revisado la persona autora (sección «Uso de IA» de la plantilla de PR). El estado de cada PR está en [Uso de IA](Uso-de-IA).
- El fichero [`CLAUDE.md`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/CLAUDE.md) del repositorio da contexto a las herramientas de IA y fija sus reglas: no ejecutan `git`, no suben ficheros generados y declaran su uso.
- Los commits se hacen con la cuenta de la universidad.
