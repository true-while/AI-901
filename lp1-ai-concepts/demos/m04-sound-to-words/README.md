# M4. Sound to words

Module: [Introduction to AI speech concepts](https://learn.microsoft.com/en-us/training/modules/introduction-ai-speech/) · Demo time: 8 min

## Story

Follow one sentence from microphone to text, then back to sound.

## Students learn

- Recognition pipeline: audio features, phonemes, language model, text
- Synthesis pipeline: text, phonemes, prosody, waveform
- Noise, accent and similar sounds affect accuracy

## Demo flow

1. Record a tongue twister. Show waveform and spectrogram.
2. Show the phonemes and words with confidence scores.
3. Say "recognize speech", then "wreck a nice beach". Discuss context.
4. Repeat with music playing and compare confidence.
5. **Reverse:** type a sentence. Move pitch and speed sliders and pick a speaking style.
6. A cartoon mouth moves using viseme timing.

**Wow moment:** your own voice broken into phonemes.

## Azure

Speech (recognition, pronunciation assessment for phonemes, synthesis with visemes).

## To build later

One page, browser recording, spectrogram drawn locally.

## Cost and fallback

Cents. Ship recorded sample clips and saved results in case the room has no microphone or network.

## Why it is new

Labs talk to a voice agent. This opens the speech pipeline itself.
