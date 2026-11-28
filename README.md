# E-Ink Math Pad (`eink-math-pad`)

Low-latency E-ink stylus handwriting-to-LaTeX notepad built for **Onyx Boox Go 10.3** and **Boox Palma 3**.

- **Low-Latency Stylus Canvas**: Uses `{ desynchronized: true }` 2D context and `getCoalescedEvents()` for crisp Wacom EMR pen capture with zero grey anti-aliasing smear.
- **Auto-Convert on Pen Pause**: Automatically crops new ink strokes 1.5s after lifting the stylus (or on manual tap), sends the cropped PNG to Gemini Vision, and replaces the ink with rendered KaTeX + editable LaTeX source.
- **In-Place Canvas Cards + Full LaTeX Document Stream**: View recognized equations right where you wrote them on the page or copy the accumulated LaTeX derivation.
- **Zero Hardcoded Keys**: Reuses `matt_learning_gemini_api_key` from `localStorage` (shared across `tabletmatt100.github.io`) or prompts once locally in the browser.
