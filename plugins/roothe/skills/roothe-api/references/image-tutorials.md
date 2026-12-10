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

Splits one image into a base image and separate cut-out layers with transparent backgrounds, so you can move or edit each object. 5.5, Pro and Flash.

- Send exactly one image in `image` and `layer_decomposition: true`. `prompt` is optional. `size` can be `1K`, `1.5K`, `2K` or `auto`.
- On Pro and Flash you get up to 17 images: the base image (`z_index` 0, the full picture) and up to 16 layers. On 5.5, `layer_decomposition_options.max_images` sets the most images (2 to 100, base image included; 30 if you leave it out). Layers are PNG with transparency; the base image uses `output_format` (JPEG by default; PNG on 5.5). `background` is not allowed here.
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

### Read the text in layers (5.5)

- Add `"layer_decomposition_options": {"text_recognition": true}`. Each layer with ordinary printed text then has `text_recognition`: the text, the box of each line in base-image pixels, and an approximate style per run of text, so you can rebuild editable text in your own tool.
- Styles and fonts are best guesses: `similar_font_family` is the closest-looking font, or `unknown`. Artistic and handwritten text, the base image and non-text layers have no `text_recognition`.

**Request**

```bash
curl https://api.roothe.co/v1/images/generations \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.5",
  "image": "https://example.com/poster.png",
  "layer_decomposition": true,
  "layer_decomposition_options": {
    "max_images": 15,
    "text_recognition": true
  },
  "size": "2K"
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/generations",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedream-5.5",
        "image": "https://example.com/poster.png",
        "layer_decomposition": True,
        "layer_decomposition_options": {
            "max_images": 15,
            "text_recognition": True
        },
        "size": "2K"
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
    "model": "seedream-5.5",
    "image": "https://example.com/poster.png",
    "layer_decomposition": true,
    "layer_decomposition_options": {
      "max_images": 15,
      "text_recognition": true
    },
    "size": "2K"
  }),
});
console.log(r.status, await r.json());
```

**Response 200**

Shortened: the real response has 13 images (the base image and 12 layers, 9 of them with text).

```json
{
  "created": 1796889332,
  "model": "seedream-5.5",
  "data": [
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9Q2bJ0x7kq1V3wYdM2Rf…",
      "size": "2732x1535",
      "output_format": "png",
      "z_index": 0,
      "background": "opaque"
    },
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABq9Q2bS3o0Wm8Lr1pQ7tHc…",
      "size": "2314x1812",
      "output_format": "png",
      "z_index": 1,
      "name": "Dark blue brand logo and text “Salford & Co.”",
      "description": "Dark blue brand logo and text “Salford & Co.”",
      "bounding_box": {
        "absolute": [
          82,
          12,
          585,
          406
        ],
        "normalized": [
          30,
          8,
          214,
          264
        ]
      },
      "background": "transparent",
      "text_recognition": {
        "text": "Salford & Co.",
        "lines": [
          {
            "bounding_box": {
              "absolute": [
                248,
                186,
                520,
                248
              ],
              "normalized": [
                91,
                121,
                190,
                162
              ]
            },
            "runs": [
              {
                "text": "Salford & Co.",
                "style": {
                  "similar_font_family": "Helvetica",
                  "foreground_color": "#203864",
                  "bold": false,
                  "italic": false,
                  "underline": false,
                  "strikethrough": false,
                  "shadow": false,
                  "translucent": false
                }
              }
            ]
          }
        ]
      }
    }
  ],
  "usage": {
    "generated_images": 13,
    "input_images": 1,
    "output_tokens": 212966,
    "total_tokens": 212966
  }
}
```

### Putting the layers back together

- Make a canvas the size of your input image.
- Draw the layers in order of `z_index`, from 0 (back) to the highest (front).
- `bounding_box.absolute` is `[left, top, right, bottom]` in pixels of your input image. A layer file can be larger or smaller than its box: resize it to the box, then draw it at (left, top).
- `bounding_box.normalized` is the same box on a 0 to 1000 scale, for a canvas of another size: multiply left and right by canvas width ÷ 1000, and top and bottom by canvas height ÷ 1000.

> **Note:** A large layer decomposition can take longer than the 100 s the network waits for a response (`524`): a 5.5 decomposition with the default 30 images took about 100 s in our tests. Send an `Idempotency-Key` and retry with it to get the result without paying again, or ask for fewer images with `max_images`. While it runs, a layer decomposition counts the most images it can return against your daily limit: 17 on Pro and Flash, `max_images` on 5.5. Each returned image costs the layer price; on Pro and 5.5, by its own size. See [Pricing & charges](pricing.md#billing).

<a id="transparent"></a>
## Transparent background tutorial

Make an image with a transparent background from a prompt (5.5), or change an image that has transparent areas and keep those areas transparent (5.5, Pro and Flash).

- **Pro and Flash:** send exactly one input image, and it must be a PNG that already has transparent areas. More than one image, or an image without transparency, fails with `400`.
- **5.5:** no input image is needed: describe the subject in `prompt` (for example a sticker or an icon). You can also send up to 10 input images, with or without transparency. On 5.5 `background` defaults to `auto`: the model decides from your prompt, so set `opaque` if you never want transparency. `data[].background` tells you what you got.
- Set `background: "transparent"`. The result is a PNG; leave out `output_format` or set it to `png`. 5.5, Pro and Flash support this.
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

### From a prompt alone (5.5)

**Request**

```bash
curl https://api.roothe.co/v1/images/generations \
  -H "Authorization: Bearer $ROOTHE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.5",
  "prompt": "A cute cartoon cat sticker, transparent background",
  "size": "1K",
  "background": "transparent"
}'
```

```python
import os, requests

r = requests.post(
    "https://api.roothe.co/v1/images/generations",
    headers={"Authorization": f"Bearer {os.environ['ROOTHE_API_KEY']}"},
    json={
        "model": "seedream-5.5",
        "prompt": "A cute cartoon cat sticker, transparent background",
        "size": "1K",
        "background": "transparent"
    },
    timeout=120,
)
print(r.status_code, r.json())
```

```javascript
const r = await fetch("https://api.roothe.co/v1/images/generations", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ROOTHE_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    "model": "seedream-5.5",
    "prompt": "A cute cartoon cat sticker, transparent background",
    "size": "1K",
    "background": "transparent"
  }),
});
console.log(r.status, await r.json());
```

**Response 200**

```json
{
  "created": 1796889268,
  "model": "seedream-5.5",
  "data": [
    {
      "url": "https://api.roothe.co/v1/files/gAAAAABrGlq0_5WKXuEq88fpYdjB…",
      "size": "1024x1024",
      "output_format": "png",
      "background": "transparent"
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
