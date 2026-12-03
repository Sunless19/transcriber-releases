# Transcriber

Desktop app for Windows that turns any **video or audio** into a **transcript with speaker labels** (Speaker 1, Speaker 2, …), or **records a meeting** and transcribes it automatically when you stop.

- **Whisper large-v3** for high-accuracy transcription (GPU-accelerated on NVIDIA cards)
- **pyannote community-1** speaker recognition, built in
- Export to Word, TXT, SRT/VTT subtitles, JSON
- Runs fully **offline** on your PC after setup; your files are never uploaded

## Download

Get the latest `Transcriber-vX.Y.Z-windows.zip` from **[Releases](../../releases/latest)**, extract it, and run `setup.bat` once (it downloads ~3 GB of AI libraries and adds a desktop shortcut).

**Requirements:** Windows 10/11 64-bit, ~8 GB disk. An NVIDIA GPU with 4 GB+ is recommended (CPU works, but slower).

## Notes

Recording people may require their consent where you live. Please tell participants when you record a meeting.

Third-party licenses: see `NOTICE.md` in the download. The speaker model is © pyannoteAI, CC BY 4.0.
