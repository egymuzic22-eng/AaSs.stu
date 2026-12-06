# AS.studio — PROJECT_STATE (update entry: Mixer window redesign)

Published link: https://claude.ai/artifact/KyhGUyWwAdRk1eEzedAW9H
(Append this entry to your existing PROJECT_STATE.md — earlier history is not repeated here and must not be deleted.)

## Change: Mixer window layout + FL-Studio-style skin
- Removed from the Mixer window: "Automation" button and "Presets للصوت" button.
  - The Presets button in the Recording window is unchanged.
  - The Automation code (openAuto) is still in the file; it just has no button now. Where to reopen it = decision pending (not decided).
- The Mixer is now the first thing in its window.
- "ثبات الصوت" (audio stability) button moved to sit directly below the mixer.
- Mixer skin restyled FL-Studio-like (flat grey strips, orange selected-top, LCD-style peak/dB boxes, dark fader groove, green→yellow→red meters, flat colored name bar). CSS only; fader/meter/knob logic untouched.

## Tested vs untested
- Tested: JavaScript syntax check of all script blocks passes; publish succeeded.
- NOT tested: visual result on the phone, and that the stability button renders under the mixer on the device (unverified until you open it).

---
# Update entry: Piano Roll touch gestures
- Swipe (quick drag) on the Piano Roll grid now scrolls it in all directions (left/right/up/down), so you no longer need the edge scrollbars.
- Long-press (about 0.3 s, finger still) on a note moves it (drag) or resizes it from its right edge; long-press on an empty spot adds a note and drag sets its length.
- Quick tap still adds a note on empty space and deletes a note when tapped.
- Two fingers: pan in any direction + pinch to zoom the time axis (zoom limits unchanged: same range as the ＋/－ buttons).
- Mouse input and the ✋ hand mode behave as before.
- Tested: JavaScript syntax check and publish only.
- NOT tested: the real feel on the phone (long-press delay, swipe sensitivity, pinch) — unverified until you try it.

---
# Update entry: New sound engine + Scale generator (Piano Roll)
## Sounds
- New engine "AS Pro Sound Engine" (last script block in index.html). Every Piano Roll instrument is now rendered offline from physical-style models and cached, instead of simple oscillators:
  - Piano / harp / qanun / santoor / harpsichord: struck-string model (inharmonic partials, two detuned strings, hammer noise, per-partial decay).
  - Electric piano: FM tine + bark. Marimba / vibes / bells / music box / kalimba: modal bars with real overtone ratios.
  - Guitar / nylon / oud / buzuq / electric bass / pluck: Karplus-Strong string model.
  - Violin / cello / strings / brass / trumpet / sax / clarinet / flute / ney / mizmar / accordion / organ / pads / choir / lead / bass: band-limited wavetable voices with ensemble detune, vibrato, breath noise, brightness envelope, stereo width.
  - Piano and keyboard-type sounds pan slightly by pitch.
- New instruments added to the list (36 total): هاربسيكورد، كاليمبا، music box، أجراس، جيتار كلاسيك، باص إلكتريك، سنطور، بزق، تشيلو، أوركسترا سترينجز، كلارينت، ترمبيت، 808 ساب، باد زجاجي (+ old ones kept and upgraded).
- First play of a never-used note renders it (up to ~0.2 s for low piano notes); a background warm-up runs when you pick an instrument or open the roll.
- Old engine stays as automatic fallback if the new one throws.
## Scale button (🎼 سكيل) in the Piano Roll toolbar
- Choose root note + scale (Major, Minor, Harmonic/Melodic Minor, Pentatonic Maj/Min, Blues, Dorian, Phrygian, Lydian, Mixolydian, حجاز، حجاز كار، نكريز، نهاوند، كرد).
- Mode: 🎵 notes (density slow/medium/fast) or 🎹 chords (full bar / half bar / pulse / arpeggio; triads or 7ths; optional bass note). Chords use diatonic progressions with voice-leading.
- The circular arrow (↻) regenerates a new result on the SAME scale each press. "استبدل / ضيف" decides if the roll's existing notes are replaced or kept.
- Scale notes are tinted in the grid, root marked with a purple edge; "إلغاء التمييز" turns it off. Scale choice is saved with the melody.
- Quarter-tone maqamat (بياتي، صبا، راست) are NOT included: the roll is 12-note only.
## Tested / not tested
- Tested: JS syntax check; every instrument rendered in Node at 4 pitches with no NaN and no silent output; publish OK.
- NOT tested: how it sounds/feels on the phone, scale panel layout on a small screen, long projects (cache memory ~100 MB cap).

