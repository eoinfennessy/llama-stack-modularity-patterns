# Extend a Distribution Package

The simplest pattern. Define a Python project whose dependencies include both the base distribution and the additional provider. Install them together into a virtual environment using standard Python tooling, or build and publish the package to a Python package index.

## How It Works

The `pyproject.toml` in this directory declares two dependencies:

- `llama-stack-distribution-eoin` — the base distribution (which itself depends on `llama-stack` core and its providers)
- `llama-stack-provider-vector-io-faiss` — the FAISS vector IO provider

When both are installed in the same environment, `llama-stack` discovers the FAISS provider automatically via Python entry points. No manual provider registration is needed.

## Usage

Install and run using `uv run`, which creates a virtual environment and resolves dependencies from the `pyproject.toml` (including `[tool.uv.sources]` overrides):

```sh
UV_EXTRA_INDEX_URL=https://test.pypi.org/simple/ \
UV_INDEX_STRATEGY=unsafe-best-match \
UV_PRERELEASE=allow \
  uv run --python 3.12 -- llama stack run eoin
```

> **Note:** The environment variables configure uv to resolve packages across both PyPI and TestPyPI, and to allow pre-release versions. Neither would be needed for packages published to PyPI with stable versions.

## When to Use

- Local development
- CI pipelines
- Non-containerized deployments
- When you control the Python environment at build time
