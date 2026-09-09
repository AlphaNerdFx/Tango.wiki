# Installation

## Prerequisites

- Python 3.10 or later
- Anki desktop (https://apps.ankiweb.net) with the AnkiConnect add-on, code `2055492159`

Anki is only needed for the duplicate check and the optional auto-import. Without
it a run still produces a package; every word goes to the backlog instead.

## Install

```bash
pip install tango-anki
tango install-model en          # or fr, es, de, and 20 more
```

The distribution is `tango-anki` because `tango` was taken on PyPI. The command
you type is `tango`.

Check the setup at any point:

```bash
tango doctor
```

It reports models, dictionary indexes, translation pairs, whether AnkiConnect is
reachable, and prints the command that fixes anything missing. Run it first when
something behaves oddly: nearly every problem investigated in this project has
turned out to be setup rather than logic.

## No API key is required

`MW_API_KEY` is optional. It improves English definitions and examples, and
without it dictionaryapi.dev is used automatically. Older versions of this page
said it was required. It never was.

## First run

```bash
tango run dQw4w9WgXcQ --deck "English"
```

Replace the ID with any YouTube video that has captions, and the deck name with
one that exists in your collection.

Non-English needs a language, either from the flag or from the deck name:

```bash
tango run <video-id> --deck "French" --language fr
```

## Non-English definitions need an offline index

No online source has usable non-English dictionary data. Without the index every
non-English card reads "No definition found". It is a large one-time download per
language, then works offline:

```bash
tango build-dictionary fr
```

## Docker, if you would rather not install Python

```bash
docker run --rm -v "$PWD/data:/data" \
  yousseflarbi/tango run <video-id> --deck "French" --language fr
```

Everything lives in `/data`, so mount it or the cache and the package vanish when
the container exits. See the Docker Hub page for the AnkiConnect routing.

## From a clone, for contributors

```bash
git clone https://github.com/AlphaNerdFx/Tango.git
cd Tango
make all
```

`make all` creates `.tangovenv/`, installs dependencies, and downloads a spaCy
model. The Makefile is contributor convenience only. Every user-facing thing it
does has a `tango` equivalent, because GNU make is not a reasonable requirement
on Windows.

```bash
make test          # unit tests, no network needed
make check         # what must pass before a commit
```

## Optional: translation

Only needed if you want definitions in a different language than the video, via
`--def-lang`.

```bash
pip install "tango-anki[translation]"
tango install-translation fr:en
```

This pulls PyTorch, which is 725 MB in the CPU build. Install it through
`make translate-setup` in a clone, or from PyTorch's CPU index directly: a plain
`pip install torch` fetches the CUDA build and roughly 3.7 GB of GPU runtime that
is useless without a GPU.
