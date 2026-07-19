# StitchBit

**Turn artwork into machine-ready embroidery files.**

StitchBit converts images into stitch-accurate embroidery designs — fills, satins,
underlay, lettering and decoration — and exports them in the formats commercial
machines actually read.

> **Beta.** StitchBit is in beta. Expect rough edges, and always test-sew before a
> production run.

---

## Download

Get the latest build from the [**Releases**](../../releases/latest) page.

| Platform | File | Notes |
|---|---|---|
| macOS (Apple silicon) | `StitchBit_<version>_aarch64.dmg` | Signed and notarized |
| Windows | `StitchBit_<version>_x64-setup.exe` | See the SmartScreen note below |

### macOS

Open the `.dmg` and drag StitchBit to Applications.

### Windows

Windows builds are **not yet code-signed**, so you will see security warnings.
The app itself is unaffected — it installs and runs normally once past them.

**SmartScreen.** You'll get a blue *"Windows protected your PC"* panel. Choose
**More info → Run anyway**. The button is deliberately behind "More info".

**Antivirus.** Some antivirus products flag the installer. This is a false
positive: our embroidery engine is packaged with PyInstaller, and PyInstaller
executables are widely flagged regardless of what they contain. If your antivirus
quarantines the download, restore it from quarantine or add an exclusion — and
please tell us which product flagged it, so we can submit it for reclassification.

**Managed machines.** Corporate devices with AppLocker or similar policies may
block unsigned installers outright, with no override. If you're on a work laptop
and see no "Run anyway" option, that's why.

Only download from this Releases page. We'll remove this section once Windows
signing is in place.

---

## Exports

DST · PES · PEC · JEF · EXP · VP3, plus colour sidecars, production worksheets and
SVG cut files.

## Requirements

- **macOS** 10.13 or later, Apple silicon
- **Windows** 10 or later, 64-bit
- An internet connection and a StitchBit account (AI conversion runs as a hosted
  service)

---

## Support

Questions, bugs and feature requests: **support@bitlitic.com**

When reporting a bug, please include your StitchBit version, your OS, and the
artwork you were converting if you're able to share it.

---

## Licence

StitchBit is proprietary software. © 2026 Bitlitic LLC. All rights reserved.

- [LICENSE](LICENSE) — distribution terms for these releases
- [EULA.md](EULA.md) — end user licence agreement
- [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) — bundled open-source components

This repository distributes **compiled releases only**. StitchBit's source code is
not published and no licence to it is granted.
