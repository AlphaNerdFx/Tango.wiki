# Card Format

## Fields

Every card has fourteen fields. This page said ten until 9 September 2026, which
predated pronunciation and images.

| # | Field | Content |
|---|---|---|
| 0 | Word | The lemma, in the transcript language |
| 1 | Class | Part of speech, in whichever language the definition is written in |
| 2 | Definition | First clean sentence of the definition |
| 3 | 1st Example Sentence | First dictionary example, transcript language |
| 4 | 2nd Example Sentence | Second dictionary example if there is one |
| 5 | Example from Youtube Video | The transcript sentence containing the word |
| 6 | Synonyms | Up to 5, transcript language |
| 7 | Antonyms | Up to 5, transcript language |
| 8 | VideoID | The YouTube video ID, used for tracking |
| 9 | Source | Which source provided the definition |
| 10 | IPA | Pronunciation in IPA, for the word shown |
| 11 | Pronunciation | Wikimedia audio, playable in the card |
| 12 | Image | A picture, on concrete nouns, when `--images` is used |
| 13 | Attribution | The credit the image licence requires |

## Which language each field is in

The `Word` is in the transcript language, and **everything that describes that
word stays in that language**: examples, synonyms, antonyms, IPA and
pronunciation. A pronunciation belonging to a different word is worse than none.

Two fields may change language under `--def-lang`: the `Definition`, and `Class`,
which is a label on the definition rather than a description of the word. A
German word defined in French reads `nom`; defined natively it reads
`Substantiv`.

## Card type

Recognition only. The front shows the word, the back shows everything else.
Production cards would multiply the card count per word.

## Fallback cards

When no definition is found anywhere, you still get a card: the word, and the
sentence from the video where it appeared, with "No definition found" in the
Definition field. They are tagged `no-definition` so you can filter or delete
them. They can carry a picture too, which is where one helps most.

## Images

Off unless a run asks for them with `--images`. They go on concrete nouns: the
word is resolved to a Wikidata concept rather than searched as text, refused
where the concept is abstract, and dropped where the picture would describe a
different sense than the card's own definition. A picture roughly doubles the
size of a deck that already carries audio, which is why it is opt-in.

Coverage measured over a real cache: 45.9% of nouns, French 43.9%, German 54.3%,
English 33.8%.

## Layout

The card is sized to one screen. The picture takes the height the text leaves,
between a floor of 16% and a ceiling of 45% of the viewport, so a card with a
long definition does not push the image off the bottom.

## Anki model ID

`1607392321`. Do not change it. It tells Anki which notetype these cards belong
to, and changing it makes Anki treat every existing card as a different template,
permanently destroying review history.

Anki does update the styling and template on import when the ID and the field
list match, so a layout improvement reaches cards you already have.

## Dark mode

The template uses Anki's own CSS variables rather than hardcoded colours, so
cards follow whatever theme you have set.
