# Custom Prescript

A single-page web app that lets users upload a `.txt` file, persists the lines in the browser with `localStorage`, and reveals a random line (or `"yes"` / `"no"`) using an animated character-scrambling effect powered by PyScript.

## Features

- **`.txt` File Upload:** Reads uploaded text files line by line and filters out blank lines.
- **Browser Persistence:** Saves parsed lines in `localStorage` under `saved_txt_lines` so data can stay available across page reloads (no UI for this yet).
- **Scrambled Reveal Animation With SFX:** Cycles random characters and progressively reveals the chosen result in uppercase (`_TEXT_`) while playing the beeper sound effect.
- **Yes / No Mode:** Picks randomly between `"yes"` and `"no"` without requiring an uploaded file.
- **Cyrus Safeguards:** Prevent Cyrus' 82 lines of slop from dominating prescript selection rng.

## Project Structure

```text
custom-prescript/
└── index.html