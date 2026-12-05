# Voice Recorder

A single-page, in-browser voice recorder with a built-in teleprompter. It is a static file with no backend, no account, and no tracking.

**Live page:** https://mmrivera21.github.io/voice-recorder/

Open the page over HTTPS, allow microphone access, and tap **Record**. Audio is captured as raw PCM with echo cancellation, noise suppression, and auto gain turned off, then saved as mono 16-bit WAV. Long sessions are split into parts automatically so each file stays under about 85 MB. When you stop, use **Send to Drive** (or the download links) and save the files in the **F5 Voice Training** folder.

Recordings are also kept in this browser until you remove them, so a refresh will not erase an unsaved take.
