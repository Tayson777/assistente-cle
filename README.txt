Voz Clemência — Web + PWA test package
=====================================

Files:
 - index.html : main web app (PT-PT default voice; uses Web Speech API).
 - manifest.json : PWA manifest.
 - service-worker.js : simple cache-first service worker for offline caching.
 - icons/: app icons (192 & 512).
 - audio/: placeholder audio files for emergency/help (replace with real TTS audio files for instant offline playback).

How to test locally (recommended):
 1) Serve the folder over HTTPS or localhost (service workers require secure context).
    Example using Python 3: run 'python -m http.server 8000' inside the folder, then open http://localhost:8000
    Note: on some browsers service worker requires HTTPS; localhost is allowed.
 2) Open the app in Chrome or Edge. You can select voice, type messages and press 'Enviar' to trigger TTS.
 3) To install as PWA: look for 'Install' in the browser address bar (or use the browser menu -> Install site).

Notes:
 - For production, replace placeholder audio files in /audio with short MP3/OGG recordings for emergency/help.
 - Integrate license checks on load and server endpoints for activation before enabling full features.
