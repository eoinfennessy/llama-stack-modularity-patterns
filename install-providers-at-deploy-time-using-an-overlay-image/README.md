# Pattern: Add a Provider at Deploy Time Using a Pre-Built Overlay Image

The most robust deploy-time pattern. Instead of installing packages at pod startup, pre-build a minimal image containing only the provider and its dependencies. At deploy time, an init container copies the overlay into a shared volume — no network access or package resolution needed.

## How It Works

### Building the Overlay Image

The `Containerfile.overlay` uses a multi-stage build:

1. **Stage 1** — Uses the distribution image to create an overlay venv and install the provider (identical to the [deploy-time-install](../deploy-time-install/) pattern).
2. **Stage 2** — Copies only the `/plugins` directory into a minimal `busybox` image.

```dockerfile
FROM quay.io/efenness/llama-stack-distribution-eoin:latest AS builder

RUN uv pip freeze --system > /tmp/constraints.txt && \
    uv venv --system-site-packages /plugins/venv && \
    uv pip install \
      --python /plugins/venv/bin/python \
      --extra-index-url https://test.pypi.org/simple/ \
      --constraint /tmp/constraints.txt \
      --only-binary :all: \
      llama-stack-provider-vector-io-faiss

FROM busybox:stable
COPY --from=builder /plugins /plugins
```

The constraints file is generated from the base image's installed packages. This prevents the overlay from reinstalling (and shadowing) packages already in the base image — without it, transitive dependencies like `llama-stack` itself could be pulled at different versions, breaking provider discovery.

The resulting image is small — it contains only the overlay files, not a full Python runtime or the distribution code. Building from the distribution image in stage 1 ensures the overlay is compatible with it.

### Deploying

At pod startup, the init container copies the overlay from the image into an `emptyDir` volume:

```yaml
initContainers:
- name: copy-overlay
  image: quay.io/efenness/llama-stack-faiss-overlay:latest
  command: ["/bin/sh", "-c"]
  args:
  - "cp -a /plugins/. /mnt/plugins/"
```

The main container sets `PYTHONPATH` to include the overlay's site-packages, making the provider discoverable via entry points.

## Usage

Build and push the overlay image:

```sh
podman build -t quay.io/efenness/llama-stack-faiss-overlay:latest \
  -f Containerfile.overlay .

podman push quay.io/efenness/llama-stack-faiss-overlay:latest
```

Apply the ConfigMap and Deployment:

```sh
kubectl apply -f kubernetes/configmap.yaml
kubectl apply -f kubernetes/deployment.yaml
```

## Comparison with Deploy-Time Install

| | Deploy-Time Install | Pre-Built Overlay |
|---|---|---|
| Network at startup | Required (package index) | Not required |
| Startup speed | Slower (install step) | Fast (file copy only) |
| Version determinism | Resolved at deploy time | Locked at build time |
| Extra build step | None | Must build overlay image |
| Disconnected environments | Needs local package index | Works out of the box |

## When to Use

- Production deployments needing fast, deterministic startup
- Disconnected or air-gapped environments
- When you want deploy-time flexibility without the downsides of runtime installation
- When the overlay image can be rebuilt alongside distribution releases
