# Right Model - Right Task - Safe Data

Our project for the [SciLifeLab hackathon on AI agents in life sciences, medicine and healthcare](https://www.scilifelab.se/event/hackathon-ai-agents-transforming-life-sciences-medicine-and-healthcare/), 2026-12-01.

## Team

**Team name:** Right Model - Right Task - Safe Data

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

Health researchers must decide, task by task, whether their data may go to frontier models such as Claude, only to an open model hosted in Sweden, or to no model at all; we build AI agents that make that call and do the work safely.

- **Router:** who may see this task? Sorts each task into public, blindable, unpublished or personal.
- **Distributor:** who should do the typing? Claude plans and reviews; free open models write the code.
- **Sensitive HPC:** personal data stay put. Code goes into the secure cluster and only results come out.
- **Guardrails:** on every arrow into a model, an ID scan and a send gate stop personal data before they leave.

Project repository: https://github.com/CarlBrunius/right-model-right-task

## Results / demo

_Screenshot, GIF, or link to a demo video._

## Presentation

Slides from the project repository: [pitch](https://github.com/CarlBrunius/right-model-right-task/blob/main/slides/pitch.pptx) and [tracks](https://github.com/CarlBrunius/right-model-right-task/blob/main/slides/tracks.pptx).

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
