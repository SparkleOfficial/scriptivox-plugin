---
name: upload-from-computer
description: Send an audio or video file from this computer to Scriptivox and start its transcription. Use when someone attaches a recording, or gives the path or name of a recording on their computer. In Claude chat and Cowork, use the upload box (upload_file); in Claude Code, use upload_link.
---

# Send a file from this computer to Scriptivox

The hosted Scriptivox connection cannot read this computer's files on its own, so the file reaches Scriptivox in one of these ways. Pick the first that fits.

## In Claude chat and Cowork: the upload box

- **A file attached to the message:** call `upload_file` at once with the file's name as `file_name`; the box asks the person to pick that file. Do not use `upload_link` or your code sandbox for it.
- **A file on the computer that is not attached:** call `upload_file`. An upload box appears in the chat; nothing uploads until they pick the file there (up to 5 GB).
- **A file that is already online** (Google Drive, Dropbox, OneDrive, a public web address): call `transcribe_url` with the share link instead.

The box shows what happens next and when the transcript is ready. Where no progress shows, call `transcribe_status` with `wait_seconds: 25` until it is completed, and read it with `get_transcript`.

## In Claude Code

Call `upload_link` with the file's full path, plus any options the person asked for (such as `language` or `diarize`). The tool's own description says how the file is sent and what comes back.

When the file has arrived:

- On a Scriptivox plan connection, call `start_transcription` with the `transcription_id`. Nothing is transcribed until then.
- On API credits, call `transcribe_upload` with the `upload_id` (and `language` when you know it). It bills the API credits.

Then wait for it with `transcribe_status` (`wait_seconds: 25`) until it is completed, and read it with `get_transcript`.

## When it does not work

If the file cannot be sent, tell the person what went wrong in plain words. Offer the upload box (`upload_file`) in Claude chat or Cowork, or a share link to the file (`transcribe_url`).

Scriptivox takes audio and video files: MP3, WAV, M4A, AAC, FLAC, OGG, OPUS, WMA, MP4, MOV, MKV, WEBM, AVI and similar. For any other kind of file, say that Scriptivox does not take it and stop.
