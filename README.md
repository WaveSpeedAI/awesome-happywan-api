# Awesome Alibaba HappyWan API

Alibaba HappyWan and Prime video on WaveSpeedAI. Choose an endpoint, try a prompt and adapt the example to your own media.

[Playground and pricing](https://wavespeed.ai/happywan-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [API key](https://wavespeed.ai/accesskey) · [Python wrapper](https://github.com/WaveSpeedAI/happywan-api) · [Prompt library](#prompt-library)

## Run it via API

Sign in with the [WaveSpeed CLI](https://github.com/WaveSpeedAI/wavespeed-cli). The last command submits a paid generation.

```bash
npm i -g @wavespeed/cli
wavespeed login
wavespeed run alibaba/happywan/text-to-video -p 'Track a blue canoe under a footbridge. The paddle lifts once and drops cast widening rings across the water.'
```

For Python, install the [wrapper](https://github.com/WaveSpeedAI/happywan-api) and set `WAVESPEED_API_KEY`. This example accepts a public image URL in `IMAGE_URL`.

```python
import os
import happywan as api

image = os.environ["IMAGE_URL"]
outputs = api.image_to_video(
    image=image,
    prompt='Start with the folded map in the first frame. The paper opens along the creases until it lies flat on the table. Overhead camera, no cuts.',
)
print(outputs)
```

## REST API

To use HTTP directly, submit once with your API key. Copy the returned `data.id` into `ID`.

```bash
curl -fsS "https://api.wavespeed.ai/api/v3/alibaba/happywan/text-to-video" \
  -H "Authorization: Bearer $WAVESPEED_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Track a blue canoe under a footbridge. The paddle lifts once and drops cast widening rings across the water."}'
```

Poll the result URL every few seconds. Stop on `completed` and read `data.outputs`, or on `failed` and inspect `data.error`.

```bash
curl -fsS "https://api.wavespeed.ai/api/v3/predictions/$ID/result" \
  -H "Authorization: Bearer $WAVESPEED_API_KEY"
```

## Model Variants

Use an image or a last frame for image-to-video. For reference-to-video, supply at least one image, audio or video reference. For extension, `duration` counts added seconds. With `direction="both"` the two ends share that budget.

### Alibaba HappyWan

[text-to-video](https://wavespeed.ai/models/alibaba/happywan/text-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [image-to-video](https://wavespeed.ai/models/alibaba/happywan/image-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [reference-to-video](https://wavespeed.ai/models/alibaba/happywan/reference-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [video-edit](https://wavespeed.ai/models/alibaba/happywan/video-edit?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [video-extend](https://wavespeed.ai/models/alibaba/happywan/video-extend?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [motion-control](https://wavespeed.ai/models/alibaba/happywan/motion-control?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [talking-avatar](https://wavespeed.ai/models/alibaba/happywan/talking-avatar?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api)

### Alibaba HappyWan Prime

[text-to-video](https://wavespeed.ai/models/alibaba/happywan-prime/text-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [image-to-video](https://wavespeed.ai/models/alibaba/happywan-prime/image-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [reference-to-video](https://wavespeed.ai/models/alibaba/happywan-prime/reference-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [video-edit](https://wavespeed.ai/models/alibaba/happywan-prime/video-edit?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [video-extend](https://wavespeed.ai/models/alibaba/happywan-prime/video-extend?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [motion-control](https://wavespeed.ai/models/alibaba/happywan-prime/motion-control?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api) · [talking-avatar](https://wavespeed.ai/models/alibaba/happywan-prime/talking-avatar?utm_source=github&utm_medium=readme&utm_campaign=awesome-happywan-api)

## Prompt Library

For prompts that mention media, attach the matching files in the playground. Replace any words in braces with your own.

### 1. Text to video

> Track a blue canoe under a footbridge. The paddle lifts once and drops cast widening rings across the water.

### 2. Frame transition

> Start with the folded map in the first frame. The paper opens along the creases until it matches the flat map in the last frame. Overhead camera, no cuts.

### 3. Reference to video

> Use the enamel kettle in the image as the subject and the video as the camera path. Keep its handle upright. Match the whistle to the supplied audio.

### 4. Video edit

> Turn the afternoon into a rainy evening. Preserve the timing of the cyclist and the shop signs. Add wet reflections only on the pavement.

### 5. Backward extension

> Before the doors open, hold on the brass handles. Let one hand enter from frame left and reach the handle at the join.

### 6. Motion control

> Use the first reference image for the performer. Follow the footwork and pauses in the motion clip. Keep both shoes in view.

### 7. Talking avatar

> Keep the speaker facing the viewer. Add a brief eyebrow lift at the question and a small nod after the last word.

## Related Model Guides

Part of the WaveSpeedAI **Awesome Model** series — one guide per frontier model, all runnable through one API:

- 🎬 [awesome-seedance-api](https://github.com/WaveSpeedAI/awesome-seedance-api) — ByteDance Seedance video
- 🌊 [awesome-wan-api](https://github.com/WaveSpeedAI/awesome-wan-api) — Alibaba Wan video
- ⚡ [awesome-minimax-h3-api](https://github.com/WaveSpeedAI/awesome-minimax-h3-api) — MiniMax Hailuo H3 video
- 🎞️ [awesome-kling-api](https://github.com/WaveSpeedAI/awesome-kling-api) — Kling video
- 🖼️ [awesome-seedream-api](https://github.com/WaveSpeedAI/awesome-seedream-api) — ByteDance Seedream image
- 🎨 [awesome-gpt-image-api](https://github.com/WaveSpeedAI/awesome-gpt-image-api) — OpenAI GPT Image
- 🍌 [awesome-nano-banana-api](https://github.com/WaveSpeedAI/awesome-nano-banana-api) — Google Nano Banana image
- [awesome-muse-image-api](https://github.com/WaveSpeedAI/awesome-muse-image-api) — Meta Muse Image 2 generation and editing
- [awesome-magi-api](https://github.com/WaveSpeedAI/awesome-magi-api) — Sand AI MAGI-2 video

## Contributing

Include the endpoint, prompt and input roles. Credit the original author and only share media you have permission to publish.

## License

[CC0 1.0](LICENSE) covers the text and prompts. Model outputs are subject to the applicable provider terms.
