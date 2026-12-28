# Learning path 1: AI concepts ("Glass Box AI")

[AI concepts for developers and technology professionals](https://learn.microsoft.com/en-us/training/paths/ai-concepts/). Each demo opens the black box so students see *how* a technique works.

## Demos

| # | Demo | Azure needed |
|---|------|--------------|
| 1 | [Which AI is this?](./demos/m01-which-ai-is-this/README.md) | Chat model, Speech, image model |
| 2 | [Token and agent microscope](./demos/m02-token-and-agent-microscope/README.md) | Chat model (token view runs locally) |
| 3 | [Text X-ray](./demos/m03-text-xray/README.md) | Embedding model |
| 4 | [Sound to words](./demos/m04-sound-to-words/README.md) | Speech |
| 5 | [Pixel playground](./demos/m05-pixel-playground/README.md) | Chat model with vision, image model |
| 6 | [Scribble to spreadsheet](./demos/m06-scribble-to-spreadsheet/README.md) | Content Understanding, chat model |
| 7 | [RAG chunk lab](./demos/m07-rag-chunk-lab/README.md) | Chat and embedding models (no search service) |

## Shared environment

```mermaid
flowchart LR
    T[Browser] --> H[Demo hub<br/>local container or Container App]
    H -->|keyless| F[Foundry resource and project]
    F --> M[Model deployments]
    F --> S[Speech and Content Understanding]
```

The hub runs in a local container by default, or in Azure Container Apps. See [hosting options](../hosting.md).

| Resource | Purpose |
|----------|---------|
| Foundry resource and project | Models, Speech, Content Understanding |
| `gpt-5.4-mini` (Global Standard) | Chat and vision |
| `text-embedding-3-small` | Demos 3, 6, 7 |
| `MAI-Image-2.6-Flash` | Demos 1, 5 |
| Container Apps, Container Registry (Basic) | **Only when published** |
| Log Analytics | Logs |
| Budget alert (optional) | Cost safety |

Details: [infra](./infra/README.md) and [scripts](./scripts/README.md).

## Trainer flow (once implemented)

```powershell
azd auth login
azd env new ai901-lp1
azd env set AZURE_LOCATION swedencentral
azd provision                 # the day before class
.\scripts\run-local.ps1       # http://localhost:8001
.\scripts\smoke-test.ps1      # the morning of class
.\scripts\stop-local.ps1
azd down --force --purge      # after class
```

To publish instead: `azd env set DEPLOY_HUB true`, then `azd up`.

Optional: `azd env set DEMOS "m03,m07"` deploys only what those demos need.

## Cost estimate

Under **USD 2** per class day in either hosting option, mostly tokens. Publishing adds the registry. This is an estimate from list prices, not a measurement. Confirm it in a rehearsal, and always run `azd down`.

## Prerequisites

Azure subscription with rights to create resources and role assignments, `azd` 1.37 or later, Azure CLI, PowerShell 7, a microphone (demo 4), and a browser. For the local container: Podman or Docker. For plain Python: Python 3.
