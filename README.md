# Video kit — Finals graphics

Everything the ianseo **Video graphics** module (`GFX`) needs **on the video side** that does not
belong in an ianseo module: CasparCG configuration examples and step-by-step guides for the video
computer, Stream Deck and OBS.

The module itself lives in the ianseo modules repository, folder `Modules/Custom/GFX/` (see its
`README_GFX.md`). The kit holds **no program to run**: everything is set from ianseo. The
step-by-step installation of the video computer, for every system and operating system, is in
ianseo itself: menu **Modules → Video computer setup**, which also states the ianseo rights each
computer needs. The guides below complement it.

The guides are written in French (`README_FR.md` and `guides/`), the language of the teams that use
them; the CasparCG examples are commented in English.

## How it works

- The ianseo server (Ubuntu or a PC) serves a control page (browser) and output pages.
- **Three outputs**, each with its own link: **Broadcast GFX** for the television picture,
  **In-Venue GFX** for the venue's screens over the camera picture (one band across the bottom
  third, bigger), and **Full Screen Display** for a screen with no camera (over a colour, an image
  or a video). Use only those you need.
- In-Venue and Full Screen **follow Broadcast GFX** by default: one operator drives everything.
  Each can be unhooked on the control page to get its own operator.
- The video computer (Windows or Mac) runs only CasparCG — which opens the output pages and sends
  them to a Blackmagic card as SDI fill and key, or to a monitor — or OBS, vMix or a browser.
- Output pages ask ianseo for news about once a second and receive a few bytes when nothing
  changed. No command window, no other service.
- Stream Deck, Bitfocus Companion or a FreeDeck press the operator's saved buttons through links.

## Content

| Folder | Content |
|---|---|
| [`guides/`](guides/) | step by step (French): video computer, Stream Deck, OBS and social networks, show-day checklist |
| [`casparcg/`](casparcg/) | `casparcg.config` examples (card with fill + key, key on a second device, three outputs, test window) |
| [`linux/`](linux/) | notes for a Linux video computer |

## Licence

MIT Non-Commercial: see [`LICENSE`](LICENSE).
