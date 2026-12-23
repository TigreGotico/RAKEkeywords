# RAKEkeywords

Keyword extraction with the RAKE algorithm, and an OVOS Plugin Manager keyword extractor.

## Map

| Path | Content |
| :--- | :--- |
| `RAKEkeywords/__init__.py` | `Rake` class. |
| `RAKEkeywords/stopwrds.py` | Loader for `stopwords-iso.json`. |
| `RAKEkeywords/opm.py` | `RakeKeywordExtractor` plugin. |
| `RAKEkeywords/version.py` | Version. The release workflow writes it. |
| `examples/` | Runnable scripts and stopword lists. |
| `test/` | Pytest tests. |
| `docs/` | User documentation. |

## Setup and test

```bash
uv venv
uv pip install --prerelease=allow -e ".[test]"
.venv/bin/pytest test
```

## Rules

- Branch from `dev` and open the pull request against `dev`.
- Do not edit `RAKEkeywords/version.py` or `CHANGELOG.md`.
- `ovos-plugin-manager` is a test dependency only. `import RAKEkeywords` must work without it.
- Each `python` block in the docs that a `text` block follows is run by the `verify` command of its page.
