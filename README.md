# Llama Stack Modularity Patterns

This repository demonstrates modularity patterns for [Llama Stack](https://github.com/llamastack/llama-stack) — from building a distribution to extending it with additional providers at build time or deploy time.

The demonstrations build on the [package-per-provider and Python entry points PoC](https://github.com/llamastack/llama-stack/pull/5492).

The examples use the `llama-stack-distribution-eoin` distribution and extend it with the `llama-stack-provider-vector-io-faiss` provider, adding FAISS-based vector storage alongside the distribution's existing capabilities.

## Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip
- [Podman](https://podman.io/) or Docker (for container patterns)
- A Kubernetes cluster (for deploy-time patterns)
- Packages used in these examples are published to [TestPyPI](https://test.pypi.org/)

## Patterns

| Pattern | Directory | When to Use | Produces |
|---|---|---|---|
| **Build a Distribution** | [build-a-distribution/](build-a-distribution/) | Require specific set of providers; deployments where you can build & deploy custom packages or container images | Distribution Python package [+ container image] |
| **Extend a Distribution Package** | [extend-a-distribution-package/](extend-a-distribution-package/) | Local dev, CI, non-containerized deployments | Python package / virtual environment |
| **Extend a Distribution Container Image** | [extend-a-distribution-container-image/](extend-a-distribution-container-image/) | Require specific providers on top of a base set of providers; Containerized deployments where you can build and deploy custom images | Container image |
| **Install Providers at Deploy Time Using uv or pip** | [install-providers-at-deploy-time-using-uv-or-pip/](install-providers-at-deploy-time-using-uv-or-pip/) | Kubernetes deployments where you cannot rebuild distribution images and cannot use pre-built overlays | Overlay venv installed via init container |
| **Install Providers at Deploy Time Using an Overlay Image** | [install-providers-at-deploy-time-using-an-overlay-image/](install-providers-at-deploy-time-using-an-overlay-image/) | Kubernetes deployments where you cannot rebuild distribution images; disconnected environments | Overlay image + overlay venv copied from init container |

## Build Time vs. Deploy Time

**Build-time** patterns produce a new artifact (a package, venv, or container image) that includes everything the server needs. They are simpler and more predictable, but require building and maintaining distribution packages / images, and deployment environments that can enable custom distribution packages / images.

**Deploy-time** patterns extend an existing distribution image at pod startup without rebuilding it. They offer more flexibility — different deployments of the same image can include different providers — but add complexity around startup time, network access, or overlay image management.

## How It Works

All patterns rely on Python [entry points](https://packaging.python.org/en/latest/specifications/entry-points/) for provider discovery. The provider package (`llama-stack-provider-vector-io-faiss`) registers itself via the `llama_stack.providers` entry point group in its `pyproject.toml`. When the package is installed — whether into a venv, a container image, or an overlay — Llama Stack discovers it automatically via `importlib.metadata` at startup.