---
# Update entry: Transport buttons, Piano Roll sustain + ADSR panel, Mixer FX bypass, per-pattern mixer track
## Transport (top/bottom control panel)
- Order is now: Undo | Stop (square) | Play (green, centre, biggest) | Record | Redo. Play 72px, Stop/Record 54px each (portrait).
- Play: plays from the cursor wherever it is; press again = pause at the cursor; press again = resume from the cursor. Space bar does the same.
- Stop (square): stops only and returns the cursor to the start (also scrolls the Playlist back to the start).
- BPM button removed from the bottom tab bar (BPM is changed by tapping the BPM number at the top). Tab bar spreads evenly (flex).
## Piano Roll
- Pressing a piano key now holds the note as long as the finger is down, then releases (new `window.__proHold`). Piano natural ring made longer (up to ~6.5 s).
- ADSR (Attack / Decay / Sustain / Release) per instrument, stored in `melody.env[instrument]` (saved with the project). Defaults = old sound (A0 D0 S100% R=instrument default). Applies to held keys and to played notes/export.
- The old 🎼 "سكيل" panel is now "🎛 صوت وسكيل", stacked in this order: ① instrument, ② root note, ③ scale type, ④ notes/chords, ⑤ options (density / chord style / replace-add), ⑥ ADSR (5 quick presets, envelope curve, 4 sliders, hold-to-test, reset). Instrument select in the toolbar and in the panel are synced.
## Mixer
- Track strips' faders are taller (176px vs 142px); Master unchanged and bottom-aligned with the tracks.
- New "FX" bypass button on every track: green = filters active, orange = all of that track's filters switched off (their audio nodes are really removed, so CPU load drops; Auto-Tune offline tuning also skipped). Press again to restore. State `ch.fxOff` is saved with the project and is respected by export (an orange track exports without its filters).
## Patterns -> mixer tracks (option C chosen by user)
- Pattern menu (double-tap a pattern in the Playlist) has a new entry "🎚 مسار الباترن X في الميكسر": routes that pattern only (`PAT.pch[patternIndex]`) to a chosen mixer track so filters can be added. Priority: per-pattern track > "all patterns" track (`PAT.ch`, old entry kept) > default per-row channels.
## Tested vs untested
- Tested: JS syntax of all script blocks; Node test of the sound engine with a mocked AudioContext (hold render time ~30-110 ms per note, envelope events, release); publish.
- NOT tested on the phone: feel of the hold/release, ADSR sliders layout, taller mixer strips look, pause/resume timing with clips + patterns together, first-press delay of long piano notes.

---
# Update entry: UI pass (Follow toggle, spinner-only busy, shorter tracks, thin mixer, filter names, double-tap delay)
- Playlist Follow/Tracking: small pill "تتبّع" in the ruler corner (top-left of the playlist, `#flwBtn`). ON (default): when the playhead passes 75% of the visible width the playlist scrolls continuously so the playhead stays at 75% (no jumps). OFF: the screen never auto-scrolls. Choice saved in localStorage key `follow`; flag `window.__follow`. Code: playhead loop in `plLoop` (the line after `ovDraw`).
- Busy toast ("جاري ...", "...", ⏳ messages) now shows ONLY a dim transparent spinner in the screen centre (text hidden by CSS `#toast.busy .ttx`). Normal toasts unchanged.
- Playlist tracks ~25% shorter: `calcTH()` now = 0.75 × the old fitted height (min 44px) and `window.__minLN` raises the minimum visible lanes to fill the space (about +1–2 tracks). `LN()` uses `__minLN`.
- Mixer strips thinner (CSS block `flMix2` appended in the last script): strip 40px, master 46px, fader/meters narrower, dB scale numbers hidden, dB text without " dB". Logic untouched.
- Filter panel (Mixer, right side): slot shows first 4 letters of the filter name; whole slot is the tap target (opens settings); the LED still bypasses. ▲ ▼ 🗑 and the "i" info moved into the settings popup header. Panel header now shows only the selected track name (`ch.n`). Slot titles are still "Slot n" (kept as in the file).
- Double-tap menus (clip menu, pattern/melody menu, mixer strip → add-filter menu) open after 380 ms; `chooser()` buttons ignore taps in the first 400 ms after opening.
- NOT changed: audio engine, filters, mixer logic, recording. Stutter after the 🛡 button not addressed (needs device testing).
- Tested: JS syntax of all script blocks; publish. NOT tested on device: all visuals/feel above.

