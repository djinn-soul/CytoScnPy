# Contributing to CytoScnPy

Thank you for your interest in contributing to CytoScnPy!

The full guide lives in
[CONTRIBUTING.md](https://github.com/djinn-soul/CytoScnPy/blob/main/CONTRIBUTING.md)
in the repository. It covers environment setup, the project layout, CI
workflows, VS Code extension and PyO3 development, testing, coverage and
release tooling.

## Quick start

```bash
git clone https://github.com/YOUR_USERNAME/CytoScnPy.git
cd CytoScnPy
uv sync --group dev
uv run maturin develop -m cytoscnpy/Cargo.toml
prek install -f

cargo test
uv run pytest python/tests
prek run --all-files
```
