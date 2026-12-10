---
name: roothe-api
description: Integrate the Roothe image and video generation API (Seedream images, Seedance videos) into an application. Covers Python and Node clients, image generation and edits, video creation with status polling and download, request rules per model, errors, retries, Idempotency-Key, per-account prices, daily limits and balance. Use when code calls api.roothe.co, or the user mentions Roothe, ROOTHE_API_KEY, or generating images or videos with Seedream or Seedance through Roothe.
---

# Roothe API

REST API for image generation (Seedream models) and video generation (Seedance models). JSON over HTTPS, one API key per request.

## Setup

- Base URL: read `ROOTHE_API_BASE`, default `https://api.roothe.co/v1`.
- API key: read `ROOTHE_API_KEY` from the environment. Never hardcode it, print it, commit it, or put it in browser or mobile code: call the API from the user's server.
- Header on every request: `Authorization: Bearer <key>`. Image download links (`/v1/files/...`) need no key.

## Always do first

1. **`GET /v1/models`**: the models enabled for this account, with the account's own prices (`pricing`, USD decimal strings, discount included), daily limit (`daily_limit`) and request rules (`rules`: sizes, resolutions, lengths, reference counts). Use only these models; never hardcode model lists or prices, they differ per account and change. A model that isn't listed is refused with `403 model_not_allowed`.
2. **`GET /v1/balance`** before a batch or a costly job: `available_usd`, `held_usd`, `level`. When credit runs out, requests get `422 insufficient_credit`; credit is added by the Roothe team after payment, there is no top-up API.

Details: [references/models-and-balance.md](references/models-and-balance.md).

## Core rules

- **Strict requests.** Send only documented parameters; an unknown field gets `400` naming it. Videos are JSON only with every parameter at the top level (no multipart, no `size`; use `resolution` and `ratio`).
- **Idempotency-Key on every create** (`POST /v1/images/generations`, `/v1/images/edits`, `/v1/videos`): one new UUID per logical job, stored with the job and reused on every retry of that job. Within 24 hours, a retry with the same key returns the first result and is not charged again. Responses over 16 MB (large `b64_json` images) can't be returned again (`409 idempotency_result_unavailable`: don't retry), so use `response_format: "url"` when you may need to retry.
- **Timeouts.** Images return when ready (Flash ~10–20 s, 5.5 ~12–30 s, Lite ~20–50 s, Pro ~40–100 s; sets and layers longer, a large 5.5 layer decomposition ~1–2 min). The network in front of the API answers `524` (an HTML page) after 100 s while the work continues: retry with the same Idempotency-Key. Video creates return when queued, but with input media they first wait for uploads (can exceed a minute): use a client timeout of at least 120 s.
- **Check the status code before parsing JSON.** Edge errors (`524`, other `52x`) are HTML, without `error.code`.
- **Video lifecycle.** `POST /v1/videos` → `id` (`vid_...`) with `status: "queued"` → poll `GET /v1/videos/{id}` every 10–30 s until `completed`, `failed`, `cancelled` or `expired` → `GET /v1/videos/{id}/content` streams the MP4. Save the `id` immediately. Download within about 24 hours of completion; after that the file returns `410 link_expired`, and videos older than 7 days return `404`.
- **Image results.** `data[].url` is a private link valid up to 24 hours; download what you keep. With `n > 1` some images may fail (an `error` instead of a `url`); only made images are charged.
- **Retry table.** Retry with backoff (2 s, 4 s, 8 s… up to 5 tries): `429 rate_limited`, `500`, `503 temporarily_unavailable`, `524`, network errors (creates: same Idempotency-Key). Don't retry as is: `400`, `401`, `403`, `404`, `413`, `422`. `429 daily_limit_reached`: stop using that model until the reset time in the message. `503 capacity_reached`: the service's daily capacity is used up; stop creating until 00:00 UTC+8 (checking and downloading still work). `409 idempotency_in_progress`: wait for `Retry-After`, then retry with the same key.
- **Billing.** Each request holds its worst-case cost first, then pays the real cost when it finishes; failed, blocked, cancelled and expired work costs nothing. Videos are priced per million tokens of the finished video, plus the length of the input video when you send one (billed at the lower `video_input` rate); set `seconds` to control cost.
- **Log `X-Request-Id`** (also `error.request_id`) next to your own job ID.

## Reference map

| Task | Read |
|---|---|
| First request, auth, terms | [references/getting-started.md](references/getting-started.md) |
| Models, live prices, limits, balance | [references/models-and-balance.md](references/models-and-balance.md) |
| How charges and holds work | [references/pricing.md](references/pricing.md) |
| Create, check, download, list, cancel videos | [references/videos.md](references/videos.md) |
| Videos from images, reference video or audio | [references/video-inputs.md](references/video-inputs.md) |
| Cheap draft first, then the final video | [references/video-drafts.md](references/video-drafts.md) |
| Edit or extend a video | [references/video-edit-extend.md](references/video-edit-extend.md) |
| Chain videos with the last frame | [references/video-chaining.md](references/video-chaining.md) |
| Generate or edit images, file uploads, the image response | [references/images.md](references/images.md) |
| Image sets, layer decomposition, transparent background | [references/image-tutorials.md](references/image-tutorials.md) |
| Error codes, retries, timeouts, request IDs, limits | [references/errors-and-retries.md](references/errors-and-retries.md) |

Code samples in the references read the key from `ROOTHE_API_KEY` and use `https://api.roothe.co/v1`; in application code, read the base URL from `ROOTHE_API_BASE`.
