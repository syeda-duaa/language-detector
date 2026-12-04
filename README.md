# Language Detector

Detects the language of a piece of text. A small NLP utility exercise.

> **Status:** the README describes the intended program; the detector code itself is not in this repository yet — only the README is committed. I'm leaving this note here rather than letting the README imply a working tool that isn't there.

## Intended behaviour

Given a string, return the most likely language. The standard approach is character n-gram profiles — short sequences of characters behave differently per language, and comparing profile distance is what libraries like `langdetect` and `langid` do under the hood.

## If you want to run something like this now

```python
# langdetect — port of Google's language-detection library
pip install langdetect
```

```python
from langdetect import detect, detect_langs

detect("This is an English sentence.")          # 'en'
detect_langs("Je suis très heureux aujourd'hui") # [fr:0.99, ...]
```

**A caveat worth knowing before you rely on it:** these detectors are unreliable on short inputs. "Hello" could be several languages. Confidence scores matter more than the label for anything under a sentence or two.

## Planned implementation

1. Build character n-gram frequency profiles from labelled sample text per language
2. Score new text by rank-distance against each profile (Cavnar & Trenkle's method)
3. Return the best match with a confidence score
4. Handle short-input ambiguity explicitly instead of silently guessing

I'll commit the implementation when it is tested. Until then this repository is honest about being a stub.

## Author

[Syeda Dua Bukhari](https://github.com/syeda-duaa) — [portfolio](https://syeda-duaa.github.io)
