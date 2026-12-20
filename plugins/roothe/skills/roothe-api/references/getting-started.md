<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Getting started

<a id="overview"></a>
## Overview

Create images with the Seedream models and videos with the Seedance models, using one API key. Requests and responses are JSON over HTTPS (image edits also accept file uploads), so any language with an HTTP client works.

**Base URL**

```
https://api.roothe.co/v1
```

| Model | Use it for |
|---|---|
| `seedance-2.6` | The newest Seedance: videos up to 30 seconds at 720p, 1080p or 4K, with sound, many references (up to 30 images), explicit edit and extend. |
| `seedance-2.6-flash` | Lower-cost Seedance 2.6 videos up to 30 seconds, 720p and 1080p. |
| `seedance-2.5` | Videos from text or images, 480p to 1080p, with sound. Draft mode and explicit edit and extend. |
| `seedance-2.5-flash` | Lower-cost videos up to 30 seconds, 480p and 720p. |
| `seedance-2.0` | Videos from 480p up to 4K. |
| `seedance-2.0-fast` | Faster, lower-cost videos, 480p and 720p. |
| `seedance-2.0-mini` | The lowest-cost videos, 480p and 720p. |
| `seedream-5.0-flash` | Fast, low-cost images. Good for drafts and high volume. |
| `seedream-5.5` | The newest Seedream: sizes up to 3840×2160, transparent images from a prompt alone, and detailed layer decomposition that can also read the text in each layer. |
| `seedream-5.0-pro` | The best image quality, and combining several input images into one. |
| `seedream-5.0-lite` | The largest images (up to 4K) and series of related images. |

