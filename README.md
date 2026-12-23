# Disneyland Review Analyser

**Python · Data analysis · Data visualisation · Object-oriented programming**

An academic Python application for exploring Disneyland review records through a terminal-based interface. It demonstrates CSV ingestion, filtering, aggregation, chart generation and structured exports using procedural modules alongside object-oriented design.

## Capabilities

| Area | Implementation |
| --- | --- |
| Review exploration | Filter by park and reviewer location |
| Aggregation | Review counts and average ratings by park, year or location |
| Visualisation | Review distribution, average ratings, reviewer locations and monthly rating patterns |
| Export | Aggregate statistics in TXT, CSV and JSON formats |

## Architecture

The entry point coordinates the text interface, data-processing functions, visualisation routines and aggregate-export classes.

![Architecture of the Disneyland Review Analyser](architecture.svg)

## Source organisation

| Path | Responsibility |
| --- | --- |
| [main.py](main.py) | Application entry point and menu orchestration |
| [tui.py](tui.py) | Text-based menus |
| [process.py](process.py) | CSV loading, filtering and calculations |
| [visual.py](visual.py) | Matplotlib visualisations |
| [classes/ops.py](classes/ops.py) | Review collection and aggregate statistics |
| [classes/exporter.py](classes/exporter.py) | TXT, CSV and JSON export methods |
| `data/disneyland_reviews.csv` | Expected input dataset |

## Local development

Use Python 3 and install Matplotlib in an isolated environment.

```bash
git clone https://github.com/lubiejewskidaniel/Python.git
cd Python
python -m venv .venv
```

Activate the environment (`.venv\Scripts\activate` on Windows or `source .venv/bin/activate` on macOS/Linux), then run:

```bash
python -m pip install matplotlib
python main.py
```

Run from the repository root and ensure the expected CSV is present. Use a graphical environment for interactive charts. The main menu offers data exploration, visualisation, aggregate exports and exit.

## Engineering reflection

The project demonstrates the transition from basic Python functions to modular data processing and object-oriented aggregation. Further work could improve handling of malformed and missing values, separate calculations from terminal input, introduce dependency pinning and automated tests, and clarify dataset provenance and reuse permissions.

This is a historical academic project. Runtime verification and automated test coverage have not been established in this documentation refresh. The aggregate export currently summarises the loaded dataset rather than producing separate aggregates for each park.

**Daniel Lubiejewski** · [GitHub](https://github.com/lubiejewskidaniel) · [Portfolio](https://www.daniellubiejewski.com/)
