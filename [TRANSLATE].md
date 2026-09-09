# Translation Mode

## What it does

By default everything comes in the language of the video: a French video gives
French definitions, examples and synonyms.

Translation mode gives you the definition in a different language while keeping
everything that describes the word in the original. The common case is studying
French with English explanations: the French word, a French example sentence, and
an English definition.

## How to enable it

```bash
tango run <video-id> --deck "French" --language fr --def-lang en
```

`--def-lang` is a flag. There is no `DEF_LANG` environment setting, and there is
no `LANGUAGE` setting either; earlier versions of this page said otherwise.

## What changes on the card

With `--def-lang en` on a French video:

- **Definition**: English
- **Class**: the part-of-speech label, in English, because it labels the
  definition rather than the word
- Everything else stays French: both example sentences, the sentence from the
  video, synonyms, antonyms, IPA and the pronunciation audio

That split is deliberate and enforced by tests. A pronunciation belonging to a
different word is worse than none.

## Sources, in order

1. Whatever is in `LIBRETRANSLATE_MIRRORS`, including your own local server.
   Empty by default.
2. A locally installed argostranslate model.

Both public mirrors this project used to ship are gone: one no longer resolves
and the other redirects to a commercial service needing a key. Probing them cost
a timeout on every run and never produced a translation, so the list is empty
now and translation goes straight to local models.

If neither is available you get one prompt with three options: download the model
now, continue without translation and take native definitions instead, or exit.

## Installing a local model

```bash
pip install "tango-anki[translation]"
tango install-translation fr:en
```

Each pair is about 150 MB, downloaded once.

## Running your own server

```bash
pip install "tango-anki[translation,translation-server]"
```

Then point at it:

```
LIBRETRANSLATE_MIRRORS=http://localhost:5000
```

The server is a separate extra because it is not free: it pulls 134 MB across 36
packages, PyMuPDF and lxml among them, for converting documents Tango does not
read. Translation itself never needs it.

That split landed after v0.11.0 was published, so on the released package the
extra does not exist yet and `[translation]` still installs the server. It
arrives in v0.12.0.

## Disk cost

argostranslate pulls PyTorch. **The CPU build is 725 MB.** A plain
`pip install torch` fetches the CUDA build instead, which adds roughly 3.7 GB of
GPU runtime that is useless without a GPU. Install through `make translate-setup`
in a clone, which takes torch from PyTorch's CPU index first, or point pip at
that index yourself.

This page said "approximately 1.5GB" for a long time. That figure was never
measured and was wrong in both directions depending on which build you got.

## Speed

The first word of a pair takes 10 to 60 seconds on CPU while the model and its
sentence-boundary data load. That load has its own budget. After it, words are
much faster. There is a 15-second per-word limit; a word that exceeds it gets a
card without a translated definition rather than stalling the whole run.
