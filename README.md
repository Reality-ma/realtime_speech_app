# Real-time Bilingual Speech Transcription & Translation Demo

This project provides a FastAPI WebSocket backend with Whisper-based ASR and translation pipelines,
plus a simple HTML/JS frontend that records audio, selects the loudest channel, and streams it in near real-time.

## Features
- Multi-channel RMS energy detection, only streams loudest channel
- Short-chunk (~0.8s) near-real-time Whisper transcription
- Translation EN<->ZH
- TTS with base64 audio playback in browser
- Configurable via environment variables:
  - `WHISPER_SIZE` (default: small)
  - `WINDOW_SECONDS` (default: 0.8)

## Run locally
```bash
pip install -r requirements.txt
uvicorn app:app --reload --host 0.0.0.0 --port 7860
```

Then open `index.html` in your browser and connect to ws://localhost:7860/ws

## Deploy on Hugging Face Spaces
- Set the `WHISPER_SIZE` and `WINDOW_SECONDS` environment variables if needed.
- Ensure the app listens on `0.0.0.0` and port 7860.
