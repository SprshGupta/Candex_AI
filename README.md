# Outbound AI Voice Agent (Pipecat + Twilio)

A phone agent that places outbound calls through Twilio and holds a real-time voice conversation using Pipecat, Deepgram STT, Google Gemini and Cartesia TTS.

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Pipecat](https://img.shields.io/badge/Pipecat-voice%20pipeline-1F1F1F)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-Voice-F22F46?logo=twilio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Directory Structure](#directory-structure)
- [File Reference](#file-reference)
- [Getting Started](#getting-started)
- [How to Run](#how-to-run)
- [Usage / API Reference](#usage--api-reference)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Troubleshooting / Notes](#troubleshooting--notes)
- [Credits](#credits)

## Overview

Outbound calling (lead follow-up, appointment reminders, product demos) usually needs a human on the line. This project replaces that with an AI voice assistant: you send one HTTP request with a phone number, the server dials it through Twilio, and when the person answers, a Pipecat pipeline talks with them in real time.

It was built for a client deployment as an enterprise AI-assistant persona whose behaviour is defined in `prompt.md`. It is useful to developers who want a small, deployable reference for:

- starting outbound calls with the Twilio REST API,
- bridging Twilio Media Streams into a Pipecat pipeline over WebSocket,
- running the call server and the bot in one container, or splitting the bot out to Pipecat Cloud.

The code is adapted from Pipecat's Twilio "dial-out" example (see [Credits](#credits)).

## Key Features

- **One-request dial-out**: `POST /dialout` with `to_number` and `from_number` starts a Twilio call.
- **TwiML bridge**: `/twiml` returns `<Connect><Stream>` so Twilio streams call audio to the bot's WebSocket, passing `to_number` and `from_number` as stream parameters.
- **Real-time voice pipeline** (`bot.py`): Deepgram STT, Gemini LLM, Cartesia TTS, Silero VAD, at 8 kHz telephony audio.
- **Prompt as a file**: the system instruction is read from `prompt.md`.
- **Immediate greeting**: a fixed `TTSSpeakFrame` is spoken as soon as the call's WebSocket connects.
- **Latency logging**: a `MetricsLogger` processor logs TTFB and processing time per pipeline stage.
- **Two modes**: `ENV=local` runs the bot in-process behind the FastAPI server; `ENV=production` routes the stream to a bot hosted on Pipecat Cloud.
- **Container-ready**: multi-stage Dockerfile with a non-root user and a `/health` health check, plus a Render blueprint.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12 (Docker), 3.11+ (`pyproject.toml`) |
| Voice pipeline | Pipecat (`pipecat-ai` with websocket, deepgram, google, cartesia, silero, runner extras) |
| Telephony | Twilio Programmable Voice (REST API, TwiML, Media Streams) |
| Speech-to-text | Deepgram (`DeepgramSTTService`) |
| LLM | Google Gemini (`GoogleLLMService`) |
| Text-to-speech | Cartesia (`CartesiaTTSService`) |
| Voice activity detection | Silero (`SileroVADAnalyzer`) |
| HTTP / WebSocket server | FastAPI, Uvicorn |
| Logging / config | Loguru, python-dotenv |
| Packaging / hosting | Docker, Render (`render.yaml`), Pipecat Cloud (`pcc-deploy.toml`) |

## Architecture

```mermaid
sequenceDiagram
    participant C as Client (curl / CRM)
    participant S as server.py (FastAPI)
    participant T as Twilio
    participant P as Phone
    participant B as bot.py (Pipecat)

    C->>S: POST /dialout {to_number, from_number}
    S->>T: calls.create(url = LOCAL_SERVER_URL/twiml)
    T->>P: Ring
    P-->>T: Answer
    T->>S: POST /twiml (form: To, From)
    S-->>T: TwiML <Connect><Stream url=wss://.../ws>
    T->>S: WebSocket /ws (Media Stream)
    S->>B: bot(WebSocketRunnerArguments)
    loop Conversation
        B->>B: Deepgram STT → Gemini → Cartesia TTS
        B-->>T: 8 kHz audio frames
    end
```

Pipeline order inside `bot.py`:

```
transport.input → DeepgramSTT → user aggregator (Silero VAD) → GeminiLLM
  → CartesiaTTS → transport.output → assistant aggregator → MetricsLogger
```

- In **local mode** (`ENV=local`, the default), `/twiml` points Twilio at `wss://<LOCAL_SERVER_URL host>/ws`, so the same FastAPI process runs the bot.
- In **production mode** (`ENV=production`), `/twiml` points Twilio at Pipecat Cloud (`wss://api.pipecat.daily.co/ws/twilio`) and adds a `_pipecatCloudServiceHost` parameter of `AGENT_NAME.ORGANIZATION_NAME`, so the bot runs on Pipecat Cloud while `server.py` only places calls and serves TwiML.

## Directory Structure

```
.
├── server.py          # ▶ FastAPI app: GET /health, POST /dialout, POST /twiml, WS /ws (runs the bot)
├── server_utils.py    # Pydantic models, Twilio call creation, TwiML generation, WebSocket URL selection by ENV
├── bot.py             # Pipecat pipeline (STT → LLM → TTS), greeting, metrics logger; `bot()` entry for Pipecat Cloud
├── prompt.md          # System instruction for the LLM (persona, scope, tone)
├── requirements.txt   # Pinned dependencies used by the Docker image
├── pyproject.toml     # Project metadata/dependencies for `uv` (includes pipecatcloud)
├── Dockerfile         # Multi-stage python:3.12-slim image; runs uvicorn server:app, non-root, health check
├── .dockerignore      # Keeps .env, caches, README and pcc-deploy.toml out of the image
├── render.yaml        # Render blueprint: one Docker web service on port 7860 with /health check
├── pcc-deploy.toml    # Pipecat Cloud deployment settings (agent name, secret set, min agents)
├── env.example        # Environment variable template (copy to .env)
├── .gitignore         # Keeps secrets, caches, venvs and build output out of git
└── README.md          # This file
```

## File Reference

| File | Purpose | How / when to run |
|---|---|---|
| ▶ `server.py` | Call server and (in local mode) bot host | `python server.py` or `uvicorn server:app --host 0.0.0.0 --port 7860`. Run this for any call. |
| `server_utils.py` | Helpers imported by `server.py` | Not run directly |
| `bot.py` | Voice pipeline; `bot(runner_args)` is the Pipecat Cloud entry point | Not run directly locally (imported by `/ws`); deployed as the bot in production mode |
| `prompt.md` | LLM system instruction | Edit, then restart the server / redeploy the bot |
| `requirements.txt` | Dependencies for pip / Docker | `pip install -r requirements.txt` |
| `pyproject.toml` | Dependencies for `uv` | `uv sync` |
| `Dockerfile` | Container for the server (+ in-process bot) | `docker build -t outbound-voice-agent .` |
| `render.yaml` | Render deployment | Used by Render when you create a Blueprint |
| `pcc-deploy.toml` | Pipecat Cloud deployment config | Read by the Pipecat Cloud CLI (`pipecatcloud` package) |
| `env.example` | Env template | `cp env.example .env` |

## Getting Started

### Prerequisites

- Python **3.11+** (the Docker image uses 3.12)
- A **Twilio** account: Account SID, Auth Token and a voice-capable phone number
- API keys for **Google (Gemini)**, **Deepgram** and **Cartesia**
- A public HTTPS URL for the server so Twilio can reach `/twiml` and `/ws` (for local development, a tunnel such as ngrok)
- Docker (optional), `uv` (optional)

### Clone and install

With pip (same dependency set as the Docker image):

```bash
git clone <repo-url>
cd <repo-dir>

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Or with `uv` (uses `pyproject.toml`):

```bash
uv sync
```

> `requirements.txt` pins `pipecat-ai==0.0.105`, while `pyproject.toml` asks for `pipecat-ai>=1.0.0` plus `pipecatcloud`. The two install different Pipecat versions; see [Notes](#troubleshooting--notes).

### Environment setup

```bash
cp env.example .env
# then fill in your own values
```

| Variable | Required | Description |
|---|---|---|
| `GOOGLE_API_KEY` | Yes | Gemini API key for the LLM |
| `DEEPGRAM_API_KEY` | Yes | Deepgram API key for speech-to-text |
| `CARTESIA_API_KEY` | Yes | Cartesia API key for text-to-speech |
| `TWILIO_ACCOUNT_SID` | Yes | Twilio account SID (call creation and stream serializer) |
| `TWILIO_AUTH_TOKEN` | Yes | Twilio auth token |
| `LOCAL_SERVER_URL` | Yes | Public `https://` base URL of this server; Twilio fetches `<url>/twiml`, and in local mode streams to `wss://<host>/ws` |
| `ENV` | No | `local` (default) runs the bot in-process; `production` routes to Pipecat Cloud |
| `AGENT_NAME` | Production only | Pipecat Cloud agent name |
| `ORGANIZATION_NAME` | Production only | Pipecat Cloud organization name |
| `PORT` | No | Server port when run via `python server.py` or Docker (default `7860`) |

### Model weights

None to download. STT, LLM and TTS are hosted APIs; the Silero VAD model is bundled with Pipecat's `silero` extra.

## How to Run

| Task | File | Command |
|---|---|---|
| Start the server (local mode, bot in-process) | `server.py` | `python server.py` |
| Same, with `uv` | `server.py` | `uv run server.py` |
| Same, with Uvicorn directly | `server.py` | `uvicorn server:app --host 0.0.0.0 --port 7860` |
| Expose it to Twilio during development | — | `ngrok http 7860`, then set `LOCAL_SERVER_URL` to the HTTPS URL and restart |
| Build the Docker image | `Dockerfile` | `docker build -t outbound-voice-agent .` |
| Run the Docker image | `Dockerfile` → `server.py` | `docker run --env-file .env -p 7860:7860 outbound-voice-agent` |
| Place a call | `server.py` (`/dialout`) | see [Usage](#usage--api-reference) |

Typical local session:

```bash
# Terminal 1
source .venv/bin/activate
python server.py            # listens on 0.0.0.0:7860

# Terminal 2
ngrok http 7860             # copy the https URL into LOCAL_SERVER_URL in .env, restart Terminal 1

# Terminal 3
curl -X POST "$LOCAL_SERVER_URL/dialout" \
  -H "Content-Type: application/json" \
  -d '{"to_number": "+15551234567", "from_number": "+15559876543"}'
```

There are no tests, Makefile or docker-compose file in this repository.

## Usage / API Reference

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Liveness check, returns `{"status": "ok"}` (used by Docker and Render) |
| `POST` | `/dialout` | Starts an outbound call via Twilio |
| `POST` | `/twiml` | Called **by Twilio** when the call connects; returns TwiML that opens a Media Stream |
| `WS` | `/ws` | Twilio Media Stream endpoint; runs `bot.bot()` for the call (local mode) |

### `POST /dialout`

Request body:

| Field | Type | Description |
|---|---|---|
| `to_number` | string | Number to call, E.164 (e.g. `+15551234567`) |
| `from_number` | string | Twilio number you own, E.164 |

```bash
curl -X POST https://<your-public-url>/dialout \
  -H "Content-Type: application/json" \
  -d '{"to_number": "+15551234567", "from_number": "+15559876543"}'
```

Response:

```json
{"call_sid": "CAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "status": "call_initiated", "to_number": "+15551234567"}
```

Errors: invalid or missing fields return `400` (`Invalid request data: ...`). A missing `LOCAL_SERVER_URL` or Twilio credentials raises an error in `make_twilio_call`.

### `POST /twiml` (Twilio webhook)

Twilio posts form fields `To` and `From`. The response looks like:

```xml
<Response>
  <Connect>
    <Stream url="wss://<host>/ws">
      <Parameter name="to_number" value="..."/>
      <Parameter name="from_number" value="..."/>
    </Stream>
  </Connect>
  <Pause length="20"/>
</Response>
```

The bot reads `to_number` / `from_number` from the stream's start message and logs them. Extend `DialoutRequest` in `server_utils.py` and add more `stream.parameter(...)` calls to pass per-call context (customer data, campaign ID) to the bot.

## Configuration

| Where | What you can change |
|---|---|
| `prompt.md` | Persona, supported topics, tone and guardrails for the LLM |
| `bot.py` → `on_client_connected` | The opening sentence spoken when the call connects |
| `bot.py` → `CartesiaTTSService.Settings(voice=...)` | Cartesia voice ID |
| `bot.py` → `PipelineParams` | Audio sample rates (8000 Hz in/out), metrics flags |
| `bot.py` → `LLMUserAggregatorParams` | VAD analyzer (Silero) for turn detection |
| `server_utils.py` → `get_websocket_url()` | Pipecat Cloud regional WebSocket URL for production (us-west default; us-east, eu-central and ap-south are listed in comments) |
| `server_utils.py` → `generate_twiml()` | Stream parameters and the trailing `<Pause length="20">` |
| `pcc-deploy.toml` | Pipecat Cloud `agent_name`, `secret_set`, `[scaling] min_agents` |
| `.env` | Credentials and mode, see [Environment setup](#environment-setup) |

## Deployment

### Docker

The multi-stage `Dockerfile` installs `requirements.txt` with build tools in a builder stage, then copies only `server.py`, `server_utils.py`, `bot.py` and `prompt.md` into a slim runtime with `ffmpeg` and `libsndfile1`. It runs as a non-root user (`appuser`), exposes port 7860, and health-checks `/health`.

```bash
docker build -t outbound-voice-agent .
docker run --env-file .env -p 7860:7860 outbound-voice-agent
```

### Render

`render.yaml` defines one Docker web service (Singapore region, `starter` plan, port 7860, health check `/health`). Create a Blueprint in Render, then set `GOOGLE_API_KEY`, `DEEPGRAM_API_KEY`, `CARTESIA_API_KEY`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` and `LOCAL_SERVER_URL` (the service's own public URL). `ENV` is not set there, so the service runs in local mode with the bot in-process.

### Pipecat Cloud (bot only)

For production mode, deploy `bot.py` to Pipecat Cloud using `pcc-deploy.toml` (agent `twilio-chatbot-dial-out`, secret set `twilio-chatbot`, `min_agents = 1`), following the [Pipecat Cloud quickstart](https://docs.pipecat.ai/getting-started/quickstart). Then run `server.py` anywhere with `ENV=production`, `AGENT_NAME` and `ORGANIZATION_NAME` set. Note that this repo's `Dockerfile` packages the FastAPI server, not a Pipecat Cloud base image.

## Troubleshooting / Notes

| Symptom | Likely cause | Fix |
|---|---|---|
| `ValueError: Missing LOCAL_SERVER_URL` | Env var not set | Set it to the server's public `https://` URL |
| `ValueError: Missing Twilio credentials` | `TWILIO_ACCOUNT_SID` / `TWILIO_AUTH_TOKEN` empty | Fill them in `.env` |
| Twilio call connects then hangs up / silence | Twilio cannot reach `/ws` (wrong URL, tunnel restarted) | Update `LOCAL_SERVER_URL` and restart |
| Twilio rejects the call | `from_number` not owned by the account, or trial-account restrictions | Use a number from your Twilio account; verify destination numbers on trial accounts |
| Production calls do not reach the bot | Pipecat Cloud region mismatch | Change the URL in `get_websocket_url()` to your region |

Known limitations, from the code:

- **`/dialout` has no authentication.** Anyone who can reach the server can make your Twilio account place calls. Add an API key or restrict network access before exposing it.
- `/twiml` does not validate Twilio's request signature.
- `requirements.txt` (Docker) pins `pipecat-ai==0.0.105`, while `pyproject.toml` requires `>=1.0.0`. `bot.py` uses the `Settings(...)` constructor style for the Gemini and Cartesia services, so check it against the installed Pipecat version.
- The server handles one Uvicorn worker (`--workers 1` in Docker); each call runs a full pipeline in that process.
- Caller and callee numbers are written to logs.

## Credits

- Adapted from the Twilio dial-out example in [Pipecat](https://github.com/pipecat-ai/pipecat) by Daily. The source files keep their original `Copyright (c) 2025, Daily`, BSD 2-Clause License headers.
