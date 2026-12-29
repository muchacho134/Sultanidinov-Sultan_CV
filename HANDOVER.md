# Handover: CAD work in this repository

Written 2026-12-29 from the state of all remote branches. Nothing on any branch was modified; this file lives on its own branch.

## 1. What this repository actually is

`main` is a two-file personal CV repo (README + PDF, last touched 2023-03-02). From October 2026 it was used as the working repository for a series of Claude Code sessions doing CAD / mesh work. All of that work sits on six `claude/*` branches that each start from `main` and never merged back. The branch names are random session names, so they say nothing about the content. This document maps them.

There are two independent workstreams:

| Workstream | What | Branches |
|---|---|---|
| A. Gun-drone (FM-300) STEP cleanup | Turn a broken multi-part STEP of a rifle plus its mount structure into valid closed solids and one full drone assembly | `best-model-cad-file-k6jc8m` (canonical), `cv-shape-consolidation-6n8qou`, `rail-fix`, `sharp-carson-icb8hf` |
| B. Car body CAD | Build car bodies as CAD from a blueprint, a concept sheet, an AI-generated GLB, and a surface-wrapped STL | `magical-hopper-xh4vfd`, `trusting-knuth-obpnmt` |

## 2. Branch map

| Branch | Workstream | Active | Commits | Tree size | Status | Keep? |
|---|---|---|---|---|---|---|
| `claude/best-model-cad-file-k6jc8m` | A1 gun body + full drone assembly | 2026-10-06 to 10-12 | 36 | 340 MB | Delivered; one open experiment | **Yes, canonical for A** |
| `claude/cv-shape-consolidation-6n8qou` | A2 gun mount structure (scope/gimbal) | 2026-10-07 | 6 | 29 MB | Delivered (pass 5) | **Yes** |
| `claude/rail-fix` | A, early snapshot | 2026-10-06 to 10-07 | 24 | 225 MB | Fully contained in the two branches below | No, redundant |
| `claude/sharp-carson-icb8hf` | A, rail-fix + 1 commit | 2026-10-07 | 25 | 228 MB | Superseded except one file (see 3.3) | Only for `P262_rail_fixed.step` |
| `claude/magical-hopper-xh4vfd` | B1 saloon from blueprint, GLB refinement | 2026-10-26 to 10-29 | 14 | 236 MB | Delivered | **Yes** |
| `claude/trusting-knuth-obpnmt` | B2 concept car (done), B3 wrapped STL to CAD (WIP) | 2026-10-20 to 11-09 | 55 | 123 MB | B2 delivered, B3 unfinished | **Yes** |

Lineage facts checked with `git merge-base`:

- `rail-fix` is an ancestor of both `sharp-carson` and `best-model`. It has nothing unique.
- `sharp-carson` = `rail-fix` + commit `3693df9` (P262 rail rebuild). That commit is **not** in `best-model`.
- `cv-shape-consolidation`, `magical-hopper` and `trusting-knuth` are independent of everything else.
- Every branch forks directly from `main` at `878b178`.

## 3. Workstream A: FM-300 gun-drone STEP cleanup

Context: the input was a STEP export of a rifle ("소총" + part number in the original names, so `P223` = part 소총223) mounted on an FM-300 quadcopter. Most parts arrived as open shells, fragments, or merged junk. The goal was valid closed solids with original names, colours and placements kept, then one assembly of the whole drone.

### 3.1 Gun body: `claude/best-model-cad-file-k6jc8m`

Deliverables, all under `output/`:

