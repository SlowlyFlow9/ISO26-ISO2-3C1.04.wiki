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
- **El proyecto** tiene la versión del `pom.xml` raíz, que solo cambia en las releases que pasan por `main` (`v0.3.0` y `v1.0.0`). Las releases de iteración (`v0.N.0`) son etiquetas y no lo cambian.

### Versiones actuales

| Elemento | Versión |
|---|---|
| Proyecto (`pom.xml` raíz) | 0.4.0-SNAPSHOT |
| `servidor` | 0.6.0 |
| `cliente` | 0.8.0 |
### Releases

Cada iteración se cierra con una release `v0.N.0` (N es el número de la iteración) y la entrega final es `v1.0.0`. Cada release es una etiqueta de Git y una [release de GitHub](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases) con la lista de PR que incluye.

Las releases de las iteraciones 1 a 8 se crearon **a posteriori el 30/11/2026**, sobre el último commit de `develop` de cada iteración (fecha de «Fin real» de [Planificación](Planificacion)). Como varias iteraciones acabaron el mismo día, comparten commit.

| Release | Iteración | Fecha del commit | Commit | Nota |
|---|:--:|:--:|:--:|---|
| [v0.1.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.1.0) | It1 | 18/11/2026 | [`cd3eb10`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/cd3eb10) | A posteriori; comparte commit con v0.2.0 |
| [v0.2.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.2.0) | It2 | 18/11/2026 | [`cd3eb10`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/cd3eb10) | A posteriori; comparte commit con v0.1.0 |
| [v0.3.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.3.0) | It3 | 18/11/2026 | [`c0a69f0`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/c0a69f0) | Línea base de la arquitectura; se publicó el 18/11, antes de cerrar la It3 (21/11) |
| [v0.4.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.4.0) | It4 | 27/11/2026 | [`d37093b`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/d37093b) | A posteriori |
| [v0.5.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.5.0) | It5 | 24/11/2026 | [`5bbd131`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/5bbd131) | A posteriori; la It5 acabó antes que la It4, por eso su commit es anterior al de v0.4.0 |
| [v0.6.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.6.0) | It6 | 30/11/2026 | [`3aadb8e`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/3aadb8e) | A posteriori; comparte commit con v0.7.0 y v0.8.0 |
| [v0.7.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.7.0) | It7 | 30/11/2026 | [`3aadb8e`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/3aadb8e) | A posteriori |
| [v0.8.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.8.0) | It8 | 30/11/2026 | [`3aadb8e`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/3aadb8e) | A posteriori |
| [v0.9.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.9.0) | It9 | 02/12/2026 | [`fb5d654`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/fb5d654) | |
| [v0.10.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.10.0) | It10 | 04/12/2026 | [`3a02816`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/3a02816) | Incluye también CU38 (It12) y CU44 (It11), fusionados durante la It10 |
| [v0.11.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.11.0) | It11 | 10/12/2026 | [`1f8b330`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/1f8b330) | CU44 ya estaba en v0.10.0. Incluye también casos de la It12 fusionados en paralelo (CU39, CU41, CU42 y el servidor de CU40) |
| [v0.12.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.12.0) | It12 | 10/12/2026 | [`e1efbc1`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/e1efbc1) | Es la marcada como *Latest* |
| v0.13.0 y v0.14.0 | It13 e It14 | Previstas para el 11 y el 12/12/2026 | | Se crean al cerrar cada iteración |
| v1.0.0 | ItN | Prevista, 15/12/2026 | | Entrega del producto final |

### Procedimiento de release

**A. Release de iteración (`v0.N.0`)**

1. **Cuándo:** cuando todos los casos de uso de la iteración están fusionados en `develop` y el CI está en verde. Si falta alguno, la iteración se cierra con lo hecho: los casos de uso que faltan pasan a la siguiente y se anota en la release y en «Fin real» de [Planificación](Planificacion).
2. Con `develop` actualizado, comprobar `mvn clean verify`.
3. Etiquetar el commit de cierre: `git tag -a v0.N.0 -m "Iteración N"` y `git push origin v0.N.0`.
4. Crear la release en GitHub: `gh release create v0.N.0 --title "v0.N.0: iteración N" --verify-tag --generate-notes --notes-start-tag <release anterior>`. La última creada se marca como *Latest*.
5. Anotarla en la tabla de [Planificación](Planificacion) y en la de arriba.
6. **Quién:** el coordinador o el secretario (propuesta, a confirmar en el Acta 10). Una etiqueta no pasa por PR ni por el CI, por eso la comprobación del paso 2 es obligatoria.
7. Estas releases **no cambian los `pom.xml`**: la versión de cada módulo sigue subiendo con sus PR de casos de uso.

**B. Release final a `main` (`v1.0.0`)**

1. Crear `release/x.y.z` desde `develop`.
2. Subir la versión del proyecto, en la raíz: `mvn versions:set -DnewVersion=x.y.z -DgenerateBackupPoms=false`. Actualiza el `pom.xml` raíz y la referencia al padre de los módulos, y **deja intactas las versiones de los módulos**.
3. Abrir una PR de `release/x.y.z` a `main`; necesita el CI en verde y la aprobación de otra persona.
4. Crear la etiqueta `vx.y.z` sobre `main` y su release en GitHub.
5. Volver a `develop` mediante una PR que pase el proyecto a la siguiente versión `-SNAPSHOT`.

### Historial de versiones por caso de uso

Hasta el 30/11/2026, `servidor` y `cliente` compartían la versión del proyecto (`0.4.0-SNAPSHOT`), así que **no existió una versión propia por módulo** para los casos de uso siguientes. La PR #220 separó las versiones: `servidor` y `cliente` valen `0.4.0` cada uno y suben un *minor* con cada caso de uso fusionado.

