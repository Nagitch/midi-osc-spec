# MIDI ⇄ OSC Conversion Specification (Draft v1.0)

## Overview

This document defines a bidirectional mapping between **MIDI 1.0 messages** and **Open Sound Control (OSC 1.0)** messages.
Its purpose is to enable structured, human-readable, and interoperable communication between MIDI devices and OSC-based applications.

---

## Specification Version

| Field | Value |
|--------|--------|
| Version | 1.0 (Draft) |
| Last Updated | 2025-10-25 |
| License | MIT |
| Compatibility | MIDI 1.0, OSC 1.0 |

---

## OSC Addressing Scheme

All MIDI events are represented under the `/midi/...` namespace.

```
/midi/<event_kind>/<channel>/<parameter...>
```

### Event Kinds

| Kind | Description |
|------|--------------|
| note | Note On / Off |
| cc | Control Change |
| program | Program Change |
| pitchbend | Pitch Bend Change |
| aftertouch | Channel Aftertouch |
| polyafter | Polyphonic Aftertouch |
| sysex | System Exclusive (SysEx) |
| misc | Other non-channel messages (Start/Stop/Clock etc.) |

---

## Event Mapping

### Note On / Off
```
Address: /midi/note/<channel>
Args: (int note_number, float velocity)
velocity=0.0 is treated as Note Off
```
Velocity is normalized to 0.0–1.0.

### Control Change
```
Address: /midi/cc/<channel>/<cc_number>
Args: (float value)
Range: 0.0–1.0 (MIDI 0–127)
```

### Program Change
```
Address: /midi/program/<channel>
Args: (int program_number)
Range: 0–127
```

### Pitch Bend
```
Address: /midi/pitchbend/<channel>
Args: (float value)
Range: -1.0–+1.0 (MIDI 0–16383 centered at 8192)
```

### Channel Aftertouch
```
Address: /midi/aftertouch/<channel>
Args: (float pressure)
Range: 0.0–1.0
```

### Polyphonic Aftertouch
```
Address: /midi/polyafter/<channel>/<note_number>
Args: (float pressure)
Range: 0.0–1.0
```

### System Exclusive
```
Address: /midi/sysex
Args: (blob data)
```
Raw SysEx bytes (0xF0–0xF7) are passed as-is.

### System Common / Real-Time
```
Address: /midi/misc/<event_name>
Args: none or empty
```
Examples: `/midi/misc/start`, `/midi/misc/stop`, `/midi/misc/clock`

---

## Conversion Rules

| MIDI Type | OSC Type | Conversion |
|------------|-----------|-------------|
| uint7 (0–127) | float | value / 127.0 |
| int14 (0–16383) | float | (value - 8192) / 8192.0 |
| bytes | blob | raw |

Reverse conversion is symmetrical.

---

## Examples

```
/midi/note/1 60 0.8        → Note On (ch1, note60, vel102)
/midi/note/1 60 0.0        → Note Off
/midi/cc/2/7 0.5           → CC7 value64
/midi/pitchbend/1 -0.5     → Bend 4096
```

---

## License and Credits

- © 2025 Nagitch Project — MIT License  
- “OSC” is an open specification by CNMAT, UC Berkeley.  
- “MIDI” is a registered trademark of the MIDI Manufacturers Association (MMA).
