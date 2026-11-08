---
name: pbr-texture-sources
description: Find and download free CC0 PBR textures and materials - a brick, wood, concrete, metal, ground or fabric texture, search Poly Haven, ambientCG or Megascans, maps at 1k-8k, filter by surface, tileable or real size. One script searches all three, downloads with one naming scheme (BaseColor, NormalGL, Roughness), verifies the files and records source and licence. Authoring, values and engine packing (pbr-texturing).
---

# PBR texture sources

Search two CC0 libraries with public JSON APIs, download one material's maps under one naming scheme, and
record where they came from. Megascans materials can be searched too (through the asset index, section 1), but the
user claims and downloads them on Fab; the script lists them and never downloads them. Then hand the maps to texturing: a downloaded scan is a base to calibrate, not a
finished material (`pbr-texturing` owns values, packing and look-dev). Engine-neutral; what each engine reads is
in `references/engine-notes.md`.

## 0. Before downloading

- Library assets need the user's yes. If a project spec or brief says what is allowed (generated or library
  assets), follow it; otherwise ask once.
- Inside a live Blender with the Blender MCP, `search_assets` / `import_asset` already import Poly Haven
  materials into the scene. Use this skill for files on disk, for ambientCG, or when there is no Blender.

## 1. Search

```
python scripts/pbr_fetch.py search <words...> [--source polyhaven|ambientcg] [--limit 10] [--json hits.json]
```

- Every word must match (both sources AND the words). Start with two or three: the material and one quality
  ("brick red", "concrete rough", "oak floor"); add words only to narrow.
- Each hit prints `<source>:<id>`, title, the largest resolution, the physical size it covers, tags and the
  page URL. Show the user a short list with the page URLs (each has a preview), and credit Poly Haven when its
  results are shown: the script prints the line.
### Filtered search through the asset index

When the material, scale or tiling is known up front, or Megascans should be searched too, search the cached index
instead. It holds the same Poly Haven and ambientCG materials plus about 13,300 Megascans materials and decals, with a
surface type, biomes, a tileable flag, the physical size and the map list for each one, so the filters run before
anything is downloaded:

```
python scripts/pbr_fetch.py search <words...> --index [--source polyhaven,ambientcg,megascans|all]
    [--surface brick,stone] [--tileable yes] [--size 1-3] [--has Metallic,Opacity] [--biome urban]
    [--kind material|decal|atlas|any] [--refresh]
```

| Filter | Matches |
|---|---|
| `--surface` | The index's surface type: wood, metal, brick, tile, stone, soil, paving, concrete, asphalt, fabric, rock, gravel, leather, ... (about 300 rows have none, so leave it off to find those) |
| `--tileable yes` | Drops atlases and one-off scans that do not repeat |
| `--size MIN-MAX` | The larger side in metres (`1-3`, `2-`); rows without a known size are dropped, which is most ambientCG ones |
| `--has` | Maps every hit must have (`Metallic`, `Opacity`, `AO`, `Emission`) |
| `--kind` | `material` by default; `decal` and `atlas` for decals (Megascans has about 2,200) and ambientCG's decal sets |
| `--source` | Poly Haven and ambientCG by default; add `megascans`, or `all` for the three |

- The first `--index` search downloads about 70 MB and keeps a slim copy in the temp folder for a week. If the
  download fails, a search with no filters falls back to the live APIs; with filters it stops, so drop `--index`.
- Hits use the same `<source>:<id>` references, so `info` and `get` work unchanged and still check files against the
  live APIs. The index is a week old at most; when a material from the site is missing, search without `--index`.
- Without `megascans` in `--source` the script prints how many Megascans listings also match; add it when the CC0
  hits are thin or the project already uses Megascans.

### Megascans hits: the user downloads

Megascans is under the Fab Standard licence, not CC0, and Fab has no download API, so `get` refuses a `megascans:`
reference and names its Fab page instead.

1. Check the project allows Fab-licensed assets (section 0). The Fab Standard License allows use in projects,
   commercial included, but not redistributing the assets on their own: never commit the raw downloads to a public
   repo or ship them where they can be extracted as standalone files. Flag it if the project is public. Only the
   EULA summary is public: https://www.fab.com/eula (checked 2026-11-05).
2. Give the user the shortlist: title, size, maps and the Fab page URL of each. They open each page, add it to
   their Fab library (the licence comes from adding it, not from downloading alone) and download it, picking the
   resolution and format there.
3. When the user says where the files landed, record the source, the Fab URL and `LicenseRef-Fab-Standard` beside
   them as `source.json` does for CC0 assets, then continue at section 4. Megascans ships extra maps (Gloss,
   Specular, Cavity, Bump) beside Albedo, Normal and Roughness: use Albedo as BaseColor and Roughness as it is, and
   leave out Gloss (inverted roughness) and Specular, which belong to the specular-gloss workflow.
4. With the quixel-megascans MCP tools connected, `megascans-assets` wins: it builds a visual shortlist page and
   files the downloads into a local library.

### Choosing

- Pick by:

  | Check | Why |
  |---|---|
  | Physical size near the surface's tile period (`size_m`) | A 0.5 m scan stretched over a 4 m wall shows bricks at the wrong scale; `size ?` means the site did not say, so read the page |
  | The maps you need (`info` lists them) | Metal needs a Metallic map; cutouts need Opacity |
  | Clean, evenly lit, no strong baked shadows | Baked shadows fight the scene's lighting |
  | Tiles without an obvious feature | One distinctive crack repeats on every tile |

## 2. Look closer (optional)

```
python scripts/pbr_fetch.py info polyhaven:red_brick_03
```

