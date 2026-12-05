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
