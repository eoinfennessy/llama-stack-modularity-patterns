# Build a Distribution

A Llama Stack distribution is a Python package that bundles a set of providers together with a default run configuration. With the package-per-provider architecture, distributions become thin meta-packages — they declare provider dependencies and ship a `config.yaml`, but contain no provider implementation code themselves.

This pattern is demonstrated by the [`llama-stack-distribution-eoin`](https://github.com/eoinfennessy/llama-stack/commit/45eaaa08ed96d2dff686d77a1873cc4a471e52c5) package, a minimal distribution that includes only the OpenAI inference provider.

## Structure

A distribution package contains the following files:

```
llama-stack-distribution-eoin/
├── pyproject.toml
├── Containerfile
├── overlays/               # optional — used at config generation time
│   └── config.yaml
└── src/
    └── llama_stack_distribution_eoin/
        ├── __init__.py
        └── configs/
            └── config.yaml
```

### `pyproject.toml`

The package manifest declares the distribution's provider dependencies and registers itself via a `llama_stack.distributions` entry point:

```toml
[project]
name = "llama-stack-distribution-eoin"
dynamic = ["version"]
description = "Minimal Llama Stack distribution with OpenAI inference provider"
requires-python = ">=3.12"
dependencies = [
    "llama-stack",
    "llama-stack-provider-inference-openai",
]

[project.entry-points."llama_stack.distributions"]
eoin = "llama_stack_distribution_eoin:CONFIGS_DIR"

[build-system]
requires = ["setuptools>=61.0", "setuptools-scm>=8.0"]
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
where = ["src"]

[tool.setuptools.package-data]
llama_stack_distribution_eoin = ["configs/*.yaml"]
```

Key points:

- **`dependencies`** — lists `llama-stack` (the core) and any provider packages. Installing the distribution pulls in everything needed to run it.
- **`entry-points`** — registers the distribution under the `llama_stack.distributions` group. The entry point value (`CONFIGS_DIR`) points to the directory containing the distribution's config files, enabling automatic discovery by `llama stack run eoin`.
- **`package-data`** — ensures `config.yaml` is included in the built package.

### `__init__.py`

Exposes `CONFIGS_DIR`, which the entry point references:

```python
from pathlib import Path

CONFIGS_DIR = Path(__file__).parent / "configs"
```

### `config.yaml`

The default run configuration is generated using `llama stack config generate`:

```sh
llama stack config generate eoin
```

This introspects all installed provider packages (via their entry points) and generates a complete configuration with sensible defaults. The output for the eoin distribution looks like:

```yaml
version: 2
distro_name: eoin
apis:
- inference
providers:
  inference:
  - provider_id: openai
    provider_type: remote::openai
    config:
      api_key: ${env.OPENAI_API_KEY:=}
      base_url: ${env.OPENAI_BASE_URL:=https://api.openai.com/v1}
storage:
  backends:
    kv_default:
      type: kv_sqlite
      db_path: ${env.SQLITE_STORE_DIR:=~/.llama/distributions/eoin}/kvstore.db
    sql_default:
      type: sql_sqlite
      db_path: ${env.SQLITE_STORE_DIR:=~/.llama/distributions/eoin}/sql_store.db
  # ... store mappings
```

Environment variable substitution (`${env.VAR:=default}`) allows runtime configuration without modifying the file.

### Overlays (optional)

Distributions can optionally include overlay files that are applied at config generation time. Overlays are YAML files in an `overlays/` directory (alongside `pyproject.toml`) that apply strategic merge patches and other transformations when `llama stack config generate` produces the final `config.yaml`. This is useful for distributions with many providers where the generated config needs customization.

For example, the [starter distribution](https://github.com/eoinfennessy/llama-stack/blob/poc/package-per-provider/packages/llama-stack-distribution-starter/overlays/config.yaml) uses an overlay to configure conditional providers (enabled only when specific environment variables are set), set default resources, and override provider configurations:

```yaml
finalizers:
  conditional_providers:
    ollama: OLLAMA_URL
    chromadb: CHROMADB_URL
    pgvector: PGVECTOR_DB

patch:
  providers:
    vector_io:
    - provider_type: remote::chromadb
      config:
        url: ${env.CHROMADB_URL:=}

  vector_stores:
    default_provider_id: faiss
    default_embedding_model:
      provider_id: sentence-transformers
      model_id: nomic-ai/nomic-embed-text-v1.5
```

Overlays can also compose with each other. For instance, a [run-with-postgres-store](https://github.com/eoinfennessy/llama-stack/blob/poc/package-per-provider/packages/llama-stack-distribution-starter/overlays/run-with-postgres-store.yaml) overlay extends the base overlay while swapping the storage backend:

```yaml
base: config.yaml

composition:
  storage: postgres
```

The eoin distribution is minimal enough that no overlay is needed — the generated config is used as-is.

### `Containerfile`

Builds a container image for the distribution:

```dockerfile
FROM python:3.12-slim

RUN pip install --no-cache uv

COPY . /workspace

RUN uv pip install --no-cache --system \
    -e /workspace/packages/llama-stack-distribution-eoin

ENTRYPOINT ["llama", "stack", "run", "eoin"]
```

## How Discovery Works

When you run `llama stack run eoin`, Llama Stack uses `importlib.metadata.entry_points(group='llama_stack.distributions')` to find all registered distributions. It matches `eoin` to the entry point, loads `CONFIGS_DIR`, and reads `config.yaml` from that directory to configure the server.

The same mechanism applies to providers — each provider package registers itself via the `llama_stack.providers` entry point group, so installing a provider is all that's needed to make it available.
