# RUIDO / CODE 9.0

An audiovisual creative-coding lab that runs locally in the browser. Write code in JavaScript, p5.js, Python (Pyodide) or an experimental video engine, layer it, and make it react to sound.

## Features
- Layered compositions with JavaScript, p5.js, Python and experimental video engines
- Audio-reactive visuals: bass/mid/high bands, beat and BPM estimation, waveform and spectrum
- Sound choreography, gesture recording, MIDI control and a visual score timeline
- Pattern library, project save/restore (JSON), PNG and real-time video export

## Run locally
1. Install Python 3.
2. Run `python3 server.py` (Windows: `py -3 server.py`), or use `iniciar_ruido.command` (Mac) / `iniciar_ruido.bat` (Windows).
3. Open `http://localhost:8000` in Chrome.

Do not open `index.html` via `file://`. p5.js and Pyodide are loaded from jsDelivr on demand, so an internet connection is needed for those engines.

## Status
Experimental. Unit tests (`tests/`) use simulated workers and DOM and do not certify playback or export in a real browser. Only run code you trust.

> Note: the interface is in English; some in-app messages, the manual and the code examples are still in Spanish.

## Author
Alba Rodríguez Álvarez · Sound designer & creative coder
