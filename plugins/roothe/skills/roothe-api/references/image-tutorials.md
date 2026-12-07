<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Image sets, layers and transparency

<a id="image-sets"></a>
## Image sets tutorial

A series of related images from one request, such as comic panels or a product shown in several scenes. Lite only.

|  | `n` | Image set |
|---|---|---|
| What you get | Separate images of the same prompt | Related images that belong together |
| How many | Exactly `n` (1 to 10), unless some fail | Up to `max_images` (1 to 8); the model decides, and may return fewer |
| Models | All image models | `seedream-5.0-lite` |

- Set `sequential_image_generation` to `auto` and describe the whole set in the prompt.
- You can add up to 14 input images. Inputs plus outputs can't exceed 15, so with 14 input images you get at most 1 image.
- Don't send `n`. Each returned image costs the Lite image price.

**Request**

```bash
curl https://api.roothe.co/v1/images/generations \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.0-lite",
  "prompt": "A 2-panel comic: a teapot lighthouse at dusk, then at dawn",
  "size": "2K",
  "sequential_image_generation": "auto",
  "sequential_image_generation_options": {
    "max_images": 2
  }
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/generations",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedream-5.0-lite",
        "prompt": "A 2-panel comic: a teapot lighthouse at dusk, then at dawn",
        "size": "2K",
        "sequential_image_generation": "auto",
        "sequential_image_generation_options": {
            "max_images": 2
        }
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
    "model": "seedream-5.0-lite",
    "prompt": "A 2-panel comic: a teapot lighthouse at dusk, then at dawn",
    "size": "2K",
    "sequential_image_generation": "auto",
    "sequential_image_generation_options": {
      "max_images": 2
    }
  }),
});
console.log(r.status, await r.json());
```

**Response 200**

The model returned 1 image although 2 were allowed.

```json
{
  "created": 1794393744,
  "model": "seedream-5.0-lite",
  "data": [
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9EaQKFQgrEtBNwELWo2B…",
      "size": "2880x1440"
    }
  ],
  "usage": {
    "generated_images": 1,
    "output_tokens": 16200,
    "total_tokens": 16200
  }
}
```

If one image of a set fails or is blocked, it has an `error` (`code` and `message`) instead of a `url`, and it isn't charged.

> **Note:** An image set often takes longer than the 100 s the network waits for a response (`524`). Send an `Idempotency-Key` and retry with it to get the result without paying again. While it runs, a set counts `max_images` images (8 if you leave it out) against your daily limit.

<a id="layers"></a>
## Layer decomposition tutorial

Splits one image into a base image and separate cut-out layers with transparent backgrounds, so you can move or edit each object. Pro and Flash.

- Send exactly one image in `image` and `layer_decomposition: true`. `prompt` is optional. `size` can be `1K`, `1.5K`, `2K` or `auto`.
- You get up to 17 images: the base image (`z_index` 0, the full picture) and up to 16 layers. Layers are PNG with transparency; the base image uses `output_format` (JPEG by default).
- Each layer has a `name`, a `description` and a `bounding_box`: where the object sits in your input image.

**Request**

```bash
curl https://api.roothe.co/v1/images/generations \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.0-flash",
  "image": "https://example.com/teapot.jpg",
  "layer_decomposition": true,
  "size": "1K"
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/generations",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedream-5.0-flash",
        "image": "https://example.com/teapot.jpg",
        "layer_decomposition": True,
        "size": "1K"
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
    "image": "https://example.com/teapot.jpg",
    "layer_decomposition": true,
    "size": "1K"
  }),
});
console.log(r.status, await r.json());
```

**Response 200**

Shortened: the real response has 8 images (the base image and 7 layers).

```json
{
  "created": 1794393778,
  "model": "seedream-5.0-flash",
  "data": [
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9Eay0dGCLd9VEK3YxrLY…",
      "size": "1024x1024",
      "output_format": "jpeg",
      "z_index": 0
    },
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9Eayj5JtQ0RFmMsJHY3_…",
      "size": "584x869",
      "output_format": "png",
      "z_index": 1,
      "name": "Lighthouse ceramic teapot body",
      "description": "The main white ceramic lighthouse-shaped teapot body with spiral brick relief.",
      "bounding_box": {
        "absolute": [
          337,
          360,
          733,
          949
        ],
        "normalized": [
          329,
          352,
          716,
          927
        ]
      }
    },
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9EaywsKJ6Lf9p5IGbbIq…",
      "size": "545x827",
      "output_format": "png",
      "z_index": 2,
      "name": "Teapot spout",
      "description": "Curved white ceramic spout on the left side with a blue circular decorative piece.",
      "bounding_box": {
        "absolute": [
          195,
          351,
          390,
          647
        ],
        "normalized": [
          190,
          343,
          381,
          632
        ]
      }
    }
  ],
  "usage": {
    "generated_images": 8,
    "input_images": 1,
    "output_tokens": 31996,
    "total_tokens": 31996
  }
}
```

### Putting the layers back together

- Make a canvas the size of your input image.
- Draw the layers in order of `z_index`, from 0 (back) to the highest (front).
- `bounding_box.absolute` is `[left, top, right, bottom]` in pixels of your input image. A layer file can be larger or smaller than its box: resize it to the box, then draw it at (left, top).
- `bounding_box.normalized` is the same box on a 0 to 1000 scale, for a canvas of another size: multiply left and right by canvas width ÷ 1000, and top and bottom by canvas height ÷ 1000.

> **Note:** While it runs, a layer decomposition counts 17 images against your daily limit (the most it can return). Each returned image costs the layer price; on Pro, by its own size. See [Pricing & charges](pricing.md#billing).

<a id="transparent"></a>
## Transparent background tutorial

Change an image that has transparent areas, and keep those areas transparent in the result. Pro and Flash.

- Send exactly one input image, and it must be a PNG that already has transparent areas. More than one image, or an image without transparency, fails with `400`.
- Set `background: "transparent"`. The result is a PNG; leave out `output_format` or set it to `png`. Only Pro and Flash support this.
- This doesn't remove a background. To cut an object out of a normal photo, follow the [Layer decomposition tutorial](#layers): each layer is a PNG with a transparent background, ready for this feature.

**Request**

```bash
curl https://api.roothe.co/v1/images/edits \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.0-flash",
  "prompt": "Turn this teapot into a glossy red ceramic version",
  "size": "1K",
  "image": "data:image/png;base64,iVBORw0KGgo...",
  "background": "transparent"
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/edits",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedream-5.0-flash",
        "prompt": "Turn this teapot into a glossy red ceramic version",
        "size": "1K",
        "image": "data:image/png;base64,iVBORw0KGgo...",
        "background": "transparent"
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
    "prompt": "Turn this teapot into a glossy red ceramic version",
    "size": "1K",
    "image": "data:image/png;base64,iVBORw0KGgo...",
    "background": "transparent"
  }),
});
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "created": 1794393802,
  "model": "seedream-5.0-flash",
  "data": [
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9EbKh3LPosWAeZV6WfKS…",
      "output_format": "png"
    }
  ],
  "usage": {
    "generated_images": 1,
    "input_images": 1,
    "output_tokens": 3876,
    "total_tokens": 3876
  }
}
```