<details>
<summary>Casos de uso fusionados desde la release v0.3.0 (actualizado el 04/12/2026)</summary>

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
| 30/11/2026 | CU15 | cliente | #225 | NataliaLopez27 | 0.5.0 (compartida con #226) |
| 30/11/2026 | CU14 (pruebas) | cliente | #226 | JuanMoraga9 | 0.5.0 (compartida con #225) |
| 30/11/2026 | CU26 (pruebas) | cliente | #227 | Adriaan967 | 0.6.0 |
| 30/11/2026 | CU15 | servidor | #229 | NataliaLopez27 | 0.5.0 |
| 30/11/2026 | CU34 (pruebas) | cliente | #228 | Adriaan967 | 0.7.0 |
| 02/12/2026 | CU16 | servidor | #235 | NataliaLopez27 | 0.6.0 |
| 02/12/2026 | CU16 | cliente | #234 | NataliaLopez27 | 0.8.0 |
| 04/12/2026 | CU38 | servidor | #246 | Adriaan967 | 0.7.0 |
| 04/12/2026 | CU38 | cliente | #247 | Adriaan967 | 0.9.0 |
| 04/12/2026 | CU44 | servidor | #248 | Adriaan967 | 0.8.0 |
| 04/12/2026 | CU44 | cliente | #249 | Adriaan967 | 0.10.0 (compartida con #254) |
| 04/12/2026 | CU08 | cliente | #254 | SlowlyFlow9 | 0.10.0 (compartida con #249) |
| 04/12/2026 | CU08 | servidor | #253 | SlowlyFlow9 | 0.9.0 |
| 04/12/2026 | CU09 | servidor | #258 | SlowlyFlow9 | 0.10.0 |
| 04/12/2026 | CU09 | cliente | #260 | SlowlyFlow9 | 0.11.0 |
| 04/12/2026 | CU10 | servidor | #264 | SlowlyFlow9 | 0.11.0 |
| 04/12/2026 | CU10 | cliente | #265 | SlowlyFlow9 | 0.12.0 |
| 05/12/2026 | CU21 | servidor | #275 | CarlosLM11 | 0.12.0 |
| 05/12/2026 | CU21 | cliente | #276 | CarlosLM11 | 0.13.0 |
| 05/12/2026 | CU30 | servidor | #277 | CarlosLM11 | 0.13.0 |
| 05/12/2026 | CU30 | cliente | #278 | CarlosLM11 | 0.14.0 |
| 05/12/2026 | CU31 | servidor | #279 | CarlosLM11 | 0.14.0 |
| 05/12/2026 | CU31 | cliente | #280 | CarlosLM11 | 0.15.0 |
| 07/12/2026 | CU41 | servidor | #284 | JuanMoraga9 | 0.15.0 |
| 07/12/2026 | CU41 | cliente | #285 | JuanMoraga9 | 0.16.0 |
| 07/12/2026 | CU42 | servidor | #289 | JuanMoraga9 | 0.16.0 |
| 07/12/2026 | CU42 | cliente | #290 | JuanMoraga9 | 0.17.0 |
| 09/12/2026 | CU39 | cliente | #301 | NataliaLopez27 | 0.18.0 (compartida con #305) |
| 09/12/2026 | CU32 | cliente | #305 | aitanamacias11 | 0.18.0 (compartida con #301) |
| 09/12/2026 | CU39 | servidor | #302 | NataliaLopez27 | 0.17.0 (compartida con #303) |
| 09/12/2026 | CU32 | servidor | #303 | aitanamacias11 | 0.17.0 (compartida con #302) |
| 10/12/2026 | CU43 | cliente | #307 | aitanamacias11 | 0.19.0 (compartida con #311) |
| 10/12/2026 | CU40 | servidor | #312 | NataliaLopez27 | 0.18.0 (compartida con #306) |
| 10/12/2026 | CU43 | servidor | #306 | aitanamacias11 | 0.18.0 (compartida con #312) |
| 10/12/2026 | CU40 | cliente | #311 | NataliaLopez27 | 0.19.0 (compartida con #307) |
| 10/12/2026 | CU48 | servidor | #316 | Adriaan967 | 0.19.0 |
| 10/12/2026 | CU45 | servidor | #319 | SlowlyFlow9 | 0.20.0 |

**Versiones compartidas.** Dos PR que suben la misma versión y se fusionan casi a la vez dejan el módulo con una sola versión para los dos cambios: le pasó al cliente con #225 y #226 (`0.5.0`, 30/11) y con #249 y #254 (`0.10.0`, 04/12, CU44 y CU08). Volvió a pasar el 09 y el 10/12 con #301 y #305 (cliente `0.18.0`), #302 y #303 (servidor `0.17.0`), #312 y #306 (servidor `0.18.0`) y #307 y #311 (cliente `0.19.0`). No se ha corregido a posteriori porque el código de `develop` es correcto y la siguiente PR ya sube a la versión libre (#260, cliente `0.11.0`). Para evitarlo, quien fusiona en segundo lugar debe actualizar su rama con `develop` y subir a la siguiente versión antes de fusionar.

</details>

## 6. Uso de IA y autoría de los cambios

- Cada PR declara en su descripción si se ha usado IA, qué ha hecho y qué ha revisado la persona autora (sección «Uso de IA» de la plantilla de PR). El estado de cada PR está en [Uso de IA](Uso-de-IA).
- El fichero [`CLAUDE.md`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/CLAUDE.md) del repositorio da contexto a las herramientas de IA y fija sus reglas: no ejecutan `git`, no suben ficheros generados y declaran su uso.
- Los commits se hacen con la cuenta de la universidad.