---
# Update entry: 7 tracks "Insert N" + fading bottom panel
- Playlist now always shows 7 lanes minimum (`window.__minLN=7` in `calcTH`), heads renamed "Insert 1…".
- Portrait: bottom control panel (`#tb`) overlaps the playlist by 38px with a transparent-to-solid gradient (style `fadeTb`), no black border; touches on the fade area pass through to the playlist.
- Tested: JS syntax only. NOT tested on device.

---
# Update entry: 10 Insert lanes + rounded bottom panel restored
- Minimum lanes raised to 10 (`window.__minLN=10` in `calcTH`); `LN()` still adds one empty lane after the last used one, so Insert 11, 12… appear automatically when 10 are full. Row height min 44px; the playlist scrolls vertically when 10+ rows don't fit.
- Bottom panel keeps its rounded top corners (22px) over the fading overlap.
- Tested: publish only. NOT tested on device (incl. that new clips/patterns land on the next free Insert and can be moved as before — logic untouched).

---
# Update entry: variable lane height (first 5 Inserts bigger)
- Lanes 1–5 use `TH`, lanes 6+ use 85% of `TH` (`LH(i)`). New helpers `LH/LY/LI` (next to `let PXB,TH`) replace every `RH+TH*lane` / `floor((y-RH)/TH)` in drawing, hit-testing, selection, mute dim, and head buttons (`trkHeads` sets each head height). `calcTH`: `TH=clamp(50..160, availableHeight/7.1)`.
- Tested: JS syntax + Node test that LI(LY(n)) round-trips. NOT tested on device (clip drag/drop across the size change, selection box, pattern placement).

---
# Update entry: bottom panel fade resized
- `fadeTb` CSS: overlap reduced 38px → 22px; top edge now semi-opaque (alpha .35→.7→.96→solid by 34px) with a faint 1px top border so the rounded corners stay visible while the playlist shows through. Tested: publish only; NOT tested on device.

---
# Update entry: horizontal line under the fade removed
- Cause 1: my own `border-top:1px solid rgba(255,255,255,.1)` on `#tb` (full-width line) → set to 0, `box-shadow:none`. Cause 2: `#pl` (overflow:auto) hard-clips its content at its bottom edge, which sits 22px under the translucent panel top, cutting Insert 9's text → fixed with a CSS mask on `body.por #pl` (last 30px fade to transparent). Fade position/size, radius (22px), dimensions unchanged. All in `<style id="fadeTb">`.
- Tested: publish only; NOT tested on device.

