
# Voice Email Agent


This repository contains a voice email agent that can receive and send email via AgentMail. The agent implementation and entrypoint live in `src/agent.py`.

**Deployed URL**
The agent is deployed at: [https://revrag-2nec4j.sandbox.livekit.io/](https://revrag-2nec4j.sandbox.livekit.io/)

**Setup**

- **Clone & sync dependencies:**

```bash
git clone [<repo-url>](https://github.com/alhassan069/voiceAgent.git)
cd voiceAgent
uv sync
```
- **Environment file:** copy and edit the example env file:

```bash
cp .env.example .env.local
```
- Fill the required environment variables listed below.

**How to run**

- Download required ML assets (VAD, turn detector) once before first run:

```bash
uv run python src/agent.py download-files
```
- Run locally in a console session (speak to the agent from your terminal):

```bash
uv run python src/agent.py console
```
- Run in development mode (connect with a frontend or SIP):

```bash
uv run python src/agent.py dev
```
- Start the agent for production-style usage:

```bash
uv run python src/agent.py start
```

**Required environment variables**

- `LIVEKIT_URL` — LiveKit Cloud URL
- `LIVEKIT_API_KEY` — LiveKit API key
- `LIVEKIT_API_SECRET` — LiveKit API secret
- `AGENTMAIL_API_KEY` — AgentMail API key
- `AGENTMAIL_USERNAME` — AgentMail inbox username

Sign up for [AgentMail](https://agentmail.to/)  and [LiveKit Cloud](https://cloud.livekit.io/) to obtain these credentials.

Store these in `.env.local` and load them with the LiveKit CLI or your preferred method.

**SDKs and libraries used**

- LiveKit Agents Python SDK (core agent runtime)
- `livekit` rtc and plugins (VAD, turn detector, noise cancellation)
- `agentmail` Python client for AgentMail integration
- Model providers used in `src/agent.py`: Deepgram (STT), OpenAI (LLM), Cartesia (TTS)

**External services**

- LiveKit Cloud — real-time audio/video signaling and rooms
- AgentMail — email inbox and webhooks for receiving/sending messages
- Third-party model providers (Deepgram, OpenAI, Cartesia) for STT/LLM/TTS

**Known limitations**

- This repo is a demo/starter project intended for development and testing. Do not treat it as production-ready.
- You must download model assets (`uv run python src/agent.py download-files`) before the agent can handle audio.
- Secrets and API keys must be set up in `.env.local`; there is no secret management included.
- Audio model configuration and noise-cancellation settings in `src/agent.py` are tuned for examples and may require adjustment for production traffic or telephony.
