# Common FAQ

Frequently asked questions about Voice Agent, getting started, and troubleshooting.

[[Reference architecture / samples / best practices]]

[[How to port a voice agent from Copilot Studio to Voice Agent In Foundry Service]]

## What is Voice Agent?

Voice Agent in Foundry Agent Service combines real-time voice interaction with agent capabilities such as instructions, tools, knowledge, and orchestration.

Voice Live provides the real-time voice capabilities used by Voice Agent.

## What can I find in this repository?

This repository is a community hub containing documentation, samples, a local demo portal, and a place to report bugs or request features.

Start with the [repository overview](https://github.com/microsoft/voice-agent).

## How do I get started?

Choose the experience that fits your needs:

- **Browser experience:** Follow the [portal setup guide](https://github.com/microsoft/voice-agent/blob/main/portal/README.md).
- **Code examples:** Follow the [samples guide](https://github.com/microsoft/voice-agent/blob/main/samples/README.md).

Each guide describes its prerequisites, configuration, and startup steps.

## What do I need to run the examples?

Requirements vary by example. Generally, you need an authorized Azure Foundry project, Azure credentials, and the dependencies listed in the example's README.

Voice conversation examples also require a microphone and audio output device. Check the relevant guide for runtime versions and additional audio dependencies.

## Can I run the project on Windows?

The repository documents Linux as its supported environment and recommends WSL2 for Windows. Individual samples may document additional platform support or exceptions.

Follow the platform instructions for the specific example you are running.

## Can I run the portal offline?

The portal runs locally, but its backend uses Azure Foundry. It requires network access and an authorized Foundry project.

See the [portal guide](https://github.com/microsoft/voice-agent/blob/main/portal/README.md) for configuration details.

## Can an agent use tools or external knowledge?

Yes. The samples demonstrate integrations such as MCP tools, local functions, and Foundry IQ.

Check the [samples guide](https://github.com/microsoft/voice-agent/blob/main/samples/README.md) for an example matching your scenario and its setup requirements.

## What should I check if a conversation fails?

Check the following:

1. Your Azure authentication and project permissions.
2. The configured project endpoint and agent settings.
3. The sample's required dependencies.
4. Microphone permissions and selected audio devices.
5. Network connectivity and the exact error message.

If the problem continues, report it with the diagnostic details below.

## How do I report a bug?

Search [existing issues](https://github.com/microsoft/voice-agent/issues), then [open a new issue](https://github.com/microsoft/voice-agent/issues/new).

Include:

- Steps to reproduce.
- Expected and actual behavior.
- Sample name, SDK version, and operating system.
- Azure region and model, when applicable.
- Failure time in UTC and available session or request IDs.
- Sanitized error messages or logs.

Remove credentials, tokens, and personal data before posting.

## How do I request a new feature?

[Open an issue](https://github.com/microsoft/voice-agent/issues/new) with a title such as `[Feature] <brief description>`.

[[Backlogs]]

Describe the problem you want to solve, your proposed capability, an example workflow, existing workarounds, and what a successful implementation would look like.