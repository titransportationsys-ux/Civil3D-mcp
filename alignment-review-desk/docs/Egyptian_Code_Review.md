# Egyptian Code 104-2020, Part 2: review list

**Status: in use, NEEDS REVIEW.** On 13 Dec 2026 T&I asked for the Egyptian code to be treated as ready and used, with a note that it needs review. Everything below was read from the verbatim Arabic transcript of the code (277 pages, [Claude Docs](https://claude.ai/artifact/H9ZCRBaBZca2BnHQLYj5JP)), not from the printed book. A T&I engineer must check each item, then set `status: signed` in `rulebooks/egypt/code.yaml`.

## What was read

| Item | File | Source in the code |
|---|---|---|
| 115 sign numbers: 112 named from the code, 3 from the T&I sheet only (302+329, 326, 439) | `rulebooks/egypt/devices.csv` | Chapter 5 (pages 12-5 to 44-5) |
| 25 pavement markings (601 to 662) | `rulebooks/egypt/markings.csv` | Chapter 6 (pages 1-6 to 16-6) |
| Sign sizes by speed | `tables/sign_sizes.csv` | Table 5-2 |
| Advance warning distances | `tables/advance_placement.csv` | Table 5-6 |
| Side-road sign distances | `tables/side_road_distance.csv` | Table 5-7 |
| Chevron spacing by radius, chevron board sizes | `tables/chevron_spacing.csv`, `chevron_sizes.csv` | Tables 5-8, 5-9 |
| Lateral and vertical placement | `tables/lateral_vertical.csv`, `mounting.csv` | Table 5-4, Figure 5-1, Section 5-1-7-1 |
| Spacing between signs | `tables/sign_spacing.csv` | Section 5-1-7-3 |
| Side, angle, clearances, STOP / give-way offsets | `code.yaml` | Sections 5-1-7, 5-2-2 |

## Decided

| Date | Decision (T&I) | Result |
|---|---|---|
| 13 Dec 2026 | W1-8 chevron right / left = TI-454 / TI-455 (Egyptian single chevron 454 / 455) | Block map and master list updated; approved |
| 13 Dec 2026 | W1-6 large arrow right / left: no T&I block and no Egyptian equivalent | W1-6 draws the engine symbol; TI-456 / TI-457 (Egyptian chevron board) have no MUTCD link |
| 13 Dec 2026 | W1-1 turn right and W1-2 curve right = TI-412 (Egyptian 412, single bend right); W1-1 turn left and W1-2 curve left = TI-413 (Egyptian 413, single bend left). W1-1 is marked check, W1-2 same | Template bend blocks renamed to match the code: the right-bend block (was TI-413) is now TI-412, the left-bend block (was TI-412 L) is now TI-413. Block map and master list updated; approved |
| 13 Dec 2026 | Merging: W4-1 R / L (main road, traffic joins from the right / left) = TI-410 R / TI-410 L (Egyptian 410, right / left figure); W4-5 R / L (entering road, main road on its left / right) = TI-411 R / TI-411 L (Egyptian 411, right / left figure) | Block map and master list updated; approved. TI-410 L added to the template as a mirror copy of TI-410 R (a T&I drafter to check it). The engine places W4-5 on the entering road (2C.45-02/05) |
| 13 Dec 2026 | Side roads: W2-2 side road on the left = TI-402 (Egyptian 402), on the right = TI-405 (Egyptian 405); W2-7 offset side roads, first right then left = TI-404 (Egyptian 404), first left then right = TI-406 (Egyptian 406); W2-1 = TI-401 (401) and W2-4 = TI-403 (403) confirmed | Block map and master list updated; approved. The engine does not place W2-7 yet. The catalogue notes for 404 and 406 were read the wrong way round and are corrected (the lower arm on the sign is the nearer side road) |
| 15 Dec 2026 | Double bends: W1-3 reverse turn, W1-4 reverse curve and W1-5 winding road with the first bend left = TI-414 (Egyptian 414), first bend right = TI-415 (Egyptian 415). W7-1 hill: no T&I block and no Egyptian equivalent. Road narrows: W4-2 right lane ends = TI-421 (Egyptian 421), left lane ends = TI-422 (Egyptian 422); W4-8 single lane transition = TI-423 (Egyptian 423). End of dual carriageway: W6-2 and W6-1 = TI-424 (Egyptian 424); W6-3 = TI-416 (416), used with 424 (5-3-6, Figure 5-7); W6-1 confirmed by T&I later the same day | Block map and master list updated; approved. The three conflicting links are closed: W5-1 road narrows and W7-1 hill now draw the engine symbol. W1-5 now carries left / right (MUTCD 2A.09-02 allows mirror images); the engine does not place W1-5. The engine does not know which lane ends, so W4-2 draws the engine symbol until the side is set. TI-423 is a new template block built from TI-421 and TI-422, and TI-422 was given the red border fill it lacked (copied from TI-421); a T&I drafter to check both |
| 15 Dec 2026 | Road narrows: W5-1 = TI-423 (Egyptian 423), like W4-8. TI-424 red border | Block map and master list updated (M0059); approved. W5-1 is the ROAD NARROWS word sign, drawn with the 423 symbol (as W17-1 SPEED HUMP uses the speed hump symbol), so W5-1 no longer draws the engine symbol. TI-424 was given the red border fill it lacked, copied from TI-416 (same triangle); a T&I drafter to check it |
| 13 Dec 2026 | Old bend links removed: W1-1 right to TI-410 R, W1-2 to TI-411 R / L (these are merging signs), W1-3 to TI-412 L and W1-4 to TI-413 | W1-3 and W1-4 draw the engine symbol until the double-bend decision; TI-410 R and TI-411 R / L have no MUTCD link until the merging decision |

## Conflicts with the T&I block map

None open. The last three (TI-414 linked as winding road, TI-415 as steep descent, TI-424 as road narrows; the code gives these numbers double bend first left, double bend first right and end of dual carriageway) were decided on 15 Dec 2026 (see Decided).

Still to check: the new TI-423 block (road narrows on both sides, Egyptian 423, linked to W4-8 and W5-1) and the red border fills added to TI-422 (from TI-421) and TI-424 (from TI-416), all built on 15 Dec 2026 from T&I's own blocks, by a T&I drafter. W6-1 to TI-424 was confirmed by T&I on 15 Dec 2026 (W6-1 and W6-2 both use 424, with 416). Figure 5-7 (viewed 15 Dec 2026, needs review): 424 on both sides (right edge and median) 50-300 m before the end of the median, plus a second 424 further back where the speed is above 80 km/h (the figure gives no distance for it); 416 at the end of the median (on the median nose and at the right edge) and at the right edge where the transition ends; use it when writing the Egyptian placement rules.

Matches confirmed by the code: 301 STOP, 302 give way, 342 speed limit, 346 no right turn, 347 no left turn, 348 no U-turn, 401 crossroads, 402 / 405 side road from the left / right, 403 T-junction, 404 / 406 staggered side roads, 414 / 415 double bend first left / right, 416 two-way traffic, 421 / 422 road narrows from the right / left, 424 end of dual carriageway.

The T&I blocks themselves are drawn as the code draws these numbers (rendered from `styles/ti_details/template.dxf` and compared with the code figures, 13 Dec 2026): the errors are in the MUTCD links of the block map, not in the blocks. The one exception (the block named TI-413 drew a right bend, TI-412 L the left bend) was fixed on 13 Dec 2026 by renaming the two blocks: TI-412 now bends right and TI-413 bends left, as in the code. A side-by-side sheet (T&I block, MUTCD sign, code figure) was reviewed with T&I on 13 Dec 2026.

## Questions in the transcript itself

1. **Table 5-6:** from 50 km/h up, the condition (B) "stop" distance is smaller than the "slow to 10 km/h" distance in every row (50 km/h: stop 30 m, slow to 10 km/h 50 m). Check the column order against the printed table.
2. **Section 5-2-2-1:** the stop line is printed as "٠٠١"; it is probably marking 601.
3. **Sign 327/328:** the figure labels both keep-left and keep-right as 327; the heading says 327-328.
4. **Marking 662** is given for both the box junction (6-4-7) and the mini-roundabout (6-4-8).
5. **Variants shown only in figures** (direction or symbol not in the text, figure not yet viewed): 305/306, 322/323, 324/325, 426/446, 433/447, 441-443, 209-212, 213-223, 615-618.
6. **Not in the transcript:** T&I sheet numbers 302+329, 326 and 439.
7. **Open T&I item now covered by the code:** lane arrows 615-618, warning arrow 619 and warning line 614 (chapter 6) answer the "chevron and arrow pavement markings" item, once reviewed.
8. **Section 5-3-2 and Table 5-7:** the text says signs 405 and 406 are used only where non-aligned side roads are closer than Table 5-7. 405 is a single side road; the staggered signs are 404 and 406, so this may be a misprint. Kept as the code words it; check against the printed code.

## Not yet done

- Placement rules for the engine (`rulebooks/egypt/rules.yaml`): needed before the engine can design to this code.
- Guide sign design (5-5), supports and foundations (5-6), chapters 7 to 9.
