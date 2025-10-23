## Overview

The deployment workflow can bootstrap the application from a managed conda environment (`moneybot`) instead of relying solely on pip. This keeps local development, CI smoke tests, and production runners aligned on package versions.

## Files

- `environment.yml` – Exported conda environment for the `moneybot` env.
- `environment.yml.b64` – Optional Base64-encoded copy that can live in a secret if the YAML is not tracked.

## GitHub Secrets

### Required Secrets

1. **ENVIRONMENT_YML_B64** (optional but recommended for private repos)
   - Base64-encoded copy of `environment.yml`.
   - Acts as a fallback when the file is not committed.

2. **ENV_CI_DEPLOY_B64** (existing)
   - Base64-encoded `.env.ci.deploy` file.

3. **CONFIG_CI_DEPLOY_YML_B64** (existing)
   - Base64-encoded `config/ci.deploy.yml` file.

### Adding `ENVIRONMENT_YML_B64`

1. Export the environment locally.
2. Convert the YAML to Base64.
3. Add the secret under **Settings → Secrets and variables → Actions**.
4. Name it `ENVIRONMENT_YML_B64` and paste the encoded string.

## Workflow Behavior

1. Checkout repository code.
2. Restore `environment.yml` from the secret if missing.
3. Install Miniconda via `conda-incubator/setup-miniconda@v3`.
4. Create or update the `moneybot` environment using `environment.yml`.
5. Detect GPU availability and install matching PyTorch wheels when possible.

### Shell Notes

- Linux/macOS steps use `shell: bash -el {0}` to activate conda.
- Windows steps rely on `shell: pwsh` with explicit activation.

## Local Maintenance

After adjusting dependencies:

```bash
conda env export -n moneybot > environment.yml
powershell -Command "[Convert]::ToBase64String([System.IO.File]::ReadAllBytes('environment.yml'))" > environment.yml.b64
```

Commit `environment.yml` if tracked, or update the secret when keeping it private.

## Benefits

1. **Consistency** – Single source of truth across environments.
2. **Reproducibility** – Explicit version pinning in the YAML.
3. **GPU Handling** – Automatic CUDA-aware installation where hardware exists.
4. **Fallback** – Secrets path lets you hydrate environments without shipping the YAML in the repo.

## Service Management

The deployment workflow keeps the existing service strategy:

- **Linux** – systemd service when available, fallback to `nohup`.
- **Windows** – NSSM-managed service when available, fallback to `Start-Process` background task.
- Health checks confirm the FastAPI app responds after restart.

## Troubleshooting

- **Environment not found** – Ensure the YAML exists or `ENVIRONMENT_YML_B64` is set.
- **Activation issues** – Confirm shells use the login profile (`bash -el {0}`) or explicit conda activation.
- **Package conflicts** – Run `conda env update --file environment.yml --prune` locally, then export a clean YAML.
