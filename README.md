# Soloknuckle Action

GitHub Action for [Soloknuckle](https://github.com/z99wE/soloknuckle) — runs pre-flight production hygiene checks (secret scanning, lint, typecheck, and tests) in CI.

## Usage

```yaml
name: Soloknuckle Check

on:
  pull_request:
  push:
    branches: [main]

jobs:
  hygiene:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: z99wE/soloknuckle-action@v1.0.0
        with:
          working-directory: '.'
          strict: 'true'
          version: '1.3.5'
```

## Inputs

| Input | Description | Default |
|---|---|---|
| `working-directory` | Directory to run `soloknuckle check` in | `.` |
| `strict` | Pass `--strict` to fail on warnings | `'true'` |
| `version` | Pinned `soloknuckle` npm version | `'1.3.5'` |

## License

ISC
