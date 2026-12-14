# VFPU

The VFPU is the CPU's vector floating point coprocessor. Its instructions operate on single, pair, triple and quad vectors and on 2x2, 3x3 and 4x4 matrices of single precision values.

## Prefixes

3 prefix registers modify the operands and the result of the next VFPU instruction. `vpfxs` writes `VFPU_PFXS` for the source operand `vs`, `vpfxt` writes `VFPU_PFXT` for the operand `vt` and `vpfxd` writes `VFPU_PFXD` for the destination `vd`. A prefix applies to the next VFPU instruction only and then returns to its default value. Branches, `mf*`, `mt*`, `lv*`, `sv*`, `vmf*`, `vmt*`, `vpfx*`, `vsync`, `vnop` and `vflush` ignore prefixes and leave them pending for the following instruction. Some instructions honor only the write mask of `VFPU_PFXD` and ignore its saturation fields.

### VFPU_PFXS and VFPU_PFXT - Source Prefixes

`vpfxs` and `vpfxt` store the low 20 bits of their immediate. Each lane of the operand gets 4 controls, and the default value `0x000000E4` passes `vs` or `vt` through unchanged.

| Bits  | Name    | Description                                                       |
| ----- | ------- | ----------------------------------------------------------------- |
| 1:0   | `SWZ_X` | Source lane read into lane x, or the constant index for lane x    |
| 3:2   | `SWZ_Y` | Source lane read into lane y, or the constant index for lane y    |
| 5:4   | `SWZ_Z` | Source lane read into lane z, or the constant index for lane z    |
| 7:6   | `SWZ_W` | Source lane read into lane w, or the constant index for lane w    |
| 11:8  | `ABS`   | 1 clears the sign of the lane, or selects the second constant row |
| 15:12 | `CST`   | 1 replaces the lane with a constant instead of a source lane      |
| 19:16 | `NEG`   | 1 flips the sign of the lane after the other controls             |

All lanes read the original operand, so a swizzle can duplicate or reorder lanes freely. A constant lane takes its value from the swizzle index and the `ABS` bit.

| Swizzle index | Constant with `ABS` 0 | Constant with `ABS` 1 |
| ------------- | --------------------- | --------------------- |
| 0             | 0                     | 3                     |
| 1             | 1                     | 1/3                   |
| 2             | 2                     | 1/4                   |
| 3             | 1/2                   | 1/6                   |

### VFPU_PFXD - Destination Prefix

`vpfxd` stores the low 12 bits of its immediate in `VFPU_PFXD`. The default value is `0x00000000`, which writes every lane without saturation.

| Bits | Name    | Description                                  |
| ---- | ------- | -------------------------------------------- |
| 1:0  | `SAT_X` | Saturation of lane x                         |
| 3:2  | `SAT_Y` | Saturation of lane y                         |
| 5:4  | `SAT_Z` | Saturation of lane z                         |
| 7:6  | `SAT_W` | Saturation of lane w                         |
| 8    | `MSK_X` | 1 leaves lane x of the destination unchanged |
| 9    | `MSK_Y` | 1 leaves lane y of the destination unchanged |
| 10   | `MSK_Z` | 1 leaves lane z of the destination unchanged |
| 11   | `MSK_W` | 1 leaves lane w of the destination unchanged |

| Saturation | Effect                         |
| ---------- | ------------------------------ |
| 0          | None                           |
| 1          | Clamps the result to `[0, 1]`  |
| 3          | Clamps the result to `[-1, 1]` |

A masked lane keeps the value it held before the instruction, so the mask turns a full vector operation into a partial update. For example, `vpfxd` with the value `0x700` followed by `vmov.q C030, C130` copies only lane w and leaves lanes x, y and z of `C030` intact. Software relies on this when it builds matrices in place, so ignoring the mask corrupts the lanes that should have been preserved.

## Instruction Support

Each instruction accepts only some of the prefixes. Valid means the prefix applies in full, mask only means the destination prefix applies its write mask but not saturation and swizzle only means the source prefix reorders lanes but ignores `ABS`, `CST` and `NEG`. A prefix marked prohibited gives an undefined result, so software leaves that prefix at its default. A prefix without effect is ignored.

| Instructions                                                                                                                                                     | `vpfxs`      | `vpfxt`    | `vpfxd`    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ---------- | ---------- |
| `vadd`, `vsub`, `vmul`, `vdiv.s`, `vdot`, `vmin`, `vmax`, `vscmp`, `vsge`, `vslt`, `vsbn.s`                                                                      | Valid        | Valid      | Valid      |
| `vmov`, `vrcp.s`, `vrsq.s`, `vsin.s`, `vcos.s`, `vasin.s`, `vexp2.s`, `vlog2.s`, `vsqrt.s`, `vlgb.s`, `vsbz.s`, `vwbn.s`                                         | Valid        | No effect  | Valid      |
| `vavg`, `vfad`, `vscl`, `vsgn`, `vdet.p`                                                                                                                         | Valid        | Prohibited | Valid      |
| `vabs`, `vneg`, `vi2f`                                                                                                                                           | Swizzle only | No effect  | Valid      |
| `vf2in`, `vf2iz`, `vf2iu`, `vf2id`, `vf2h`                                                                                                                       | Valid        | No effect  | Mask only  |
| `vi2uc`, `vi2c`, `vi2us`, `vi2s`                                                                                                                                 | Swizzle only | No effect  | Mask only  |
| `vs2i`, `vus2i`, `vc2i.s`, `vuc2ifs.s`                                                                                                                           | Prohibited   | No effect  | Mask only  |
| `vt4444.q`, `vt5551.q`, `vt5650.q`                                                                                                                               | Swizzle only | No effect  | Prohibited |
| `vcmp`                                                                                                                                                           | Valid        | Valid      | No effect  |
| `vcmovt`, `vcmovf`                                                                                                                                               | Valid        | Prohibited | Prohibited |
| `vsat0`, `vsat1`                                                                                                                                                 | Valid        | No effect  | Prohibited |
| `vhdp`                                                                                                                                                           | Prohibited   | Valid      | Valid      |
| `vcrs.t`, `vocp`, `vbfy1`, `vbfy2`, `vsrt1` to `vsrt4`                                                                                                           | Prohibited   | Prohibited | Valid      |
| `vzero`, `vone`, `vidt`, `vnrcp.s`, `vnsin.s`, `vrexp2.s`, `vh2f`                                                                                                | Prohibited   | No effect  | Valid      |
| `vcst`, `vfim.s`, `viim.s`, `vrndi.s`, `vrndf1.s`, `vrndf2.s`                                                                                                    | No effect    | No effect  | Valid      |
| `vrndi`, `vrndf1`, `vrndf2` with 2 or more lanes                                                                                                                 | No effect    | No effect  | Prohibited |
| `vrcp`, `vrsq`, `vsin`, `vcos`, `vasin`, `vexp2`, `vlog2`, `vsqrt`, `vnrcp`, `vnsin`, `vrexp2` with 2 or more lanes, `vrot`, `vmidt`, `vmmov`, `vmone`, `vmzero` | Prohibited   | No effect  | Prohibited |
| `vmmul`, `vmscl`, `vtfm2` to `vtfm4`, `vhtfm2` to `vhtfm4`, `vcrsp.t`, `vqmul.q`, `vsocp`                                                                        | Prohibited   | Prohibited | Prohibited |
