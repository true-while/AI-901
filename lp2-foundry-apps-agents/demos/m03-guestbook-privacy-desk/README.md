# M3. Guestbook privacy desk

Module: [Get started with text analysis in Azure](https://learn.microsoft.com/en-us/training/modules/get-started-text-analysis-azure/) · Demo time: 8 min

## Story

Visitors write guestbook notes in many languages, sometimes with phone numbers and emails. Clean them before anyone analyzes them.

## Students learn

- Language detection, PII redaction, named entity recognition
- When to use Azure Language and when a model
- An agent can use Azure Language as a tool

## Demo flow

1. Show 15 raw entries.
2. Detect languages, then redact personal data. Show before and after.
3. Extract entities (exhibits, places, dates).
4. Send only **redacted** text to the model for themes and tone. Compare determinism and cost.
5. Ask the agent: "Which exhibit should we fix first?" Show its Language tool calls.
6. A student writes a note with a fake phone number. Run it live.

**Wow moment:** personal data is gone before the LLM sees anything.

## Azure

Azure Language (detection, PII, NER), chat model, agent with the Azure Language MCP tool.

Note: Language sentiment analysis retires in 2029, so tone is done by the model. That is a useful talking point.

## To build later

One page, invented entries with fake contact details.

## Cost and fallback

Cents. Cached results.

## Why it is new

Gallery and lab examples analyze reviews. This is a privacy-first pipeline.
