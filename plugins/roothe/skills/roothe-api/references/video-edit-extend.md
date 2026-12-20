<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Edit and extend videos

<a id="video-edit-extend"></a>
## Edit & extend tutorial

Change an existing video, or continue it, by sending it as a reference video with a prompt.

- `omni_reference_task_type` works on `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` and `seedance-2.5-flash`.
- Add the video as a `video_url` item with `role: "reference_video"`. It must be a public https URL.
- **Edit** (`omni_reference_task_type: "edit"`): changes the video and keeps its length and shape. Leave `seconds` and `ratio` out (or use `-1` and `adaptive`); other values are refused.
- **Extend** (`omni_reference_task_type: "extend"`): makes a continuation that is `seconds` long. The result is only the new part; join it to the original yourself. Leave `ratio` out or set it to `adaptive`.
- Describe the change in the prompt ("make it night time", "continue: the car drives away"). If the prompt doesn't match the task type, the video fails with `invalid_request` and is refunded; use `auto` to let the model decide.
- With a reference video on `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` or `seedance-2.5-flash`, `ratio` defaults to `adaptive` and the length to `-1`. If you set `seconds` or another `ratio` and the model treats the request as an edit (for example "Restyle @Video1…"), the video fails with `invalid_request` ("This task type needs ratio adaptive, and video editing also needs seconds -1.") and is refunded. For an edit, leave `seconds` and `ratio` out; to set the length, use `omni_reference_task_type: "extend"`.
- They use the lower "with an input video" price.
- On `seedance-2.0`, `seedance-2.0-fast` and `seedance-2.0-mini` there is no `omni_reference_task_type`: describe the edit or extension in the prompt instead. See [Seedance 2.0](videos.md#seedance-20).

**Edit**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "Make it a snowy winter scene",
  "omni_reference_task_type": "edit",
  "resolution": "720p",
  "content": [
    {
      "type": "video_url",
      "video_url": {
        "url": "https://example.com/source.mp4"
      },
      "role": "reference_video"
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
        "prompt": "Make it a snowy winter scene",
        "omni_reference_task_type": "edit",
        "resolution": "720p",
        "content": [
            {
                "type": "video_url",
                "video_url": {
                    "url": "https://example.com/source.mp4"
                },
                "role": "reference_video"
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
    "prompt": "Make it a snowy winter scene",
    "omni_reference_task_type": "edit",
    "resolution": "720p",
    "content": [
      {
        "type": "video_url",
        "video_url": {
          "url": "https://example.com/source.mp4"
        },
        "role": "reference_video"
      }
    ]
  }),
});
console.log(r.status, await r.json());
```

**Extend**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "Continue the scene: the car drives into the sunset",
  "omni_reference_task_type": "extend",
  "seconds": 6,
  "resolution": "720p",
  "content": [
    {
      "type": "video_url",
      "video_url": {
        "url": "https://example.com/source.mp4"
      },
      "role": "reference_video"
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
        "prompt": "Continue the scene: the car drives into the sunset",
        "omni_reference_task_type": "extend",
        "seconds": 6,
        "resolution": "720p",
        "content": [
            {
                "type": "video_url",
                "video_url": {
                    "url": "https://example.com/source.mp4"
                },
                "role": "reference_video"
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
    "prompt": "Continue the scene: the car drives into the sunset",
    "omni_reference_task_type": "extend",
    "seconds": 6,
    "resolution": "720p",
    "content": [
      {
        "type": "video_url",
        "video_url": {
          "url": "https://example.com/source.mp4"
        },
        "role": "reference_video"
      }
    ]
  }),
});
console.log(r.status, await r.json());
```
