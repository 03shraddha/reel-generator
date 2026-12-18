# Providers

This page holds the provider tables moved from the [README](../README.md): which key each provider needs, and what a video costs. The table of who runs each stage stays in the README under "What It Does".

## API Keys

| Key | Used For | Free Tier |
|-----|---------|-----------|
| `OPENAI_API_KEY` | Script (GPT-4.1) + images (GPT-Image-1, thumbnails GPT-Image-2) + captions (Whisper) | No - around $0.04/video |
| `ANTHROPIC_API_KEY` | Better quality scripts via Claude | No - around $0.02/video |
| `FAL_KEY` | Real video b-roll via fal.ai Kling 1.6 (text-to-video) | No - around $0.05/video |
| `ELEVENLABS_API_KEY` | Premium human-sounding voice | Optional |
| `SARVAM_API_KEY` | Indian language voices (Hindi etc.) | Free tier available |
| `DEEPGRAM_API_KEY` | Fast cloud captions via Deepgram Nova-3 (replaces local Whisper) | Free tier available |
| `CARTESIA_API_KEY` | Cartesia voice synthesis | Optional |
| `EXA_API_KEY` | Web search for trending topics | Free tier available |

Keys come from the environment or the `.env` file first, then from `~/.verticals/config.json`.

## Cost Per Video

| Setup | Cost |
|-------|------|
| Claude + GPT-Image-2 + Edge TTS | ~$0.06 |
| OpenAI only | ~$0.04 |
| Gemini + Edge TTS | $0.00 |
| Ollama (local) + Edge TTS | $0.00 |
