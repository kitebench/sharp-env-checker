# sharp-env-checker

> Lightweight Python CLI utility (572310) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/kitebench/sharp-env-checker.git
cd sharp-env-checker
pip install .
```

## Usage

```bash
env-checker --input "relay| cache| orbit"
env-checker --verbose
```

## Highlights

- Build `0.8.8` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 kitebench.