| File | Size | What it is |
|---|---|---|
| `Gun_full_assembly.step` | 49 MB | Final drone: gun + gun structure + body with handles + handles + 4 motors at the original FM-300 positions. Single root `Gun_drone_full_assembly`, five sub-assemblies. 188 parts, 307 solids, all valid. Motor geometry copied byte-identical at STEP level because OCCT re-writing corrupts two of its faces. |
| `Gun_solids_v6_grouped.step` | 25 MB | Final gun alone: 12 sub-assemblies, 39 parts, all valid closed solids. Written without redundant pcurves (47.6 MB down to 26.3 MB). |
| `Gun_fused_occt.step` | 24 MB | Experiment: OCCT boolean fuse of all 39 parts. Result was 8 solids, not 1. The report is only in the chat session, not in git. |
| `parts/*.step` | 22 files | Each repaired part exported alone, prefixed by sub-assembly number (01 muzzle through 12 bolt carrier). |
| `rail_*.step`, `Gun_solids_v6_rail_*.step`, `Gun_solids_v6_puzzle.step` | | Intermediate stages of the rail repair and fragment reassembly. Historic, safe to ignore. |
| `*_compare.png`, `p244_*.png`, `shells_closed.png`, `magazine_reconstruction_plan.png` | | Before/after renders and plan drawings used for review. |
| `input/FM-300 [비행중].STEP` | 42 MB | The original FM-300 drone STEP ("in flight" configuration). Source for motor transforms. |

Main repair steps, in order (one commit each, 2026-10-06 to 10-08): rail ribs restored and rail closed, window pattern mirrored to the -x side, scattered fragments reassembled by edge matching, parts grouped into 12 sub-assemblies, muzzle and barrel exported as single solids, P213/P110/P111 merges, P259 grip and P246 closed, bolt carrier group merged into P214, magazine P256 rebuilt as a filled solid, side housing P596 rebuilt hollow, rear sight (21 parts) merged, upper receiver P223 closed (44 holes), lower receiver P244 closed and reworked (diagonal tower cut matching P223, lug pocket, clean bore, flush walls), full assembly built, motors placed.

Known limits and open points:

- The fuse experiment (`Gun_fused_occt.step`) did not reach one solid. Whether a single-solid gun is still wanted is a question for whoever owns the downstream use.
- `tools/cad/` holds 277 one-off OCP scripts. They are session scratch, not a library: many `exec()` fragments of each other, read from a `work/` directory that was never committed, and one references an upload path (`/root/.claude/uploads/.../a026cb78-Gun_solids_v6.step`, the original gun STEP). The original gun STEP itself is **not** in git; only its repaired descendants are. `work/addin/{motor,handle,gunstruct}.step` used for the full assembly are also absent.
- The most useful scripts to know: `fuse_all.py` (fuzzy fuse of `work/gunp/*.brep`), `assemble*.py` (XCAF assembly edits keeping names/colours/locations), `final_check.py` and `verify_v12.py` (validity checks), `verify_motors.py` (motor placement vs original), `close_by_surface.py` / `heal_test.py` / `autoclose.py` (shell closing).

### 3.2 Gun mount structure: `claude/cv-shape-consolidation-6n8qou`

Self-documented in `cad/README.md`. Five healing passes on the "Gun structure" (scope/gimbal structure) STEP; each `cad/Gun_structure_cleanup_passN.step` is regenerated from the previous one with `cad/scripts/build_passN.py <in> <out>`.

- Pass 1 is the input (committed, 9.4 MB).
- Pass 2: linear rail merged into one solid, part 270 closed.
- Pass 3: part 012 hole pattern rebuilt, camera box 272+273 hollow, contents simplified.
- Pass 4: every part closed, 34 parts all valid closed solids.
- Pass 5 (final, 3.4 MB): camera box attached to slider 097 by a 2 mm `CAMERA_MOUNT` collar bridging a 3 mm gap.

Reusable scripts here are cleaner than in 3.1: `asm_edit.py` (assembly editing), `heal.py` (close open shells with flat faces), `step_io.py`, `geo*.py` part rebuilds.

Open question: this structure was later merged into `Gun_full_assembly.step` on the other branch via an uncommitted `work/addin/gunstruct.step`. Confirm which pass that was (likely pass 5, same date).

