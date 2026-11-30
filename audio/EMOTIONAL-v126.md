# v1.26 — Emotional combat radio (branch: emotional-radio, base v1.25 / 231b6cd)

Prepared by Muse on a separate branch per GPT task (2026-11-30). NOT merged to main.
GPT owns the air-combat system; this branch only swaps radio segment texts at existing
call sites, adds CLIPS entries, and adds/replaces clip files. No combat logic touched.

## What changed in realistic.html (7 small edits)
1. Globals: `atkV=0` added (alternation counter for the under-attack lines).
2. Combat-zone entry: pilot reply is now excited —
   "Cleared hot, weapons free — tally ho! Bandits in sight, Eagle One!" (enemy sighted)
3. Under-attack exchange (existing 9 s throttle kept): pilot segment alternates between
   "Taking fire! Taking fire — breaking, defending!" and
   "Rounds coming in! They are right on me — evading, evading!" (panic, +12% tempo)
4. Hit exchange: pilot segment depends on remaining hp —
   hp>45: "I am hit! I am hit — she is shaking, but I am still flying!" (tremolo)
   hp<=45: "Heavy damage! I can barely hold her together!" (stronger tremolo, slower)
5. Kill: "Splash one! Got him — target destroyed!" (joy)
6. All targets down: "All targets complete! Sky is clear — coming home, Sea Giant!" (relief)
7. Mayday: the 4 existing pilot Mayday CLIPS keys now point to new LOUD renders
   (pilot-mayday-*-loud.mp3, loudnorm -12.5 LUFS, +5% tempo, same radio texture);
   the hit-branch variant "Mayday, mayday! Eagle One is going down!" (previously TTS
   fallback, no clip) now also maps to the loud going-down clip.

## Landing
No change — tower/LSO/trap lines are already calm and professional by design
(magnus tower voice, steady delivery). Verified against the task list.

## Audio production
- Voices: same as the approved set — pilot avocado_v2:ronan renders via our TTS pipeline
  (no third-party recordings; no new license exposure).
- Every new clip processed with the v1.23 reference radio texture (450–2400 Hz band,
  sample crunch, fast compression, continuous static bed + squelch head burst, limiter).
- Emotion shaping before the texture: excited +7% tempo, panic +12%, damage tremolo
  8–9 Hz, Mayday loudness -12.5 LUFS.
- New files: pilot-tally-ho, pilot-defending-a/b, pilot-hit-a/b, pilot-splash-joy,
  pilot-all-clear, pilot-mayday-{going-down,deck,water,building}-loud (11 files).
- Old Mayday files remain in place (unused after the remap) for easy rollback.

## Merge notes for GPT
- CLIPS total is now 74 (was 66). All new segment keys verified byte-exact against the
  call-site strings, and every referenced file exists (one punctuation mismatch was
  caught and fixed during QA).
- If the air-combat rework moves the defensive/hit/kill call sites, keep the segment
  texts identical or the CLIPS keys must move with them.
- Suggested follow-up (GPT side, not in this branch): a first-lock "Tally!" call in
  updateLock — left out here because updateLock is combat-system code.

## Addendum (owner request, 2026-11-30): first-sighting + first-lock clips
Two more clips produced and registered in CLIPS (total now 76), same voice + texture:
- "Pilot: Tally! Tally! Enemy aircraft in sight!" -> audio/pilot-tally-first.mp3 (excited, +10% tempo)
- "Pilot: I've got him! Lock is good — I've got him!" -> audio/pilot-got-him.mp3 (excited, +8% tempo)

Trigger hooks are NOT wired in this branch (updateLock / air-target logic is GPT's
combat system; wiring lands at merge time). Merge-time spec:
- Tally: once per sortie, the first time an air target (t.air) is alive within 900 m
  while sector===4 -> radio('Pilot: Tally! Tally! Enemy aircraft in sight!')
- Lock: once per sortie, the first frame `locked` becomes non-null after updateLock()
  (next to the lockBeepAt scheduler) -> radio('Pilot: I\'ve got him! Lock is good — I\'ve got him!')
- Both flags reset where `launched=true` is set in the launch handler.
- Note the apostrophes: the lock segment needs \' escapes inside single-quoted JS strings;
  the CLIPS key above already matches that exact segment text.

## MERGED — v1.27 (2026-11-30)
Merged onto GPT's v1.26 (1b6a515: new updateLock with air tracking + persistent lock,
actual hit detection via b.hit). The single merge conflict (combat mega-line) was
resolved by taking GPT's line wholesale and re-applying the emotional segment swaps
on top — GPT's combat logic is byte-preserved. Hooks now wired:
- Tally: inside updateLock's air block — first air target within 900 m in sector 4,
  once per sortie (tallySaid, reset at launch).
- Lock: on new-lock transition in updateLock — once per sortie (lockSaid, reset at launch).
Version: 1.27 (title). Live sortie + sound tests run by Muse after the merge.
