# M5. Pixel playground

Module: [Introduction to computer vision concepts](https://learn.microsoft.com/en-us/training/modules/introduction-computer-vision/) · Demo time: 10 min

## Story

To a computer, a picture is a grid of numbers. Start there and climb to multimodal AI.

## Students learn

- Images as pixel arrays
- Convolution filters, the building block of CNNs
- Vision transformers split images into patches
- Multimodal models and image generation

## Demo flow

1. Zoom a small photo until the pixel values appear.
2. Apply a 3x3 filter: blur, sharpen, edge detect. Let a student change one number.
3. Overlay a patch grid and shuffle the patches to explain position.
4. **Game:** shrink the photo to 8, 16, 32, 64 pixels. Class guesses first, then the model guesses.
5. Generate an image from a student's prompt and zoom into its pixels.

**Wow moment:** who recognizes the picture first, the class or the model?

## Azure

Chat model with vision, image model. Steps 1 to 3 run in the browser.

## To build later

One page, canvas-based filters, a few license-free photos.

## Cost and fallback

Under USD 0.25 per run. Filters work offline. Keep two generated images as backup.

## Why it is new

Labs analyze and generate images in a playground. This explains the mechanics first.
