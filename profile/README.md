> [!IMPORTANT]
> **Looking for the main OpenROM desktop app? 👉 [M5Devs/OpenROM](https://github.com/M5Devs/OpenROM)**

# OpenROMs

**OpenROMs** is the official ecosystem organization for
[OpenROM](https://github.com/M5Devs/OpenROM) — the Universal Retro Gaming and
ROM Management Toolkit.

The desktop application lives in **M5Devs/OpenROM**. This organization hosts the
modular pieces around it: distribution and supply-chain metadata, the extension
store, mobile work, packaging, and standalone retro tools. The layout follows
Libretro's modular approach — one core application, with independently versioned
components that can ship, break, and evolve on their own schedule.

## Repositories

| Category | Repository | What it is |
| --- | --- | --- |
| **Infrastructure & Packaging** | [`bins`](https://github.com/OpenROMs/bins) | Pre-compiled binary supply-chain metadata, checksums, and verification scripts. Binaries are hosted on SourceForge. |
| | [`Store`](https://github.com/OpenROMs/Store) | Official plugin (`.orplug`) and theme (`.orskin`) catalog and store backend. |
| | [`docs`](https://github.com/OpenROMs/docs) | Documentation site (Astro Starlight) published at [openroms.github.io/Docs](https://openroms.github.io/Docs/). Replaces the GitHub Wiki. |
| | [`homebrew-tap`](https://github.com/OpenROMs/homebrew-tap) | Official Homebrew cask. Install with `brew tap OpenROMs/tap`. |
| **Mobile** | [`Android`](https://github.com/OpenROMs/Android) | Android companion / mobile port of OpenROM. |
| **Standalone Retro Tools** | [`saturn-patcher`](https://github.com/OpenROMs/saturn-patcher) | Cross-platform Sega Saturn `.ssp` patcher — GUI + CLI (C++17 port). |
| | [`z3ds-compress`](https://github.com/OpenROMs/z3ds-compress) | CLI to compress/decompress 3DS ROMs (`.cci`/`.cia`/`.cxi`/`.3dsx`) to Z3DS for the Azahar emulator. |
| | [`nkit2iso`](https://github.com/OpenROMs/nkit2iso) | NKit ISO converter for GameCube and Wii. |
| | [`ecm`](https://github.com/OpenROMs/ecm) | Lossless CD image compression that strips redundant ECC/EDC sectors. |
| | [`chdman`](https://github.com/OpenROMs/chdman) | Standalone CHD manager extracted from MAME. |

## Install the Homebrew cask

```bash
brew tap OpenROMs/tap
brew install --cask openrom
```

## Get OpenROM

The desktop app, releases, issue tracker, and documentation live in
**[M5Devs/OpenROM](https://github.com/M5Devs/OpenROM)**:

- [Download the latest release](https://openrom-store.pages.dev/download)
- [Report an issue](https://github.com/M5Devs/OpenROM/issues)
- [Read the documentation](https://openroms.github.io/Docs/)
- [Browse the marketplace](https://openrom-store.pages.dev/)
- [Project website](https://openrom.sourceforge.io/)
