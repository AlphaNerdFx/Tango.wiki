# Troubleshooting

## Start here

```bash
tango doctor
```

It reports spaCy models, dictionary indexes, translation pairs, whether
AnkiConnect is reachable, settings in your `.env` that nothing reads or that
carry an unusable value, and it prints the command that fixes anything missing.

Nearly every problem investigated in this project has turned out to be setup
rather than logic, and almost none of it was visible from the failure itself.

## AnkiConnect not reachable

Check Anki is open and AnkiConnect is installed (Tools, Add-ons, Get Add-ons,
code `2055492159`). Anki must be fully restarted after installing it.

```bash
curl http://localhost:8765
```

On WSL, do not hardcode a Windows IP. See the WSL Setup page: the fallback is
automatic, and setting `ANKI_HOST` turns it off.

If something other than AnkiConnect is answering on port 8765, Tango says so
rather than showing a JSON parse error.

## A run without Anki

It still works. Every word goes to the backlog and you still get a package; you
just do not get the duplicate check. Process the backlog later:

```bash
tango backlog --deck "French"
```

## Transcript extraction fails with 429 or a timeout

YouTube is rate-limiting your IP. If you have your own proxy, set
`PROXY_HTTP_URL` and `PROXY_HTTPS_URL`.

Webshare has built-in support and is worth a warning: its free tier was measured
making extraction *worse*, with repeated 429s through it and success without it.
Prefer the generic pair above unless you have a specific reason.

## Every card says "No definition found", and the run exited 3

Exit code 3 means a package was written but not one card got a definition.
The run finished; it just did not do what you asked. It exits non-zero on
purpose so `tango run ... && something-else` does not import a hollow deck.

Almost always this is a definition source being unreachable, and the run says
which one. The durable fix is the offline index, which cannot go down:

```bash
tango build-dictionary en
```

English is the case people are surprised by. Its definitions come from the
web, so an outage leaves nothing, and until 9 September 2026 `tango doctor`
did not even mention the English index.

## Every non-English card says "No definition found"

You need the offline Wiktionary index for that language. No online source has
usable non-English dictionary data.

```bash
tango build-dictionary fr
```

Large one-time download per language, then offline.

## The database complains about a missing column

Schema changes are applied in place, so this should not happen. If it does,
report it rather than deleting the file: `pipeline.db` holds a definition cache
that is expensive to rebuild, and deleting it costs you every definition ever
fetched. `tango doctor` reports a corrupt or unwritable database as a typed error
naming the fix.

## A video was already processed

That is deliberate: the run records which videos are done so you do not get
duplicate cards. To do it again:

```bash
tango run <video-id> --deck "French" --force
```

## The same word appears as two cards

Report it. Duplicates are checked at three layers, and one getting through is a
bug rather than something to clean up by hand. In the meantime, Anki's Browse
window will find them.

## Translation re-downloads its model every time

The model is landing somewhere that changes between sessions, which happens on
WSL when the home directory path moves. Pin it:

```
ARGOS_PACKAGES_DIR=/mnt/c/Users/YourUsername/.argos-translate
```

If it points somewhere with no models in it, Tango ignores it and says so rather
than silently finding nothing.

## Translation is very slow

10 to 60 seconds for the first word of a pair, while the model and its
sentence-boundary data load. That load has its own budget; after it, words are
much faster. There is a 15-second per-word limit, and a word that exceeds it gets
a card without a translated definition rather than stalling the run.

## Cards have no example sentences

Coverage varies by language and by word. English gets the best examples from
Merriam-Webster if you have a key. Other languages rely on the offline index, so
check you have built it.

## Processing feels slow

Definitions are fetched concurrently, not one at a time, and everything already
fetched is cached in `pipeline.db` forever. A second run over similar content is
much faster. A long run prints per-phase timing so you can see where it went.
