# AS.studio — SESSION_HANDOFF (update entry)

Link: https://claude.ai/artifact/KyhGUyWwAdRk1eEzedAW9H
Attach with index.html + PROJECT_STATE.md in a new chat.

## Last session
- Mixer window: removed Automation + Presets buttons; stability button now below the mixer; FL-Studio-style skin added (CSS override block "flMix" at the end of the script).
- Unverified on device: please check the look and report what to adjust (e.g. strip width, colors, master strip size).
- Open question: where should Automation be reopened from (it has no button now)?

---
## Session: Piano Roll gestures
- Added swipe-to-pan, long-press-to-move/draw, two-finger pan + pinch zoom to the Piano Roll (code block "touch gestures" before the first draw() call in openRoll).
- Unverified on device: long-press delay (330 ms) and 8 px swipe threshold may need tuning; report what feels off.

---
## Session: Pro sound engine + Scale generator
- Added the final <script> block "AS Pro Sound Engine" (instruments), new MIG instrument list, global SCL (scales), and the scale panel code inside openRoll (after si.onchange).
- Generated notes carry flag g:1 until the scale panel is closed (✔ / ✕), so the ↻ arrow replaces only generated notes.
- Unverified on device: sound quality opinion, panel size, first-note render hiccup on low piano notes. Report what to tune (volumes per instrument are in PRO[k].v).

---
## Session: Transport + Piano Roll ADSR + Mixer FX bypass + per-pattern routing
- Edited index.html only in: top toolbar HTML (stop/play order, BPM tab removed), the body.por transport CSS, `window.__asPlayToggle` (defined next to `let was=false,uStop...` near the end of the loop IIFE), `stripHtml/renderMixer/rebuildChain/badges`, `patMenu` + `playStep`, and the Pro Sound Engine block (`proMake`, `envOf`, `lvl`, `window.__proHold`) plus the roll panel (`sp.innerHTML` + the `{const i2=...}` ADSR block).
- Unverified on device: please report (1) whether pause/resume feels right, (2) key-hold sound and release, (3) panel height on a small screen, (4) mixer strip height and the FX button size, (5) per-pattern track menu.
- Interpretation made without asking: "raise the mixer tracks a bit" = taller faders for tracks, master unchanged. Tell Claude if it meant something else.
- Open: Automation still has no button (decision pending from earlier session).

---
## Session: UI pass (Follow toggle, spinner, track height, thin mixer, filter names, double-tap delay)
- Edited index.html: plLoop scroll line, toast CSS, `LN`/`calcTH`/`renderHeads`, mixer dB text, `renderPanel` slot/header + popup header (up/down/del/info moved there), `mpanel.onclick` n for popup buttons, 3 double-tap sites + `chooser` guard, and a new last `<script>` (follow button + `flMix2` CSS).
- Assumption: file shows "Slot n" (not "Insert n") and has no "Double Kick" text; panel header now shows the selected track name only.
- Unverified on device: please report (1) follow feel at 75%, (2) spinner look, (3) track height / number of visible tracks, (4) thin strips touch comfort, (5) 4-letter names + popup header buttons, (6) 380 ms menu delay.
- Open: stutter after the 🛡 button (needs device check); Automation still has no button.

---
## Session: 7 tracks + fade
- calcTH/trkHeads edited, `<style id="fadeTb">` appended before </body>. Unverified on device: fade height (38px), row height with 7 lanes.

---
## Session: 10 Insert lanes
- Edited `calcTH` (minLN 10) and `fadeTb` CSS (radius restored). Unverified on device.

---
## Session: first 5 Inserts bigger
- Touched every TH usage in the playlist (see PROJECT_STATE). If dragging/selection is off after lane 5, check LY/LI first. Unverified on device.

---
## Session: fade tuning
- Only the `fadeTb` style changed. Unverified on device (tune the 22px overlap / alpha values if needed).

---
## Session: line removal
- Only `fadeTb` changed (border removed, mask added on #pl). Unverified on device; if corners look less defined without the border, adjust the gradient alpha at 0px.


---
## Session: Pro parametric EQ
- Replaced the `eq` case in `makeFx` with `eqMake` (worklet `aseq`), added the graphic editor script `asEQ` at the end of index.html, hooked `paramsHtml`/`renderPanel`/popup class. See PROJECT_STATE for details.
- Unverified on device: touch precision of handles (hit radius 40 px), popup height on small screens, spectrum smoothness, how it sounds on real material. Please report (1) handle drag feel, (2) any click when moving points, (3) CPU with many tracks, (4) Auto Gain level.
- Old EQ params (low/mid/high/mf/q) are still read for old projects; once a band is edited they are ignored.
