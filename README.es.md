# Cronista de Recuerdos con Mascotas · ARA 4198

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4198/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4198/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Recuerdos con Mascotas logo">

**Cronista de recuerdos con mascotas con línea de tiempo, fotos descritas, hitos y retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Cronista de recuerdos con mascotas con línea de tiempo, fotos descritas, hitos y retrospectiva. La demo es sin conexión y determinista: misma entrada, misma salida, siempre.

- Fecha cada registro y describe las fotos con palabras: tu yo del futuro agradecerá el contexto, no solo la imagen.
- Tus fotos e historias quedan en este dispositivo: exporta una copia local bajo tu control y comparte recuerdos en público solo cuando de verdad quieras.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, nunca una falla de cuidado.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu mascota o ti se envía a ningún lugar.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:41980> — inglés por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Registros planificados en la línea de tiempo** = `30.0`
- **Registros escritos** = `12.0`
- **Registros por semana** = `3.0`
- **Semanas a cubrir** = `7.0`

Salidas:

- **Registros restantes**: `18.0`
- **Necesario por semana**: `2.57`
- **Proyección de registros**: `30.0`
- **Escrito hasta aquí (%)**: `40.0`

```console
$ ./bin/ara4198 demo
Memories with Pets Chronicler
{"agent": "ara4198", "name": "Memories with Pets Chronicler", "inputs": [30.0, 12.0, 3.0, 7.0], "result": [18.0, 2.57, 30.0, 40.0]}
$ ./bin/ara4198 calculate 30.0 12.0 3.0 7.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4198","port":41980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (inglés por defecto, PT, ES, preferencia guardada en `localStorage`) va integrada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las pruebas fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Los datos de tu mascota y tuyos nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: no sustituye al veterinario y no da diagnóstico ni tratamiento. Las decisiones de salud son con tu veterinario; en una emergencia, busca atención veterinaria de inmediato. Tus fotos e historias quedan en este dispositivo: exporta una copia local bajo tu control y comparte recuerdos en público solo cuando de verdad quieras.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (cálculo central con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, un diff del gráfico y una compilación limpia.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (41xx · Mascotas, Animales Domésticos y Cuidado Animal).
