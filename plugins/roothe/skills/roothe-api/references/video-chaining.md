<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Chain videos with the last frame

<a id="video-last-frame"></a>
## Chain videos tutorial

Get the last frame of a video as an image, and use it as the first frame of the next video, so the second starts where the first ended.

- Add `return_last_frame: true`. When the video is `completed`, it has a `last_frame_url` (an image link, valid up to 24 hours).
- Start the next video with that link as a `first_frame` item.
- Set `seconds`: on `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` and `seedance-2.5-flash`, without it the model chooses the length.

**1. First video**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour",
  "seconds": 5,
  "resolution": "480p",
  "return_last_frame": true
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/videos",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedance-2.5",
        "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour",
        "seconds": 5,
        "resolution": "480p",
        "return_last_frame": True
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
    "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour",
    "seconds": 5,
    "resolution": "480p",
    "return_last_frame": true
  }),
});
console.log(r.status, await r.json());
```

**2. Next video**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "The camera keeps moving along the shore at night",
  "seconds": 5,
  "resolution": "480p",
  "content": [
    {
      "type": "image_url",
      "image_url": {
        "url": "LAST_FRAME_URL"
      },
      "role": "first_frame"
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
        "prompt": "The camera keeps moving along the shore at night",
        "seconds": 5,
        "resolution": "480p",
        "content": [
            {
                "type": "image_url",
                "image_url": {
                    "url": "LAST_FRAME_URL"
                },
                "role": "first_frame"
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
    "prompt": "The camera keeps moving along the shore at night",
    "seconds": 5,
    "resolution": "480p",
    "content": [
      {
        "type": "image_url",
        "image_url": {
          "url": "LAST_FRAME_URL"
        },
        "role": "first_frame"
      }
    ]
  }),
});
console.log(r.status, await r.json());
```

### When the model chooses the length

With `seconds: -1`, or a `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` or `seedance-2.5-flash` video without `seconds`, the model chooses the length. In this example (`return_last_frame` without `seconds`) it made a 10-second video.

**Request**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour",
  "resolution": "480p",
  "return_last_frame": true
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/videos",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedance-2.5",
        "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour",
        "resolution": "480p",
        "return_last_frame": True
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
    "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour",
    "resolution": "480p",
    "return_last_frame": true
  }),
});
console.log(r.status, await r.json());
```

**Finished video (GET /v1/videos/{id}) 200**

```json
{
  "id": "vid_CuBwGgLxYTA2SRslBr0dsK_KWy…",
  "object": "video",
  "status": "completed",
  "progress": null,
  "created_at": 1794393933,
  "completed_at": 1794394070,
  "expires_at": null,
  "error": null,
  "remixed_from_video_id": null,
  "seconds": "10",
  "size": "854x480",
  "model": "seedance-2.5",
  "usage": {
    "duration_seconds": 10.0,
    "video_resolution": "480p",
    "total_tokens": 96475
  },
  "last_frame_url": "https://api.roothe.co/v1/files/gAAAAABq9EfXbiDw_EE9lv6U0JyE…",
  "seed": 63988,
  "ratio": "16:9",
  "resolution": "480p",
  "generate_audio": true
}
```