Prints every map with its resolutions, formats and byte sizes (ambientCG: each zip's size), and the bundles.

## 3. Download

```
python scripts/pbr_fetch.py get <source>:<id> --out <textures>/library [--res 2k] [--format jpg] [--normal gl]
```

| Option | Default | Choose |
|---|---|---|
| `--res` | `2k` | The family map size the texel density gives (`uv-unwrapping` owns that); never more than the map you will ship. Falls back to the largest offered at or below it |
| `--format` | `jpg` | `png` for Height and Normal when they feed a bake or displacement (8-bit JPG bands); `exr` (Poly Haven only) for 32-bit height |
| `--maps` | `core` | `core`: BaseColor, Normal, Roughness, Metallic, AO, Height, Opacity, Emission where offered. `all` adds ARM, Bump, Specular and the rest. Or a list: `BaseColor,Normal,Roughness` |
| `--normal` | `gl` | `gl` (OpenGL, Y+), `dx` (DirectX, Y-) or `both`: the target engine's convention (`references/engine-notes.md`) |
| `--bundle` | off | Poly Haven `gltf`, `blend` or `mtlx`; ambientCG any value for its whole zip (mtlx, blend, usdc, tres). Keeps the site's own file names so the scene file still finds its textures |
| `--max-mb` | `500` | Refuses larger downloads. An ambientCG 8K PNG zip passes 1 GB |

Output: `<out>/<source>_<id>/<id>_<res>_<Map>.<ext>` plus `source.json` (source, page URL, `CC0-1.0`, credit
line, physical size, resolution, every file with its size and MD5). Poly Haven files are checked against the
API's MD5; ambientCG zips against the API's size and their CRCs. A `NOTE` line names a fallback or a map the
asset lacks. Exit 1 means nothing usable was written: read the `ERROR` line.

| Map | Meaning |
|---|---|
| `BaseColor` | sRGB albedo (Poly Haven `diff`, ambientCG `Color`) |
| `NormalGL` / `NormalDX` | Tangent-space normal, OpenGL Y+ / DirectX Y- |
| `Roughness`, `Metallic`, `AO`, `Opacity`, `Emission` | Linear greyscale |
| `Height` | Displacement (Poly Haven `disp`, ambientCG `Displacement`) |
| `ARM` | Poly Haven packed map: R AO, G roughness, B metallic (glTF order; not Unity's Standard packing) |

## 4. Hand over

1. Keep `source.json` beside the maps and copy its source and licence into whatever the project records for
   library assets.
2. Load `pbr-texturing`: recalibrate the values (scans are often too dark or too contrasty for a PBR range), pack the
   channels the engine reads, rename to the project's map names and run its checks and look-dev render.
3. Tiling check: scans can carry a faint seam or a low-frequency gradient across the tile, so judge them in a 3 x 3
   view before using them on large surfaces.

## Sources and terms

| Source | API | Terms (checked 2026-10-25) |
|---|---|---|
| Poly Haven, about 870 textures, 1k-8k (some 16k), jpg / png / exr | `https://api.polyhaven.com` (`/assets?type=textures`, `/info/<id>`, `/files/<id>`); docs https://github.com/Poly-Haven/Public-API | Assets CC0. API free for any use, no key; every call must send a User-Agent naming the tool (the script does) and content shown through the API carries a light credit, "Powered by Poly Haven": https://github.com/Poly-Haven/Public-API/blob/master/ToS.md |
| ambientCG, 2,000+ materials, 1K-8K, JPG / PNG zips | `https://ambientcg.com/api/v3/assets` (`q`, `type`, `id`, `sort`, `limit`, `offset`, `include`): https://docs.ambientcg.com/api/v3/assets/ | CC0, credit appreciated but optional: https://docs.ambientcg.com/license/. Run by one person; the docs warn the API is not enterprise-grade |
| codepawl/asset-index (search only), 37,668 rows from six libraries; the script keeps 869 Poly Haven and 2,438 ambientCG CC0 rows and 13,287 Megascans materials, decals and atlases (listed, never downloaded) | `metadata.jsonl` on Hugging Face: https://huggingface.co/datasets/codepawl/asset-index | The index's own licence is "other" (`codepawl-asset-index`), with no licence text published; each row carries its asset's licence. Created 2026-11-07 by one maintainer, with no stated update schedule (checked 2026-11-08). Read it, never copy it into a project or repo |

- Neither publishes a rate limit. Download one asset at a time, only what the task uses; never mirror a library.
  The script caches Poly Haven's full list for 24 hours instead of calling it per search, and the index for a week.
- Physical sizes: Poly Haven reports millimetres and ambientCG centimetres (inferred from the values,
  2026-10-25; 0 means unknown). Check the page when the scale matters.
- Left out on purpose: ShareTextures, TextureCan, cgbookcase and 3DTextures.me are free (CC0 or similar) but have
  no API (3DTextures.me hosts its files on Google Drive). Give their URLs for manual browsing. Fab / Megascans went
  free in Nov 2026 but is not CC0 and has no public download API: this skill searches it through the index and the
  user downloads (see above), and `megascans-assets` builds shortlists with its MCP tools;
  Textures.com and FreePBR are not CC0. AMD's GPUOpen MaterialX Library has an API but many entries re-host Poly Haven, and its licence label ("MIT Public Domain") is unclear.

## Scripts

| Script | Host | Use |
|---|---|---|
| `scripts/pbr_fetch.py` | Plain Python 3.9+, standard library, network | `search` (live APIs or `--index`), `info`, `get` as above; as a module `search(words)`, `search_index(words, **filters)`, `info(ref)`, `get(ref, out_dir, ...)` |
