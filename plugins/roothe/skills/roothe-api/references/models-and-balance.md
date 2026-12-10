<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Models, prices, limits and balance

<a id="models-list"></a>
## List models

`GET /v1/models`

The models enabled for your account, each with your prices (discount included), your daily limit and its request rules. A new account has none until models are enabled for it; any other model is refused with `403 model_not_allowed`. Read this instead of hardcoding models or prices: they can change.

**Request**

```bash
curl "https://api.roothe.co/v1/models" \
  -H "Authorization: Bearer $ROOTHE_API_KEY"
```

```python
import os, requests

r = requests.get("https://api.roothe.co/v1/models",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"}, timeout=30)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/models", { headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}` } });
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "object": "list",
  "data": [
    {
      "id": "seedream-5.0-flash",
      "object": "model",
      "type": "image",
      "description": "Seedream 5.0 Flash: fastest and cheapest",
      "pricing": {
        "currency": "usd",
        "discount_pct": 10,
        "per_image_usd": "0.0162",
        "per_layer_usd": "0.0162"
      },
      "daily_limit": {
        "unit": "images",
        "limit": 500,
        "used_today": 12,
        "remaining": 488,
        "reached": false,
        "resets_at": 1796227200
      },
      "rules": {
        "max_n": 10,
        "size_presets": [
          "1K",
          "1.5K",
          "2K"
        ],
        "max_input_images": 10,
        "image_sets": null,
        "layer_decomposition": {
          "sizes": [
            "1K",
            "1.5K",
            "2K",
            "auto"
          ],
          "max_outputs": 17
        },
        "transparent_background": true,
        "backgrounds": [
          "opaque",
          "transparent"
        ],
        "output_formats": [
          "jpeg",
          "png"
        ],
        "response_formats": [
          "url",
          "b64_json"
        ]
      }
    },
    {
      "id": "seedance-2.0-fast",
      "object": "model",
      "type": "video",
      "description": "Seedance 2.0 Fast: fast video (480p / 720p)",
      "pricing": {
        "currency": "usd",
        "discount_pct": 0,
        "per_1m_tokens_usd": {
          "text": {
            "480p": "2",
            "720p": "2"
          },
          "video_input": {
            "480p": "1",
            "720p": "1"
          }
        },
        "last_frame_usd": "0"
      },
      "daily_limit": {
        "unit": "tokens",
        "limit": null,
        "used_today": 0,
        "remaining": null,
        "reached": false,
        "resets_at": 1796227200
      },
      "rules": {
        "resolutions": [
          "480p",
          "720p"
        ],
        "default_resolution": "720p",
        "ratios": [
          "16:9",
          "4:3",
          "1:1",
          "3:4",
          "9:16",
          "21:9",
          "adaptive"
        ],
        "seconds": {
          "min": 4,
          "max": 15,
          "default": 5,
          "auto": true
        },
        "references": {
          "images": 9,
          "videos": 3,
          "audio": 3
        },
        "draft": false,
        "output_formats": [
          "mp4"
        ]
      }
    }
  ]
}
```

> **Note:** Prices and limits in this sample are examples. Money is a USD decimal string (`"0.0162"` = 1.62 cents): parse it as a decimal, not a float, if you add amounts up. A model that is enabled but not sold right now (no price) is left out of the list.

**Fields of each model**

- `id` (string): The value for `model` in your requests.
- `type` (string): `image` or `video`.
- `pricing.discount_pct` (number): Your discount on this model in percent; every price below already includes it.
- `pricing.per_image_usd` (string): Image models: the price of each image made. `per_image_large_usd` applies to images above `large_threshold_pixels` (Pro, 5.5) and `per_image_xlarge_usd` to images above `xlarge_threshold_pixels` (5.5). `per_layer_usd` / `per_layer_large_usd` / `per_layer_xlarge_usd`: each image of a layer decomposition, by the same size tiers. `input_image_usd`: each input image, the first included (5.5); `extra_input_image_usd`: each input image after the first (Pro); both for every image made. A price that is missing is not sold.
- `pricing.per_1m_tokens_usd` (object): Video models: price per million tokens, by billing mode (`text`; `video_input` with a reference video; `draft*` for drafts) and resolution. See [How video tokens are counted](pricing.md#per-token).
- `pricing.last_frame_usd` (string): Video models: extra charge per video with `return_last_frame`.
- `daily_limit` (object): `unit` (`images` or `tokens`), `limit` and `remaining` (`null` = no limit), `used_today` (running requests count their largest possible use), `reached` (no request can pass until `resets_at`, a Unix time; 00:00 UTC+8).
- `rules` (object): What the model accepts. Images: `max_n`, `size_presets`, `max_input_images`, `image_sets` and `layer_decomposition` (`null` = not available; on 5.5 it also has `max_images` `{min, max, default}` and `text_recognition`), `transparent_background`, `backgrounds` (allowed `background` values), `output_formats`, `response_formats`. Videos: `resolutions` (sold to you), `default_resolution`, `ratios`, `seconds` (`min`, `max`, `default`; `null` = chosen or checked by the model; `auto`: `-1` lets the model choose), `references` (most reference images, videos and audio clips; `null` = checked by the model), `draft`, `output_formats`.

<a id="model-retrieve"></a>
## Get a model

`GET /v1/models/{id}`

One model from [List models](#models-list), with the same fields.

**Request**

```bash
curl "https://api.roothe.co/v1/models/seedream-5.0-flash" \
  -H "Authorization: Bearer $ROOTHE_API_KEY"
