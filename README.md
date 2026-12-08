# Gramps Go Fish: remote config

Numbers the game reads at start, laid over the ones in the build. Edit `v1/config.json` on `main`; the workflow publishes it with its SHA-256 in a minute or two, and GitHub's cache may hold the old one for about ten more. A phone downloads it at its next start or resume and uses it from the start after that.

Write only what should differ from the build:

```json
{
	"version": 1,
	"economy": { "sell_mult": 1.1 },
	"fight": { "snap_s": 1.8 }
}
```

One value out of its limits makes the game ignore the whole file and keep the one it has. To go back to the build's numbers, leave only `"version": 1`.

The limits follow the build's own numbers, as of 2026-12-08:

| Section | Key | In the build | Least | Most |
|---|---|---|---|---|
| economy | size_mult | [0.7, 1.6] | [0.233, 0.533] | [2.1, 4.8] |
| economy | star_mult | [1.0, 1.25, 1.6] | [0.333, 0.417, 0.533] | [3.0, 3.75, 4.8] |
| economy | sell_mult | 1.0 | 0.333 | 3.0 |
| economy | market_bonus | 1.0 | 0.333 | 3.0 |
| economy | spare_lure_coins | 40 | 13.333 | 120.0 |
| letters | coins | [80, 150, 250] | [26.667, 50.0, 83.333] | [240.0, 450.0, 750.0] |
| letters | xp | [40, 100, 160] | [13.333, 33.333, 53.333] | [120.0, 300.0, 480.0] |
| letters | hard_bait_chance | 0.35 | 0.117 | 1.0 |
| letters | errand_coins | 120 | 40.0 | 360.0 |
| letters | errand_xp | 60 | 20.0 | 180.0 |
| letters | hint_chance | 0.35 | 0.117 | 1.0 |
| levels | star_mult | [1.0, 1.25, 1.6] | [0.333, 0.417, 0.533] | [3.0, 3.75, 4.8] |
| levels | new_species_mult | 2.0 | 0.667 | 6.0 |
| levels | coins_base | 40 | 13.333 | 120.0 |
| levels | coins_per_level | 20 | 6.667 | 60.0 |
| levels | bait_counts | [3, 4, 5] | [1.0, 1.333, 1.667] | [9.0, 12.0, 15.0] |
| levels | material_counts | [3, 2, 1] | [1.0, 0.667, 0.333] | [9.0, 6.0, 3.0] |
| overnight | second_fish | 0.6 | 0.2 | 1.0 |
| overnight | trap_more | [0.8, 0.45] | [0.267, 0.15] | [1.0, 1.0] |
| welcome | coins | 200 | 66.667 | 600.0 |
| catch | rarity_share | [60.0, 25.0, 11.0, 3.5] | [20.0, 8.333, 3.667, 1.167] | [180.0, 75.0, 33.0, 10.5] |
| catch | pity_after_casts | 25 | 8.333 | 75.0 |
| catch | pity_step | 0.15 | 0.05 | 0.45 |
| catch | find_chance | 0.34 | 0.113 | 1.0 |
| reveal | two_stars_at | 0.4 | 0.267 | 0.6 |
| reveal | three_stars_at | 0.75 | 0.5 | 1.0 |
| reveal | release_xp_share | 0.5 | 0.333 | 0.75 |
| fish | notice_chance | 0.24 | 0.16 | 0.36 |
| fish | notice_m | 6.0 | 4.0 | 9.0 |
| fish | nibble_wait_s | [0.35, 0.75] | [0.233, 0.5] | [0.525, 1.125] |
| fish | hook_window_s | 1.5 | 1.0 | 2.25 |
| fish | skittish_hook_window_s | 0.5 | 0.333 | 0.75 |
| fish | solid_hook_s | 0.5 | 0.333 | 0.75 |
| fish | wary_s | 8.0 | 5.333 | 12.0 |
| fight | load_per_s | 0.27 | 0.18 | 0.405 |
| fight | pull_load_per_s | 0.45 | 0.3 | 0.675 |
| fight | anchor_load_per_s | 0.3 | 0.2 | 0.45 |
| fight | fall_per_s | 0.5 | 0.333 | 0.75 |
| fight | slip_tension | 0.3 | 0.2 | 0.45 |
| fight | solid_ease | 0.85 | 0.567 | 1.0 |
| fight | telegraph_s | 0.4 | 0.267 | 0.6 |
| fight | band_center | 0.57 | 0.38 | 0.855 |
| fight | band_width | 0.3 | 0.2 | 0.45 |
| fight | tired_pull | 0.5 | 0.333 | 0.75 |
| fight | tire_mult | 1.0 | 0.667 | 1.5 |
| fight | spent_reel_mult | 1.6 | 1.067 | 2.4 |
| fight | relaxed_band_width | 0.42 | 0.28 | 0.63 |
| fight | phase_rest_s | 2.5 | 1.667 | 3.75 |
| fight | phase_rest_pull | 0.25 | 0.167 | 0.375 |
| fight | snap_s | 1.5 | 1.0 | 2.25 |
| fight | red_recover | 0.75 | 0.5 | 1.125 |
