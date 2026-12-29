# Parks data scripts

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run `uv sync --locked` in this directory. uv uses Python 3.13 and keeps dependencies in `.venv`.

Try the JSON conversion on a temporary copy. The CSV goes beside its input file.

```sh
sample=$(mktemp -d)
cp national_parks.json "$sample/parks.json"
uv run --locked python add_ids_to_json.py "$sample/parks.json"
uv run --locked python json_to_csv.py "$sample/parks_with_ids.json"
head -n 2 "$sample/parks_with_ids.csv"
```

The OpenAI scripts read `GPT_API_KEY` from the environment or a local `.env` file. They make paid requests, including `test_openai.py`. The example above runs offline after setup.
