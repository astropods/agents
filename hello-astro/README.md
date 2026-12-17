# hello-astro

A zero-config starter agent that echoes every message and appends a random joke. No LLM required — deploy immediately.

## Quick start

```bash
ast project start
```

## Project structure

```
hello-astro/
├── agent/
│   ├── adapter.ts       # Agent logic
│   ├── adapter.test.ts  # Adapter unit tests
│   └── index.ts         # Agent entry point
├── astropods.yml        # Agent specification
├── Dockerfile           # Agent container
├── EVALUATION.yaml      # Custom evaluators the platform runs on each trace
├── evaluation/          # Judge prompts that EVALUATION.yaml references
└── package.json
```

## Push and deploy

```bash
ast login
ast blueprint push hello-astro
ast blueprint deploy hello-astro
```
