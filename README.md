# SUSY Shader Option

![Prismatic film on a shape block from ArchitectureCraft: Renovated](docs/screenshots/prismatic-film.jpg)

*Shape: [ArchitectureCraft: Renovated](https://github.com/NeoRussia/ArchitectureCraft-Renovated). The prismatic film over it is the shader's.*

Installer for the **Suspicious Speculars** shader pack: a Forge 1.12.2 mod with a coremod hand-over, the
patch data it applies, and the Swing window it ships. The repository and artifact names keep their historic
`suspicious-launcher` / `suspicious-speculars`, also known as "SUSY Shader Option".

**Download** the jar from [Releases](https://github.com/NeoRussia/suspicious-launcher/releases/latest) and
drop it into `mods\`. It is not the packs and not the shader: both are published in
[NeoRussia/suspicious-speculars](https://github.com/NeoRussia/suspicious-speculars) and fetched from there,
and the Eclipse base from its own author. Nothing of theirs is redistributed here, and a shader change
reaches an installed game without a release of this jar.

## Screenshots

| | |
|---|---|
| ![Emissive blocks, reflections and coloured light on a night build](docs/screenshots/night-build.jpg)<br>*Emissive GregTech blocks, screen-space reflections and coloured light.* | ![Lamps, machine fronts and specular on their casings](docs/screenshots/lamps-and-machines.jpg)<br>*Lamps and machine fronts: labPBR specular on the casings, light bouncing off a glossy floor.* |

## What it puts in your instance

| | |
|---|---|
| **Eclipse-SUSY** shader pack | Eclipse patched at install time from the author's `e89e6c6` archive (132 line edits over 28 files, 28 stock files copied, 458 added), with the pack's `SUSY` profile: LPV on with coloured candles, a tuned light floor, bloom, no oversaturation |
| **Suspicious Speculars** | labPBR specular maps (`_s`) for GregTech and SUSY blocks and machines |
| **Suspicious Speculars – Eclipse Addon** | Extra maps for blocks the main pack leaves alone |
| **goog-companion** | `goog-companion-<version>.jar` in `mods/`, version read from its `mcmod.info`. It submits the floodfill markers the terrain pass cannot see: ProjectRed colours, held lamps, invisible lights. One copy only; a jar deleted by hand is put back, because the markers depend on it |
| **Demonica `0.9.1`** | Fetched only when the instance has none - it is what runs shader packs on 1.12.2 Cleanroom. SHA-256 verified; an existing Demonica is never replaced |

Nothing is overwritten that the installer did not put there.

## How it behaves

First launch on a Cleanroom instance:

1. the coremod runs before FML constructs any mod (~5–8 s into the launch), unpacks the launcher, ensures
   the patch data in `config\suspicious-speculars\patch\`, and hands over;
2. the window opens at 528×498 and names what is missing: Cleanroom, Demonica, or a mod that cannot work
   next to Demonica;
3. **Install** fetches the Eclipse archive when `shaderpacks\` has none, writes `Eclipse-SUSY.zip`, installs
   both packs (SHA-256 checked), fetches the pinned Demonica if needed, writes the SUSY option set and points
   Demonica at the result;
4. **Continue** relaunches through the launcher's own CLI; on launchers with no external launch path
   (CurseForge and friends) it asks for a press of Play instead;
5. every later launch is dormant: while the recorded state matches the disk, no window opens and nothing is
   downloaded.

Afterwards:

- **A pack release is offered, not applied behind your back.** The coremod compares the published `packs.txt`
  version with the installed one; a newer release is named in the window (`update 2026-12-12.6 available`)
  with an **Update** button, and Continue relaunches into it.
- **A shader change arrives the same way.** `patch\patch.txt` is compared at every start; a newer one is
  fetched and applied through the window. A shader written by an older installer is patched again on the next
  launch, so release fixes arrive without deleting anything. A window opened by hand closes without starting
  anything; one the mod opened gives the launch back even when the run changed nothing.
- **A release can be skipped.** The band offers `skip this version` under an update; clicking it records the
  release id (`<pack version>+<patch hash>`) in `skippedReleases` in the state file and hands the launch
  back. The window stays away until a release with a different id is published, and an explicit install
  (`/suspiciousspeculars install`, `--force`) clears the id.
- **A file that has gone missing counts as work**, so a half-deleted setup is repaired on the next launch
  instead of being treated as done.
- An error anywhere ends in the band with the reason, `status=error` in the state file, and an ERROR line in
  the client log.

## In game

| Command | Does |
|---|---|
| `/suspiciousspeculars status` | What is installed, what is missing, whether a restart is pending |
| `/suspiciousspeculars install` | Patch now; applies on the next start |
| `/suspiciousspeculars update` | Open the installer window for a waiting pack update |
| `/suspiciousspeculars download` | Fetch the Eclipse archive (~45 MB) and patch |
| `/suspiciousspeculars toggle` | Turn the check at start-up on or off (this also gates the patch fetch) |
| `/suspiciousspeculars help` | The same list, with tab completion on every subcommand |

## What the shader brings to SuperSymmetry

- **labPBR specular on GregTech and SUSY blocks** — metals, coils, casings, glass, fluids — generated per
  texture rather than guessed per block name.
- **Connector-textured blocks get maps at the sheet size.** CTM indexes a specular map by the tile's uv
  sub-rect, so a downsampled map puts gloss and glow out of register; sheet-size maps keep coil walls and
  connected glass from glowing in squares at their tile corners.
- **Pipes, cables and bare wires** get their material from block ids, because GregTech's renderers never reach
  the sprite pass their `_s` maps would be read from.
- **Treated wood** reads as sealed wood rather than a white highlight.

## Requirements

| | |
|---|---|
| Cleanroom | 0.7.4 or newer — Demonica's own build pin, whose GL-state tracking follows the path Cleanroom 0.7.4 introduced. Tested here on 0.7.14-alpha only |
| Demonica | `0.9.1` is fetched when missing; an existing one is used as it is |
| Launcher | any; MultiMC-family launchers (Prism, PolyMC, MultiMC) get the automatic relaunch |
| Excluded | OptiFine and Nothirium cannot work alongside Demonica. Detected and named only, never disabled or deleted |
| Java | the launcher is Java 8 bytecode and runs on the instance's own JVM |

The installer gates nothing: it asks only whether Cleanroom is there (the relauncher jar, the loader, or
`patches\net.minecraftforge.json`). The 0.7.4 floor is Demonica's.

## Updating the installer

Replace the jar in `mods\` with the new one: the next launch opens the window once, applies whatever changed,
and relaunches. The installer does not update itself. Pack updates are separate and offered in game as above.
Notes for each release live in [`docs/releases`](docs/releases).

## Troubleshooting

- **No window where you expected one** — nothing to do, or the start-up check is off (`/suspiciousspeculars
  status` says which). The transcript is `logs\suspicious-speculars.log`, one block per run; the window's own
  output is `logs\suspicious-speculars-launcher.log`.
- **A red line naming OptiFine or Nothirium** — remove that jar; Demonica cannot work beside either.
- **A second shader pack in `shaderpacks\`** — reported as a conflict rather than picked for you.
- **Offline** — a fresh install uses the manifest and patch data bundled in the jar; an existing install keeps
  what it has. Only host-only pack or shader releases wait for a connection.
- **Check at start-up off** — nothing is checked, fetched, repaired or rebuilt at launch, and `install` patches
  from the data already on disk. `/suspiciousspeculars toggle` turns it back on; the next launch catches up.
- **No progress bar for the Eclipse download** — the band reports what was fetched once it finishes, and the
  transcript has the rest.
- **A file added to `config\suspicious-speculars\patch\` disappears** — a fetched patch replaces that
  directory as a whole. Overrides belong outside the data: `patch.url` beside it (patch manifest) or
  `manifest.url` inside it (pack manifest, preserved across a swap), or the `suspiciousspeculars.patchUrl` /
  `suspiciousspeculars.manifestUrl` system properties.

To reset an instance to a first install, delete the paths under
[What it writes into an instance](#what-it-writes-into-an-instance) and leave the mod jar in `mods\`.

## Build

The launcher jar is embedded in the mod jar, so `dist\` must be populated first:

```powershell
# 0. the patch data, from the shader workspace - also publishes patch\ and packs.txt
py patcher\bundle.py

# 1. the window (Java 8; set JAVA8_HOME, or Zulu 8 is found at C:\Program Files\Zulu\zulu-8)
powershell -NoProfile -ExecutionPolicy Bypass -File launcher\build.ps1 -NoDiff

# 2. the mod (ForgeGradle 2.3 needs Gradle 4.10.3 and JAVA_HOME=Zulu 8, not 25)
$env:JAVA_HOME = "C:\Program Files\Zulu\zulu-8"
gradle build --offline
# -> mod\build\libs\suspicious-speculars-<version>.jar
```

The mod and the window both compile `core\`: rebuild the window whenever the patcher changes, or an old copy
applies patches with rules it does not understand. `mod\build.number` advances on every jar build; a release
build carries the plain version instead (`0.1.7`).

`launcher\build.ps1` without `-NoDiff` also runs the window's pixel gate, which lives beside this tree
(`Work\launcher\harness`, not in this repository); with no harness it builds and reports that.

`patcher\data\` is generated by `build_edits.py` and packed by `bundle.py`, and is not committed. The bundle is
published to `suspicious-speculars` under `patch\` (what a running install reads); the copy in the jar is only
the offline fallback. Regenerating it needs the shader workspace, not this repository.

The patch carries **none of Eclipse's code**: a stock file we modify is stored as line edits, and one we need
under another name as `COPY` plus edits, with the bytes taken from the player's own archive.

## Layout

| Path | What it is |
|---|---|
| `core\suspiciousspeculars\patch\` | the patcher: no Forge, no Minecraft, shared by both front ends |
| `mod\src\main\java\suspiciousspeculars\` | the Forge mod and the `FMLCorePlugin` hand-over |
| `launcher\src\` | the Swing window: drawing, font, state machine |
| `launcher\ui\` | the window's art, font sheet and sound cue, packaged into the jar |
| `patcher\` | `build_edits.py`, `apply.py`, `bundle.py`: regenerate the patch data, pack it, publish `patch\` and `packs.txt` |
| `dist\`, `mod\build\` | build output (not committed) |

## What it writes into an instance

| Path | |
|---|---|
| `config\suspicious-speculars.properties` | state: status, hashes, versions, the last message |
| `config\suspicious-speculars\` | unpacked launcher jar, patch data, `.bundle-version` and `.bundle-source` |
| `config\shaders.properties` | the shader selection |
| `shaderpacks\Eclipse-*.zip`, `Eclipse-SUSY.zip.txt` | fetched base, patched shader, saved options |
| `resourcepacks\Suspicious Speculars*.zip` | the two packs |
| `mods\Demonica-0.9.1.jar` | the pinned release, fetched only when the instance has no Demonica |
| `mods\goog-companion-<version>.jar` | the companion from the patch data, one copy, replaced by hash |
| `options.txt` | both packs enabled in `resourcePacks` |
| `logs\suspicious-speculars.log`, `suspicious-speculars-launcher.log` | transcript and window log |

## Licence

GPL-3.0-or-later — see [`LICENSE`](LICENSE). Use, modify and redistribute freely, but a distributed fork must
stay under the same licence and carry its source.

## AI disclosure

Built with AI assistance: the implementation — patcher, mod, coremod, window, tests and docs — was written
largely by an AI coding agent (OpenCode, running a DeepSeek model) from the maintainer's design and decisions.
The visual design, art, shader work, releases and in-game testing are human, and no AI-generated textures,
models or audio are included. Contributions follow the pack's `AI_POLICY.md`; the maintainer owns the code
and can explain it.
