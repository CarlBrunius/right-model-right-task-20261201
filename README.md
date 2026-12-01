# scilifelab-hackathon-20261201

Template repo for the AI Hackathon on 2026-12-01: https://www.scilifelab.se/event/hackathon-ai-agents-transforming-life-sciences-medicine-and-healthcare/

> **Participants:** create a new repository using this one as a template (top right corner of this page: Use this template -> Create a new repository) and fill in the sections below.

This is a very basic repo to help you get started. Feel free to change anything about it, but please follow the structure for presentation and the project description in this README file.

The technical part is on you.

## Team

_Fill out the info about your team._

**Team name:** Right Model - Right Task

| Name            | Affiliation                           | GitHub                                               |
| --------------- | ------------------------------------- | ---------------------------------------------------- |
| Bangzhuo Tong   | Uppsala University                    | [@BangzhuoTongUU](https://github.com/BangzhuoTongUU) |
| Carl Brunius    | NBIS                                  | [@CarlBrunius](https://github.com/CarlBrunius)       |
| Elise Nordin    | Chalmers University of Technology     | [@elisenordin](https://github.com/elisenordin)       |
| Faruk Dube      | SciLifeLab Uppsala                    | [@ruqse](https://github.com/ruqse)                   |
| Maxime U Garcia | NGI, SciLifeLab, Stockholm University | [@maxulysse](https://github.com/maxulysse)           |
| Prasoon Agarwal | NBIS                                  | [@prasoon2012](https://github.com/prasoon2012)       |

## Project description

> Send each task to the right model, and keep sensitive data away from the wrong one.

Researchers can use Claude, which is capable but costly, or the open models SciLifeLab hosts in Sweden, which are free but slower. In health research, the data also decide which model may see a task, and today each researcher makes that call by hand. We build a router that sorts tasks by who may see them, and a distributor that hands the work to the best model. Guardrails check everything before it reaches a model. Project repository: https://github.com/CarlBrunius/right-model-right-task

## Results / demo

_Screenshot, GIF, or link to a demo video._

## Presentation

Put your slides in [`presentation/`](presentation/) — a PDF is preferred. If the slides live online, add the link to [`presentation/README.md`](presentation/README.md).

## How to run the code in this repository

```bash
# install uv: https://docs.astral.sh/uv/getting-started/installation/
uv sync                   # create .venv and install dependencies
cp .env.example .env      # add the API key from the organizers
uv run check_keys.py      # verify the key works
```

### API key

The organizers provide a key for [SciLifeLab Open LLM](https://openllm.scilifelab.se/), an OpenAI-compatible API. Put it in `.env`, which git ignores, so never commit it:

| Variable           | What it is                                                                                           |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| `OPENLLM_API_KEY`  | Your Open LLM API key                                                                                |
| `OPENLLM_BASE_URL` | Open LLM API address. Keep the default                                                               |
| `OPENLLM_MODEL`    | Optional. The Open LLM model `check_keys.py` tests with. If empty, it uses the first available model |

`check_keys.py` prints `[OK]` with the available models, or `[FAIL]` with the error.
