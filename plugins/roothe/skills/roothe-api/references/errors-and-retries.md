<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Errors, retries, request IDs and limits

<a id="errors"></a>
## Errors

Errors use standard HTTP status codes and the same JSON format.

**Error format**

```
{
  "error": {
    "message": "n must be a whole number from 1 to 10.",
    "type": "invalid_request",
    "code": "invalid_request",
    "request_id": "req_01m7539p9ya47vbgde0a57n8d8",
    "param": "n"
  }
}
```

| Field | Description |
|---|---|
| `code` | A fixed code from the table below. Use this in your code. |
| `message` | A readable explanation you can show to users. The wording may change, so don't check it in code. |
| `param` | The parameter that caused the error, when there is one. |
| `request_id` | The request ID. Save it in your logs. |
| `type` | Same as `code`. |

### Error codes

| HTTP | code | Meaning | What to do |
|---|---|---|---|
| 400 | `content_blocked` | The prompt, an input or the result was blocked by safety filters. Not charged. | Change the prompt or input. For a video, try `generate_audio: false` if the message says the audio was blocked. |
| 400 | `invalid_image` | An input image couldn't be downloaded or read, or the model doesn't accept it (too small, unusual aspect ratio, or not an image). The message says which. Video inputs that can't be used get `invalid_request` with `param: "content"` instead. | Use a public https URL or a valid base64 data URL, at least 300 px per side with a normal aspect ratio. Send videos as `video_url`. |
| 400 | `invalid_request` | A parameter is missing, unknown or has a wrong value. `param` names it. | Fix the request; see the endpoint's parameters. |
| 401 | `invalid_api_key` | The key is missing, wrong or revoked, or the account is suspended. | Check the `Authorization` header and the key in the dashboard. |
| 404 | `model_not_found` | The `model` value doesn't exist. | Use an ID from [GET /v1/models](models-and-balance.md#models-list). |
| 403 | `model_not_allowed` | The model exists but isn't enabled for your account. | Use a model from [GET /v1/models](models-and-balance.md#models-list). |
| 404 | `not_found` | Unknown path or ID, or a video of another account. | Check the URL and the ID. |
| 409 | `video_in_progress` | The video is being made and can't be cancelled. | Wait until it is finished. |
| 409 | `video_not_ready` | The video isn't finished yet. | Check the status, then download. |
| 409 | `idempotency_in_progress` | A request with the same `Idempotency-Key` is still running. | Retry with the same key after the `Retry-After` header (5 seconds). |
| 409 | `idempotency_result_unavailable` | The request with this key already finished, but its response is too large to return again. | Don't retry. Use `response_format` `url` next time. |
| 410 | `link_expired` | The file is no longer available. | Make it again. Download results soon after they are ready. |
| 413 | `too_large` | The request body is over 50 MB. | Send large files as URLs. |
| 422 | `insufficient_credit` | Your balance can't cover the request. | Our team adds credit once your payment is confirmed. Your balance and credit history are on the dashboard's **Overview**. |
| 422 | `idempotency_key_reused` | This `Idempotency-Key` was already used for a different request. | Use a new key for each new request. |
| 429 | `rate_limited` | The service is busy. | Wait and retry: 2 s, 4 s, 8 s… |
| 429 | `daily_limit_reached` | Your account reached its daily limit for this model (tokens for video, images for image models). | Wait until the limit resets at 00:00 UTC+8 (16:00 UTC); the message gives the exact time. Today's usage and limits are on the dashboard's **Overview**, under **Models & pricing**. |
| 500 | `internal_error` | Something went wrong on our side. | Retry a few times. For a create, use the same `Idempotency-Key` (without one, check first). If it continues, send us the request ID. |
| 503 | `capacity_reached` | The service's daily capacity is used up. | Try again after 00:00 UTC+8 (16:00 UTC). |
| 503 | `temporarily_unavailable` | A short outage, or the inputs of a video took too long to upload. Nothing was charged. | Retry after a few seconds. |

### Blocked content

Prompts, input images and results pass through safety filters. A blocked request returns `400 content_blocked` and costs nothing. If a video is blocked while it is being made, it ends with `status: "failed"` and an `error`, and the charge is refunded.

**Failed video (GET /v1/videos/{id}) 200**

