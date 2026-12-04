# Language Detector

Detects the language of a piece of text. A small NLP utility exercise.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="status" src="https://img.shields.io/badge/status-readme%20only-e0a12e?style=flat-square">
  <a href="https://github.com/syeda-duaa/language-detector/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green?style=flat-square"></a>
</p>

> **Status: readme only.** The detector code is not in this repository — only the README is committed. I'm stating that here rather than letting the badge and the README imply a working tool that isn't there.

## How language detection actually works

The standard approach is **character n-gram profiles**. Short sequences of characters behave differently per language, and comparing a text's profile against per-language reference profiles gives a distance, which ranks candidates.

```mermaid
flowchart TD
  T[Input text] --> N[Extract character trigrams<br/>e.g. 'the', 'he ', 'e q']
  N --> P[Build frequency profile<br/>rank trigrams by count]
  P --> C[Compare against reference<br/>profiles per language]
  C --> D[Rank-distance<br/>Cavnar and Trenkle method]
  D --> O[Best match<br/>plus confidence]

  subgraph hard["Where it breaks"]
    direction TB
    S1[Short input: 'hello'] --> S2[Could be several languages]
    S2 --> S3[Confidence matters more<br/>than the label]
  end

  style O fill:#0f766e,color:#fff
  style S3 fill:#9a3412,color:#fff
```

This is the method used by `langdetect` (a port of Google's language-detection library) and `langid`.

## If you want to run something like this now

```bash
pip install langdetect
```

```python
from langdetect import detect, detect_langs

detect("This is an English sentence.")           # 'en'
detect_langs("Je suis très heureux aujourd'hui") # [fr:0.99, ...]
```

**A caveat worth knowing before you rely on it:** these detectors are unreliable on short inputs. "Hello" could be several languages. Confidence scores matter more than the label for anything under a sentence or two. Non-determinism is also real — `langdetect` can return different results across runs unless you seed it.

## Planned implementation

1. Build character n-gram frequency profiles from labelled sample text per language
2. Score new text by rank-distance against each profile (Cavnar & Trenkle, 1994)
3. Return the best match with a confidence score
4. Handle short-input ambiguity explicitly instead of silently guessing

I'll commit the implementation when it is tested. Until then this repository is honest about being a stub.

## Author

[Syeda Dua Bukhari](https://github.com/syeda-duaa) — [portfolio](https://syeda-duaa.github.io) · [LinkedIn](https://www.linkedin.com/in/syeda-duaa-bukhari-783911352/)
