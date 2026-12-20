<!-- Generated from the Roothe API Reference by scripts/build_skills.py. Do not edit: changes are overwritten. -->

# Pricing and charges

<a id="billing"></a>
## Pricing & charges

You only pay for results that are made successfully.

### Videos

Every video is priced **per million tokens** of the finished video, by resolution. This is the price you are charged: the tokens counted for the video you get × the rate below. Sound (`generate_audio`) and input images don't change the rate. A video with an input video (reference video, edit, extend) uses the lower "with an input video" rate. The prices below are your account's prices, including any discount, for the models enabled for your account.

Your code can read the same prices from [List models](models-and-balance.md#models-list) (`pricing`) and your balance from [Get your balance](models-and-balance.md#balance).

Prices are per account (discounts apply) and can change, so they are not listed here: read them live from `GET /v1/models` (`pricing`), see [Models, prices, limits and balance](models-and-balance.md#models-list).

<a id="per-token"></a>
### How video tokens are counted

A video uses about width × height × (24 × seconds + 1) ÷ 1024 tokens. For example, a 4-second 480p video (854×480) uses about 38,800 tokens.

With a reference video, the tokens also count the input: (input seconds, rounded down, + output seconds). The input counts as at least two thirds of the output length, rounded up. For example, a 3.3-second reference video with a 6-second output is billed as 10 seconds.

- **Length:** set `seconds` to control the cost. Without it, `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` and `seedance-2.5-flash` choose the length themselves (8 to 10 seconds in our tests) and the `seedance-2.0` models make 5 seconds. `seconds: -1` lets any model choose.
- **Hold:** credit is set aside until the video is finished, then you pay for the real tokens (see below).

### Images

Prices are per account (discounts apply) and can change, so they are not listed here: read them live from `GET /v1/models` (`pricing`), see [Models, prices, limits and balance](models-and-balance.md#models-list).

- You pay for each image that is made. Images that fail or are blocked are never charged.
- With `n` above 1, each image is made separately. You may get fewer than `n` images: a failed image is left out of `data` or listed with an `error` instead of a `url`, and is not charged. If all of them fail, you get an error response.
- **seedream-5.0-pro:** the price depends on the size of each image (up to or above 2.61 MP). Input images: the first one is free; each extra one adds the extra input image price, for every image made. Example: 3 input images and `n: 2` cost 2 × (image price + 2 × extra input image price).
- **seedream-5.5:** three prices by the size of each image: up to 2.60 MP, up to 4.62 MP, and above (up to 8.29 MP). Every input image costs the input image price, the first one included, for every image made. Example: 2 input images and `n: 1` cost the image price + 2 × the input image price.
- Flash and Lite don't charge for input images.
- Layer decomposition: each returned image (the base image and every layer) costs the layer price. On Pro and 5.5 the layer price depends on each image's own size, so small layers cost the lower price. On 5.5 the input image is also charged once.
- Image sets: each returned image costs the model's image price.

### When you are charged

| Request | When you pay |
|---|---|
| Videos | A hold first, then the real cost from the tokens of the finished video. The rest of the hold comes back; in rare cases the real cost is slightly above the hold, and you pay the real cost. Videos that fail, expire or are cancelled cost nothing. |
| Images | A hold first, then the real cost when the images are ready (failed images cost nothing). The rest of the hold comes back. |

| Request | Size of the hold |
|---|---|
| Video, `seedance-2.6`, `seedance-2.6-flash`, `seedance-2.5` and `seedance-2.5-flash` | About 1.25 × the price of `seconds` at that resolution. Without `seconds`: 30 seconds. With an input video: 30 seconds more. |
| Video, `seedance-2.0`, `seedance-2.0-fast` and `seedance-2.0-mini` | About 1.25 × the price of `seconds` at that resolution. Without `seconds`: 5 seconds; with `-1`: 15 seconds. With an input video: 15 seconds more. |
| Pro or 5.5 image | The model's highest price plus the charged input images, for each image (`n`). |
| Image set | `max_images` (8 if you leave it out, at most 15 minus the input images) × the Lite price. |
| Layer decomposition | The most images it can return × the model's highest layer price: 17 on Pro and Flash; on 5.5, `max_images` (30 if left out) × the highest layer price, plus the input image price. |

- If your balance, minus the holds of your other running requests, can't cover the hold, the request is refused with `422 insufficient_credit`.
- The dashboard's **Logs** page shows the cost of each request next to its request ID. Requests that still have a hold show as `running`; videos you cancelled while queued show as `cancelled` and videos that couldn't start in time as `expired`, both with no cost.
