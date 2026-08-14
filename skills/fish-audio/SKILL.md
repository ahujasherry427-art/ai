---
name: fish-audio
description: Use this skill when the user wants to generate speech from text, transcribe audio to text, or clone/manage voices with the Fish Audio API (fish.audio). Triggers on requests to "text to speech", "TTS", "voice clone", "clone a voice", "speech to text", "transcribe audio", or any mention of Fish Audio / api.fish.audio. Covers both the REST API and the official Python SDK (fish-audio-sdk).
license: Complete terms in LICENSE.txt
---

# Fish Audio API

## Overview

Fish Audio is a text-to-speech (TTS), speech-to-text (ASR), and voice-cloning
platform. All programmatic access goes through the Open API at
`https://api.fish.audio`, authenticated with an API key created in the Fish
Audio account dashboard.

Three capabilities matter for most tasks:

1. **Text to Speech** — synthesize audio from text, optionally in a specific
   (cloned or stock) voice.
2. **Speech to Text (ASR)** — transcribe an audio file to text.
3. **Voice cloning / model management** — turn a short reference audio clip
   into a reusable voice ID that TTS requests can target via `reference_id`.

## Authentication

Every request needs an API key sent as a bearer token:

```
Authorization: Bearer $FISH_API_KEY
```

Never hardcode the key — read it from an environment variable
(`FISH_API_KEY`) or a secret store. Ask the user where their key lives if
it isn't already configured.

## Quick Start (Python SDK)

The official SDK is `fish-audio-sdk` (`pip install fish-audio-sdk`). It
exposes a synchronous `Session` and an async `AsyncSession`.

```python
from fish_audio_sdk import Session, TTSRequest

session = Session("your_api_key")  # or Session(os.environ["FISH_API_KEY"])

with open("output.mp3", "wb") as f:
    for chunk in session.tts(TTSRequest(text="Hello from Fish Audio!")):
        f.write(chunk)
```

To speak in a specific (cloned) voice, pass its model ID as `reference_id`:

```python
audio_chunks = session.tts(TTSRequest(
    text="Hello, world!",
    reference_id="<voice_model_id>",
))
```

See `reference/tts.md` for the full `TTSRequest` field list (format,
bitrate, sample rate, prosody, latency mode, chunk length, temperature,
top_p) and streaming/WebSocket usage.

## Speech to Text

```python
from fish_audio_sdk import Session, ASRRequest

session = Session("your_api_key")

with open("audio.mp3", "rb") as f:
    audio_data = f.read()

response = session.asr(ASRRequest(audio=audio_data))
print(response.text)
```

See `reference/asr.md` for response fields (segments, word-level
timestamps, duration).

## Voice Cloning

Creating a voice model takes a short reference audio clip (as little as
~15 seconds of clean speech; a minute or more improves fidelity) and
returns a voice/model ID to use as `reference_id` in later TTS calls.

```python
from fish_audio_sdk import Session

session = Session("your_api_key")

with open("reference.mp3", "rb") as f:
    model = session.create_model(
        title="My Voice",
        voices=[f.read()],
    )

print(model.id)  # use as reference_id in TTSRequest
```

See `reference/voices.md` for listing, updating, and deleting voice
models.

## Direct REST calls (no SDK)

When a language other than Python is in play, call the REST API directly.

```bash
curl -s -X POST https://api.fish.audio/v1/tts \
  -H "Authorization: Bearer $FISH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello from Fish Audio!"}' \
  --output output.mp3
```

Full endpoint list, request/response schemas, and error codes are in
`reference/rest-api.md`.

## Workflow guidance

- Prefer the Python SDK over raw REST calls when the project is
  Python — it handles chunked audio streaming and retries.
- For voice cloning, confirm with the user that they have rights to the
  reference voice before generating a clone — don't clone a voice from
  audio the user doesn't have permission to use.
- Default to `mp3` output format unless the user needs raw PCM/WAV for
  further processing, or `opus`/low latency for real-time playback.
- For long-form or real-time text, use the WebSocket streaming API
  (`session.tts.stream_websocket` / `AsyncWebSocketSession`) instead of
  buffering the whole script into one request — see `reference/tts.md`.
