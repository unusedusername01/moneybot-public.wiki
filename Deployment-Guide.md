This guide documents how to deploy MoneyBot using `.github/workflows/deploy.yml` and how to run the application as a persistent service on Linux or Windows self-hosted runners.

## Deployment Overview

1. **Runner Preparation**
   - Register a self-hosted runner labeled `self-hosted` (optionally add OS-specific labels like `Linux`, `Windows`).
   - Install Python 3.11 and system build tools.
   - Ensure GPU drivers (CUDA) are available if you plan to leverage GPU inference.
   - Pre-create a systemd or Windows service named `moneybot` when you want managed lifecycles.

2. **Secrets Management**
   - Encode environment and preset files:
     - `.env.ci.deploy` → `ENV_CI_DEPLOY_B64`
     - `config/ci.deploy.yml` → `CONFIG_CI_DEPLOY_YML_B64`
   - Store both as repository secrets.

3. **Trigger Workflow**
   - Use GitHub UI → Actions → Deploy → “Run workflow”.
   - Optional input `restart_only=true` skips dependency installation and simply restarts the service.

## Workflow Breakdown

`deploy.yml` carries out the following stages:

1. **Checkout** – Pulls repository code onto the runner.
2. **Python Setup** – Ensures Python 3.11 is available and caches `pip` downloads.
3. **Config Restoration** – Materializes `.env.ci.deploy` and `config/ci.deploy.yml` from secrets if missing.
4. **Dependency Installation** – Installs `requirements.txt`. When CUDA is detected (`nvidia-smi` on Linux or `Get-CimInstance` on Windows), the workflow attempts GPU-enabled PyTorch wheels and downgrades gracefully when unavailable.
5. **Service Management**
   - Linux: Stops existing `moneybot` systemd service, reloads daemon, enables, and starts. Falls back to a `nohup` background process if the service is absent.
   - Windows: Stops/starts `moneybot` Windows service if present; otherwise launches a background `python -m src.langgraph_workflow.app` process.
6. **Health Check** – Polls `http://127.0.0.1:8080/` to verify the service responds. Adjust port as needed via presets.

## Linux Service Setup

### systemd Unit Example (`/etc/systemd/system/moneybot.service`)

```
[Unit]
Description=MoneyBot FastAPI Service
After=network.target

[Service]
WorkingDirectory=/opt/moneybot
EnvironmentFile=/opt/moneybot/.env.ci.deploy
ExecStart=/usr/bin/python -m src.langgraph_workflow.app --preset ci.deploy --host 0.0.0.0 --port 8080
Restart=on-failure
User=moneybot

[Install]
WantedBy=multi-user.target
```

Reload daemon and start service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable moneybot
sudo systemctl start moneybot
```

## Windows Service Setup

Use [NSSM](https://nssm.cc/) or built-in `sc.exe` commands.

### NSSM Example

```
nssm install moneybot "C:\Python311\python.exe" "-m" "src.langgraph_workflow.app" "--preset" "ci.deploy" "--host" "0.0.0.0" "--port" "8080"
```

Add Environment tab entries pointing to `C:\path\to\.env.ci.deploy` or embed variables via `setx`.

Start the service:

```
nssm start moneybot
```

## Ports & Networking

- Default deploy preset listens on `0.0.0.0:8080`.
- Use reverse proxies (nginx, IIS) or load balancers to expose HTTPS.
- Ensure firewall rules allow inbound traffic on the chosen port.

## GPU Considerations

- Deploy preset assumes GPU availability but gracefully downgrades when `nvidia-smi` is absent.
- On Windows, verify CUDA presence with the PowerShell snippet in the workflow and adjust if your tooling differs.
- Monitor GPU memory usage to prevent OOM issues during heavy workloads.

## Log Management

- systemd captures stdout/stderr; inspect via `journalctl -u moneybot`.
- Windows: `moneybot.out`/`moneybot.err` files are created when falling back to a background process.
- Consider shipping logs to centralized services for production observability.

## Rolling Deployments

1. Run workflow with `restart_only=false` (default) to fetch code, install dependencies, and restart the service.
2. Verify the health check and perform manual smoke tests.
3. If issues occur, roll back by redeploying a previous commit or using your infrastructure’s rollback mechanism.

## Manual Deployment Without GitHub Actions

1. Pull latest code onto the server.
2. Create/refresh `.env` and preset files.
3. Install dependencies following the workflow logic.
4. Start the service using systemd, NSSM, or manual `nohup`/`Start-Process` execution.

## Post-Deployment Validation

- `curl http://127.0.0.1:8080/` → expect `{"status": "running"}` or `404` for non-root endpoints.
- Connect a WebSocket from staging webapp to ensure the interactive loop works.
- Run lightweight integration tests against the deployed instance when feasible.

## Related Documentation

- [Testing and Coverage](https://github.com/unusedusername01/moneybot-public/wiki/Testing-and-Coverage)
- [Architecture](https://github.com/unusedusername01/moneybot-public/wiki/Architecture)
- [Developer Guide](https://github.com/unusedusername01/moneybot-public/wiki/Developer-Guide)
- [Backend API Reference](https://github.com/unusedusername01/moneybot-public/wiki/Backend-API-Reference)