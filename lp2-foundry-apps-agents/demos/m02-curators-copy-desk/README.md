# M2. Curator's copy desk

Module: [Get started with generative AI and agents in Azure](https://learn.microsoft.com/en-us/training/modules/get-started-with-generative-ai-and-agents/) · Demo time: 10 min

## Story

Exhibit labels must be accurate, short and suited to the reader. Start with a model, then promote it to an agent that checks its own work.

## Students learn

- Deployments, system instructions, parameters
- Model call versus agent
- Function tools and versioned agents

## Demo flow

1. Ask the model for a label about a meteorite. It is long and may invent facts.
2. Add instructions for an audience: 8-year-old, expert, visitor in a hurry.
3. Switch to the agent. It calls `get_artifact_facts` for true data.
4. It calls `check_label` (word limit, reading level, banned words), fails and rewrites.
5. Show the trace of both tool calls.
6. Edit one style rule and save a new agent version. Run again.

**Wow moment:** the agent's first draft fails the check and it fixes itself.

## Azure

Chat model, Foundry Agent Service, Application Insights for traces.

## To build later

One page, a small invented collection file, two function tools.

## Cost and fallback

Under USD 0.25 per run. Recorded trace.

## Why it is new

The lab adds web search to an agent. This uses your own functions and a verify-and-retry loop.
