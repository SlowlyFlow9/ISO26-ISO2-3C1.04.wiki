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

## Juan Moraga

## Aitana Nerea Macías

## Adrián Gutiérrez

