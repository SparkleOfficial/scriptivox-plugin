# Scriptivox for Claude and ChatGPT

Scriptivox turns recorded audio and video into accurate text: meetings, interviews, lectures, podcasts and videos, in 119 languages, with speaker labels and timestamps. This plugin connects your Scriptivox account to Claude or ChatGPT and adds skills that transcribe any recording (speech to text) and turn transcripts into something useful.

**Try it without a recording of your own:** ask "Transcribe this sample meeting and show who said what: https://www.scriptivox.com/samples/weekly-product-sync.mp3". It is a 54-second meeting between two people. In Antigravity it is free and its transcript comes back at once; in other apps it counts as one transcription on your plan, like any link.

## What you can do

- **Transcribe a link** from Google Drive, Dropbox, OneDrive, SharePoint (including Teams recordings shared with "Anyone with the link"), TikTok, Instagram, Facebook, X or Snapchat, or a direct link to an audio or video file on any public website.
- **Drop a file** into an upload box in the chat (up to 5 GB), in apps that show interactive screens.
- **Send a bot** to record a Zoom, Google Meet, Teams or Webex call. In Claude it takes the website's booking settings (meeting name, language, the bot's name on Pro, keeping the video, the join message, the folder), and it can book the meetings you pick one by one without a connected calendar.
- **Read, search and export** transcripts already in your library: PDF, Word, TXT, CSV, SRT or VTT, several at once as one ZIP, with the website's export options (words, characters and seconds per caption, timestamps, speakers).
- **Fix a transcript**: rename its speakers, correct words or lines, or go back to the original.
- **Organise your library**: create, rename and delete folders and workspaces, tag transcripts, and delete transcripts. Deleted transcripts go to the website's Trash, where only you can restore them; the assistant cannot see or empty Trash. Deleting a folder, a workspace or several transcripts at once needs your yes in the chat first.
- **Your calendar's meetings**: if you connected a calendar on the website, see your upcoming meetings and turn the recording bot on or off for any of them, or for all ("record all meetings", after your yes). In Claude you can also see and change the calendar bot's settings (language, video, join message, who gets the summary email), after your yes. Connecting or disconnecting a calendar is only done on the website.
- **Meeting summaries** (Claude): read the summary the website shows for a recorded meeting (purpose, key points, action items with owners), and show its share link in a box with Copy and Stop sharing. Emailing the summary to attendees needs your yes on the exact list first.
- **Edit subtitles** in the chat and download SRT or WebVTT.
- **Your Scriptivox emails**: see which ones you get and switch activity emails, tips and offers, or notes from the team off or on. Account, security and billing emails always send.
- **Feedback**: rate a transcript or report a problem to the Scriptivox team. The assistant shows you the exact text first and sends it only with your OK.
- **Run your automations** (Claude): list and run the automations you built on the website. Creating and editing them stays on the website.

## Skills

| Skill | What it writes |
| --- | --- |
| `transcribe-recording` | The transcript of any recording (a file, an attachment or a link), with speakers and timestamps |
| `meeting-minutes` | Summary, decisions, action items with owners and due dates, open questions |
| `podcast-show-notes` | Title ideas, summary, chapters with timestamps, quotes, things mentioned |
| `subtitles` | SRT/VTT subtitles, timing fixes, translation with the same timings |
| `interview-analysis` | Themes, quotes with timestamps, how answers compare across interviews |
| `lecture-notes` | Study notes: outline, key terms, worked examples, review questions, each with timestamps |
| `translated-captions` | Subtitles in another language, with every timestamp kept |
| `upload-from-computer` | Nothing: it sends a recording from your computer to Scriptivox in Claude Code and other apps with a terminal |

In Claude Code, `/scriptivox:transcribe` and `/scriptivox:minutes` run the first steps for you.

## Account and billing

You sign in to your own Scriptivox account when you connect it: in Claude, on the plugin's Connectors tab or in Settings → Connectors; in Claude Code, with `/mcp`. The sign-in page asks what the connection uses: your Scriptivox plan (the same minutes and limits as the website; it cannot buy a plan, add credit or create API keys) or your API credits, and how much it may do. You can see, change and disconnect the connection at https://www.scriptivox.com/account/connections.

## What it connects to and what it sends

The plugin has one connection: the Scriptivox server at `https://platform.scriptivox.com/mcp`. In Claude chat, Cowork and ChatGPT it runs no code on your computer. In Claude Code (or another app with a terminal), to send a file from your computer the `upload-from-computer` skill has the assistant run one `curl` command, written out in that skill, that uploads that file over HTTPS to Scriptivox's file storage (on a plan connection, `cloud.scriptivox.com`), at a one-time address the Scriptivox server gives for that file. The server supplies only that address. Nothing is installed and nothing else runs. Links you ask it to transcribe, files you upload in the chat, and meeting links you send a bot to go to Scriptivox for transcription. Transcript text comes back to the chat so the assistant can work with it, so the chat app's own data policy applies to it as well. Scriptivox's handling of your data is described in its privacy policy (below).

Meeting bots join calls as a visible participant named after Scriptivox. Tell the other people on the call that it is being recorded.

## Privacy policy

https://www.scriptivox.com/privacypolicy

## Install

- **Claude (claude.ai, desktop, Cowork):** add Scriptivox from the connector and plugin directory.
- **Claude Code:** add Scriptivox from Claude's plugin directory. Or add it from this repository: `/plugin marketplace add SparkleOfficial/scriptivox-plugin`, then `/plugin install scriptivox@scriptivox`.
- **ChatGPT:** add Scriptivox from the plugin directory.

## Support

support@scriptivox.com · https://www.scriptivox.com/docs/mcp
