# M6. Donation intake desk

Module: [Get started with AI-powered information extraction in Azure](https://learn.microsoft.com/en-us/training/modules/get-started-information-extraction/) · Demo time: 10 min

## Story

Someone donates a grandfather's brass telescope. They send a handwritten form, a photo and a voicemail about its history. The museum needs one catalog record.

## Students learn

- Content Understanding analyzers and field schemas
- Extraction from documents, images and audio
- Extracted versus generated fields, with confidence

## Demo flow

1. Show the three inputs. Play the voicemail.
2. Show the schema: donor, object, approximate year, materials, condition, story summary.
3. Analyze each input and show JSON with confidence.
4. Merge into one record. Highlight conflicts (form says 1890, voice says "the 1920s").
5. Add a field such as `needs_conservation` live and re-run.
6. Short video clip variant if time allows.

**Wow moment:** the system spots that the form and the voicemail disagree.

## Azure

Content Understanding, chat and embedding models.

## To build later

One page, custom analyzers, invented form, photo and audio files.

## Cost and fallback

Under USD 0.25 per run. Cached JSON.

## Why it is new

The lab extracts invoices. This merges several media types into one business record.
