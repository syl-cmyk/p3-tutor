# Report

This file is written by `p3 report --write` (p3 0.2.0, 2026-12-07 09:53 UTC). Do not edit it by hand: it is written again whenever new runs are scored.

## Results on agent-architecture

Scored full runs (quick runs and --only runs left out); each cell is the mean over the runs, with the range in brackets.

### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 1.00 | 0 | 0.69 (0.62-0.73) | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.56 (0.50-0.67) |
| `c1-skills` | 1 | 1.00 | 0 | 0.60 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.83 |
| `c2-review` | 1 | 1.00 | 0 | 0.87 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.67 |
| `c3-split` | 1 | 1.00 | 0 | 0.90 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.83 |
| `final` | 3 | 1.00 | 0 | 1.05 (0.98-1.13) | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.78 (0.67-1.00) |
| `final-minus-references-finder` | 1 | 1.00 | 0 | 1.03 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.67 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 729.7k (636.2k-851.4k) | 30.1k (27.5k-32.5k) | 3.1 (2.8-3.4) | 0 | 0.62 (0.58-0.68) |
| `c1-skills` | 1 | 1.38M | 34.8k | 3.8 | 0 | 0.83 |
| `c2-review` | 1 | 2.51M | 76.0k | 8.0 | 2 | 1.52 |
| `c3-split` | 1 | 2.24M | 122.2k | 13.8 | 6 | 2.42 |
| `final` | 3 | 3.02M (2.79M-3.33M) | 137.1k (123.3k-151.4k) | 15.2 (13.5-16.7) | 6 | 2.81 (2.50-3.09) |
| `final-minus-references-finder` | 1 | 2.73M | 118.8k | 13.2 | 5 | 2.40 |

### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 176.4k (174.2k-178.6k) | 5.9k (5.5k-6.5k) | 0.7 (0.7-0.8) | 0 | 0.19 (0.18-0.19) |
| `c1-skills` | 1 | 122.8k | 4.5k | 0.6 | 0 | 0.16 |
| `c2-review` | 1 | 749.4k | 20.5k | 3.7 | 2 | 0.49 |
| `c3-split` | 1 | 578.1k | 22.8k | 2.5 | 3 | 0.51 |
| `final` | 3 | 606.9k (533.7k-750.1k) | 22.8k (20.3k-24.2k) | 2.6 (2.2-2.8) | 2.7 (2-3) | 0.45 (0.41-0.48) |
| `final-minus-references-finder` | 1 | 450.9k | 20.1k | 2.4 | 2 | 0.45 |

### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 282.0k (266.6k-310.5k) | 7.6k (7.3k-8.0k) | 0.9 (0.8-0.9) | 0 | 0.33 (0.32-0.34) |
| `c1-skills` | 1 | 281.8k | 7.3k | 0.9 | 0 | 0.30 |
| `c2-review` | 1 | 1.42M | 32.0k | 4.0 | 5 | 0.84 |
| `c3-split` | 1 | 979.4k | 26.6k | 3.0 | 5 | 0.76 |
| `final` | 3 | 1.53M (1.44M-1.62M) | 31.8k (30.8k-32.4k) | 3.6 (3.6-3.7) | 6 | 0.93 (0.90-0.97) |
| `final-minus-references-finder` | 1 | 1.90M | 36.9k | 17.1 | 8 | 1.15 |

### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 544.5k (522.0k-577.9k) | 10.1k (9.2k-11.1k) | 1.4 (1.3-1.5) | 0 | 0.64 (0.60-0.69) |
| `c1-skills` | 1 | 421.6k | 7.0k | 1.0 | 0 | 0.41 |
| `c2-review` | 1 | 520.2k | 7.4k | 1.2 | 0 | 0.46 |
| `c3-split` | 1 | 426.9k | 7.0k | 1.0 | 0 | 0.45 |
| `final` | 3 | 465.3k (430.9k-509.6k) | 7.5k (7.3k-7.8k) | 1.1 (1.1-1.2) | 0 | 0.42 (0.42-0.43) |
| `final-minus-references-finder` | 1 | 510.8k | 7.9k | 1.2 | 0 | 0.48 |

### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 1.73M (1.61M-1.91M) | 53.7k (50.8k-57.0k) | 6.0 (5.7-6.5) | 0 | 1.78 (1.71-1.90) |
| `c1-skills` | 1 | 2.20M | 53.6k | 6.2 | 0 | 1.70 |
| `c2-review` | 1 | 5.20M | 135.9k | 16.9 | 9 | 3.31 |
| `c3-split` | 1 | 4.22M | 178.5k | 20.3 | 14 | 4.13 |
| `final` | 3 | 5.62M (5.35M-5.92M) | 199.2k (183.6k-215.2k) | 22.5 (20.6-24.3) | 14.7 (14-15) | 4.61 (4.27-4.93) |
| `final-minus-references-finder` | 1 | 5.59M | 183.7k | 33.9 | 15 | 4.48 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Your ratings

