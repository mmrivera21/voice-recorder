# Voice Prompter

A single-page teleprompter and optional in-browser voice recorder. It is a static file with no backend, no account, and no tracking.

**Live page:** https://mmrivera21.github.io/voice-recorder/

## Prompter only (recommended)

This is the default mode. The page never uses the microphone, so you can record in the background with a high-quality app.

1. Plug in the Maono mic.
2. **iPhone:** In Settings → Voice Memos, set Audio Quality to Lossless. Open Voice Memos and start recording.
   **Android:** Open a recorder app set to WAV or the highest quality, and start recording.
3. Return to this page, jump to your section, and tap **Start scroll**. Tap the script (or press space) to pause and resume. Use **Mirror** if you are reading off a teleprompter glass. The screen stays awake.
4. When you finish, stop the recorder and save the files in the **F5 Voice Training** Drive folder.

## In-page recorder

Open Record mode over HTTPS, allow microphone access, and optionally run the **10-second mic test** first. Speak normally and include some S and T sounds. The test should say **Full quality**. If it says **Limited, use prompter mode + Voice Memos**, switch modes and record in Voice Memos instead.

The in-page recorder requests a raw mono stream (echo cancellation, noise suppression, and auto gain off) and captures PCM at the AudioContext's native rate, then saves 16-bit WAV files. Long sessions split automatically so each file stays under about 85 MB. Track settings are shown on screen. When you stop, use **Send to Drive** (or the download links).

Recordings are also kept in this browser until you remove them, so a refresh will not erase an unsaved take.

From the home-screen app, tap **Refresh** in the top bar to load an update. It will not refresh while you are recording, and takes already saved on the phone are kept.

## Silence guard (added Dec 7 2026)

On Dec 7 2026 six recordings made with this page's **Record** mode came out as valid 48 kHz mono 16-bit WAVs in which every sample was 0. The capture graph was running, because each file is full length at exactly 48 kHz, and the WAV writer is fine: the Dec 5 test recordings from this same page contain audio. So the zeros came in from the microphone side. The most likely causes are Android silencing a browser capture while another app holds the mic (Android 10+ gives the lower-priority app silence instead of an error), or the USB/Maono input not being routed to Chrome. The page had no check for this, and its small meter reads "-∞ dB" easily missed. A code bug that could make things worse was also fixed: re-opening the mic (warm-up, switching mics, starting a recording) left the previous microphone stream running.

Changes:
* The **AudioContext is created/resumed synchronously on the Record tap** (Chrome autoplay policy).
* **Pre-check:** after tapping **Record**, the page opens the mic and listens for up to 2.5 s. If the input is pure digital silence or below −70 dBFS, recording does **not** start. A full-screen red warning says **"No sound is reaching the mic: check the mic or close other apps using it"**, with **Try again** / **Close**.
* **3-second guard:** if nothing above −70 dBFS arrives in the first 3 s of recording, recording stops and the same warning appears. The silent file stays under "Saved on this phone", marked as silent.
* Stopping a take that never went above −70 dBFS, or a **10-second mic test** that is silent, shows the same warning.
* All input channels are mixed to mono (worklet and ScriptProcessor fallback). Previously opened mic streams are stopped instead of leaked.
* The story teleprompter (https://mmrivera21.github.io/teleprompter/) now also records voice-only WAVs in *Prompter only* mode, with the same guard.

Tests: `python3 test_recorder.py` (existing suite) and `python3 test_silence_guard.py <fake-audio.wav>`.
