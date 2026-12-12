<div align="center">

# aosset

**Display, sound, network, theme and modules, as a module.**<br>
The settings of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-aosset?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-aosset/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosset)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-aosset/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

Agent OS Settings: display, sound, network, theme, session, backups, updates,
companion, your AI agent and modules in one window, instead of editing config
files.

![aosset preview](preview.png)

- **Open it** with Super+I or from the app launcher. Esc closes it; nothing
  of it runs while it is closed. `aosset network` opens a section directly.
- **Display:** each monitor's brightness, resolution, refresh rate, scale,
  adaptive sync (off, always, fullscreen, or only games and videos) and HDR
  (shown when the screen has it). Mode, scale, sync and HDR are saved as an
  `hl.monitor` block in the host's `hosts/<name>/hypr.lua` and Hyprland
  reloads, so a rebuild keeps them.
  - **Brightness:** a laptop panel's backlight through logind; an external
    monitor's over DDC/CI, the control channel on its cable (`i2c-dev`,
    opened to the user at the seat by `60-ddc.rules` for graphics-card buses
    only). The monitor is asked once per login; after that the last value is
    read from `$XDG_RUNTIME_DIR/aos-brightness`. A monitor that doesn't
    answer usually has DDC/CI turned off in its own menu. The brightness
    keys step every screen by 5 % (`aosdisplay bright +5`).
  - **Night light:** off, on, or with dark mode (follows the theme's
    day/night schedule), and its warmth from 6000 K to 2500 K. Hyprland
    applies it as a colour transform, in hardware where the GPU can, while
    `aosdisplay night` holds it. That process starts at login only when the
    night light is on, sleeps until the choice or the theme changes, and
    exits when it is turned off. Saved in `~/.config/agent-os/night`.
- **Sound:** the output and microphone. These are the mixer's own device
  picks ([aosmix](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosmix) A1 and Mic), so the two always agree.
- **Network:** Wi-Fi on or off, nearby networks, the wired link, through
  NetworkManager (`nmcli`). A new secured network asks for its password in
  a terminal.
- **Theme:** light or dark, the day/night schedule (`AUTO` in
  `~/.config/agent-os/daynight.conf`), the wallpaper (Depth or the keybinds,
  `~/.config/agent-os/wallpaper`, which keywall watches), and every theme in
  `themes/`, through `scripts/theme` and `scripts/daynight`.
- **Session:** reopen apps at login, on or off. Hyprland's own config does
  the work in Lua, with no extra process: it saves the open apps (command
  line, workspace, and position and size if floating) to
  `~/.config/agent-os/session` when a window opens or moves to another
  workspace and at shutdown, and launches them into place at the next start.
  Games and modules are left out. Tiled apps return to their workspace; the
  split inside it is Hyprland's usual one.
- **Backups** (module `backup`): when the last backup ran, or why it failed,
  "Back up now", and the destination. `scripts/backup` does the work; the
  destination and password are asked in a terminal (`scripts/backup init`),
  never in Settings, and kept in `~/.config/agent-os/backup.env`.
- **Companion:** the address to open on a phone, tablet or laptop, and the
  devices paired with the [companion app](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aospad), each with Forget. A
  forgotten device is cut off at once and has to pair with a new code.
- **Agent:** the AI agents installed (from [aosagent](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosagent)'s
  registry); tap one to make it yours. Super+A, the bar, the palette and
  Super+Print follow it (`~/.config/agent-os/agent`). Agents themselves are
  modules: `claude` (the default), `codex`, `gemini`.
- **Modules:** first what this machine was detected with
  ([hardware](https://github.com/abzu-studio/agent-os/blob/main/docs/hardware.md)), then the optional modules in `dotfiles/modules.txt`, switched on
  in the host's `host.conf`. They apply when the installer runs; Settings
  says when that is still to do and can start it in a terminal.

With no host picked yet, the first saved choice makes one named after the
machine (`hosts/<hostname>/`) and remembers it, as `AOS_HOST` would.

The companion app's **settings** tab shows the same sections from the same
library (`aosset::State`).

## First-run setup

Module `welcome` (on by default): at the first login after a fresh install,
`aosset welcome` opens as a guided walk through what a new machine needs, six
numbered steps over the same sections: Network (Wi-Fi), Agent (Claude, Codex,
Gemini or none, as modules), Modules, Theme (light or dark), Companion
(pairing) and Backups (where they go). Back, Next and Skip setup sit under
each step. Finish runs the installer in a terminal when a module changed, then
writes `~/.config/agent-os/welcome-done`; Skip writes it too. From then on
`dotfiles/hypr/welcome.lua` only checks for that file at login, so nothing
starts. The companion app shows the same steps as its Setup tab until then.
Turning the module off removes it; delete `welcome-done` to see it again.

## Cost

Single-threaded, CPU-rendered like the other modules. It blocks in poll(2)
on the Wayland socket, the sound server, `nmcli monitor` and the Agent OS
state folder, and reads a section again only when one of them reports a
change. `--preview SECTION FILE.ppm` renders a section without Wayland.
While a slider is dragged it sends at most a value per 60 ms, the pace a
monitor's DDC/CI takes. `aosdisplay` (night light holder, brightness keys)
is a second, small binary of the same crate with no window.

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-aosset/releases/latest/download
curl -fLO $u/aosset-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
tar xf aosset-x86_64.tar.gz && install -Dm755 -t ~/.local/bin aosset/aosset
```

## Source

This repository is a read-only mirror of
[`tools/crates/aosset`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosset), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
