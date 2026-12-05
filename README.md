# Scriba releases

Downloads for **Scriba**, the bot-free meeting recorder: it records your microphone and the call's audio on your own machine, transcribes locally, names the speakers and writes notes with the AI model you choose. Nothing joins your calls and no recording leaves your computer.

The newest version is always on the [Releases](https://github.com/chrisdelrey/scriba-releases/releases/latest) page. Every file there is listed with its SHA-256 in `SHA256SUMS.txt`.

## Windows

Download `Scriba_<version>_x64-setup.exe` from the latest release and run it. Installed builds update themselves.

## macOS (preview, Apple Silicon)

Download the `.dmg`, drag Scriba to Applications. The build is unsigned: on first launch open **System Settings › Privacy & Security** and click **Open Anyway**. macOS 14.6 or later.

## Linux (x86_64)

One line installs the dependencies and the package, and re-running it updates (Linux builds have no in-app updater):

```sh
curl -fsSL https://github.com/chrisdelrey/scriba-releases/releases/latest/download/install-linux.sh | bash
```

Debian, Ubuntu and derivatives get the `.deb`; other distributions get the AppImage in `~/.local/bin` with an app-menu entry. Options go after `bash -s --`, for example `--appimage`, `--version 0.1.25` or `--yes` (no prompts). You can also download `Scriba_<version>_amd64.deb` or the `.AppImage` from the release by hand; the script checks every download against `SHA256SUMS.txt`.

On Linux Scriba does everything except record a call: the microphone works where ALSA/PulseAudio/PipeWire exposes it, but call-audio capture, meeting detection and the "Meeting over?" prompt are Windows/macOS only. Import recordings, or use the machine for notes, Ask Scriba and sync.

## First launch

Scriba downloads its speech models (about 520 MB) on first launch and asks for your AI provider's key, which it keeps in the system's credential store. Full instructions, troubleshooting and the list of what Scriba stores where are in the release notes of each version.

## Support

Email **scriba@delrey-studio.com**. For a bug, attach the diagnostics export from the meeting's **More** menu (it holds the transcript and notes, and the recording only if you tick it).
