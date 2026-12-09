# Snap Course Editor for New Pokémon Snap

A course editor and course remake tool for New Pokémon Snap mod packs. Open a course, move or add Pokémon, reshape the
ground and draw a new camera rail. You can also replace a whole course's ground with your own glTF or OBJ model. The
editor writes the new collision and navmesh for it, then saves everything as a mod pack.

It is a desktop app (Rust, egui) with a command line for scripted builds. It ships no game data. You point it at your
own unpacked copy of the game.

![A remade course in game: the sample island over Florio leg 1, with Dodrio, Pichu and Bidoof placed by the project](docs/img/ingame-island-pokemon.png)

![The editor with Florio leg 1 open, a Dodrio spawn selected and the rail in yellow](docs/img/editor-florio.png)

## What it does

- **View and edit courses.** Pick a course and leg, select Pokémon spawns and rail points, and drag them. Undo and redo
  work.
- **Place Pokémon.** Copy any species already in the course onto the ground. Scatter scenery with a brush.
- **Terrain.** Raise, lower, smooth or flatten the ground, or paint its top texture layer. The ground collision and
  navmesh follow.
- **Delete original scenery.** Mark a spot (the Delete original scenery panel, `--delete x,z[,radius]`, or a
  `"delete"` list in a project file). At export, the course's own trees, rocks and props there are hidden with their
  rock collision and baked shadows, and the navmesh under a removed rock is rebuilt so Pokémon can walk there.
- **Draw a camera rail from scratch.** With the Draw rail tool, click the ground from start to end. The drawn line is
  smoothed, then spread over the leg's rail parts, so each event stays on the same share of the ride.
- **Remake a course.** A project file names a course slot, a scene (one glTF with many nodes) and the game materials
  to use. One build does the following:
  - hides the course's own ground and scenery;
  - imports your ground and props as models;
  - writes collision for them;
  - builds a new navmesh from your ground;
  - lays your rail;
  - places the Pokémon you named.
- **Mod pack output.** Packs hold loose files plus rewritten course archives under `romfs/`, with a `mods.json` entry.

## What you need

- Rust 1.95 or newer (`rustup`, stable).
- Your own copy of the game (the RomFS with data version 262144), unpacked. The editor expects two folders side by
  side:
  - `drp-v262144/`: the course archives unpacked, one folder per archive (for example
    `drp-v262144/nx/Pack/LevelComposite/master/LC_001_A.drp/<entry>.<ext>`). The game compresses entries with Oodle;
    use any DRP unpacker that writes this layout. This repo does not include one.
  - `romfs-v262144/`: the game's RomFS dump as it is (the editor rewrites course archives from it).
- A way to load mod packs. The packs use a loose-file layout (`<pack>/<archive path>/<entry>`) and whole-archive
  replacements (`<pack>/romfs/<archive path>`). The default output folder is `%APPDATA%\SnapRecomp\mods` (or
  `SNAP_MODS_DIR`).

## Build

```
cargo build --release
```

The binary is `target/release/snap-course-editor` (`.exe` on Windows).

## Run

```
snap-course-editor --data D:\snap\drp-v262144
```

Without `--data` it looks for an `extracted/drp-v262144` folder next to the current folder or the exe, walking up.
`--help` lists every flag. Useful ones:

| Flag | What it does |
| --- | --- |
| `--course LC_001_A --variant 1` | open this course and leg |
| `--project FILE --export DIR [--pack NAME]` | build a remake project into a mod pack, no window |
| `--sample-island DIR` | write a sample scene (a procedural island) and project to try the remake flow |
| `--list-species` | list the species each leg already has (spawns can only copy these) |
| `--rebuild-navmesh --export DIR --pack NAME` | rebuild a leg's navmesh from its collision, as a test |
| `--selftest` | run the built-in checks against your data |

## Remake a course, step by step

Remakes reuse an existing course slot. Florio (`LC_001_A`) leg 1 is the one the sample targets.

1. **Try the sample first.**
   `snap-course-editor --sample-island C:\work\island` writes `island.gltf`, `island.bin` and `project.json`. Build
   it with `snap-course-editor --project C:\work\island\project.json --export %APPDATA%\SnapRecomp\mods`. Then enable
   the pack and ride Florio.