```

```python
import os, requests

r = requests.get("https://api.roothe.co/v1/models/seedream-5.0-flash",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"}, timeout=30)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/models/seedream-5.0-flash", { headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}` } });
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "id": "seedream-5.0-flash",
  "object": "model",
  "type": "image",
  "description": "Seedream 5.0 Flash: fastest and cheapest",
  "pricing": {
    "currency": "usd",
    "discount_pct": 10,
    "per_image_usd": "0.0162",
    "per_layer_usd": "0.0162"
  },
  "daily_limit": {
    "unit": "images",
    "limit": 500,
    "used_today": 12,
    "remaining": 488,
    "reached": false,
    "resets_at": 1796227200
  },
  "rules": {
    "max_n": 10,
    "size_presets": [
      "1K",
      "1.5K",
      "2K"
    ],
    "max_input_images": 10,
    "image_sets": null,
    "layer_decomposition": {
      "sizes": [
        "1K",
        "1.5K",
        "2K",
        "auto"
      ],
      "max_outputs": 17
    },
    "transparent_background": true,
    "backgrounds": [
      "opaque",
      "transparent"
    ],
    "output_formats": [
      "jpeg",
      "png"
    ],
    "response_formats": [
      "url",
      "b64_json"
    ]
  }
}
```

- A model that isn't enabled for your account gets `403 model_not_allowed`; an unknown ID, or a model that is enabled but not sold right now, gets `404 model_not_found`.

<a id="balance"></a>
## Get your balance

`GET /v1/balance`

Your credit balance, as on the dashboard, and how much is still held by requests that are running. Check it before a large batch.

**Request**

```bash
curl "https://api.roothe.co/v1/balance" \
  -H "Authorization: Bearer $ROOTHE_API_KEY"
```

```python
import os, requests

r = requests.get("https://api.roothe.co/v1/balance",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"}, timeout=30)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/balance", { headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}` } });
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "object": "balance",
  "currency": "usd",
  "available_usd": "18.25",
  "held_usd": "1.75",
  "open_requests": {
    "images": 0,
    "videos": 2
  },
  "level": "ok"
}
```

**Fields**

- `available_usd` (string): What you can spend now. Holds of running requests are already taken off; it can be below zero after a request cost slightly more than its hold.
- `held_usd` (string): Credit set aside by running requests. When they finish you pay the real cost and the rest comes back. See [Pricing & charges](pricing.md#billing).
- `open_requests` (object): How many image and video requests still have a hold.
- `level` (string): `ok`, `low` (below your low-balance alert) or `depleted` (zero or less: new requests get `422 insufficient_credit`).

- Credit is added by our team once your payment is confirmed; your credit history is on the dashboard's **Overview**.
