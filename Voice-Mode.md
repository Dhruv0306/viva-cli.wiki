# Voice Mode

Speak your answers and have questions read aloud, entirely local
(faster-whisper for transcription, Piper for synthesis). Available in
both the CLI (Phase 11) and viva room (Phase 12).

## Setup

```bash
pip install -e ".[voice]"
viva voice setup [--stt-model small] [--tts-voice en_US-lessac-medium]
```

`viva voice setup` pre-pulls both models so a live session never stalls
on a first-run download. Then set `VOICE_ENABLED=true` in `.env` before
`viva start`/`resume`/`serve`.

## Behavior

- Recording time counts as answering time, same as typing. Only STT/TTS
  *compute* is excluded from the answer clock.
- Falls back to typed input automatically if nothing's heard, or if a
  model, microphone, or speaker isn't available. Voice degrades
  gracefully rather than blocking a session.
- A spoken answer is transcribed and shown for review before it's
  submitted; it's never auto-submitted sight-unseen.
- In viva room, voice is a per-browser-session toggle on the start
  form. It's shown only once `VOICE_ENABLED=true` and the browser
  itself supports it (a secure context, HTTPS or `localhost`, with
  microphone access). Each open tab decides independently; nothing is
  stored server-side about which sessions have it on.

## Under the hood

- STT: faster-whisper, forced to CPU inference (an incompatible-GPU
  crash was found during real-hardware testing when relying on
  automatic hardware selection), with a VAD filter.
- TTS: Piper, synthesized server-side and served as WAV in viva room
  (not the browser-native `speechSynthesis` API, for voice-quality
  consistency with the CLI).
- Browser capture: raw PCM via `AudioWorklet`, not `MediaRecorder`, to
  avoid adding a server-side audio-decode dependency; resampled
  client-side to 16kHz.

Full design rationale:
[`docs/system-design/16-phase-11-voice-io-design.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/16-phase-11-voice-io-design.md)
(CLI) and
[`docs/system-design/17-phase-12-web-voice-io-design.md`](https://github.com/Dhruv0306/viva-cli/blob/main/docs/system-design/17-phase-12-web-voice-io-design.md)
(browser).
