# Game Boy and Game Boy Advance

Two cores for TRX64U MultiCore on the C64 Ultimate and the Ultimate 64 Elite II (XC7A50T or XC7A100T):

| Core | Folder | ID register | Plays |
|---|---|---|---|
| Game Boy | `cores/gameboy/` | `GBOY` | Game Boy and Game Boy Color cartridge files (`.gb`, `.gbc`); the machine picks its mode from the cartridge header |
| Game Boy Advance | `cores/gba/` | `GBAD` | Game Boy Advance cartridge files (`.gba`); needs the user's own BIOS file |

**State:** both cores play cartridge files on the board and are experimental. What they do and what is open:
[docs/specs/gameboy.md](docs/specs/gameboy.md), [docs/specs/gba.md](docs/specs/gba.md), [TODO.md](TODO.md).

This repository is also the first outside walk of
[Jondalar/TRX64U-MC-CoreExample](https://github.com/Jondalar/TRX64U-MC-CoreExample): what its guides and tools miss is written down in
[docs/coreexample-audit.md](docs/coreexample-audit.md).

No ROM, BIOS or cartridge image is in this repository or in a `.cor` it publishes.

## New in 0.6.0

- **Apps on F6**: the core's menu has the page `Apps` as soon as an application with a page of its own is installed, for example the terminal (`terminal.u2a`). You add one in the File Browser of the host with **A** (MultiCore 0.4.1).
- **A USB stick comes back** after a failed transfer. Before, one failed read or write gave the stick up until a restart ([#575](https://github.com/Jondalar/TRX64U-MultiCore/issues/575)).
- **`SD` is on the screen only while an SD card is in.**
- Built with SDK 0.13.0. The bitstreams are those of 0.5.0.

## New in 0.5.0

For both cores, unless a line names one.

- **LEDs of the case**: they show what you choose in the host's F8 (MultiCore 0.4.1).
- **Sound on the optical output**: the core's sound also goes out of the optical S/PDIF output in the 3.5 mm jack.
- **Capture devices**: a steadier picture, because the vertical sync now starts together with a horizontal one.
- **Picture changes**: the host's settings `Sync pause` and `Confirm time` (F8, MultiCore 0.4.1) now also count in the core.
- **ROM versions (Game Boy Advance)**: the menu names a known dump of the BIOS, and the host's ROM import (F8 System > `Cores and ROMs`, key **I**) finds such a dump under any file name. No file is refused for its checksum.
- Built with SDK 0.11.0.
- **Game Boy Advance: the BIOS is named in the core's description.** F8 `Cores and ROMs` of the host shows whether `gba_bios.bin` is there. A start without the file now waits and names it, as the other cores with a needed ROM do, and goes on when the file is there.

## New in 0.4.0

- **For both FPGAs**: a release holds one file for a board with the XC7A50T (`gameboy.cor` or `gba.cor`) and one for a board with the XC7A100T (`gameboy_100T.cor` or `gba_100T.cor`), with the same version. F8 System of host 0.4.0 shows the board's FPGA. On the card the names are always `gameboy.cor` and `gba.cor`.
- **`Reset` and `Restart Core`** are the first two rows of F1. `Reset` resets the machine. `Restart Core` starts the core completely new, as from the host's menu: the core, the ROMs and the settings. The files in the media slots stay in. This needs MultiCore 0.4.0; an older host loads the ROMs again and resets the machine. The row `Restart core` in F8 is gone.
- **A web page for the running core**: open the board's address in a browser and enter the PIN of the host's page. The page shows the core's menu, media and settings. The PIN and the access key for scripts are the host's, one for all cores built with this change; host 0.4.0 sets them (F8, tab Network).
- **One MultiCore folder**: the core finds the library of the network drives in the MultiCore folder of host 0.4.0, no longer only in the flash.

## Get it

The pipeline publishes `<core>.cor` as the pre-release `<core>-<sha8>` of every push to `main`
([releases](https://github.com/trx64-mc/gameboy/releases)). Copy it to `cores/` on the USB stick or the SD card and start it
from the MultiCore host menu. `manifest.json` and `SHA256SUMS` beside it give its SHA-256.

## Issues

Report problems with these cores in the [issues of TRX64U MultiCore](https://github.com/Jondalar/TRX64U-MultiCore/issues), not in this repository.

## Build

[BUILD.md](BUILD.md).

## Contribute

[CONTRIBUTING.md](CONTRIBUTING.md).

## Based on

A copy (not a GitHub fork) of [trx64-mc/core-example](https://github.com/trx64-mc/core-example); its guides are in
[docs/upstream/](docs/upstream/). This repository owns every file its bitstreams are built from: `cores/<core>/stage.toml` lists them,
`trx64.sources.toml` names the block of [trx64-mc/sdk-foundation](https://github.com/trx64-mc/sdk-foundation) each came from. Nothing is merged from
core-example any more; newer blocks and SDKs come with `trx64mc-cli` or by hand ([docs/upstream/updates.md](docs/upstream/updates.md)).

## Licence

GPL-3.0 ([LICENSE](LICENSE)). Files copied from elsewhere keep their own notices ([LICENSING.md](LICENSING.md),
[PROVENANCE.md](PROVENANCE.md)).
