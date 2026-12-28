# M1. Which AI is this?

Module: [Introduction to AI concepts](https://learn.microsoft.com/en-us/training/modules/get-started-ai-fundamentals/) · Demo time: 8 min

## Story

A game show. The class gets an everyday task and votes on which AI workload solves it. Then the app reveals the answer and runs a tiny live example.

Sample tasks: "Read the number on a parking ticket", "Draft a party invitation", "Caption a video call", "Is this bicycle photo missing a wheel?", "Add up my cart" (**not AI**, plain code).

## Students learn

- The six workloads: generative AI and agents, text, speech, vision, information extraction
- Not every problem needs AI
- One Responsible AI principle per task card

## Demo flow

1. Show a task card. Class votes by show of hands or chat.
2. Reveal the workload and why.
3. Press **Run it**: a live call returns text, audio, an image or extracted fields.
4. Flip the card: "What could go wrong?" shows the Responsible AI risk.
5. Let a student suggest a task. The model classifies it and explains.

**Wow moment:** the "not AI" card, where plain code is instant, free and always correct.

## Azure

Chat model, Speech (text to speech), image model. Demo hub page.

## To build later

One page, about 12 task cards in a JSON file, one classifier prompt.

## Cost and fallback

Cents per run. If Azure is unavailable, cards show pre-recorded results.

## Why it is new

The concept lab explores workloads by chatting with an agent. This is a voting game with a "not AI" contrast.
