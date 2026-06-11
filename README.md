# Hip & Hamstring Flow

A ~9 minute guided morning mobility routine for hips and hamstrings, as a single self-contained HTML page.

**Live:** https://rowted.github.io/hip-hamstring-flow/

- Guided player with per-step countdown, get-set transitions, and audio cues
- Keeps the phone screen awake while the player is running (Screen Wake Lock API)
- Works offline-ish: everything is in one file except the Google Fonts

## Adding or editing exercises

Everything lives in `index.html`:

1. Find the `steps` array in the `<script>` block. Each exercise is one object:
   `{ph:'warm'|'hip'|'ham', name, meta:[...], cue, dur (seconds), fig}`
2. `fig` points to a key in the `figs` object above it (the stick-figure drawings).
   Reuse an existing figure or add a new one.
3. Step counts, total time, and the sequence strip all update automatically.