### 3.3 Superseded branches: `rail-fix`, `sharp-carson-icb8hf`

`rail-fix` can be deleted; every commit is in `best-model` and `sharp-carson`.

`sharp-carson` adds one commit: `output/P262_rail_fixed.step` (3.4 MB) and a preview PNG. The commit message is the only spec of that geometry: handguard z -215 to 66.93, bottom open at y -277.9, Picatinny strip underside y -230.7, window pattern mirrored, checked 1 solid / 0 free edges / 0 self-intersections / 1.34 mm gas clearance. `best-model` instead carries a "new rail" from the same day (commit `4ab77cf`).

Those two files and the commit message are preserved in `salvage/` on this handover branch, so both branches are safe to delete. Deletion was attempted on 2026-12-29 but the session could not push ref deletions; run from a machine with write access:

```bash
git push origin --delete claude/rail-fix claude/sharp-carson-icb8hf
```

## 4. Workstream B: car body CAD

### 4.1 Luxury saloon and GLB refinement: `claude/magical-hopper-xh4vfd`

Folder `car_model/`.

| File | What it is |
|---|---|
| `luxury_saloon_mm.step` / `luxury_saloon_m.step` | Saloon body built from a blueprint with cadquery, mm and m versions. Built by `car.py` + `export.py`. |
| `luxury_saloon_mm.stl`, `luxury_saloon_body_mm.stl` | Watertight STL exports (`remesh.py`). |
| `comparison.png`, `overlay_front_rear.png`, `preview.png` | Concept-vs-CAD check sheets (`compare.py`, `overlay.py`, `render2.py`). |
| `glb_conversion/sample_raw.stl`, `sample_mm.stl` | Straight conversion of an uploaded AI-generated GLB car (`glb2stl.py`). |
| `glb_refined/glb_refined.stl` (66 MB), `glb_refined_body.stl` (64 MB) | The GLB cleaned into a single closed body: hull from depth maps, Taubin smoothing, decimation, pit filling, grille-to-hood arc blend, flat underside at 190 mm, squared rear, mirrors, tail lamps. `rebuild.sh` is the pipeline, `verify.py` / `closeups.py` / `review.py` the checks. |

Not in git: the blueprint image and the source `.glb`. `rebuild.sh` hard-codes a scratchpad path and a `venv/`; fix both before running.

### 4.2 Concept car from a 2D sheet: `claude/trusting-knuth-obpnmt`, folder `car/`

Delivered. `car/README.md` documents it: `concept_car.step` is a coloured AP214 assembly in mm, length 4500 mm as the scale anchor, 14 named parts, 9 valid solids on re-import. Rebuild is `python3 build_car.py && python3 export_step.py concept_car.step`, check with `overlay.py` against the sheet. `IMPROVEMENT_PLAN.md` records the smoothness pass: 5 of 6 items done. Item 4 (rounded ends) failed because every end fillet produced an invalid solid, and only 14 of 58 cut edges could be filleted. The concept sheet image is not in git; `body.py` holds the traced keyframes in sheet pixels, so the model still rebuilds without it.

### 4.3 Wrapped STL to CAD: same branch, folder `car_stl/` (UNFINISHED)

This is the one piece of live, incomplete work. Goal: turn `car_wrapped.stl` (closed surface-wrap mesh, 44,802 triangles, mm) into a proper B-rep car with real panel layout. `car_stl/README.md` only covers stage 1; the commit log carries the rest.

Progress, 2026-11-05 to 11-09:

