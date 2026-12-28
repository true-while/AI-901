# LP1 scripts (planned, not yet written)

PowerShell 7, so they run on Windows, macOS and Linux.

| Planned script | When | What it does |
|----------------|------|--------------|
| `preflight.ps1` | `azd` preprovision hook | Checks tool versions, sign-in, permissions, resource providers, model availability, quota and retirement dates |
| `seed.ps1` | `azd` postprovision hook | Sets Content Understanding model defaults, creates the demo 6 analyzer, precomputes demo embeddings |
| `run-local.ps1` | Manual | Builds and starts the hub with Podman or Docker ([how it signs in](../../hosting.md)). `-Native` runs plain Python |
| `stop-local.ps1` | Manual | Stops the local hub and deletes the temporary token file |
| `smoke-test.ps1` | Manual, before class | Calls every demo once on the local or published URL, prints pass or fail |
| `cleanup-check.ps1` | After `azd down` | Confirms the resource group is gone and no soft-deleted Foundry resource remains |
