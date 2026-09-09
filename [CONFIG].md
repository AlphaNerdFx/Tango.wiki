# Configuration

Every setting is optional. All of them have working defaults, and Tango runs with
no `.env` file at all.

Settings go in a `.env` file in the project root. Copy the template and edit what
you need:

```bash
cp .env.example .env
```

`.env.example` is the authority, not this page: it lists every setting the code
reads, with the reasoning next to each one, and a test fails if a live setting is
missing from it. This page is the short version.

## A blank value means "use the default"

`KEY=` with nothing after it is read as unset. Leaving a key blank is safe and is
how the template ships most of them.

A value that is set but is not a number does not silently disappear either: the
default is used and `tango doctor` tells you which line to fix.

## The ones worth knowing about

`MW_API_KEY` — Merriam-Webster key. **Optional.** It improves English definitions
and examples. Without it dictionaryapi.dev is used automatically. Free key at
https://dictionaryapi.com/register/index.htm.

`ANKI_HOST` — Where AnkiConnect is listening. Default `http://localhost:8765`,
which is correct on macOS, native Linux, native Windows, and WSL2 with mirrored
networking. **WSL users do not need to set this**: a refused connection is
retried once against the Windows host automatically. Setting it is treated as a
deliberate choice and is never second-guessed, so setting it turns that fallback
off.

`ANKI_IMPORT_TIMEOUT` — Seconds to wait for Anki to finish an import. Default
300, and generously so: Anki writes every note and rebuilds indexes before it
answers, and how long that takes scales with your whole collection, not the
package.

`IMAGES_ENABLED` — Put a picture on cards for concrete nouns. Default off. Prefer
`tango run <id> --images` for a single run; this sets the default for every run,
and `--no-images` still overrides it. A picture roughly doubles the size of a
deck that already carries audio.

`DICT_DIR`, `MEDIA_DIR`, `IMAGE_DIR`, `DB_PATH`, `OUTPUT_DIR`, `REVIEW_FILE` —
Where things are kept. A relative path is resolved against the project root, not
your working directory, so running from elsewhere does not silently create a
second empty database.

`PROXY_HTTP_URL` and `PROXY_HTTPS_URL` — Your own proxy, only if YouTube starts
rate-limiting you. Prefer these over the Webshare pair.

`WEBSHARE_USERNAME` and `WEBSHARE_PASSWORD` — Webshare specifically. Listed
second on purpose: the free tier was measured making extraction *worse*, with
repeated 429s through it and success without it.

`LIBRETRANSLATE_MIRRORS` — Comma-separated LibreTranslate servers to try before
falling back to local argostranslate models. Your own local server goes here:
`LIBRETRANSLATE_MIRRORS=http://localhost:5000`.

`TANGO_DEBUG` — Set it to get a full traceback instead of a one-line message.

`NO_COLOR` — Set it to anything, including empty, and output carries no ANSI
colour. `FORCE_COLOR` set to a non-empty value turns colour on where it would
otherwise be off, which is what CI usually wants. Neither is needed normally:
colour follows whether the stream is a terminal, so redirecting to a file
already produces a clean file. stdout and stderr are decided separately.

## Exit codes

`0` success, `1` a failure with a message, `2` a usage error, `3` a package
was written but not one card got a definition. See the Troubleshooting page.

`tango doctor` exits `1` only when something is missing that stops a run,
which in practice means no spaCy model at all. Absent optional indexes are
reported and exit `0`, so `tango doctor && tango run ...` works on a normal
machine. It exited non-zero for any absent optional index until 9 September
2026, which made that pattern useless.

## Not settings

These are flags, not environment variables:

- `--language` sets the transcript language. There is no `LANGUAGE=` setting.
- `--def-lang` sets the definition language. There is no `DEF_LANG=` setting.
- `--images` / `--no-images` for pictures on this run.
- `--force` to reprocess a video already recorded as done.

There is no `SPACY_MODEL` setting. Each language has its own model, chosen
automatically. `SPACY_MODEL_SIZE_OVERRIDE` forces a size (`md`, `lg`) across all
of them if you want the larger, more accurate pipelines.

There is no `API_DELAY`. Definitions are fetched concurrently through a bounded
thread pool with proper rate limiters. `DEFINITION_FETCH_WORKERS` sets how many
run at once, default 5.

`LIBRETRANSLATE_URL` was removed on 9 September 2026. It had never been read by
anything. Use `LIBRETRANSLATE_MIRRORS`.
