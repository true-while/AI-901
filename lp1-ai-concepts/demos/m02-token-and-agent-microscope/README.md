# M2. Token and agent microscope

Module: [Introduction to generative AI and agents](https://learn.microsoft.com/en-us/training/modules/fundamentals-generative-ai/) · Demo time: 10 min

## Story

Two lenses. Lens 1 shows how a language model picks the next word. Lens 2 shows what an agent does that a model alone cannot.

## Students learn

- LLMs predict tokens from probabilities
- Prompt wording changes the probabilities
- An agent = model + instructions + tools + loop

## Demo flow

1. **Lens 1:** type "The best pet for an astronaut is". Bars show the top next tokens.
2. Move the temperature slider and regenerate. Low repeats, high wanders.
3. Add "You are a pirate." and watch the bars change.
4. **Lens 2:** ask the plain model "Can I cycle to class tomorrow, and when must I leave?" It guesses.
5. Ask the agent. A timeline shows think, call `get_weather`, call `get_travel_time`, answer.
6. Switch off one tool and ask again. The agent says what it cannot know.

**Wow moment:** the step-by-step agent timeline.

## Azure

Chat model. Lens 1 runs a small open model (GPT-2) in the browser, so it costs nothing and shows real probabilities. Tell students that large models work on the same principle but are far more capable.

## To build later

One page with two tabs. Two tools that return fixed sample data, so results are repeatable.

## Cost and fallback

Cents. Lens 1 works with no Azure at all once the small model is cached.

## Why it is new

Labs chat with a model and add web search. This shows probabilities and the loop itself.
