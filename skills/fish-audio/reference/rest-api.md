# Fish Audio REST API Reference

Base URL: `https://api.fish.audio`

All endpoints require:

```
Authorization: Bearer $FISH_API_KEY
```

## Endpoints

| Method | Path            | Purpose                                   |
|--------|-----------------|--------------------------------------------|
| POST   | `/v1/tts`       | Text to speech. Returns streamed audio.   |
| POST   | `/v1/asr`       | Speech to text (transcription).           |
| POST   | `/model`        | Create a voice model (clone a voice).     |
| GET    | `/model`        | List your voice models.                   |
| GET    | `/model/{id}`   | Get a voice model's details.              |
| PATCH  | `/model/{id}`   | Update a voice model's metadata.          |
| DELETE | `/model/{id}`   | Delete a voice model.                     |

See `tts.md`, `asr.md`, and `voices.md` in this directory for full
request/response field tables and SDK equivalents for each endpoint.

## Errors

Errors are returned as JSON with an HTTP status code (`401` for a bad or
missing API key, `422` for invalid request fields, `429` for rate
limiting). Read the response body's `message`/`detail` field for the
specific problem before retrying.

## Where to look things up live

The docs above were assembled from public information about the Fish
Audio API. Endpoint details (new fields, pricing, rate limits) can
change — when precision matters, point the user to the live docs at
https://docs.fish.audio and the SDK source at
https://github.com/fishaudio/fish-audio-python rather than relying on
this file alone.
