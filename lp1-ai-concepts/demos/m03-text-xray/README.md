# M3. Text X-ray

Module: [Introduction to natural language processing concepts](https://learn.microsoft.com/en-us/training/modules/introduction-language/) · Demo time: 8 min

## Story

Paste any paragraph and look at it three ways, matching the history of NLP.

## Students learn

- Tokenization and why tokens are not words
- Statistical analysis (frequency, TF-IDF)
- Semantic models: embeddings put similar meanings close together

## Demo flow

1. **Tokens:** colored blocks, token count and estimated cost. Try an emoji, a long German word and another language.
2. **Statistics:** raw word counts (mostly "the"), then TF-IDF, which finds the real topic.
3. **Meaning:** sentences plotted as dots. "The dog chased the ball" lands near "A puppy ran after a toy" with no shared keywords.
4. Students shout a sentence. Add it and guess where it lands.
5. Add "I sat by the river bank" and "The bank approved my loan".

**Wow moment:** sentences with no words in common sit side by side.

## Azure

Embedding model. Tokenizing and TF-IDF run in the app.

## To build later

One page with three panels, a small reference corpus, 2D projection of vectors.

## Cost and fallback

Well under one cent per run. Precomputed vectors work offline for the sample sentences.

## Why it is new

Labs summarize and analyze text with tools. This shows how text becomes numbers.
