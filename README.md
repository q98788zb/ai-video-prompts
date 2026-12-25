# AI Video Prompts

A curated collection of production-ready prompts and templates for AI image and video generation, with a focus on **character consistency** — keeping the same face, outfit, and identity across generated frames.

## Why this repo

Most AI video prompts fail on one thing: the character drifts. The face changes between shots, outfits mutate, and identity is lost. This collection is built around prompt structures that lock identity first, then describe scene, action, and camera.

## What's inside

- `templates/` — reusable prompt templates (character consistency, cinematic scenes, negative prompts)
- `examples/` — complete worked examples you can copy and adapt

## How to use

1. Pick a template that matches your shot.
2. Replace the bracketed placeholders with your character and scene details.
3. Always upload a clear reference photo of your character — prompts alone cannot lock identity.
4. Generate a still frame first, approve it, then use it as the first frame for video.

## Core principles

- **Identity first**: state character consistency as the highest priority, before style.
- **Still before motion**: approve a static frame before generating video from it.
- **One action per shot**: slow, single movements keep faces stable.
- **Negative prompts matter**: explicitly forbid face drift, outfit changes, and watermarks.

## Contributing

Issues and pull requests are welcome. If a template worked well for you, share the result and the exact prompt you used.

## License

MIT
