# WSL Setup

**Short version: you probably do not need to do anything.** Tango detects WSL and
reaches Anki on Windows by itself. This page used to tell you to find your
Windows gateway IP and hardcode it into `.env`. Do not do that. It is no longer
necessary, and it makes things worse.

## What happens automatically

AnkiConnect binds to `127.0.0.1:8765`. Under WSL2's default NAT networking,
`localhost` from inside WSL does not reach it.

So when a connection to `localhost` is refused, Tango detects that it is running
under WSL, finds the Windows host in the routing table, and retries there once.
You set nothing.

The default stays `localhost` because that is correct on macOS, native Linux,
native Windows, and WSL2 with mirrored networking. Changing the default for
everyone to fix one case would have broken the mirrored-networking users who
work today.

## Why you should not set ANKI_HOST

An explicit `ANKI_HOST` is treated as a deliberate choice and is never
second-guessed, so **setting it turns the automatic fallback off**. The old
advice on this page had you pin a gateway IP that changes when Windows restarts
or WSL is reset, and then wonder why Anki stopped being reachable.

Set it only if Anki genuinely is somewhere else, such as another machine or a
non-default port.

## What you may still need to do

AnkiConnect only accepts connections from the same machine by default. In Anki,
go to Tools, Add-ons, AnkiConnect, Config, and change:

```json
"webBindAddress": "127.0.0.1"
```

to:

```json
"webBindAddress": "0.0.0.0"
```

Then restart Anki fully.

## Check it

```bash
tango doctor
```

It reports whether AnkiConnect is reachable and, if it is not, what to do about
it. That is a better answer than any command on this page.

## Mirrored networking

On Windows 11 22H2 and later, adding `networkingMode=mirrored` to
`%USERPROFILE%\.wslconfig` and restarting WSL makes `localhost` work
transparently between WSL and Windows. That is a clean fix if you want one, and
Tango works either way.

## Auto-import works

This page used to say the auto-import prompt could not work under WSL, because it
hands Anki a `/mnt/c/...` path that Windows AnkiConnect cannot read. That was
true and was fixed: the path is translated to its Windows form when a run detects
WSL, so the import prompt at the end of a run works normally.

If you clone to your Linux home directory rather than under `/mnt/c`, the file is
not on a drive Windows can see at all. Tango explains that when it happens rather
than failing with AnkiConnect's file-not-found.