```json
{
  "id": "vid_nCkiqpOaSFPz63UBP68mv0649L…",
  "object": "video",
  "status": "failed",
  "progress": null,
  "created_at": 1794394105,
  "completed_at": 1794394237,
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

A failed video's `error.code` is usually `content_blocked`, `invalid_request` or `invalid_image`.

Video inputs are checked when you create the video: an input that can't be used is refused at once with `400 invalid_request` (`param: "content"`) or `content_blocked`, before anything is charged.

A `524` or another `52x` page comes from the network in front of the API, not from the API: it is HTML, without `error.code` or `X-Request-Id`. `524` means the response took longer than 100 s; see [Retries, timeouts & limits](#retries).

<a id="retries"></a>
## Retries, timeouts & limits

Which requests to repeat after an error, and how long to wait for a response.

### Timeouts

- Image requests wait until the images are ready: usually 10 to 20 s on Flash, 20 to 50 s on Lite and 40 to 100 s on Pro (longer with many input images). Image sets and layer decomposition can take a few minutes. The network in front of the API waits at most 100 s for a response: after that you get `524` (an HTML page, not a JSON error) while the images are still being made, and they are still charged. So always send an `Idempotency-Key` and, after a `524`, retry with the same key to get the result without paying again (the retry waits for the first request, so it may take a few tries).
- Video requests return as soon as the video is queued: at once with only a prompt, but a request with input images, videos or audio first waits until they are uploaded and checked, which can take over a minute. Set your HTTP timeout to at least 120 s and send an `Idempotency-Key`. The video itself is made in the background.

### What to retry

| Response | What to do |
|---|---|
| Checking, listing or downloading fails with `429`, `500`, `503` or a network error | Retry. Wait 2 s, then 4 s, then 8 s (double the wait each time), up to 5 tries. |
| `429 rate_limited` when creating | Wait and retry the same way. |
| `429 daily_limit_reached` | Your daily limit for this model is used up. Stop sending requests for this model until the reset time in the message (00:00 UTC+8). |
| `500`, `503 temporarily_unavailable`, `524` or a timeout when creating | The image or video may have been made anyway. Retry with the same `Idempotency-Key`; without a key, check first (see below). |
| `503 capacity_reached` | The service's daily capacity, shared by all customers, is used up. Stop creating until 00:00 UTC+8 (16:00 UTC). Checking and downloading still work. |
| `409 video_not_ready` | The video isn't finished. Check its status again, then download. |
| `409 idempotency_in_progress` | The first request with this key is still running. Retry with the same key after the `Retry-After` header (5 seconds). |
| `400`, `401`, `403`, `404`, `413`, `422`, `409 video_in_progress` | Don't retry as is. Fix the request, the key or your balance. |
| `410 link_expired` | The file is gone. Make it again (this is charged again). |

### Avoid paying twice

Send an `Idempotency-Key` header with every create request (`POST /v1/videos`, `/v1/images/generations`, `/v1/images/edits`): any unique text of 1 to 255 printable ASCII characters, for example a UUID. If you send the same request again with the same key within 24 hours, you get the first response back, with the header `Idempotent-Replayed: true`, and you are not charged again. The work also finishes if your connection drops, so a retry with the same key gets the result.

- Use a new key for each new request. The same key with a different body or endpoint gets `422 idempotency_key_reused`.
- Errors are not saved. If the first try failed (for example `422 insufficient_credit` or `503`), a retry with the same key runs the request again.
- If the first try is still running, the retry waits for it and returns the same response.
- Responses over 16 MB (large base64 images) can't be returned again: the retry gets `409 idempotency_result_unavailable`. Use `response_format` `url` if you need to repeat such requests safely.
- A key belongs to your account and works across all of its API keys.
- A replayed response keeps the `X-Request-Id` of the first request.

**Sending the key**

```bash
curl https://api.roothe.co/v1/videos \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-1234-video" \
  -d '{"model": "seedance-2.5", "prompt": "Waves at sunset", "seconds": 4}'

# Run the same command again (same key): you get the same video id and are charged once.
```

```python
import os, uuid, requests

key = str(uuid.uuid4())   # save it with your job, and reuse it if you retry this job yourself
r = requests.post("https://api.roothe.co/v1/videos",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}", "Idempotency-Key": key},
    json={"model": "seedance-2.5", "prompt": "Waves at sunset", "seconds": 4},
    timeout=300)