---
# Update entry: record/play from cursor, ruler-only seek, unlimited zoom-out, Snap, trim handles, FX-after-reload fix, lyrics window
- **Start from cursor**: `startBeat(at,o)` now takes the cursor offset `o` (seconds). Patterns, backing track (`btSrc.start(next,off)`) and the piano-roll melody (`melSt.min` skips older notes, `rep` fast-forwarded) start at the cursor's 16th step instead of bar 0. Used by playMix, recording (`recBtn`) and `__asPlayToggle` (no-audio case). Beat/piano-roll preview buttons still start from 0 (`startBeat()` without args). Existing audio clips are still heard during recording only with Punch-in (unchanged).
- **Stop (square)**: cursor jump to start was invisible when the playhead had stopped at 0 earlier (cached key in `plLoop.p`); now invalidated while playing.
- **Cursor control = ruler only**: tapping the playlist body no longer moves `phT`. Dragging the ruler moves the cursor even during playback (`window.__seeking`, audio paused while dragging, resumes from the finger position on release; edge auto-scroll). `window.__uStop(v)` exposes `uStop` of the loop IIFE.
- **Zoom out**: playlist min zoom is dynamic `zMin()` (fits all content, down to 0.02 px/bar); `plBars` cap raised (40000 bars, canvas ≤ 60000 px); grid/labels thinned at low zoom; clips min 2px wide; ⤢ fits `endBars()`. Piano roll: `bpMin()` fits the whole melody (min 0.25 px/beat), ＋/－ are now ×/÷1.35, pinch uses the same min, grid thinned.
- **Snap in playlist**: 🧲 button next to the zoom buttons (`#snBtn`, `window.PLSNAP`, localStorage `plsnap`): Off, 1/32, **Step 1/16 (default)**, 1/8, Beat 1/4, 1/2, Bar, 2 Bar. Used by clip dragging (`sn`).
- **Trim handles**: selected audio clip shows 4px UI-grey handles with grip line on both edges; touch zone up to 26px inside + 14px outside the edge (selected clip), selection on first touch of an edge. Patterns (whole-bar blocks) have no trim — not changed.
- **Vocal huge/distorted after reopening**: probable cause = mixer built before AudioWorklets finished loading, so comp/gate/de-esser/limiter/auto-tune used fallback nodes; `__rbAll()` now rebuilds every channel chain once `loadWK` resolves (same as the FX bypass toggle did manually).
- **Lyrics window**: karaoke 3-line box removed (`kLoop` is a no-op without `#k1`); one big textarea + font-size slider `#lyrSz` (12–48px, localStorage `lyrSz`, saved with project form); the "كل سطر يستمر" select is kept hidden.
- Tested: JS syntax of all script blocks; publish. NOT tested on device: all of the above (especially audio-restart timing when dragging the ruler, FX fix, zoom-out with very long projects).

---
# Update entry: Mixer layout (wider filter panel, swipe for tools, short strips)
- Filter panel `#mpanel` is now ~38% of the mixer width (`flex:0 0 38%`), scrolls both ways (max-height min(62vh,560px)); rows are at least 270px wide so swiping left reveals ⓘ ▲ ▼ 🗑 on the right of each filter (name + green LED stay on the left). The popup header keeps only ✕.
- Strips no longer stretch to the panel height (mixwrap `align-items:flex-start`): the empty area under the name bar is gone. CSS block `<style id="flMix3">` at the end of the file.
- Tested: JS syntax + publish. NOT tested on device (panel width, swipe feel, popup).

---
# Update entry: mixer filter panel tweak + Piano Roll as floating sheet, selection box, key glissando
- Mixer filter panel narrowed to 31%, slots smaller, ⓘ ▲ ▼ 🗑 stuck right next to the 4-letter name (slot width max(100%,196px), swipe left reveals them). CSS `flMix3`.
- **Piano Roll is now a floating bottom sheet** (`#rollOv.rollWin`, CSS `rollCss`): sits above the dock like the other windows (70% height; ↕ cycles 92% / mini; on PC a 760px panel at the right). The playlist/transport stay usable above it. A title bar (✕, title, grip, ↕) was split from the toolbar; **dragging up on the toolbar/title bar collapses the toolbar so only the piano roll shows**, dragging down on the bar (or tapping the grip) brings it back.
- **Key glissando**: touching the piano keys column and sliding to other keys plays each key under the finger (held note via `__proHold`) until release (`kc.onpointermove`, `KG` map). Key column is now `touch-action:none` (pan the grid from the grid area).
- **Selection box mode** `⬚ تحديد` (button next to ✏️): drag a rectangle to select notes (orange), drag a selected note to move the whole selection (time snap 1/4 beat, pitch by semitone, clamped), 🗑 deletes the selection (or clears all when nothing selected). Tap empty = clear selection; ✏️ button leaves the mode. Variables `SELN/SELB/selMode` in `openRoll`.
- Tested: JS syntax + publish only. NOT tested on device.

