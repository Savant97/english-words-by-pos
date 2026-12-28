# Words by Part of Speech

Standalone copy of the claude.ai artifact https://claude.ai/artifact/9BVgMrwpM9VVRr7V9Yjsma
(v3.25), kept here so the microphone features can run outside the artifact frame.

English words A1 to C2 plus a specialist level, for Spanish speakers, grouped by part of speech.

## Run

Live: https://savant97.github.io/english-words-by-pos/ (GitHub Pages, https, so the mic works on phones too).

Locally:

```bash
python -m http.server 8000            # or: npx serve .
```

Open http://localhost:8000 in Chrome or Edge and allow the microphone.
Opening `index.html` straight from disk (`file://`) may block the mic.

## Differences from the claude.ai page

- Progress lives in each browser's local storage, so it does not carry over from claude.ai.
- Saving a CSV file needs claude.ai; here, use **Copy CSV** in the export panel.

## Source of truth

The artifact is still edited on claude.ai. Before changing this copy, re-download the live
version and diff, so neither side loses edits.

## Word sources

The page draws on third-party word lists; the version notes at the top of `index.html` name them.
Their licences have not been checked.
