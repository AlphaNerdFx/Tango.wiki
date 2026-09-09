# Tango Wiki

Turn a YouTube video's transcript into an Anki flashcard deck.

```bash
pip install tango-anki
tango install-model fr
tango run <video-id> --deck "French" --language fr
```

## Pages

- [Installation](https://github.com/AlphaNerdFx/Tango/wiki/%5BINSTALL%5D)
- [Configuration](https://github.com/AlphaNerdFx/Tango/wiki/%5BCONFIG%5D)
- [Language Support](https://github.com/AlphaNerdFx/Tango/wiki/%5BLANGSUPPORT%5D)
- [Card Format](https://github.com/AlphaNerdFx/Tango/wiki/%5BCARD%5D)
- [Translation Mode](https://github.com/AlphaNerdFx/Tango/wiki/%5BTRANSLATE%5D)
- [WSL Setup](https://github.com/AlphaNerdFx/Tango/wiki/%5BWSL%5D)
- [Troubleshooting](https://github.com/AlphaNerdFx/Tango/wiki/%5BTROUBLESHOOT%5D)
- [FAQ](https://github.com/AlphaNerdFx/Tango/wiki/%5BFAQ%5D)

## Where the authority is

This wiki is a convenience. When it disagrees with the repository, the repository
is right:

- `.env.example` lists every setting the code reads, with the reasoning beside
  each one, and a test fails if a live setting is missing from it.
- `tango --help` and `tango doctor` describe the commands and your actual setup.
- `README.md` is the front page and the PyPI description.

Every page here was rewritten on 9 September 2026 after an audit found the wiki
contradicting the code in a dozen places, including two settings that no longer
existed and advice to hardcode a WSL address that turns off a fallback which now
works by itself.
