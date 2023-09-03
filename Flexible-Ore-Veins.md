WorldgenFlexiblifier reimplements the vanilla ore vein generation (used for large copper and iron veins in vanilla) in a flexible fashion, as a feature type. To use, you'll need a new configured feature of the `worldgenflexiblifier:ore_vein` feature type. This feature takes a config with the following fields:

* `vein_toggle`: a density function that determines where the ore vein occurs. Compare to the `vein_toggle` field in vanilla noise settings for ore veins; different veins should use different noise sources for this function, as otherwise they will occur in the same locations.
* `vein_gap` and `vein_ridged`: density functions that control the vein shape. Compare to the `vein_gap` and `vein_ridged` fields in vanilla noise settings for ore veins.
* `placement`: determines ore vein placement. Has the following fields:
  * `min_y`: the minimum y value this vein occurs at.
  * `max_y`: the maximum y value this vein occurs at.
  * `veininess_threshold`: (optional; defaults to 0.4) the threshold, for the vein toggle, above which a vein is present.
  * `edge_roundoff_begin`: (optional; defaults to 20) how close to the minimum or maximim y values should a smooth rounding off of veininess occur.
  * `max_edge_roundoff`: (optional; defaults to 0.2) the maximum amount of rounding off near the edges to do to the veininess.
  * `min_richness`: (optional; defaults to 0.1) the minimum amount of "richness" of the vein (how much of it is not filler).
  * `max_richness`: (optional; defaults to 0.3) the maximum amound of "richness" of the vein (how much of it is not filler).
  * `max_richness_threshold` (optional; defaults to 0.6) the veininess above which the vein should have its max richness.
  * `skip_ore_if_below` (optional; defaults to -0.3) if the noise from `vein_gap` is below this value, no ore should be filled in the vein.
* `material` determines the vein contents. Has the following fields:
  * `filler` a block or block state representing the filler material for the vein.
  * `blocks` a list of blocks to include in the vein, alongside weights. Each entry has the following fields:
    * `data`: a block or block state to include in the vein.
    * `weight`: an integer weight representing how common the block is in the vein, relative to other blocks.
* `replace`: a tag holding which blocks the vein can replace during world generation.