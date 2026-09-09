# Language Support

## How the language is resolved

1. `--language` wins if given.
2. Otherwise the deck name is read. A deck called "French", "Deutsch" or
   "Français" is recognised, and sub-deck notation works: `Language::French::B2`
   resolves to French.
3. If neither works, the run stops and tells you what to do.

```bash
tango languages
```

That lists every code, and it is the authority rather than this page.

## What "supported" means

**24 languages have a spaCy model and can produce cards**: Catalan, Chinese,
Croatian, Danish, Dutch, English, Finnish, French, German, Greek, Italian,
Japanese, Korean, Lithuanian, Macedonian, Norwegian, Polish, Portuguese,
Romanian, Russian, Slovenian, Spanish, Swedish and Ukrainian.

Around 217 name variants are recognised in deck names, across many spellings and
languages.

About 20 more languages are recognised by name but have no model, so naming one
in a deck fails at run time with an explanation rather than silently producing
nothing. `tango languages` lists those separately.

## Install a model

```bash
tango install-model fr
```

One per language you use. French resolves to the medium model deliberately.

## Definitions in another language

```bash
tango run <video-id> --deck "French" --language fr --def-lang en
```

`--def-lang` is a flag. There is no `DEF_LANG` setting, despite what this page
used to say.

Examples, synonyms, antonyms, IPA and pronunciation stay in the transcript
language regardless. Only the definition and its part-of-speech label change.

## Non-English definitions need the offline index

No online source has usable non-English dictionary data. Without the index, every
non-English card reads "No definition found".

```bash
tango build-dictionary fr
```

Large one-time download per language, then it works offline. `tango doctor` shows
which languages you have built.

## Coverage

Measured over real decks: definitions and examples around 90% for French and
German with the index built. English is the odd one out, because it is served by
Merriam-Webster and dictionaryapi.dev rather than the index.

Antonyms are the weakest field everywhere and have an optional offline source of
their own:

```bash
tango build-antonyms
```

One file for all languages, 498 MB streamed and 4.3 MB stored. It took a real
French deck from 19.7% to 34.8%.
