# LP1 infrastructure (planned, not yet written)

| Planned file | Content |
|--------------|---------|
| `main.bicep` | Subscription scope; creates `rg-<env>` and calls the modules |
| `main.parameters.json` | Maps `azd` environment values to parameters |
| `modules/foundry.bicep` | Foundry resource (`AIServices`), project, model deployments |
| `modules/hosting.bicep` | Registry, Container Apps environment, demo hub app, sign-in. Deployed only when `deployHub` is `true` |
| `modules/identity.bicep` | Managed identity and role assignments |
| `modules/monitoring.bicep` | Log Analytics and optional budget |

## Parameters

| Parameter | Default | Note |
|-----------|---------|------|
| `location` | `swedencentral` | |
| `chatModel` | `gpt-5.4-mini` | `gpt-6-luna` if quota allows |
| `embeddingModel` | `text-embedding-3-small` | |
| `imageModel` | `MAI-Image-2.6-Flash` | Verify region at preflight |
| `demos` | all | Skips resources not needed |
| `deployHub` | `false` | Set `DEPLOY_HUB=true` to [publish](../../hosting.md) |
| `minReplicas` | `0` | `1` during class if published; maximum is always 1 |

## Rules

- Keyless only: local (key) authentication disabled, access through Entra ID roles.
- Roles for the trainer (used by local runs) and, when published, the hub identity: Foundry User and Cognitive Services User.
- Every resource tagged `course=AI-901`, `lp=1`.
- No secrets in files or `azd` environment values.
