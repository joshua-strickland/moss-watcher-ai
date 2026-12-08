# Moss Watcher: Song Analysis Notation Syntax

This document defines the standardized syntax used to describe sounds, timing, positions, and patterns in our YAML song analysis files. Agents and LLMs must strictly adhere to these rules to ensure consistent dataset parsing across all song analyses.

## 1. Timing and Position Format

All timing and positional references must be indicated using strict DAW notation format:
**`Bar.Beat.16th`**

- **Bar:** The measure number, **relative to the start of the section** (bar 1 is the first bar of the section).
- **Beat:** The quarter-note beat within the bar (1 to 4 in 4/4 time).
- **16th:** The 16th-note division within the beat (1 to 4).

Positions are section-relative so that correcting one section's `duration_bars` never forces renumbering later sections. Absolute song positions are derived by adding up the `duration_bars` of the preceding sections.

## 2. Indicating Duration and Spans

When denoting a span of time (e.g., an element that plays for 8 bars), use the exact start point and the exact end point (up to, but not including). The end position should cleanly line up with the start position of the following bar or section.

**Format:** `[Start_Position] - [End_Position]`

### Rules for Spans:
- **DO NOT** use relative terminology like "bar 1 to 8".
- **DO NOT** end a full-bar span on the last beat of a bar (e.g., `8.4.4`).
- **DO** use the start of the *next* bar to indicate the end of a span that lasts a full number of bars.
  - *Example:* An 8-bar loop starting at the beginning of a section spans from `1.1.1 - 9.1.1`.
- If an element is present in *both* bar 15 and bar 16, its span is `15.1.1 - 17.1.1` (because it lasts through the entirety of bar 16, ending at the moment bar 17 begins).

## 3. Open-Ended Timings
If an element starts mid-section at a specific position and continues until the end of the section, use `end` as the end position.
- **Correct:** `17.1.1 - end`
- **Whole-Section Shortcut:** When a sound plays from the very start through the end of a section, use `active: constant` instead of `active: ["1.1.1 - end"]` (see Section 7).
- **Incorrect:** `17.1.1 and on`, `bar 17 and on`

## 4. Single Hits and Exact Placements
If an element hits exactly once or starts at a precise time without a defined span, use a single DAW coordinate.
- **Correct:** `8.1.1`
- **Incorrect:** `bar 8`
- **Correct:** `16.3.1` (Meaning bar 16, beat 3, first 16th note)

## 5. Ambiguous or Repeating Patterns
If a pattern repeats relative to the current bar and you want to denote the beat/16th positions without specifying a bar number, use `x` as a wildcard for the bar. This is for describing a sound's `pattern`, not its `timing`.
- **Correct:** `x.2.1` or `x.4.3`
- **Incorrect:** `bar.2.2` or `beat 2`

## 6. The Sound Library

Each file has a top-level `sounds:` map. Each entry describes a sound once — what it *is* — keyed by a `snake_case` ID:

```yaml
sounds:
  prime_pluck:
    category: Synth - Pluck     # required
    label: prime synth pluck
    tonality: ...
    automation: ...
    frequencies:                # optional (all values in Hz)
      fundamental_hz: 52
      fundamental_range_hz: [39, 58]
      span_hz: [35, 180]
```

Section elements reference a sound with `sound: <id>`. The library holds only what the sound *is*; what it *plays* belongs to the section, so `pattern` and `scale_degrees` are always written on the element:

```yaml
- sound: prime_pluck
  pattern: shifts between 8th & quarter notes
  scale_degrees: "1 - 6 - 3 - 7"
  notes: reverb amount changes to accent certain notes
  timing:
    hits: ["7.4.3"]
```

Any of `label`, `tonality`, `automation`, or `frequencies` set on the element overrides the library value for that section only (for example, setting `frequencies: { span_hz: [38, 200] }` on a low-passed intro kick). Use `notes` for what is different about the sound in that section (more reverb, louder hits) instead of rewriting `tonality`.

One-off sounds that appear in only one place may be written inline with `category` instead of `sound`.

## 7. The Timing Object

Every element has a `timing` object describing *when* it plays, using the notation from sections 1–4:

```yaml
timing:
  description: free text, for loose or approximate timing
  active:                 # spans where the sound plays, OR `active: constant` for the whole section
    - "1.1.1 - 9.1.1"
    - "17.1.1 - end"
  hits:                   # single moments (entries, one-shots, fills)
    - "12.4.1"
  repeat:                 # regular cycles
    - start: "13.1.1"
      every_bars: 4       # a new cycle starts every 4 bars
      length_bars: 2      # each occurrence lasts 2 bars
      until: "33.1.1"     # optional, end exclusive, defaults to end
  mutes:                  # spans or single positions where the sound drops out
    - "16.4.1"
    - "48.1.1 - end"
```

Rules:
- At least one of `active`, `hits` or `repeat` is required; `description` alone is not enough.
- Use `active: constant` whenever the sound plays across the whole section; it can still be paired with `mutes` to carve out drop-outs (e.g., `active: constant` + `mutes: ["16.4.1"]`).
- `active`, `hits` and `repeat` combine: the sound plays wherever any of them says it does. `mutes` are then removed from that result.
- A single-position mute means the hit at that position is dropped.
- List spans in order and do not overlap them.
- When the real timing is loose ("roughly every 3-4 bars"), write the best approximation in the strict fields and explain it in `description`.

## 8. Scale Degrees (`scale_degrees`)

Use `scale_degrees` on a section `element` (such as a bassline, chordal pad, drone, pluck, or arp) to record its repeating note or chord-root path across that section:

- **Use Arabic numbers (`1`–`7`, or `8` for octave), never Roman numerals:**
  - **Correct:** `"1 - 6 - 3 - 7"`, `"6 - 4 - 1 - 5, 6 - 4 - 1 - 3"`, or `5` (single pedal/drone note)
  - **Incorrect:** `"i - VI - III - VII"` (reserve Roman numerals for section-level `chord_progression` when noting Major/minor chord qualities)
- **Diatonic to `track_metadata.key_signature`:** Numbers are interpreted directly within the stated key scale (for example, in `G Minor`, `"1 - 6 - 3 - 7"` means `G - Eb - Bb - F`). Prefix with `b` or `#` **only** when a note is borrowed outside the track's key signature (e.g., `#7`).

By following these strict parsing rules, an LLM or a timeline UI reading these YAML files can precisely recreate the timeline of a track without ambiguity.
