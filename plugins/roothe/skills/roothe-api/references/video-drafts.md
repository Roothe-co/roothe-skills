<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Video drafts

<a id="video-drafts"></a>
## Draft mode tutorial

Try an idea at 480p first (`seedance-2.5` only). When you like a draft, turn it into a 1080p video with the same content, seed and framing.

- A draft costs about the same as a 480p video. Draft plus final costs a little more than one 1080p video, so drafts save money when you would otherwise make several 1080p videos to get one you like.
- Create a draft with `draft: true`. Drafts are always 480p and are only available on `seedance-2.5`.
- When the draft is `completed`, create the final video with one `draft_task` item that holds the draft's ID (`vid_…`). Send only `model` and `content`: the prompt, inputs and length of the draft are reused. The final video is 1080p.
- You have 14 days to turn a draft into a final video. Save the draft ID: [GET /v1/videos](videos.md#videos-list) only shows the last 7 days.
- Both are charged per million tokens. Set `seconds` on the draft to control the length: the final video keeps it.

**1. Create a draft**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour",
  "seconds": 4,
  "draft": true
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
        "seconds": 4,
        "draft": True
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
    "seconds": 4,
    "draft": true
  }),
});
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "id": "vid_PeF0wiscvdji1HO2KdaJdTTSqW…",
  "object": "video",
  "status": "queued",
  "progress": null,
  "created_at": 1794393935,
  "completed_at": null,
  "expires_at": null,
  "error": null,
  "remixed_from_video_id": null,
  "seconds": "4",
  "size": null,
  "model": "seedance-2.5",
  "usage": null,
  "draft": true
}
```

**2. Create the final video**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.5",
  "content": [
    {
      "type": "draft_task",
      "draft_task": {
        "id": "vid_PeF0wiscvdji1HO2KdaJdTTSqW…"
      }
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
        "content": [
            {
                "type": "draft_task",
                "draft_task": {
                    "id": "vid_PeF0wiscvdji1HO2KdaJdTTSqW…"
                }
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
    "content": [
      {
        "type": "draft_task",
        "draft_task": {
          "id": "vid_PeF0wiscvdji1HO2KdaJdTTSqW…"
        }
      }
    ]
  }),
});
console.log(r.status, await r.json());
```

**Finished final video (GET /v1/videos/{id}) 200**

The final video has the draft's seed and ratio.

```json
{
  "id": "vid_i15MKixIEuOC-F6JKwAbjREfmG…",
  "object": "video",
  "status": "completed",
  "progress": null,
  "created_at": 1794393999,
  "completed_at": 1794394053,
  "expires_at": null,
  "error": null,
  "remixed_from_video_id": null,
  "seconds": "4",
  "size": "1920x1080",
  "model": "seedance-2.5",
  "usage": {
    "duration_seconds": 4.0,
    "video_resolution": "1080p",
    "total_tokens": 196425
  },
  "seed": 1253,
  "ratio": "16:9",
  "resolution": "1080p",
  "generate_audio": true
}
```
