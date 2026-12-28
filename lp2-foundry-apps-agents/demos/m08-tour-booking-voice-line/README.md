# M8. Tour booking voice line

Module: [Get started with voice agents in Microsoft Foundry](https://learn.microsoft.com/en-us/training/modules/get-started-foundry-voice-agents/) · Demo time: 10 min

## Story

A teacher "phones" the museum to book a school group tour.

## Students learn

- Create and configure a voice agent
- Instructions written for speech, turn detection, interruption
- Tools, guardrails, then test and improve

## Demo flow

1. Start a call: "I'd like to bring 28 students next Tuesday."
2. The agent calls `check_slots`, offers times and reads back the booking.
3. Interrupt it mid-sentence and change the date.
4. A student plays a "difficult caller" card: off topic, 200 students, mumbling, asking for another caller's booking.
5. Review the transcript and trace.
6. Fix one instruction, save a new version and repeat the failed call.

**Wow moment:** the class tries to break the agent, then watches you improve it.

## Azure

[Voice agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-voice-agent) in Foundry Agent Service with a service-managed model. Bookings are in memory. No real telephone number.

## To build later

Browser call page, two tools, caller cards, sample calendar.

## Cost and fallback

Expected under USD 1 for a few short calls. Billed by audio tokens, so end calls when done. Keep a recorded call for noisy rooms.

## Why it is new

The lab configures a voice agent in the playground. This adds tools, adversarial testing and an improvement cycle.
