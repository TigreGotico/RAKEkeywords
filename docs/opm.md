# OVOS plugin

<!-- agent-hint
covers: how to use RAKE as a keyword extractor plugin in OpenVoiceOS
source: RAKEkeywords/opm.py, pyproject.toml
generated: no
verify: python -c 'import re,subprocess as s,sys;b=re.findall(r"```python\n(.*?)```\n\n```text\n(.*?)```",open(sys.argv[1]).read(),re.S);sys.exit(not b or any(s.run([sys.executable,"-c",k],capture_output=True,text=True).stdout!=o for k,o in b))' docs/opm.md
see: keywords.md
-->

The package registers a keyword extractor for [OVOS Plugin Manager](https://github.com/OpenVoiceOS/ovos-plugin-manager).
Its entry point is `ovos-rake-keyword-extractor` in the `opm.keywords` group.

## Example

The plugin needs `ovos-plugin-manager`, which the package does not install.

```bash
uv pip install --prerelease=allow RAKEkeywords ovos-plugin-manager
```

```python
from RAKEkeywords.opm import RakeKeywordExtractor

plugin = RakeKeywordExtractor()
print(plugin.extract("a free and open-source voice assistant", lang="en-US"))
```

```text
{'open-source voice assistant': 9.0}
```

## Methods

| Method | Result |
| :--- | :--- |
| `extract(text, lang=None)` | A dictionary of phrase and score. |
| `get_extractor(lang=None)` | The `Rake` object for the language. The plugin keeps one for each code. |
| `supported_langs` | The set of base language codes that have a stopword list. |

With no `lang`, the plugin uses the `lang` key of its own configuration, `RakeKeywordExtractor({"lang": "pt-PT"})`.
Without that key, it uses the language of the active OVOS session.
A language with no list raises `ValueError`. The [limits](keywords.md#limits) of `Rake` apply.

---
[← Extract keywords](keywords.md) · [Home](index.md)
