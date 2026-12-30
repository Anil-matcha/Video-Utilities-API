# Video Utilities API: upscaling and video-to-audio examples

Compare video enhancement and sound-generation workflows through Muapi’s unified asynchronous API. This repository groups video upscaling with video-to-audio because both are practical post-production utilities that can be chained in one media pipeline.

[Open the Video Upscaler API page](https://muapi.ai/video-upscaler) · [Open the Video to Audio API page](https://muapi.ai/video-to-audio) · [Get an API key](https://muapi.ai/access-keys)

## Related Projects

- [Video Utilities API on Hugging Face](https://huggingface.co/Muapi/Video-Utilities-API)
- [Awesome AI Video Models](https://github.com/Anil-matcha/awesome-ai-video-models) — video-model discovery and comparisons.
- [Open Generative AI](https://github.com/Anil-matcha/Open-Generative-AI) — curated open generative-AI tools.
- [Muapi ComfyUI](https://github.com/SamurAIGPT/muapi-comfyui) — visual media workflows.
- [Muapi CLI](https://github.com/SamurAIGPT/muapi-cli) — command-line access to Muapi models.
- [Generative Media Skills](https://github.com/SamurAIGPT/muapi-skills) — reusable production workflows.

## What this repository covers

- AI Video Upscaler, AI Video Upscaler Pro, and Topaz Video Upscale comparison.
- MMAudio video-to-audio sound generation and text-to-audio sound-effect generation.
- `curl` and Python examples for asynchronous video jobs and result polling.
- Resolution, upscale-factor, duration, prompt, audio-preservation, and output handling notes.

## Model comparison

| Task | Endpoint | Best for | Main inputs |
|---|---|---|---|
| Video upscale | `ai-video-upscaler` | General resolution enhancement | `video_url`, resolution and audio options |
| Video upscale | `ai-video-upscaler-pro` | Higher-tier video enhancement | `video_url`, resolution and audio options |
| Video upscale | `topaz-video-upscale` | Explicit 1x/2x/4x enhancement | `video_url`, `upscale_factor` |
| Video to audio | `mmaudio-v2-video-to-video` | Sound synchronized to video motion | `video_url`, `prompt`, `duration` |
| Text to audio | `mmaudio-v2-text-to-audio` | Standalone effects and ambience | `prompt`, `duration` |

Use the [live Video Upscaler page](https://muapi.ai/video-upscaler) for current resolution/pricing details and the [Video to Audio page](https://muapi.ai/video-to-audio) for MMAudio workflow guidance.

## Quick start with curl

Upscale a video:

```bash
export MUAPI_API_KEY="your_key"
export VIDEO_URL="https://example.com/source-video.mp4"

curl -X POST "https://api.muapi.ai/api/v1/ai-video-upscaler" \
  -H "x-api-key: $MUAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"video_url\":\"$VIDEO_URL\",\"resolution\":\"1080p\",\"copy_audio\":true}"
```

Generate video-synchronized audio:

```bash
curl -X POST "https://api.muapi.ai/api/v1/mmaudio-v2-video-to-video" \
  -H "x-api-key: $MUAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"video_url\":\"$VIDEO_URL\",\"prompt\":\"cinematic footsteps, cloth movement, subtle room ambience\",\"duration\":8}"
```

Poll the returned request identifier:

```bash
export REQUEST_ID="id_from_the_submission_response"
curl "https://api.muapi.ai/api/v1/predictions/$REQUEST_ID/result" \
  -H "x-api-key: $MUAPI_API_KEY"
```

See [`examples/quickstart.py`](examples/quickstart.py) for the complete Python polling loop.

## Production notes

- Select a target resolution that matches the source and delivery channel; upscaling cannot recover information that is absent from a heavily compressed source.
- Preserve audio only when the source and output container support it; validate the final media with your own pipeline.
- Use `mmaudio-v2-video-to-video` when timing should follow the video and `mmaudio-v2-text-to-audio` for a standalone effect.
- Keep prompts specific about environment, perspective, and material sounds; persist the result URL after completion.
- Retry transport failures with bounded backoff and avoid duplicate submissions while a request status is unknown.

## Troubleshooting

| Problem | Check |
|---|---|
| Upscaler rejects the video | URL reachability, codec/container, duration, and supported resolution. |
| Audio is out of sync | Use the video-to-video MMAudio endpoint and match `duration` to the source segment. |
| Output has no source audio | Check the endpoint’s audio-copy option and final container behavior. |
| Generated sound is generic | Describe the event, material, space, distance, and desired intensity in the prompt. |

## License

Documentation and examples are MIT licensed. Source media, generated audio/video, and model-provider usage remain subject to applicable terms.
