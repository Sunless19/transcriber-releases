# Transcriber

Desktop app for Windows that turns any **video or audio** into a **transcript with speaker labels** (Speaker 1, Speaker 2, …), or **records a meeting** and transcribes it automatically when you stop.

- **Whisper large-v3** for high-accuracy transcription (GPU-accelerated on NVIDIA cards)
- **pyannote community-1** speaker recognition, built in
- Export to Word, TXT, SRT/VTT subtitles, JSON
- Runs fully **offline** on your PC after setup; your files are never uploaded

## Download

Get the latest release from **[Releases](../../releases/latest)**:

| File | What it is |
|---|---|
| **Transcriber-X.Y.Z-windows-setup.exe** | **Recommended.** Installer for your user (no admin rights), with shortcuts and a *Settings → Apps* entry. It downloads Python and the AI libraries (~3 GB) once. |
| **Transcriber-X.Y.Z-windows-x64.zip** | Portable folder: extract it, run `setup.bat` once, then use the desktop shortcut. |

**Requirements:** Windows 10/11 64-bit, ~8 GB disk. An NVIDIA GPU with 4 GB+ is recommended (CPU works, but slower). The first transcription downloads the Whisper model (~3 GB) once.

`SHA256SUMS.txt` in each release lists the files' checksums.

## Notes

Recording people may require their consent where you live. Please tell participants when you record a meeting.

Third-party licenses: see `NOTICE.md`. The speaker model is © pyannoteAI, CC BY 4.0.
