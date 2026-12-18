# Contributing

This page holds the commands, the setup and the map of the code. The [README](../README.md) says what Verticals does and who it is for.

## Set up

Step 1 - Install

```bash
git clone https://github.com/03shraddha/reel-generator.git
cd reel-generator
pip install -r requirements.txt
```

You also need ffmpeg on your PATH. Download it from [ffmpeg.org](https://ffmpeg.org/download.html).

Step 2 - Add API Keys

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=           # required - images + script + captions
ANTHROPIC_API_KEY=        # optional - better scripts with Claude
ELEVENLABS_API_KEY=       # optional - premium voice
SARVAM_API_KEY=           # optional - Indian language voices
EXA_API_KEY=              # optional - trending topic discovery
```

The pipeline auto-loads `.env` at startup. No extra setup needed.

> Never commit your `.env` file. It is already in `.gitignore`.

The full key list is in [providers](../docs/providers.md).

Step 3 - Make a Video

```bash
# Full pipeline: script + video
python -m verticals run --news "your topic here" --niche tech

# Just write the script (dry run, no video)
python -m verticals draft --news "your topic here" --niche tech

# Produce video from a saved draft
python -m verticals produce --draft ~/.verticals/drafts/<id>.json
```

Run it for free using Gemini + Edge TTS (no images but zero cost):

```bash
python -m verticals run --news "your topic" --niche general --provider gemini --voice edge
```

## Try the pipeline without a key

The niche list needs no key. It needs a file at `~/.verticals/config.json`, because the CLI starts its setup wizard when that file is missing.

```bash
python -m verticals niches
```

## Run the tests

The tests use pytest, which the dev extra in `pyproject.toml` lists. Run them from the project root.

```bash
pytest
```

## How the pieces fit

The command line in `verticals/__main__.py` runs the stages in order. Each stage reads its settings from the niche profile and saves its result in the draft file, so a failed run can resume.

| Part | What it does |
|---|---|
| `verticals/__main__.py` | The command line: run, draft, produce, topics, niches. |
| `verticals/config.py` | Finds API keys, holds paths and video size, runs the first-run setup. |
| `verticals/niche.py` and `niches/` | Load the niche profiles, one YAML file each. |
| `verticals/research.py` | Searches DuckDuckGo for facts before the script is written. |
| `verticals/draft.py` and `verticals/llm.py` | Write the script and metadata through the chosen LLM. |
| `verticals/broll.py` | Makes the b-roll clips or images. |
| `verticals/tts.py` | Turns the script into a voiceover. |
| `verticals/captions.py` | Finds word timestamps and builds the subtitles. |
| `verticals/music.py` | Picks a track and ducks it under the voice. |
| `verticals/assemble.py` | Joins the pieces with ffmpeg. |
| `verticals/thumbnail.py` | Makes the thumbnail. |
| `verticals/state.py` and `verticals/retry.py` | Save progress in the draft file and retry failed calls. |
| `verticals/topics/` | Finds trending topics from several sources. |
| `references/` | Setup and troubleshooting notes. |

## Use it as a skill

`SKILL.md` at the root lists the commands and flags for Claude Code. Install it with `npx skills add 03shraddha/reel-generator -g`.

## More

- [Make a video](../docs/make-a-video.md)
- [Find topics](../docs/find-topics.md)
- [Resume a run](../docs/resume-a-run.md)
- [Commands](../docs/commands.md)
- [Providers](../docs/providers.md)

## Credits

Inspired by [youtube-shorts-pipeline](https://github.com/rushindrasinha/youtube-shorts-pipeline) by @rushindrasinha.

---

MIT License