1. Stage 1 done: wheels, floor plane and wheel-region volumes measured and modelled (`stage1_wheels_floor.step`, `parts.json`).
2. Stage 2 done: exact CAD faces for floors, wheel wells, slot walls (`stage2_half_done_faces.step`, `done_faces.brep`).
3. Stage 3 first attempt: half body as 42 fitted B-spline height-field patches (`half_car.step`, 20 MB, `patches_all.brep`). Judged too wavy, so the approach changed.
4. Curve-first approach: curated design curves, then underside wire network (v1 to v6), then a real-world panel layout (hood, canopy, side glass, fenders, body side, sill, quarters, fascia, tail panel, floor) iterated v1 to v6 with a straight centre seam on y = 0.
5. Connected panel border network (`panel_network_v1.step/json`: 56 shared nodes, 87 borders).
6. One filled face per panel with `tools/panel_surfaces.py`, v1 to v3. Latest state is `panel_faces_v3.brep` + `panel_faces_v3_report.json`.

Where it stopped (tip commit `bff2054`, 2026-11-09):

| Measure | Value |
|---|---|
| Panel faces | 36 valid |
| Wheel well fills | 2 failed |
| Half car sewn (`tools/sew_car.py`) | 3 shells, 40 open edges |
| Worst deviation p90 (floor #1) | 18 mm |

So the half car does not yet close into a solid, and the full car has not been mirrored and sewn. Next steps the log implies: fix the two wheel-well fills, close the 40 open edges (likely mismatched border curves between neighbouring panels), then mirror across y = 0 and make a solid.

Also note: `tools/panels_*.py` variants exist because several layout strategies were tried; one underside script was explicitly "not adopted; pending user direction" (commit `3c15288`). The input `car_wrapped.stl` is **not** in git; `body_with_wells.stl` (1.9 MB) is a derived mesh. Scripts hard-code `sys.path.insert(0, "/home/user/Sultanidinov-Sultan_CV/car")` because they import helpers from the concept-car folder.

## 5. Environment to reproduce anything

All code is Python against OpenCascade via `cadquery-ocp` (OCP bindings). Nothing is packaged; there is no requirements file. Union of imports across branches:

```bash
pip install cadquery-ocp==7.8.1.1 cadquery numpy scipy matplotlib pillow trimesh scikit-image shapely networkx
```

Practical notes:

- Scripts expect to run from their own folder and write to `work/` or `out/` (both gitignored or never committed).
- Several scripts contain absolute paths from the original cloud sessions (`/home/user/Sultanidinov-Sultan_CV/...`, `/tmp/claude-0/.../scratchpad`, `/root/.claude/uploads/...`). Grep for them before running.
- STEP round-trips through OCCT can break specific faces (seen on the motor); the full-assembly build worked around it by merging at the text level.
- Every commit from the sessions ends with a `Claude-Session:` link. Those chats hold the narrative reports (for example the fuse report) and are only visible to the account that ran them. Export anything needed from them before access is lost.

## 6. Files that exist only outside git

| Missing input | Needed by | Where it came from |
|---|---|---|
| Original gun STEP (`Gun_solids_v6.step`) | A1 scripts | Chat upload |
| `work/` intermediates incl. `work/addin/{motor,handle,gunstruct}.step` | A1 assembly rebuild | Session scratch |
| Blueprint image, source `.glb` | B1 | Chat upload |
| Concept sheet image | B2 overlay check | Chat upload (model still rebuilds from traced keyframes) |
| `car_wrapped.stl` | B3, the unfinished work | Chat upload |

If a successor is expected to continue B3 or redo A1, these must be handed over separately.

## 7. Recommended housekeeping (not done, your call)

1. Delete `claude/rail-fix` and `claude/sharp-carson-icb8hf` (approved; command in 3.3). Their only unique content is in `salvage/`.
2. Rename the four kept branches to something descriptive, or move the whole CAD history to a dedicated repository. A CV repo with a 475 MB pack is awkward for everyone.
3. Large binaries (STEP/STL up to 66 MB each) are plain git blobs. If the work continues, move them to Git LFS or an artifact store.
4. Add the missing inputs from section 6, or a note on where they live.
5. Export the fuse report and any other session-only findings into `output/NOTES.md` on `best-model`.
