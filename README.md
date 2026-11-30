# How Did Emma Change My Headphone Habits?

**DSA210 term project, Sabancı University, Fall 2026.**

On 5 May 2023 our dog Emma joined the family. My mom walks her in the mornings and I walk her in the evenings, always with music in my ears. My iPhone has been measuring how loud my headphones play since September 2020. I want to see whether Emma actually changed how loud and how long I listen to music.

## Data

- **Apple Health export from my iPhone** (since September 2020)
  - Headphone audio levels (dBA, with start and end time and the headphone model). I used AirPods and switched to AirPods Max a few months ago. Both are Apple headphones, so the levels are measured, not estimated.
  - Step count, used to find my evening walks with Emma.
- **Emma's timeline**: her arrival date (5 May 2023) and her age, used to split the data into puppy, young and adult phases.
- **My vacation dates**: periods after May 2023 when I was away and Emma was not with me.
- **Sabancı University academic calendar** : to mark exam weeks, when I usually skip the evening walk.

**Finding Emma walks:** I almost never walk between 18:00 and 23:00 unless I am walking Emma. So a continuous walk of at least 8 minutes in that window counts as an Emma walk, and headphone records that overlap it count as walk listening.

The raw Health export is private and is not in this repo. Only evening-level summaries will be uploaded.

## Hypotheses

1. **I listen louder while walking Emma.**
   H0: on days with a walk, my average dBA during the walk equals my average dBA during the rest of that day's listening. H1: it is higher during the walk.
   Test: paired t-test.
2. **Emma changed how long I listen in the evenings.**
   H0: evening listening minutes are the same before Emma (Sep 2022 to 4 May 2023, already at university) and after. H1: they differ.
   Test: Welch t-test.
3. **Evenings without Emma look different.**
   H0: evening listening on vacation (no Emma) is the same as on normal evenings at home with Emma. H1: it differs.
   Test: Welch t-test.
4. **Our walks got longer as Emma grew up.**
   H0: average walk length is the same in Emma's puppy, young and adult phases. H1: at least one phase differs.
   Test: one-way ANOVA.

## Plan

- Parse the Health export and build an evening-level table
- Detect Emma walks from steps and match them with headphone records
- Label evenings with Emma's age phase, vacations and exam weeks
- Exploratory analysis and visualizations
- Hypothesis tests (with Mann-Whitney U / Wilcoxon as backups if the data is very skewed)
- A simple ML model to predict an evening's listening level from the features above

## Limitations

- Walks are inferred from phone steps, so some may be mislabeled.
- Vacations also change my routine, not only Emma's presence.
- Switching to AirPods Max may change my volume on its own; I will repeat the tests on the AirPods-only period.
- This is one person's observational data, so results show associations, not proof.
