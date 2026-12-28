# M1. Endpoint passport

Module: [Get started with AI in Azure](https://learn.microsoft.com/en-us/training/modules/get-started-with-ai-in-azure/) · Demo time: 8 min

## Story

The museum front desk has one Foundry resource. Visit each "door" into it and stamp the passport.

## Students learn

- Resource, project and deployment
- Endpoints: project, OpenAI-compatible and Foundry Tools
- Keyless authentication and roles
- Tokens drive cost

## Demo flow

1. Show the resource group created by `azd`.
2. Send "Welcome a visitor" through the project SDK. Show URL, headers and response.
3. Send it through the OpenAI-compatible endpoint. Compare.
4. Call a Foundry Tool (language detection) on the same resource.
5. Read the meter: latency, input and output tokens, estimated cost.
6. Use a test identity with no role. Get **403**. Explain the fix. A [local run](../../../hosting.md) has no managed identity, so it replays a captured response and says so on screen.

**Wow moment:** a real 403 (published app), and why no key is needed when access is right.

## Azure

Foundry resource and project, chat model. When published, a second managed identity with no roles.

## To build later

One page with a button per endpoint and a request inspector. The test identity avoids waiting for role changes to propagate.

## Cost and fallback

Cents. Saved request and response samples.

## Why it is new

The lab creates a project in the portal. This explains how an application actually connects.
