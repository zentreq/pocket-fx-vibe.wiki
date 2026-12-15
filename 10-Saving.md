<!-- Generated Pocket FX operation manual from docs/wiki; edit the source repository. -->

# 10 / saving and restoring

[Index](Home) · [Previous](09-Tempo-and-transport) · [Next](11-Connections)

[0.8.1-dev · version notes](Home#versions-and-status)

## 10.1 patterns

![Save workflow](https://raw.githubusercontent.com/zentreq/pocket-fx-vibe/94bf8bb5aae97488f88edef477e5cc133f6780e3/docs/wiki/assets/save.svg)

Stop (which cancels a queued next-bar recall), then SHIFT+K2 SAVE. Turn DATA to USER 1–32, click DATA or F3 SAVE; click again if overwrite confirmation appears. RETURN leaves overlay. Snapshot includes length, lane settings, step pairs and assignments, not audio. K2 BANK recalls stored length.

## 10.2 sounds

FX F5 SOUND or SHIFT+K5. Turn DATA to USER 1–4, F2 SAVE; repeat if replacing. Click DATA to recall and close.

## 10.3 status and persistence

SAVED TO HOST means SDK write succeeded. SAVED IN RAM ONLY indicates failed persistence but a session copy; pattern active identity is not renamed on failure. BUSY / STOP FIRST means stop and allow queued edits to drain. Invalid/empty slots reject recall. Existing storage formats unchanged. Prior SDK Chromium IndexedDB passed; candidate needs its own regression test. Back up through supported host storage; origins/devices may differ.

---

[Index](Home) · [Previous chapter](09-Tempo-and-transport) · [Next chapter](11-Connections)
