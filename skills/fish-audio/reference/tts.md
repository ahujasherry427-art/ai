# Text to Speech

## REST endpoint

```
POST https://api.fish.audio/v1/tts
Authorization: Bearer $FISH_API_KEY
Content-Type: application/json
```

Response body is the raw audio bytes (streamed), content-type matches the
requested `format`.

### Request fields

| Field          | Type   | Notes                                                              |
|----------------|--------|---------------------------------------------------------------------|
| `text`         | string | Required. Text to synthesize.                                     |
| `reference_id` | string | Optional. ID of a voice model (stock or cloned) to speak with.    |
| `references`   | array  | Optional. Inline reference audio + text pairs, as an alternative to `reference_id`. |
| `format`       | string | `mp3` (default), `wav`, `pcm`, or `opus`.                          |
| `mp3_bitrate`  | int    | Bitrate when `format="mp3"` (e.g. 64, 128, 192).                   |
| `opus_bitrate` | int    | Bitrate when `format="opus"`.                                      |
| `sample_rate`  | int    | Output sample rate in Hz.                                          |
| `prosody`      | object | Speed/volume/pitch adjustments.                                    |
| `latency`      | string | `normal` or `balanced` (lower latency, streaming-friendly).        |
| `chunk_length` | int    | Controls audio chunk size for streaming responses.                 |
| `normalize`    | bool   | Text normalization (numbers, abbreviations) before synthesis.      |
| `temperature`  | float  | Sampling temperature — higher is more expressive/variable.         |
| `top_p`        | float  | Nucleus sampling parameter.                                        |

## Python SDK

```python
from fish_audio_sdk import Session, TTSRequest

session = Session("your_api_key")

with open("output.mp3", "wb") as f:
    for chunk in session.tts(TTSRequest(
        text="Hello, world!",
        reference_id="<voice_model_id>",   # omit for a default voice
        format="mp3",
    )):
        f.write(chunk)
```

Async version uses `AsyncSession` with `async for chunk in session.tts(...)`.

## WebSocket streaming

For real-time or long-form text where you want audio to start before the
full script is known, stream text chunks in and audio chunks out:

```python
def text_chunks():
    yield "Hello, "
    yield "this is "
    yield "streaming!"

audio_stream = session.tts.stream_websocket(text_chunks(), latency="balanced")
for chunk in audio_stream:
    ...  # write/play chunk
```

Async equivalent:

```python
async def text_chunks():
    yield "Hello, "
    yield "this is streaming!"

audio_stream = await async_session.tts.stream_websocket(text_chunks(), latency="balanced")
async for chunk in audio_stream:
    ...
```

Use `latency="balanced"` for interactive/real-time use cases (e.g. voice
agents); use the default for best quality when latency doesn't matter.