---
# Update entry: Undo/Redo extended
- `snap()` now also stores `p` (JSON of PAT: patterns, rows, sounds, automation, swing) and `m` (JSON of `melody`: piano-roll notes, bars, instrument, scale). `restore()` rebuilds them (`patInit/renderSeq/btInfoUpd/drawPL`) and calls `window.__rollRedraw()` so an open Piano Roll redraws.
- `skey()` now includes clip trim (`a,b`), gain `g`, fades `fi/fo`, `ch` — before, trim/fade/gain-only changes were NOT recorded (dedupe saw them as identical).
- Piano roll: `commitMel()` calls `commit()`; title bar has ↶ ↷ buttons (`.rUd`, kept in sync by `udUI`). A watcher script (end of file) commits PAT/melody changes 400ms after the last pointer is released, so every pattern/beat/automation edit is covered without touching each handler.
- Still NOT covered by Undo: BPM, lyrics text, backing-track upload/removal, takes list, adding/removing mixer channels.
- Tested: JS syntax only.


---
# Update entry: Pro parametric EQ (replaces the old 3-band EQ)
- The `eq` filter (same slot/type name, same Mixer filter menu) is now a 6-band parametric EQ with a graphic editor. Band types: Low Cut (12/24/48 dB/oct), Low Shelf, Bell, High Shelf, High Cut (12/24/48), Notch. Each band: Freq, Gain, Q, on/off.
- Engine: new AudioWorklet `aseq` (class `EQP`, inside the `WK` string) = RBJ biquads, 64-bit internal state, 32-bit float output, works at 44.1/48 kHz, per-block parameter smoothing + per-sample coefficient interpolation, fade on band on/off / type change, smoothed Bypass (A/B) and Out gain. No allocation in the audio thread. `eqCoef` is defined once in the main script and injected into the worklet (`${eqCoef.toString()}`), so the drawn curve and the real DSP use the same math.
- Fallback when worklets are not ready: native BiquadFilter chain (`eqMake` fallback branch); `__rbAll()` rebuilds to the worklet once loaded.
- Code locations: `eqCoef/eqDef/eqBands/eqCurve/eqComp/eqMake` just before `const WK=`; worklet at the end of `WK`; `case'eq'` in `makeFx` (also returns `ex` = lazy spectrum analyser, live context only); UI in `<script id="asEQ">` at the end of the file (`eqHtml`, `eqInit`), hooks: `paramsHtml`, `renderPanel`, popup class `fxeq`.
- Settings stored in the filter's `p`: `b` (6 bands {t,f,g,q,s,on}), `o` (Out dB), `bp` (bypass), `ag` (Auto Gain), `rg` (graph range). Saved with the project (ST JSON). Old projects/presets that only have low/mid/high/mf/q are converted automatically (`eqBands`) to the same sound (Low shelf 120 Hz, Bell mf, High shelf 6 kHz).
- Export (`mix()` -> `buildMixer(OfflineAudioContext)` -> `makeFx`) uses the same worklet and same `p`, so preview and export match.
- UI: dark graph (20 Hz-20 kHz log, +/-6..24 dB selectable), BASS/MID/TREBLE zones, live spectrum behind the curve, orange = boost / blue = cut, draggable numbered handles (X = freq, Y = gain; for cuts/notch Y = Q), double-tap handle = reset, sliders + number boxes + +/- steppers, 7 quick presets, BYPASS / RESET / AUTO GAIN / range buttons. Graph is drawn on one canvas in rAF, separate from the audio thread.
- Tested (headless Chromium, synthetic signals): curve vs real worklet output <0.01 dB at 44.1 and 48 kHz; matches Chrome native biquads (differences only where Chrome's own Q clamp is wrong for 24/48 dB cuts); click residue 15-50 dB lower than raw native parameter jumps; 16 tracks x 6 bands about 7% of one core offline; legacy low/mid/high settings reproduce the old EQ within 0.001 dB; save->reopen JSON round-trip and export render bit-identical; drag/presets work on the real app page.
- NOT tested: listening on real voices/music/bass/drums (only synthetic signals measured), real phone touch feel, live (real-time) CPU on the phone, Safari/iOS behaviour.
