<h1 align="center">🎞️ Verticals - AI YouTube Shorts on Autopilot</h1>

<p align="center"><b>One command. One topic. One ready-to-upload Short.</b></p>

<p align="center"><img src="assets/readme/hero.png" width="900" alt="The terminal listing the niche profiles Verticals ships with"></p>

<p align="center"><a href="https://github.com/03shraddha/reel-generator"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/reel-generator?logo=github&label=stars"></a></p>
<p align="center">Works with<br><a href="https://github.com/anthropics/claude-code"><img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-1e1b4b?logo=claude&logoColor=white"></a></p>

## Features

Verticals makes a finished vertical video from one topic. The pipeline does everything else automatically.

<p align="center">⚡<br><b>Topic in, video out</b><br>Script, b-roll, voiceover, captions and music come out of one run.</p>

<p align="center">🎯<br><b>Fits your niche</b><br>Pick from 16 niche profiles, from tech and gaming to cooking and true crime.</p>

<p align="center">🛟<br><b>Keeps going</b><br>Every stage has a fallback. If one provider fails, the next one kicks in automatically.</p>

<p align="center">💾<br><b>Resume where it stopped</b><br>If a stage fails, you can resume from exactly where it stopped without paying for the earlier stages again.</p>

<p align="center">🔍<br><b>Topics found for you</b><br>No topic idea? Let the pipeline find one.</p>

<p align="center">💸<br><b>From $0.00 a video</b><br>A video costs between $0.00 and about $0.06, depending on the providers you pick.</p>

## What It Does

| Stage | What Happens | Who Does It (in order of priority) |
|-------|-------------|-------------------------------------|
| Script | LLM writes a 60-90s hook-driven voiceover script | Claude -> OpenAI -> Gemini -> Ollama |
| B-roll | Generates real video clips or AI images per scene | fal.ai Kling 1.6 (video) -> GPT-Image-1 -> solid color |
| Voiceover | Converts script to speech | Sarvam -> ElevenLabs -> Cartesia -> Edge TTS -> say |
| Captions | Word-level timestamps, animated subtitles burned in | Deepgram Nova-3 -> OpenAI Whisper |
| Music | Picks a mood-matched track and auto-ducks under voice | Local tracks |
| Assembly | FFmpeg combines everything with Ken Burns zoom/pan effects | FFmpeg |

Every stage has a fallback. If one provider fails, the next one kicks in automatically.

## Fit

Use it when:

- You have a topic and want a finished vertical video with voice, captions and music.
- You make videos for a niche such as tech, gaming or finance.

Look elsewhere when:

- You want a web page to click through: [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) ships a WebUI.
- You want the video posted for you: this pipeline saves each video on your computer and uploads nothing.

You need Python 3.10 or newer, and at least one LLM API key or Ollama running locally. You also need ffmpeg on your PATH. Download it from [ffmpeg.org](https://ffmpeg.org/download.html).

Install it by cloning the repository, installing the packages from its requirements file, and adding your keys to a .env file. [CONTRIBUTING](.github/CONTRIBUTING.md) has the commands.

## How it compares

| | [03shraddha/reel-generator](https://github.com/03shraddha/reel-generator) | [rushindrasinha/youtube-shorts-pipeline](https://github.com/rushindrasinha/youtube-shorts-pipeline) | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) |
|---|---|---|---|
| Installation | Git clone | Git clone | pip |
| Interface | CLI | CLI | WebUI |
| Free voice | ✅ | ✅ | ✅ |
| Local model | ✅ | ✅ | ✅ |
| Upload to YouTube | ❌ | ✅ | ✅ |

## Security and limits

Keys live in a .env file in the project folder, or in a config file in your home folder that only you can read. Never commit your `.env` file. It is already in `.gitignore`.

- ❌ uploads a video: it saves each one on your computer.
- ❌ updates itself
- ❌ sends telemetry

By default the run command shows the script and waits for Enter before it spends money on video. To skip that step, use the draft command and then the produce command.
