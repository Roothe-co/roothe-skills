<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Video inputs: frames and references

<a id="video-inputs"></a>
## Frames & references tutorial

Guide the video with images, a video or audio in `content`.

| `role` | Item type | What it does |
|---|---|---|
| `first_frame` | `image_url` | The video starts with this image. |
| `last_frame` | `image_url` | The video ends with this image. Use it together with `first_frame`. |
| `reference_image` | `image_url` | People, products or a style to include, without fixing the first frame. |
| `reference_video` | `video_url` | Movement or content to follow, or the video to edit or extend. Uses the lower "with an input video" price. |
| `reference_audio` | `audio_url` | A sound or voice to use. |
| (no role) | `draft_task` | Turns a finished draft into the final video. See [Draft mode tutorial](video-drafts.md#video-drafts). |

**Item format**

```
{ "type": "image_url", "image_url": { "url": "https://example.com/start.jpg" }, "role": "first_frame" }
```

- Images and audio can be https URLs or base64 data URLs. Videos must be public https URLs.
- Before the video is queued, every input is uploaded and checked, so a request with inputs takes longer to return (an image usually a few seconds, a video longer). An input that can't be used is refused at once with `400 invalid_request` (`param: "content"`) or `content_blocked`, and nothing is charged. If the upload takes too long you get `503 temporarily_unavailable`: nothing was charged, retry in a minute.
- A base64 input must be a full data URL, for example `data:image/png;base64,...`.
- A reference video needs at least 407,696 pixels per frame: 854x480 works, 640x360 is refused.
- With a `first_frame` image, leave `ratio` out or set it to `adaptive` so the video keeps the image's shape.
- On the `seedance-2.0` models, first and last frame images can't be combined with reference images, videos or audio, and reference audio needs a reference image or video. Counts per model: [Choose a model](videos.md#seedance-models).
- Size and length limits for images, videos and audio: [Limits](errors-and-retries.md#limits).

### First and last frame

**Request**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "The white teapot slowly turns glossy cobalt blue",
  "seconds": 4,
  "resolution": "480p",
  "content": [
    {
      "type": "image_url",
      "image_url": {
        "url": "https://example.com/start.jpg"
      },
      "role": "first_frame"
    },
    {
      "type": "image_url",
      "image_url": {
        "url": "https://example.com/end.jpg"
      },
      "role": "last_frame"
    }
  ]
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/videos",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedance-2.5",
        "prompt": "The white teapot slowly turns glossy cobalt blue",
        "seconds": 4,
        "resolution": "480p",
        "content": [
            {
                "type": "image_url",
                "image_url": {
                    "url": "https://example.com/start.jpg"
                },
                "role": "first_frame"
            },
            {
                "type": "image_url",
                "image_url": {
                    "url": "https://example.com/end.jpg"
                },
                "role": "last_frame"
            }
        ]
    },
    timeout=120,
)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/videos", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    "model": "seedance-2.5",
    "prompt": "The white teapot slowly turns glossy cobalt blue",
    "seconds": 4,
    "resolution": "480p",
    "content": [
      {
        "type": "image_url",
        "image_url": {
          "url": "https://example.com/start.jpg"
        },
        "role": "first_frame"
      },
      {
        "type": "image_url",
        "image_url": {
          "url": "https://example.com/end.jpg"
        },
        "role": "last_frame"
      }
    ]
  }),
});
console.log(r.status, await r.json());
```

### Reference image

**Request**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "The teapot from the reference image sails on a calm sea",
  "seconds": 4,
  "resolution": "480p",
  "generate_audio": false,
  "content": [
    {
      "type": "image_url",
      "image_url": {
        "url": "https://example.com/teapot.jpg"
      },
      "role": "reference_image"
    }
  ]
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/videos",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedance-2.5",
        "prompt": "The teapot from the reference image sails on a calm sea",
        "seconds": 4,
        "resolution": "480p",
        "generate_audio": False,
        "content": [
            {
                "type": "image_url",
                "image_url": {
                    "url": "https://example.com/teapot.jpg"
                },
                "role": "reference_image"
            }
        ]
    },
    timeout=120,
)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/videos", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    "model": "seedance-2.5",
    "prompt": "The teapot from the reference image sails on a calm sea",
    "seconds": 4,
    "resolution": "480p",
    "generate_audio": false,
    "content": [
      {
        "type": "image_url",
        "image_url": {
          "url": "https://example.com/teapot.jpg"
        },
        "role": "reference_image"
      }
    ]
  }),
});
console.log(r.status, await r.json());
```

**Finished video (GET /v1/videos/{id}) 200**

```json
{
  "id": "vid_9Xdi40tmWQX3At1iVSjWy2QYGE…",
  "object": "video",
  "status": "completed",
  "progress": null,
  "created_at": 1794393935,
  "completed_at": 1794394058,
  "expires_at": null,
  "error": null,
  "remixed_from_video_id": null,
  "seconds": "4",
  "size": "854x480",
  "model": "seedance-2.5",
  "usage": {
    "duration_seconds": 4.0,
    "video_resolution": "480p",
    "total_tokens": 38830
  },
  "seed": 32930,
  "ratio": "16:9",
  "resolution": "480p",
  "generate_audio": false
}
```

### Reference image and voice

**Request**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "The character from the reference image says hello in the reference voice",
  "seconds": 5,
  "resolution": "720p",
  "content": [
    {
      "type": "image_url",
      "image_url": {
        "url": "https://example.com/character.png"
      },
      "role": "reference_image"
    },
    {
      "type": "audio_url",
      "audio_url": {
        "url": "https://example.com/voice.mp3"
      },
      "role": "reference_audio"
    }
  ]
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/videos",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedance-2.5",
        "prompt": "The character from the reference image says hello in the reference voice",
        "seconds": 5,
        "resolution": "720p",
        "content": [
            {
                "type": "image_url",
                "image_url": {
                    "url": "https://example.com/character.png"
                },
                "role": "reference_image"
            },
            {
                "type": "audio_url",
                "audio_url": {
                    "url": "https://example.com/voice.mp3"
                },
                "role": "reference_audio"
            }
        ]
    },
    timeout=120,
)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/videos", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    "model": "seedance-2.5",
    "prompt": "The character from the reference image says hello in the reference voice",
    "seconds": 5,
    "resolution": "720p",
    "content": [
      {
        "type": "image_url",
        "image_url": {
          "url": "https://example.com/character.png"
        },
        "role": "reference_image"
      },
      {
        "type": "audio_url",
        "audio_url": {
          "url": "https://example.com/voice.mp3"
        },
        "role": "reference_audio"
      }
    ]
  }),
});
console.log(r.status, await r.json());
```