print(r.json()["id"])
```

```javascript
const key = crypto.randomUUID();  // save it with your job, and reuse it if you retry this job yourself
const r = await fetch("https://api.roothe.co/v1/videos", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json", "Idempotency-Key": key },
  body: JSON.stringify({ model: "seedance-2.5", prompt: "Waves at sunset", seconds: 4 }),
});
console.log((await r.json()).id);
```

Without a key, each create request makes a new image or video, even if you send the same request again. If you don't get an answer (timeout, network error, `500`), check before you retry:

- **Videos:** list your newest videos with [GET /v1/videos](videos.md#videos-list) and look for one created after you sent the request. Save the video `id` as soon as you receive it.
- **Images:** there is no API to look up a past image request. Check the dashboard's **Logs**, which lists every accepted image and video request with its time and cost.

### Rate limits and size

- `429 rate_limited` means the service is busy; it is not a fixed quota per key. Responses have no rate-limit headers; wait and retry as above.
- A request body can be at most 50 MB (`413 too_large`). Send large images as URLs instead of base64.
- Errors from the network in front of the API (`524`, other `52x` codes or a block page) are HTML, without `error.code` or `X-Request-Id`. Check the status code before you read the body as JSON.

<a id="request-ids"></a>
## Request IDs

Every response has a request ID. It is the fastest way for us to find your request.

- It is in the `X-Request-Id` header, for example `req_01m752x64x65ndm30g9mv0h4d2`, and in `error.request_id` for errors.
- Save it in your logs next to your own job ID.
- The dashboard's **Logs** page lists your accepted image and video requests with the same ID. Refused requests, status checks and downloads are not listed.
- A replayed request (same `Idempotency-Key`) returns the request ID of the first request.

**Example**

```
curl -i https://api.roothe.co/v1/models -H "Authorization: Bearer $ROOTHE_API_KEY"

HTTP/1.1 200 OK
content-type: application/json
x-request-id: req_01m752x6381qpyxr87h9rf3d8y
```

<a id="limits"></a>
## Limits

All limits in one place.

| What | Limit |
|---|---|
| Request body | 50 MB |
| Video length | `seedance-2.5` and `seedance-2.5-flash`: up to 30 seconds; `seedance-2.0`, `-2.0-fast` and `-2.0-mini`: 4 to 15 seconds; or `-1` (automatic) |
| Video resolution | 480p, 720p, 1080p; 4K on `seedance-2.0`; `seedance-2.5-flash`, `seedance-2.0-fast` and `seedance-2.0-mini` 480p and 720p only. Drafts (`seedance-2.5` only) are 480p; finals from drafts 1080p |
| Turning a draft into a final | within 14 days |
| Video references (`seedance-2.0` models) | 9 images; 3 videos, 15 seconds in total; 3 audio clips, each 2 to 15 seconds, 15 seconds in total |
| Video references (`seedance-2.5-flash`) | 10 images; 5 videos; 5 audio clips |
| Video references (`seedance-2.5`) | 30 images; 10 videos, 30 seconds in total; 10 audio clips, 30 seconds in total |
| Reference video size | at least 407,696 pixels per frame: 854x480 works, 640x360 is refused |
| Input images for videos | Every model: JPEG, PNG, WEBP, TIFF, GIF or HEIC; 300 to 6000 px per side; width ÷ height 0.4 to 2.5; under 30 MB. |
| Input videos for videos | MP4 or MOV; public https URL; 2 to 30 seconds each; up to 200 MB; 24 to 60 fps |
| Input audio for videos | WAV or MP3; 2 to 30 seconds each; up to 15 MB |
| Video download | about 24 hours after completion |
| Video list | last 7 days; up to 50 per page |
| Videos per request | 1 |
| Images per request (`n`) | 1 to 10 |
| Input images | Pro and Flash 10, Lite 14 |
| Image set | 1 to 8 images; inputs plus outputs at most 15 |
| Layer decomposition | 1 input image; up to 16 layers plus the base image |
| Image and last-frame links | up to 24 hours |
| Daily limit per model | set per account; resets at 00:00 UTC+8 (`429 daily_limit_reached`); a running request counts its largest possible use |
| `Idempotency-Key` | 1 to 255 printable ASCII characters; kept 24 hours |
| Active API keys | 20 per account |
