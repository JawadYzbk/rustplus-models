# RustPlus Desktop models

The 3D models [RustPlus Desktop](https://github.com/Pronwan/rustplus-desktop) downloads on demand for its 3D map, Base Builder and Ship Builder. Most monuments are our own optimised versions.

`models-manifest.json` lists every file with its SHA-256, size and pack. `latest.json` names the tag the app should read. Each published set of models has an immutable `models-<contentId>` tag.

| Pack | Contents |
| --- | --- |
| `builder` | Building blocks, doors, deployables and boats |
| `monuments` | Monuments, tunnels, vehicles and NPCs |
| `terrain` | Rocks, cliffs, ice and foliage |

Files here are published by the `publish-models` workflow in the app repository. Do not edit them by hand.

See [NOTICE.md](NOTICE.md) for who owns the models. They are not covered by an open-source licence.
