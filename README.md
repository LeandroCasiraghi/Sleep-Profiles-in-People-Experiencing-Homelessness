# Sleep and rest–activity rhythms in people experiencing homelessness: minimal open dataset

Minimal, de-identified data accompanying:

> Rice A\*, Casiraghi LP\*, Rodríguez Ferrante G, Kahn JW, Gildee C, Almquist ZW, Hagopian A, Martin MA, de la Iglesia HO.
> *Actigraphy-Based Objective Sleep Profiles in People Experiencing Homelessness Under Different Conditions and Seasons.*
> (\*equal contribution)

Wrist actigraphy (Actiwatch Spectrum Plus) was recorded in summer (September–October) and winter (January–March) in adults living in four types of unhoused communities in Seattle, WA (Overnight Shelter, Continuous-Occupancy Shelter, Tent, Tiny House) and in a Housed comparison group.

This repository contains the data needed to reproduce the group means and the main statistical comparisons for **sleep timing and duration, night-to-night variability, sleepless nights, and non-parametric locomotor activity rhythms (IS, IV, RA, L5)**.

## Contents

```
data/
  participants.csv                 one row per participant: group and age
  sleep_episodes.csv               one row per sleep episode: onset and offset
  sleepless_nights.csv             number of nights without sleep, per participant and season
  locomotor_activity_metrics.csv   IS, IV, RA, L5, M10 per participant and season
DATA_DICTIONARY.md                 column-by-column description
```

## Privacy and what is *not* included

- Participants are identified only by random IDs (`P001`, `P002`, …) that have no relation to the original study codes.
- Gender and ethnicity are **not** included. Age is given in whole years.
- Dates and times are exact local clock times (Pacific time, no time-zone information).
- **Raw actigraphy (activity counts and light exposure at 1-min or 30-min resolution) is not included** because of its size and its re-identification risk. This means that the following analyses of the paper (light-exposure timing, 24-h activity profiles, and the questionnaire-based comparisons) cannot be reproduced from this repository. **Researchers interested in the raw data are welcome to contact the corresponding author** (Horacio O. de la Iglesia, horaciod@uw.edu).
- The **Sleep Regularity Index (SRI)** is not provided. It can be computed from `sleep_episodes.csv` with the method described in the paper or any other regularity metric of your choice.

## Data overview

| | Summer | Winter |
|---|---|---|
| Participants with sleep episodes | 47 | 61 |
| Participants with locomotor activity metrics | 45 | 48 |

There are 102 unique participants, 7 of whom were recorded in both seasons. Participant-seasons are the unit of analysis: all models use one value per participant per season. Sleep episodes are the 2,620 episodes retained after the exclusions described in the paper's Methods (software-detected episodes discrepant from diaries by more than 3 h, nights spent away from the community site, and participants with fewer than 14 nights recorded).

## Notes on the data

- `interval_type` is the Actiware interval type: 2,569 `SLEEP`, 42 `DIARY` (intervals defined from sleep-diary entries) and 9 `REST` episodes. All are included in the analyses of the paper.
- Sleep timing variables can be derived from `onset` and `offset`: clock times are expressed in hours relative to midnight (22:30 = −1.5), and the duration of an episode is `offset − onset`. Midsleep is the midpoint of the episode.
- A *sleepless night* is a night with no sleep detected by actigraphy or reported in the diary while the watch was worn (see the paper's Methods). When average sleep per day is computed including sleepless nights, they count as 0 h.
- `sleepless_nights.csv` contains a row for every participant-season with sleep episodes (0 where no sleepless night was recorded) plus one additional row for a participant-season whose 7 sleepless nights have no accompanying sleep episodes under that season label (`P045`, Tent, Summer). These nights are included in the night-level comparison (Table 2 of the paper) but, having no episodes in that season, not in the participant-level comparison.
- The season label of `sleep_episodes.csv` follows the paper's analysis. For one Tent participant (the same one mentioned in the previous note) all episodes (recorded in September–October) are labelled Winter.
- `locomotor_activity_metrics.csv` contains the mean over each participant-season's uninterrupted ≥7-day segments (`n_segments`) of IS, IV, RA, L5 and M10 computed with the `nparACT` R package on 1-min epochs, as described in the Methods.

## License and citation

These data are released under the [Creative Commons Attribution-NonCommercial 4.0 International license (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) (full text in `LICENSE`). You are free to share and adapt them for **non-commercial** purposes, provided that you **cite the paper**:

> Rice A, Casiraghi LP, Rodríguez Ferrante G, Kahn JW, Gildee C, Almquist ZW, Hagopian A, Martin MA, de la Iglesia HO. Actigraphy-Based Objective Sleep Profiles in People Experiencing Homelessness Under Different Conditions and Seasons. *[Journal, year, DOI]*

Do not attempt to identify participants or to link these data with other sources for that purpose.
