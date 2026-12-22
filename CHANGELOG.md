# Release history

## 0.8.12 — 2026-12-22

Blueprint, a fourth style, draws Patch in thin lines in your theme's colours. The Router is new and the same in every style: sources, channels, mix and outputs from left to right, with live levels, connections by dragging, from a menu or in the matrix, and undo. AI agents such as Claude Code and Codex can see your mixer and change levels, sends and recording (`omarchy-patch mcp`), and Patch asks on your screen before one opens a microphone. Ducking turns the music down while you talk (`omarchy-patch duck on`). STREAM can wear its own theme and background. Meters, beat lights and visuals no longer come about 30 ms late, beat grids sit on the kick on techno tracks where they were half a beat off, the volume keys take one step a press with several screens, and an app that opens muted or turned down stays that way on its Mixer strip. Update with the same one line: `curl -fsSL https://get.patchaudio.app | bash`. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.8.12) for downloads and notes.

## 0.8.11 — 2026-12-13

Patch Streamer: go live from the Omarchy bar without OBS, with a display or the virtual STREAM display and any sound, to RTMP and RTMPS services (X, YouTube, Twitch), an SRT listener, an Icecast server or a file. The widget has a Stream tab (live preview, sound level, Go Live) and a Broadcast tab (server URL and stream key, as in OBS); the STREAM arranger places windows on STREAM live, and Clean screen streams it without the bar. Patch installs the widget's engine on Omarchy; add the widget with `omarchy plugin add https://github.com/novuon/omarchy-patch-streamer.git --enable`. Stream keys and passwords are never shown and never put on a command line. Broadcast captures any display at up to 1080p60, Mic 1 follows the system microphone and keeps the mic lanes you add, and an app moved onto a Patch lane no longer drops out for a moment. Update with the same one line: `curl -fsSL https://get.patchaudio.app | bash`. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.8.11) for downloads and notes.

## 0.8.10 — 2026-11-29

MIDI in the Router: a MIDI tab lists your MIDI devices by name and connects them like audio, and virtual devices you make in the Router come back after a restart. The audio engine needs less CPU for the same sound (a plain channel about 44 % less per cycle). Turning the channel filter, the Master EQ or a channel EQ no longer clicks at small buffer sizes, changing the Delay time while it repeats no longer clicks, and the filter sounds the same at 96 kHz as at 48 kHz. Replaced on 2 December with fixes for Omarchy 4.6: Patch's windows show the Patch logo on the new floating-window titlebars (they had an empty bar), Close all in the bar's Patch menu closes the menu as every other action does, and the bar's Patch menu takes in Omarchy's own audio menu changes after each Omarchy update; running the one line again gets them. Update with the same one line: `curl -fsSL https://get.patchaudio.app | bash`. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.8.10) for downloads and notes.

## 0.8.9 — 2026-11-25

Patch now installs on other Linux distributions too: Ubuntu 24.04 and newer, Linux Mint 22, Debian 13, Fedora 40 and newer, openSUSE Tumbleweed and plain Arch, on PCs and 64-bit ARM, with the system's own package manager. On desktops that don't tile windows, such as GNOME and KDE, a layout opens as one window with its Units side by side; Patch adds a tray menu, shows the Player in the desktop's media controls and follows its light or dark style. Omarchy on ARM (such as Apple Silicon MacBooks) gets its own ready-made Patch. Every setup now includes the Patch themes, each with four wallpapers. An install run by an AI agent or a script, with no setup screen to show, lists the choices and stops instead of picking one for you. Replaced the same day: on Omarchy 4 the first 0.8.9 files installed the version for other distributions, without the Patch themes in Omarchy's theme and wallpaper menus; running the one line again fixes that. Install or update with the same one line: `curl -fsSL https://get.patchaudio.app | bash`. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.8.9) for downloads and notes.

## 0.8.8 — 2026-11-25

Installing Patch no longer makes other audio apps crash. The installer added rtkit, and until you logged in again the system stopped apps whose sound thread worked hard for a moment (the terminal player cliamp closed a second after it started). Patch no longer installs it and gets real-time audio from the realtime group instead, the same as before after one login. The installer now ends with that last step: log out and back in once (or restart). Wallpapers & intros now show in Omarchy's wallpaper picker once they have downloaded (they were installed but missing); running the installer again fixes a computer that has them. Update with the same one line: `curl -fsSL https://get.patchaudio.app | bash`. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.8.8) for downloads and notes.

## 0.8.7 — 2026-11-23

Clearer messages when you enter a licence key. Everything from 0.8.6 is included. Update with the same one line: `curl -fsSL https://get.patchaudio.app | bash`. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.8.7) for downloads and notes.

## 0.8.6 — 2026-11-23

The Network Unit (key Z) sends the Program or an AUX to other machines on your network and plays their streams in Patch. Mic takes a call's far end with mix-minus and a browser's voice as a voice source; the Tidal Unit gets a real code editor that lights up as it plays; Broadcast sends the Performer's picture with RTMP. Plus fixes to the Mixer's send knobs, Mic sliders, deck loops, Broadcast and the audio clock. Update with the same one line: `curl -fsSL https://get.patchaudio.app | bash`. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.8.6) for downloads and notes.

## 0.8.5 — 2026-11-20

The first release of Patch. Choose how you use it (Standard, DJ, Podcast, Live coding or Everything) and add or remove modules later in Ctrl+K › Setup › Modules; big downloads such as the wallpapers run in the background. Install with `curl -fsSL https://get.patchaudio.app | bash`. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.8.5) for downloads and notes.

## 0.7.8-test.4 — 2026-11-06

Current x86_64 test kit. Updating now keeps your setup: Enter through the installer changes nothing. The bar's output and input rows work on the current Omarchy panel; windows redraw correctly after a resize; the Mixer, Analyzer, Meter and EQ fit better at small sizes; online tracks that are one finished file play on the decks. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.7.8-test.4) for downloads and notes.

## 0.7.8-test.3 — 2026-11-04

x86_64 test kit. Mixer channels appear faster and keep their place through a pause; the bar's health dot shows only problems you could hear; more backgrounds and layout improvements. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.7.8-test.3) for downloads and the [testing guide](docs/testing.md) for feedback instructions.

## 0.7.8-test.2 — 2026-10-30

x86_64 test kit for the committed Patch 0.7.8 build. See the [release page](https://github.com/novuon/patch-releases/releases/tag/v0.7.8-test.2) for downloads and the [testing guide](docs/testing.md) for feedback instructions.
