# ids-bot

Matrix bot (`ids_bot.py`, Python 3.11+ standard library only) that renders Ideographic Description Sequences posted in community chat rooms via [IDS Workshop](https://ids.mkpo.li) and annotates them with matching encoded Unicode characters and [Rare Character Compendium](https://rare.glyphatlas.org) records.

## Development

```sh
uv run pytest -q
```

## Deployment

Runs as `ids-bot.service` on `glyphatlas-matrix` from `/opt/ids-bot/ids_bot.py` with `/etc/ids-bot/token` and `/var/lib/ids-bot/`.
