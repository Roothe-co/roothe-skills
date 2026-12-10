# Changelog

## 0.1.2

- Errors: `500 internal_error` advice is to retry (with the same `Idempotency-Key` for a create); it no longer asks you to send the request ID.
- Per-model video rules (length, resolution, references) are stated once, in the Seedance model table; `POST /v1/videos` and Limits link to it.

## 0.1.1

- SKILL.md: `503 capacity_reached` means stop until 00:00 UTC+8 (not retry); Idempotency-Key replay lasts 24 hours and not for responses over 16 MB; reference video length is billed too; poll every 10–30 s; download videos within about 24 hours.
- Warning callouts in the references are marked as warnings.

## 0.1.0

- First release: the `roothe-api` skill with the full API reference, live models, prices, limits (`GET /v1/models`) and balance (`GET /v1/balance`).
