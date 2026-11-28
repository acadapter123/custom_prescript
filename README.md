# Custom Prescript

A single-page web app that lets users upload a `.txt` file, persists the lines in the browser with `localStorage`, and reveals a random line (or `"yes"` / `"no"`) using an animated character-scrambling effect powered by PyScript.

## Features

- **`.txt` File Upload:** Reads uploaded text files line by line and filters out blank lines.
- **Browser Persistence:** Saves parsed lines in `localStorage` under `saved_txt_lines` so data stays available across page reloads on the same browser and origin.
- **Scrambled Reveal Animation:** Cycles random characters and progressively reveals the chosen result in uppercase (`_TEXT_`).
- **Yes / No Mode:** Picks randomly between `"yes"` and `"no"` without requiring an uploaded file.
- **Clear Data:** Removes saved lines from `localStorage` and resets the file input.

## Project Structure

```text
custom-prescript/
└── index.html