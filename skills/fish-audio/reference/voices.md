# Voice Cloning & Model Management

A "model" in the Fish Audio API is a voice — either one of Fish Audio's
stock voices or one cloned from a reference audio clip. Once created, its
`id` is passed as `reference_id` to the TTS endpoint to speak in that
voice.

## Create a voice model (clone a voice)

```python
from fish_audio_sdk import Session

session = Session("your_api_key")

with open("reference.mp3", "rb") as f:
    model = session.create_model(
        title="My Voice",
        description="Optional description",
        voices=[f.read()],   # one or more reference audio clips
    )

print(model.id)
```

Guidance:
- A single clean clip of ~15 seconds is enough for a rough clone; a
  minute or more of varied, clean speech improves fidelity.
- Background noise, music, or multiple speakers in the reference clip
  degrade clone quality — ask the user for a cleaner clip if results are
  poor.
- Always confirm the user has rights to clone the voice in the
  reference audio before creating the model.

## List / get / update / delete models

```python
models = session.list_models()          # paginated list of your models
model = session.get_model(model_id)      # fetch one model's details
session.update_model(model_id, title="New Title")
session.delete_model(model_id)
```

## REST equivalents

```
POST   https://api.fish.audio/model          # create (multipart form: title, voices[])
GET    https://api.fish.audio/model          # list
GET    https://api.fish.audio/model/{id}     # get
PATCH  https://api.fish.audio/model/{id}     # update
DELETE https://api.fish.audio/model/{id}     # delete
```

All require `Authorization: Bearer $FISH_API_KEY`.
