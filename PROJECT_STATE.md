# AS.studio — PROJECT_STATE (CURRENT STATUS: **M5 PHONE-FIELD FIXES DONE (desktop Chromium only) — awaiting your phone test and explicit approval before anything else**)

# M5 — Phone field issues (Drums scroll/landscape, Playlist paste, instrument-change distortion, Pause/Resume) — index.html sha256 5acb82029280ee9757aa248448a26a0add85c9f5cb0b8ff39a5a51965f522e54
Base: M4 build 7454d9c53e0626aaee4b044e13a324e346b53a712a78cf51bbfe4a9c43d0b37b (verified before any edit). NO new backup was made (user instruction). Patches: patches/p1_drums.py, p2_playlist.py, p3_audio.py (+ two small follow-up edits). Desktop headless Chromium only — NOT the OPPO A5 Pro 4G.

## Causes found (measured, not assumed)
1. Drums grid moved with the playhead: `seqCur()` re-set the scroll offset whenever the playhead left the view. Names were drawn in a pinned column, so only the grid scrolled.
2. Long press on an empty Playlist cell started the selection box (empty box -> "no items inside the selection"); double-tap on an empty cell opened the paste menu (patMenu).
3. Distortion/stutter/heaviness after changing the instrument (NOT the mixer): the "Pro" instruments render each (instrument, pitch, length) sample synchronously on the main thread at the moment the note is scheduled, and `mbStep` schedules a whole pattern repetition at once. After a change nothing is cached, so one scheduler tick rendered every note: measured on desktop 661 ms freeze, with the CPU throttled 6x 4741 ms. The audio clock kept running, the scheduler fell behind, late notes fired together in a burst (loud, harsh) and drum steps dropped (cut-outs). Extra defects: the warm-up (`proPre`) built cache keys that did not match the playback keys for sustained instruments (it warmed the wrong samples), warmed only the open pattern, and ran on the main thread; no polyphony limit.
4. Ghost notes after Pause/Resume: `melNodes` (handles used to cancel scheduled notes on Pause/Stop) was cut with `splice(0,150)` once it passed 300 entries, which dropped handles of notes still scheduled in the future; Pause could no longer cancel them, so they kept playing ("random notes") until their repetition ended. Measured: 576 scheduled notes -> 162 not cancelled on Pause. The same bug existed in the editor Preview (`nodes.splice`). The freeze on Resume is cause 3.

## What changed (index.html only)
- Drums: no auto-scroll with the playhead; the name column is part of the scrolling world, so dragging on the names OR on the grid scrolls both together (names are no longer pinned); vertical scroll, tap-to-paint, long-press reorder unchanged. Piano Roll and Playlist untouched.
- Drums landscape: new button at the top of the Drums window (phone + two opposite arrows). It opens a full-screen overlay laid out as landscape inside the portrait phone (CSS rotation, no real rotation needed; if the phone is really turned it uses the plain layout). Grid width = whole screen (802 px on this phone: 34 steps visible, 20 px cells as before), 120 px name column (long names wrap on two lines), play button + pattern bar moved into the overlay, full touch editing (coordinates are mapped through the rotation), dialogs/toasts rotate with it. The same button (in the overlay) returns to portrait. Limitation: 8-10 bars cannot be shown at once without shrinking the cells (34 steps = about 2 bars at once); the grid and names scroll together by finger.
- Playlist: long press on an empty cell pastes the pattern selected in the pattern bar (drums or melodic) at that bar/track, no menu (`patPutAt`, one Undo step). Double-tap on an empty cell no longer opens the paste menu: the 2nd tap arms the selection box (drag over items); a bare double-tap shows a hint. Box menu: new "✂ نقل (قص ثم لصق)" (cut, then "لصق المجموعة هنا"/"لصق عند المؤشر"). Selected items are drawn with a cyan tint, thick outline and a check badge. Double-tap on a Clip, press-and-hold on a Clip (menu/drag), single tap cycle unchanged.
- Pattern pill (new, pinned under the title bar): ‹ ● Pattern N k/n › ＋ — arrows switch the current pattern, ＋ adds, tapping the name opens the pattern list.
- Instrument loading: sample rendering moved to a Web Worker built from the same engine source. While the transport runs, a note whose sample is not loaded yet plays the basic voice instead of blocking (then the real sample from the next time); idle auditioning, hold-keys and the offline Export keep the exact previous synchronous render (so golden fingerprints are unchanged). Warm-up now uses the same keys as playback, covers every pattern used in the Playlist, and runs on instrument change, project edits, project open, and Play/Preview start (toast "⏳ بحمّل صوت الآلة…" / "✓ صوت الآلة جاهز"). Notes already more than 150 ms late are dropped instead of firing in a burst. Polyphony limit (voice stealing, 30 ms fade of the oldest started voice): 24 on 4-core/low-RAM devices, else 32; normal playback never reaches it. No Worker available -> old synchronous path.
- Pause/Resume: `melKeep/melTrim` — a handle is dropped only when its note is long over, so Pause/Stop cancels every scheduled note (Playlist playback and editor Preview).
- Not touched: Auto-Tune, EQ, Mixer, effects, Export, save format (no new project fields), recording.

## Tests (desktop Chromium)
Baseline before any edit: all 33 files green (t11d 5/5, t12 4/4 golden). After: same files green + new t22_m5_playlist (8/8), t23_m5_drums_ui (8/8), t24_m5_audio (7/7). t20_clip_editor: ONE assertion updated on purpose (the user changed the behaviour): "double-tap on an empty cell opens the add menu" -> "opens no menu (selection box)"; every other assertion unchanged. golden_m0.json unchanged (sha dd6b6830…). t24 numbers: 6x slower CPU after an instrument change: max scheduler gap 429 ms (before 4741 ms); 6 lanes x 96 notes: 0 notes left playing after Pause (before 162); polyphony cap 24 (80 simultaneous sustained notes -> 24 voices).

## Not tested / still to verify on the OPPO A5 Pro 4G (no phone measurement was made)
Real finger feel of the Drums scroll and of the landscape layout (reading direction: turn the phone counter-clockwise), whether the landscape button/icon is clear, long-press (420 ms) paste feel vs. accidental pastes while scrolling, double-tap selection-box feel, real load time of an instrument on the phone (basic voice plays meanwhile), sound/heat/battery/CPU/RAM during long playback with stacked patterns, Pause/Resume near pattern ends and between clips.

# AS.studio — PROJECT_STATE (CURRENT STATUS: **M4 DONE (desktop Chromium only) — awaiting your review and explicit approval before any next phase**)