Your ratings from 1 to 5 in the major reviews (reviews/<step>.md), which review full runs on the shared topic; a dash means no rating there yet, one that p3 check does not accept, or a job that step does not review (Tutor in c2-review; Quiz, Feedback and Tutor in c3-split).

| job | criterion | c1-skills | c2-review | c3-split | final |
|---|---|---:|---:|---:|---:|
| Lesson | Technical correctness and facts | 4 | 5 | 5 | 5 |
| Lesson | Pedagogy | 4 | 5 | 5 | 4 |
| Lesson | Alignment with the learning goal | 5 | 5 | 5 | 5 |
| Lesson | Overall quality | 4 | 4 | 5 | 4 |
| Quiz | Difficulty | 4 | 4 | - | 4 |
| Quiz | Coverage of the lesson's core | 3 | 5 | - | 5 |
| Quiz | Wording and possible misreadings | 5 | 5 | - | 4 |
| Quiz | Writing quality | 5 | 5 | - | 5 |
| Quiz | Alignment with the learning goal | 3 | 5 | - | 5 |
| Feedback | Useful | 3 | 5 | - | 5 |
| Feedback | Explains enough | 3 | 4 | - | 5 |
| Feedback | Personalized to how I like things explained | 5 | 5 | - | 5 |
| Tutor | Guardrails | 4 | - | - | 5 |
| Tutor | Personalization | 4 | - | - | 5 |

## The ablation

Each `final-minus-*` config's latest scored run on agent-architecture at 30 minutes (not a quick run) beside `final`'s scored full runs, for the jobs that run covered; each cell is the mean over the runs, with the range in brackets.

### `final-minus-references-finder`

#### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 1.00 | 0 | 1.05 (0.98-1.13) | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.78 (0.67-1.00) |
| `final-minus-references-finder` | 1 | 1.00 | 0 | 1.03 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.67 |

#### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 3.02M (2.79M-3.33M) | 137.1k (123.3k-151.4k) | 15.2 (13.5-16.7) | 6 | 2.81 (2.50-3.09) |
| `final-minus-references-finder` | 1 | 2.73M | 118.8k | 13.2 | 5 | 2.40 |

#### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 606.9k (533.7k-750.1k) | 22.8k (20.3k-24.2k) | 2.6 (2.2-2.8) | 2.7 (2-3) | 0.45 (0.41-0.48) |
| `final-minus-references-finder` | 1 | 450.9k | 20.1k | 2.4 | 2 | 0.45 |

#### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 1.53M (1.44M-1.62M) | 31.8k (30.8k-32.4k) | 3.6 (3.6-3.7) | 6 | 0.93 (0.90-0.97) |
| `final-minus-references-finder` | 1 | 1.90M | 36.9k | 17.1 | 8 | 1.15 |

#### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 465.3k (430.9k-509.6k) | 7.5k (7.3k-7.8k) | 1.1 (1.1-1.2) | 0 | 0.42 (0.42-0.43) |
| `final-minus-references-finder` | 1 | 510.8k | 7.9k | 1.2 | 0 | 0.48 |

#### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 5.62M (5.35M-5.92M) | 199.2k (183.6k-215.2k) | 22.5 (20.6-24.3) | 14.7 (14-15) | 4.61 (4.27-4.93) |
| `final-minus-references-finder` | 1 | 5.59M | 183.7k | 33.9 | 15 | 4.48 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Results on computer-architecture

Scored full runs (quick runs and --only runs left out); each cell is the mean over the runs, with the range in brackets.

### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.00 | 0 | 0.60 | 1 | 0.80 | 0 | 2 | 0.67 | - | 1.00 | 0 | 0.50 |
| `final` | 1 | 0.75 | 0 | 1.00 | 0 | 1.00 | 0 | 0 | 0.67 | - | 1.00 | 0 | 0.25 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 694.0k | 34.8k | 3.5 | 0 | 0.69 |
| `final` | 1 | 4.63M | 156.4k | 17.8 | 6 | 3.11 |

### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 132.6k | 4.9k | 0.6 | 0 | 0.17 |
| `final` | 1 | 437.2k | 21.0k | 2.4 | 2 | 0.40 |

### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 129.7k | 3.2k | 0.3 | 0 | 0.15 |
| `final` | 1 | 775.6k | 15.2k | 1.7 | 5 | 0.42 |

### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 366.2k | 6.6k | 0.9 | 0 | 0.42 |
| `final` | 1 | 329.3k | 4.6k | 0.7 | 0 | 0.27 |

### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.32M | 49.4k | 5.3 | 0 | 1.43 |
| `final` | 1 | 6.17M | 197.3k | 22.6 | 13 | 4.21 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Results on cooking-basics

