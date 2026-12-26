# darkDS v2.5 upgrade — before/after evidence (PC harness, 640×480)

Captured with spruceOS `desktop.py --headless --res 640x480` (spruceOS checkout
`.venv`), same navigation script for both. Theme always copied out of the repo
first (harness writes converted folders beside the source).

| Shot | Before | After — what to look at |
|---|---|---|
| 01-main | Tiles touch/overflow cell edges, focus brackets clipped at screen edge, battery icon blue block | Tiles 120px on shared canvas with gaps, brackets fully inside, green battery icon + `87`, contextual hint `Ⓐ Open` bottom-left |
| 02-focus-favourites | Focus frame +8px pop, right neighbour overpaints bracket | Same canvas n/f, no pop, brackets symmetric |
| 03-focus-games | (same overlap class) | Focus on Games tile, bracket corners clear of neighbours |
| 04-system-select | Selected row has no panel; white sliver clips the NDS icon at left edge | Selected row panel + selection brackets around icon, `Ⓐ Open Ⓑ Back` hints |
| 05-system-select-down | Second row, no selection frame visible | Selection frame follows down-navigation |
| 09-apps | App list, selected row clipped at left, no button hints | App icons normalised 70×70, `Ⓐ Launch Ⓑ Back`, page counter |
| 10-apps-down | (same clipping) | Down-navigation in apps list |

## Corrections applied while integrating the pack (firmware lookup names)

The generated pack renamed status icons to non-contract names; spruceOS looks up
exact names (`themes/theme.py`). Renamed on apply, verified by the AFTER capture
(battery icon visible again):

- `power-100-percent` → `power-full-icon`; `power-{0,20,50,80}-percent` → `power-{0,20,50,80}%-icon`
- `power-charge-{0,25,50,75,100}-percent` → `ic-power-charge-{0,25,50,75,100}%`
- `wifi-01..04` → `icon-wifi-signal-01..04`; `wifi-locked` → `icon-wifi-locked`
- `bt-on` → `icon-bluetooth-default`; `bt-connected` → `icon-bluetooth-gamepad`
  (`bt-off`, `wifi-00`, unused `power-25/40/60/75` levels dropped — firmware has no such slots)
- Missing still: `icon-bluetooth-headphone` (falls back to stock theme icon until generated)

## Loading / keyboard / screensaver (verified this round)

- **Loading gate PASS** — adapted `check_loading_mode.py` (real `ProgressRenderer`)
  on the applied theme: `themedLoadingScreens='Theme Default'`, declared,
  style = `themed`. First run FAILED (legacy): the shipped token folders
  `skin_640x480/` + `skin_720x480/` (3 background files each) shadow `skin/` in
  the renderer's folder scan, hiding the frames. **Both folders deleted** — the
  patcher regenerates `skin_720x480/` on 720 devices; 640 needs none.
- **Merged composite exact** — `app_loading_merged.png` byte-equals
  `app_loading_bg` alpha-composited with `app_loading_05` centred
  (`magick composite -gravity center`, `Pixel2.sh:76`). Desktop mode doesn't run
  `Pixel2.sh`, so no live loading capture exists PC-side; samples in `after/loading/`.
- **Keyboard captured (BEFORE + AFTER)** — `before/17-keyboard.png`,
  `after/17-keyboard.png` (+ moved variants) via Games → MENU → "NDS Game Search".
  BEFORE: no entry-bar box at all (typed text floats under the title, the
  `bg-list-l` fallback shape), selected key is a hollow white outline only.
  AFTER: full-width entry bar with slate brackets, selected key is a slate-filled
  cap with brackets centred on the glyph. Caveat: nunwen lacks ⇪/←/↵ glyphs —
  they render via per-glyph fallback and look small/thin in both.
  (Capture note: the desktop harness persists PyUI state between runs — wipe the
  data dir or navigation starts mid-menu.)
- **Screensaver captured (AFTER)** — `after/19-screensaver.png`: gif background
  renders under clock/date/battery widgets (battery now slate `#8AA2B2`, was green).
  Fix applied: gif/png moved from `skin/` to theme root — firmware only looks at
  `<theme>/screensaver.gif|png` or the configured path relative to theme root
  (`display/screensaver.py _get_bg_image`). `before/19-screensaver.png` shows the
  old widget-only black screen for contrast.
- **Settings menu still not captured** — headless navigation with wrap-around
  single-row grid missed the Settings tile; excluded rather than mislabelled.

## Theme changes in this PR (summary)

- Main tiles redrawn 120×188 shared canvas (was 134×204 n / 142×212 f, overflowing
  the 124px cell at 640); `gridMainMenuImgWidth: 120` (was 0 = unscaled)
- System icons normalised 120×130 ×99 with distinct `sel/` variants (was 86 mixed
  150×146/120×130 with byte-identical sel); apps 34 @70×70 (was 31, one 74×74)
- Contextual bottom-bar hints: `context-{a,b,x}` + `hint.contextbuttons`
- Keyboard: plain panel + selected cap `bg-btn-01-f` + `bg-keyboard-entry`;
  dead muOS-era key art removed (grep-verified unreferenced in spruceOS)
- Loading/charging sets redrawn (were duplicate placeholders); `igm.json` added
  with accent `#8AA2B2` mirrored; screensaver gif/png added
- Config cleaned 71→59 keys (dead/inert removed per audit), loading gate keys added
- Sound: `change.wav` normalised to 44.1kHz mono (was 65.4kHz stereo);
  `bgm.mp3` was 0 bytes, now a real loop
- Docs: `CREDITS.txt`, `description.txt` added; boot-extras folder kept as-is
  (documented: logos work via Boot Logo app, sounds are baseOS-only)
- `preview.png` rebuilt 480×360 from the AFTER main-menu capture
