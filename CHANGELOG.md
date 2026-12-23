# Changelog

## 0.1.5

- `seedance-2.6-flash` now also makes `480p` videos (the default stays `720p`). `seedance-2.6` still starts at 720p.

## 0.1.4

- New video models `seedance-2.6` (720p, 1080p, 4K) and `seedance-2.6-flash` (720p, 1080p): 4 to 30 seconds or `-1`, up to 30 / 10 / 10 (2.6) and 10 / 5 / 5 (Flash) reference images, videos and audio clips, the same edit and extend rules as `seedance-2.5`, no 480p and no draft mode.
- 4K on `seedance-2.6` can return `429 rate_limited` when too many 4K videos are being made at once: nothing is charged; retry later.

## 0.1.3

- New image model `seedream-5.5`: three size tiers (up to 2.60 MP, up to 4.62 MP, above), every input image charged (the first included), sizes up to 2880×2880 or 3840×2160, `background: auto` (its default) and transparent images from a prompt alone.
- Layer decomposition on 5.5: `layer_decomposition_options` (`max_images` 2–100, default 30; `text_recognition` for rich-text OCR in `data[].text_recognition`); `data[].background` in responses.
- `GET /v1/models`: `per_image_xlarge_usd`, `per_layer_xlarge_usd`, `xlarge_threshold_pixels`, `input_image_usd`; rules `backgrounds` and per-model layer `max_images` / `text_recognition`.

## 0.1.2

- Errors: `500 internal_error` advice is to retry (with the same `Idempotency-Key` for a create); it no longer asks you to send the request ID.
- Per-model video rules (length, resolution, references) are stated once, in the Seedance model table; `POST /v1/videos` and Limits link to it.

## 0.1.1

- SKILL.md: `503 capacity_reached` means stop until 00:00 UTC+8 (not retry); Idempotency-Key replay lasts 24 hours and not for responses over 16 MB; reference video length is billed too; poll every 10–30 s; download videos within about 24 hours.
- Warning callouts in the references are marked as warnings.

## 0.1.0

- First release: the `roothe-api` skill with the full API reference, live models, prices, limits (`GET /v1/models`) and balance (`GET /v1/balance`).
