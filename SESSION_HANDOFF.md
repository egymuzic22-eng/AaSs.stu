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
