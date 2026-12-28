# M7. Ask the curator

Module: [Get started with Microsoft Foundry IQ](https://learn.microsoft.com/en-us/training/modules/get-started-foundry-iq/) · Demo time: 10 min

## Story

New volunteers ask an agent about caring for the collection. Answers come from two places: the conservation handbook and the exhibit catalog.

## Students learn

- Knowledge sources and knowledge bases
- Agent connected to Foundry IQ
- Citations and retrieval reasoning effort

## Demo flow

1. Ask the agent without knowledge. Generic answer.
2. Connect the knowledge base. Ask again and open the citations.
3. Ask "Can I put the brass telescope next to the salt-water tank?" It needs both sources.
4. Change reasoning effort from minimal (no query planning) to low (planned subqueries). Compare tokens and quality.
5. Ask about something missing. The agent should say it does not know.
6. Upload a one-page "new rule" and ask again.

**Wow moment:** one question, split into searches across two sources.

## Azure

Azure AI Search serverless, [file knowledge sources](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-file), agent, chat and embedding models. No storage account or indexer needed.

## To build later

Invented handbook and catalog, seed script, one chat page.

## Cost and fallback

Expected under USD 1 per class. Check the agentic retrieval free allowance and billing plan. Recorded answers as backup.

## Why it is new

The lab builds an expenses agent with one source. This compares sources and effort levels and tests refusal.
