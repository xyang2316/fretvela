# FretVela

Find your way around the fretboard.

FretVela is a guitar fretboard learning web app for phones, tablets, and desktop browsers.

## Development status

**MVP 0.2.5 — implemented, with runtime validation pending.** The version is defined in the footer and VERSION constant in [index.html](index.html). The app uses standalone HTML, CSS and JavaScript, browser local storage, and generated WAV audio.

The status below describes source-code implementation, not a claim that all features have passed browser or device testing.

## Implemented features

### Note practice
- Standard guitar tuning; six strings, frets 1–12 (72 positions with all strings selected).
- Select strings; random or per-string practice order.
- Natural, sharp and flat answers, evaluated by pitch class (enharmonic equivalence).
- Configurable timer (default 10 seconds; 0 for unlimited), retry and reveal, first-attempt accuracy, automatic advance.
- Highlighted fretboard position, string/fret labels, generated WAV playback and optional automatic audio.

Evidence: [index.html](index.html) — start, answer, board, practice, sound, settings.

### Interval practice and explorer
- Four question modes: A — recognize an interval; B — find a fret position at the requested pitch; C — derive a note from an interval; D — derive a relative note from two positions. Mixed mode cycles through all four.
- Six shape-based difficulty selections for position-based questions, ascending/descending/both directions, 10/20/30/50 questions (default 20).
- Fretboard positions from open strings through fret 12; practice intervals from 1 to 12 semitones.
- Optional board display where applicable (required for B; omitted for C), timer, feedback, reveal and sequential two-note audio.
- Interactive explorer with selectable root, interval shapes, interval map and note map.
- Local interval answer history and completed-answer count.

Evidence: [index.html](index.html) — ivPairs, ivStart, ivAnswer, ivSound, intervalUI, ivNext.

### Reference

- TT denotes a tritone (augmented fourth or diminished fifth). In standard tuning, 4→3 uses the same shape as 5→4. Crossing the G–B boundary moves the target one fret higher going toward the thin strings, one lower in reverse.

- Open **Geometry** from the practice shortcut or Reference. Compare 27 vertical diagrams across 12 intervals, switch direction, and read string numbers and signed fret offsets. **Notes** and **By string** retain the original maps. Expand the same-fret rules below them.
- See [UI decisions and verification](docs/INTERVAL_UI.md) for the diagram conventions and remaining checks.
- Full six-string note map for frets 0–12, natural-note highlighting, sharp/flat/both notation.
- Relative interval shape cards from minor second to octave, selectable root string and direction, with a fixed reference root at fret 6 and targets within ±4 frets.
- Same-fret ascending rules: one string = P4, two strings = m7; subtract one semitone when crossing G–B.

Evidence: [index.html](index.html) — referenceUI, refShape, refRules.

### Progress, settings and data
- Note-practice daily answer count, overall first-attempt accuracy, average response time, total answers, per-string accuracy, mastery heatmap and latest 14 completed sessions.
- English and Simplified Chinese UI, light/dark/system themes, responsive portrait and compact landscape layouts, icon navigation.
- Local persistence for note and interval settings, sessions and history.
- JSON export of note-practice configuration, history and current session.

Evidence: [index.html](index.html) — stats, settings, backup, read/write, ivSave, render and CSS media queries.

### PWA and updates
- Standalone web app manifest and SVG icon.
- Service worker registration, initial asset caching, network-first fetch with cached fallback, and old-cache cleanup.
- Manual and automatic version checks, with reload when an update is accepted or manually requested.

Evidence: [manifest.webmanifest](manifest.webmanifest), [icon.svg](icon.svg), [sw.js](sw.js), [index.html](index.html) — checkUpdate.

## Remaining work and known limitations

- [ ] Extend JSON backup to include interval data and implement import/restore. The current backup function exports only cfg, hist and session; no import UI or handler is present.
- [ ] Add detailed interval progress statistics. Interval history is stored, but the Progress page aggregates note-practice records only.
- [ ] Add automated tests and CI. No test files, test runner configuration or CI workflows are present in the reviewed repository tree.
- [ ] Validate browser/device behavior, including mobile audio, PWA installation, offline fallback and update handling. Source code exists, but successful runtime behavior has not been verified by this review.

These are implementation gaps and verification tasks identified from the source, not a committed release schedule.

## Running and deployment

Serve the repository directory with a static HTTP server (for example, `python3 -m http.server 8000`) and open `http://localhost:8000/`. Service workers require a secure context (HTTPS or localhost).

GitHub Pages target: https://xyang2316.github.io/fretvela/

The deployment URL was documented in the original README; live deployment status could not be verified during this review.

## Source layout

- [index.html](index.html) — application UI, practice logic, audio, reference, statistics and settings.
- [manifest.webmanifest](manifest.webmanifest) — PWA metadata.
- [sw.js](sw.js) — service worker and offline caching.
- [icon.svg](icon.svg) — app icon.
