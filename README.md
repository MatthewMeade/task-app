# task-app

A collaborative task management app. See [docs/README.md](docs/README.md) for what it is and where it's headed.

## Development

### Dependencies

- [adr-tools](https://github.com/npryce/adr-tools): `sudo apt install adr-tools`. It finds the ADR folder through `.adr-dir` at the repo root.

### Docs

| Path | What |
|---|---|
| `docs/README.md` | Product: what the app is and where it's headed |
| `docs/ideas/` | One file per idea, with a status |
| `docs/architecture/ARCHITECTURE.md` | How the system works today |
| `docs/architecture/adrs/` | Architecture decision records |
| `docs/milestones/NN-name/` | `requirements.md` and `progress.md` per milestone |

### Commands

```sh
adr new "Title"                         # new ADR, status Proposed
adr new -s 3 "Title"                    # new ADR that supersedes ADR 3
adr list                                # list ADRs

scripts/new-doc idea "Title"            # docs/ideas/<slug>.md, status raw
scripts/new-doc milestone "Title"       # docs/milestones/NN-<slug>/
```

Templates live in `docs/ideas/_template.md`, `docs/milestones/_template/` and `docs/architecture/adrs/templates/template.md`.
