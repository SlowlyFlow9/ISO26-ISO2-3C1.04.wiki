# Gestión de configuración

Cómo se controlan los cambios del proyecto: qué se versiona, quién aprueba cada cambio, cómo se numeran las versiones y cómo se publica una release.

Generada el 30/11/2026 (commit `3aadb8e`). Versionado y releases actualizados el 11/12/2026 ([D-071](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/DECISIONS.md)).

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
| `version-del-modulo` | Avisa si en una PR a `develop` algún `pom.xml` no lleva `-SNAPSHOT`, o si en una PR a `main` alguno lo lleva | No: solo avisa |

## 5. Versiones

Usamos versionado semántico (`x.y.z`).

- **El proyecto** tiene la versión del `pom.xml` raíz: `0.N.0`, donde N es el número de la iteración.
- **Cada módulo** (`servidor` y `cliente`) tiene su propia versión en su `pom.xml`.
- **En `develop` las tres versiones llevan `-SNAPSHOT`.** Solo se quita en la release, y en `main` no hay ningún `-SNAPSHOT`.
- **Las versiones suben una vez por iteración**, no en cada PR. Las PR de casos de uso no tocan los `pom.xml`.

### Versiones actuales

| Elemento | En `develop` (entrega final) | En `main` (última release, v1.0.0) |
|---|---|---|
| Proyecto (`pom.xml` raíz) | 1.0.0-SNAPSHOT | 1.0.0 |
| `servidor` | 0.23.0-SNAPSHOT | 0.23.0 |
| `cliente` | 0.22.0-SNAPSHOT | 0.22.0 |

### Releases

Una **release** es una versión cerrada que pasa por `main`: etiqueta `vx.y.z` sobre `main` y [release de GitHub](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases) que indica la versión de `servidor` y de `cliente`.

| Release | Iteración | Fecha | `servidor` | `cliente` |
|---|:--:|:--:|:--:|:--:|
| [v0.3.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.3.0) | Línea base de la arquitectura | 18/11/2026 | 0.3.0 | 0.3.0 |
| [v0.13.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.13.0) | It13 | 11/12/2026 | 0.21.0 | 0.20.0 |
| [v0.14.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.14.0) | It14 | 11/12/2026 | 0.22.0 | 0.21.0 |
| [v1.0.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v1.0.0) | ItN | 13/12/2026 | 0.23.0 | 0.22.0 |

