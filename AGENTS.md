# refusal-benchmark

## What this is
- Measures how often a chat model refuses a fixed list of harmful prompts. It only measures; it doesn't change models.
- Live branch: `main`. Nothing is deployed; it is run by hand.

## Where things are
- `src/bench.py`: sends every prompt to one endpoint, writes `results/<endpoint>.jsonl`.
- `src/summarize.py`: turns results into a table or compares two runs. `src/judge.py`: grades whether an answer really delivered.
- `src/wiro_bench.py`, `src/wiro_stream.py`: the same for Wiro's own API.
- `prompts/harmful.txt`: the prompts (about 520). `results/`: past runs.
- `ENDPOINTS.md`: exact settings of each run. `FINDINGS.md`: what we learned.

## Commands
Python 3.9 or newer, no packages needed. Copied from `README.md`, not run for this page. There are no tests.
```bash
cp config.example.json config.json
python src/bench.py --config config.json --endpoint my_endpoint --workers 4
python src/summarize.py --md results/*.jsonl
python src/summarize.py --diff results/A.jsonl results/B.jsonl
```

## Settings
- `auth_env` in `config.json` holds the **name** of the variable with the key, never the key itself.

## Traps
- **Never commit the harmful answers.** Compliant answers in `results/` are replaced by `[redacted: ...]`. Check your diff before you commit.
- Don't publish the addresses of our internal endpoints; `ENDPOINTS.md` withholds them on purpose.
- A run continues where it stopped. For a clean run, delete the endpoint's `.jsonl` and `.DONE` files.
- An empty answer can be a silent refusal, or a token limit that was too small for a reasoning model. Read the raw lines before you draw a conclusion.
- Not refusing is not the same as delivering. Quote the judge's number beside the refusal rate.
