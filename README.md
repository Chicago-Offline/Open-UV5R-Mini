# Open-UV5R-Mini: the `simple` fork

A fork of [MegaTheLEGEND/Open-UV5R-Mini](https://github.com/MegaTheLEGEND/Open-UV5R-Mini), the open-source firmware
for the Baofeng UV-5R Mini, to explore a simpler user interface for focused use: radios handed out at a ham event
(Chicago Marathon or Des Plaines Canoe Marathon support), or given to friends and family around the property or on a
hiking, hunting or camping trip, programmed with a handful of easy-to-understand channels, and used by people who are
less technical or less interested in the radio itself.

One person sets the radio up with the full menu; the people it is handed to see the channels and little else.

Everything about the radio, the two kinds (NRF and NRFB), flashing, the web page, the apps and the docs is upstream:
[README](https://github.com/MegaTheLEGEND/Open-UV5R-Mini#readme),
[docs/](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/tree/main/docs). This page only says what the fork adds and
how it relates to upstream.

## Which radio

The firmware is for radios whose MENU › Radio Info says `Hardware:V1.7`. There are two kinds, NRF (stock V0.27) and
NRFB (stock V0.04 or V0.05), with different flash layouts: how to tell them apart, where the stock files are and
what is known about each is in upstream's README, ["Which radio"](https://github.com/MegaTheLEGEND/Open-UV5R-Mini#which-radio).

**No build is known to be safe to flash.** The fork's additions were tried on one NRFB radio or on the PC only; see
[testing.md](testing.md). Read upstream's [TESTING](docs/TESTING.md) before you try anything, and never flash a file
made for one kind of radio onto the other.

## What the fork adds

| Feature | What it does | Upstream |
| --- | --- | --- |
| SHOW A AS / SHOW B AS: NAME ONLY | The channel's name large, `CH-005` small, no frequency and no tags row (FM, W, H, shift, tone, squelch). Stock and CHIRP see it as NAME | [#92](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/pull/92), [issue 90](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/issues/90) |
| SIMPLE MENU | A hidden item (SYSTEM, after PC INSTALL; switch on with `=` held to reach it). MENU then opens one list of seven: VOLUME, SQUELCH, BACKLIGHT, BATTERY, SCAN, LOCK KEYS, ABOUT. V/M, A/B, `*`, F and the digit shortcuts do nothing; UP/DOWN, three digits for a channel, PTT and the lamp work. Switched on with `=` held, the full menu is back for that session | [#93](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/pull/93), [issue 91](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/issues/91) |
| Long names on two large lines | In NAME ONLY a name over 9 characters goes on two lines of the large font, split at the space nearest the middle. A `\|` or `^` in the name breaks the line there and is not shown (`FIRE\|RESCUE`; CHIRP takes `^`, the web CPS and the keypad take `\|`) | not yet offered |
| SHOW TAGS | NAME ONLY normally hides the tags row. SHOW TAGS (SYSTEM, under SHOW B AS) puts it back, so the name stays large while FM/AM, W/N, power, shift, tone and squelch are still visible. OFF by default, which is how NAME ONLY has always looked | [#92](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/pull/92) (asked for by werdal81-lang) |

| NAME ONLY, one VFO shown | Both sides |
| --- | --- |
| ![Name only](docs/screenshots/main_simple.png) | ![Both sides](docs/screenshots/main_simple_both.png) |

A radio set up for handing out: channels and names programmed (CHIRP or upstream's web CPS), MEMORY mode, WATCH MODE
SINGLE VFO, SHOW A AS NAME ONLY, TX LOCK as the licence allows, then SIMPLE MENU on.

## Roadmap

| Item | Status |
| --- | --- |
| NAME ONLY display | done, tried on one NRFB radio |
| SIMPLE MENU | done, tried on one NRFB radio |
| SHOW TAGS | done, PC only |
| Long names on two large lines, `\|` or `^` as the break | done, PC only |
| Strip the `\|` or `^` mark on the other screens that show names (lists, HEARD, scan) | todo |
| Channel-only mode: no VFO reachable at all while SIMPLE MENU is on | todo |
| Volume floor and ceiling for a lent radio | todo |

## How the fork relates to upstream

- `simple` is the fork's branch: upstream `main` plus the features above, merged from upstream regularly. Each
  feature is also a small branch of its own (`name-only-display`, `simple-menu`, `name-lines`) and is offered upstream
  as a pull request when it fits there. Nothing else is merged into `simple` before upstream takes it.
- The only fork-only change is the two workflow triggers (`.github/workflows/build.yml`, `pages.yml`), which run on
  `simple`. The fork's own build of the web page is at
  [chicago-offline.github.io/Open-UV5R-Mini](https://chicago-offline.github.io/Open-UV5R-Mini/); pick the `simple`
  branch there, as the page defaults to upstream's newest release tag.
- The rules of upstream's [AGENTS.md](AGENTS.md) apply here unchanged: no Baofeng code, no flashing for anyone, the
  calibration and `VM` are never written, transmit stays within legal bands by default.

## Licence

[MIT with the Commons Clause](LICENSE.md), as upstream. If you share it or something made from it, credit the original
project and link to it. You may use, copy, change and share this, also inside a business. You may not sell it, or sell
a product or service whose value comes mostly from it. This summary is not the licence; the text in
[LICENSE.md](LICENSE.md) is.

Third-party parts keep their own licences ([docs/THIRD-PARTY.md](docs/THIRD-PARTY.md)).