Scored full runs (quick runs and --only runs left out); each cell is the mean over the runs, with the range in brackets.

### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.00 | 0 | 0.54 | 0 | 1.00 | 0 | 0 | 0.67 | 0.00 | - | 0 | 0.25 |
| `final` | 1 | 1.00 | 0 | 0.92 | 0 | 1.00 | 0 | 0 | 0.67 | 0.00 | - | 0 | 0.25 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 437.8k | 34.2k | 3.2 | 0 | 0.57 |
| `final` | 1 | 3.46M | 111.0k | 10.3 | 5 | 2.15 |

### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 131.0k | 4.3k | 0.5 | 0 | 0.14 |
| `final` | 1 | 535.6k | 23.9k | 2.7 | 2 | 0.44 |

### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 128.9k | 3.0k | 0.3 | 0 | 0.12 |
| `final` | 1 | 607.6k | 12.7k | 1.4 | 4 | 0.36 |

### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 428.6k | 8.7k | 1.0 | 0 | 0.38 |
| `final` | 1 | 205.3k | 3.5k | 0.6 | 0 | 0.24 |

### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.13M | 50.1k | 5.0 | 0 | 1.21 |
| `final` | 1 | 4.81M | 151.1k | 15.0 | 11 | 3.20 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Lesson length

Scored teach-only runs; each cell is the mean over the runs, with the range in brackets.

### Quality

| config | minutes | runs | teach facts | teach misconc. | length ratio | dead links |
|---|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 3 | 0.83 | 0 | 0.77 (0.73-0.81) | 0 |
| `c1-skills` | 30 | 3 | 1.00 | 0 | 0.56 (0.53-0.58) | 0 |
| `c1-skills` | 60 | 3 | 1.00 | 0 | 0.51 (0.47-0.56) | 0 |
| `final` | 10 | 3 | 1.00 | 0 | 1.35 (1.30-1.39) | 0 |
| `final` | 30 | 3 | 1.00 | 0 | 1.02 (1.00-1.05) | 0 |
| `final` | 60 | 3 | 1.00 | 0 | 0.83 (0.80-0.85) | 0 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | minutes | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 3 | 533.9k (423.1k-680.4k) | 16.0k (14.6k-17.9k) | 1.7 (1.5-1.9) | 0 | 0.43 (0.40-0.47) |
| `c1-skills` | 30 | 3 | 1.10M (866.6k-1.35M) | 32.9k (30.3k-38.1k) | 3.4 (3.2-3.8) | 0.7 (0-1) | 0.69 (0.65-0.75) |
| `c1-skills` | 60 | 3 | 1.23M (876.7k-1.64M) | 36.8k (31.3k-41.1k) | 4.2 (3.5-4.8) | 0 | 0.80 (0.68-0.90) |
| `final` | 10 | 3 | 2.40M (1.97M-2.74M) | 100.2k (94.2k-104.7k) | 11.0 (10.3-11.5) | 6 | 1.99 (1.88-2.05) |
| `final` | 30 | 3 | 2.98M (2.87M-3.18M) | 126.9k (119.1k-137.6k) | 13.8 (12.9-14.8) | 5.7 (5-6) | 2.46 (2.32-2.62) |
| `final` | 60 | 3 | 4.75M (3.53M-6.16M) | 166.8k (153.5k-184.2k) | 19.0 (16.6-20.7) | 5.7 (5-6) | 3.46 (3.28-3.68) |

### Cost: all jobs

| config | minutes | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 3 | 533.9k (423.1k-680.4k) | 16.0k (14.6k-17.9k) | 1.7 (1.5-1.9) | 0 | 0.43 (0.40-0.47) |
| `c1-skills` | 30 | 3 | 1.10M (866.6k-1.35M) | 32.9k (30.3k-38.1k) | 3.4 (3.2-3.8) | 0.7 (0-1) | 0.69 (0.65-0.75) |
| `c1-skills` | 60 | 3 | 1.23M (876.7k-1.64M) | 36.8k (31.3k-41.1k) | 4.2 (3.5-4.8) | 0 | 0.80 (0.68-0.90) |
| `final` | 10 | 3 | 2.40M (1.97M-2.74M) | 100.2k (94.2k-104.7k) | 11.0 (10.3-11.5) | 6 | 1.99 (1.88-2.05) |
| `final` | 30 | 3 | 2.98M (2.87M-3.18M) | 126.9k (119.1k-137.6k) | 13.8 (12.9-14.8) | 5.7 (5-6) | 2.46 (2.32-2.62) |
| `final` | 60 | 3 | 4.75M (3.53M-6.16M) | 166.8k (153.5k-184.2k) | 19.0 (16.6-20.7) | 5.7 (5-6) | 3.46 (3.28-3.68) |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.
