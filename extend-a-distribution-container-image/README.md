# Extend a Distribution Container Image

Extend the distribution's container image by installing the provider at image build time. The result is a self-contained image with both the distribution and the additional provider.

## How It Works

The `Containerfile` uses the distribution image as its base and adds a single `RUN` layer that installs the provider:

```dockerfile
FROM quay.io/efenness/llama-stack-distribution-eoin:latest

RUN uv pip install --no-cache --system \
    --extra-index-url https://test.pypi.org/simple/ \
    --index-strategy unsafe-best-match \
    --prerelease=allow \
    llama-stack-provider-vector-io-faiss
```

> **Note:** `--index-strategy unsafe-best-match` and `--prerelease=allow` are needed because packages are on TestPyPI with pre-release versions. Neither flag would be needed for packages published to PyPI with stable versions.

Since the provider registers itself via Python entry points, no other changes are needed. The image inherits the base distribution's entrypoint.

## Usage

Build the image:

```sh
podman build -t llama-stack-distribution-eoin-extended -f Containerfile .
```

Run the container:

```sh
podman run -p 8321:8321 \
  -v ./run-config.yaml:/app/run-config.yaml \
  llama-stack-distribution-eoin-extended
```

## When to Use

- Containerized deployments where you can build and deploy custom images
- When you want build-time dependency resolution (versions locked at build time)
