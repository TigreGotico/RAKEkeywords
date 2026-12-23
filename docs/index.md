# RAKEkeywords documentation

<!-- agent-hint
covers: a first run, the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u) && python -c 'import re,subprocess as s,sys;b=re.findall(r"```python\n(.*?)```\n\n```text\n(.*?)```",open(sys.argv[1]).read(),re.S);sys.exit(not b or any(s.run([sys.executable,"-c",k],capture_output=True,text=True).stdout!=o for k,o in b))' docs/index.md
see: ../README.md
-->

RAKEkeywords finds the keyword phrases of a text from stopwords and word counts, with no model.

## Quickstart

```bash
uv pip install --prerelease=allow RAKEkeywords
```

```python
from RAKEkeywords import Rake

print(Rake().extract_keywords("The quick brown fox jumps over the lazy dog."))
```

```text
[('quick brown fox jumps', 16.0), ('lazy dog', 4.0)]
```

## Pages

| Page | What you get there |
| :--- | :--- |
| [Extract keywords](keywords.md) | Languages, custom stopword lists, the score formula and the limits. |
| [OVOS plugin](opm.md) | The keyword extractor plugin for OVOS Plugin Manager. |
