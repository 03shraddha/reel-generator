# Find topics

No topic idea? Let the pipeline find one. The [README](../README.md) lists this as a feature. This page has the commands.

```bash
# Shows top 5 trending topics and lets you pick
python -m verticals run --niche tech --discover

# LLM picks the best one automatically
python -m verticals run --niche tech --discover --auto-pick

# Just browse topics without making a video
python -m verticals topics --niche tech --limit 10
```

## Sources

The topic engine reads these sources from `verticals/topics/`: Reddit, RSS feeds, Google Trends, NewsAPI, Exa, Twitter and TikTok. Reddit, RSS, Google Trends, NewsAPI and Exa are on by default. NewsAPI and Exa need a key. Turn a source on or off under `topic_sources` in `~/.verticals/config.json`.

`EXA_API_KEY` turns on web search for trending topics.
