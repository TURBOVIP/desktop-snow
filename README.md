# Desktop Snow

Bring a little winter to your Windows desktop. Snow falls between open windows, gathers on their upper edges, and drifts down the sides. Roll snowballs, scatter snow with your mouse, and watch miniature snowmen grow.

## Features

- Transparent, click-through snowfall overlay with 20 white snow particle textures.
- Snow accumulation and shedding on windows and along the taskbar.
- Interactive snowballs that grow from accumulated snow, roll, collide and break apart.
- Small snowmen that grow from snow, with independent accessories and localized damage.
- Size-dependent falling motion and automatic debris cleanup.
- Adjustable density, opacity, particle size, wind, fall speed, rotation and mouse interaction.
- Tray settings, saved preferences and optional fullscreen pause.
- No account or additional runtime required.

## Version 2.4.2

Compacted snow fragments now fall faster than ordinary snowflakes, with heavier, larger pieces falling faster than smaller pieces. This update retains the Direct3D 11 renderer with CPU fallback and the layered-window click-through fix. Rendering is capped at 20–60 FPS (30 FPS by default).

[Version 2.4.2 release notes](RELEASE_NOTES-v2.4.2.md) · [SHA-256 checksums](SHA256SUMS-v2.4.2.txt)

## Download

**[Windows downloads and releases](https://github.com/TURBOVIP/desktop-snow/releases)**

See the Releases page for available downloads. The v2.4.2 installer, portable build and source archive are prepared for publication.

## Getting started

Run the installer and follow the on-screen instructions. Open Settings from the snowflake icon in the notification area. Enable Mouse interaction and Roll snowballs with mouse to play with accumulated snow.

| Shortcut | Action |
| --- | --- |
| Ctrl + Alt + F10 | Switch to CPU rendering for the session |
| Ctrl + Alt + F11 | Pause or resume snowfall |
| Ctrl + Alt + F12 | Exit |
| Tray icon | Settings and quick controls |

## Requirements

Windows 10 or 11, x64. The current preview build supports Direct3D 11 rendering with CPU fallback on the primary display. GPU output is read back into the transparent layered window; performance gains have not yet been measured on Windows. Some custom or borderless windows may not be detected correctly. Unsigned installers may trigger Windows SmartScreen. Independent Windows runtime verification is pending.

## Feedback

Report issues through [GitHub Issues](https://github.com/TURBOVIP/desktop-snow/issues), including your Windows version, display resolution and steps to reproduce the issue.

## License

Desktop Snow is licensed under the [MIT License](LICENSE). Third-party components, if any, remain subject to their respective licenses.
