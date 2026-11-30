# Self-hosted webfonts

The page sets its type in **Inter** and **IBM Plex Mono**, the two faces of the
pklnx design system's foundation, and serves both from this origin. Loading them
from `fonts.googleapis.com` would send every visitor's IP address to a third
party and break the site's zero-external-requests rule — and with it the
consent-free operation the whole setup rests on (see `CLAUDE.md`).

## Credit & licence

> Inter — Copyright 2016 The Inter Project Authors
> <https://github.com/rsms/inter>
> Licensed under the SIL Open Font License, Version 1.1.

> IBM Plex Mono — © 2017 IBM Corp., with Reserved Font Name "Plex"
> <https://github.com/IBM/plex>
> Licensed under the SIL Open Font License, Version 1.1.

Each family ships its own licence text, copied unchanged from the upstream
release: `Inter-OFL.txt` and `OFL-IBMPlex.txt`. Both go into the container image
next to the font files: the OFL requires the licence to travel with the font, so
it has to be part of what the server hands out, not just of the repository. The
attribution is repeated in the `@font-face` comments in `index.html`.

IBM Plex reserves the name "Plex". A file we modified ourselves (and a subset is
a modification) could not be called IBM Plex. The page therefore ships IBM's own
pre-split Latin1 file **unmodified**. Inter is not subset by us either: the file
is the design system's, byte for byte.

## What is in here

| File                      | Face                                  | Used for                                              |
|---------------------------|---------------------------------------|-------------------------------------------------------|
| `inter-latin.woff2`       | Inter, variable (weights 100 to 900), latin | eyebrow, intro, `whois` labels and prose values, motd |
| `ibm-plex-mono-400.woff2` | IBM Plex Mono Regular                 | the `$` prompts, host, address and phone values, footer |
| `Inter-OFL.txt`           | licence for Inter                     |                                                       |
| `OFL-IBMPlex.txt`         | licence for IBM Plex Mono             |                                                       |

The logo is not set in a webfont at all: the mark comes from the design system's
logo files, and the `hermes` wordmark is generated from IBM Plex Mono SemiBold. Both
are inline SVG, so they look the same before the fonts arrive.

**Inter** is `project/fonts/Inter-Latin.woff2` of the pklnx design system
**0.4.0**, which copies it byte for byte from `@fontsource-variable/inter`
**5.3.0** (`files/inter-latin-wght-normal.woff2`), ~48 KB; `Inter-OFL.txt` is the
design system's `project/fonts/Inter-OFL.txt`, from the same package. The
`unicode-range` in `index.html` is the one the design system's
`theme/pklnx-fonts.css` gives that file. The page's text (umlauts, „…“, —, ·
included) needs nothing outside it (checked against the file's cmap), so the
design system's Latin Extended file is not shipped. Neither file carries Greek.

**IBM Plex Mono** is `IBMPlexMono-Regular-Latin1.woff2` from the `@ibm/plex-mono`
package, version **2.5.0** (`fonts/split/woff2/`), ~18 KB: the same release the
design system builds its wordmark and its own (complete, ~49 KB) Plex Mono files
from. About 66 KB for the page in total.

## Reproducing the files

```sh
# Inter, from the design system's release (or @fontsource-variable/inter@5.3.0,
# files/inter-latin-wght-normal.woff2 and LICENSE, which are the same bytes)
cp <design-system>/project/fonts/Inter-Latin.woff2 fonts/inter-latin.woff2
cp <design-system>/project/fonts/Inter-OFL.txt     fonts/Inter-OFL.txt

# IBM Plex Mono: IBM's own Latin1 split, copied as is. Do not subset it.
npm pack @ibm/plex-mono@2.5.0
mkdir mono
tar xzf ibm-plex-mono-2.5.0.tgz -C mono
cp mono/package/fonts/split/woff2/IBMPlexMono-Regular-Latin1.woff2 fonts/ibm-plex-mono-400.woff2
cp mono/package/LICENSE.txt fonts/OFL-IBMPlex.txt
```

The file names are lower-case on purpose: the CI smoke test finds the fonts the
page references with `/fonts/[a-z0-9-]+\.woff2` and checks that list against the
two expected files.

IBM's Latin1 file covers Basic Latin, Latin-1 Supplement, the common
punctuation (dashes, quotes, ellipsis) and the euro sign; Inter's latin file
covers its `unicode-range`. If the page ever needs a character outside that,
add the matching file (Inter's Latin Extended from the design system, IBM's
`-Latin2`, …) with a `unicode-range`, never a subset of our own — and that file
is one more request, so update the CI list and the docs with it.

Updating to a newer upstream release means re-running the block above and
checking the page at desktop and mobile width; nothing else references the
versions.
