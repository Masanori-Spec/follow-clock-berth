# FollowClockBerth

[配布ZIPをダウンロード](./FollowClockBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Isolate one follower's timing before retiming a shared Blender path.**

日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Python and Blender · No dependencies beyond Python 3 and Blender 4.3.2 for native verification. ReportLab is only needed to regenerate the PDF and run the complete release replay.

A path is often shared by several decorative objects, camera rigs, and motion studies. Changing the curve's Evaluation Time changes every time-driven Follow Path constraint, even when some followers were already approved. FollowClockBerth converts selected followers to Fixed Position and explicit Offset Factor tracks, while applying the new shared clock to the remaining followers. It preserves the original curve geometry, target, heading, radius behavior, influence, and other declared transforms. Identical nonconstant tracks share an actual Blender Action; constant factors need no Action.

## Start here

1. Inspect the declared, synthetic scenes in `examples/main.json`, `examples/inrange.json` and `examples/extended.json`. All coordinates/curves are original, abstract examples.
2. Compute an exact plan offline:
   ```sh
   python3 follow_clock_berth.py examples/main.json -o my-plan.json
   ```
3. Build, migrate, save, reopen and verify the native files in a **new** directory:
   ```sh
   blender -b -noaudio --factory-startup --disable-autoexec --python-exit-code 1 --python blender_native.py -- build examples/main.json my-proof
   ```
4. Open `my-proof/source.blend` and `my-proof/target.blend` in Blender. Scrub frame 1–25. The renamed Factor Actions are actual shared data blocks; do not edit one assuming it affects only one user. Use Make Single User before individual edits. The empty actors display arrows and the curves remain editable.
5. `my-proof/native-report.json` reports maximum world-matrix error, live control movement, and movement that would have happened to the frozen followers. A nonzero would-have-changed count demonstrates why isolation matters. No success marker is printed if a gate fails. Treat any files left by a failed verification as unverified; use a fresh directory.

The native script generates a scene from a declared JSON design and migrates that newly generated source. It does **not** import, analyze, or automatically rewrite arbitrary existing .blend files. For a real scene, describe a compatible subset or transfer the plan manually, then perform your own Blender checks. Retain the original file. No user assets or scripts are included. An archive's `results/*` contain already tested editable scenes and receipts.

## Input contract
Root keys: `version:1`, `span:[start,end]` (integer frames 1–240), `curves` (1–8), `followers` (1–16). All identifiers are unique ASCII alphanumeric/underscore beginning with a letter. No extra or duplicate JSON keys, nonfinite values, repeated control points, or unsupported curve types.

A curve has:
- `id`, `kind` = POLY or BEZIER (automatic handles), `points`: two to twelve distinct integer XYZ triples, each -32..32; open legacy 3D Curve, one spline.
- `radius`: one integer per control point, 1..8 in quarter units.
- `location`: integer XYZ in Blender units; `rotation`: integer XYZ degrees; `scale`: three positive integer quarter units.
- `duration`: integer 1..240; `clamp`: Boolean; `before` and `after`: arrays of 1..24 [frame, Evaluation Time] pairs. Strictly increasing integer frames inside the span; Evaluation Time integer -4096..4096. Linear interpolation, constant extrapolation. One pair means static.
A follower has:
- `id`, `curve` target identifier, `offset`: integer frame offset -240..240, `mode`: freeze (normal [0,1]), freeze_extended (explicit extrapolation within [-4,5]), or retime.
- `follow`, `radius`: Booleans for Follow Curve and Curve Radius; `influence`: 1..4 quarter units; fixed axes Forward Y / Up Z.
- `location`, `rotation`, `scale`: follower local transform, respectively integer quarter units (-8..8), degrees (-180..180), positive quarter units (1..8). Parentless Empty, one Follow Path constraint, no other animations.
At least one freeze follower. Bounds are enforced in the planner; inspect error messages before changing a design.

## Method and guarantee
Let E(t) be the original clock. With duration D and offset O, the animated input to the curve sampler is (E(t)-O)/D. For an open curve with Clamp enabled, intersect this value with [0,1]. A fixed-position constraint supplies Offset Factor directly. For each frozen follower:
- Split each linear clock segment at every crossing of E(t)=O or E(t)=O+D when Clamp is enabled.
- Evaluate original factor at all knots with rational arithmetic. Reject an unclamped standard freeze function outside [0,1]; explicit freeze_extended supports a conservative [-4,5] interval.
- Remove collinear knots, then redundant start/end plateau endpoints under constant extrapolation. A constant function stores a scalar and zero keys.
- Each internal change of slope requires a breakpoint; with a nonzero span-end slope, a boundary key is required when restricting keys to the span. Leading and trailing flat regions can be represented by constant extrapolation. Thus the result is minimum for **exact continuous linear schedules with constant outside interpolation, keys within the declared span**, not a global search over arbitrary Bézier handles, modifiers, or time ranges. Identical canonical schedules share one Action.
- Apply the new clock to the same curve without changing the path. Source/new factor agreement is exact mathematically; actual Blender stores float values, so verify separately.

Native verification reopens actual BLEND files, compares complete 4x4 world matrices at quarter-frame samples plus exact breakpoints represented in Blender and near-breakpoint samples, checks clock/factor numerical values, unchanged path and object properties, key interpolation/contents and actual Action identity. The live baseline is another in-memory evaluation of the original source with only the new clock, **without** fixing selected followers. Gates: each matrix component <= 0.0005; clock <= 0.0002; factor <= 0.00001, raw key time <= 0.00001; key factor <= 0.0000001. No unit or pixel interpretation for mixed matrix components.

## Limitations
Exact model is for the declared finite span and supported clocks. The native result is sampled, not a proof of continuous numerical equivalence. Fractional breakpoints may be rounded or merge in Blender; a failed native check blocks a verified result. Unclamped extrapolated positions may extend beyond the path. **Native finding:** Blender 4.3.2's [0,1] Offset Factor is an RNA soft range, not its hard range; a negative or >1 value can be written and animated programmatically. The normal mode intentionally honors that displayed soft range and refuses extrapolation. The explicit freeze_extended mode accepts [-4,5] as a tool-defined bound and was verified natively; no silent clipping. Other Blender versions or GUI behavior are not guaranteed. Outside fixture is a normal-mode refusal plus native diagnostic, with no migrated BLEND. Cyclic curves, multiple splines, drivers, constraint stacks, bones, parenting, alternate actions, non-linear F-curves, animated geometry and unknown scene files are excluded. Shared actions are intentional; editing them affects all linked users. No GPU/image-render verification, GUI interaction test, other Blender versions or real production assets, or performance/demand claims.

## Evidence and reproducibility
See RESULTS.md, results/oracle.json, results/*/native-report.json and overview.pdf. Run `bash tests/verify_release.sh /absolute/new/output` to run the independent exhaustive oracle, actual user CLI, regenerate examples, reopen archived blends, regenerate native evidence, and compare semantic outputs. Native BLEND bytes may vary on re-save; compare independently reopened scene evidence instead.

Primary resources (model independently authored; no Blender source copied):
- [Blender 4.5 Follow Path Manual](https://docs.blender.org/manual/en/4.5/animation/constraints/relationship/follow_path.html)
- [FollowPathConstraint API](https://docs.blender.org/api/current/bpy.types.FollowPathConstraint.html)
- [Blender 4.3.2 constraint.cc, followpath_get_tarmat](https://github.com/blender/blender/blob/v4.3.2/source/blender/blenkernel/intern/constraint.cc#L1391-L1457)
- [Blender 4.3.2 anim_path.cc, BKE_where_on_path](https://github.com/blender/blender/blob/v4.3.2/source/blender/blenkernel/intern/anim_path.cc#L205-L259)
