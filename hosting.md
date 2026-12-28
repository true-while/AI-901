# Hosting options

Applies to both learning paths. **Status: design only, nothing is built yet.**

Each learning path has one web app (the "hub") that serves its demo pages. The same code and `Dockerfile` run in every option. AI resources are always in Azure, so the laptop needs internet access in all cases.

| Option | Use it for | Azure hosting |
|--------|-----------|---------------|
| **A. Local container** (default) | Rehearsal and projector demos | None |
| **B. Azure Container App** | Students try the demos, or the laptop cannot run containers | Container App and registry |
| Fallback: plain Python | No container engine, or while changing code | None |

```mermaid
flowchart LR
    I[Same code and Dockerfile]
    I --> A[A: Podman or Docker<br/>http://localhost]
    I --> B[B: Azure Container App<br/>HTTPS with sign-in]
    A -->|trainer's short-lived tokens| AI[Azure AI resources<br/>created by azd]
    B -->|managed identity| AI
```

## Comparison

| | A. Local container | B. Container App |
|--|--------------------|------------------|
| Extra Azure cost | None | Basic registry (about USD 0.17 per day, list price) plus compute while in use |
| Who can open the page | Only this laptop | Whoever you allow to sign in |
| Identity the app uses | The trainer's | A managed identity |
| Needed on the laptop | Podman or Docker | Nothing extra in most subscriptions |
| Start-up | Ready once built | A delay on the first request after idle |
| Microphone (speech and voice demos) | Works on `localhost` | Works over HTTPS |
| Live 403 in [LP2 M1](./lp2-foundry-apps-agents/demos/m01-endpoint-passport/README.md) | Replayed response | Live |

## Commands (once implemented)

Run from the learning path folder.

```powershell
az login
azd auth login
azd env new ai901-lp1
azd env set AZURE_LOCATION swedencentral

# Option A: local container
azd provision                      # AI resources only
.\scripts\run-local.ps1            # build, start, open the browser
.\scripts\stop-local.ps1

# Fallback: no container
.\scripts\run-local.ps1 -Native

# Option B: publish
azd env set DEPLOY_HUB true
azd up                             # adds hosting, builds and deploys

# After class, any option
azd down --force --purge
```

Local ports: learning path 1 uses `8001` and path 2 uses `8002`, so both can run together. You can provision once, rehearse locally, then publish the same environment.

## Rules for one image in two places

- Settings come only from environment variables. Locally, `run-local.ps1` creates them from `azd env get-values`. They hold endpoints and names, never keys.
- `APP_CREDENTIAL` selects the identity explicitly: `tokenfile`, `managed` or `developer` (plain Python).
- `DEMOS` selects which demo pages are active.
- Build for `linux/amd64`, which Container Apps requires.
- Bookings and vectors are held in memory, so run one instance only. A restart resets them.

## Option A: how a local container signs in

A container on your laptop has no managed identity and cannot use your Windows sign-in. The plan:

1. `run-local.ps1` uses your `az login` session to get short-lived access tokens for the services the path uses.
2. It writes them to a temporary file outside the repository, mounted read-only into the container.
3. A background task on the host renews them before they expire.
4. `stop-local.ps1` stops the container and deletes the file.

**Risk:** these tokens carry your permissions, which may reach beyond this demo environment. Use a demo subscription or account where possible.

**This must be proven in the first build,** especially with Podman on Windows.

| Alternative considered | Why not the default |
|------------------------|---------------------|
| `az login` with a device code inside the container | Larger image, and some organizations block device code sign-in |
| Mount the host `.azure` folder | The Windows token cache is encrypted by default |
| Service principal with a secret | Needs app registration and a stored secret |
| API keys | The design disables key authentication |

The container port is published on `127.0.0.1` only, because the local page has no sign-in.

## Option B: publishing

- `azd` builds the image in Azure Container Registry, so no local engine is needed. Some free or credit subscriptions block this. `azd` then [builds locally](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/remote-builds), which needs Podman or Docker.
- The app scales from zero to **one** replica. Set `MIN_REPLICAS` to `1` during class to avoid the start-up delay.
- Sign-in uses Microsoft Entra ID. If your tenant does not allow app registration, restrict access by IP address. Never publish without one of the two.
- Every visitor spends your tokens. Keep model capacity low and set the budget alert before sharing the link.
- Changing `DEPLOY_HUB` back to `false` does not remove hosting. `azd down` does.
