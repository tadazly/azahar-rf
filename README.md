# Azahar RF

**Azahar RF is an experimental fork of Azahar, the Nintendo 3DS emulator. It targets Adreno GPUs only.**

- **Adreno only:** it is made for Android devices with a Qualcomm Adreno GPU. Other GPUs are neither supported nor tested.
- **Experimental:** expect bugs, and things that change from one build to the next.
- **Not an official Azahar release:** please don't report problems with it to the Azahar project.

Builds are on the [Releases](https://github.com/rfandango/azahar-rf/releases) page. They come with a Vulkan driver for Adreno GPUs, based on Mesa's Turnip, and install next to Azahar.

## Custom textures with KTX1 mipmaps

Add `ktx_mipmaps` to `pack.json` in the game's texture directory. Each path is relative to that directory, and each array index selects a mip level in the KTX file. For each level, supply a hexadecimal hash of an original game texture, an array of hashes that share the same replacement, or `null` to skip that level. Set `skip_mipmap` to `false` and keep the texture pack's existing `use_new_hash` setting.

```json
{
  "options": { "skip_mipmap": false, "use_new_hash": false, "flip_png_files": true },
  "ktx_mipmaps": {
    "environment/terrain.ktx": ["20082F9870422111", "A9F92A521A12B809"]
  }
}
```

Existing `textures` mappings and filename-based replacements still work. Use only one replacement per original texture hash and map type.

### Monster Hunter XX on Retroid Pocket Duo

Jurassic Frontier Area 1 was tested on Retroid Pocket Duo with Vulkan, the bundled Turnip for Azahar v51 driver, and the 60 FPS cheat. Both screens used the same resolution multiplier. The table gives average moving FPS with RF supersampling off / on.

| Resolution | Original HD PNG | Full ASTC KTX1 |
| --- | ---: | ---: |
| 5× | 28.40 / 27.59 | 57.48 / 54.03 |
| 6× | 21.27 / 20.85 | 42.43 / 40.56 |
| 7× | 16.51 / 16.24 | 32.05 / 30.83 |
| 8× | 13.30 / 13.25 | 25.51 / 24.92 |

Each setting was sampled once. Device thermal status varied at 7× and 8×.

Embedding the supplied mip levels keeps distant terrain textured and cuts the full ASTC pack from **55,729** loose KTX files to **14,638**. In a separate 4.5× test with the same ASTC levels, embedded and split mipmaps averaged 59.89 and 59.96 FPS respectively.

### Monster Hunter 4G on Retroid Pocket Duo

The opening sandship was tested while sailing and during the Dah'ren Mohran encounter using Vulkan and the bundled Turnip for Azahar v51 driver. Both screens used the listed scale. The table compares average moving FPS for the original HD PNG pack and the ASTC 4×4 KTX1 pack with embedded mipmaps. Paired values show RF supersampling off / on, with off-only results at 3× and 4.5×.

| Resolution | Sailing PNG | Sailing KTX1 | Dah'ren Mohran PNG | Dah'ren Mohran KTX1 |
| --- | ---: | ---: | ---: | ---: |
| 3× | 59.95 | 59.94 | 59.97 | 59.95 |
| 4.5× | 59.95 | 59.73 | 59.95 | 59.73 |
| 5× | 59.95 / 59.96 | 59.94 / 59.94 | 59.96 / 59.96 | 59.73 / 59.93 |
| 6× | 59.97 / 59.96 | 59.74 / 59.73 | 58.48 / 57.39 | 59.95 / 59.42 |
| 7× | 54.73 / 52.30 | 55.80 / 53.14 | 46.07 / 44.08 | 47.91 / 45.62 |

In the Dah'ren Mohran encounter at 6× with supersampling on, moving P99 frame time dropped from **33.36 ms to 16.82 ms**. At 5× with supersampling off, the process RAM overlay showed **1,693 MB with PNG and 1,295 MB with KTX1** at the same starting point. Each setting was sampled once, and device thermal status differed between passes at some lower resolutions.

*Azahar RF is not affiliated with or endorsed by Nintendo or the Azahar project.*
