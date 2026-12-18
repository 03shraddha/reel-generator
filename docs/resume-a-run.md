# Resume a run

Each pipeline run saves a draft file in `~/.verticals/drafts/<id>.json`. If a stage fails, you can resume from exactly where it stopped without paying for the earlier stages again. See the [README](../README.md) for what this gives you.

```bash
# Resume a failed run from where it left off
python -m verticals produce --draft ~/.verticals/drafts/1234567890.json
```

The produce command skips every stage the draft marks as done. Add `--force` to redo all stages.