# M4 — Paste at the tapped place + Piano Roll note copy/paste — index.html sha256 7454d9c53e0626aaee4b044e13a324e346b53a712a78cf51bbfe4a9c43d0b37b
Base: Playlist->Editor build 7568d98ea7822265a5796d7519337523f0cfa14fa2377a165e77280e25e8bcc5 (frozen in AS_M4_BASELINE_BACKUP.zip, taken before the edit per the project's pre-phase backup policy; no other backup made). Patch: patch_m4.py. Desktop headless Chromium only — NOT the OPPO A5 Pro 4G.

## What changed (index.html only, 5 spots)
- Paste of a copied Clip on an EMPTY cell now lands on the TAPPED bar and track (menu entry "📋 لصق هنا (ميزان N · تراك M)"). Before: it landed at the cursor bar. If that cell is covered by a longer clip or already holds a clip it overlaps/stacks (M3-FL rules). Menu opened ON a clip: "📋 لصق عند المؤشر" = cursor bar on that clip's track (unchanged meaning). Old projects (tk=0): paste still goes to the nearest free bar with the "(أقرب مكان فاضي)" note.
- Real defect fixed: the group clipboard (GRPB) did not keep each block's track and pattern, so a group paste put every block on track 1 with pattern A. It now stores lns/pns.
- New: "📋 لصق المجموعة هنا" on an empty cell (pasteGrpAt): first bar at the tapped bar, topmost track at the tapped track, relative tracks and each block's pattern kept, no shift, one Undo step. The old "paste at cursor" entry of the box menu is unchanged.
- Piano Roll: new buttons "📄 نسخ" and "📋 لصق" beside "⬚ تحديد". Copy: selected notes (box select) are stored as deep copies with times relative to the first selected note (pitch, length and every field kept) in a session clipboard (window.NCLIP; not saved in the project; it works across patterns). Without a selection, copy enters select mode and says so. Paste: fresh deep copies go into the OPEN pattern, first note on the beat at the left edge of the visible area (clamped so the group fits), the pasted notes become the selection (drag to move), one history entry (Undo/Redo remove/restore exactly the pasted notes). A group longer than the pattern is refused with a message and nothing changes. Empty clipboard: message, nothing changes.
- NOT changed: clip keys/overlap/stacking, double-tap -> editor, pattern storage and the shared-pattern / pattern-Clone policy, Audio Engine, Auto-Tune, EQ, Mixer, Export, old projects, Preview.

## Tests (desktop headless Chromium; results_m4.txt)
- t11d_paste 5/5 (was 2/5). Of the 3 documented failures: 1 was a probe-printing artifact (it printed raw keys as bars; since M3 key = bar + lane/1024) - with barOf(key) in the probe it already passed on the old build (3/5); 2 were real and are now fixed (paste at the tapped bar/track; Roll note copy/paste). t11d assertions unchanged; M0 original in tests/archive_M0_t11d/.
- NEW t21_m4_paste 19/19: paste on empty cell, stacking, overlap onto a longer clip, on-a-clip paste, shared pattern/no pattern created, Undo/Redo/save-open, legacy nearest-free; group paste lands on the tapped bar/track with relative tracks and each pattern (before: track 1 / pattern A), group Undo/Redo; Roll: buttons, no-selection hint, empty clipboard, copy keeps relative timing/pitch/length (REAL pointer box-select on the Roll canvas), paste same pattern (independent copies), Undo/Redo, paste into another pattern changes only that pattern, overflow refused, pasted notes heard in every clip (+6 events for 2 clips x 3 notes), save-open keeps them. On the previous build t21 stops at the first Roll button (no copy/paste buttons).
- Regression on the M4 build, all unchanged: t7a 3, t7b 16, t7c 10, t7d 6, t8a 4, t8h 6, t9a 6, t9d 10, t9i 2, t10a 23, t11a 6, t11b 54, t11c 5, t11d 5, t11e 2, t11f 19, t11g 20 (also 6/6 clean runs under 2 busy loops), t12 golden 4/4, t13 14, tM1 19, t14a 18, t14b 8, t14c 14, t14d 7, t14e 6, t15a 13, t15b 7, t16 6/6, t17 15, t18 7, t19 10, t20 13; t8b/t8f no FAIL lines. No test deleted or weakened.
- Performance: no hot path touched (menu/gesture code and two Roll buttons); paste is O(notes); not re-measured, nothing in playStep/draw loops changed.

## Known limits
- Roll paste anchor = left edge of the visible area on the beat grid (no tap-to-place marker in the Roll); the user drags the selected pasted notes to the exact place. The Roll clipboard is per session (lost on reload), and notes cannot be cut (only copied).
- The Roll buttons make the header one button wider on a phone (it wraps); not checked on the OPPO A5 Pro 4G. Real finger box-selection not tested (pointer events only).
- Group paste onto a clip's cell (menu opened ON a clip) is not offered; use an empty cell or the box menu.
- Audio clips inside a pasted group still use the old per-lane overlap bump of grpPut.

## Needs the phone (PHONE_TEST_M4.md)

# AS.studio — PROJECT_STATE (CURRENT STATUS: **PLAYLIST->EDITOR STAGE DONE (desktop Chromium only) — awaiting your review and explicit approval before M4**)

# PLAYLIST -> EDITOR stage (after M3-FL) — index.html sha256 7568d98ea7822265a5796d7519337523f0cfa14fa2377a165e77280e25e8bcc5
Base: M3-FL build 53be302e5e9f45223ca337ecfd689d3b34c549992451b61270181400422368a0 (frozen in AS_M3FL_BACKUP.zip; no new backup made, as instructed). Patch: patch_clip_editor.py. Desktop headless Chromium only — NOT the OPPO A5 Pro 4G.

## FL Studio Mobile reference (official manual, checked this session)
Double-tapping a Clip opens the appropriate editor for the Clip type (Piano roll / Step sequencer / Automation / Wave); a short tap opens the clip controls (Copy, Del, Edit, More); tap-and-hold is the "right-click". The manual types by TRACK, and says nothing about a pattern holding both notes and steps. Not verified / not copied: single-tap on Playlist content switching an open editor.

## What changed (index.html only, 4 spots)
- patKind(pi): decides from the pattern's REAL content: melody notes -> Piano Roll; drum steps only -> Drums; both -> Piano Roll (Drums is one tab away); empty -> Drums. (Mixed/empty are AS.studio decisions: the FL manual does not define them.) Never uses the last editor, the clip name or position.
- clipEdit(key): makes the clip's pattern the active one through UP.sel (flush + melody swap), highlights the clip, opens the editor. No pattern is created.
- Double-tap on an existing Clip (top one, or the one reached by slow taps) opens its editor directly, no menu. Double-tap on an EMPTY cell still opens the add menu.
- The clip menu moved to press-and-hold + release without moving (FL: tap-and-hold = context menu). Single tap stays "select / go down the stack" (M3-FL). A real drag after the hold still moves the clip.
- Fixed a real defect: the menu item "عدّل الباترن" set PAT.pi and PAT.rows but NOT `melody`, so the Piano Roll kept the previous pattern's notes (and a later flush could write them into the new pattern). It now uses the same clipEdit path.
- NOT changed: clip keys, overlap/stacking, pattern storage, Patterns-sheet Roll/Drums opening, Clone semantics, Audio Engine, Auto-Tune, EQ, Mixer, Export, M4 items, old projects (tk=0 use the same path).

## Tests (desktop headless Chromium; results_ce.txt, results_before_ce.txt)
- NEW t20_clip_editor 13/13 (real pointer events on the Playlist canvas): every content type from a different active pattern, 9 opens (A,C,D,E,B,D2,C3,A,D), correct editor + PAT.pi + data (Roll: melody == PAT.mels[pi]; Drums: canvas equals a reference drawn by an independent route, plus a sanity check that the check can fail), no menu, no data change, no new pattern, clip still there/highlighted after closing; menu item path; Roll edit heard in all 3 clips of the shared pattern, Drums edit in both; Undo/Redo; save -> New -> open -> double-tap; clip Clone vs pattern Clone; press-and-hold menu, real drag, empty-cell menu; stacked clips (top first, slow tap goes down). On the M3-FL build t20 fails 5/13 (the double-tap opened the menu).
- Regression on the new build, all unchanged: t7a 3, t7b 16, t7c 10, t7d 6, t8a 4, t8h 6, t9a 6, t9d 10, t9i 2, t10a 23, t11a 6, t11b 54, t11c 5, t11e 2, t11f 19, t11g 20 (single run, no load), t12 golden 4/4, t13 14, tM1 19, t14a 18, t14b 8, t14c 14, t14d 7, t14e 6, t15a 13, t15b 7, t16 6/6, t17 15, t18 7, t19 10; t8b/t8f no FAIL lines; t11d 2/5 (M4, same 3 failures). No test changed or removed.

## Known limits
- The Roll check compares the data the Roll draws from (`melody`) with the pattern, not pixels; the Drums check compares canvases. Real finger gestures (double-tap timing, press-and-hold 420 ms) were simulated with pointer events only.
- Press-and-hold menu is a gesture change: anyone used to "double-tap = menu" must learn it (mention in the phone test).
- Opening a second editor while one is open, and FL's "tap Playlist content to switch the editor", are not implemented (out of scope).
- t11g was not repeated under CPU load this stage (no Preview code touched).

## Needs the phone (PHONE_TEST_PLED.md items below, at the end of the agreed group)
1 double-tap a melody clip -> Piano Roll with its notes; a drum clip -> Drums; mixed -> Piano Roll; empty -> Drums. 2 press-and-hold a clip and lift: menu opens; hold and drag: moves. 3 double-tap speed/feel, no accidental menu. 4 edit then close: Playlist shows the same clip selected, cursor unchanged. 5 shared pattern: edit in the editor, every clip of that pattern changes.

# AS.studio — PROJECT_STATE (CURRENT STATUS: **M3-FL DONE (desktop Chromium only) — awaiting your review and explicit approval before M4**)

# M3-FL — DONE (FL Studio Mobile Playlist policy: same-track overlap allowed + stacking). index.html sha256 53be302e5e9f45223ca337ecfd689d3b34c549992451b61270181400422368a0
Base: M3 closure build 181dceed15d9b6d65896602bb3be8ec9f02abda26f2572f417f2053daba42600 (frozen in AS_M3C_BACKUP.zip and AS_M3C_INDEPENDENT_BACKUP.zip, byte-verified before the edit). Reproducible with patch_m3fl.py; diff in M3FL_DIFF.patch. Desktop headless Chromium only — NOT the OPPO A5 Pro 4G.
Reference = FL Studio Mobile (behaviour, not look), per your decision.

## What changed (index.html only, ~10 spots; new system tk≠0 only)
- Two or more Clips may overlap on the SAME track, including the exact same bar (stack). blkFree() always returns true in the new system; legacy (tk=0) keeps the old global rule.
- Unique key per Clip: bar + lane/1024 + s/2^20, s = stack number 0..511 (exact in floating point; barOf = floor, pLane = round(frac*1024) stay right; JSON/IndexedDB round trip identical). Function keyNew(bar,lane,taken). Save format unchanged (same PAT.on/ln/pn, no new field). 513th clip on one bar+track is refused with a toast.
- Removed the M3-closure resize guard in commit(): a Drums step / first melody note / Roll bars / per-block melody switch that lengthens a Pattern into a neighbour is now ALLOWED and both Clips play. snap().ov / tkOv() kept for diagnostics only.
- Draw order = PAT.on order (newest on top). Picking: blkAt = top; blkPick(): repeated SLOW taps (>=380 ms, <4 s) on the same overlap go down the stack and wrap; a double-tap (<380 ms) still opens the block menu for the shown one; the picked clip is highlighted (single selection). Long-press drag uses the same pick.
- Create / move / drag-copy / group paste / clone / menu paste: all use keyNew; no more "no room" refusal, no shift on group paste.
- NOT changed (assumptions from FL_POLICY_PLAN.md defaults): manual conversion of old projects (conflict still moves the later clip to the nearest free track; report/copy/undo as in M3); Pattern delete (all its Clips go, other Clips and the sound list stay); M2 Preview; playStep/view args; Audio Engine, Auto-Tune, EQ, Mixer, Export, recording; golden_m0.json (dd6b68302f3dea5c844642ded483898444acafbf0662d67cd239a9602346b3db) and all old backups.

## Tests (desktop headless Chromium; results_m3fl.txt, results_base.txt, results_before_new.txt)
- Baseline BEFORE the edit (M3C suite, closure build): t14a 18, t14b 8, t14c 14, t14d 7, t14e 6, t15a 11, t15b 7, t11c 5, t13 14, tM1 19, t16 6/6, t11d 2/5 (M4).
- After: t7a 3, t7b 16, t7c 10, t7d 6, t8a 4, t8h 6, t9a 6, t9d 10, t9i 2, t10a 23, t11a 6, t11b 54, t11c 5, t11e 2, t11f 19, t11g 20, t12_golden 4/4, t13 14, tM1 19, t14a 18, t14b 8, t14c 14, t14d 7, t14e 6, t15a 13, t15b 7, t16 6/6 (vs frozen M2), t17 15, t18 7, t19 10; t8b/t8f ran without FAIL lines (they print measurements only); t11d still 2/5 (M4 target, same 3 failures as before).
- t14a and t15a were UPDATED because the policy changed (refusal specs became "allowed / kept / both heard / Undo exact"); originals kept in tests/archive_M3_policy/; t14_common.js __put now uses keyNew when present. No test deleted or weakened otherwise. t17/t18/t19 and the updated t14a/t15a FAIL on the closure build (before-evidence, results_before_new.txt).
- New: t17_fl_stacking (exact stacking doubles the sound; keys; 512-stack limits at bar 0/lane 0, bar 5000/lane 1023, lane 513 incl. JSON round trip; top-first + cycling; REAL pointer taps on the canvas; save/open/undo/redo; delete/move one clip of a stack; group paste; lane mute), t18_fl_playback_overlap (offline export == union of clips, real-time and mid-start vs an independent model, coverage geometry), t19_fl_legacy_delete (old project behaves as before; manual conversion + Undo/Redo; delete Pattern with stacked clips keeps the sound list; Undo/Redo/reopen exact).
- t11g under CPU load (1 core): load1 5/5; load2 9/11 clean on M3-FL vs 12/13 on the closure build. The failing assertion is a LIVENESS check ("was audible", rms 0) that starves with two busy loops; it also failed once on the closure build (other variant). No silence-after-stop assertion failed. Not proven to be identical rates.

## Performance (desktop, 1-core sandbox, NOT the phone; tM3_perf.js 3 runs each, tM3FL_perf.js 3 runs)
- Spread 150 clips (M3 layout), closure -> M3-FL: create 3.5-7.3 -> 0.4-1.0 ms; 200 drag moves 1.96-2.12 -> 1.84-2.16 s; blocksFor x1000 29-39 -> 22-30 ms; drawPL 9-17 -> 7.5-10 ms; playStep 82/218/82 -> 76/98/72 us; save 142-196 -> 123-164 ms; open 162-235 -> 155-205 ms. Same within noise.
- Stacked 150 clips on 30 cells (17.3 clips per bar on average): drawPL 9-15 ms, commit 0.6-1.2 ms, 200 moves 320-540 ms, save 162-228 ms, open 130-212 ms, keyNew 0.1 ms per 100 calls, playStep about 1.0-5.6 ms per step (roughly 56-320 us per Clip per step, noisy because every hit schedules audio nodes) - cost grows linearly with the number of clips covering a bar. Phone numbers unknown.

## Known limits / observations (not fixed on purpose)
- Pre-existing, not touched: a bare Drums step commit changes a Pattern's length without calling flatten(), so the exported length may lag until a later action (save, paste, open) recomputes it. t15a calls flatten() before its audibility check and says so.
- Leftover PAT.ln/PAT.pn entries of deleted keys stay (as before); keyNew reuses a freed key and overwrites them.
- Exact stacking doubles the loudness of that Clip like FL (two sounds playing); no automatic gain compensation.
- t11d (paste at the tapped place, Piano Roll note paste) is M4: still 2/5.
- Custom imported sounds were not exercised in the delete-Pattern test (built-in rows only); real finger gestures (long-press, slow taps) not tested; no phone test.

## Needs the phone (PHONE_TEST_M3FL.md; postponed to the end of the agreed phase group)

# AS.studio — PROJECT_STATE (CURRENT STATUS: **M3 CLOSURE REVIEW DONE (desktop Chromium only) — awaiting your review and explicit approval before M4**)

> **OWNER DECISION (after the closure review): adopt FL Studio policies completely, with the FL STUDIO MOBILE app (not the desktop program) as the reference** (policies, not look). Same-track overlap becomes ALLOWED (clips stack and both play), so the M3 same-track refusal and the resize guard are to be removed in the next phase "M3-FL". NOT implemented yet (token budget): the plan is in FL_POLICY_PLAN.md, to be executed in a NEW chat. The build in this folder (index.html sha256 181dceed15d9b6d65896602bb3be8ec9f02abda26f2572f417f2053daba42600) is still the closure build with the old M3 policy. Pattern delete: assumed to follow FL (clips of the deleted pattern are removed from the Playlist, sounds/rows stay) = current behaviour, no change unless the owner reports otherwise. Parked for later: mini Piano Roll preview inside the Drums row of a sound that was played in the Piano Roll (FL Channel Rack behaviour).


# M3 CLOSURE REVIEW (three points) — index.html sha256 181dceed15d9b6d65896602bb3be8ec9f02abda26f2572f417f2053daba42600
Starting point: the M3 build (71c39eab0397a1c05df56221af9723894f51d286cf56166ca8ae8abca40b32f, kept in AS_M3_BACKUP.zip, unchanged). Patch: M3C_DIFF.patch (M3 -> closure), script patch_closure.py. Project storage format, Audio Engine, Auto-Tune, EQ, Mixer, Export, old-project behaviour and the conversion mechanism were NOT touched.

## 1. Pattern resize / clip overlap  (real defect, fixed)
Cause: a pattern's length = max(drum steps length, melody bars if the pattern has notes and per-block melody is ON). Any edit of those (a drum step in a later bar, the first Piano-Roll note which brings the default 4 bars, the bars selector, the per-block-melody switch, hum import...) changes the length of EVERY clip that points to it; nothing re-checked the same-track overlap, so clips of one track could end up overlapping and sounding twice.
Fix (central, no per-editor patches): every edit ends in commit(); `snap()` now carries `ov` = list of same-track overlaps (`tkOv()`, new system only). If a commit introduces an overlap that the previous history state did not have, the edit is CANCELLED: the previous state is restored (`restore(hist[hi])`), no history entry is added, toast "⚠ التعديل اتلغى: الباترن X هيبقى N ميزان وهيتداخل مع باترن تاني على نفس التراك … قصّر الباترن أو حرّك المقطع التاني". Nothing is moved, deleted or merged; clips keep pointing at the shared pattern; overlaps between DIFFERENT tracks stay allowed; old projects (tk=0) are untouched (no guard); a pre-existing overlap (e.g. from an old conversion) is not blocked, only NEW ones. Undo/Redo and project open do not run the guard. Consequence to know: adding the first melody note (default 4 bars) to a 1-bar pattern whose clips sit back to back is now refused until you set the melody to 1 bar or move the neighbours.
Tests: t15a_resize_guard 11 (M3 build 5/11 -> closure 11/11).

## 2. Pattern deletion  (finding: not what the previous report said; NOT changed - decision needed)
What the code really does: the old "delete -> clips go back to Pattern A" handler (~line 1295) is DEAD code (the pattern bar is re-bound by the Patterns module; there is no delete button in the bar; verified in t15b). The only live delete is Patterns sheet -> Delete (two taps) = `UP.del()`, which REMOVES the Playlist clips of the deleted pattern (toast "removed N from Playlist"), re-indexes the clips of later patterns, keeps every other clip untouched. My previous report ("deleting a Pattern returns its clips to A, may create an overlap") was therefore wrong; sorry. Because clips are only removed and others only re-indexed, deletion can never create an overlap (tested).
What was fixed (safe, no semantic change): UP.del was not all-or-nothing - an exception in the middle (after the pattern and its clips were already spliced out) left the project half deleted. It is now wrapped: on any exception the whole PAT is restored from a snapshot taken before, with a toast "⚠ حذف الباترن فشل — المشروع رجع زي ما كان". Undo/Redo restore the exact previous/next project (tested), save/reopen identical.
Decision for you (not taken by me): your rule "never delete clips" differs from the approved delete behaviour (clips of a deleted pattern disappear). Options: (a) keep as is (undoable, count shown); (b) refuse deleting a pattern that still has clips (message with count) - safest data-wise; (c) re-point its clips to another pattern - needs a rule for same-track overlaps and for which pattern, i.e. a design decision. I recommend (b) if you want zero clip loss. Waiting for your choice.
Tests: t15b_pattern_delete 7 (M3 build 6/7: failure injection left a half-deleted project; closure 7/7).

## 3. t11g flaky test  (real product latency, fixed; assertions untouched)
Reproduced deterministically under load (single-core box, 1-2 busy loops): M3 0/7 clean runs, M2 reference 1/3 clean (so pre-existing, not M3), no load 3/3 clean. Failing assertion only for the 'close' and 'pattern' variants: "the pending hit is NOT heard after the stop". Cause: the Preview detected "editor closed / pattern changed" only from its own polling timer (alive() in setInterval), so the gate that silences scheduled-but-not-started hits closed one timer tick (+ load delay) after the user action; with a 70-90 ms look-ahead a busy main thread let the hit start first (the 'stop' variant, already synchronous, never failed). It is a real latency on a slow phone, not only a test artefact.
Fix: stop the Preview synchronously at the source: `sel()` (pattern change), `toggleWin('beat',false)`, `FW.closeOthers` (closes Drums window and the Roll). Results (results_t11g_load.txt): closure build 5/5 at load1 and 5/5 at load2, all 20/20. t11b 54/54, t11f 19/19, t11g 20/20 unchanged assertions.

## Tests on the closure build (results_m3c.txt, desktop Chromium)
t7a 3, t7b 16, t7c 10, t7d 6, t8a 4, t8h 6, t9a 6, t9d 10, t9i 2, t10a 23, t11a 6, t11b 54, t11c 5, t11e 2, t11f 19, t11g 20, t12_golden 4/4, t13 14, tM1 19, t14a 18, t14b 8, t14c 14, t14d 7, t14e 6, t15a 11, t15b 7, t16 6/6 (vs frozen M2). t11d (M4) unchanged 2/5. Perf: same as M3/M2 (create 5 ms, drawPL 8-9 ms, 200 moves 1.5 s, save 105-110 ms, open 125 ms, playStep 67-73 us). Page errors 0. A one-off t15b undo mismatch during development was the TEST comparing the selected-pattern index (selection is only part of history when something commits); fixed in the test by committing after selecting, not an app defect.
Not run: t9b, t9c, t10b, t8d, t8e (no historical builds); t16 vs real M0 baseline.
Remaining limits: see M3 section below. Needs the phone: see PHONE_TEST_M3.md (items 11-13 added).


# AS.studio — PROJECT_STATE (CURRENT STATUS: **M3 DONE (desktop Chromium only) — awaiting your review and explicit approval before M4**; phone test on the OPPO A5 Pro 4G is postponed to the end of the agreed phases)

# M3 — DONE (several Clips per Track + per-Track overlap check). index.html sha256 71c39eabb0397a1c05df56221af9723894f51d286cf56166ca8ae8abca40b32f (starting point M2 = 5b0c5d48902ab987678d284ac40942ccdcc9dad555e23c547d1e4c3e467ee1f3, verified before any edit). Patch: M3_DIFF.patch (162 lines). Reproducible patch script: patch_m3.py (applies to the M2 file).

## Original problem
A Playlist block was identified by its START BAR (`PAT.on` = start bars, `PAT.ln[bar]`, `PAT.pn[bar]`) and `blkFree` checked overlap against ALL tracks. So (a) two clips could never start on the same bar on different tracks, (b) a clip on track 2 could not overlap one on track 1, (c) playback (`blockFor`) returned ONE block per bar. This was the real cause of t11c ("no room for drums"). Editing only the UI was not enough: data layer, overlap check, playback, drawing, selection and save all assumed one block per start bar.

## Approved design (no new storage system)
Same three fields (`PAT.on`, `PAT.ln`, `PAT.pn`), only the KEY changed in the new mode:
- Old projects (`PAT.tk===0`): key = start bar, exactly as before (global overlap check, later start wins on overlap).
- New system (`PAT.tk!==0`; `projNew` sets `PAT.tk=1`): key = `bar + lane/1024` (exact in floating point; lane < 1024). `barOf(k)=Math.floor(k)`, `keyOf(bar,lane)`, `pLane(k)` reads the lane from the key (fast, no string-key lookup) and falls back to `PAT.ln` for integer keys (lane 0 and legacy), `pnOf(k)=PAT.pn[k]`. Two clips may share a start bar on different tracks; overlap is checked per track only (`blkFree(bar,len,skipKey,lane)`, `blkNextFree(...,lane)`).
- Clip duplication / move / copy / group paste / Clone-next-to / "change pattern" never create a Pattern (`PAT.bank` untouched). Pattern clone() (Patterns sheet) is a separate operation and was not touched: new independent pattern, existing clips keep pointing at the original.
- Playback: new `UP.blocksFor(bar)` returns EVERY block covering the bar (old mode: exactly `[blockFor(bar)]`). `playStep` loops over them (drum rows + `mbStep`), `mbPartial` (start from the middle) loops over them (`mbPartial1` = old body), `seqCur` picks the block of the selected pattern. `playStep(...,view)` (M2 Preview) and the `view` parameter are untouched; Preview never calls `blocksFor`/`blockFor` (tested).
- Flag handling (same pattern as `PAT.mb`): `projOpen` sets `PAT.tk=0` when the saved project has no `tk` (M2 and older projects) — NEVER converted automatically; `projNew` sets 1; `projSave` stores 1 for a session that never set it (fresh start). A project saved by M3 carries `tk`.
- Manual conversion (Patterns sheet, new button "🧩 مقاطع متعددة لكل تراك": OFF for old projects): `tkConvert()` shows the REPORT first (number of blocks, same-track conflicts and where each one moves, cross-track overlaps that will now sound together), cancel changes nothing and writes nothing; confirm first saves a copy `"<name> (قبل التحويل)"` (numbered if it already exists; if the copy cannot be saved the conversion is cancelled), then converts: no block is deleted or merged, a same-track conflict moves the LATER block to the nearest free track, then `commit()` so in-session Undo restores the old state. The copy opens as the exact old project. This is the only conversion mechanism; no automatic one.
- Edited code paths (all in index.html): helper block + movePat/blkAt/blkFree/blkNextFree/blkCopyEnd/pLane, endSecs, drawSel/selIn/grpStart/grpPut/Clone-group, patMenu (add/paste/clone/change pattern/phT), long-press drag object (`pdrag.k`), drawPL loop (`blkKeys`), playStep, mbPartial(+mbPartial1), blocksFor/UP/UPD exports, seqCur, projNew/projOpen/projSave, Patterns sheet button + `tkPlan`/`tkConvert`.
- NOT touched (diff-verified by function list): Audio Engine, AudioWorklet, Auto-Tune, EQ, Mixer/Inserts/FX, recording, export code, M2 Preview system, M1 instrument resolution, `view` parameter of playStep, golden_m0.json, all older backups.

## Tests (desktop headless Chromium; NOT the phone)
Baseline on M2 first (results_m3_base.txt): same as the documented M2 state (t11c 2/5, t11d 2/5, all others green; t11g is intermittent 19/20-20/20 under load, also on M2).
New M3 tests (t14_common.js shared scene): t14a_multiclip_track 18 (several clips per track; refusal on create/move/drag-copy/group paste on the SAME track; other-track overlap allowed; delete; shared pattern edit heard by all clips; clip duplication makes no pattern; clone() independence both directions) · t14b_save_restore 8 (save/New/open/save/open identical; saved tk=1; real page reload; undo/redo) · t14c_legacy_conversion 14 (old project renders the SAME event stream on M2 and M3; not auto-converted; saves as old; report content; cancel; copy; no block lost; restore copy; reopen; undo) · t14d_playback 7 (export: all clips == union of every clip alone; lane mute; coverage geometry; REAL-TIME playback bars 1-4 vs independent model; start from the middle) · t14e_preview_independent 6 (Preview never touches the Playlist).
Before (M2 build, results_m3_before_new.txt): t14a 12/18, t14b 5/8, t14d 2/7 (with a shim), t14c/t14d need `UP.blocksFor`/conversion (absent in M2); t11c 2/5. After (M3): 18/18, 8/8, 14/14, 7/7, 6/6, t11c 5/5.
Regression on the final M3 build (results_m3.txt): t7a 3, t7b 16, t7c 10, t7d 6, t8a 4, t8h 6, t9a 6, t9d 10, t9i 2, t10a 23, t11a 6, t11b 54, t11c 5, t11e 2, t11f 19, t11g 20 (one of 5 runs 19/20, the same intermittent timing assertion also seen once on M2 — see Known issues), t12_golden 4/4 (G1 1e-5, G2 bit-identical, G3 only inside the M1-allowed windows, G4 1e-5), t13 14, tM1 19, t16 6/6 (run against the frozen M2 build as reference because the M0 baseline build is still not available). t11d (M4) unchanged 2/5, see below.
Page errors: 0 in every run.

## Performance (desktop, tM3_perf.js, 150 clips, results_m3_perf.txt; M2 vs M3, 3 runs each)
create 150 clips 7-10 ms vs 5-6 ms · drawPL 8-9 ms vs 8-11 ms · UP.blocksFor x1000 14 ms vs 24-29 ms (+~0.01 ms per call) · 200 drag-moves (each redraws) 1.35 s vs 1.8-1.9 s (about +2-3 ms per move) · save 125-133 ms vs 125-137 ms · open 154-173 ms vs 169-176 ms · playStep 75 µs vs 74-76 µs · heap identical. t8b/t8f/tM2_perf: same as M2. A first version of M3 had drawPL 4x slower (string-key lookup of fractional keys); fixed by deriving the lane from the key.

## Known issues / limits (not fixed on purpose)
- t11d (paste at the tapped place, Piano Roll note copy/paste) is M4, unchanged and still 2/5. Its probe prints block keys as bars, so with the new keys the printed "bar" of non-lane-0 blocks is fractional; its assertions fail for the same M4 reason as before.
- Overlap is prevented on create/move/copy/paste/clone/change-pattern. Making an existing pattern LONGER (editing) so that it runs into the next clip of the same track is not blocked (same as before M3); both clips then sound.
- Deleting a Pattern remaps its clips to Pattern A (unchanged behaviour); this can create a same-track overlap if A is longer.
- t11g_drums_cancel assertion "pattern: the pending hit is NOT heard after the stop" is timing-sensitive on a loaded machine (seen 19/20 on M2 once and on M3 in 2 of ~8 runs); 20/20 when run alone most times.
- Not run (no historical builds): t9b, t9c, t10b, t8d, t8e (as in M1/M2), t16 vs the real M0 baseline.
- Projects saved by M3 (tk=1) opened in an OLDER build would read the fractional keys as bars: do not take M3 projects back to M2 or earlier (old projects open fine in M3).
- Stale files from an earlier unfinished M3 attempt were found in the work folder (index_m3.html and t14a_multi_clip.js / t14b_persist_legacy.js / t14c_playback.js / t14d_perf.js, results_m3_*.txt of that attempt); they were NOT used and are NOT in the backups.

## Needs the phone (PHONE_TEST_M3.md; postponed to the end)
Finger gestures for long-press drag / drag-copy on the same bar on two tracks, readability of two overlapping clips on different tracks, the conversion dialog on a small screen, performance on the OPPO A5 Pro 4G.


# AS.studio — PROJECT_STATE (CURRENT STATUS: **M2 DONE — awaiting your phone test (end of the agreed phase group) and explicit approval for M3**)

# M2 — DONE (independent Preview for Piano Roll and Drums). Desktop Chromium only; NOT tested on the OPPO A5 Pro 4G (deferred by the user to the end of the phase group).
Start point verified: uploaded index.html / PROJECT_STATE / SESSION_HANDOFF / PHONE_TEST_M1 are byte-identical to AS_M1_BACKUP.zip (SHA256SUMS all OK, tests folder identical to tests_phase7_to_M1.zip). A frozen read-only copy of M1 was kept and compared against.

## What changed (index.html only; sha256 5b0c5d48902ab987678d284ac40942ccdcc9dad555e23c547d1e4c3e467ee1f3; M1 was 21757ff2be0adcf3884086f8f512714d0bea3a6b5e3bce1c0f24b992a13b8d81; patch: M2_DIFF.patch)
1. `playStep(c,M,n,st,bar,t,view)` — optional 7th argument. With `view` omitted/undefined the old body runs untouched (Export, Playlist, startBeat call it with 6 args). With `view={k:'roll'|'drums',pi,L,nodes}`: roll => only the melody of pattern `pi` (instrument/envelope of that pattern, M1 optional args kept), drums => only the rows of pattern `pi`. The editor context is passed explicitly, no mutable globals.
2. New `window.PV` module (one `<script>` block at the end): own scheduler (30 ms tick, 0.15 s look-ahead), own clock `PV.t0`, own generation token (every callback checks it; stop/restart invalidates old ones), own melody-node list, own Drums step-cursor (canvas) and Roll playhead. It never touches `beatOn`, `cur`, `tlStart`, `phT`, scroll, LOOP, mixer or project data.
3. Roll ▶/■ (`data-pl` in openRoll) and Drums ▶/■ (`beatBtn`) now call `PV.toggle('roll'|'drums')` instead of the song transport. Roll button label and playhead follow the Preview. `seqCur` has a Preview branch first, song branch unchanged.
4. Song running when ▶ is pressed: the existing pause path `__asPlayToggle()` is used (position saved in phT, `uStop` set => NO auto-resume, also not by Auto-repeat). Stopping Preview leaves the song paused where it was; pressing Play resumes from that saved position.
5. Starting the song (`startBeat`, `playMix`) or recording stops any Preview first (wrappers, no-op when no Preview). Preview also stops when the editor closes, when the selected pattern changes, or when recording starts.
6. Removed the two old click hooks that set `window.__prevPat` (they made Preview ride on the song transport). `blockFor` itself is untouched.
7. Documented M0 defect fixed: ■ in Roll with Auto-repeat. Cause: Preview used the song transport, so the loop supervisor (`restart()` / `was&&!uStop&&LOOP&&raw`) restarted playback after the stop. Preview no longer sets beatOn/cur, so the supervisor never sees it.

## NOT touched (verified by diff): audio engine, AudioWorklet, Auto-Tune, EQ, Mixer/Inserts/FX, recording, export, save format, Playlist/Patterns structure, sample rate/quality settings. Project format unchanged, no new project fields.

## Tests (desktop headless Chromium)
- t11b 54/54 (M0 assertions unchanged: was 1/13 in M1; plus M2 extension). t11f 19/19 (new).
- Regression: t7a 3/3, t7b 16/16, t7c 10/10, t7d 6/6, t8a 4/4, t8h 6/6, t9a 6/6, t9d 10/10, t9i 2/2, t10a 23/23, t11a 6/6, t11e 2/2, t13 14/14, tM1 19/19 — all identical to M1. t11c 2/5 and t11d 2/5 unchanged (their SPEC failures belong to M3/M4, not fixed on purpose).
- t12 golden: G1, G2, G4 within tolerance; G3 changes only inside the allowed M1 windows (21/34, max diff 574.187 — identical numbers to the M1 build). golden_m0.json sha256 dd6b6830… unchanged, not regenerated.
- t16 optional params: 6/6 but run against the frozen M1 build because the M0 baseline build was not provided (not the same reference as in M1).
- Perf (results_m2_perf.txt, desktop, noisy): start latency median ~115 ms in both builds; stop-click handler cost 0.9 ms (M1 ~9 ms); 8 s steady task/script time and heap comparable; song `playStepUs` 69.7 -> 69.1 (no change); 0 leaked timers/rAF after 10 cycles.
- NOT run: t9b, t9c, t10b (need old backup builds). tM2_perf's "audible tail" column was unreliable and is not reported.


## M2 FOLLOW-UP — cancel Drums hits that were scheduled but not started (DONE, desktop only)
Problem: after ■ / closing the editor / changing pattern, drum hits already scheduled inside the 0.15 s look-ahead still sounded (`hitRow` returns no handle). Proven first: new test t11g FAILED on the previous M2 build (rms 0.218 still heard 40 ms after ■, same for close and pattern change).
Fix (index.html, 2 spots, Preview only): in `playStep`'s `view.k==='drums'` branch the destination is `view.g(M[...])`; `PV.start` creates `view.g` = one `GainNode` per mixer destination, owned by that Preview run (marked `__pvGate`). `PV.stop` (the single exit used by ■, editor close, pattern change, song/record start, restart) fades the gates to 0 over 10 ms and detaches them 60 ms later, so hits not yet started are silenced and nothing from an old run can leak into a new one (a restart builds new gates). `hitRow`, `hit2`, the mixer, the engine, Playlist, recording and Export are untouched; `playStep` without `view` is byte-for-byte the old path (Playlist drums still go straight to the mixer inserts, verified by t11g).
Bound: ■ is silent within ~40 ms in the test; editor close / pattern change are detected by the 30 ms Preview tick, so silent within ~70 ms. Hits already sounding at ■ are faded in 10 ms (no click).
Tests: t11g 20/20 (new; real audio RMS via a tap on everything feeding ctx.destination; pending hit proven to exist at stop time; stop / close / pattern change; restart after stop audible and from the start; every Preview hit goes through the gate; Playlist drums bypass the gate and stay audible after a Preview). Previous build: 14/20. Re-run after the fix: t11b 54/54, t11f 19/19, t11a 6/6, t11e 2/2, t7a-d, t8a, t8h, t9a, t9d, t9i, t10a, t13 14/14, tM1 19/19 all unchanged; t11c 2/5 and t11d 2/5 unchanged (M3/M4); t12 G1-G4 identical to M1 (G3 21/34, max diff 574.187; golden_m0.json untouched); t16 6/6 vs frozen M1 (M0 baseline build still not provided). Perf re-probe is noisy; the untouched song path moved as much as Preview did (no attributable change).
M2 is CLOSED. Not started: M3.

## Known limits / deferred (NOT implemented, outside M2)
- (RESOLVED in the M2 follow-up below) drum hits inside the look-ahead window could not be cancelled.
- Preview ignores Playlist lane mute (no lane) and applies the existing melody-mute `PAT.mm` / drum-mute `PAT.pm`; rows with a start bar (`R.from`) follow the old absolute-bar rule.
- Preview is refused while recording. `ctx.onstatechange` auto-resume does not cover Preview (AC() is outside M2): if Android interrupts audio mid-Preview, press ▶ again.
- t11c ("no room for drums"), t11d (paste location / Roll note copy-paste) remain M3/M4 work.

# AS.studio — PROJECT_STATE (CURRENT STATUS: **M1 DONE — awaiting phone test and explicit approval for M2**)

# M1 — DONE (instrument/envelope follow the PLAYED pattern; no phantom melody). WAITING for the user's phone test + explicit approval before M2.
index.html changed: sha256 21757ff2be0adcf3884086f8f512714d0bea3a6b5e3bce1c0f24b992a13b8d81 (M0 original: 66dfe1aba62fee283e258bfc3f40ec3532dc8133a26043d020bd1c5b60dfd2c5, kept untouched in AS_M0_BASELINE_BACKUP.zip). Net +2 lines, 9 hunks (see M1_DIFF.patch).
Edits: (1) `melNote` three layers (L1181 classic/playInst wrapper, L1760 base, L2045 PRO wrapper) take optional `inst` (and `env` for the PRO layer); omitted/undefined => old behaviour (global `melody.inst`). (2) `proPlay`/`proMake`/`envOf` take an optional envelope source (the ADSR is stored per instrument in `melody.env` and was ALSO read from the selected melody: same defect class, so included in M1). (3) `mbStep` and `mbPartial` pass `m.inst||''` and `m.env||{}` of the pattern being played. (4) `flush()` / `afterLoad()` no longer CREATE a melody from an untouched placeholder (`{notes:[],bars:4,inst:'piano'}` while `PAT.mels[pi]` is empty); existing melodies are written exactly as before. Not touched: melPump (legacy mb=0 path), roll/live preview, mixer, Auto-Tune, engines, export `mix()` code, project format.
Correction to an earlier statement: a pattern duplicate feature DOES exist (`clone()` inside the pattern manager, copies drums+melody independently). The M4 plan item becomes "label/document Clip copy vs Pattern copy", not "create".
Tests (Chromium desktop, NOT the phone): t7a 3/3, t7b 16/16, t7c 10/10, t7d 6/6, t8a 4/4, t8h 6/6, t9a 6/6, t9d 10/10, t9i 2/2, t10a 23/23; t11a 6/6 (was 2/6), t11e 2/2 (was 1/2), t13 14/14 (baseline 13/14), tM1 19/19 (baseline 3/19), t16 6/6, t12 G1-G4 4/4 (G3 changed only inside the allowed windows). Still failing by design (M2/M3/M4): t11b 1/13, t11c 2/5, t11d 2/5 — identical to baseline. t8b/t8f are measurement scripts: playStepUs 94.7 (M0) vs 94.2 (M1), save 1954 vs 2026 ms, open 1993 vs 1918 ms (desktop noise level). NOT RUN: t9b, t9c, t10b, t8d, t8e (need old builds that were never provided).
Known remaining / documented, not touched: Roll ▶/■ and Playlist cursor (M2), lane overlap "no room" (M3), paste target (M4), `openRoll` writes `inst:'piano'` onto an existing melody that lacks `inst` (changes saved JSON only if the Roll is opened on it), live roll preview and `__proHold` still use the selected melody by design.
Backup of the M1 result: AS_M1_BACKUP.zip (independent of the M0 archives).

---

**PLAN REV 2 — APPROVED WITH CONDITIONS (no code change yet; M1 still needs the user's explicit "go"):**
1. Pattern = shared composing unit. Copying a Clip makes another Clip pointing at the SAME pattern (edits affect all). Copying a Pattern (independent data) is a different action; no such feature was found in the current code (grep) -> planned in M4 as a separate menu item; UI must label the two clearly.
2. `PAT.tk`: old projects keep old overlap behaviour; new projects start on the new system; conversion is manual and explicit, shows an overlap report first, never deletes or merges a Clip, saves an automatic copy "<name> (قبل التحويل)" before converting, plus in-session undo; test: convert -> save -> reopen.
3. WAV goldens: noise = max |window energy difference| between two renders of the same build (measured ~1e-5); tolerance = max(1e-3, 20 x noise); comparison is window by window (2000 samples), not total energy; keep the mutation-detection check; G3 may differ only inside the windows where blocks of non-selected patterns sound (mask to be defined as M1 step 0, from the baseline); any other window difference = failure.
4. Optional `inst`/`view`/`dst` args must not change behaviour when omitted or `undefined`: dedicated regression test (t16) + goldens G1/G2/G4 + t7-t10 + t13.
5. M1 only (instrument from the played pattern + no phantom melody). Stop and report after M1.
6. Independent backup: AS_M0_BASELINE_BACKUP.zip (read-only, SHA256SUMS). Never replace the reference fingerprints with newer ones.
M1 step 0 (before any code edit, tests only): G3 expected-window mask, t16, checksum guard for golden_m0.json.


**M0 addendum (still no code change):** added `tests/t12_golden.js` + `golden_m0.json` (4 reference renders G1 legacy mb=0, G2 per-block same instrument, G3 per-block mixed instruments with pattern 0 selected, G4 swing/mute/lanes) compared by 2000-sample window energy (render noise ~1e-5, so a hash is unusable; t11a was changed from hash to window comparison). Detection verified on a throwaway mutated copy. Finding: `melNote` is a chain of THREE wrappers (L1181 classic/playInst, L1760 base, L2045 PRO) each reading global `melody.inst` — M1 must thread the instrument through all three. Another: legacy projects may contain overlapping blocks on different lanes ("later start wins"); M3 must be gated by an explicit flag so old projects sound the same.


# M0 — failing tests for the current pattern/track/preview defects (NO code change)
`index.html` is byte-identical to the previous build (sha256 66dfe1aba62fee28…). Added tests/t11a..t11e + t11_common.js + t11_all.sh + BASELINE_M0_*.txt. Tests assert the DESIRED behaviour (SPEC) and print mechanism evidence (probe). Headless Chromium 360x802 only — NOT the phone.
| Bug | Test | Baseline | Proven cause (probe output) |
|---|---|---|---|
| Guitar sound changes after Drums | t11a | 2/6 | `melNote` reads `melody.inst` of the SELECTED pattern: guitar block rendered with `pluck` when A selected, `tri` when drums pattern B selected, `piano` after opening the Roll on B; exported WAV hashes differ |
| Playlist cursor moves from Roll/Drums | t11b | 1/13 | Roll ▶ and Drums ▶ call the song's `startBeat()`: tlStart reset, playhead 82.5px -> moving, phT 1.5 -> 0, Playlist scroll 600 -> 0, whole song heard (other pattern's notes) |
| (new) Roll ■ does not stop preview while Playlist loop is ON (default) | t11b | included | `stopBeat()` called directly (no `uStop`), loop restarts it; still playing 1.7 s after stop |
| "No room for drums" | t11c | 2/5 | `blkFree` ignores lanes; `blockFor` returns one block per bar; `PAT.on/ln/pn` keyed by start bar -> guitar+drums on two tracks at the same bar impossible; export has 4 melody notes, 0 drum hits |
| Paste fails / misplaced | t11d | 2/5 | paste target = global playhead `phT`, not the tapped cell (tap bar 7/track 3 -> pasted bar 2; stack on track 2 -> bar 3, "nearest free"); Piano Roll has no note copy/paste at all |
| Pattern/instrument interference | t11e | 1/2 | opening the Roll on the drums pattern writes a phantom melody into data: `PAT.mels[1]: null -> {notes:[],bars:4,inst:'piano'}` |
Older suite on the unchanged build: t7a 3/3, t7b 16/16, t7c 10/10, t7d 6/6, t8a 4/4, t8h 6/6, t9a 6/6, t9d 10/10, t9i 2/2, t10a 23/23. NOT run: t8b/t8d/t8e/t8f (perf/pixel), t9b/t9c/t10b (need backup files).
Next: M1 only after approval of the M0 report (order and architecture in that report).

---

# AS.studio — PROJECT_STATE (CURRENT STATUS: FINAL POLISH ROUND DONE — stable build ready for the final phone test · Roadmap Phases 1-8 ALL IMPLEMENTED IN CODE + Playlist melody-per-block addendum DONE and tested on desktop · Phases 4-8 NOT tested on the phone — user will test everything at the end and ask for fixes)

Phase order: 1-3 done · 4 closed in code · 5 Playlist+patterns DONE in code · 6 loop-restart delay DONE in code · **7 integration/saving/old projects DONE in code** · **8 performance + final report DONE in code (measured headless, not on the phone)**.

# FINAL POLISH ROUND (after closing Phases 1-8) — DONE in code, tested on desktop only
No new phase was started. Backup: `index.backup_before_final_polish.html` (= result of the melody-per-block addendum). All earlier backups kept (phase1..8, blockmel).
## Changes (index.html) and why
1. **projNew resets mute flags** (`PAT.pm=false; PAT.mm=false; PAT.lm=[]`). Cause: `projNew` rebuilt patterns/blocks/mixer but never touched these three flags, so mutes of the previous project leaked into the new one (also true in the Phase-7 backup). Safe because it runs only inside New Project: `projOpen` replaces the whole `PAT` from the record, so saved projects keep their own mutes, and old records without the flags still open unmuted. Save format unchanged.
2. **Start from the middle of a block / melody repetition** (`mbPartial`, called once from `startBeat` when the start step k>0). Cause: the per-block melody is scheduled by `mbStep` only on the first bar of each repetition, so after a mid-start the rest of the current repetition was never scheduled. Now, once at start, it schedules (a) notes of the current repetition that start at/after the start point at their exact time, (b) notes already sounding at the start point from the start point with the remaining length (they are re-attacked, not resumed mid-waveform). It does nothing when the start is exactly on a repetition start (then `mbStep` handles it) so notes can never be doubled; it respects lane mute, melody mute, gaps between blocks and block end. Export always starts at 0 and is untouched, so export == playback-from-0 still holds.
3. **Block preview repeats the drums** in blocks longer than their drums (`st[s%DL]` in `drawPL`). Chosen because it is a one-expression change inside the existing loop. Blocks not longer than their drums are byte-identical to the previous build; the long block's first bar is unchanged and later bars gained the repeated cells. Redraw time unchanged (24/29/41 ms at 4x throttle). The melody is still not drawn in the preview (needs new drawing code: not done on purpose).
## Test results (desktop headless Chromium, final build)
t7a 3/3 · t7b 16/16 · t7c 10/10 · t7d 6/6 · t8a 4/4 · t8h 6/6 · t9a 6/6 · t9b 8/8 · t9c 4/4 · t9d 10/10 · t9i 2/2 · **t10a 23/23** (projNew reset, saved/old project mutes, 7 start points: 0 s, 0.5, 0.75 held note, 1.25, 2.0 exact repetition start, 2.5, 3.2; no duplicated notes at any; gap between blocks; lane mute; melody mute; export = full list) · **t10b 4/4** (preview). JS syntax 20/20 blocks; 0 page errors in all runs.
Performance (4x CPU throttle, same stress project as Phase 8): open 1.08 s, save 0.69 s (Phase 8: 1.1 / 0.8); playStep 74 us (70); Playlist redraw 21-43 ms (60 blocks) — no regression.
## Still open / left on purpose
- Melody preview inside blocks (not drawn). Needs new drawing code; not a functional problem.
- A mid-start re-attacks held notes (new note with the remaining length); resuming mid-waveform is not possible with the current instrument code.
- Mid-start still snaps to the next 1/16 step (same grid the drums use; pre-existing).
- A melody note that is longer than its melody's own length and spills into the NEXT repetition is not re-sounded when starting inside that next repetition (rare).
- Anti-aliasing of drum cells in blocks differs slightly from before Phase 8 (intentional).
- Legacy projects need one press of the new button to use per-block melody (intentional).
## NEEDS the real OPPO A5 Pro 4G (nothing below is tested on the phone)
Playing from the middle of a block by tapping the ruler/seeking while stopped and while playing (feel + no double notes by ear); per-block melody sound on 2-3 patterns; an old project sounds as before; New Project after muting something; block preview zoomed in/out; Playlist smoothness; autosave not interrupting playback; Phase 4-8 checklists in SESSION_HANDOFF. The Chromium results are NOT a phone test.

# ADDENDUM TO PHASE 7 — Playlist melody per block (approved by the user) — DONE in code, tested headless
Backup: `index.backup_before_blockmel.html` (= Phase 7+8 result before this change). Earlier backups (phase1..8) all kept.
## What changed (index.html)
- Each Playlist block now plays the melody of ITS OWN pattern (not the selected one), looped inside the block. Same code (`playStep` -> `mbStep`) is used by live playback AND WAV export, so both give the same notes at the same times.
- Block length = max(drum length, melody length when the pattern has notes) (`plen`, also used by `UP.bars`/`blockFor`). Drums loop inside a longer block. A pattern with no notes adds no length.
- Compatibility: flag `PAT.mb`. Projects opened WITHOUT the flag (everything saved by builds up to Phase 8) get `mb=0` = exact old behaviour (selected pattern's melody looped over the whole song). Projects created/saved by this build carry `mb=1` (`projNew` sets it; `projSave` stores 1 if the flag was never set, so a project built in a fresh session does not flip to legacy on reopen). Nothing in old projects is deleted or rebuilt: only the flag is added.
- Migration/switch: Patterns sheet -> button `🎼 لحن كل بلوك: ON / OFF (مشروع قديم)`. Toggling changes only `PAT.mb` (verified: bank, mels, blocks, lanes identical before/after), is undoable, and stops playback.
- Without blocks (preview) and with `mb=0` the old global melody path is used unchanged (`melSt`/`melPump` only skipped when `mbOn()`).
- Mutes: lane mute silences the block's melody too; `PAT.mm` silences all block melodies; drum mute (`PAT.pm`) does not silence melody (as before).
## Tests (desktop headless Chromium)
- t9a: 2 patterns with different melodies, blocks repeated (0,1,3,4): export and live playback produce the same 8 notes at the expected times, although pattern 1 is not the selected one.
- t9d: melody shorter than drums (loops), melody longer than drums (block grows, drums loop), lane mute, melody mute, drum mute, empty-melody pattern, no-blocks preview: playback == export in all cases.
- t9b: overlap (later start wins) + repeat; toggle ON/OFF/ON leaves data identical; old-format project opens in legacy mode with the SAME melody events and block lengths as the previous build.
- t9c (the 0.25% question): see below. t9i: project built in a fresh session keeps `mb=1` after save+reopen.
## The 0.25% render difference — resolved
The earlier 0.25% came from comparing two renders with a sparse checksum while the drum noise generator (`Math.random`) differs on every render. Evidence: (1) two renders of the SAME old build differ by 0.022% (sum|x|), of the same new build 0.014%; old-vs-new 0.002% — i.e. smaller than the noise between two renders of one build. (2) With `Math.random` seeded identically, old build vs new build on the same legacy project: max sample difference 2.4e-7 (relative RMS 6e-8), exactly the float32 noise floor measured between two seeded renders of the SAME build (2.4e-7 .. 3.0e-7). Length identical (220500 samples). Conclusion: no change in the audio engine for legacy projects.
## Final review results (final build, all on desktop)
t7a 3/3, t7b 16/16, t7c 10/10, t7d 6/6, t8a 4/4, t8h 6/6, t9a 6/6, t9b 8/8, t9c 4/4, t9d 10/10, t9i 2/2; JS syntax of all 20 script blocks OK; 0 page errors in every run. Perf (4x CPU throttle, 60 dense blocks): Playlist redraw 21 / 43 / 42 ms (zoom out / mid / in) vs 300 / 163 / 227 ms before Phase 8.
## Known limits / open problems (NOT fixed — need your decision)
1. (FIXED in Final polish) **Medium-low, pre-existing**: New Project did not reset the mute flags `PAT.pm / PAT.mm / PAT.lm` (verified in the Phase-7 backup too). A muted drum/melody/lane stays muted in the next new project. Proposed fix: reset the three flags in `projNew`.
2. (FIXED in Final polish) Low: if playback started from the middle of a melody repetition inside a block, the notes of that repetition that lie before the start point are not played (they play from the next repetition). Proposed: schedule the partial repetition on start.
3. (drums repeat FIXED in Final polish; melody preview still not drawn) Cosmetic: in the Playlist a block longer than its drums showed the drums once and there is no melody preview in the block.
4. Cosmetic (Phase 8): anti-aliasing of drum cells inside blocks differs slightly from before (<=1.3% of pixels, more visible zoomed far out).
5. Legacy projects (all saved before this build) stay in the OLD melody mode until you press the new button once; this is intentional.
6. Test scripts that call `stopP()` directly bypass the loop's `uStop` flag and the loop restarts playback; the real Stop button (`pStop`) is fine. Not an app bug.
## Still needs the phone (not testable here)
Real listening check of per-block melody on a project with 2-3 patterns; old project opens and sounds exactly as before; toggle button feel; Playlist smoothness with many blocks; autosave not interrupting playback; everything in the Phase 4-8 checklists of SESSION_HANDOFF.

# PHASE 7 (integration / saving / old projects) — update entry
Backup: `index.backup_before_phase7.html` (= Phase 6 result).
## Found and fixed
1. **Stale-sample bug (real, reproduced)**: the per-context AudioBuffer cache (`BC`, key + version `v`) used `v` that restarted at 1 on every `unpack` / first `store` after New Project. Opening project B after project A in the same session could play A's replaced/imported sample (test: A=0.25, B=0.75, old build played 0.25 for B). Fix: one global ever-increasing counter `nv()` used by `store` and `unpack`.
2. **projOpen hardened**: `pat` / `st` are parsed and validated BEFORE anything is touched (a corrupt record now shows a toast and changes nothing). Missing `pat`, `st`, `clips`, `srcs`, `form` no longer throw: defaults are used (missing `st` = mixer reset like New Project; clips whose source is missing are skipped). The whole apply step is in try/catch: on an unexpected error the mixer/UI is rebuilt and a toast says "اتفتح ناقص". Before this, a record without `pat` or `st` threw and left the app half-opened.
## Verified, no change needed (headless Chromium)
- Save -> New Project -> Open round trip, AND save -> real page reload -> open (IndexedDB): PAT JSON identical (3 patterns, 3-bar pattern, names, colors, blocks, lanes, sound resolution/replacement), per-pattern melodies, custom + replaced sound audio (sample rate, channels, length, sample values), clips, BPM, mixer state, selected pattern; custom sample plays with its saved audio after reopening.
- Old records: pre-Phase-2 format (rows + on + pn only, no bank/mels/nm/col/cs/sm/ord, no csb, no takes): opens, rows go to pattern 1, old single melody lands in the selected pattern. Old project with overlapping blocks opens; later start still wins (documented behaviour).
- Export (`mix()`, WAV path): 3-bar pattern with an imported sample at bar 0 / bar 1 / bar 2: clicks at 0.109 / 2.609 / 5.109 s (expected 0.100 + n*2.5 s; constant +9 ms = processing/limiter, identical for every click), export length = full block length (6 s). Export uses the same `playStep` as playback, so multi-bar patterns and imported sounds are rendered.
## NOT changed on purpose (decision pending — see handoff)
- **Melody in the Playlist** (was: selected pattern's melody looped over the whole song): RESOLVED later in the addendum above with a compatibility flag, after the user's approval.
## NOT tested
Real phone; real file-chooser import + save + reopen on the phone; MP3/Stems/WebM export with custom sounds (WAV path only); undo/redo across a project open (history is reset on open, as before).

# PHASE 8 (performance + final report) — update entry
Backup: `index.backup_before_phase8.html` (= Phase 7 result).
## Measured first (headless Chromium, CPU throttled 4x to imitate a weaker phone; stress = 10 patterns x 16 bars dense, 12 imported sounds x 8 s stereo, 60-120 playlist blocks)
- JSON.stringify(PAT) 1 ms (124 KB); `autoSig` 10 ms; `playStep` ~70 us per step with 19 rows (~17 us unthrottled); drum canvas pan frame 54 ms avg (~13 ms unthrottled); samples 32 MB Float32 in `CSB` (+ one AudioBuffer copy per context).
- **Hot spot found: `drawPL`** (Playlist canvas): one `fill()` + `fillStyle` + `globalAlpha` per drum step per block. Profile: `fill` = 581 ms of 3 redraws.
## Changes (index.html)
1. **`drawPL` batching** (pattern blocks only): steps of one row are added to ONE path per alpha (normal / accent) and filled once (`roundRect` when available, `rect` otherwise); `RWX()` computed once per redraw instead of once per block. Same positions, sizes, colors and alphas. Redraw time (60 dense blocks, 4x throttle): zoom-out 333 -> 23 ms, mid 166 -> 31 ms, zoom-in 283 -> 43 ms. Pixel comparison old vs new (5 blocks, 3 zooms): same canvas size; 0.3% / 0.8% / 1.3% of pixels differ, max channel difference 13 / 26 / 51 (of 255) — only anti-aliasing of touching cells (more visible only when zoomed far out).
2. **Autosave deferral**: `autoNow(force)` does nothing while audio is playing/recording (`cur||beatOn||rec`), so the structured-clone of clips/samples into IndexedDB cannot glitch playback. `pagehide` and `visibilitychange(hidden)` still force a save. Idle autosave unchanged.
## Result on the same stress project (4x throttle)
Open: 5.4 s -> 1.1 s. Save: 2.0 s -> 0.8 s (mostly the Playlist redraws that open/save trigger).
## Regression (final build): Phase 6 loop: 6 cycles in 5.2 s, gap 0.000 s between cycles; windows Drums/Lyrics/Mixer/Piano Roll open; pattern create + undo; export of a 2-block project; all Phase 7 tests; 0 page errors; JS syntax of all 20 script blocks OK.
## NOT done / NOT tested
- Real OPPO A5 Pro 4G numbers (CPU/heat/battery, audio glitches, memory with many 8 s samples), real finger gestures, long-press timings.
- Not changed (no approval / no evidence): Playlist is still drawn as one big canvas (viewport-only drawing not needed at these numbers); no cap or warning on total imported-sample memory (12 x 8 s stereo = 32 MB; fine on 8 GB, but each autosave/save copies it); `latencyHint`, Auto-Tune, PSOLA, EQ, dynamics, sample rate untouched.

# FINAL REPORT (Roadmap 1-8)
| Phase | State |
|---|---|
| 1 UI / mixer basics | done, phone-checked earlier |
| 2 unified patterns (max 10, drums + melody + name + color) | done |
| 3 Piano Roll | closed in code; key latency answer (default vs 🛡 fast) still open |
| 4 Drums | closed in code, never phone-tested |
| 5 Playlist + long blocks | in code, phone test pending |
| 6 loop-restart delay | in code, gap 0 ms in headless, phone test pending |
| 7 integration / saving / old projects | in code + tested headless; 1 real bug fixed (stale sample cache); open of old/damaged records hardened |
| 8 performance | Playlist redraw 7-14x faster, autosave never runs during playback, open/save 2-5x faster on the stress project |
Open decisions: (melody per block: done, see addendum); drums start 0.1 s after audio when "beatMix" is on (pre-existing, same in export); Presets / "play beat while recording" / Automation buttons still have no entry point; Phase 3 latencyHint.

---

# AS.studio — PROJECT_STATE (CURRENT STATUS: Phase 4 CLOSED IN CODE by user decision (no phone test yet) · Phase 5 + Phase 6 IMPLEMENTED, NOT tested on phone — user will test everything at the end)

Phase order: 1-3 done · 4 closed in code · 5 Playlist+patterns DONE in code · 6 loop-restart delay DONE in code · 7 integration/saving/old projects · 8 performance/final report.

# PHASE 5 (Playlist + long pattern blocks) — update entry
Backup: `index.backup_before_phase5.html` (= Phase 4 result).
- New helpers (main script, next to `pOn`): `patLen(pi)`, `blkLen(b)`, `blkAt(bar,lane)`, `blkFree(nb,len,skip)`, `blkNextFree`, `blkCopyEnd`.
- Rule: one block per time position (engine `blockFor` plays one block per bar), so blocks may NOT overlap, in any lane. Moves stop at the neighbour; add/clone/paste refused or moved to the next free bar with a toast.
- Long blocks: hit-testing everywhere (long-press move, double-tap menu, box selection, selection outline) works on ANY bar of the block; moving keeps the grab offset; `endSecs/endBars` count the full block length (export/loop end); group Clone uses block length; group paste shifts to the first free place (toast says by how many bars).
- Single block selection: long-press highlights it (reuses `MSEL`, flag `single`).
- Paste of a single block now remembers WHICH pattern was copied (`PATCB={pn}`; before it pasted the currently selected pattern). Change-pattern is refused if the longer pattern would overlap the next block.
- Drag-copy (assumption: roadmap text was not attached): block menu `⧉ نسخ بالسحب` arms one copy-drag (`window.PCOPY`); next long-press+drag shows a dashed ghost (`window.PGH`) and leaves the original; release places the copy if free.
- Names: block menu `🏷 غيّر اسم الباترن` (uses new `UP.rename(i)`, a prompt); block menu title shows range and length.
## Tests (headless Chromium, mouse emulation, NOT the phone): 19/19 pass (script t_p5): block coverage, endBars, move by 2nd bar, no-overlap drag, lane change, double-tap on 3rd bar, clone next free (9), paste shift (12), add refused in small gap, box selection, drag-copy, group paste shift, 0 page errors.
## NOT tested: real finger gestures, undo/redo of these actions beyond existing `commit()`, old projects that already contain overlapping blocks (later start still wins).

# PHASE 6 (loop-restart delay) — update entry
- Measured cause (old file, headless): restart began AFTER the end, then `playMix` re-prepared and scheduled +0.15 s: gap 158 ms per loop and the drum steps around the boundary were lost (220 ms hole).
- Fix: look-ahead restart. A 25 ms interval in the loop IIFE schedules the next cycle 0.3 s before the end at the exact end time (`playMix(atT)`; old sources get `stop(at)`, old drum scheduler keeps running until the new one starts via end-token `beatMe/beatOld`, backing stops at the new start). `tlStart/phT/metronome` switch at the exact moment (`window.__loopAhead` guard prevents a double restart). Stop (`stopP`) also kills the old tail (`oldTail`).
- Result (same test, new file): gap 0.0 ms on every loop, drum grid continuous, no duplicated steps; stop inside the look-ahead window leaves nothing playing; loop OFF still stops at the end; 0 page errors.
- Not changed: when "beatMix" is on, drums/backing start 0.1 s after the audio (`startBeat(at+0.1)`), pre-existing behaviour, same every cycle. Tell me if you want it aligned.
- NOT tested: real audio on the OPPO (headless has no hardware), loop with backing track/melody/automation, very long projects, background/screen-off.

# PHASE 4 closing note
Closed in code by user decision; phone test of Phase 4 still pending (see handoff list).

---

# AS.studio — PROJECT_STATE (CURRENT STATUS: Phase 3 closed in code / awaiting phone check of latency; Phase 4 IMPLEMENTED, NOT closed — needs phone test)

## Target device (researched, GSMArena + OPPO pages)
OPPO A5 Pro 4G (CPH2711): Qualcomm Snapdragon 6s 4G Gen1 (SM6115, 11 nm), CPU 4x Cortex-A73 2.1 GHz + 4x Cortex-A53 1.8 GHz, GPU Adreno 610, 8 GB LPDDR4X, UFS 2.1, 6.67" 720x1604 IPS 90 Hz, dual stereo speakers, Android 15 / ColorOS 15, IP69. Consequences used in design: modest CPU -> canvas drawing only for the visible window (no per-step DOM), 8 s cap per imported sample, up to 2 channels stored. Not verified: Chrome/WebView audio latency of this phone, ColorOS background-kill behavior of the installed PWA.
(There are other phones called "OPPO A5 Pro" with Dimensity chips; the roadmap device is the 4G Snapdragon one.)

## Phase order
1 DONE · 2 DONE · 3 CLOSED IN CODE (latency item needs phone confirmation, see below) · 4 Drums IMPLEMENTED, untested on phone · 5 Playlist+patterns · 6 loop-restart delay · 7 integration/saving/old projects · 8 performance/final report.

# PHASE 3 closing note
Closed by the user's request. Everything codeable is done (see the Phase 3 entry). Remaining, only on the phone: confirm the key-press feel; if still late, switch the existing 🛡 mode to `fast` and/or approve changing the default `latencyHint` (technical conflict explained in the Phase 3 entry). No code change was made to latencyHint.

# PHASE 4 (Drums) — update entry
Backup: `index.backup_before_phase4.html` (= Phase 3 result).

## Items vs reality
| # | Item | Status |
|---|------|--------|
| 1 | 4 bright bars + 4 shaded bars | DONE (bright = max(4, ceil(len/4)*4), then 4 shaded; verified visually) |
| 2 | Horizontal drag reveals 4 new bars each time | DONE (view range +4 when the end is reached; tested 8 -> 12) |
| 3 | Pan in 4 directions | DONE (drag on grid = horizontal+vertical, drag on names = vertical) |
| 4 | Keep drawn items on pan / range change | DONE (tested) |
| 5 | Save real length and drawn bars | PARTIAL: real length = last bar containing a step (derived, saved with the steps). The view range (empty extra bars) is NOT saved, it resets to bright+4. A trailing silent bar cannot be expressed |
| 6 | Long-press + drag paints steps | DONE (260 ms long press; first cell decides paint/erase; dragging back shortens) |
| 7 | Works on all sounds | DONE (all rows, default and imported) |
| 8 | Number of steps follows drag distance | DONE |
| 9 | Remove Auto Fill Row | DONE (block and handlers removed) |
| 10 | `＋` button under the list imports a phone sound; new sounds go above the `＋` | DONE (tested with a real file chooser) |
| 11 | Keep original file name | DONE (shown without extension, full name kept in `PAT.cs[].fn`) |
| 12 | Double-tap name -> Replace Audio / Delete / Step Resolution | DONE. Delete on a built-in sound only removes its replacement; built-in sounds cannot be deleted (use mute) — decision, change if you want |
| 13 | Resolution options incl. every 2 and every 4 steps | DONE (1, 2, 4, 8, 16; per sound) |
| 14 | Long-press name + drag to reorder | DONE (edge auto-scroll while dragging) |
| 15-17 | Drums on unified patterns, several drum patterns, bars per pattern kept | DONE (rows live in `PAT.bank[i]`, new/cloned patterns get the custom rows) |
| 18 | No auto add to Playlist | DONE (Phase 2) |

## Data / code changes (index.html)
- `PAT.cs` custom sounds list, `PAT.ord` row order, `PAT.sm[id]={res,k}`; audio data in global `CSB[key]={sr,ch:[Float32Array],v}` saved in the project record as `csb` (new field; old projects load with none). Step arrays can be any multiple of 16; old 16-step patterns unchanged.
- New `<script id="drumEd">`: canvas editor replaces the DOM grid (`renderSeq`, `seqCur`, `audition`, `RWX` overridden/wrapped), `hitRow` plays sample or synth.
- `playStep` rewritten: uses `UP.blockFor(bar)`, so a pattern longer than 1 bar plays across the following bars; custom sounds route to the `perc` mixer channel.
- Playlist blocks are drawn as wide as the pattern length with all steps.
- Row editor: Auto Fill removed; shift/double/clear/random work with long patterns; empty sound selector hidden for imported sounds.
- **Preview**: when the Playlist has no pattern blocks, the Drums ▶ and the Piano Roll ▶ play the selected pattern's drums (looping its length) via `window.__prevPat`. This also closes the Phase 3 gap (drums were silent without a Playlist block).

## Tests (headless Chromium, mouse/touch emulation, NOT the phone)
Tap toggle; long-press paint 10 steps; drag back erases; 14 horizontal pans (view 8->12, content kept); length 6 bars; vertical pan; real file-chooser import of a .wav (name kept, row above `＋`); double-tap menu (3 actions); resolution 4 painting (steps 0,4,8); reorder with auto-scroll; playback over a multi-bar block (bar offsets correct, silent bars silent); preview only with flag; save pack/unpack round trip (11025 samples); new pattern gets custom row; delete removes row and bank data; Phase 1/2/3 regressions; 0 page errors; JS syntax OK.
## NOT tested
Real finger gestures on the OPPO (long-press timing vs scroll feel), performance with many bars/sounds on the A73 CPU, audible playback of imported samples (only scheduling verified), export (WAV render) with custom sounds / multi-bar patterns, full save-reopen through the real dialog, old project files from earlier versions.
## Known limits
- Playlist: clicking in the 2nd+ bar of a long block is treated as an empty bar; moving/deleting a long block is Phase 5. Overlapping blocks: a block starting on a bar overrides an earlier long block.
- Imported sounds are cut at 8 s and stored as max 2 channels at their original sample rate.
- Undo does not restore audio buffers of deleted imported sounds (the sound data stays in memory until reload).
- `R.from` ("enters from bar N") still counts global bars.

---

# AS.studio — PROJECT_STATE (CURRENT STATUS: Phase 3 IN PROGRESS — about 85%, NOT closed)

## Phase order (Roadmap) and status
1. Phase 1 — DONE (details below). 2. Phase 2 — DONE (details below). 3. **Phase 3 Piano Roll — PARTIAL** (see section). 4. Phase 4 Drums — not started. 5. Phase 5 Playlist + patterns — not started. 6. Phase 6 loop-restart delay — not started. 7. Phase 7 integration/saving/old projects — not started. 8. Phase 8 performance/sound/final report (OPPO A5 Pro 4G) — not started.
Rules from the roadmap still apply: one phase at a time, backup before each, test after each, no out-of-scope edits, PC-test success is not proof for the phone, technical conflicts are explained BEFORE implementing.

# PHASE 3 (Piano Roll) — update entry
Backup: `index.backup_before_phase3.html` (= Phase 2 result).

## Roadmap items vs. reality
| # | Item | Status |
|---|------|--------|
| 1 | Roll linked to unified patterns | DONE: roll edits the selected pattern's melody (`melody` = live copy of `PAT.mels[PAT.pi]`) |
| 2 | Key sound without perceptible delay | PARTIAL — see latency study |
| 3 | Study audio path/scheduling, fix cause without random buffer cuts | STUDY DONE, root cause found, main fix NOT applied (needs your decision) |
| 4 | Create/edit/preview several musical patterns | DONE (tested) |
| 5 | Notes + settings (instrument, bars, scale) independent per pattern | DONE (tested: notes, `inst`, `bars`; scale cache now refreshed) |
| 6 | Navigate/select patterns inside the roll | DONE: row `‹ ● name n/N › ＋` under the roll toolbar; tap the name opens the Patterns sheet |
| 7 | Preview without adding to Playlist | DONE for the melody: roll ▶ (`startBeat`) scheduled the selected pattern's notes with an EMPTY Playlist. Drums in that same preview were not separately measured |
| 8 | Keep timing / quantization / settings | `snap()`, note model and drawing untouched; no regression seen |

## Changes in index.html
- `melNote` live preview (`prev`) and `holdOn` (piano held keys) no longer add 20 ms / 10 ms of scheduling lead: they start at `ctx.currentTime`.
- `__rollRedraw` also rebuilds the cached scale set (`SCS`) so a switched pattern shows its own scale highlighting.
- patMgr: `openRoll` wrapper adds the pattern row (`rollNav`); `sel/redraw` create an empty `melody` if the roll is open and the selected pattern has none.

## LATENCY STUDY (headless Chromium; no real audio hardware)
- JS cost of a key press: ~0.3 ms (negligible). Scheduling lead before: 10-20 ms (removed).
- AudioContext is already created and `running` when the roll opens (the tap on the tab is the gesture), so the first key is not delayed by context creation.
- **Root cause of perceptible delay**: `AC()` creates the context with `latencyHint` = 0.25 s in the default mode (the "max" mode of the existing 🛡 ثبات الصوت setting); `fast` = 'interactive', `stable` = 'playback'. In the emulator `baseLatency` was 0.186 s. On the phone, the real output latency can only be read from the existing audio-diagnostics panel (baseLatency/outputLatency).
- **Technical conflict (decision needed, not implemented)**: lowering the hint for everyone risks crackling on the OPPO and conflicts with the "stability before speed" rule. Options: (A) test the existing `fast` mode on the phone and read the diagnostics; (B) after your approval, make `fast` the default only if the phone shows no underruns; (C) a separate low-latency context only for key preview — rejected for now because it would bypass the mixer/FX routing.

## Tests actually run (headless Chromium 360x802, touch emulation — NOT the phone)
Pattern row present in roll; create pattern from the roll; notes/instrument independent between patterns 1 and 2 and restored on return; empty pattern while roll is open does not throw; ▶ preview with empty Playlist schedules notes; key-press lead measured = 0 on both the hold path and the fallback path; 0 page errors; JS syntax OK; Phase 1 and Phase 2 regression tests re-run OK.
## NOT tested
Real touch feel / latency on the OPPO A5 Pro 4G; the preview with several simultaneous patterns' melodies (only the selected one plays by design); drums audio inside the roll preview; dragging notes after switching patterns by hand; saving and reopening a project with melodies in several patterns through the real save dialog (Phase 7).
## Known issues / limits
- The pattern row uses ~45 px of roll height (collapse the toolbar with the handle if needed).
- The Playlist plays only the selected pattern's melody; multi-pattern melody playback in the Playlist belongs to Phase 5.

---

# AS.studio — PROJECT_STATE (update entry: ROADMAP PHASE 2 — unified pattern manager)

Backup: `index.backup_before_phase2.html` (= Phase 1 result). Phases 3-8 NOT started.

## What changed (index.html only)
- **Data (additive, old projects load unchanged)**: `PAT.bank` (drum rows per pattern, existing) + new parallel arrays `PAT.mels` (piano melody per pattern), `PAT.nm` (custom name or null = auto "Pattern N"), `PAT.col` (color or null = default palette). The global `melody` stays the LIVE copy of the selected pattern; `UP.flush()` copies it into `PAT.mels[PAT.pi]` before project save, undo snapshot and pattern switch; `UP.afterLoad()` runs after load. Old projects: arrays are created on first use, current melody goes to the selected pattern.
- **Limit 10** (was 8, letters A-H). Pattern 1 exists at start and is selected. `＋` creates an empty pattern and selects it. Names auto-number by position; `PLET[i]` is now a Proxy returning the pattern name (menus and Playlist blocks show it).
- **Manager** (new `<script id="patMgr">` at end of body): the Patterns button opens a sheet with the list (color dot, name, number; tap = select) and New / Rename / Clone / Delete (tap twice) / Move Up / Move Down / Color. Compact bar in the Drums window: ‹ ● Name 1/3 › ＋ (tap the name to open the sheet).
- **Delete** removes that pattern's blocks from the Playlist and renumbers the rest; **Move** and **Clone** keep Playlist references correct (`PAT.pn`, `PAT.pch` remapped). Clone appends at the end.
- **Colors**: Playlist pattern blocks use the pattern color.
- **Item 10**: the drum grid no longer auto-places the pattern in the Playlist (two auto-add spots disabled).

## Tests (headless Chromium, not the phone)
Add/prev/next keep drums and melody separate per pattern; rename/clone/color/move/delete with Playlist remap OK; max 10 enforced and arrays stay in sync; old-format PAT upgrades; saved JSON contains mels/nm/col; 0 page errors; syntax OK.

## Known limits (by design, later phases)
- Only the selected pattern's melody is played by the Playlist/Piano Roll until Phases 3 and 5. Prev/next inside Piano Roll = Phase 3.
- Not tested on the phone; full save/reopen cycle through the real project dialog is for Phase 7.

---

# AS.studio — PROJECT_STATE (update entry: ROADMAP PHASE 1 — basic review, UI renames, mixer levels/size, bottom buttons, mobile-only)

Backup: `index.backup_before_phase1.html` (= file before this phase, byte-identical). To roll back, use it as index.html.
Scope: Phase 1 only (Roadmap items 1-8). No audio engine / Auto-Tune / PSOLA / EQ / dynamics / routing / FX change. Phase 2 (unified pattern system) NOT started.

## What changed (index.html only)
1. **Review (item 1)**: located every spot touched by the items below before editing (lane heads line ~568, `CHD`/`ST` defaults, `stripHtml`, `FH/FHT`, `ch.n` uses, bottom `#tabs`, `#pcBtn`/`applyLayout`, Punch-in button in the `udWrap` IIFE).
2. **Playlist lanes (item 2)**: head label `'Insert '+(i+1)` -> `'Track '+(i+1)` (the Backing lane label is unchanged).
3. **Mixer channel names (item 3)**: new helper `chName(c)` = `'Insert '+(index+1)` (next to `let sel`). Used for display only: filter-panel header (`#mpanel .ph`), add-filter menu title, filter popup title, Auto-Tune/preset toasts, the routing option list (`'مسار N'` -> `Insert N` in clip/pattern/melody routing choosers and their toasts, now `to Insert N`). Stored `ch.n` values (Arabic role names) are NOT changed, so old projects load exactly as before. Mixer strips themselves still show the colored numbers 1..N and `Master`.
4. **0 dB (item 4)**: default fader of kick/snare/hat/perc/mel changed from .85/.85/.8/.85/.85 (-4.8/-4.8/-8.0 dB) to .923 = 0.0 dB (voice and new voice lanes and Master were already .923). Applies to NEW projects / new channels / "new project" reset (`c.p=c.d`). Saved projects keep their stored levels (nothing is rewritten on load). Routing/FX untouched.
5. **Shorter strips (item 5)**: fader height `FHT` 176 -> 157 px and master `FH` 142 -> 123 px (-19 px ~ 5 mm on both; they stay bottom-aligned; cap/meter math reads the same constants). Colored number bar and `Master` bar sit 19 px higher.
6. **Bottom buttons (item 6)**: tab labels `الكلمات` -> `Lyrics`, `الميكسر` -> `Mixer`, `بيانو رول` -> `Piano Roll` (Drums / Playlist already English). Window titles inside the windows are still Arabic (not requested).
7. **Icons (item 7)**: the scissors button (Punch-in, `#punB`) became the **Patterns** button `#patBtn` (grid-plus icon, same slot and size). The blue monitor button (`#pcBtn`) is hidden for good (`#pcBtn#pcBtn#pcBtn{display:none!important}` in `<style id="mobOnly">`). The Patterns button is a PLACEHOLDER: it only shows a toast until Phase 2 builds the manager. Punch-in has no button now (`PUNCH` stays false; its code is intact, same status as other buttonless features).
8. **Mobile-only (item 8)**: `applyLayout` now always uses the portrait layout (`land=false, pc=false, rotated=false`), the PC toggle `onclick` was removed; the PC/rotated CSS and code stay in the file as dead code (nothing deleted). Manifest link, `sw.js` registration and the install button are untouched.

## Tests (headless Chromium 360x802 touch emulation — NOT the phone)
- Lane heads: Track 1..10. Tabs: Drums, Lyrics, Playlist, Mixer, Piano Roll. `#pcBtn` display none, `#punB` gone, `#patBtn` present and its tap shows the placeholder toast.
- `ST` after New Project: every channel p=d=.923, Master .923; mixer boxes all `0.0`; filter panel header `Insert 1`.
- Mixer: master fader 123 px, others 157 px; color bars + `Master` visible inside the window (bar bottom 538 vs window bottom 604 at 360x802).
- Landscape resize (800x360): body stays `por`. Manifest link present, `serviceWorker` available.
- JS syntax of all 18 script blocks: 0 errors; 0 page errors.

## NOT tested (needs the real phone)
Fit of the shorter strips and the bars on OPPO A5 Pro 4G; PWA install/offline after the change (needs the hosted `sw.js` / `manifest.webmanifest`, which were not part of the files); landscape use on the phone (portrait layout is forced; set `"orientation":"portrait"` in `manifest.webmanifest` if you want the installed app locked); loudness: new defaults put drums/hat/perc/mel up to +8 dB hotter than before into the master limiter, so check for clipping/pumping.

---

# AS.studio — PROJECT_STATE (update entry: Piano Roll header icons)

Backup: `index.backup_before_rollicons.html`. One line changed (openRoll header, line ~1277): the three header buttons (undo ↶, redo ↷, maximize ↕) are now the same small size (28x26px, padding 0, `flex:none`; before 33/33/38px wide), and the grip container got `min-width:0` so it shrinks first instead of pushing the third button out of the window. Nothing else touched; function unchanged.
- Tested at 360px and 320px, also with the title forced 40px wider (simulating a wider phone font): all three icons fully inside the window (before: third icon clipped by 25-63px). Maximize toggles (449 -> 534 -> 449), undo/redo still forward to `uBtn`/`rBtn`, no JS errors.
- Not verified on the real phone.

---

# AS.studio — PROJECT_STATE (update entry: idle loops, mixer meter taps, time counter)

Backup: `index.backup_before_loops.html` (= file before this change). Changed line ranges vs backup (7 spots, all approved): `buildMixer` tap + end (629, 632-635), `meterLoop` (837-841) + its observer (843), `plLoop` (977-985), `tick` in the loop-button IIFE (1887). `#fwSys`, `#fwCore`, `#dsp`, `#asEQ`, `#asPerf`, `#asCal`, `#asMp3`, `#asExp`, `#auUI` are byte-identical. No audio engine / Auto-Tune / EQ / recording / export / sample-rate / window-system change.
- **Mixer meter taps**: the per-channel splitter + 2 analysers (14 analysers total) are now connected ONLY while `#w-mix` is open. New `mixOpen()` / `mixTaps(M,on)` (next to `buildMixer`): only the side edges `pn|mg -> splitter -> analysers` are connected/disconnected; the audio path is never touched. `buildMixer` stores `M.taps` / `M.tapOn`, and applies the current window state at the end (so a mixer rebuilt by `projAfter`/`syncLanes` gets the right state). A `MutationObserver` on `#w-mix[hidden]` switches the taps and wakes `meterLoop`, so any code path that shows/hides the mixer is covered.
- **Loops (idle mode)**: `meterLoop` stops when the mixer is closed (woken by the observer). `plLoop` runs per frame while playing/recording or within 1.5 s of any input event (`pointerdown/move/up, touchstart/move, wheel, keydown, click, input` in capture phase, passive); otherwise it polls every 120 ms (`plNext`, `plLoop.wake`). The `tick` loop (loop button / auto-restart / loop-end) runs per frame while `beatOn||cur||busy||was`, otherwise polls every 100 ms. Idle rAF went from 180/s to 0/s.
- **Time counter**: `setTbT(v)` writes `#tbTime` only when the text differs (60 -> ~6 DOM writes/s while playing).
- **atst / atviz duplicate IDs**: NOT a real conflict, no change. The second copy lives in the old `paramsHtml` atune branch that is unreachable (`paramsHtml` returns `auHtml(s)` first). Only one fx popup (`openSl`) is rendered at a time; verified 1 `#atst` + 1 `#atviz` even with two Auto-Tune slots. Left as is (nothing deleted).
- Not done on purpose (not approved): autosave deferral, Undo `JSON.stringify` polling, playlist mask, empty `catch` blocks, `mLoop` / `kLoop` / Piano Roll loops.
- Tests (headless Chromium 360x802, old vs new side by side): output level with a 440 Hz tone through the voice channel identical with the mixer closed/open (RMS 0.1934/0.1939/0.1934 in both builds); meter heights identical; loop-restart / stop-at-end timeline identical for loop on/off; playhead and `tbTime` follow the audio clock (lag <= 0.04 s); programmatic seek while idle updates within 120 ms; recording + playback + Piano Roll + Playlist + window geometry unchanged; 200+ controls clicked, 0 JS errors; no duplicate loop chains after repeated play/stop/mixer cycles (60 fps per active loop, 0 idle).
- NOT verified (needs the phone): real CPU/battery saving, and whether anything feels different on touch (playhead drag, zoom) on OPPO A5 Pro 4G.

---

# AS.studio — PROJECT_STATE (update entry: windows 1mm smaller + playlist dim/blur + drag handle removed)

Backup: `index.backup_before_fwtune.html` (= file before this change). Edits only inside `#fwSys` / `#fwCore`. No audio / Auto-Tune / EQ / recording / layout-structure change.
- **Size**: every floating window (Drums, Lyrics, Mixer, Key/Melody, Piano Roll) is inset 1mm on all four sides: `left/right: calc(2% + 1mm)`, `bottom: calc(var(--fw-bot) + 1mm)`, `height: calc(min(var(--fw-h),var(--fw-hmax)) - 2mm)` (maximized: `calc(var(--fw-hmax) - 2mm)`). Measured at 360px: +3.78px each side, same 57% base height.
- **Playlist dim/blur**: new `#fwDim` (created once by `AS_FW.sync`, child of `#stage`): fixed, `top:var(--fw-top)` (bottom of the logo) to `bottom:var(--fw-bot)` (top of the dock), full width, z-index 60 (under windows z61, over playlist), `background:rgba(0,0,0,.13)` + `backdrop-filter:blur(1.2px)`, `pointer-events:none` (playlist stays tappable). Shown only while any window or the Piano Roll is open; `display:none` otherwise (zero cost), class toggled only when the state changes, no animation. Tune the two numbers in `#fwDim` in `#fwSys`.
- **Drag handle removed**: `.fwh` CSS, `bind`, `TH` and the handle creation are gone; `AS_FW.attach` is now an empty function kept so existing calls do not break. The title-bar maximize button (`AS_FW.toggle/setMax`) is unchanged.
- Tests (headless Chromium 360x802): all 4 windows + Piano Roll same size/position, maximize ok, dim on for each window and Roll, off after Playlist button, no `.fwh` left, no page errors; landscape 1000x600 also ok.
- Not tested on the real phone: how the blur feels and whether it costs frames while playing on OPPO A5 Pro 4G. If it stutters, set `backdrop-filter` to `none` in `#fwDim` (dim stays).

---

# AS.studio — PROJECT_STATE (update entry: Drums window hint removed)

Backup: `index.backup_before_drumhint.html` (= file before this change).
- Removed the Arabic hint line `🎛 الباترن · مرة = ضربة · مرتين = قوية` from the top of the Drums window (`#w-beat`). Tap-once = hit / tap-twice = accent behaviour is unchanged (only the text label is gone).
- Freed space (~40px) used for the step grid: `.sl` and `.sc` height 30px -> 35px (8 rows x +5px), so pads are easier to tap. Nothing else touched.
- Checked: the `#w-beat>div:nth-child(3){order:30}` rule targets another div (the title bar `.wt` is child 1), so removing the hint does not shift it. Headless test: no page errors, hint gone, cells 35px, child order unchanged.
- Not tested on the real phone: look/fit of the taller rows on OPPO A5 Pro 4G.

---

# AS.studio — PROJECT_STATE (update entry: bottom drag handle for every AS_FW window)

Backups kept: `index.backup_before_floatwin.html` (before the unified windows, UNCHANGED) and NEW `index.backup_before_handle.html` (= the version right before this change). Diff of this change: 23 changed lines inside the existing AS_FW block only. Nothing outside `#fwSys` / `#fwCore` was touched (no audio / Auto-Tune / EQ / recording change, no feature removed, window sizes/positions and `--fw-h` etc. unchanged).

## What changed
- **Bottom drag handle** (`.fwh`): white pill (48x5px, brighter/wider while held) inside a 150x28px touch area, centred on the bottom edge of EVERY floating window (Drums, Lyrics, Mixer, Key/Melody, Piano Roll).
  - Drag **down** >= 22px = expand (`fwmax`, same as the title-bar button: stops under the logo/header). Drag **up** >= 22px = back to the unified normal size (57%). One step per gesture; a tap or a move under 22px does nothing; small haptic tick (`navigator.vibrate(8)`) when it triggers.
  - Pointer Events: works with touch (Android) and mouse (PC). `touch-action:none` + pointer capture on the handle only, so it never competes with the window's content scroll or the Mixer horizontal swipe (those start on other elements).
  - In rotated PC mode (stage rotated -90deg) the drag axis is mapped (screen X = stage Y).
  - The title-bar maximize button works exactly as before; both controls share `AS_FW.setMax()`.
- **Automatic for all windows**: `AS_FW.attach(el)` is called for every `.win` at load, again on every `AS_FW.sync()` (it moves the handle back to be the LAST child if later code appended something), for `#rollOv` when it opens, and inside `AS_FW.make()` for new windows. Nothing to do for a future window.
- Layout: in `.win` windows the handle is `position:sticky;bottom:0` (stays at the bottom edge while the content scrolls; adds 28px of end space so the last content is not covered). In Piano Roll it is an absolute overlay (no extra layout space; it covers 150x28px at the bottom centre of the grid). Roll also gets it as the last child of `#rollOv`.
- New API: `AS_FW.setMax(el,on)`, `AS_FW.attach(el)`, `AS_FW.bind(handle,el)`, `AS_FW.TH` (threshold px, default 22). Tune the look in the `.fwh` CSS rules in `#fwSys`.

## Tests (headless Chromium, 360x802 touch emulation + 1000x800 mouse + rotated PC mode): 58/58 + previous 53/53 regression
- All 4 window kinds (Drums, Lyrics, Mixer, Piano Roll): handle exists, is the last child, centred (<2px), at the bottom edge, target 150x28.
- 8px move = nothing; tap = nothing; drag up while normal = nothing; drag down 60px = expands exactly to the header bottom; drag up = returns to the exact original height; title button still toggles; handle-expand then button-collapse works; always exactly one window open.
- Content touch-scroll inside Drums still scrolls (scrollTop > 0) without resizing; handle stays at the bottom edge while scrolled. Mixer horizontal swipe still works (scrollLeft > 0) without resizing.
- Mouse (desktop): tiny drag nothing, drag down expands, drag up collapses. Rotated PC mode: down/up map correctly.
- Previous geometry suite (96% x 57%, dock anchor, maximize, exclusivity, Playlist, record button, landscape) all pass unchanged. JS syntax of all scripts OK, no page errors.

## NOT tested (needs the real phone)
Finger feel on OPPO A5 Pro 4G (is 22px right? is the 28px target easy to grab with a thumb?), vibration on that device, handle hiding the bottom ~28px of the Mixer hint text / Piano Roll grid bottom centre in real use, drag on a real PC mouse in the rotated layout.

---

# AS.studio — PROJECT_STATE (update entry: unified floating-window system AS_FW + Playlist button)

Backup: `index.backup_before_floatwin.html` = file before this change (byte-identical). To roll back, use it as index.html.
Scope kept: no audio engine / recording / Auto-Tune / PSOLA / EQ / dynamics change, no window content redesign, rest of the app layout untouched (diff = 73 changed lines + 1 new block).
Note: the reference image with the yellow borders was NOT attached (only index.html + 2 .md files). Geometry was taken from the request text: 96% width, 57% height, bottom-anchored right above the bottom control panel (same anchor the windows already used), horizontally centred (2% margin each side).

## What changed (index.html)
1. **New block `<style id="fwSys">` + `<script id="fwCore">`** (right before `<script id="dsp">`). One CSS rule-set gives EVERY floating window (`.win`, `.fw`, `#w-mix`, `#rollOv.rollWin`) the same size/position: `left/right 2%`, `bottom: var(--fw-bot)` (= dock height), `height: min(var(--fw-h)=57%, var(--fw-hmax))`, internal scrolling (`overflow-y:auto`, `overflow-x:hidden`; window title bar stays pinned). Specificity is higher than the old per-window rules, which are left in the file but no longer win (`#w-mix{width:98vw!important}`, `rollCss`, `body.por .win` etc.).
2. **Maximize button** in every window title bar (Drums, Lyrics, Mixer, Key/Melody, Piano Roll): vertical-arrows icon; toggles class `fwmax` = height `--fw-hmax` = the space between the bottom panel and the BOTTOM EDGE of the logo/header (`#brandTop`), so the logo is never covered and the app layout is not changed. Press again = restore. Old 3-state ⬍ button (normal / 74% / mini 46px) was replaced by this 2-state button; the old "mini" state no longer exists.
3. **Only one floating window at a time, in every mode**: `toggleWin` now closes all other windows (it used to do this only in portrait/narrow screens) and removes the Piano Roll overlay; `openRoll()` first closes every `.win`. Windows always open at normal height (maximize is reset on open/close).
4. **Bottom bar**: the "التسجيل" tab was replaced (same position) by **Playlist** (`#plTab`). Playlist = the main playlist view: pressing it closes every floating window (Drums, Lyrics, Mixer, Key, Piano Roll) and leaves the Playlist alone. The tab is highlighted when no floating window is open. Tab highlight logic is centralised in `AS_FW.sync()`.
5. **Recording window cancelled as a UI entry**: no tab opens it any more. The red record button in the transport (`#tbRec`, already existing) is the way to record. `#w-rec` stays in the DOM, hidden, so the whole recording code (recBtn, meter, timer, withBeat checkbox, latency slider) is untouched and still works.
6. **Mixer**: same geometry as the others; strips still swipe left/right inside the mixer (`#mixer` overflow-x), filter panel scroll and all faders/knobs unchanged.

## Reusable API for future windows (`window.AS_FW`)
- Any element with class `win` (id `w-<key>`) or `fw` automatically gets the same size, position, scrolling.
- `AS_FW.make({key,title,html,tab:{label,svg}})` builds a complete window (title bar, maximize, close, optional bottom-bar tab). Open/close with `toggleWin(key)`; it closes the others automatically.
- Change the whole system by editing `--fw-h` / `left,right` in `#fwSys`. `AS_FW.toggle(el)`, `AS_FW.closeWins()`, `AS_FW.showPlaylist()`, `AS_FW.sync()`, `AS_FW.metrics()` (recomputes `--fw-bot/--fw-top/--fw-hmax`; runs on resize, orientation, layout-class change, and ResizeObserver of the bottom panel/header).

## Tests (headless Chromium, 360x802 @2x touch emulation — NOT the phone): 53/53 passed + extra checks
- For Drums, Lyrics, Mixer and Piano Roll: width = 96.0%, height = 57.0%, bottom edge = top of the bottom panel (+/-1.5px), no content outside the window, internal scrolling only.
- Maximize reaches exactly the bottom edge of the header (top = 66px = header bottom) and never covers the logo; restore returns to the original height; close works.
- Exclusivity: tab -> tab, roll -> window, window -> roll, Key window -> "Piano Roll" button, track head -> Mixer: always exactly 1 visible window. Playlist button after Mixer / Drums / Piano Roll: 0 floating windows, Playlist tab highlighted.
- Mixer: real touch drag left = scrollLeft 87, drag right = back to 0; geometry unchanged after swiping.
- Recording: red button -> chooser -> "تسجيل مباشر" starts recording (button turns to stop state, tbRec highlighted), second press stops it (fake microphone). No page errors in any run.
- Landscape/PC mode (800x360): same 96% x 57%, one window at a time, Playlist closes all.
- JS syntax of all 18 script blocks: 0 errors. No animation / timer / rAF added (only ResizeObserver + 2 small MutationObservers on body).

## NOT tested (needs the real phone)
Touch feel and sizes on OPPO A5 Pro 4G, exact match with your yellow-border reference (image not received), Piano Roll usability at 57% (toolbar takes much of the height; the existing grip still collapses the toolbar), window dragging on PC mode (windows are now anchored, not draggable), real microphone recording.

## Consequences to know
- Because the Recording window has no entry now, its controls are not reachable from the UI: "✨ Presets للصوت — راب / بوب / شرقي" (`openPresets`), "تشغيل الإيقاع أثناء التسجيل" (`#withBeat`, stays checked) and the extra sync slider (`#lat`, stays 0). Code and defaults are intact; they only need a new button location if wanted.
- Old `wfull/wmini` code and CSS remain as dead code (harmless).

---

# AS.studio — PROJECT_STATE (update entry: stutter investigation — retired mixers kept running)

Backup: `index.backup_before_stutterfix.html` = file before this change (byte-identical). To roll back, use it as index.html.
Rule kept: no sample-rate/latencyHint/precision change, no DSP change (Auto-Tune/PSOLA/EQ/dynamics), no filter or feature removed, Phase 2 stages 1-7 all kept.

## Finding (from code; the pre-Phase-2 backup was NOT available for a file comparison)
- None of Phase 2's 7 stages touches the live playback graph, AudioContext options, the master limiter worklet or buffer scheduling (stage 1 tool, 2 recording only, 3/6 export only, 4 on-demand calibration, 5 one background fetch 6 s after launch, 7 canvas memory). The stutter is recorded as open before Phase 2 (🛡 button, earlier entries), so it is very likely pre-existing.
- Playback itself is one pre-rendered mono AudioBuffer started once (`playMix`), so buffer scheduling is not a cause.
- DEFECT found: when the mixer is rebuilt (`projAfter` = every project open/new; `syncLanes` = whenever the lane/channel set changes), the old mixer was only cut with `mx.mg.disconnect()`. Its master limiter worklet (`aslim`), WaveShaper 2x, 14 analysers and every old channel filter chain (EQ, Auto-Tune Real-time, dynamics worklets) were never killed. Analysers pull their whole upstream chain, and a worklet whose process() returns true stays alive, so each retired mixer can keep processing silence forever. The leak grows with every project open / lane change in a session, and the filter bypass buttons only control the CURRENT mixer, which fits "stutter even with all FX off".

## Change (index.html, 3 spots only)
1. New function `retireMixer(M)` (before `mkKnob`): disconnects mg, kills every old filter (`x.kill()`, the same call `rebuildChain` already uses), disconnects each channel (inn/f/pn so analysers stop pulling), sends `{end:1}` to the old limiter worklet (existing mechanism in class L) and disconnects it, the WaveShaper and the native limiter.
2. `syncLanes`: `mx.mg.disconnect()` -> `retireMixer(mx)`.
3. `projAfter`: same replacement.
Nothing else changed (diff = 4 added lines + 2 replaced lines).

## Verified / NOT verified
- Verified: JS syntax of all 17 script blocks; mock test of `retireMixer` (call order, null input, throwing nodes); diff against the backup is exactly the 3 spots.
- NOT verified (cannot be from here): that this is THE cause of the 0.5 s on / 0.5 s off pattern. It is a real, code-proven leak whose cost grows with session activity, but the perf tool's fresh-mixer 0.6x (an offline render of a new mixer, which has no leak) is NOT explained by it. No browser or phone was available; Chrome's exact pull/active-node behaviour is from the spec and my knowledge, not measured here.
- Still unexplained if stutter remains after a clean start: the always-on master chain itself (aslim worklet + WaveShaper 2x + 14 analysers) on this phone. Missing to decide that: the full text of the app's 📊 report (EQ/Compressor/Auto-Tune/Reverb lines, cores) and the pre-Phase-2 backup file.

---

# AS.studio — PROJECT_STATE (update entry: Auto-Tune window redesign — UI only)

Rollback: the previous index.html (the one attached at the start of this session) is the pre-redesign file; use it as index.html to revert.
Note: the two reference screenshots mentioned in the request were NOT attached (only index.html + the two .md files), so the layout was designed from the code and the request text.

## What changed (index.html only; Auto-Tune popup in the Mixer filter panel; 5 small spots)
1. New function block `/* ===== Auto-Tune panel UI */` right before `function paramsHtml`: `auFmt`, `auPts`, `auM`, `auFrom`, `auHtml(s)` (markup) and `auWire(P,s,ch)` (event wiring).
2. `paramsHtml`: one added branch `if(s.t==='atune')return auHtml(s);` (other filters untouched; the old generic atune markup is now unreachable dead code, left in place).
3. `renderPanel`: popup gets extra class `fxat` for atune; after the knob loop `if(s.t==='atune')auWire(P,s,ch);` (before `drawViz()`).
4. New `<style id="auUI">` before `</head>`; every rule is scoped to `.fxat` / `.au-*`.
5. Nothing else. Verified by reverse-applying these edits: result is byte-identical to the previous file.

## New layout (top to bottom, scrolls inside the popup; popup height min(90vh,740px))
- Result card: status line (`#atst`, same `setAt` text) + pitch graph (`#atviz`, canvas attribute size 320x120, was 260x90; `drawViz` unchanged and reads cv.width) + legend (grey = original voice, pink = after correction).
- Style card: ONE knob + progress bar + 3 tap labels (طبيعي / قوي / روبوت).
- Key / scale / engine card: 12 key chips (C..B), scale select (same 11 SCN names), engine 2-button segment (Precise / Real-time). Chips and segment drive hidden `<select data-a="sel">` and dispatch `change`, so the ORIGINAL `mpanel.onchange` handler does the work.
- Correction card: Strength, Smooth, Humanize, Flex-Tune sliders. Sound card: Formant, Transpose, Dry/Wet sliders.
- Sliders write the same keys (`s.p.str/spd/hum/flex/fp/tr/mix`) and call the same `liveFx(...).upd()` (SMOOTH=1) + `schedTune()` as the old knobs. Slider step: 1 (Transpose 0.1). Double-tap a setting name = back to default (same as old knob double-tap).

## How the 3 modes became one knob (checked in code first)
- The old buttons were only presets: `pre:[['طبيعي',70,60],['قوي',100,25],['روبوت 🤖',100,0]]` = (Strength, Smooth). They never selected a different engine/algorithm, so merging loses nothing.
- Knob position 0 / 0.5 / 1 = exactly (70,60) / (100,25) / (100,0); in between it interpolates linearly along those points and rounds to integers; small detent (+-0.035) so the 3 exact presets are easy to hit. The 3 labels under the bar are tap shortcuts to the same three points.
- The knob state is NOT stored. It is derived from Strength + Smooth every time the window opens. If the two sliders are off that line (e.g. default 80/40, or old projects) the label says "مخصص" (custom) and the knob shows the nearest position; nothing is changed until the user touches it.
- Strength and Smooth sliders stay available for fine control, so no combination that was possible before is lost.

## Tests (headless Chromium, 360x802 @2x touch emulation — NOT the phone)
- 40/40 checks passed (script t3): all controls present; 3 labels give exact (70,60)/(100,25)/(100,0) and change no other key; touch drag of the knob is monotonic (Strength up, Smooth down), hits the exact STRONG point and exact ends, returns to exactly natural; sliders update state and keep the knob/label in sync; real touch drag on a slider; key chips, scale select, Precise/Real-time (`atSlot()` becomes null in Real-time as before); double-tap reset; re-render shows saved state; old-project values (63.4 / 12.3, missing keys) kept exactly and defaults filled as before; no horizontal overflow; 0 page errors.
- Audio equivalence: synthetic 3 s voice, `tuneNow()` output FNV hash after choosing each preset: old buttons vs new labels IDENTICAL for natural, strong and robot (same length 132300, same hash). Graph painted after tuning (11232 non-empty px) and status shows "✅ تم تصحيح النغمة".
- JS syntax check of all script blocks: 0 errors.
- Performance: no new rAF loops, timers, transitions or animations; no new canvas drawing code; one listener per control; the panel is rebuilt only by the existing `renderPanel` calls.

## Behavior notes
- Old preset buttons did not call `liveFx().upd()` for numeric presets (only `schedTune`); the new labels do (same as dragging a knob), so with the Real-time engine the change reaches the live node immediately. Strength/Smooth values written are identical.
- When Real-time is selected the graph is not refreshed (existing behavior: `atSlot()` ignores Real-time).

## NOT tested (needs the real phone)
Touch feel and size on OPPO A5 Pro 4G, knob drag sensitivity (full sweep ~120 px), readability in sunlight, scrolling inside the popup with a real finger, Real-time engine audio while moving the knob, real human voice.

---

# AS.studio — PROJECT_STATE (update entry: PHASE 2 — quality/performance pass for OPPO A5 Pro 4G)

Backup: `index.backup_before_phase2.html` = file before this phase (byte-identical). To roll back, use it as index.html.
Goal: highest sound quality + best performance together on the target phone. No sample-rate / precision reduction, no recording compression, no change to Auto-Tune / PSOLA / EQ / dynamics engines, no schema change (old projects load as before).

## What changed (index.html only; 7 stages, each tested before the next)
1. **Perf tool (read-only)**: 🛡 dialog -> "📊 قياس الأداء". Reports cores/RAM/screen, sampleRate, base/output latency, ctx state, underruns, JS heap, UI fps/stalls (2.5 s), sound-cache MB, and offline render speed in x-realtime for: EQ, Compressor, Auto-Tune Real-time, Reverb, and the current project mix. "نسخ النتائج" copies the text. Also shows last export timings (`window.__asLast.exp`). Code: last-but-three `<script id="asPerf">`.
2. **Float32 recording path**: `TapRec.fin` now hands the captured Float32 (`rec.pcm`) straight to the two consumers (main record handler, hum/melody recorder) instead of WAV 16-bit -> decodeAudioData. MediaRecorder fallback path unchanged.
3. **16-bit WAV export**: proper rounding + seeded TPDF dither (repeatable). 24-bit and 32-bit float output byte-identical to before for all finite samples (NaN now written as 0). MP3 pre-conversion now rounds instead of truncating.
4. **Recording sync calibration**: 🛡 dialog -> "🎚 معايرة مزامنة التسجيل". 6 clicks from the speaker are captured by the mic; median delay stored in localStorage `recCal` (ms) and used by `TapRec.start` instead of outputLatency+input estimate. "رجوع للتلقائي" removes it. Code: `<script id="asCal">`.
5. **MP3**: `<script id="asMp3">` overrides `mp3B`/`loadLame`: lamejs source cached (Cache Storage `as-lame-v1` + localStorage `lameSrc`; prefetched silently 6 s after launch when online; optional `<script type="text/plain" id="lameEmbedded">` with lame.min.js text is used first if present). Encoding in a Worker, 1.5 s chunks, max 3 in flight. Any failure falls back to the original main-thread `mp3B`.
6. **Export memory**: new `wavBA` (chunked, blob-by-reference, output identical to `wavB`) used by `doSave`; `doSave` releases mix buffers after encoding and trims the Pro Sound cache to 35% first; records `window.__asLast.exp`. Sound-cache cap now `clamp(deviceMemory*17.5 MB, 48, 140 MB)` (8 GB devices unchanged at 140 MB, 4 GB -> 70 MB). Stems export still uses `wavB` (unchanged).
7. **Playlist canvas**: backing-store area capped (`window.__plArea` = clamp(deviceMemory*3 MP, 6, 16 MP)), and the canvas is no longer re-allocated when its size is unchanged (`ctx.reset()`). CSS size/hit-testing untouched. NOTE: the earlier "150 MB" estimate in the assessment was too high — the existing code already limited the backing store; measured worst case at DPR 2 was 64-68 MB.

## Measured (headless Chromium on a 1-core Linux sandbox — NOT the phone)
- Stage 2: quiet material (-62 dBFS) through the old path kept 30.3 dB SNR and 53 distinct levels; new path keeps all 1947 float levels. Old stop-conversion for a 5-min take: 1.8 s and ~200 MB transient; new: none. Both record paths ran end to end with a fake mic (clip created, no errors).
- Stage 3: 0.4 LSB tone: old output 0, new 0.403; 1.5 LSB tone: old 0.958 with 3rd harmonic 0.237, new 1.502 with 0.003. Silence stays within +-1 LSB. Encoder 6 s: 43 ms vs 14 ms (extra cost of dither on desktop).
- Stage 4: detector error 0.02 ms on synthetic delays 20-410 ms; rejects silence; in-page loopback (37 ms DelayNode) measured 58.6 ms with 0 spread (MediaStream path adds its own ~22 ms) — plumbing verified; `recCal` verified to override comp.
- Stage 5: with a MOCK lamejs (real library not reachable here): Worker output byte-identical to main-thread; works after reload with CDN blocked (served from cache); Worker-blocked fallback works; no cache + no network rejects and the existing toast path handles it.
- Stage 6: `wavBA` == `wavB` for 16/24/32-bit; 5-min stereo 16-bit export: extra peak RSS 176 -> 128 MB, 1001 -> 680 ms. All 6 export formats saved and WAVs decode (2 ch, correct length).
- Stage 7: identical pixels where the cap is inactive; worst case 64-68 MB -> 46 MB (4 GB class) / 61 MB (8 GB class); small softness only where capped.

## NOT tested (needs the real phone)
Perf-tool numbers on the phone; real acoustic calibration (speaker->mic, wired/Bluetooth routes differ); real lamejs inside the Worker and the online first-launch cache; real memory peaks/crashes on long exports; touch behavior of the Playlist after the canvas change; whether the 🛡 stutter is solved (cause still unmeasured); battery.
Known pre-existing: console 404 for `sw.js` when served without it (not part of the delivered files).

---

# AS.studio — PROJECT_STATE (update entry: Auto-Tune final review fixes A + B for Lanes)

## Change (index.html only, 3 spots; backup kept as index.backup_before_lanes_fix.html = previous file, byte-identical)
- **Fix A** — `tuneLanes()` (var LT/LTc line): the Auto-Tune slot lookup now has `&&+x.p.eng!==1`, same rule as `atSlot()`. Lanes whose Auto-Tune is set to Real-time are no longer offline-tuned in addition to the AudioWorklet (that was double correction).
- **Fix B** — `tuneLanes()` now sends each lane to the existing Worker through `twRun(x,s,'L'+id+'|'+key,1)`. Up to 3 attempts if the job is cancelled (`TWC`); it waits for the main-take job (`tP`) first so jobs never overlap. If the Worker is unavailable, fails, or times out, the original inline `analyze -> offsets -> psola` code runs unchanged as fallback.
- `twRun(x,s,key,ln)` got one optional 4th parameter `ln`. With `ln` set it skips the main-take `tKey` check and the `setAt` status text; without it (main take) behavior is identical to before.
- NOT touched: detect/cleanPitch/nearest/analyze/offsets/psola, the Worker source, the Real-time AudioWorklet, Formant/Pitch settings, UI, other effects, cache keys (`LTc`).

## Tested in headless Chromium (desktop, synthetic voice, 2 x 20 s Precise lanes + 1 Real-time lane)
- Fix A: new file tunes only the Precise lanes; the old file also tuned the Real-time lane (double processing confirmed before, gone after).
- Fix B output: lane audio from Worker == inline fallback == old inline code, bit-identical (same FNV hash on all 3 paths).
- UI freeze while tuning lanes: longest main-thread stall 768 ms (old) -> 28 ms (new). Total time about the same (5.1 s Worker vs 3.7-4.5 s inline for 40 s of lane audio).
- Cache: second `tuneLanes()` call returns instantly (0 ms).
- Fallback: forcing `Worker` constructor to throw -> output identical, `TWok=false`, no errors; Worker disabled -> inline gives identical output.
- Cancel/restart: changing the main take while a lane job runs calls `twCancel` once, the lane job restarts, finishes with identical output, `TWj` empty, `TWcur` null.
- Play then Stop during lane preparation, then Play again: no errors, finishes, no leaked jobs.
- Export (`mix()`): new vs old export (Precise-only lanes) relative RMS difference 1e-7, which is the same as run-to-run noise of the browser's own audio renderer on the same file (exports are not bit-exact in either version). Worker vs inline export also 1e-7. Peak 0.937 both, no NaN.
- Script syntax check: 13 script blocks, 0 errors; page loads with no page errors.

## NOT tested (needs real phone)
- Real device CPU/heat/memory, UI smoothness while lanes are processed, Worker behavior on mobile Safari/iOS and Android Chrome.
- Real human voice (only synthetic voice used), projects with many lanes or very long audio, the 60-second psola kill path.
- Listening comparison; Quarter-tone scales beyond the ones tested.

## Status of Auto-Tune closure
- The two blocking findings from the review are fixed in code and verified on Chromium. Final closure still needs the phone test above. Open optional item: stale cancel ids stay in the Worker `CX` set until the Worker idles out (about 60 s), harmless, not changed.

---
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
