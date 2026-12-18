# Make a video

This guide takes one topic to one video. The [README](../README.md) says who the pipeline is for. [CONTRIBUTING](../.github/CONTRIBUTING.md) has the install steps.

## Full run

```bash
python -m verticals run --news "your topic here" --niche tech
```

The run writes a draft, shows you the title and script, and waits. Press Enter to produce the video, or Ctrl+C to cancel. The run prints the path of the finished video, which sits under `~/.verticals/media`.

## Two steps

Write the script first, read it, then produce the video from the saved draft.

```bash
python -m verticals draft --news "your topic here" --niche tech
python -m verticals produce --draft ~/.verticals/drafts/<id>.json
```

## Pick a niche

`python -m verticals niches` lists the profiles. A profile sets the script tone, the b-roll style, the voice, the captions and the music. To add one, copy a file in `niches/` and pass its name to `--niche`.

## Choose providers

Pass `--provider` for the script and `--voice` for the voiceover. Without them, the pipeline picks the first provider that has a key. [Providers](providers.md) lists the order for each stage.

## Run it for free

```bash
python -m verticals run --news "your topic" --niche general --provider gemini --voice edge
```

This setup makes no images and costs nothing.
