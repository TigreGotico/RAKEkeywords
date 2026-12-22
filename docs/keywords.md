# Extract keywords

<!-- agent-hint
covers: how to extract keywords, pick a language or a stopword list, and read the score
source: RAKEkeywords/__init__.py:Rake, RAKEkeywords/stopwrds.py
generated: no
verify: python -c 'import re,subprocess as s,sys;b=re.findall(r"```python\n(.*?)```\n\n```text\n(.*?)```",open(sys.argv[1]).read(),re.S);sys.exit(not b or any(s.run([sys.executable,"-c",k],capture_output=True,text=True).stdout!=o for k,o in b))' docs/keywords.md
see: opm.md
-->

This page shows how to select the stopwords that `Rake` uses, and how `Rake` scores a phrase.

## Select a language

Give a language code to `Rake`. The default is `en`. A code with a region, such as `pt-BR`, uses the list of its base language.

```python
from RAKEkeywords import Rake

rake = Rake(lang="pt-BR")
print(rake.extract_keywords("O gato preto dorme no sofá da sala."))
```

```text
[('gato preto dorme', 9.0), ('sofá', 1.0), ('sala', 1.0)]
```

To print the codes that have a list:

```python
from RAKEkeywords import stopwrds

print(len(stopwrds.langs()))
print(*sorted(stopwrds.langs()))
```

```text
58
af ar bg bn br ca cs da de el en eo es et eu fa fi fr ga gl gu ha he hi hr hu hy id it ja ko ku la lt lv mr ms nl no pl pt ro ru sk sl so st sv sw th tl tr uk ur vi yo zh zu
```

A code with no list raises `ValueError`.

## Use your own stopword list

Give `stop_words_path` to replace the built-in list. The file holds one or more words on each line.
`Rake` ignores a line that starts with `#`. It reads the file with the default encoding of the system.
`Rake` puts each word into a regular expression without escape.
The file must hold one word or more. An empty list makes `Rake` split the text into single characters.
The `examples/stopwords` folder of the repository has lists for English and Portuguese.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from RAKEkeywords import Rake

with TemporaryDirectory() as folder:
    stoplist = Path(folder) / "stop.txt"
    stoplist.write_text("# my list\nis a and for that uses\n")
    rake = Rake(stop_words_path=str(stoplist))

print(rake.extract_keywords("Mycroft is a free and open-source voice assistant for Linux"))
```

```text
[('open-source voice assistant', 9.0), ('mycroft', 1.0), ('free', 1.0), ('linux', 1.0)]
```

## How the score works

1. `Rake` splits the text into sentences at punctuation.
2. It splits each sentence at stopwords. Each part is a candidate phrase, in lower case.
3. For each word, it divides the degree of the word by the frequency of the word.
   The degree counts the words of each phrase that holds the word.
4. The score of a phrase is the sum of the scores of its words. A number adds nothing.

A long phrase of rare words gets a high score. The same phrase appears one time in the result.
`stopwrds.stopwords()` also accepts a list of codes and returns the union of their lists.

## Limits

- The word splitter of the score step knows only ASCII letters, digits, `_`, `+`, `-` and `/`.
  It cuts `república` into `rep` and `blica`. Scores for text with accents or with a non-Latin script are not reliable.
- `Rake("ko")` raises a regular expression error, because the Korean list holds a parenthesis.
- A stopword list decides the result. In the English list, `free` is a stopword.

## References

Rose, S., Engel, D., Cramer, N. and Cowley, W. (2010). Automatic Keyword Extraction from Individual Documents.
In *Text Mining: Applications and Theory*. Wiley. [doi:10.1002/9780470689646.ch1](https://doi.org/10.1002/9780470689646.ch1)

---
[Home](index.md) · [OVOS plugin →](opm.md)
