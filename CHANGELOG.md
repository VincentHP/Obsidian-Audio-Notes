# Changelog

## 1.0.1

- Add **Remove from history** to discard completed, failed, cancelled, or queued jobs without deleting notes or recordings.
- Persist removals across restarts and require active processing to stop before an entry can be removed.
- Hide **Open note** for missing output files and prevent stale buttons from recreating deleted notes.
- Restore an entry if saving its removal fails, and clear the stale error status after the last failed entry is removed.

## 1.0.0

- Start and stop Obsidian’s native recorder through a companion button or command.
- Save timestamped English transcripts and local Qwen summaries beside the starting note.
- Add a persistent processing queue, cancellation, pause/resume, and checkpoint-based retries.
- Preserve original recordings, unsaved editor content, and edits to generated notes.
- Provide guided setup for Whisper, FFmpeg, and the English transcription model.
- Include a dependency-free build, 21 automated checks, and GitHub Actions verification.
