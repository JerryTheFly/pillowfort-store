# PillowFort store

Free 3D models for building rooms in PillowFort, a VR app for watching things together with friends.
The app reads `index.json` from this repository, shows the kits in its Store tab, and downloads a kit's
models when you add it to your room. When a friend joins your room, their headset gets the models it
needs from yours, and from here if that fails.

**Only CC0 (public domain) content lives here.** Packs with any other license, including free Unity
Asset Store packs, must not be added: their licenses don't allow re-hosting the files.

## Layout

```
index.json                      the kits on offer
kits/<kit>/kit.json             one kit: license, source, and its items
kits/<kit>/<item>.glb           a model (glTF binary, metres, standing on the floor, centred;
                                building pieces keep their own origin so they line up on a grid)
kits/<kit>/<item>.jpg           a 360° sky (equirectangular, 4096 x 2048), for items with "type": "sky"
kits/<kit>/<item>.png           its thumbnail
kits/<kit>/cover.png            the kit's picture in the store
```

Each item lists the SHA-256 of its file. Rooms carry that hash, and the app checks every download
against it, so a file can't be swapped without everyone noticing. Changing a model means a new hash.

## Kits

| Kit | Author | License | Source |
|---|---|---|---|
| Furniture Kit (120 items) | [Kenney](https://kenney.nl) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | https://kenney.nl/assets/furniture-kit |
| Building Kit (79 walls, floors, stairs, roofs) | [Kenney](https://kenney.nl) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | https://kenney.nl/assets/building-kit |
| House Kit (108 walls, peaked and slanted roofs, windows, doors) | [Kenney](https://kenney.nl) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | https://kenney.nl/assets/modular-buildings (scaled 4x) |
| Garden Kit (329 plants, trees, fences, paths, ponds) | [Kenney](https://kenney.nl) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | https://kenney.nl/assets/nature-kit (scaled 3x) |
| Outdoor Skies (8 photo panoramas) | [Poly Haven](https://polyhaven.com) | [CC0 1.0](https://polyhaven.com/license) | https://polyhaven.com/hdris (tonemapped JPGs, scaled down) |
| Dream Skies (8 AI-generated panoramas) | PillowFort, generated with FLUX.3 Klein on fal | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | made for this store; left/right edges eased together |

Credit isn't required by CC0, but these kits exist thanks to their authors. Kenney's work can be
supported at https://kenney.nl/donate.

## Adding a kit

Kits are made with the converter in the app's Unity project (`Assets/Editor/KitExport`): it imports a
folder of FBX/OBJ/glTF models, scales them to metres, exports each as GLB, renders thumbnails and
updates `index.json`. Keep models Quest-friendly: a few thousand triangles each, small textures.
