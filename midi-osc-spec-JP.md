# MIDI ⇄ OSC 変換仕様書（Draft v1.0）

## 概要

本仕様は **MIDI 1.0 メッセージ**を **Open Sound Control (OSC 1.0)** 形式に変換するためのルールを定義する。
目的は、MIDIデバイスとOSCベースのアプリケーション間の通信を構造的かつ人間可読な形で双方向に実現することである。

---

## 仕様バージョン

| 項目 | 値 |
|------|----|
| バージョン | 1.0 (Draft) |
| 最終更新日 | 2025-10-25 |
| ライセンス | MIT |
| 対応 | MIDI 1.0, OSC 1.0 |

---

## OSC アドレス体系

すべてのMIDIイベントは `/midi/...` 以下のアドレス空間で表現する。

```
/midi/<event_kind>/<channel>/<parameter...>
```

### イベント種別

| 種別 | 内容 |
|------|------|
| note | Note On / Off |
| cc | Control Change |
| program | Program Change |
| pitchbend | Pitch Bend Change |
| aftertouch | Channel Aftertouch |
| polyafter | Polyphonic Aftertouch |
| sysex | System Exclusive (SysEx) |
| misc | その他の非チャンネルイベント（Start/Stop/Clockなど） |

---

## イベントごとの対応

### Note On / Off
```
アドレス: /midi/note/<channel>
引数: (int note_number, float velocity)
velocity=0.0 の場合は Note Off とみなす
```
Velocity は 0.0〜1.0 に正規化する。

### Control Change
```
アドレス: /midi/cc/<channel>/<cc_number>
引数: (float value)
範囲: 0.0〜1.0（MIDI値 0〜127）
```

### Program Change
```
アドレス: /midi/program/<channel>
引数: (int program_number)
範囲: 0〜127
```

### Pitch Bend
```
アドレス: /midi/pitchbend/<channel>
引数: (float value)
範囲: -1.0〜+1.0（MIDI値0〜16383を8192中心として正規化）
```

### Channel Aftertouch
```
アドレス: /midi/aftertouch/<channel>
引数: (float pressure)
範囲: 0.0〜1.0
```

### Polyphonic Aftertouch
```
アドレス: /midi/polyafter/<channel>/<note_number>
引数: (float pressure)
範囲: 0.0〜1.0
```

### System Exclusive
```
アドレス: /midi/sysex
引数: (blob data)
```
SysExデータはそのままのバイト列（0xF0〜0xF7）で扱う。

### System Common / Real-Time
```
アドレス: /midi/misc/<event_name>
引数: なしまたは空
```
例: `/midi/misc/start`, `/midi/misc/stop`, `/midi/misc/clock`

---

## 変換ルール

| MIDI型 | OSC型 | 変換ルール |
|---------|--------|-------------|
| uint7 (0–127) | float | value / 127.0 |
| int14 (0–16383) | float | (value - 8192) / 8192.0 |
| bytes | blob | そのまま |

逆変換では上記を反転する。

---

## 例

```
/midi/note/1 60 0.8        → Note On (ch1, note60, vel102)
/midi/note/1 60 0.0        → Note Off
/midi/cc/2/7 0.5           → CC7 value64
/midi/pitchbend/1 -0.5     → Bend 4096
```

---

## ライセンスとクレジット

- © 2025 Nagitch Project — MIT License  
- “OSC” は UC Berkeley CNMAT によるオープン仕様。  
- “MIDI” は MIDI Manufacturers Association (MMA) の登録商標。
