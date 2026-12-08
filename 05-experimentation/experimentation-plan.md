# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | Spotlight rail |
| Persona | Tom |
| Expected outcome | confirm the pick is playing and get out of the way. |
| Primary success metric | qualified-play rate: the share of sessions where a viewer starts a title and watches at least 10 minutes within 10 minutes of arriving. It is the measurable opposite of the moment of misery, where a long scroll ends with no play. |
| Baseline rate | 25% |
| Guardrail metric | playback success rate: the share of play attempts that start and run without a buffering timeout or a forced exit to the home screen. It's the metric Spotlight is most likely to break by succeeding. |
| Guardrail boundary | Must not fall below 99% |
| Second guardrail | · |
| Minimum Detectable Effect | +2 |
| Sample size per arm | 7,550 |
| Traffic split | 50/50 |
| Test duration | 7 days |
| Significance threshold | p<0.05 |

## Control vs. Variant
- **Control (A):** Existing StreamLine home screen, without the Spotlight rail.
- **Variant (B):** The same home screen, with one human-curated Spotlight rail added.
- **Held constant (isolation check):** Same homepage apart from the rail, same catalogue availability, same playback experience, same pricing and subscription rules, same eligible audience, same devices, and same measurement definitions.

## Hypothesis
> I believe that Spotlight rail for Tom will result in confirm the pick is playing and get out of the way., as measured by a +2 change in qualified-play rate: the share of sessions where a viewer starts a title and watches at least 10 minutes within 10 minutes of arriving. It is the measurable opposite of the moment of misery, where a long scroll ends with no play. within 7 days. We will protect playback success rate: the share of play attempts that start and run without a buffering timeout or a forced exit to the home screen. It's the metric Spotlight is most likely to break by succeeding. throughout the test.

## Shipping criteria
> We will **ship** if qualified-play rate: the share of sessions where a viewer starts a title and watches at least 10 minutes within 10 minutes of arriving. It is the measurable opposite of the moment of misery, where a long scroll ends with no play. improves by ≥ +2 at p<0.05 and playback success rate: the share of play attempts that start and run without a buffering timeout or a forced exit to the home screen. It's the metric Spotlight is most likely to break by succeeding. does not reach Must not fall below 99% after 7 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 7 days, no results reviewed before this date.
