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

### Sensitive HPC: how transfers work today, and where we are building

Personal data on a secure cluster stay there: code goes in as a hash-checked bundle, results come out past a disclosure gate, and a person decides what is released. We started from BiancaTransfer, a working tool for this on UPPMAX Bianca, whose current flow is drawn below: four places, two directions, and two lifts done by hand between the wharves. The cluster side is swappable: Bianca today, another NAISS sensitive-data service later. During the day the team split the work into five areas, marked 1 to 5 on the map. Each is its own change in the [project repository](https://github.com/CarlBrunius/right-model-right-task/tree/main/sensitive-hpc). We have not integrated all parts fully yet: they were built in parallel against the same tool, the container change is still under review, and the installers and the wharf mount were written without it.

![The transfer protocol: local project and local wharf on the workstation; cluster wharf and cluster project on the secure cluster; code in by pack_transfer.R, a manual lift and move.sh; results out by postrun.R, a manual lift and stage_review.R; marks 1 to 5 show the work areas](figures/transfer-map.svg)

1. **Installers** (Bangzhuo Tong, Elise Nordin): `install_local.sh` and `install_bianca.sh` set up each host in one command (on Bianca: dry run, then `--apply`), run preflight and write the first baseline. Run on Bianca during the day. Commits [07b78a1](https://github.com/CarlBrunius/right-model-right-task/commit/07b78a1), [a250638](https://github.com/CarlBrunius/right-model-right-task/commit/a250638), [81ab0aa](https://github.com/CarlBrunius/right-model-right-task/commit/81ab0aa).
2. **Containers** (Maxime U Garcia): one pinned container (conda-forge, frozen with Wave as Docker and Singularity images) runs every tool on both hosts through `src/run.sh`, which also settles multi-OS support; `pack_transfer.R --with-sif` carries the image to Bianca, which has no network. [PR #3](https://github.com/CarlBrunius/right-model-right-task/pull/3), under review.
3. **Auto wharf sync** (Prasoon Agarwal, Faruk Dube): with Bianca's wharf mounted on the workstation (`sshfs`, as UPPMAX documents), `pack_transfer.R` writes the bundle straight into the wharf and `stage_review.R` reads results straight out of it, so both lifts by hand go and nothing changes on Bianca. A dropped mount is detected and refused. With the mount, packing results on Bianca becomes the release decision. [PR #6](https://github.com/CarlBrunius/right-model-right-task/pull/6), merged.
4. **Command syntax and simplification** (Carl Brunius): one call per tool, which writes only when the run is clean and otherwise stops with nothing written. Still in development and testing; it will be submitted shortly.
5. **Porting** R and bash to Rust or Python: open, no owner yet.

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
