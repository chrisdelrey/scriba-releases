# Scriba

**Meeting notes without a bot in the call.** Scriba records your microphone and the
call's audio on your own computer, transcribes it there, works out who said what by
voice, and writes notes in the format you choose. Nobody gets a "Scriba has joined the
meeting" notice, and your recordings never leave your machine.

The newest version is always on the
[Releases](https://github.com/chrisdelrey/scriba-releases/releases/latest) page.
Jump to [Download and install](#download-and-install).

## What makes it different

- **No bot joins your meeting.** Most note takers send an assistant into Zoom, Teams or
  Meet. Scriba listens on your side instead: your microphone and your computer's speakers
  or headset. It works with any app or browser meeting, phone calls through your PC, and
  conversations in the room.
- **It notices meetings for you.** Scriba sits in the tray. When Zoom, Teams, Webex, Slack
  or a browser call starts using your microphone it offers to take notes, and when the call
  winds down ("thanks, bye!", the app lets go of the mic, the line goes quiet) it asks
  whether to wrap up, and finishes on its own if you don't answer.
- **Transcription stays on your computer.** Speech-to-text runs locally (NVIDIA Parakeet),
  offline, faster than real time on an ordinary laptop. If you prefer, point it at OpenAI
  or your own Whisper server instead.
- **It knows who's talking.** Speakers are told apart by their voices, not by which side
  of the call they're on. Names come from context: introductions, people answering when
  they're addressed, the notes model's own review. Save a colleague's voice (with their
  consent) and Scriba suggests their name in future meetings. You can play any voice to
  check it, merge two that are really one person, or rename someone everywhere at once.
- **Your AI, your choice.** Notes are written by Claude with your own API key, Claude on
  Google Cloud Vertex AI, or any OpenAI-compatible service, including a local Ollama.
  Only the text transcript is sent, never the audio. Long meetings are handled in parts,
  so even small local models can do a full day's workshop.
- **Notes in the shape you want.** Templates for customer calls, sales discovery,
  one-on-ones, stand-ups, interviews, lectures, podcasts and more, or **Automatic**, where
  the AI picks the headings. Notes are written from your point of view: your profile
  (role, company, product names to spell right) shapes them, and your action items come
  first.
- **Corrections that stick.** Fix a misheard name or product once ("XIM" → "XSIAM") and it
  changes across the transcript and notes, and is remembered for every meeting after.

## What you can do with it

- **Live transcript while you talk**, with action items and decisions as they come up,
  and a small always-on-top recorder that is left out of your screen shares.
- **Import recordings** from your phone or any audio/video file and get the same
  transcript, speakers and notes.
- **Your own notes beside the meeting's**: jot entries during the call, mark follow-ups,
  questions and ideas, keep some private.
- **Ask Scriba** questions across all your meetings ("what did we promise Acme?",
  "open action items for me") and get answers with links to the moment it was said.
  It also brings up what may need you by itself: promises coming due, late, or never
  mentioned again.
- **Action items** across meetings, ticked off as you go, filtered by person, company,
  folder or the ones nobody owns yet.
- **People and companies**: everyone you've met with, grouped by organisation.
- **Folders** that act as profiles: a client folder gives its meetings the right template,
  fields and save location.
- **Edit the audio**: cut the small talk or long hold music, with one-click restore.
- **Save notes** as Markdown files with front matter to an Obsidian vault, a OneDrive,
  Google Drive, Dropbox or Nextcloud folder, or any WebDAV server. Scriba never overwrites
  a file you've edited.
- **Email the notes** to attendees through your own mail app (Scriba never sends mail
  itself).
- **Sync between your computers** through a shared folder, without any Scriba server.
- **Echo cancellation** for calls on open speakers, so the other side isn't transcribed
  twice.

## Privacy

Recordings, transcripts, voiceprints and notes are stored on your computer. API keys go
into the operating system's credential store, not a file. The only thing that leaves
your machine is the transcript text sent to the notes model you chose (and the audio, if
you choose a cloud transcription service instead of the built-in one).

## Status

Scriba is an early release made by one person, used daily on real calls. Windows is the
main platform; macOS and Linux builds are previews. Each release's notes list what
changed, known issues and what's coming next. Installed copies update themselves.

## Download and install

Every file on the [Releases](https://github.com/chrisdelrey/scriba-releases/releases/latest)
page is listed with its SHA-256 in `SHA256SUMS.txt`.

### Windows

Windows 11, or Windows 10 22H2, 64-bit. Download `Scriba_<version>_x64-setup.exe` from the
latest release and run it; it installs for your account without administrator rights.
The app isn't code-signed yet, so if SmartScreen says "Windows protected your PC", click
**More info**, then **Run anyway**. Installed builds update themselves.

### macOS (preview, Apple Silicon)

macOS 14.6 or later. Download the `.dmg` and drag Scriba to Applications. The build is
unsigned: on first launch open **System Settings › Privacy & Security** and click
**Open Anyway**.

### Linux (x86_64)

One line installs the dependencies and the package; Scriba then updates itself:

```sh
curl -fsSL https://github.com/chrisdelrey/scriba-releases/releases/latest/download/install-linux.sh | bash
```

Debian, Ubuntu and derivatives get the `.deb`; other distributions get the AppImage in
`~/.local/bin` with an app-menu entry. Options go after `bash -s --`, for example
`--appimage`, `--version 0.1.25` or `--yes` (no prompts). You can also download
`Scriba_<version>_amd64.deb` or the `.AppImage` from the release by hand; the script
checks every download against `SHA256SUMS.txt`.

Recording a call and noticing meetings need PulseAudio or PipeWire, which every current
desktop has. The one difference from Windows and macOS: the mini recorder can't be left out
of a share of your whole screen, so share a single window.

### First launch

Scriba opens on Settings. Enter a short profile, choose how to transcribe (on this
computer, or a service) and which AI writes the notes, and paste its key. With on-device
transcription it downloads its speech models (about 520 MB) once. Then click
**Start notes now**, or wait for your next meeting.

## Support

Email **scriba@delrey-studio.com**. For a bug, attach the diagnostics export from the
meeting's **More** menu (it holds the transcript and notes, and the recording only if you
tick it).
