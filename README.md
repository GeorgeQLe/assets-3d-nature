# assets-3d-nature

3D nature assets (terrain, trees, rocks, water, foliage)

## Stats

- **Total assets**: 4389
- **License**: CC0-1.0 (all Kenney assets are public domain)
- **Source**: [kenney.nl](https://kenney.nl)

## Source Packs

| Pack | Assets | License | Link |
|------|--------|---------|------|
| Kenney Mini Forest | 115 | CC0-1.0 | [Link](https://kenney.nl/assets/mini-forest) |
| Kenney Modular Cave Kit | 209 | CC0-1.0 | [Link](https://kenney.nl/assets/modular-cave-kit) |
| Kenney Nature Kit | 3285 | CC0-1.0 | [Link](https://kenney.nl/assets/nature-kit) |
| Kenney Platformer Kit | 772 | CC0-1.0 | [Link](https://kenney.nl/assets/platformer-kit) |
| Kenney Skyboxes | 8 | CC0-1.0 | [Link](https://kenney.nl/assets/skyboxes) |

## Structure

```
assets-3d-nature/
├── assets/kenney/    # Organized by source pack
├── previews/         # Pack preview images
├── LICENSES/         # License files per pack
├── manifest.json     # Machine-readable asset index (4389 entries)
├── tags.json         # Genre, theme, style tags
└── README.md
```

## Usage

Browse `manifest.json` for the full asset index. Each entry includes:

```json
{
  "id": "kenney-<pack>/<asset-name>",
  "name": "Human Readable Name",
  "path": "assets/kenney/<pack>/...",
  "source": "Kenney <Pack Name>",
  "sourceUrl": "https://kenney.nl/assets/<pack>",
  "license": "CC0-1.0",
  "tags": [...],
  "fileType": "png|ogg|obj|..."
}
```

## License

All assets are **CC0-1.0** (Creative Commons Zero) — public domain, free for any use including commercial, no attribution required. See `LICENSES/` for original license files from each pack.
