<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Images (Seedream)

<a id="seedream"></a>
## Seedream introduction

Seedream makes images from a text prompt, and can change images you send. Four models share the same endpoints and parameters.

### How an image request works

- Send [POST /v1/images/generations](#images-create) with a prompt, and optionally input images. To upload an image file, use [POST /v1/images/edits](#images-edit).
- The response arrives when the images are ready, usually in 10 to 100 seconds (Pro with many input images takes longest; layer decomposition on 5.5 can take about 2 minutes).
- Each image has a `url`: a private link, valid up to 24 hours. Download the images you want to keep. See [The image response](#image-object).

### Choose a model

You can use the models enabled for your account; [GET /v1/models](models-and-balance.md#models-list) lists them.

| Feature | Pro | Lite | Flash | 5.5 |
|---|---|---|---|---|
| Best for | Highest quality, several input images | Very large images, image sets | Speed and low cost | Newest model: transparent images from a prompt, detailed layers with text, up to 8.29 MP |
| Size presets | `1K` `1.5K` `2K` | `2K` `3K` `4K` | `1K` `1.5K` `2K` | `1K` `1.5K` `2K` |
| Size without a preset | 0.92 to 4.62 MP, e.g. `1280x720` to `2560x1440` | 3.69 to 16.8 MP, e.g. `2560x1440` to `4096x4096` | 0.92 to 4.62 MP, e.g. `1280x720` to `2560x1440` | 0.92 to 8.29 MP, e.g. `1280x720` to `2880x2880` or `3840x2160` |
| If you don't set `size` | `2K` (2048×2048) | `2K` | `2K` | `2K` (shape from your prompt, e.g. 2816×1584) |
| Width : height | 1:16 to 16:1 | 1:16 to 16:1 | 1:16 to 16:1 | 1:16 to 16:1 |
| Input images | up to 10 | up to 14 | up to 10 | up to 10 |
| Image sets | — | yes | — | — |
| Layer decomposition | yes | — | yes | yes, 2 to 100 images, can read text |
| Keep transparency | yes | — | yes | yes, also from a prompt alone |

### What the presets mean

- On Pro, `1K` gives 1024×1024, `1.5K` gives 1536×1536 and `2K` gives 2048×2048.
- On Flash and Lite, a preset sets the approximate number of pixels and the model chooses the shape that fits your prompt (for example `2K` gave 2496×1664 for a product photo). Use `WIDTHxHEIGHT` when you need an exact shape.
- On 5.5, a preset also sets the approximate number of pixels and the model chooses the shape (for example `1K` gave 1248×832 and `2K` gave 2816×1584). Use `WIDTHxHEIGHT` for an exact shape or for sizes above `2K`, up to 2880×2880 or 3840×2160.
- **Pro price tip:** images up to 2.61 MP cost less. `1K` and `1.5K` use the lower price; `2K` (also the default) and anything larger use the higher price. See [Pricing](pricing.md#billing).
- **5.5 price tip:** `1K` and `1.5K` use the lowest price, `2K` the middle price, and sizes above 4.62 MP (such as `2880x2880` or `3840x2160`) the highest. See [Pricing](pricing.md#billing).

### Tutorials

| You want to | Tutorial |
|---|---|
| Make a series of related images, such as comic panels (Lite) | [Image sets tutorial](image-tutorials.md#image-sets) |
| Split an image into separate layers you can move and edit (5.5, Pro, Flash) | [Layer decomposition tutorial](image-tutorials.md#layers) |
| Make an image with a transparent background (5.5), or edit a PNG and keep its transparent areas (5.5, Pro, Flash) | [Transparent background tutorial](image-tutorials.md#transparent) |

Prices: [Pricing & charges](pricing.md#billing).

<a id="images-create"></a>
## Create image

`POST /v1/images/generations`

Creates images from a text prompt, optionally guided by input images. The response arrives when the images are ready.

**Body parameters**

- `model` (string, required): `seedream-5.0-flash`, `seedream-5.0-pro`, `seedream-5.0-lite` or `seedream-5.5`, if enabled for your account (others get `403 model_not_allowed`). See [Seedream introduction](#seedream).
- `prompt` (string, required): What to create. Not needed for layer decomposition.
- `size` (string, default `2K`): A preset (`1K`, `1.5K`, `2K` on 5.5, Pro and Flash; `2K`, `3K`, `4K` on Lite) or `WIDTHxHEIGHT`, for example `1920x1080`. See [Seedream introduction](#seedream) for the allowed range and how size affects the Pro and 5.5 prices.
- `n` (integer, default `1`): How many images to make, 1 to 10. Each one is made separately; if some fail, you get (and pay for) the rest. With image sets or layer decomposition, leave it out or set 1; other values are refused with `400`.
- `image` (string or array): Input images that guide the result: an https URL or a base64 data URL like `data:image/png;base64,...` (write the type in lowercase: `image/png`, not `image/PNG`). Up to 10 images on 5.5, Pro and Flash, 14 on Lite. Formats: PNG, JPEG, WEBP, BMP, TIFF, GIF, HEIC. On Pro, extra input images are charged, and on 5.5 every input image; see [Pricing](pricing.md#billing).
- `response_format` (string, default `url`): `url`: the response has a download link, valid up to 24 hours. `b64_json`: the image itself is inside the response, so you don't need a second download (larger response). Handle both, because `url` is returned if the image can't be embedded. A response over 16 MB can't be returned again for a retry with the same `Idempotency-Key`, so use `url` if you may need to retry.
- `output_format` (string, default `jpeg`): `jpeg` or `png`. The default is `png` on `seedream-5.5`.
- `background` (string): `opaque` or `transparent`; on 5.5 also `auto` (the default there: the model decides from your prompt). `transparent` keeps the transparent areas of your input PNG (Pro and Flash), and on 5.5 also makes a transparent image from a prompt alone or from up to 10 input images. Needs `output_format` `png` (or left out). Not with layer decomposition. See [Transparent background tutorial](image-tutorials.md#transparent).
- `sequential_image_generation` (string): `auto` makes an image set (Lite only; `prompt` required) or `disabled` (default). See [Image sets tutorial](image-tutorials.md#image-sets).
- `sequential_image_generation_options` (object): For image sets: `{"max_images": 1–8}`, default 8. Only with `sequential_image_generation: "auto"`.
- `layer_decomposition` (boolean): `true` splits one input image into layers (5.5, Pro and Flash). See [Layer decomposition tutorial](image-tutorials.md#layers).
- `layer_decomposition_options` (object): 5.5 only, with `layer_decomposition: true`: `{"max_images": 2–100, "text_recognition": true}`. `max_images` is the most images returned (base image + layers), default 30. `text_recognition` adds the text of each text layer and its style to the response. See [Layer decomposition tutorial](image-tutorials.md#layers).
- `optimize_prompt_options` (object): `{"mode": "standard"}` or `{"mode": "fast"}`: the model rewrites your prompt to improve the result.

Also accepted, with no effect: `watermark` (true or false; images never have a visible watermark) and `user`.

> **Warning:** Check the spelling of every parameter: an unknown parameter is refused with `400`, and the error names it. Streaming and masks are not available (`stream: false` is accepted). `asset://` image links are refused.

**Request**

```bash
curl https://api.roothe.co/v1/images/generations \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.0-flash",
  "prompt": "A ceramic teapot shaped like a tiny lighthouse, studio product photo",
  "size": "1024x1024"
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/generations",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedream-5.0-flash",
        "prompt": "A ceramic teapot shaped like a tiny lighthouse, studio product photo",
        "size": "1024x1024"
    },
    timeout=300,
)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/images/generations", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    "model": "seedream-5.0-flash",
    "prompt": "A ceramic teapot shaped like a tiny lighthouse, studio product photo",
    "size": "1024x1024"
  }),
});
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "created": 1794393424,
  "model": "seedream-5.0-flash",
  "data": [
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9EVRNpS1SznAfytEXpPP…",
      "output_format": "jpeg",
      "size": "1024x1024"
    }
  ],
  "usage": {
    "generated_images": 1,
    "input_images": 0,
    "output_tokens": 4096,
    "total_tokens": 4096
  }
}
```

All response fields are described in [The image response](#image-object).

### With input images (Pro)

**Request**

```bash
curl https://api.roothe.co/v1/images/generations \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.0-pro",
  "prompt": "Put the teapot from image 1 on the table from image 2",
  "size": "1K",
  "image": [
    "https://example.com/teapot.png",
    "https://example.com/table.jpg"
  ]
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/generations",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedream-5.0-pro",
        "prompt": "Put the teapot from image 1 on the table from image 2",
        "size": "1K",
        "image": [
            "https://example.com/teapot.png",
            "https://example.com/table.jpg"
        ]
    },
    timeout=300,
)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/images/generations", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    "model": "seedream-5.0-pro",
    "prompt": "Put the teapot from image 1 on the table from image 2",
    "size": "1K",
    "image": [
      "https://example.com/teapot.png",
      "https://example.com/table.jpg"
    ]
  }),
});
console.log(r.status, await r.json());
```

**Response 200**

This request used 2 input images: the second one was charged as an extra input image.

```json
{
  "created": 1794393715,
  "model": "seedream-5.0-pro",
  "data": [
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9EZzqYfafDua1GXIHZPG…",
      "size": "1024x1024",
      "output_format": "jpeg"
    }
  ],
  "usage": {
    "generated_images": 1,
    "input_images": 2,
    "output_tokens": 4096,
    "total_tokens": 4096
  }
}
```

### As base64

**Response with response_format: b64_json 200**

```json
{
  "created": 1794393594,
  "model": "seedream-5.0-pro",
  "data": [
    {
      "b64_json": "/9j/4AAQSkZJRgABAQAAAQABAAD…",
      "size": "1024x1024",
      "output_format": "jpeg"
    }
  ],
  "usage": {
    "generated_images": 1,
    "input_images": 0,
    "output_tokens": 4096,
    "total_tokens": 4096
  }
}
```

<a id="images-edit"></a>
## Edit image

`POST /v1/images/edits`

Changes an image you send, following your prompt. Use it when you have an image file to upload. If your image is already a URL or base64, Create image with `image` gives the same results at the same price.

Takes the same parameters as [Create image](#images-create), and `image` is required. Send the image in one of two ways:

- **File upload** (`multipart/form-data`): put the file in the field `image`. For several images, repeat the field (`image` or `image[]`), up to the model's input image limit. Other parameters are normal form fields: `layer_decomposition` and `watermark` as `true` or `false`, and `sequential_image_generation_options` and `optimize_prompt_options` as JSON text.
- **JSON**: `image` is an https URL or a base64 data URL, like in Create image.

Accepted files: PNG, JPEG, WEBP, BMP, TIFF, GIF, HEIC/HEIF. The `image` field may also be an https URL as text. Other files get `400 invalid_image`. Masks (editing only part of the image) are not available: a `mask` field is refused with `400`.

**Request (file upload)**

```bash
curl https://api.roothe.co/v1/images/edits \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -F model=seedream-5.0-flash \
  -F prompt="Make the teapot glossy cobalt blue, keep everything else" \
  -F size=1K \
  -F image=@teapot.jpg
```

```python
import os, requests

with open("teapot.jpg", "rb") as f:
    r = requests.post(
        "https://api.roothe.co/v1/images/edits",
        headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
        data={"model": "seedream-5.0-flash", "prompt": "Make the teapot glossy cobalt blue, keep everything else", "size": "1K"},
        files={"image": f},
        timeout=300,
    )
print(r.status_code, r.json())
```

```javascript
import fs from "node:fs";

const form = new FormData();
form.append("model", "seedream-5.0-flash");
form.append("prompt", "Make the teapot glossy cobalt blue, keep everything else");
form.append("size", "1K");
form.append("image", new Blob([fs.readFileSync("teapot.jpg")], { type: "image/jpeg" }), "teapot.jpg");

const r = await fetch("https://api.roothe.co/v1/images/edits", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}` },
  body: form,
});
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "created": 1794393634,
  "model": "seedream-5.0-flash",
  "data": [
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9EYivvHmaN3mzX5kimXP…",
      "output_format": "jpeg"
    }
  ],
  "usage": {
    "generated_images": 1,
    "input_images": 1,
    "output_tokens": 4096,
    "total_tokens": 4096
  }
}
```

**Request (JSON)**

```bash
curl https://api.roothe.co/v1/images/edits \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.0-flash",
  "prompt": "Make the teapot glossy cobalt blue, keep everything else",
  "size": "1K",
  "image": "https://example.com/teapot.jpg"
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/edits",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedream-5.0-flash",
        "prompt": "Make the teapot glossy cobalt blue, keep everything else",
        "size": "1K",
        "image": "https://example.com/teapot.jpg"
    },
    timeout=300,
)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/images/edits", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    "model": "seedream-5.0-flash",
    "prompt": "Make the teapot glossy cobalt blue, keep everything else",
    "size": "1K",
    "image": "https://example.com/teapot.jpg"
  }),
});
console.log(r.status, await r.json());
```

<a id="files"></a>
## Download image file

`GET /v1/files/{token}`

The `url` of a generated image points here. No API key is needed, so anyone with the link can download the image: keep links private.

- Links work for up to 24 hours. Save the images you want to keep.
- The `Cache-Control: max-age=…` header shows how many seconds the link has left.
- An expired link (or one whose file is gone) returns `410 link_expired`; an invalid link `404 not_found`. `503 temporarily_unavailable` means try again.

**Request**

```
curl -o image.jpeg "https://api.roothe.co/v1/files/gAAAAABq9EVRNpS1SznAfytEXpPP…"
```

<a id="image-object"></a>
## The image response

Fields returned by Create image and Edit image.

> **Note:** A field is left out when it doesn't apply or isn't known for that image (for example `size` or `usage.input_images`). Treat a missing field and `null` the same (for example `item.get("url")` in Python).

- `created` (integer): When the response was made (Unix time in seconds).
- `model` (string): The model you asked for.
- `data` (array): One item per image. Can have fewer items than `n` if some images failed.
- `data[].url` (string): Link to download the image, valid up to 24 hours. See [Download image file](#files).
- `data[].b64_json` (string): The image as base64, when you asked for `b64_json`.
- `data[].size` (string): Width x height of the image, for example `1024x1024`.
- `data[].output_format` (string): `jpeg` or `png`.
- `data[].z_index` (integer): Layer decomposition: drawing order, 0 = the base image at the back.
- `data[].name, data[].description` (string): Layer decomposition: what the layer shows.
- `data[].bounding_box` (object): Layer decomposition: `absolute` (pixels of the input image) and `normalized` (0 to 1000). See [Layer decomposition tutorial](image-tutorials.md#layers).
- `data[].background` (string): 5.5: `transparent` if the image has transparent areas, otherwise `opaque`. It can differ from the `background` you asked for.
- `data[].text_recognition` (object): 5.5 layer decomposition with `text_recognition: true`, on layers with ordinary printed text: `text` (all of it, lines separated by `\n`) and `lines[]`, each with a `bounding_box` and `runs[]` of `text` plus an approximate `style` (`similar_font_family`, `foreground_color` as `#RRGGBB`, and `bold`, `italic`, `underline`, `strikethrough`, `shadow`, `translucent`). Not returned for the base image, other layers, artistic or handwritten text. See [Layer decomposition tutorial](image-tutorials.md#layers).
- `data[].error` (object): `{"code", "message"}` for an image that couldn't be made (`content_blocked` or `generation_failed`). Not charged.
- `usage.generated_images` (integer): Number of images made.
- `usage.input_images` (integer): Number of input images.
- `usage.output_tokens, usage.total_tokens` (integer): For information only; images are priced per image.
