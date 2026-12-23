<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Videos (Seedance)

<a id="seedance"></a>
## Seedance introduction

Seedance makes videos with sound from text, images, a video or audio. Seven models share the same endpoints and parameters: see [Choose a model](#seedance-models).

### How it works

- **Start:** `POST /v1/videos` returns a [video object](#video-object) with an `id` and `status: "queued"`.
- **Wait:** call [GET /v1/videos/{id}](#videos-retrieve) every 10 to 30 seconds. A 4-second 480p video usually takes 1 to 3 minutes; longer and 1080p videos take longer. Most videos start at once, but they can wait in a queue when the service is busy.
- **Download:** when `status` is `completed`, download it from [/content](#videos-content) within about 24 hours. If `status` is `failed`, `expired` or `cancelled`, the charge is refunded.

**Complete example**

```bash
# 1. Start the video (note the "id" in the response)
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"seedance-2.5","prompt":"A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour","seconds":4,"resolution":"480p"}'

# 2. Check until "status" is "completed" (repeat every 15 seconds)
curl https://api.roothe.co/v1/videos/VIDEO_ID -H "Authorization: Bearer $ROOTHE_API_KEY"

# 3. Download
curl https://api.roothe.co/v1/videos/VIDEO_ID/content -H "Authorization: Bearer $ROOTHE_API_KEY" -o video.mp4
```

```python
import os, time, requests

B = "https://api.roothe.co/v1"
H = {"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"}

# 1. Start the video
r = requests.post(f"{B}/videos", headers=H, timeout=120, json={
    "model": "seedance-2.5", "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour", "seconds": 4, "resolution": "480p"})
if r.status_code != 200:
    raise SystemExit(f"{r.status_code}: {r.text[:300]}")   # a JSON error, or an HTML page from the network (524)
video = r.json()
print("Started", video["id"])   # save this ID

# 2. Check every 15 seconds until it is finished
while video["status"] in ("queued", "in_progress"):
    time.sleep(15)
    c = requests.get(f"{B}/videos/{video['id']}", headers=H, timeout=30)
    if c.status_code in (429, 500, 503):
        continue                      # temporary problem: check again next time
    c.raise_for_status()
    video = c.json()

# 3. Download, or show why it failed
if video["status"] == "completed":
    with requests.get(f"{B}/videos/{video['id']}/content", headers=H, stream=True, timeout=300) as d:
        d.raise_for_status()
        with open("video.mp4", "wb") as f:
            for chunk in d.iter_content(1 << 20):
                f.write(chunk)
    print("Saved video.mp4")
else:
    print(video["status"], video.get("error"))
```

```javascript
import fs from "node:fs";
import { Readable } from "node:stream";
import { pipeline } from "node:stream/promises";

const B = "https://api.roothe.co/v1";
const H = { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" };
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

// 1. Start the video
const r = await fetch(`${B}/videos`, {
  method: "POST", headers: H,
  body: JSON.stringify({ model: "seedance-2.5", prompt: "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour", seconds: 4, resolution: "480p" }),
});
if (!r.ok) throw new Error(`${r.status}: ${(await r.text()).slice(0, 300)}`);   // a JSON error, or an HTML page from the network (524)
let video = await r.json();
console.log("Started", video.id);   // save this ID

// 2. Check every 15 seconds until it is finished
while (["queued", "in_progress"].includes(video.status)) {
  await sleep(15000);
  const c = await fetch(`${B}/videos/${video.id}`, { headers: H });
  if ([429, 500, 503].includes(c.status)) continue;   // temporary problem: check again next time
  if (!c.ok) throw new Error(`check failed: ${c.status}`);
  video = await c.json();
}

// 3. Download, or show why it failed
if (video.status === "completed") {
  const d = await fetch(`${B}/videos/${video.id}/content`, { headers: H });
  if (!d.ok) throw new Error(`download failed: ${d.status}`);
  await pipeline(Readable.fromWeb(d.body), fs.createWriteStream("video.mp4"));
  console.log("Saved video.mp4");
} else console.log(video.status, video.error);
```

<a id="seedance-models"></a>
### Choose a model

| Feature | seedance-2.6 | seedance-2.6-flash | seedance-2.5 | seedance-2.5-flash | seedance-2.0 | seedance-2.0-fast | seedance-2.0-mini |
|---|---|---|---|---|---|---|---|
| Best for | Newest model: up to 4K and 30 seconds, the most references | Seedance 2.6 at a lower price, 480p to 1080p | Draft mode, 480p | Up to 30 seconds at a lower price than `seedance-2.5` | Up to 4K | Lower price than `seedance-2.0` | Lowest price |
| `resolution` | `720p` (default), `1080p` or `4k` | `480p`, `720p` (default) or `1080p` | `480p`, `720p` (default) or `1080p` | `480p` or `720p` (default) | `480p`, `720p` (default), `1080p` or `4k` | `480p` or `720p` (default) | `480p` or `720p` (default) |
| `seconds` | 4 to 30, or `-1`. Without `seconds`, the model chooses the length (8 seconds in our tests) | 4 to 30, or `-1`. Without `seconds`, the model chooses the length (10 seconds in our tests) | 4 to 30, or `-1`. Without `seconds`, the model chooses the length (10 seconds in our tests) | 4 to 30, or `-1`. Without `seconds`, the model chooses the length | 4 to 15 (default 5), or `-1` | 4 to 15 (default 5), or `-1` | 4 to 15 (default 5), or `-1` |
| Reference images | up to 30 | up to 10 | up to 30 | up to 10 | up to 9 | up to 9 | up to 9 |
| Reference videos | up to 10, each 2 to 30 seconds, 30 seconds in total | up to 5, each 2 to 30 seconds, 30 seconds in total | up to 10, 30 seconds in total | up to 5, 30 seconds in total | up to 3, each 2 to 15 seconds, 15 seconds in total | up to 3, each 2 to 15 seconds, 15 seconds in total | up to 3, each 2 to 15 seconds, 15 seconds in total |
| Reference audio | up to 10, each 2 to 30 seconds, 30 seconds in total | up to 5, each 2 to 30 seconds, 30 seconds in total | up to 10, 30 seconds in total | up to 5 | up to 3, each 2 to 15 seconds, 15 seconds in total, only together with an image or a video | up to 3, each 2 to 15 seconds, 15 seconds in total, only together with an image or a video | up to 3, each 2 to 15 seconds, 15 seconds in total, only together with an image or a video |
| `ratio` with a reference video | `adaptive` for edit and extend | `adaptive` for edit and extend | `adaptive` for edit and extend | `adaptive` for edit and extend | any value | any value | any value |
| `draft` | not available | not available | available | not available | not available | not available | not available |
| `omni_reference_task_type`, `output_format: "mov"` | available | available | available | available | not available | not available | not available |

Same on every model:

| Setting | Options |
|---|---|
| `ratio` | `16:9` (default), `4:3`, `1:1`, `3:4`, `9:16`, `21:9` or `adaptive`; `adaptive` is the default with a reference video on `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` and `seedance-2.5-flash` |
| `generate_audio` | `true` (default) adds sound and speech |
| Input images | Every model: JPEG, PNG, WEBP, TIFF, GIF or HEIC; 300 to 6000 px per side; width ÷ height 0.4 to 2.5; under 30 MB. |

<a id="seedance-26"></a>
### Seedance 2.6 and 2.6 Flash

- Same parameters and rules as `seedance-2.5` (edit, extend, `omni_reference_task_type`, `output_format: "mov"`, audio-only references), except: no draft mode, `seconds` from 4 to 30 (or `-1`), and `480p` on `seedance-2.6-flash` only.
- An edited video (`omni_reference_task_type: "edit"`) must be 4 to 30 seconds long.
- **1080p** videos use 10-bit color and H.265 (HEVC), on both models; 480p and 720p videos use H.264. Some browsers and players can't play HEVC; VLC, mpv and QuickTime Player can.
- **4K** (`seedance-2.6` only): only a few 4K videos can be made at the same time. When that limit is reached you get `429 rate_limited` and nothing is charged: retry a little later.

<a id="seedance-20"></a>
### Seedance 2.0, fast and mini

- **Edit or extend** a reference video by saying so in the prompt, for example "Extend @Video1 forward". The model decides from the prompt: an edit is not always applied, and an extension may first replay the input video. For an explicit edit mode, use `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` or `seedance-2.5-flash`.
- **First and last frame** images can't be combined with reference images, videos or audio in one request.
- **Length:** without `seconds`, the video is 5 seconds.
- **Not available:** `frames` and `camera_fixed`, on every model (set the length with `seconds`).

> **Warning:** 4K videos use 10-bit color and H.265 (HEVC). Some browsers and players can't play them; VLC, mpv and QuickTime Player can.

> **Warning:** Safety filters sometimes block the generated audio even for harmless prompts (more often on `seedance-2.0-fast`). The video then ends `failed` with `content_blocked` and nothing is charged. Try again, or set `generate_audio: false`.

**4K video**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"seedance-2.0","prompt":"A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour","seconds":5,"resolution":"4k","ratio":"16:9"}'
```

```python
import os, requests

r = requests.post("https://api.roothe.co/v1/videos", timeout=120,
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={"model": "seedance-2.0", "prompt": "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour",
          "seconds": 5, "resolution": "4k", "ratio": "16:9"})
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/videos", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({ model: "seedance-2.0", prompt: "A ceramic teapot shaped like a lighthouse on a rocky shore, waves crash, slow dolly in, golden hour", seconds: 5, resolution: "4k", ratio: "16:9" }),
});
console.log(r.status, await r.json());
```

**Reference image and video**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"seedance-2.0","prompt":"The cat from @Image1 walks through the scene of @Video1","seconds":6,"content":[{"type":"image_url","image_url":{"url":"https://example.com/cat.png"},"role":"reference_image"},{"type":"video_url","video_url":{"url":"https://example.com/street.mp4"},"role":"reference_video"}]}'
```

```python
import os, requests

r = requests.post("https://api.roothe.co/v1/videos", timeout=120,
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={"model": "seedance-2.0", "prompt": "The cat from @Image1 walks through the scene of @Video1", "seconds": 6,
          "content": [
              {"type": "image_url", "image_url": {"url": "https://example.com/cat.png"}, "role": "reference_image"},
              {"type": "video_url", "video_url": {"url": "https://example.com/street.mp4"}, "role": "reference_video"}]})
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/videos", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({ model: "seedance-2.0", prompt: "The cat from @Image1 walks through the scene of @Video1", seconds: 6,
    content: [
      { type: "image_url", image_url: { url: "https://example.com/cat.png" }, role: "reference_image" },
      { type: "video_url", video_url: { url: "https://example.com/street.mp4" }, role: "reference_video" }] }),
});
console.log(r.status, await r.json());
```

### Tutorials

| You want to | Tutorial |
|---|---|
| Start or end the video on an image, or add reference images and a voice | [Frames & references tutorial](video-inputs.md#video-inputs) |
| Try an idea at 480p, then turn the one you like into 1080p | [Draft mode tutorial](video-drafts.md#video-drafts) |
| Change an existing video, or continue it | [Edit & extend tutorial](video-edit-extend.md#video-edit-extend) |
| Make the next video start where the last one ended | [Chain videos tutorial](video-chaining.md#video-last-frame) |

Prices: [Pricing & charges](pricing.md#billing).

<a id="videos-create"></a>
## Create video

`POST /v1/videos`

Starts making a video and returns once it is queued: at once with only a prompt, or after your input images, videos and audio are uploaded and checked (this can take over a minute). The video is made in the background: check its status until it is finished, then download it.

New to videos? Start with the complete example in the [Seedance introduction](#seedance).

**Body parameters**

- `model` (string, required): `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5`, `seedance-2.5-flash`, `seedance-2.0`, `seedance-2.0-fast` or `seedance-2.0-mini`, if enabled for your account (others get `403 model_not_allowed`). Differences: [Choose a model](#seedance-models).
- `prompt` (string): What should happen in the video. Required, except for a final video from a draft, or when `content` has an image, video or audio.
- `seconds` (integer): Length in whole seconds (a string like `"5"` also works); `-1` lets the model choose. The range and the default depend on the model: see [Choose a model](#seedance). You pay for the length made, so set `seconds` to control the cost. With a reference video on `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` or `seedance-2.5-flash`, the default is `-1`; an edit needs `-1`. `duration` is accepted as another name for `seconds` (send one, or the same value in both).
- `resolution` (string, default `720p`): `480p`, `720p`, `1080p` or `4k`; which ones a model offers: see [Choose a model](#seedance). Drafts are 480p; a final video from a draft is 1080p.
- `ratio` (string): `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `21:9` or `adaptive` (follows the input image or video). Default: `16:9`; `adaptive` with a first-frame image, and with a reference video on `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` and `seedance-2.5-flash`. Edit and extend need `adaptive`.
- `size` (string): Not accepted for videos: use `resolution` and `ratio`.
- `generate_audio` (boolean, default `true`): Adds sound and speech. Must be `true` or `false` (not a string). Doesn't change the price.
- `seed` (integer): -1 (random) to 2147483647. The same seed and request give similar results.
- `content` (array): Input images, a video or audio. See [Frames & references tutorial](video-inputs.md#video-inputs).
- `input_reference` (string): One start image: a URL or a base64 data URL. Don't also send a `first_frame` item in `content`.
- `draft` (boolean): `seedance-2.5` only: `true` makes a 480p draft you can later turn into a 1080p video. See [Draft mode tutorial](video-drafts.md#video-drafts).
- `return_last_frame` (boolean): `true` also returns the last frame as an image. See [Chain videos tutorial](video-chaining.md#video-last-frame).
- `omni_reference_task_type` (string, default `auto`): `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` and `seedance-2.5-flash` only, with a reference video: `edit` changes it, `extend` continues it, `reference` uses it only as a reference, `auto` lets the model decide from the prompt. Other models accept only `auto`. See [Edit & extend tutorial](video-edit-extend.md#video-edit-extend).
- `output_format` (string, default `mp4`): `mp4` or `mov` on `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` and `seedance-2.5-flash`; `mp4` only on the `seedance-2.0` models.
- `execution_expires_after` (integer): Seconds the video may wait to start, 3600 to 259200. If it can't start in time it ends as `expired` and is refunded.
- `priority` (integer): Queue priority, 0 to 9.
- `safety_identifier` (string): Your own ID for the end user (1 to 64 characters), to help with abuse reports.

> **Note:** Send video requests as JSON (not `multipart/form-data`) with every parameter at the top level, use `resolution` and `ratio` (not `size`), and send only the parameters listed above (`watermark` is accepted and ignored; `service_tier` may only be `"default"`). Every video places a [hold](pricing.md#per-token) and is charged per million tokens of the finished video.

> **Warning:** Not available: `n` (one video per request), `frames` (use `seconds`), `callback_url` (check the status instead), `tools`, `camera_fixed`. Put text in `prompt`, not in `content`.

**Response 200**

In this first response, `size` and `usage` are `null`, and `seconds` is `null` when the model chooses the length. Check the status to get the full object.

```json
{
  "id": "vid_6LFoFSVlUPj5Y0kwn0xcmCdgW_…",
  "object": "video",
  "status": "queued",
  "progress": null,
  "created_at": 1794393932,
  "completed_at": null,
  "expires_at": null,
  "error": null,
  "remixed_from_video_id": null,
  "seconds": "4",
  "size": null,
  "model": "seedance-2.5",
  "usage": null
}
```

<a id="videos-retrieve"></a>
## Check a video

`GET /v1/videos/{id}`

Returns the [video object](#video-object) with its current status. Call it every 10 to 30 seconds until the status is `completed`, `failed`, `cancelled` or `expired`. Retry this call if it fails with `429`, `500` or `503`.

**Request**

```bash
curl "https://api.roothe.co/v1/videos/VIDEO_ID" \
  -H "Authorization: Bearer $ROOTHE_API_KEY"
```

```python
import os, requests

r = requests.get("https://api.roothe.co/v1/videos/VIDEO_ID",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"}, timeout=30)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/videos/VIDEO_ID", { headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}` } });
console.log(r.status, await r.json());
```

**Response 200**

Completed:

```json
{
  "id": "vid_6LFoFSVlUPj5Y0kwn0xcmCdgW_…",
  "object": "video",
  "status": "completed",
  "progress": null,
  "created_at": 1794393932,
  "completed_at": 1794394053,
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
  "seed": 9697,
  "ratio": "16:9",
  "resolution": "480p",
  "generate_audio": true
}
```

Failed:

```json
{
  "id": "vid_6LFoFSVlUPj5Y0kwn0xcmCdgW_…",
  "object": "video",
  "status": "failed",
  "progress": null,
  "created_at": 1794393932,
  "completed_at": 1794394057,
  "expires_at": null,
  "error": {
    "code": "content_blocked",
    "message": "The generated audio was blocked by our safety filters. Try again, or set generate_audio to false."
  },
  "remixed_from_video_id": null,
  "seconds": null,
  "size": null,
  "model": "seedance-2.5",
  "usage": null,
  "generate_audio": true
}
```

Cancelled:

```json
{
  "id": "vid_6LFoFSVlUPj5Y0kwn0xcmCdgW_…",
  "object": "video",
  "status": "cancelled",
  "progress": null,
  "created_at": 1794393932,
  "completed_at": 1794393961,
  "expires_at": null,
  "error": null,
  "remixed_from_video_id": null,
  "seconds": null,
  "size": null,
  "model": "seedance-2.5",
  "usage": null
}
```

Expired:

```json
{
  "id": "vid_6LFoFSVlUPj5Y0kwn0xcmCdgW_…",
  "object": "video",
  "status": "expired",
  "progress": null,
  "created_at": 1794393932,
  "completed_at": null,
  "expires_at": null,
  "error": null,
  "remixed_from_video_id": null,
  "seconds": null,
  "size": null,
  "model": "seedance-2.5",
  "usage": null
}
```

In progress:

```json
{
  "id": "vid_6LFoFSVlUPj5Y0kwn0xcmCdgW_…",
  "object": "video",
  "status": "in_progress",
  "progress": null,
  "created_at": 1794393932,
  "completed_at": null,
  "expires_at": null,
  "error": null,
  "remixed_from_video_id": null,
  "seconds": null,
  "size": null,
  "model": "seedance-2.5",
  "usage": null,
  "generate_audio": true
}
```

An unknown ID, a video of another account, a deleted video or one older than 7 days returns `404 not_found`.

<a id="videos-content"></a>
## Download video

`GET /v1/videos/{id}/content`

Downloads the finished video file.

**Request**

```bash
curl https://api.roothe.co/v1/videos/VIDEO_ID/content \
  -H "Authorization: Bearer $ROOTHE_API_KEY" -o video.mp4
```

```python
import os, requests

with requests.get("https://api.roothe.co/v1/videos/VIDEO_ID/content",
                  headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"}, stream=True, timeout=300) as r:
    r.raise_for_status()
    with open("video.mp4", "wb") as f:
        for chunk in r.iter_content(1 << 20):
            f.write(chunk)
```

```javascript
import fs from "node:fs";
import { Readable } from "node:stream";
import { pipeline } from "node:stream/promises";

const r = await fetch("https://api.roothe.co/v1/videos/VIDEO_ID/content", {
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}` },
});
if (!r.ok) throw new Error(JSON.stringify(await r.json()));
await pipeline(Readable.fromWeb(r.body), fs.createWriteStream("video.mp4"));
```

**Response headers**

```
HTTP/1.1 200 OK
content-type: video/mp4
content-length: 3564186
content-disposition: attachment; filename="video-f6d5e00f.mp4"
```

- Not completed (still running, or `failed`, `cancelled` or `expired`): `409 video_not_ready`. Check the status first.
- Download within about 24 hours after the video is completed. After that the file is deleted and you get `410 link_expired`.
- Videos made with `output_format: "mov"` are `video/quicktime`.
- A deleted video returns `404 not_found`.

<a id="videos-list"></a>
## List videos

`GET /v1/videos`

Your account's videos from the last 7 days, newest first.

**Query parameters**

- `page` (integer, default `1`): Page number, starting at 1. `page_num` is accepted as another name.
- `page_size` (integer, default `20`): Videos per page, 1 to 50 (larger values return 50).
- `status` (string): Only videos with this status: `queued`, `in_progress`, `completed`, `failed`, `cancelled` or `expired` (`running` and `succeeded` are accepted for `in_progress` and `completed`). `filter.status` is accepted as another name. Other values are refused.
- `filter.task_ids` (string): Only these video IDs (`vid_…`). Repeat the parameter for several IDs (up to 50).
- `filter.model` (string): Only videos of this model, for example `seedance-2.0`.
- `filter.service_tier` (string): `default` (every video) or `flex` (always an empty list).

**Request**

```bash
curl "https://api.roothe.co/v1/videos?status=completed&page_size=2" \
  -H "Authorization: Bearer $ROOTHE_API_KEY"
```

```python
import os, requests

r = requests.get("https://api.roothe.co/v1/videos?status=completed&page_size=2",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"}, timeout=30)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/videos?status=completed&page_size=2", { headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}` } });
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "object": "list",
  "data": [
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
    },
    {
      "id": "vid_PeF0wiscvdji1HO2KdaJdTTSqW…",
      "object": "video",
      "status": "completed",
      "progress": null,
      "created_at": 1794393935,
      "completed_at": 1794393989,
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
      "draft": true,
      "seed": 1253,
      "ratio": "16:9",
      "resolution": "480p",
      "generate_audio": true
    }
  ],
  "page": 1,
  "page_size": 2,
  "has_more": true,
  "total": 6
}
```

Use `has_more` to know if there is another page. `total` is exact when you filter by `status` or `filter.task_ids`; otherwise (no filter, or only `filter.model`) it can include videos deleted since. Page numbers that aren't whole numbers and unknown `filter.*` parameters are refused with `400`.

<a id="videos-delete"></a>
## Cancel or delete a video

`DELETE /v1/videos/{id}`

Cancels a video that hasn't started, or deletes a finished one.

| Status of the video | Result |
|---|---|
| `queued` | Cancelled and refunded. Returns the video object with `status: "cancelled"`. |
| `in_progress` | `409 video_in_progress`: it can't be stopped. Wait until it is finished. |
| `completed`, `failed`, `cancelled`, `expired` | Deleted. Returns `{"id", "object": "video.deleted", "deleted": true}`. |

Videos usually start within a few seconds, so in practice a video can rarely be cancelled once it is created.

**Request**

```bash
curl -X DELETE "https://api.roothe.co/v1/videos/VIDEO_ID" \
  -H "Authorization: Bearer $ROOTHE_API_KEY"
```

```python
import os, requests

r = requests.delete("https://api.roothe.co/v1/videos/VIDEO_ID",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"}, timeout=30)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/videos/VIDEO_ID", { method: "DELETE", headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}` } });
console.log(r.status, await r.json());
```

**Response (finished video) 200**

```json
{
  "id": "vid_HWWbj1V28fycgfKZagZkzkaMFG…",
  "object": "video.deleted",
  "deleted": true
}
```

<a id="video-object"></a>
## The video object

Returned when you create, check or list videos.

- `id` (string): The video ID (`vid_…`). Works only with keys of your account.
- `object` (string): Always `video`.
- `status` (string): `queued` (waiting), `in_progress` (being made), `completed`, `failed`, `cancelled` or `expired` (couldn't start in time). The last four are final.
- `error` (object): When `failed`: `{"code", "message"}`. See [Errors](errors-and-retries.md#errors).
- `created_at` (integer): When the video was started (Unix time in seconds).
- `completed_at` (integer): When it was completed, failed or cancelled (Unix time in seconds). `null` while it is running and for `expired`.
- `seconds` (string): Length, for example `"5"`. Can be `null` until the video is made.
- `size` (string): Width x height of the video, for example `"854x480"` (`seedance-2.5`, 480p 16:9) or `"864x496"` (2.0 models, 480p 16:9). Can be `null` until the video is made.
- `model` (string): The model used: `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5`, `seedance-2.5-flash`, `seedance-2.0`, `seedance-2.0-fast` or `seedance-2.0-mini`.
- `usage` (object): When completed: `duration_seconds`, `video_resolution` and `total_tokens`. `null` until then.
- `seed, ratio, resolution, generate_audio` (various): The settings actually used. Filled in while the video is made.
- `draft` (boolean): `true` for drafts.
- `last_frame_url` (string): With `return_last_frame`, when completed.
- `progress, expires_at, remixed_from_video_id` (null): Always `null`.

**Example (completed) 200**

```json
{
  "id": "vid_6LFoFSVlUPj5Y0kwn0xcmCdgW_…",
  "object": "video",
  "status": "completed",
  "progress": null,
  "created_at": 1794393932,
  "completed_at": 1794394053,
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
  "seed": 9697,
  "ratio": "16:9",
  "resolution": "480p",
  "generate_audio": true
}
```
