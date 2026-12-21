# Shade Garden Sowing Calendar · ARA 3482

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Turns a sowing day for shade beds into germination, harvest and succession dates.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Turns a sowing day for shade beds into germination, harvest and succession dates. The demo is offline and deterministic: same input, same output, every time.

- Day-of-year math is a map, not the weather: shift with your climate.
- Germination days assume warmth; cold soil waits.
- Succession sowing turns one harvest into a season of them.
- Write the real dates down; next year you will thank yourself.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:34820> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Sowing day of year (1-365)** = `60.0`
- **Germination (days)** = `12.0`
- **Days to harvest** = `75.0`
- **Succession interval (days)** = `14.0`

Outputs:

- **Germination day**: `72.0`
- **Harvest day**: `135.0`
- **Next sowing day**: `74.0`
- **Season length (days)**: `63.0`

```console
$ ./bin/ara3482 demo
Shade Garden Sowing Calendar
{"agent": "ara3482", "name": "Shade Garden Sowing Calendar", "inputs": [60.0, 12.0, 75.0, 14.0], "result": [72.0, 135.0, 74.0, 63.0]}
$ ./bin/ara3482 calculate 60.0 12.0 75.0 14.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3482","port":34820}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not professional agronomy: spacing, water and dates are starting estimates for a home garden. Soil, climate, cultivar and pests change everything - observe your plants, follow the seed packet and local guidance, and adjust. Nothing here replaces an agronomist for commercial growing.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