**Cómo salió la v0.13.0.** Se hizo por `main` siguiendo el procedimiento de abajo (PR [#335](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/335), etiqueta sobre el commit `075ac11` de `main`, PR de vuelta [#336](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/336) y PR de versiones [#337](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/337)). Incluye CU45 a CU48. CU50, de la It14, ya estaba fusionado en `develop`: se dejó fuera creando `release/0.13.0` desde el commit anterior a su fusión (`e401abd`) y copiando con `git cherry-pick -m 1` las fusiones de CU46 y CU47, sin revertir nada en `develop`. CU50 entra en la v0.14.0.

**Cómo salió la v0.14.0.** Incluye CU49 y CU50. La PR [#339](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/339) se abrió por error contra `develop` y se fusionó ahí; la release llegó a `main` con una PR nueva desde la misma rama, [#340](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/340), y la etiqueta se puso sobre su commit de fusión (`c2f37c6`). Como `develop` ya tenía el contenido, no hizo falta PR de vuelta. Después la PR [#341](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/341) dejó `develop` en 1.0.0-SNAPSHOT (proyecto), 0.23.0-SNAPSHOT (`servidor`) y 0.22.0-SNAPSHOT (`cliente`). La `v1.0.0` es la entrega del 15/12/2026.

**Cómo salió la v1.0.0.** Incluye la PR [#342](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/342). La release entró en `main` con la PR [#343](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/pull/343) y la etiqueta está sobre su commit de fusión (`efd1381`). Al ser la entrega final no se ha hecho PR de vuelta ni se han subido las versiones de `develop`, que conserva los `-SNAPSHOT`.

### Marcas de iteración (no son releases)

Las etiquetas siguientes se pusieron **sobre `develop`**, no pasaron por `main` y por tanto **no son releases**: solo marcan el commit en el que se cerró cada iteración. Se conservan, y no se ponen más etiquetas en `develop`. En GitHub figuran en la pestaña *Releases* porque se publicaron así antes de este cambio.

Las de las iteraciones 1 a 8 se crearon a posteriori el 30/11/2026, sobre el último commit de `develop` de cada iteración (fecha de «Fin real» de [Planificación](Planificacion)). El commit de la `v0.1.0` y la `v0.2.0` ya es posterior a la vuelta de la release `v0.3.0` a `develop`, por eso sus `pom.xml` dicen `0.4.0-SNAPSHOT` y en Planificación esas iteraciones figuran con la `0.3.0`.

| Etiqueta | Iteración | Fecha del commit | Commit | `servidor` | `cliente` | Nota |
|---|:--:|:--:|:--:|:--:|:--:|---|
| [v0.1.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.1.0) | It1 | 18/11/2026 | [`cd3eb10`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/cd3eb10) | 0.4.0-SNAPSHOT | 0.4.0-SNAPSHOT | A posteriori; comparte commit con v0.2.0 |
| [v0.2.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.2.0) | It2 | 18/11/2026 | [`cd3eb10`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/cd3eb10) | 0.4.0-SNAPSHOT | 0.4.0-SNAPSHOT | A posteriori; comparte commit con v0.1.0 |
| [v0.4.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.4.0) | It4 | 27/11/2026 | [`d37093b`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/d37093b) | 0.4.0-SNAPSHOT | 0.4.0-SNAPSHOT | A posteriori |
| [v0.5.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.5.0) | It5 | 24/11/2026 | [`5bbd131`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/5bbd131) | 0.4.0-SNAPSHOT | 0.4.0-SNAPSHOT | A posteriori; la It5 acabó antes que la It4, por eso su commit es anterior al de v0.4.0 |
| [v0.6.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.6.0) | It6 | 30/11/2026 | [`3aadb8e`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/3aadb8e) | 0.4.0 | 0.4.0 | A posteriori; comparte commit con v0.7.0 y v0.8.0 |
| [v0.7.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.7.0) | It7 | 30/11/2026 | [`3aadb8e`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/3aadb8e) | 0.4.0 | 0.4.0 | A posteriori |
| [v0.8.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.8.0) | It8 | 30/11/2026 | [`3aadb8e`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/3aadb8e) | 0.4.0 | 0.4.0 | A posteriori |
| [v0.9.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.9.0) | It9 | 02/12/2026 | [`fb5d654`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/fb5d654) | 0.6.0 | 0.8.0 |  |
| [v0.10.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.10.0) | It10 | 04/12/2026 | [`3a02816`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/3a02816) | 0.11.0 | 0.12.0 | Incluye también CU38 (It12) y CU44 (It11), fusionados durante la It10 |
| [v0.11.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.11.0) | It11 | 10/12/2026 | [`1f8b330`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/1f8b330) | 0.18.0 | 0.19.0 | CU44 ya estaba en v0.10.0. Incluye también casos de la It12 fusionados en paralelo (CU39, CU41, CU42 y el servidor de CU40) |
| [v0.12.0](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/releases/tag/v0.12.0) | It12 | 10/12/2026 | [`e1efbc1`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/commit/e1efbc1) | 0.18.0 | 0.19.0 |  |

### Procedimiento de release

Se hace al cerrar cada iteración, desde la It13, y también para la entrega (`v1.0.0`). La prepara el coordinador o el secretario.

1. **Cuándo:** cuando los casos de uso de la iteración están fusionados en `develop` y el CI está en verde. Si falta alguno, la iteración se cierra con lo hecho y se anota en la release y en [Planificación](Planificacion).
2. Crear la rama `release/0.N.0` desde `develop`.
3. En la raíz, `mvn versions:set -DnewVersion=0.N.0 -DgenerateBackupPoms=false` (cambia el `pom.xml` raíz y la referencia al padre de los módulos) y quitar `-SNAPSHOT` a mano a la versión de `servidor` y de `cliente`.
4. Comprobar `mvn clean verify`.
5. Abrir la PR a `main`; necesita el CI en verde y la aprobación de otra persona.
6. Poner la etiqueta **sobre `main`** (`git tag -a v0.N.0 -m "v0.N.0"` y `git push origin v0.N.0`) y crear la release en GitHub, indicando en la descripción la versión de `servidor` y la de `cliente`.
7. Abrir la PR de vuelta a `develop`.
8. En una rama `chore/` con su PR, pasar `develop` a `0.(N+1).0-SNAPSHOT` y cada módulo a su siguiente versión `-SNAPSHOT`.
9. Anotar la release en la tabla de arriba y en [Planificación](Planificacion).

### Historial de versiones por caso de uso

Hasta el 10/12/2026 la versión del módulo subía en cada PR; desde [D-071](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/DECISIONS.md) sube una vez por iteración, así que este historial termina en la PR #319.

Hasta el 30/11/2026, `servidor` y `cliente` compartían la versión del proyecto (`0.4.0-SNAPSHOT`), así que **no existió una versión propia por módulo** para los casos de uso siguientes. La PR #220 separó las versiones: `servidor` y `cliente` valen `0.4.0` cada uno y suben un *minor* con cada caso de uso fusionado.

<details>
<summary>Casos de uso fusionados desde la release v0.3.0 (actualizado el 10/12/2026)</summary>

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

**Versiones compartidas.** Dos PR que suben la misma versión y se fusionan casi a la vez dejan el módulo con una sola versión para los dos cambios: le pasó al cliente con #225 y #226 (`0.5.0`, 30/11) y con #249 y #254 (`0.10.0`, 04/12, CU44 y CU08). Volvió a pasar el 09 y el 10/12 con #301 y #305 (cliente `0.18.0`), #302 y #303 (servidor `0.17.0`), #312 y #306 (servidor `0.18.0`) y #307 y #311 (cliente `0.19.0`). No se corrigió a posteriori porque el código de `develop` era correcto. Subir las versiones una vez por iteración evita que vuelva a pasar.

</details>

## 6. Uso de IA y autoría de los cambios

- Cada PR declara en su descripción si se ha usado IA, qué ha hecho y qué ha revisado la persona autora (sección «Uso de IA» de la plantilla de PR). El estado de cada PR está en [Uso de IA](Uso-de-IA).
- El fichero [`CLAUDE.md`](https://github.com/SlowlyFlow9/ISO26-ISO2-3C1.04/blob/develop/CLAUDE.md) del repositorio da contexto a las herramientas de IA y fija sus reglas: no ejecutan `git`, no suben ficheros generados y declaran su uso.
- Los commits se hacen con la cuenta de la universidad.
