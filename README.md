# dotenvpick

Select and group values from multiple dotenv files.

`dotenvpick` is a small stdlib-only package and CLI for validating dotenv source maps, extracting
selected keys from multiple `.env` files, checking required fields, and masking values for GitHub
Actions outputs. Reading dotenv files requires `bash`.

## Installation

```bash
pip install dotenvpick
```

`dotenvpick` requires Python 3.13 or newer.

## Sources format

`prepare` and `load` accept `--sources` as a JSON object mapping each source name to a relative
dotenv file path and a nonempty list of variable names:

```json
{
  "app": { "file": "prod/app.env", "keys": ["API_URL", "API_TOKEN"] },
  "db": { "file": "prod/db.env", "keys": ["DB_HOST", "DB_PASSWORD"] }
}
```

- Source names must match `[A-Za-z_][A-Za-z0-9_-]*`.
- File paths must be relative to the repository or `--root` directory (no absolute paths or `..`).
- Keys must be unique valid variable names (`[A-Za-z_][A-Za-z0-9_]*`) per source.

## CLI

### `prepare`

Validate `--sources` and print deduplicated sparse-checkout paths (one per line, prefixed with `/`):

```bash
dotenvpick prepare --sources '{"app":{"file":"prod/app.env","keys":["API_URL"]}}'
# /prod/app.env
```

### `load`

Read the requested keys from each file under `--root` (defaults to `.`) and print compact grouped
JSON:

```bash
dotenvpick load \
  --sources '{"app":{"file":"prod/app.env","keys":["API_URL","API_TOKEN"]}}' \
  --root /path/to/env-repo
# {"app":{"API_URL":"https://example.com","API_TOKEN":"secret"}}
```

### `gh-mask`

Read grouped JSON from `stdin`, register GitHub Actions log masks (`::add-mask::`) for the full
payload and every sensitive value, and append `values=<json>` to `--output`:

```bash
dotenvpick load --sources "$SOURCES" --root "$ENV_DIR" |
  dotenvpick gh-mask --visible '["app.API_URL"]' --output "$GITHUB_OUTPUT"
```

Fields listed in `--visible` (as `SOURCE.KEY`) remain unmasked in logs; all other nonempty values
and the complete JSON payload are masked before the output file is written.

### `check`

Inspect `SOURCE.KEY` fields stored in an environment variable containing grouped JSON.

Check whether each field exists and is nonempty (exits with status `1` if any field is missing or
empty):

```bash
dotenvpick check exist --env ENV_VALUES app.API_URL app.API_TOKEN
# app.API_URL=true
# app.API_TOKEN=true
```

Verify all requested fields exist and are nonempty, then print their values:

```bash
dotenvpick check value --env ENV_VALUES app.API_URL
# app.API_URL=https://example.com
```

## Python API

```python
from pathlib import Path

from dotenvpick.check import exist, value
from dotenvpick.gh_mask import mask
from dotenvpick.loader import load, prepare

sources = {"app": {"file": "prod/app.env", "keys": ["API_URL", "API_TOKEN"]}}
files = prepare(sources)
values = load(sources, root=Path("."))
present = exist(values, ["app.API_URL"])
selected = value(values, ["app.API_URL"])
```
