# Bug: C3 check invents a `guide_id`-prefix grouping rule that the spec does not define

## Summary

The `validate_grna_file.py` check internally labeled **C3** (`intended_target_start`)
raises a spurious **error**: it groups guides by `guide_id` *prefix* (stripping a
trailing `_N`) and then requires every guide's `intended_target_start`/`end`
window to span the union of **all** guides sharing that prefix. The IGVF
Per-Guide Metadata format spec
(`input/FINAL_FINAL_Format_for_Per_Guide_Metadata_Finalized_11_26_25.pdf`)
imposes no such rule. The check produces large numbers of false-positive errors
on conformant files.

## What the spec actually says

- **`guide_id`**: "string = unique name of the guide." The spec assigns **no**
  grouping semantics to a `_N` suffix or to any prefix structure. A `guide_id`
  is just a unique identifier.
- **`intended_target_name`**: "name of target element, **which can be used to
  group guides for aggregated element-level analysis**." This — not `guide_id` —
  is the spec's designated grouping field.
- **`intended_target_start` / `intended_target_end`**: "base start/end position
  of **target element**." For CRISPRa/i/KO the coordinates "should reference the
  targeted element"; for base/prime editing they "should reference the targeted
  edit." They are the coordinates of the element, not a bounding box over every
  guide that happens to share a name prefix.

Nothing in the spec states that guides sharing a `guide_id` prefix form a group,
nor that `intended_target` coordinates must span all such guides.

## How it manifests

On `output/IGVFFI0580WJFK.tsv.gz` the check reports:

```
✗ 14,715 targeting rows have intended_target coords that do not span all guides
  in their guide-prefix group — 1 groups affected
  (likely per-guide assignment instead of per-group); e.g. ['WTC11_Random_Screen_Crop']
```

The data is in fact **correct** per spec. Because all guides are named
`WTC11_Random_Screen_Crop_<N>`, stripping the trailing `_N` collapses **15,391
guides** into a single fictional "group":

- the "group" spans **16 chromosomes** (`chr1`…`chrX`),
- contains **997 distinct `intended_target_name`** values (997 real target elements),
- and ranges from `guide_start ≈ 2.39 Mb` to `guide_end ≈ 218 Mb`.

The check then demands that every guide's target window span from chr1:2.39 Mb to
218 Mb — which is biologically nonsensical. Inspecting the rows shows each guide
is correctly contained in its **own** element window and correctly grouped via
`intended_target_name`:

```
guide_id                    intended_target_name      guide_chr  guide_start  itt_start  itt_end
WTC11_Random_Screen_Crop_1  chr1:198423763-198424064  chr1       198423773    198423763  198424064
WTC11_Random_Screen_Crop_2  chr1:198423763-198424064  chr1       198423786    198423763  198424064
```

The same false positive appears on other files (e.g. an earlier run flagged
37,923 rows across "2 groups" for the identical reason).

## Root cause

`validate_df()` derived a group key with
`guide_id.str.replace(r"_\d+$", "", regex=True)` and flagged any row whose target
window did not cover `min(guide_start)..max(guide_end)` over that key. Both the
grouping key and the spanning requirement are inventions not grounded in the spec.

## Fix

Remove the C3 check and its tests. Per-row coordinate containment (each guide
sitting within its own `intended_target` window) remains covered by **C2**, which
*is* a reasonable interpretation of the per-row coordinate fields. Element-level
grouping, where needed, should key off `intended_target_name` as the spec
specifies — not a `guide_id` prefix.

## Verification

- `output/IGVFFI0580WJFK.tsv.gz` no longer reports the 14,715-row "span all
  guides" error; remaining reported issues are unrelated and unaffected.
- Test suite updated: the two C3 tests asserting the prefix-grouping behavior are
  replaced by `test_no_guide_prefix_grouping_check`, which asserts that prefix-sharing
  guides targeting different elements are **not** flagged.
