# flow-env-checker

> Lightweight Python CLI utility (26b303) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/kallen-dev86/flow-env-checker.git
cd flow-env-checker
pip install .
```

## Usage

```bash
env-checker --input "echo; vertex; ledger"
env-checker --verbose
```

## Highlights

- Build `0.3.3` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 kallen-dev86.
