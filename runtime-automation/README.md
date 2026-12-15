# runtime-automation

This directory is intentionally present but holds no `module-*/` stages.

The Showroom runner (`zerotouch-automation`, the `runner` sidecar) requires
`runtime-automation/` to exist before it will start: it answers `/health` with
503 when the directory is missing, and the chart probes `/health` for liveness,
so an absent directory crash-loops the sidecar and the Showroom pod never
becomes Ready.

## What is not implemented here

This lab is tab-driven (Terminal, Console, Gitea, DataSphere). Its readiness
and end-to-end automation lives in `../qa-automation/`, served as
`/stream/qa/healthcheck` and `/stream/qa/e2e`; it does not need Zero Touch
solve/validate modules.

## Contract, if modules are added later

One directory per module, with files the runner serves as `/setup/<module>`,
`/solve/<module>` and `/validate/<module>`:

```
runtime-automation/
├── requirements.txt      # optional: pip install before the first request
├── requirements.yml      # optional: ansible-galaxy collections
└── module-01/
    ├── setup.yml
    ├── solve.yml
    └── validation.yml
```
