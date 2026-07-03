# My rig — RX21 / microKORG / KP3+ / Volca Bass

Personal setup notes for a live hardware chain. Not part of the
device catalog (`src/lib/devices.ts`) yet — the Yamaha RX21 isn't
modeled there, so this doc fills the gap by hand until it is.

Gear: **Yamaha RX21** (drum machine, MIDI IN/OUT/THRU), **Korg
microKORG** (MIDI IN/OUT/THRU), **Korg KAOSS PAD KP3+** (MIDI IN/OUT),
**Korg Volca Bass** (MIDI IN only, no OUT/THRU). Plus a bidirectional
USB-MIDI cable and a Focusrite Scarlett 2i2 for recording, on Linux.

---

## MIDI clock chain

RX21 is master — it's the natural tempo anchor for a groove-based
setup, defaults to internal clock on every power-up, and has a free
MIDI THRU that nothing else needs.

```
RX21 (master, internal clock)
  OUT ──────► USB-MIDI IN  (into computer)

  computer ──► USB-MIDI OUT ──────► microKORG IN
                                       microKORG THRU ──────► KP3+ IN
                                                                 KP3+ OUT ──────► Volca Bass IN
```

3 standard 5-pin DIN MIDI cables (RX21→USB-MIDI, USB-MIDI→microKORG,
microKORG→KP3+) plus one more (KP3+→Volca Bass). Volca Bass has to be
last — MIDI IN only, nothing can chain past it.

The computer sits inline (not just tapped off) because the RX21 only
has one MIDI OUT jack — routing the clock to both the computer *and*
the rest of the hardware chain without a MIDI Thru box means the
computer has to be the one relaying it onward.

**Known wrinkle:** KP3+'s MIDI OUT relaying clock to the Volca Bass is
reported to drift after several minutes on some units. If the Volca
slips out of time on longer sessions, the fix is a cheap MIDI Thru Box
right after the RX21 feeding microKORG / KP3+ / Volca Bass
independently, instead of relying on KP3+ to re-transmit.

### Per-device settings

| Device | Setting | Why |
| --- | --- | --- |
| RX21 | Leave on internal clock (default after power-cycle) | Master — everything else follows it |
| microKORG | Global mode → MIDI page → `CLOCK` = `EXT` or `AUTO` | Arpeggiator follows incoming clock instead of running free |
| KP3+ | MIDI settings page (Shift + Program Memory 1 on the KP3 lineage) → receive external clock | Tempo-synced FX/loopers lock to the chain; it relays clock out its OUT by default once receiving it |
| Volca Bass | None — no display, no menu | Auto-follows valid incoming MIDI clock at MIDI IN |

Clock/start/stop are MIDI real-time messages and ignore channel
numbers — no need to match MIDI channels across devices for sync,
only if you also want note-triggering between them.

---

## Audio chain (Kaoss Pad live, recorded via Scarlett 2i2)

The KP3+ only has one stereo audio in, so multiple sources need
summing first. The Scarlett 2i2 is a straight 2-in/2-out audio
interface (no MIDI ports, no internal mixer) — it's the recording
endpoint, not the summing point.

```
RX21 audio out ─┐
microKORG audio out ─┼─► small mixer ─► KP3+ audio IN ─► KP3+ audio OUT ─► Scarlett 2i2 in 1+2 ─► USB ─► DAW
Volca Bass audio out ─┘
```

Put the KP3+ on the mixer's **master bus insert** (not a single
channel) if the mixer has one — that's the standard way to use a
Kaoss Pad live (filter sweeps/glitches over the whole mix), and it
doesn't cost a mixer channel.

**Gap:** still need a small mixer (e.g. Behringer Xenyx 302/502) to
sum the three sources before the KP3+ — the 2i2 can't substitute for
that.

### Scarlett 2i2 settings

- Set as the DAW's / system's audio device.
- Match sample rate between DAW and interface (44.1 or 48kHz, pick one).
- Buffer size ~256–512 samples for a start.
- Both inputs to line level (not instrument/mic) — feeding it the
  KP3+'s line-level stereo out.
- Gain knobs around noon, adjust down if input LEDs go red.

---

## Linux MIDI routing (no DAW-specific clock config needed)

Since recording is on Linux, the clock relay through the USB-MIDI
interface is done at the **ALSA sequencer** level instead of via any
one DAW's MIDI-thru preferences — works regardless of what recording
software is open, and adds no DAW overhead.

```bash
aconnect -l          # list all MIDI clients/ports, find the USB-MIDI interface
```

If it shows as **one port** with both read+write capability:

```bash
aconnect <client>:<port> <client>:<port>   # e.g. aconnect 24:0 24:0
```

If it shows as **two separate ports** (one in, one out):

```bash
aconnect 24:0 24:1    # in-port → out-port
```

This echoes the RX21's clock straight back out to the microKORG at
the OS level. To persist across reboots/replugs, either script it at
login or use [`auto_midi_connect`](https://github.com/stevelittlefish/auto_midi_connect)
to watch for the device and re-run `aconnect` automatically.

This is pure ALSA sequencer, unrelated to JACK/PipeWire — only the
Scarlett's audio needs those.

---

## Sources

- [MIDI Functions — Yamaha RX21 Product Manual](https://www.manualslib.com/manual/196189/Yamaha-Rx21.html?page=39)
- [Got Yamaha RX21 forum thread](https://yamahamusicians.com/forum/viewtopic.php?t=3519)
- [How to sync microKorg to external sequencer — Korg Forums](http://www.korgforums.com/forum/phpBB3/viewtopic.php?t=108607)
- [Korg Forums: How do I send MIDI clock from KP3?](https://korgforums.com/forum/phpBB3/viewtopic.php?t=52076)
- [aconnect(1) man page](https://linux.die.net/man/1/aconnect)
