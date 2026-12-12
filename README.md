![LockPost — open beta](lockpost-open-beta.png)

# LockPost — open beta

English · [Русский](README.ru.md)

> [!CAUTION]
> **Every beta release works for a limited time.** When its testing
> period ends, it shows a message at startup and asks you to get a newer
> version. The end date of each release is in its
> [release notes](../../releases).

**LockPost** is an ADR and dubbing system. This is an **open beta**.
You may share the beta as released (the unmodified installers, with the
agreement inside). Please report every problem you find — see
[Feedback](#feedback).

## What's in it

- **LockPost Studio** — the heart of the system: the dubbing script
  editor and the control panel for recording.
- **LockPost Display** — the actor's monitor. Meant for its own
  computer, driven by Studio.
- **LockPost Link** — an extension for REAPER; connects Studio to the
  DAW.

This repository holds no source code — only the installers. Download
them from **[Releases](../../releases/latest)**: `LockPost-Studio-…`,
`LockPost-Display-…`, `LockPost-Link-….ReaperPkg`. A translator needs
only Studio; the actor's machine needs only Display.

## Requirements

- **Windows** 10 or 11, 64-bit.
- **Linux** x86_64 with:
  - a **Wayland** session — X11 (X Window) does **not** work;
  - **PipeWire** 1.0 or newer for sound.

  Tested on Fedora 45 and Rocky Linux 9.
- **REAPER** 7.84 or newer, for LockPost Link. Before REAPER 7.87,
  delivered files with metadata may get a wrong timecode in BWF (the
  Deliveries list says so).
- **FFmpeg** 5.1–9 — installed separately, see below.

> [!IMPORTANT]
> **FFmpeg is not included** — we do not distribute it for licensing
> reasons. Without it Studio and Display start but open no video or
> audio, and they open only the formats your FFmpeg build supports.

## Install

### Windows

1. Run the installer. It is not signed yet, so Windows says *"Windows
   protected your PC"* — click **More info → Run anyway**.
2. **FFmpeg:** download a **shared** build (with DLL files) of FFmpeg
   5.1–9 for Windows x64, e.g. from https://www.gyan.dev/ffmpeg/builds/.
   Builds with only `ffmpeg.exe` do not work. Put the DLLs into
   `%LOCALAPPDATA%\LockPost\ffmpeg` — **About → FFmpeg → Open Folder**
   opens it.

### Linux

1. Make the installer executable and run it:
   ```
   chmod +x LockPost-Studio-*.run
   ./LockPost-Studio-*.run
   ```
   Everything goes into your home folder; no root needed.
2. **FFmpeg** comes from your distribution (`ffmpeg-libs`, `libavcodec…`).

### LockPost Link

Open the `.ReaperPkg` file in REAPER (drag it into the REAPER window),
then restart REAPER. The window is in **Extensions → LockPost Link**.

## First start

- **Studio:** create a project, add the video and the script (Import).
- **Display:** the window is black on purpose. **Right-click** the
  picture for the menu: *Open Video…*, *Service…*, *Full Screen*.
  To use it **without Studio**, turn off **Service… → LP Link → Accept
  LockPost Studio** — otherwise it waits for a Studio.
- **Network:** the programs find each other on the local network. Allow
  them in the firewall for **private** networks.

  | Program | Port |
  |---|---|
  | REAPER with Link | 7600 TCP and UDP |
  | Display | 7700 TCP and UDP |
  | Studio | 7800 |
  | Discovery | UDP 7699, group 239.7.6.0 |

### Spell checking (optional)

Studio does not ship dictionaries. Turn it on in **Preferences → Editing
→ Spelling** and set the languages in **Project Settings**.
- Linux: install your distribution's Hunspell dictionaries
  (`hunspell-en`, `hunspell-ru`…).
- Windows: put the two files of a Hunspell dictionary, e.g. `en_US.aff`
  and `en_US.dic`, into the folder **Open Folder** opens there.
  Dictionaries: https://github.com/wooorm/dictionaries

## Documentation

There is no manual yet, on purpose: during the beta the programs still
change, and a manual would soon be out of date. It will come with the
release. Until then, ask anything — how to do something, what a
setting means — by e-mail or in the REAPER forum thread (see
[Feedback](#feedback)).

## Check the files

The release has `SHA256SUMS`.
- Linux: `sha256sum -c --ignore-missing SHA256SUMS`
- Windows (PowerShell): `Get-FileHash <file>` and compare with the line
  in `SHA256SUMS`.

## Feedback

- E-mail: rooftopstudio.yt@gmail.com
- REAPER forum, if you have an account there:
  https://forum.cockos.com/showthread.php?t=312555

With a bug report, please send: what you did and what you expected, a
screenshot, and **About → Copy technical info** (version, system,
FFmpeg — your name is not included).

> [!WARNING]
> A beta may lose data, stop working or give unusable results. Keep
> backups of your projects. You may use it in paid work, but at your own
> risk — see the agreement in each package.

LockPost © 2026 Ilya Kuznetsov · Rooftop Studio. Third-party components
are listed in `ThirdPartyNotices.txt` in each package.
