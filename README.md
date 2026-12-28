# AI-901 trainer demo scenarios (proposal for review)

Fifteen short demos for [Course AI-901T00: Introduction to AI in Azure](https://learn.microsoft.com/en-us/training/courses/ai-901t00), one per module.

> **Status: documentation only.** No Bicep, scripts, `azure.yaml` or application code exists yet. Review the scenarios first.

- [Analysis of existing scenarios](./existing-scenarios-analysis.md)
- [Hosting options](./hosting.md): local container or Azure Container App
- [Learning path 1 environment](./lp1-ai-concepts/README.md): AI concepts (7 modules)
- [Learning path 2 environment](./lp2-foundry-apps-agents/README.md): AI apps and agents on Azure (8 modules)

## Design rules

1. **One module, one demo, 5 to 10 minutes.** Each demo has one "wow" moment.
2. **Standalone.** No demo needs the output of another. Run them in any order, or deploy only the ones you need.
3. **One `azd` environment per learning path.** Provision before class, delete after class.
4. **Cheap.** Pay-per-use or scale-to-zero only. No VMs, GPUs, provisioned throughput or databases.
5. **Not a copy.** Different story and teaching angle from the gallery templates and the course labs.
6. **Build once, run anywhere.** Each demo runs on the laptop, in a local container or in Azure Container Apps.

## Learning path 1: "Glass Box AI" (show what happens inside)

| # | Module | Demo | Wow moment |
|---|--------|------|------------|
| 1 | Introduction to AI concepts | [Which AI is this?](./lp1-ai-concepts/demos/m01-which-ai-is-this/README.md) | The class votes on the workload, then the app runs it live |
| 2 | Generative AI and agents | [Token and agent microscope](./lp1-ai-concepts/demos/m02-token-and-agent-microscope/README.md) | See next-word probabilities, then an agent's think/act loop |
| 3 | Natural language processing | [Text X-ray](./lp1-ai-concepts/demos/m03-text-xray/README.md) | One paragraph as tokens, keyword weights and a meaning map |
| 4 | AI speech | [Sound to words](./lp1-ai-concepts/demos/m04-sound-to-words/README.md) | Your voice as waveform, phonemes and words |
| 5 | Computer vision | [Pixel playground](./lp1-ai-concepts/demos/m05-pixel-playground/README.md) | Edit a 3x3 filter by hand, then find how few pixels AI needs |
| 6 | Information extraction | [Scribble to spreadsheet](./lp1-ai-concepts/demos/m06-scribble-to-spreadsheet/README.md) | A confidence slider sends doubtful fields to a human |
| 7 | Retrieval-augmented generation | [RAG chunk lab](./lp1-ai-concepts/demos/m07-rag-chunk-lab/README.md) | Bad chunk size breaks the answer, live |

## Learning path 2: "Harborlight Science Museum" (fictional)

| # | Module | Demo | Wow moment |
|---|--------|------|------------|
| 1 | Get started with AI in Azure | [Endpoint passport](./lp2-foundry-apps-agents/demos/m01-endpoint-passport/README.md) | One resource, several endpoints; an identity with no role gets 403 |
| 2 | Generative AI and agents | [Curator's copy desk](./lp2-foundry-apps-agents/demos/m02-curators-copy-desk/README.md) | The agent catches and fixes its own style errors |
| 3 | Text analysis | [Guestbook privacy desk](./lp2-foundry-apps-agents/demos/m03-guestbook-privacy-desk/README.md) | Personal data disappears before any LLM sees it |
| 4 | Speech | [Talking exhibit guide](./lp2-foundry-apps-agents/demos/m04-talking-exhibit-guide/README.md) | Ask in any language and hear the answer in that language |
| 5 | Computer vision | [Accessible exhibit studio](./lp2-foundry-apps-agents/demos/m05-accessible-exhibit-studio/README.md) | A photo becomes alt text, an audio description and a poster |
| 6 | Information extraction | [Donation intake desk](./lp2-foundry-apps-agents/demos/m06-donation-intake-desk/README.md) | Form, photo and voicemail merge into one record |
| 7 | Foundry IQ | [Ask the curator](./lp2-foundry-apps-agents/demos/m07-ask-the-curator/README.md) | Two knowledge sources, citations and a cost/effort dial |
| 8 | Voice agents | [Tour booking voice line](./lp2-foundry-apps-agents/demos/m08-tour-booking-voice-line/README.md) | Interrupt the agent and try to derail it |

## Platform facts that shaped the design (checked 2026-12-28)

| Fact | Effect on design |
|------|------------------|
| `gpt-4o-mini`, `gpt-4.1-mini` and `gpt-4.1-nano` are **deprecated** ([retirement schedule](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule)) | Not used |
| `gpt-5.4-mini` is GA until 2027-09-21 and listed by both Content Understanding and Foundry IQ | Default chat model |
| `gpt-6-luna` is much cheaper (USD 0.10 / 0.50 vs 0.75 / 4.50 per 1M tokens) but some quota tiers must request quota | Optional, chosen by parameter |
| `gpt-image-1-mini` retires 2027-03-01 | Default image model is `MAI-Image-2.6-Flash`. It retires 2027-05-01, and Microsoft's pages disagree on whether it is GA or Preview. Fallback: `gpt-image-2.6-flare` |
| Azure Language retires sentiment analysis, key phrases, CLU and others on 2029-03-31 ([announcement](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/transitioning-from-azure-language-features-to-foundry-models/4524092)) | Language service used only for detection, PII and NER |
| I found no Sora 2 entry in the retirement schedule; third-party sources say it is retired, but a preview doc page still exists | No demo depends on video generation |

Models change often. A preflight script will check availability, quota and retirement dates before each deployment.

## Decisions for you to confirm

| Question | Proposed default | Alternative |
|----------|------------------|-------------|
| Default [hosting option](./hosting.md)? | Local container, publish on demand | Publish by default |
| App language | Python | .NET |
| Region | Sweden Central | Another region, after checking every service |
| Themes | "Glass Box AI" and a science museum | Your own industry story |
| Publish to Trainer-Demo-Deploy later? | Yes, so each demo gets a `demoguide`-compatible layout | Private use only |

## Planned layout

```text
AI-901/
├─ README.md
├─ existing-scenarios-analysis.md
├─ hosting.md
├─ lp1-ai-concepts/            <- azd project root for learning path 1
│  ├─ README.md
│  ├─ azure.yaml               <- planned
│  ├─ Dockerfile               <- planned, local and cloud
│  ├─ hub/                     <- planned shared web shell
│  ├─ infra/                   <- Bicep (planned)
│  ├─ scripts/                 <- azd hooks and helpers (planned)
│  └─ demos/m01 ... m07/
└─ lp2-foundry-apps-agents/    <- azd project root for learning path 2
   ├─ README.md
   ├─ azure.yaml, Dockerfile, hub/
   ├─ infra/
   ├─ scripts/
   └─ demos/m01 ... m08/
```
