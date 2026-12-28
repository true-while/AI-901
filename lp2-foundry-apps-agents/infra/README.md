# LP2 infrastructure (planned, not yet written)

| Planned file | Content |
|--------------|---------|
| `main.bicep` | Subscription scope; creates `rg-<env>` and calls the modules |
| `main.parameters.json` | Maps `azd` environment values to parameters |
| `modules/foundry.bicep` | Foundry resource, project, model deployments, connections |
| `modules/search.bicep` | Serverless search service (demo 7 only) |
| `modules/hosting.bicep` | Registry, Container Apps environment, museum hub, sign-in, the no-role test identity. Deployed only when `deployHub` is `true` |
| `modules/identity.bicep` | Managed identities and role assignments |
| `modules/monitoring.bicep` | Log Analytics, Application Insights, optional budget |

## Parameters

| Parameter | Default | Note |
|-----------|---------|------|
| `location` | `swedencentral` | Voice agents, Content Understanding and serverless search are listed there |
| `chatModel` | `gpt-5.4-mini` | |
| `embeddingModel` | `text-embedding-3-large` | |
| `imageModel` | `MAI-Image-2.6-Flash` | Verify region at preflight |
| `voiceModel` | managed, lowest-cost tier | No deployment or quota to manage |
| `demos` | all | Search deploys only if `m07` is selected |
| `deployHub` | `false` | Set `DEPLOY_HUB=true` to [publish](../../hosting.md) |
| `minReplicas` | `0` | `1` during class if published; maximum is always 1 |

Agents, knowledge bases and analyzers are data-plane objects. Scripts create them after Bicep finishes.

## Roles

| Identity | Roles |
|----------|-------|
| Museum hub (published only) | Foundry User, Cognitive Services User, Search Index Data Reader |
| Trainer (also used by local runs) | The above plus Search Service Contributor |
| Search and project identities | Least access needed to call each other and the models |

Keyless only. No secrets in files or `azd` values.
