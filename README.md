# IGS PolyGame Master for Analogue Pocket

Eight openFPGA profiles bring 22 IGS PolyGame Master games to the Analogue Pocket. The 23 game entries include both the Taiwan and World versions of Puzzli 2. A separate launcher starts the PGM system BIOS. EmDav tested every game entry on a physical Pocket and reported that all ran and performed well.

PGM is IGS's 1997 cartridge arcade system. It pairs a Motorola 68000 with a Z80 sound processor, ICS2115 audio and IGS023 graphics. Cartridge protection and memory layouts vary by game. This collection keeps each tested FPGA build in its own profile under **Arcade Multi → IGS PolyGame Master**. Choose the profile in the table, then the game.

## Screenshots

| Demon Front title | Hero selection | First-stage action |
|---|---|---|
| ![Demon Front title screen](screenshots/demon-front-title.webp) | ![Demon Front hero selection](screenshots/demon-front-heroes.webp) | ![Demon Front cavern stage](screenshots/demon-front-stage.webp) |

| Boss encounter | Boss attack pattern | City stage |
|---|---|---|
| ![Vertical shooter boss](screenshots/vertical-boss.webp) | ![Purple projectiles around the boss](screenshots/vertical-boss-pattern.webp) | ![Blue projectiles over the city](screenshots/vertical-stage.webp) |

## Games and ROM filenames

| Profile | Version | Game | Set | Packed file |
|---|---|---|---|---|
| Classic | v0.1.1 | Dragon World 3 EX | dwex | dwex.rom |
| Classic | v0.1.1 | Dragon World 3 | drgw3 | drgw3.rom |
| Classic | v0.1.1 | Oriental Legend | orlegend | orlegend.rom |
| Classic | v0.1.1 | PGM System BIOS | pgm | pgm.rom |
| Classic | v0.1.1 | The Killing Blade | killbld | killbld.rom |
| Type 2 | v0.0.7 | Dragon World 2001 | dw2001 | dw2001.rom |
| Type 2 | v0.0.7 | Dragon World Pretty Chance | dwpc | dwpc.rom |
| Type 2 | v0.0.7 | Knights of Valour 2 Plus | kov2p | kov2p.rom |
| Type 2 | v0.0.7 | Knights of Valour 2 | kov2 | kov2.rom |
| Type 2 | v0.0.7 | Martial Masters | martmast | martmast.rom |
| Bee Storm | v0.0.7 | DoDonPachi II - Bee Storm | ddp2 | ddp2.rom |
| Cave | v0.0.2 | DoDonPachi DaiOuJou | ddp3 | ddp3.rom |
| Cave | v0.0.2 | Espgaluda | espgal | espgal.rom |
| Cave | v0.0.2 | Ketsui | ket | ket.rom |
| Type 1 | v0.0.2 | Knights of Valour Super Heroes | kovsh | kovsh.rom |
| Type 1 | v0.0.2 | Photo Y2K | photoy2k | photoy2k.rom |
| Type 1 | v0.0.2 | Puzzle Star | puzlstar | puzlstar.rom |
| Type 1 | v0.0.2 | Puzzli 2 (Taiwan) | puzzli2 | puzzli2-tw.rom |
| Type 1 | v0.0.2 | Puzzli 2 (World) | puzzli2 | puzzli2.rom |
| Type 3 | v0.1.0 | Spectral vs Generation | svg | svg.rom |
| Type 3 | v0.1.0 | The Killing Blade Plus | killbldp | killbldp.rom |
| Type 3 | v0.1.0 | Happy 6-in-1 | happy6 | happy6.rom |
| Gladiator | v0.0.6 | The Gladiator | theglad | theglad.rom |
| Demon Front | v0.0.4 | Demon Front | dmnfrnt | dmnfrnt.rom |

## Install on Pocket

1. Download **EmDav-PGM-Pocket-2026-12-08.zip** from the release and extract it on your computer.
2. Copy the included **Assets**, **Cores** and **Platforms** directories to the root of the microSD card. Merge the directories. If upgrading, back up existing PGM files first.
3. Place your packed game files in **Assets/igspgm/common/** on the card. To build them, use the instructions below. The download contains the cores, launchers and packing tools. Supply your own game and BIOS data.
4. Safely eject the card, open **openFPGA → Arcade Multi → IGS PolyGame Master**, select the game's profile and launch it. If platform grouping is disabled, look for **IGS PolyGame Master** directly.

## Prepare game files

On Windows, install Node.js 24 or newer. Put your game ZIPs, any required parent sets and your PGM motherboard BIOS ZIP together in one folder. Open PowerShell in the extracted download directory and run the command below, substituting your archive directory.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\rom_builder\Pack-PgmSets.ps1 -MraDirectory .\rom_builder\manifests -ArchiveDirectory "C:\PGM\archives" -OutputDirectory .\packed
```

The builder assembles each matching set from its manifest. Check **packed/pack-results.json** for missing chips or invalid inputs. Compare each generated file with **rom_builder/ROM-SHA256.txt**. Copy the matching .rom files into the card's common directory. Renaming a MAME ZIP to .rom does not assemble its chips. Both Puzzli 2 entries use the same set name but expect different packed files.

## Controls and troubleshooting

Use the D-pad to move, Select to insert a coin, and Start to begin. The standard four-button layout maps Pocket A/B/X/Y to PGM A/B/C/D. In-game actions depend on the title. If the game you want is missing from the menu, check the profile column. If a launcher cannot find its ROM, check the exact filename, directory and SHA-256 above.

When reporting an issue, include the game, region, profile version, Pocket OS version and what happened after launch. For regional variants, include the packed ROM hash.

## Credits and source

Pocket port and release credits: **EmDav and wolf**. The PGM board implementation, graphics, sound, protection logic and game manifests derive from Martin Donlon and the contributors to the [IGS PGM MiSTer core](https://github.com/MiSTer-devel/Arcade-IGSPGM_MiSTer/tree/6f757e42779a93e940134018c25f08aafaf95b93). Analogue provides the Pocket framework. The upstream project credits MAME for hardware research and its initial ICS2115 implementation.

The source collection contains the profile projects for Quartus Prime Lite 23.1std (Cyclone V). The upstream PGM RTL carries GPL version 2 or later notices. See LICENSE and the original notices in the source projects for component-specific terms. Game names and trademarks belong to their respective owners.

## Support

This core is free and always will be. If you'd like to support my Pocket porting work, you can [buy me a coffee](https://buymeacoffee.com/emdavfpgav).

<a href="https://buymeacoffee.com/emdavfpgav"><img src="https://raw.githubusercontent.com/emdavfpga-code/openFPGA-Battletoads/1a2ee0d9f5565688d263b91995d32ef1c2679331/docs/images/buy-me-a-coffee-qr.png" alt="Buy Me a Coffee QR code" width="180"></a>
