<!-- Generated Pocket FX operation manual from docs/wiki; edit the source repository. -->

# 02 / controls and conventions

[Index](Home) · [Previous](01-Overview) · [Next](03-Getting-started)

**Applies to 0.7.5-dev.** Native candidate; browser preset recall regression remains open. On the physical Box, SDK-reserved SHIFT combinations require host verification. See [version 0.8 preview](13-Architecture-0.8) for the approved, not-yet-released mapping.

## 2.1 encoders

![DATA navigation](https://raw.githubusercontent.com/zentreq/pocket-fx-vibe/703bc6a6e7cf77b24f0aaef8419a848a66714e1a/docs/wiki/assets/data.svg)

| Control | LIVE / GRID | FX EDIT |
|---|---|---|
| A | Select effect lane | Select effect lane |
| B | Not used for pattern browsing | Change individual sound |
| DATA turn | Select step | Select step |
| DATA click | GRID: toggle cell | No general confirm outside menus |
| 1 / 2 | Primary effect parameters | First two displayed bank values |
| 3 | Master wet/dry | Third bank value |
| 4 | Manual BPM, leaves AUTO; can request host tempo | Fourth bank value |

In the multi-FX BANK overlay, only DATA browses and its click loads. The older SOUND and LENGTH screens use F3 APPLY, not DATA click.

## 2.2 K keys

| Key | Current function |
|---|---|
| K1 | TAP tempo |
| K2 | Toggle AUTO |
| K3 | Raw MIDI on/off |
| K4 | BYPASS |
| K5 | FX EDIT (may preview when stopped) |
| K6 | GRID |

REC, STOP and PLAY control the effect sequence; HOME opens help. RETURN closes a menu or returns from editing to its previous workspace, otherwise LIVE.

## 2.3 F keys by page

| Page | F1 | F2 | F3 | F4 | F5 | F6 |
|---|---|---|---|---|---|---|
| LIVE | BANK | PERFORM | PAINT | ERASE | LATCH | INPUT |
| GRID | BANK | LIVE | STEP | MUTE | EDIT | INPUT |
| PERFORM | TRIG 1 | TRIG 2 | TRIG 3 | ASSIGN | LIVE | INPUT |
| EDIT | BANK− | SCOPE | AUDIT | BANK+ | SOUND | INPUT |
| BANK | CAT | SAVE | LOAD | CAT− | CAT+ | INPUT |
| SOUND | — | SAVE | APPLY | PREV | NEXT | INPUT |
| LENGTH | — | — | APPLY | PREV | NEXT | INPUT |

## 2.4 secondary functions

| Combination | Current behavior |
|---|---|
| SHIFT + PLAY | Local next-beat launch |
| SHIFT + K1 | Local accented-bar launch attempt |
| SHIFT + K5 | Open multi-FX BANK |
| SHIFT + K6 / GRID SHIFT + F1 | Sequence length |
| SHIFT + F1–3 in PERFORM | Assign selected FX |
| SHIFT + F2 in EDIT | Toggle fine/coarse |
| SHIFT + − / + | Rotate selected lane |
| SHIFT + F6 | Brief output diagnostic tone |

The SDK may intercept SHIFT + K and SHIFT + DATA on supported hosts. Use the explicitly available alternative keys and verify the host. SHIFT + DATA is reserved by the SDK. No custom panic, mixer, looper or song mode exists in this build. The [0.8 map](13-Architecture-0.8) supersedes this only when implemented.

---

[Index](Home) · [Previous chapter](01-Overview) · [Next chapter](03-Getting-started)
