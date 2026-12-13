# Minecraft Dungeons II — ExeFS patches

Title id `0100A7C01B792000`, main build id `0BD4E23495671AF073DECC782B3E9EF8`.

Only ONE file per directory is used (the loader applies the first matching
Build-ID file it finds in each patch directory), but the loader scans several roots, so
patches from different directories all apply, in this order:
`/kaihen/exefs_patches/<mod>/`, `/atmosphere/exefs_patches/<mod>/`, enabled mod packs,
`/kaihen/mods/<tid>/exefs_patches/`. The practical way to combine patches is to merge
their hunks into ONE IPS32 file (an IPS32 can hold any number of records).

On the SD card the file must be named exactly

    /kaihen/exefs_patches/mcdungeon/0BD4E23495671AF073DECC782B3E9EF8.ips

(the loader matches the file name against the NSO build id, so the folder name is
just a label). Pick one of the folders below.

| folder | contents | effect |
| --- | --- | --- |
| `60fps/` | image `0x142b2d0` -> `mov w21,#1` | removes the 30 fps present-interval cap: the game computes present interval 2, this forces 1 (60 fps at 60 Hz). Same effect as `present_interval=1` in the quirks ini |
| `debug-menu-test/` | image `0x535a6d4` + `0x5396024` -> `mov w0,#1` | TEST: the two native `ShouldShowDebugMenu` implementations now return true. Unverified - may do nothing or crash (the widgets and config may still be gated elsewhere) |
| `120fps-test/` | `0x142b2d0` -> `mov w21,#1` + `0x18c4c` -> `mov w8,#1000` | TEST: the 60 fps hunk plus the engine pacing sleep (`nn.sleepzerotime`) lowered from ~16.6 ms to 1 ms, to see whether presents go past 60 on a 120 Hz output |

The "image" addresses above are module offsets (`main+0x...`). The record offsets STORED in
the IPS files are `image + 0x100`, because Switch IPS offsets include the NSO's 0x100-byte
header and the loader subtracts it (`memcpy(nso_mem + off - 0x100, ...)`). A patch stored at
the bare image offset lands 0x100 bytes early - that is exactly what corrupted an instruction
in the first `debug-menu-test` build and crashed the DebugMenu class init.
