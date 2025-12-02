# Advent of Code 2025 Progress Tracker

Lightweight repo for solving Advent of Code 2025 in Python and keeping a clear record of daily progress.

## Setup
- Python 3.12+ recommended.
- Create and activate a virtual environment: `python -m venv .venv && source .venv/bin/activate` (Windows: `.\.venv\Scripts\activate`).
- Install project dependencies once they are added to `pyproject.toml`: `pip install -e .` (none are required yet).

## Workflow
- Organize each puzzle by day (e.g., `day01/`, `day02/`), keeping solution code and inputs together.
- Update the progress table below as soon as you finish a part.
- Jot down quick notes on tricky inputs, optimizations, or alternative approaches.

## Progress
| Day | Part 1      | Part 2      | Notes                                      |
| --- |-------------|-------------|--------------------------------------------|
| 01 | [X](day01/) | [X](day01/) | Regex and a own class solves much problems |
| 02 | [X](day02/) | [X](day02/) | Regex is always a solution                 |
| 03 | [ ](day03/) | [ ](day03/) |                                            |
| 04 | [ ](day04/) | [ ](day04/) |                                            |
| 05 | [ ](day05/) | [ ](day05/) |                                            |
| 06 | [ ](day06/) | [ ](day06/) |                                            |
| 07 | [ ](day07/) | [ ](day07/) |                                            |
| 08 | [ ](day08/) | [ ](day08/) |                                            |
| 09 | [ ](day09/) | [ ](day09/) |                                            |
| 10 | [ ](day10/) | [ ](day10/) |                                            |
| 11 | [ ](day11/) | [ ](day11/) |                                            |
| 12 | [ ](day12/) | [ ](day12/) |                                            |
| 13 | [ ](day13/) | [ ](day13/) |                                            |
| 14 | [ ](day14/) | [ ](day14/) |                                            |
| 15 | [ ](day15/) | [ ](day15/) |                                            |
| 16 | [ ](day16/) | [ ](day16/) |                                            |
| 17 | [ ](day17/) | [ ](day17/) |                                            |
| 18 | [ ](day18/) | [ ](day18/) |                                            |
| 19 | [ ](day19/) | [ ](day19/) |                                            |
| 20 | [ ](day20/) | [ ](day20/) |                                            |
| 21 | [ ](day21/) | [ ](day21/) |                                            |
| 22 | [ ](day22/) | [ ](day22/) |                                            |
| 23 | [ ](day23/) | [ ](day23/) |                                            |
| 24 | [ ](day24/) | [ ](day24/) |                                            |
| 25 | [ ](day25/) | [ ](day25/) |                                            |

## Repository Notes
- `pyproject.toml`: project metadata and future dependency list.
- `.gitignore`: ignores Python artifacts, virtual environments, OS noise, and JetBrains files.

## Testing and tooling
- Add tests per day (e.g., `tests/test_day01.py`) and run with `pytest` once added to dependencies.
- Feel free to introduce linting/formatting (ruff, black, or similar) when the codebase grows.
