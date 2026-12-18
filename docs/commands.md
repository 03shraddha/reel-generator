# Commands

All commands run as `python -m verticals <command>`. The first run starts a setup wizard when `~/.verticals/config.json` does not exist. See the [README](../README.md) for what the pipeline does.

| Command | What it does |
|---|---|
| `run` | Writes a draft, asks you to confirm, then produces the video. |
| `draft` | Writes the script and metadata, and saves the draft. |
| `produce` | Makes the video from a saved draft. |
| `topics` | Lists trending topics. |
| `niches` | Lists the niche profiles. |

The global flag `--verbose` or `-v` turns on debug logging.

## run

| Flag | Meaning |
|---|---|
| `--news` | The topic or headline. Required unless you pass `--discover`. |
| `--niche` | The niche profile. Default: general. |
| `--platform` | One of shorts, reels, tiktok, all. Default: shorts. |
| `--provider` | The LLM: claude, gemini, openai, ollama. |
| `--voice` | The voiceover: edge, elevenlabs, say. |
| `--lang` | One of en, hi, es, pt, de, fr, ja, ko. Default: en. |
| `--dry-run` | Writes the draft and stops. |
| `--context` | Channel context passed to the script writer. |
| `--discover` | Finds trending topics and lets you pick one. |
| `--auto-pick` | Lets the LLM pick the topic. |

## draft

Takes `--news`, `--context`, `--niche`, `--platform`, `--provider`, `--discover`, `--auto-pick` and `--dry-run`, with the same meaning as for run.

## produce

| Flag | Meaning |
|---|---|
| `--draft` | The saved draft file. Required. |
| `--lang` | One of en, hi, es, pt, de, fr, ja, ko. Default: en. |
| `--voice` | The voiceover: edge, elevenlabs, say. |
| `--script` | Replaces the script text. |
| `--force` | Redoes all stages. |

## topics

| Flag | Meaning |
|---|---|
| `--niche` | The niche profile. Default: general. |
| `--limit` | The most topics to show. Default: 15. |

## niches

Takes no flags. It prints each profile name, its display name and a short description.

## Examples

```bash
python -m verticals run --news "Apple CEO Tim Cook steps down" --niche tech
python -m verticals run --discover --auto-pick --niche gaming
python -m verticals draft --news "headline" --niche finance --provider gemini
python -m verticals produce --draft <path> --voice edge
python -m verticals topics --niche tech --limit 20
python -m verticals niches
```
