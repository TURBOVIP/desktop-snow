# Desktop Snow 2.4.2

## What's new

- Compacted snowman fragments now fall substantially faster than atmospheric snowflakes, with size-dependent air resistance: larger pieces fall faster than smaller ones.
- Ordinary snowfall and the existing rolling snowball physics are unchanged.
- Snow debris still disappears two seconds after its first landing.
- Retains the click-through fix introduced in 2.4.1: both renderers use a non-activating transparent layered window.
- Direct3D 11 rendering with automatic CPU fallback. GPU output is read back into the layered window to preserve click-through behavior.
- Press Ctrl+Alt+F10 to switch to CPU rendering for the session, or launch with `--cpu`.

## Downloads

- `DesktopSnow_v2.4.2_Setup.exe` — Windows x64 installer.
- `DesktopSnow_v2.4.2_Portable_x64.zip` — portable build.
- `DesktopSnow_v2.4.2_Source.zip` — source code, assets and build instructions.
- [SHA-256 checksums](SHA256SUMS-v2.4.2.txt).

## Validation

The source package documents simulation tests and a Windows x64 cross-build. Actual Windows installation, click-through, shader compilation, GPU presentation and runtime resource usage have not been independently verified. The long-running snowfall stress test was excluded. This is a preview build; unsigned executables may trigger SmartScreen.

[Releases](https://github.com/TURBOVIP/desktop-snow/releases)
