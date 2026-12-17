# Nintendo Switch Sports Resort — ExeFS patches

Program id `04008e001f098000`, main build id `3941550A42845731651BCD05EDBB47031FFCCA26` (20 bytes, not 16).

On the SD card the file must be named exactly

    /kaihen/exefs_patches/<any-folder-name>/3941550A42845731651BCD05EDBB47031FFCCA26.ips

(the loader matches the file name against the NSO build id; the folder name is just a label).
The name must carry every non-zero build-id byte: the loader requires all bytes after the
name's digits to be zero (`nsoIpsNameMatchesBuildId`), so the usual 32-digit name
`3941550A...4703.ips` is silently ignored for this game.
This game's `main` is ZBIC-compressed (NSO flag bit 7). kaiHEN builds before ZBIC support
in `layeredfs/codefs_nso.cpp` skip every exefs patch for it; use a build that has
`layeredfs/codefs_zbic.c`.
Only one file per directory is applied. To combine patches, merge their records into ONE
IPS32 file.

| folder | contents | effect |
| --- | --- | --- |
| `multiplier-x100/` | cave `0x34acce8` + 4 call sites | every Point multiplier on the result screen is x100 (x1.1 -> x110) |

## multiplier-x100

At the end of a match the result screen shows the Point settlement: base points, then bonus
stages. Each stage asks the reward manager for a ratio from `AnnaRewardParam` and, if it is
above 1.0, does `gain = round(gain * ratio)` and shows the ratio ("x1.1"). See
`main+0x3819fb8` for an example.

The reward manager getters load the matched entry's `PointRatio` with `ldr s8,[x0]` and
return it:

| getter | table | patched load |
| --- | --- | --- |
| `0x3498830` | `WinPointRatio` | `0x349890c` |
| `0x3498930` | `SurvivalPointRatio` | `0x3498a28` |
| `0x3498a50` | `RankingPointRatio` | `0x3498b60` |
| `0x3498c80` (`0x3498d80` for `PlayingBonus`) | `PlayingBonus` | `0x3498d5c` |

Each of these loads becomes `bl 0x34acce8`. That address is a 6-word alignment gap before
the function at `0x34acd00`, and nothing branches into it. The cave holds:

```
ldr  s8,[x0]
fmov s0,#10.0        ; 100 is not an fmov immediate, so multiply by 10 twice
fmul s8,s8,s0
fmul s8,s8,s0
ret
```

Clobbering `s0` and `x30` is safe: each getter's epilogue does `fmov s0,s8`, then restores
`x29/x30` from the stack before `retab`. A missing entry still returns 1.0, which the stage
skips, so only real multipliers are scaled. The shown multiplier and the points it awards
both go x100. The balance is still capped by the game at 9,999,999.

Not changed: `ActivityPointRatio` (getter `0x3498730`, used at `0x363c6xx`). Its values
(35, 28, 5, ...) convert activity stats into base points; they are not the shown multiplier.
Also not changed: online campaign ratios (`0x3498e90` / `0x3498f70` -> `0x307ad50`).

Record offsets in the IPS file are `image + 0x100` (NSO header), as for the other patches in
this repo.
