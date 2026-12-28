# What already exists (analysis, 2026-12-28)

Sources: [Trainer-Demo-Deploy gallery](https://microsoftlearning.github.io/trainer-demo-deploy/gallery/), its [`templates.json`](https://github.com/MicrosoftLearning/trainer-demo-deploy/blob/main/static/templates.json), [mslearn-ai-fundamentals](https://github.com/MicrosoftLearning/mslearn-ai-fundamentals) and [mslearn-ai-concepts](https://github.com/MicrosoftLearning/mslearn-ai-concepts).

## Summary

- `templates.json` holds 93 entries (the gallery page showed 92).
- **No entry is tagged AI-901.** The gallery has an AI-901 filter, but the data has no template for it.
- 17 entries are tagged AI-900, the predecessor course.
- None is organized per module.
- Titles and descriptions were reviewed. The template repositories were not opened or deployed, so overlap below is judged from catalog text.

## AI-900 tagged templates

`Cost` is the value the author put in the catalog.

| Template | Cost | What it shows | What we avoid |
|----------|------|---------------|---------------|
| [Multiple OpenAI models](https://github.com/petender/OpenAIMultiModel) | 5 | Text and image calls across models | Model showcase |
| [BadgeMaker](https://github.com/rob-foulkrod/BadgeMaker) | 4 | Badge design web app | Badge or graphic designer |
| [Windows 11 Developer PC](https://github.com/koenraadhaedens/AZD-WIN11-DEV-PC-DOCKER) | 3 | Demo workstation | Not a scenario |
| [Hosted Dev Container](https://github.com/koenraadhaedens/azd-infra-dev-containers) | 2 | Web VS Code | Not a scenario |
| [DeepSeek-R1 on Container Apps GPU](https://github.com/daverendon/azd-deepseek-r1-on-azure-container-apps) | 6 | Self-hosted model | GPU hosting |
| [YouTube Summarizer](https://github.com/petender/azd-youtubesummarizer-openai) | 1 | Summarization app | Summarizer |
| [Cognitive Services with Service Endpoint](https://github.com/vincentk16/azd-vision-face) | 3 | Face, speech, vision, network lockdown | Service tour, network security |
| [Drive-thru ordering agent](https://github.com/michelmsft/GoodFood/) | 2 | Food ordering agent | Ordering agent |
| [Foundry Agent Service](https://github.com/petender/azd-ai-agent-service) | 1 | Empty agent environment | Bare environment |
| [Sora video generation](https://github.com/petender/azd-foundrysora) | 2 | Video playground | Video generation |
| [PostgreSQL and AI](https://github.com/true-while/pg-ai-azd) | 9 | Database plus AI | Database-backed AI |
| [Deep Research with Bing](https://github.com/petender/azd-researcher) | 15 | Research agent | Web research |
| [Multi-agent support triage](https://github.com/daverendon/azd-multiagent) | 5 | Multi-agent | Support ticket triage |
| [A2A translation](https://github.com/passadis/azure-a2a-translation) | 6 | Translator file service | File translation |
| [MCP product catalog](https://github.com/petender/demo-mcp-productcatalog) | 2 | MCP server | Product catalog |
| [Document Intelligence transformation](https://github.com/petender/azd-betternotes-ai) | 2 | PDF and image text extraction | Generic document-to-text |
| [Language Services for Hospitality](https://github.com/petender/tdd-azd-ai-language-services) | 12 | Sentiment, entities, translation, hotel app | Hotel reviews, sentiment app |

## Related Foundry templates for other courses

Healthcare agents, private networking, private Foundry with AKS and APIM, agentic agent (code interpreter, file search, functions), logistics assistant on SQL, and semantic search on PostgreSQL. These are mostly heavier (catalog cost up to 25), so we avoid those industries and architectures.

## Official labs, and how the demos differ

| Lab topic | Lab does | Our demo does instead |
|-----------|----------|------------------------|
| Explore Foundry | Create project, deploy model in portal | Compare endpoints, identity, errors and token cost |
| Generative AI and agents | Instructions plus web search tool | Function tools and a self-checking loop |
| Text analysis | Try model and language tool in playground | Privacy pipeline: redact first, analyze second |
| Speech | Voice Live with an agent | Visible speech-to-text, model, text-to-speech pipeline |
| Vision | Analyze and generate images in playground | Accessibility workflow with verification |
| Content Understanding | Invoices | Multimodal donation record |
| Foundry IQ | Expenses agent | Two sources, effort dial, refusal test |
| Voice agent | Configure in playground | Tools, difficult-caller script, test and improve |
| Concept labs | Chat-style agents, receipts, chat playground RAG | Visualizers that expose the internals |

## Gaps we fill

1. No per-module set for AI-901.
2. No demos that explain *concepts* visually (learning path 1).
3. No AI-901 tagged demo for Foundry IQ or voice agents.
4. No pair of low-cost, disposable environments built for a one-day class.
