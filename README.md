# RAKEkeywords

<!-- agent-hint
covers: what the library does, how to install it and a first run
source: RAKEkeywords/__init__.py, pyproject.toml
generated: no
verify: python -c 'import re,subprocess as s,sys;b=re.findall(r"```python\n(.*?)```\n\n```text\n(.*?)```",open(sys.argv[1]).read(),re.S);sys.exit(not b or any(s.run([sys.executable,"-c",k],capture_output=True,text=True).stdout!=o for k,o in b))' README.md
see: docs/index.md
-->

RAKEkeywords finds the keywords of a text with RAKE (Rapid Automatic Keyword Extraction).
It splits the text at stopwords and punctuation, then scores each phrase that is left.
It has stopword lists for many languages and needs no model and no training.

## Install

```bash
uv pip install --prerelease=allow RAKEkeywords
```

## Quickstart

```python
from RAKEkeywords import Rake

rake = Rake()
text = ("Mycroft is a free and open-source voice assistant for Linux-based "
        "operating systems that uses a natural language user interface")

for phrase, score in rake.extract_keywords(text):
    print(f"{score:4}  {phrase}")
```

```text
16.0  natural language user interface
 9.0  open-source voice assistant
 9.0  linux-based operating systems
 1.0  mycroft
```

The result is a list of `(phrase, score)` pairs, with the highest score first.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Extract keywords](docs/keywords.md) | Languages, custom stopword lists, the score formula and the limits. |
| [OVOS plugin](docs/opm.md) | The keyword extractor plugin for OVOS Plugin Manager. |

## License

[MIT](LICENSE.md). The stopword lists come from [stopwords-iso](https://github.com/stopwords-iso/stopwords-iso).

## References

Rose, S., Engel, D., Cramer, N. and Cowley, W. (2010). Automatic Keyword Extraction from Individual Documents.
In *Text Mining: Applications and Theory*. Wiley. [doi:10.1002/9780470689646.ch1](https://doi.org/10.1002/9780470689646.ch1)
