# Nintendo Switch Sports Resort — ExeFS patches

Program id `04008e001f098000`, main build id `3941550A42845731651BCD05EDBB4703`.

On the SD card the file must be named exactly

    /kaihen/exefs_patches/<any-folder-name>/3941550A42845731651BCD05EDBB4703.ips

(the loader matches the file name against the NSO build id; the folder name is just a label).
Only one file per directory is applied. To combine patches, merge their records into ONE
IPS32 file.

| folder | contents | effect |
| --- | --- | --- |
| `points-x100/` | image `0x381a9a0`, 15 instructions (rewrites one leaf function) | every Point (currency) gain is multiplied by 100 |

## points-x100

At the end of a match the result screen shows the "Point settlement": base points, then the
bonus ratios from `AnnaRewardParam` (`ActivityPointRatio`, `WinPointRatio`, `PlayingBonus`,
...) each add to a running gain, then a count-up adds that gain to your balance.

`main+0x381a9a0` is the *enter* handler of that count-up state (its update is `+0x381a9e0`
and its exit is `+0x381aac0`). It reads the final gain (`this+0x118`) and sets the per-frame
count rate (`this+0x120`). The patch rewrites it to do `gain *= 100` first, keeping the
original logic:

```
ldr  w8,[x0,#0x118] ; mov w9,#100 ; mul w8,w8,w9 ; str w8,[x0,#0x118]
str  wzr,[x0,#0x120] ; str wzr,[x0,#0x110]
cmp  w8,#1 ; b.lt ret
ldr  w9,[x0,#0x128] ; cmp w9,#1 ; ccmp w8,w9,#8,ge
udiv w10,w8,w9 ; csinc w10,w10,wzr,ge ; str w10,[x0,#0x120]
ret
```

The function grows by one instruction, into the alignment padding at `0x381a9d8`. The next
function starts at `0x381a9e0`.

Everything after this uses the multiplied value: the count-up display, the new balance
(`this+0x11c = balance + gain`), the game's own 9,999,999 balance cap and save commit
(`+0x381ab20`), and the "total points earned" stats. The count-up also runs faster, because
the rate is gain / frames.

Not covered: Points granted outside the result-screen settlement (if there are any,
e.g. achievement or stamp rewards that give Points directly).

Record offsets in the IPS file are `image + 0x100` (NSO header), as for the other patches in
this repo.