Your account can use only the models enabled for it; [GET /v1/models](models-and-balance.md#models-list) lists them.

| Endpoint | What it does |
|---|---|
| `POST /v1/videos` | Start making a video. [Details](videos.md#videos-create) |
| `GET /v1/videos/{id}` | Check if a video is ready. [Details](videos.md#videos-retrieve) |
| `GET /v1/videos/{id}/content` | Download a finished video. [Details](videos.md#videos-content) |
| `GET /v1/videos` | List your videos from the last 7 days. [Details](videos.md#videos-list) |
| `DELETE /v1/videos/{id}` | Cancel or delete a video. [Details](videos.md#videos-delete) |
| `POST /v1/images/generations` | Create images. [Details](images.md#images-create) |
| `POST /v1/images/edits` | Change an image you send. [Details](images.md#images-edit) |
| `GET /v1/files/{token}` | Download a generated image. [Details](images.md#files) |
| `GET /v1/models` | List the models enabled for your account, with your prices, limits and rules. [Details](models-and-balance.md#models-list) |
| `GET /v1/models/{id}` | One model with your prices, limit and rules. [Details](models-and-balance.md#model-retrieve) |
| `GET /v1/balance` | Your balance and running holds. [Details](models-and-balance.md#balance) |

New here? Start with the [Quickstart](#quickstart).

<a id="quickstart"></a>
## Quickstart

Make your first image and your first video in a few minutes.

### 1. Get an API key

Sign in to the dashboard, open **API Keys** and click **New key**. Copy the key: it is shown only once.

Your account can use only the models enabled for it: [GET /v1/models](models-and-balance.md#models-list) lists them. The examples below use `seedance-2.5` and `seedream-5.0-flash`; if one isn't in your list, use a model that is.

### 2. Save the key in your terminal

The samples on this page read the key from the environment variable `ROOTHE_API_KEY`, so it never appears in your code. Run this once per terminal window.

**macOS / Linux**

```
export ROOTHE_API_KEY="YOUR_API_KEY"
```

**Windows PowerShell**

```
$env:ROOTHE_API_KEY="YOUR_API_KEY"
```

For Python, install the `requests` library first: `pip install requests`. The JavaScript samples need Node.js 18 or newer and no library: save them in a file ending in `.mjs` and run `node file.mjs`. On Windows, use the Python or JavaScript samples: the cURL samples are written for macOS and Linux terminals.

### 3. Make a video and save it

This example starts a 4-second 480p video, checks every 15 seconds until it is finished (usually 1 to 3 minutes), then saves it as `video.mp4`.

**Example**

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

It is charged by the tokens of the finished video: about 38,800 tokens for 4 seconds at 480p (see [Pricing & charges](pricing.md#billing)). How each step works: [Seedance introduction](videos.md#seedance).

### 4. Next: an image

Images need only one request: the response arrives when the image is ready, in about 10 seconds. This example saves it as `bicycle.jpeg`.

**Example**

```bash
# 1. Create the image (the response contains a download link)
curl https://api.roothe.co/v1/images/generations \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"seedream-5.0-flash","prompt":"a red bicycle in a sunny park, product photo","size":"1K"}'

# 2. Download it: copy the "url" value from the response
curl -o bicycle.jpeg "PASTE_THE_URL_HERE"
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/generations",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={"model": "seedream-5.0-flash", "prompt": "a red bicycle in a sunny park, product photo", "size": "1K"},
    timeout=300,  # images usually take 10-100 s; see Retries, timeouts & limits
)
if r.status_code != 200:
    raise SystemExit(f"Error {r.status_code}: {r.text}")

image_url = r.json()["data"][0]["url"]  # a private link, valid up to 24 hours
with open("bicycle.jpeg", "wb") as f:
    f.write(requests.get(image_url, timeout=60).content)  # no API key needed for the link
print("Saved bicycle.jpeg")
```

```javascript
import fs from "node:fs";

const r = await fetch("https://api.roothe.co/v1/images/generations", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({ model: "seedream-5.0-flash", prompt: "a red bicycle in a sunny park, product photo", size: "1K" }),
});
if (!r.ok) throw new Error(`${r.status}: ${(await r.text()).slice(0, 300)}`);   // a JSON error, or an HTML page from the network (524)
const data = await r.json();

const image = await fetch(data.data[0].url);   // a private link, valid up to 24 hours
fs.writeFileSync("bicycle.jpeg", Buffer.from(await image.arrayBuffer()));
console.log("Saved bicycle.jpeg");
```

### If something goes wrong

- `401`: the key is wrong or missing. Check that `ROOTHE_API_KEY` is set in this terminal.
- `422`: not enough credit. Our team adds credit once your payment is confirmed; your balance is on the dashboard's **Overview**.
- `400`: a parameter is not accepted; the error message says which one.
- `403 model_not_allowed`: the model isn't enabled for your account. Use one from [GET /v1/models](models-and-balance.md#models-list).
- `429`: your daily limit for the model is used up, or the service is busy. The message says which.
- `524`: the response took longer than 100 s. Retry with the same `Idempotency-Key`; see [Retries, timeouts & limits](errors-and-retries.md#retries).
- All codes and what to do: [Errors](errors-and-retries.md#errors).

<a id="authentication"></a>
## Authentication

Every request needs your API key in the `Authorization` header. The only exception is downloading a generated image from its link.

**Header**

```
Authorization: Bearer YOUR_API_KEY
```

- Create and revoke keys in the dashboard under **API Keys**. A key is shown only once, so store it safely, for example in an environment variable.
- Call the API from your own server. Don't put the key in a website or a mobile app, where anyone could copy it. A mobile app should send its request (and any photo) to your server, and your server calls this API.
- A missing, wrong or revoked key gets `401 invalid_api_key`. If your account is suspended, every request with its keys gets `401`, including checking, listing and downloading videos. Image links already issued keep working until they expire.

**Response 401**

```json
{
  "error": {
    "message": "Invalid or revoked API key.",
    "type": "invalid_api_key",
    "code": "invalid_api_key",
    "request_id": "req_01m7539p6v3k4j3c1k285jst2v"
  }
}
```

<a id="concepts"></a>
## Key terms

Words used on this page.

| Term | Meaning |
|---|---|
| Credit | Your prepaid balance. 1 credit = 1 US dollar. |
| MP (megapixels) | Million pixels: width × height ÷ 1,000,000. 1024×1024 is 1.05 MP, 2048×2048 is 4.19 MP. |
| Image link | The `url` of a generated image. Anyone with the link can download the image for up to 24 hours, without a key, so keep it private. |
| Video tokens | What a video is charged by: tokens are counted from the size, frame rate and length of the finished video, and you pay tokens × the per-million rate of that resolution. See [How video tokens are counted](pricing.md#per-token). |
| Hold | Credit set aside while a request runs, because its final cost isn't known yet. When the result is ready you pay the real cost and the rest of the hold comes back. |
| Daily limit | A per-model cap on what your account can use each day (tokens for video, images for image models). It resets at 00:00 UTC+8. While a request runs it counts its largest possible use (the size of its [hold](pricing.md#billing), for example 17 images for a layer decomposition on Pro and Flash, `max_images` on 5.5); when it finishes, only the real use counts. |
