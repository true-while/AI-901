# M6. Scribble to spreadsheet

Module: [Introduction to AI-powered information extraction concepts](https://learn.microsoft.com/en-us/training/modules/introduction-information-extraction/) · Demo time: 8 min

## Story

A community seed library keeps handwritten checkout cards. Turn a phone photo into clean rows.

## Students learn

- OCR reads text and positions
- Field extraction gives text meaning
- Field mapping, validation and confidence
- Human review for doubtful values

## Demo flow

1. Show a messy card.
2. **Layer 1:** OCR boxes and raw text.
3. **Layer 2:** fields (name, seed variety, date, quantity) linked to their boxes.
4. **Layer 3:** rules fix date formats and flag impossible values.
5. Move the confidence slider. Fields below the line go to a "human review" tray.
6. Let a student fill a blank card and photograph it.

**Wow moment:** the slider trades automation against mistakes.

## Azure

Content Understanding and a chat model.

## To build later

One page, one custom analyzer, six fictional sample cards (no real personal data).

## Cost and fallback

Cents. Cached results for the sample cards.

## Why it is new

Labs use invoices and receipts. This uses handwriting and focuses on confidence and review.
