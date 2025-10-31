Interactive Coffee App - HTML5 CreateJS (Fixed)
======================================

This updated package fixes common issues:
- Quiz input is now positioned inside the page container so it's aligned with the canvas.
- The app prefers .mp3 audio if available for better browser compatibility; .wav left as fallback.
- Ticker listeners are ensured to be added only once.
- Overlay input is removed reliably when switching scenes.

Files:
- index.html : main HTML
- script.js  : CreateJS app logic (scenes, buttons, audio) - updated
- style.css  : basic styling
- /media/    : placeholder assets (bean.png, cup.png, pattern-bg.jpg, click.wav, history.wav)
  You can add click.mp3 and history.mp3 to the same folder; the app will prefer mp3 if present.

Notes:
- To run locally, open index.html in a modern browser. If audio doesn't play due to local file security, run a local server:
  python -m http.server
- Replace /media/history.mp3 with your male-narration audio (same filename) to have the narration play.
- If you want, I can also regenerate the zip including mp3 placeholders (or include your real MP3).
