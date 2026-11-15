# PPC Download
Since the PowerPC MacOS version needs to be built manually (outside of a pipeline) this page will link to the latest version so it's presented easily.

This version is compatible with 10.4 (Tiger) and 10.5 (Leopard) and should work with 10.6 (Snow Leopard) but as of the time of this writing, Snow Leopard has not been tested

## Rusty Backup app, v2026-11-15-13-19
The full Rusty Backup app (Backup, Restore, Inspect, Convert, Archives, Commander) as a double-clickable Mac app. Open the DMG and drag Rusty Backup to Applications.
- [G3 - ppc750](https://github.com/danifunker/rusty-backup/releases/download/v2026-11-15-13-19/Rusty-Backup-Cocoa-macos-ppc-g3-2026-11-15-13-19.dmg) - runs on any PowerPC Mac (G3, G4 or G5)
- [G4 - ppc7400](https://github.com/danifunker/rusty-backup/releases/download/v2026-11-15-13-19/Rusty-Backup-Cocoa-macos-ppc-g4-2026-11-15-13-19.dmg) - G4 or G5 only (uses AltiVec)

Built for Tiger (10.4) and Leopard (10.5): everything it needs is inside the app, with no MacPorts or other installs. Tested on a dual G5 running Leopard 10.5.8, and on Tiger 10.4.12 (both DMGs open and both apps run). On PowerPC it works on disk image files; physical drives are not listed. Like the 10.7 app, it has no CHD, optical disc or update-check support.

## rb-cli (command line), v2026-11-15-13-19
Unpack and run `./rb-cli` from the folder; no install step.
- [G3 - ppc750](https://github.com/danifunker/rusty-backup/releases/download/v2026-11-15-13-19/rb-cli-ppc-g3.tar.gz)
- [G4 - ppc7400](https://github.com/danifunker/rusty-backup/releases/download/v2026-11-15-13-19/rb-cli-ppc-g4.tar.gz)
- [G5 - ppc970](https://github.com/danifunker/rusty-backup/releases/download/v2026-08-03-02-59/rb-cli-ppc-g5.tar.gz) (v2026-08-03-02-59 build; a new one is on the way)
