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
