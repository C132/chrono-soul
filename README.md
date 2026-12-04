# CHRONO-SOUL

An interactive UX prototype for a "phase-space" MMO: one persistent character, four era-specific versions of it, and an inventory, action bar and queue that follow you as you switch between eras without logging out.

**Live demo:** https://c132.github.io/chrono-soul/

## Two wordings, one prototype

A switch at the top of the page changes every label:

- **Chrono-Soul** — the original setting: souls, vessels, folds. Default.
- **Plain MMO terms** — the same prototype in everyday MMO language, with no invented names. Link straight to it with `?view=plain`.

## Guided tour, narration and sound

"Start the tour" walks through the idea in four narrated steps and moves on by itself as each line finishes. Sound is on by default and nothing plays before the first click; the speaker button in the top bar mutes everything, and the Narration button in the tour bar mutes only the voice.

- Interface sounds (the fold, queue pop, clicks) are synthesized in the browser with the Web Audio API.
- Narration (`audio/vo/`) and the music bed (`audio/bed.mp3`) were generated with Artlist. The page works without them.

## Options

| Add to the URL | Effect |
| --- | --- |
| `?view=plain` / `?view=lore` | Open in that wording |
| `?motion=reduced` | Short, calm transitions (full motion is the default; there is also a Motion switch for viewers whose system asks for reduced motion) |
| `?debug` | Exposes `CS` in the console for tuning sounds |

## Files

`index.html` holds all markup, styles and logic (vanilla JS, no build step, no dependencies). `audio/` holds the optional narration and music. Host the folder anywhere static, or open `index.html` directly.
