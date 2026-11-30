# How Did Emma Change My Headphone Habits?

**DSA210 term project, Sabancı University, Fall 2026.**

Our dog Emma came home on 5 May 2023. My mom walks her in the mornings, I walk her in the evenings, and I always listen to music on our walks. My iPhone has been recording my headphone use since September 2020, so I have data from both before and after Emma. I want to see how Emma changed the way I listen: how loud, and how long.

## Data

- **Apple Health export from my iPhone** (since September 2020):
  - Headphone audio level: how loud my music plays, in dBA.
  - Headphone listening time: how many minutes I listen, from the start and end time of each record.
  - Step count: used to find my evening walks with Emma.
- **Emma's timeline**: her arrival date and her age (puppy, young, adult).
- **My vacation dates**: times I was away and Emma was not with me.

I almost never walk between 18:00 and 23:00 unless I am walking Emma, so a continuous walk of at least 8 minutes in that window is labeled as an Emma walk.

The raw export is private and is not in this repo. Only evening-level summaries will be uploaded.

## Hypotheses

1. **I listen louder while walking Emma than during the rest of the day.**
   - H0: My headphone audio level during Emma walks is the same as during the rest of the day.
   - H1: My headphone audio level during Emma walks is higher than during the rest of the day.

2. **Emma changed how long I listen to music in the evenings.**
   - H0: My evening listening time is the same before Emma (Sep 2022 to May 2023) and after.
   - H1: My evening listening time is different after Emma.

3. **My evenings on vacation without Emma are different from evenings at home with her.**
   - H0: My evening listening on vacation is the same as at home with Emma.
   - H1: My evening listening on vacation is different from at home with Emma.

4. **Our walks got longer as Emma grew up.**
   - H0: Walk length is the same in Emma's puppy, young and adult phases.
   - H1: Walk length is different in at least one phase.

## Plan

- Parse the Health export and build a table with one row per evening
- Detect Emma walks from steps and match them with headphone records
- Label evenings with Emma's age phase and vacations
- Exploratory analysis and visualizations
- Hypothesis tests (paired t-test, Welch t-test, ANOVA)
