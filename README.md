# resibo-train

> QLoRA fine-tuning pipeline for [Resibo](https://github.com/jplaulau14/resibo-android) — the Gemma 4, on-device, offline fact-check Note generator.

This repo holds the training pipeline that produces the fine-tuned Gemma 4 1B (triage) and 4B (reasoner) adapters shipped with the Android app.

## What's here

- **Dataset recipes** — synthesis and curation scripts for the fine-tune mixture:
  - Calibrated abstention demonstrations
  - Tagalog / Cebuano / Taglish code-switch examples
  - Tool-call grounding traces (retriever, image provenance, reasoner)
  - PH fact-check archives (Tsek.ph · Vera Files · Rappler) reformatted for instruction-tuning
- **Training** — QLoRA fine-tunes via [Unsloth](https://github.com/unslothai/unsloth), tracked in W&B
- **Export** — adapter merge + quantization + LiteRT conversion for on-device deployment
- **Ablations** — base vs. fine-tuned comparisons run against [`resibo-eval`](https://github.com/jplaulau14/resibo-eval) to justify the fine-tune gain (Unsloth track requirement)

## Infra

- **Compute**: Vast.ai (primary) · Modal (backup) · Vertex AI (budgeted small experiments)
- **Weights**: Cloudflare R2 bucket `resibo-models` (public-read) + Hugging Face `jplaulau14/resibo-models`
- **Tracking**: W&B project `resibo`

## Related repos

- [`resibo-android`](https://github.com/jplaulau14/resibo-android) — the Android client
- [`resibo-eval`](https://github.com/jplaulau14/resibo-eval) — evaluation harness and PH-Hard eval set

## Status

🚧 Early scaffold for the [Gemma 4 Good Hackathon](https://kaggle.com) — deadline **May 18, 2026**.
