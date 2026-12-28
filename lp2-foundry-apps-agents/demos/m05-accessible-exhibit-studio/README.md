# M5. Accessible exhibit studio

Module: [Get started with computer vision in Azure](https://learn.microsoft.com/en-us/training/modules/get-started-vision-azure/) · Demo time: 10 min

## Story

Make a new exhibit accessible to blind and low-vision visitors, then advertise it.

## Students learn

- Multimodal image analysis
- Image generation and prompt writing
- Verifying generated content
- Video generation concepts

## Demo flow

1. Upload a photo of any classroom object, "the new artifact".
2. Get short alt text, then a rich description. Read it aloud with text to speech.
3. Ask a question the photo cannot answer. Discuss hallucination.
4. Generate an exhibit poster from the description.
5. Send the poster back to the vision model to check spelling and content.
6. Video (talk only): show the catalog models and a pre-made clip if you have one.

**Wow moment:** close your eyes and listen to the description of the object.

## Azure

Chat model with vision, image model, Speech. No video model is deployed, to control cost and risk.

## To build later

One page with upload or webcam, alt-text prompt, poster prompt, check prompt.

## Cost and fallback

Under USD 0.50 per run. Sample photo with cached results.

## Why it is new

The lab analyzes and generates images separately. This is one accessibility workflow with a verification step.
