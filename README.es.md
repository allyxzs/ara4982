# Cronista de Minimalismo Aplicado · ARA 4982

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4982/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4982/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Minimalismo Aplicado logo">

**Cronista de minimalismo aplicado con línea de tiempo, hitos, notas y retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Cronista de minimalismo aplicado con línea de tiempo, hitos, notas y retrospectiva. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Escribe el diario de taller mientras está caliente: qué encajó, qué se torció y la nota que agradecerás en la próxima construcción.
- El minimalismo es edición, no vacío: quita hasta que se rompa, devuelve una cosa y da a lo que queda espacio, luz y un motivo.
- El progreso es información, no presión: una semana de taller más lenta es un dato para el plan, y el tiempo de curado y el descanso de manos y ojos van antes que la prisa por la entrega.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu casa, tus planos, tus fotos de la casa o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:49820> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Recuerdos por registrar (rincones minimalistas)** = `36.0`
- **Ya registrados** = `9.0`
- **Registrados por semana** = `3.0`
- **Semanas de la retrospectiva** = `7.0`

Salidas:

- **Falta registrar**: `27.0`
- **Necesario por semana**: `3.86`
- **Proyección de registrados**: `30.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4982 demo
Applied Minimalism Chronicler
{"agent": "ara4982", "name": "Applied Minimalism Chronicler", "inputs": [36.0, 9.0, 3.0, 7.0], "result": [27.0, 3.86, 30.0, 25.0]}
$ ./bin/ara4982 calculate 36.0 9.0 3.0 7.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4982","port":49820}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus planos y fotos de la casa nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y los planos y fotos de la casa quedan solo en este dispositivo. Respeta los derechos de diseño; usa planos comerciales bajo su licencia. Estructura, electricidad y gas son trabajo de profesionales habilitados. El minimalismo es edición, no vacío: quita hasta que se rompa, devuelve una cosa y da a lo que queda espacio, luz y un motivo.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (49xx · Diseño, Objetos e Interiores).
