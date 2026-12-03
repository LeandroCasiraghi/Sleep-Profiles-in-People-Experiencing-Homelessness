# Data dictionary

All files are UTF-8 CSV with a header row. Empty cells are missing values.

## `data/participants.csv` (102 rows)

| Column | Description |
|---|---|
| `participant_id` | Random participant identifier (`P001`…). Unrelated to the original study codes. |
| `group` | Housed, Overnight Shelter, Continuous-Occupancy Shelter, Tent, or Tiny House. Constant per participant. |
| `age` | Age in whole years (rounded). Missing for one participant. |

## `data/sleep_episodes.csv` (2,620 rows)

| Column | Description |
|---|---|
| `participant_id` | See above. |
| `season` | `Summer` or `Winter` (see the note on season labels in the README). |
| `interval_type` | Actiware interval type: `SLEEP`, `DIARY` or `REST`. |
| `onset` | Start of the sleep episode, local clock time, `YYYY-MM-DD HH:MM:SS`. |
| `offset` | End of the sleep episode, same format. |

## `data/sleepless_nights.csv` (109 rows)

| Column | Description |
|---|---|
| `participant_id`, `season` | Participant and season. |
| `n_sleepless_nights` | Number of nights with no sleep detected by actigraphy or reported in the diary while the watch was worn. |

## `data/locomotor_activity_metrics.csv` (93 rows)

Non-parametric rest–activity metrics (`nparACT` R package, 1-min epochs), averaged over the participant's uninterrupted segments of ≥7 days within a season.

| Column | Description |
|---|---|
| `participant_id`, `season` | Participant and season. |
| `IS` | Interdaily stability (0–1). |
| `IV` | Intradaily variability. |
| `RA` | Relative amplitude (0–1), (M10 − L5) / (M10 + L5). |
| `L5` | Mean activity (counts/min) during the least active 5 consecutive hours. |
| `M10` | Mean activity (counts/min) during the most active 10 consecutive hours. |
| `n_segments` | Number of segments averaged (1–3). |
