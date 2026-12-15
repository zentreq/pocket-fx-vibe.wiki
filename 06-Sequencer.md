<!-- Generated Pocket FX operation manual from docs/wiki; edit the source repository. -->

# 06 / sequencer

[Index](Home) · [Previous](05-Live-performance) · [Next](07-FX-editor)

**Applies to 0.8.0-dev — migration candidate, qualification pending.** Immediate recall only; next-bar recall, full panic and advanced tools remain open. See [migration gates](https://github.com/zentreq/pocket-fx-vibe/blob/main/docs/MIGRATION-0.8.md).

## 6.1 grid

![Step grid legend](https://raw.githubusercontent.com/zentreq/pocket-fx-vibe/789c7c5b3ff1f38efe69ba71c929e7ad4079487b/docs/wiki/assets/grid.svg)

K6 SEQ opens the 16-step view of the current bar. A selects lane, DATA selects step, click toggles. Colored cells are enabled, outline is edit cursor, line is playhead. All 19 lanes scroll.

## 6.2 edit

Load INIT, select CRUSH with A, turn DATA to step 5 and click. Add other steps, then PLAY. F5 MUTE toggles the selected lane's sequenced contribution without deleting cells; manual triggers remain usable. 1/2 primary values, 3 lane mix, 4 local tempo.

## 6.3 length and bars

F1 LENGTH overlay: turn DATA to choose 1/2/4/8/16/32/64, click to commit. A shorter length requires a second click. Growing repeats; shortening discards the tail. Minus/plus change bar; SHIFT minus/plus rotate selected lane with automation. In one bar ordinary minus/plus is a no-op.

## 6.4 paint and erase

In SEQ hold F3 PAINT or F4 ERASE while running to edit at playhead. When stopped these set/clear the selected cell. F2 TOOLS is a reserved overlay with no destructive actions. Copy/paste, undo, probability, ratchets and song chains remain planned.

---

[Index](Home) · [Previous chapter](05-Live-performance) · [Next chapter](07-FX-editor)
