# FAQ

## Why Anki?

Its spaced repetition algorithm is the most studied one in language learning, the
`.apkg` format is open so your cards are portable, and AnkiConnect gives a local
API so automation needs no scraping. Other platforms are out of scope for v1.0.0
and are a separate project rather than a later version of this one.

## Do I need a Merriam-Webster API key?

No. It improves English definitions and examples. Without it dictionaryapi.dev is
used automatically. This wiki claimed it was required for a long time; it never
was.

## Why does it take so long?

Mostly the definition phase, and mostly on a cold cache. Definitions are fetched
concurrently through a bounded thread pool, not one at a time with a fixed delay,
which is what this page used to describe. Everything fetched is cached in
`pipeline.db` permanently, so a second run over similar content is much faster.

A long run prints per-phase timing, so you can see where it actually went.

## Why is my deck not recognised by name?

The matcher checks the deck name against about 217 name variants. If your deck
name contains no recognisable language name, pass `--language fr` instead, or
rename the deck.

```bash
tango languages
```

## Can I reprocess a video?

Yes:

```bash
tango run <video-id> --deck "French" --force
```

Without it the run stops, because it records which videos are done so you do not
get duplicate cards. This page used to say a `--force` flag was planned. It
shipped.

## Can I use it offline?

Partly. Fetching the transcript needs YouTube. After that: definitions come from
the offline index for non-English, cached definitions need nothing, and
translation works offline with a local model. English definitions still need the
network unless they are already cached.

## What happens to words with no definition?

You get a card anyway: the word, and the sentence from the video where it
appeared. Tagged `no-definition` so you can filter them in Anki. They can carry a
picture too, which is where one helps most.

## Why are proper nouns excluded?

Names of people and places rarely appear in dictionaries and produce cards like
"Paris: a city in France", which is noise rather than vocabulary. spaCy tags them
and they are filtered out.

## Why do some cards have no picture?

Pictures are off unless you pass `--images`, and even then they go only on
concrete nouns. A word is resolved to a Wikidata concept and refused if the
concept is abstract, or if the available picture describes a different sense than
the card's definition. Coverage is 45.9% of nouns.

## Why are antonyms often thin?

Free dictionary sources rarely carry them. There is an optional offline source
that helps:

```bash
tango build-antonyms
```

498 MB streamed, 4.3 MB stored, one file for every language. It took a real
French deck from 19.7% to 34.8%.

## Something is behaving oddly

```bash
tango doctor
```

Nearly every problem investigated in this project has been setup rather than
logic, and almost none of it was visible from the failure itself.
