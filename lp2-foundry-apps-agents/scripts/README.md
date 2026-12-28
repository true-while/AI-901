# LP2 scripts (planned, not yet written)

PowerShell 7 entry points. Python helpers where an SDK is needed.

| Planned script | When | What it does |
|----------------|------|--------------|
| `preflight.ps1` | preprovision hook | Tools, sign-in, permissions, providers, model availability, quota, retirement dates |
| `seed-agents.ps1` | postprovision hook | Creates agents for demos 2, 3, 7 and the voice agent for demo 8 |
| `seed-knowledge.ps1` | postprovision hook | Uploads museum files, creates knowledge sources and base (demo 7) |
| `seed-analyzers.ps1` | postprovision hook | Content Understanding defaults and donation analyzer (demo 6) |
| `run-local.ps1` | Manual | Builds and starts the hub with Podman or Docker ([how it signs in](../../hosting.md)). `-Native` runs plain Python |
| `stop-local.ps1` | Manual | Stops the local hub and deletes the temporary token file |
| `smoke-test.ps1` | Manual, before class | One call per demo on the local or published URL, prints results |
| `reset-demo.ps1` | Manual, between classes | Restores sample data and test bookings |
| `cleanup-check.ps1` | After `azd down` | Confirms nothing billable or soft-deleted remains |

Each seed script skips demos not selected and is safe to run twice.
