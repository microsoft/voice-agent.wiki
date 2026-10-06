# Voice Agents: 
Microsoft has official Foundry Voice Agent Python and JavaScript samples for creation, management, real-time audio, tools, conversations, and telephony.

# Multi-agent / handoff: 
Microsoft's Voice Agent resource repo contains explicit handoff and subagent examples, including finance and service scenarios.
[finance sample](https://github.com/microsoft/voice-agent/blob/main/docs/README.md)

# Voice best practices: 
Microsoft documents guidance covering latency, turn-taking, recognition, speech-to-speech versus cascaded STT → LLM → TTS architecture, tools, and 
production monitoring.

# Conversation tracing: 
Foundry voice traces represent complete voice conversations, with turn events, transcripts, voice-pipeline operations, model/tool calls, STT/TTS, VAD, latency, and optional audio references.
[Conversation API sample](https://github.com/microsoft/voice-agent/blob/main/samples/README.md)

# Telemetry / OpenTelemetry: 
Foundry uses OpenTelemetry conventions for agent tracing.

# Application Insights: 
Yes. Voice traces flow into the Application Insights resource connected to the Foundry project. No voice-specific exporter is required. 

# HoneyHive Integration: 
It should be possible to export trace from agents and import into HoneyHive.
 
