# Abbots Morton

The definitive typeface for long-form texts written in Quikscript Junior and/or Quikscript Senior.

Obviously related to [Abbots Morton Spaceport][], its optionally-monospaced pixel-font predecessor.

[abbots morton spaceport]: https://github.com/adiabatic/abbots-morton-spaceport

## Design considerations

- Optimize for legibility.
- The Quikscript letters are more important; design around them and their needs, not the `en-Latn` characters.
- Be a faithful and complete recreation of the Quikscript used in Read’s own manual. In order for it to be considered “done”, I must be able to recreate all the Quikscript in The Manual, as Read & Co. wrote it. (This does not necessarily extend to random flourishes like the extra-wide ·Ooze in “Froude”.)
- Ascenders and descenders will be almost as tall, if not _as_ tall, as the x-height. (I’m not sure how much smaller to make them. Probably not much smaller; likely a reduction by 20%, at most.)
  - I’m not sure if the `en-Latn` cap height will be the same as the ascender height.
- The font’s primary inspiration will be “it looks like it was written with a pen”. No serifs.
- There will be multiple weights. I may want to start with the Bold first, because that seems like the more difficult task (say, for ·No and other letters with tight loops).
- Quikscript Junior must look good, too.

## Maybe one day

- Mark-to-base (but not necessarily mark-to-mark) easy diacritical marks (é and ū and ű, but not ł).
- The usual complement of macOS glyphs like ⌘, ⌥, ↑, ⇟ 🌐︎, etc.
- Shavian letters.

## Non-goals
- I will rely on a browser-synthesized oblique. I likely can’t materially improve upon it.
