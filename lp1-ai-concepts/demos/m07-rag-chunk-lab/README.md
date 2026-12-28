# M7. RAG chunk lab

Module: [Introduction to retrieval-augmented generation concepts](https://learn.microsoft.com/en-us/training/modules/rag-fundamentals/) · Demo time: 10 min

## Story

The rulebook of an invented board game, "Kelp Kingdoms". No model has seen it, so a correct answer must come from retrieval.

## Students learn

- Prepare data: chunk, embed, store
- Retrieve, augment, generate
- Evaluate retrieval and groundedness

## Demo flow

1. Ask "How many turns does a storm last?" without the rulebook. The model guesses.
2. Turn grounding on. It answers and quotes the chunk.
3. Set chunk size very small. The answer breaks. Very large: noise and more tokens.
4. Show the similarity score per chunk and the final prompt that was sent.
5. Ask something not in the rules. Expect "not in the rulebook".
6. Run five test questions and show the scorecard.

**Wow moment:** one slider turns a correct answer into a wrong one.

## Azure

Chat and embedding models. Vectors stay in memory, so no search service is needed.

## To build later

One page, original rulebook text, five test questions with expected answers.

## Cost and fallback

Cents. Precomputed vectors for the default chunk settings.

## Why it is new

The concept lab adds a knowledge source in a chat playground. This exposes each pipeline step and evaluates it.