2. **Model your course** in Blender or any tool that exports glTF 2.0 (`.gltf` + `.bin`, or `.glb`), one unit to one
   meter, Y up. Name the nodes by role:
   - `Ground` or `Terrain`: the walkable ground. It gets collision and the new navmesh.
   - `Props` or `Scenery` (or anything unnamed): trees, rocks and other scenery. Gets collision; Pokémon will not walk
     under it.
   - `Rail`: a line (an edge-only mesh) from the start of the ride to its end. Optional; you can draw the rail in the
     editor instead.
   - `spawn_CH_007` (or `spawn_CH_007.001`): an empty where a Pokémon of that species stands. Its Y rotation is its
     facing.
   - Names starting with `ignore` or `_` are skipped. A child takes its parent's role.
3. **Name your materials** in the scene, then map each one to a game material in the project file. Run
   `--list-species` and open the course in the editor to see the material names in use. The sample project shows the
   format:

   ```json
   {
     "format": "snap-course-editor-project", "version": 1,
     "course": "LC_001_A", "leg": 1, "pack": "my-island",
     "scene": "island.gltf", "replace_course": true,
     "ground": { "template": "SM_ENV_001_1_Ground",
                 "materials": { "Grass": "MI_ENV_001_1_Ground_groundD", "Path": "MI_ENV_001_1_Ground_groundB" } },
     "props":  { "template": "SM_ENV_001_1_Rock2",
                 "materials": { "Rock": "MI_ENV_001_1_Rock2_rock_bigA" } },
     "rail": { "points": [], "smooth": true },
     "spawns": [ { "species": "CH_016", "at": [10.0, 0.0, -42.0], "yaw": 90 } ],
     "max_slope": 45.0
   }
   ```

   `template` is a course model whose lighting and shader setup the import copies. `keep` (a list of model name parts)
   keeps those course models visible. `rail.above_ground` puts every rail point that high above your ground.
4. **Draw or adjust the rail** (optional). Open the course in the editor, pick **Draw rail** in the toolbar and click
   from start to end. Then use **Remake a course > Save** in the left panel to store the points in the project.
   **Lay rail** previews the rail on the current leg.
5. **Build.** Use **Remake a course > Build into mod pack** in the editor, or `--project`. The report lists:
   - triangle counts, the new navmesh's polygon count and the hidden models;
   - the rail length and ride time;
   - any sharp turns in the rail.
6. **Ride it.** Enable the pack, start the course and check the frames. Then go back to step 2.

| Path | Valley |
| --- | --- |
| ![The sample island's dirt path between grass hills, with a Dodrio](docs/img/ingame-island-path.png) | ![A grass valley on the sample island with pine trees and rocks](docs/img/ingame-island-valley.png) |

## Limits

- No new course slots: a remake replaces an existing leg.
- Spawns copy the behavior of a Pokémon of the same species already on that leg (`--list-species`).
- Imported models reuse game materials and a single light texel from the template, so they are evenly lit with no
  baked shadows.
- Ride speed is fixed by the game. A longer rail gives a longer ride.
- Rail events (music cues, Pokémon triggers) stay on the same share of the ride. They are not moved to new places.
- Tested on Florio leg 1: the sample island pack rides from the map to photo select in game. Other courses load and edit, but remakes there are untested.
- A white flat shape shows on the sample island's path in game. Its cause is not found yet.
- The Random course panel reads course files from a separate generator (snap-procgen), which is not part of this repo.

## Format notes

`schemas/levelb.fbs` is an inferred FlatBuffers schema for course level files, written from the data's own vtables.
The source comments record what is known of the collision (`terrain.rs`), navmesh (Detour tile, `navgen.rs`), model
(`modelb.rs`, `scenery.rs`) and archive (`drp.rs`) formats.

## License

MIT, see `LICENSE`. Third-party crates are listed in `THIRD_PARTY_NOTICES.md`. New Pokémon Snap and Pokémon are
trademarks of their owners. This project is not affiliated with them and includes none of their files.
