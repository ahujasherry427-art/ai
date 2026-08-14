# Speech to Text (ASR)

## REST endpoint

```
POST https://api.fish.audio/v1/asr
Authorization: Bearer $FISH_API_KEY
Content-Type: application/json
```

### Request fields

| Field    | Type   | Notes                                                |
|----------|--------|-------------------------------------------------------|
| `audio`  | bytes  | Required. Raw audio bytes (base64-encoded over REST). |
| `language` | string | Optional language hint (ISO code).                  |

### Response fields

| Field      | Type   | Notes                                          |
|------------|--------|-------------------------------------------------|
| `text`     | string | Full transcript.                               |
| `duration` | number | Audio duration in milliseconds.                |
| `segments` | array  | Per-segment/word timestamps and confidence, when available. |

## Python SDK

```python
from fish_audio_sdk import Session, ASRRequest

session = Session("your_api_key")

with open("audio.mp3", "rb") as f:
    audio_data = f.read()

response = session.asr(ASRRequest(audio=audio_data))
print(response.text)
print(f"Duration: {response.duration}ms")
```

Async equivalent uses `AsyncSession.asr(...)` with `await`.

## Notes

- Accepts common audio containers (mp3, wav, etc.) — no need to
  pre-convert unless the file is in an unusual codec.
- For long recordings, check the SDK/API's max file size or duration
  limit before uploading; split the audio if it's rejected.
