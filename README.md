# Unofficial Waldorf STVC Editor and Librarian

A standalone Windows editor and patch librarian for the **Waldorf STVC**
synthesizer — not affiliated with or endorsed by Waldorf Music.

> **This repository distributes a compiled binary only.** No source code is
> included or published. See [LICENSE](LICENSE).

![STVC Editor](screenshot.png)

---

## What it does

The STVC has no software editor of its own. This tool gives you the whole front
panel on screen and keeps it in sync with the hardware in **both directions**:

- **Editor → STVC** — move a knob or press a button in the editor and the
  hardware changes immediately.
- **STVC → editor** — turn a knob on the hardware and the matching control in
  the editor follows.

Everything is plain MIDI CC and SysEx on standard class-compliant USB-MIDI: no
driver, no installer, no audio/ASIO, no background service.

### Panels

| Section | Controls |
|---|---|
| **TONE** | TONE pot, TREMOLO, LOW / LAYER / HIGH, ATTACK, DECAY (+ A/B character switch), BALANCE |
| **STRINGS** | REGISTRATION, ENSEMBLE, STRING / BOTH / CHORUS, BASE / BOTH / 8VA, CRESCENDO, RELEASE |
| **EFFECTS** | ANIMATE / PHASER / REVERB selector, RATE-SIZE, DEPTH-MIX, FREEZE, VOCODER |
| **MATRIX** | The five "Tweak" modulation slots (source → amount → destination) |
| **Bottom strip** | Chord performer and PANIC |

### Librarian (LIBRARY tab)

- **Capture Dump All** — receive the whole patch bank from the STVC
- **Save / Load Bank** — `.stvcbank` files
- **Save / Load Patch** — single-patch `.syx` files
- **Rename**, **Clear**, and **Variation** (random nudge of the selected patch)
- **Send to STVC** — push a stored patch back to the hardware edit buffer

Patches are stored as ordinary files under `Documents\STVC Patches`.

---

## Requirements

- Windows 10 or 11 (64-bit)
- The STVC connected over USB (class-compliant MIDI, no driver needed)

No installation. The program is a single portable `.exe`.

---

## Getting started

1. Run `STVC Editor.exe`.
2. The editor picks the MIDI ports whose name contains **STVC** automatically.
   If it does not, select them in the **MIDI In** / **MIDI Out** boxes.
3. **Check the MIDI channel.** The STVC answers on the channel set in its own
   *System* menu; the editor learns that channel from the first incoming
   message. If you want to set it by hand, click the **CH** button (steps
   1 → 16).

   > This is the most common cause of a "one-way" editor. If the STVC is on
   > channel 16 but the editor sends on channel 1, the editor will *receive*
   > fine and *send* nothing.

4. Play the STVC and turn its knobs — the editor should follow.
5. Turn a knob in the editor — the hardware should follow.

### If the ports disappear

`Refresh Ports` releases the handles, rescans, and reopens the same ports by
name. A small watchdog also reopens a port that drops out silently (the STVC
can release its USB-MIDI handle during a large SysEx dump).

---

## Notes and known hardware quirks

These are properties of the STVC itself, not of the editor:

- **Solo filter cutoff** has no panel knob on the hardware; it is reachable only
  as a MATRIX destination (`13`). Use a `SET` slot to drive it.
- **Solo filter emphasis / resonance** (`14`) has no audible effect on the
  hardware, whether modulated from the editor or from the STVC's own panel.
- **DECAY A / DECAY B** are two decay shapes with a deliberately subtle
  difference.
- The **effect type** (animate / phaser / reverb) cannot be changed over MIDI;
  only the send levels can.

The editor never writes patches into the STVC's own memory automatically —
saving a patch permanently stays a hardware action.

---

## Verification

The released executable is clean on VirusTotal (0 detections). The SHA-256 is
listed in the release notes; confirm a download with:

```powershell
Get-FileHash "STVC Editor.exe" -Algorithm SHA256
```

The binary is unsigned, so Windows SmartScreen may warn the first time you run
it. Choose **More info → Run anyway**.

---

## Legal

Waldorf and STVC are trademarks of Waldorf Music GmbH. This is an independent,
unofficial tool and is not affiliated with or endorsed by Waldorf Music.
