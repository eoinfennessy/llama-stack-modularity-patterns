# Pattern: Add a Provider at Deploy Time Using an Init Container (Install)

Add a provider to a pre-built distribution image at pod startup without rebuilding the image. An init container creates an overlay virtual environment, installs the provider into it, and shares it with the main container via a volume.

## How It Works

### The Overlay Virtual Environment

The init container uses the **same image** as the distribution container. It first generates a constraints file from the base image's installed packages, then creates a virtual environment with `--system-site-packages` (so the overlay inherits all packages already in the distribution image), and finally installs the provider with `--constraint` to prevent reinstalling packages that already exist in the base image.

```sh
uv pip freeze --system > /tmp/constraints.txt

uv venv --system-site-packages /plugins/venv

uv pip install \
  --python /plugins/venv/bin/python \
  --extra-index-url https://test.pypi.org/simple/ \
  --constraint /tmp/constraints.txt \
  --only-binary :all: \
  llama-stack-provider-vector-io-faiss
```

The constraints file is important — without it, the overlay could reinstall transitive dependencies (like `llama-stack` itself) at different versions, shadowing the base image's packages and potentially breaking provider discovery.

### Sharing the Overlay

The `/plugins` directory is an `emptyDir` volume mounted in both the init container and the main container. After the init container finishes, the main container has access to the installed provider.

### Making the Provider Discoverable

The main container sets `PYTHONPATH` to include the overlay's site-packages:

```yaml
env:
- name: PYTHONPATH
  value: "/plugins/venv/lib/python3.12/site-packages"
```

This makes `importlib.metadata` discover the provider's entry points alongside the distribution's built-in providers.

## Usage

Apply the ConfigMap and Deployment:

```sh
kubectl apply -f kubernetes/configmap.yaml
kubectl apply -f kubernetes/deployment.yaml
```

Check the init container logs to verify the provider installed successfully:

```sh
kubectl logs deploy/llama-stack -c install-provider
```

## Pros

- No image rebuilding required
- Different deployments of the same image can include different providers
- Simple to use — just a list of extra packages to install

## Cons

- Requires network access to a package index at pod startup, or an on-cluster package index
- Small startup delay for package installation
- Provider versions resolved at deploy time rather than locked at build time

## When to Use

- When you cannot or do not want to build or deploy a custom distribution image
- When different environments need different provider combinations
- When some startup latency is acceptable
