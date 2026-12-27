# FingerInk 0.11.1: migration guidance

Current documentation for `main` at `bd9e8fb`. This update explains existing behavior; it does not change plugin code, release assets or version numbers.

This is the earlier handwriting fork. Version 0.11.1 directs future handwriting updates to [PageScribe](https://github.com/seshakiran/pagescribe.koplugin). Dictionary pronunciation development now lives in [Dictionary Audio](https://github.com/seshakiran/dictionary-audio.koplugin).

The retained handwriting features include the draggable launcher and toolbar, separate pen/marker colors, native finger selection alongside pen input, and notebook exports. The tray close control hides its options without removing the launcher.

To move to PageScribe, fully exit KOReader and back up the existing plugin and saved notes. Replace the existing **fingerink.koplugin** code with the PageScribe package, preserving settings and book sidecars. Do not install a second competing handwriting folder. Install Dictionary Audio separately if desired. This repository is not the destination for newer PageScribe releases.

See [README](README.md) for setup and the existing changelog, where available, for historical changes. Original author credits and licenses remain applicable.
