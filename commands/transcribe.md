---
description: Transcribe a recording with Scriptivox (a link, or a file on this computer)
argument-hint: <link or file path> [language]
---

Transcribe "$ARGUMENTS" with Scriptivox.

- If it is a link (Google Drive, Dropbox, OneDrive, SharePoint, a social-media post, a direct link to an audio or video file, or any other link), call `transcribe_url` (pass the language if one was given). For a link Scriptivox cannot take, YouTube included, its answer says what works instead (usually the recording as a file): follow it. In Claude, on a Scriptivox plan connection, the answer brings the transcript itself when the job ends within about two minutes; otherwise it returns a `transcription_id`. A progress card then shows when the transcript is ready in apps that support it; where none shows, call `transcribe_status` with `wait_seconds: 25` until it is completed. Then read it with `get_transcript`.
- If it is a file (a path on this computer, or attached), the hosted Scriptivox connection cannot read it directly. In a Claude chat or Cowork, in ChatGPT and in the Antigravity app (they show Scriptivox's upload box), call `upload_file` first, even when you can run commands, and tell the person which file to pick there (in Claude chat, pass the attached file's name as `file_name`; never `upload_link` or your code sandbox for it; in ChatGPT, a file attached to the message goes with `transcribe_file`). In Claude Code, Antigravity's terminals and Remote Agents or another terminal (Codex, Cursor), or if the box does not appear, send it with the `upload-from-computer` skill (pass the language to `upload_link` if one was given).

Show the transcript with timestamps and speaker labels, and offer minutes, show notes or subtitles next.
