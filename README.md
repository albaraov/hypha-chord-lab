# HYPHA / Chord Lab

A harmony and listening lab. Type a chord progression, hear it with different timbres, and copy the equivalent code for [Strudel](https://strudel.cc).

**Live demo:** [[https://albaraov.github.io/hypha-chord-lab/](https://albaraov.github.io/hypha-chord-lab/)](https://albaraov.github.io/hypha-chord-lab/)

## Features

- **Progression.** Enter chords separated by spaces, commas or dashes (`G - Bm - C - Cmaj7`). Both English and Latin chord names work (`Lam - Sim - Rem`), along with accidentals written as `#`, `b`, `♯` and `♭`. Three example progressions are one click away.
- **Chord types.** Major, minor, `7`, `maj7`, `m7`, `dim`, `dim7`, `aug`, `sus2`, `sus4`, `add9`, `madd9`, `5`, `6`, `m6` and `m7b5`.
- **Single-chord audition.** Click any chord to hear it on its own, with its notes shown.
- **Instruments.** Soft piano, clean electric guitar, ambient guitar, electric bass, strings, analog synth, sine sub-bass and bell.
- **Playing style.** Chords, arpeggio, drone, repeating riff, or roots only.
- **Controls.** Octave, tempo, duration, filter, reverb and volume, all adjustable in real time, plus a loop option.
- **Strudel code.** Generates the pattern with `setcpm`, `note`, `s`, `slow`, `attack`, `release`, `lpf`, `room` and `gain`, ready to copy or open in Strudel.

## Usage

It is a single static page with no dependencies and no build step. Open `index.html` in a browser, or publish it as-is on GitHub Pages.

## Notes

- All audio is synthesized locally with the Web Audio API. Nothing external is loaded.
- The timbres are approximations, not the original Strudel samples, so the result in Strudel will sound different.
- Browsers require a click before audio can play.

## Structure

```
index.html    the whole page (HTML, CSS and JS)
README.md
```
