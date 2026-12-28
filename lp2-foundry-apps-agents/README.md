# Learning path 2: AI apps and agents on Azure

[Get started with AI applications and agents on Azure](https://learn.microsoft.com/en-us/training/paths/get-started-ai-apps-agents/). Story: the fictional **Harborlight Science Museum** modernizes eight desks, one per module. All data is invented.

## Demos

| # | Demo | Main services |
|---|------|---------------|
| 1 | [Endpoint passport](./demos/m01-endpoint-passport/README.md) | Foundry resource, Entra roles |
| 2 | [Curator's copy desk](./demos/m02-curators-copy-desk/README.md) | Model, Agent Service |
| 3 | [Guestbook privacy desk](./demos/m03-guestbook-privacy-desk/README.md) | Azure Language, model, agent |
| 4 | [Talking exhibit guide](./demos/m04-talking-exhibit-guide/README.md) | Speech, model |
| 5 | [Accessible exhibit studio](./demos/m05-accessible-exhibit-studio/README.md) | Vision model, image model, Speech |
| 6 | [Donation intake desk](./demos/m06-donation-intake-desk/README.md) | Content Understanding |
| 7 | [Ask the curator](./demos/m07-ask-the-curator/README.md) | Foundry IQ, agent |
| 8 | [Tour booking voice line](./demos/m08-tour-booking-voice-line/README.md) | Voice agent |

## Shared environment

```mermaid
flowchart LR
    T[Browser] --> H[Museum hub<br/>local container or Container App]
    H -->|keyless| F[Foundry resource and project]
    F --> M[Model deployments]
    F --> A[Agents, including voice]
    F --> S[Speech, Language, Content Understanding]
    A --> K[Azure AI Search serverless<br/>Foundry IQ]
```

The hub runs in a local container by default, or in Azure Container Apps. See [hosting options](../hosting.md).

| Resource | Purpose |
|----------|---------|
| Foundry resource and project | All AI capabilities |
| `gpt-5.4-mini` | Chat, vision, agents |
| `text-embedding-3-large` | Content Understanding, Foundry IQ |
| `MAI-Image-2.6-Flash` | Demo 5 |
| Azure AI Search, **serverless** | Demo 7. Billed per use, so no fixed monthly SKU |
| Container Apps, Container Registry (Basic) | **Only when published** |
| Log Analytics, Application Insights | Agent traces |
| Budget alert (optional) | Cost safety |

Details: [infra](./infra/README.md) and [scripts](./scripts/README.md).

## Trainer flow (once implemented)

```powershell
azd auth login
azd env new ai901-lp2
azd env set AZURE_LOCATION swedencentral
azd provision                 # the day before class
.\scripts\run-local.ps1       # http://localhost:8002
.\scripts\smoke-test.ps1      # the morning of class
.\scripts\stop-local.ps1
azd down --force --purge      # after class
```

To publish instead: `azd env set DEPLOY_HUB true`, then `azd up`.

## Cost estimate

Under **USD 5** per class day, assuming about 15 minutes of voice and a dozen images. This is an estimate, not a measurement. Confirm it in a rehearsal and always run `azd down`.

## Prerequisites

Azure subscription with rights to create resources and role assignments, `azd` 1.37 or later, Azure CLI, PowerShell 7, microphone and speakers (demos 4 and 8). For the local container: Podman or Docker. For plain Python: Python 3.
