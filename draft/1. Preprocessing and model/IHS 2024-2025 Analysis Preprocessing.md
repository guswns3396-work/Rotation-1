# IHS 2024-2025 Analysis Preprocessing

Dec 1, 2026 · @Jack Yang

## Overview

Preprocessing turns raw data into: 1) Hourly level context information, and 2) day-level decisions and probabilities.

File inventory:

2024, 2025

Hourly data, Decisions/Probabilities, Survey/Baseline data

EDA on number of participants, number of messages of each kind,&#32;

**Data summary.** Counts are taken from the preprocessing notes. Message counts by strategy and type, and per-person summaries, are not in the notes and would need a tally of the decision files.

*Participants*

|  | 2024 | 2025 |
| --- | --: | --: |
| In the decision files | 940 | 1,067 |
| In the main analysis set | 917 | 922 |
| In the hourly (wearable and mood) file | 931 | 928 |
| With at least one scored mood response | 885 | 864 |
| In the survey data file | 1,047 | 1,162 |

*Decisions and messages*

|  | 2024 | 2025 |
| --- | --: | --: |
| All decisions in the files | 343,100 | 388,613 |
| Main analysis set | 318,697 | 296,194 |

*Message pool (both cohorts)*

The pool has 358 core messages, each with four wording variants (1,432 in all): 129 mood, 118 steps and 111 sleep; by strategy, CS 71, BS 71, MI 72, Mfn 72 and DST 72.

| Message type | Core messages |
| --- | --: |
| DST no data | 72 |
| MI no data | 41 |
| MI data | 31 |
| Mfn no data | 38 |
| Mfn data | 34 |
| CS no data | 36 |
| CS data | 35 |
| BS no data | 30 |
| BS data | 41 |

*Measurements*

|  | 2024 | 2025 |
| --- | --: | --: |
| Hourly rows | 7,376,544 | 8,564,451 |

### 2.1 Raw to Hourly data construction

Each cohort's hourly file has one row per participant per hour, in wide format, in UTC time. A row includes each device type: Fitbit, Garmin, Apple phone, and Apple Watch, for each data type: Steps, Heart rate, resting heart rate, sleep, and mood score.

Each participant receives a decision each day about whether they received a message or not. The messages have a domain (sleep, steps/activity, mood) that they focus on, and a therapeutic strategy that they invoke (Cognitive Strategies, Behavioral Strategies, Motivational Interviewing, Distanced Self Talk, and Mindfulness), and may include a participant's data or not. The decision about whether a participant gets a message, and what kind, comes with a behavior probability.

In 2024, the participants were randomized to either send message or no message with uniform probability. Then the message was randomly drawn from a pool of 358 messages without replacement. Each message in the pool reflects a specific therapeutic strategy (CS: 71; BS: 71; MI: 72; Mfn: 72; DST 72) and domain (mood: 129; steps: 118; sleep: 111). The message either included user's data or didn't depending on their available data. \[problem with 2024 probability\]

In 2025, the participants were randomized to one of the three message domains each week [Claude says that according to the server code BuildSchedule.py, randomization happened once, to one of three permanent groups, rather than every week. Then the groups rotated domains every week. Could you confirm whether this is true?]. Then for each day of the week, one algorithm was drawn from a corral of nine Thompson Sampling algorithms (there are 9 for each domain for a total of 27 algorithms) according to a probability distribution determined by hyperparameters. The chosen algorithm then randomizes the participant to no message or one of the 9 message types (BS, BS with data, CS, CS with data, MF, MF with data, MI, MI with data, DST) according to the algorithm's behavior probability distribution. The send probability for the algorithm (i.e. sum of probabilities of the 9 message types) was clipped to be between 1/7 and 6/7, so that the participant got, on average, at least 1 day with message and at least 1 day with no message during the week. The probability distribution for selecting an algorithm from the corral and the behavior probability distribution were updated weekly. \[problems with 2025\]

(include somewhere here that the probabilities are unconditional, that is, they aren't conditioned on-sending) [not sure if we need this anymore]

### 2.2 Hourly to Daily Feature Construction

Control variables used and their definition:

log steps: log(1 + total steps)

sleep minutes: total minutes asleep

mood: mean of user reported mood score

mood sd: standard deviation of user reported mood score

mood n: number of mood responses

average hr: mean of average heart rate

resting heart rate: mean of resting heart rate

observed hours n: number of hourly observations recorded by the device

watch share: share of the observed hours recorded by Apple Watch

main device is fitbit: 0=no; 1=yes

main device is garmin: 0=no; 1=yes

t: days since start

Moderator variables used and their definition:

Age: Age at baseline

Sex: 0=male; 1=female

History of depression: 0=no; 1=yes

PHQ total score: PHQ total score at baseline

GAD total score: GAD total score at baseline

Neuroticism score: Neuroticism (emotional experience) baseline (higher score indicates higher level of neuroticism)

Stressful life events score: Stressful life events summary variable

### Outcome variables

Combined vs not combined devices (Fitbit, Garmin, Apple Watch, Combined)

| Outcome | Measure | Used when |
| --- | --- | --- |
| Steps | log(1 + total steps) | The device was worn at least 10 hours and recorded at least one step value; a day of recorded zeros counts as zero steps |
| Sleep | Minutes asleep | Sleep was recorded, and either lasted at least 3 hours or the device was worn overnight |
| Mood | Mean survey score, 1 to 10 | At least one survey was completed |

Each is taken over a window from one decision point to the next. (This is not always 24 hours, because, due to travel and timezones, someone might have only 20 hours between messages, for example.)

Standardization rules
