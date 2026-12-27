# Storm & Flood Preparedness Guide · ARA 5688

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5688/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5688/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Storm & Flood Preparedness Guide logo">

**Interactive storm & flood preparedness guide with educational guidance, myths and truths and FAQs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive storm & flood preparedness guide with educational guidance, myths and truths and FAQs. The demo is offline and deterministic: same input, same output, every time.

- Teach the first safe step, not the whole manual: beginners learn by rehearsing one routine well, with the guide open and the local emergency number visible.
- Storm preparedness is decided on a calm day: which room is safest, what goes in the go-bag, and the route to high ground known before the water rises.
- Progress is information, not pressure: a slower safety week is data for the plan, and rehearsing calmly comes before speed to the deadline. In an emergency, call your local emergency number first.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, routines, health or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:56880> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Topics to learn (storm preparedness steps)** = `26.0`
- **Topics already covered** = `6.5`
- **Topics per week** = `1.0`
- **Weeks of study** = `8.0`

Outputs:

- **Topics left**: `19.5`
- **Needed per week**: `2.44`
- **Projected covered**: `14.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5688 demo
Storm & Flood Preparedness Guide
{"agent": "ara5688", "name": "Storm & Flood Preparedness Guide", "inputs": [26.0, 6.5, 1.0, 8.0], "result": [19.5, 2.44, 14.5, 25.0]}
$ ./bin/ara5688 calculate 26.0 6.5 1.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5688","port":56880}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your home, routines and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It teaches prevention and preparedness only and does not replace emergency services or qualified professionals. In an emergency, call your local emergency number first. Storm preparedness is decided on a calm day: which room is safest, what goes in the go-bag, and the route to high ground known before the water rises.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (56xx · Safety & First Aid, educational).
