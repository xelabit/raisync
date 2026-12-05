# 11. Risks & Technical Debt

The highest-priority risk is a convincing plot with the wrong time origin. The offline Signal Explorer and the replay-driven Signal Observatory will share a trial reader, so the same timing error could appear in both results. The first milestone therefore needs a timing check with an independently known answer.

## 11.1 Clock alignment

**A cue or stimulus mismatch can look like a neural delay.** Before analyzing a trial, verify the participant’s stimulus revision, stimulus ID, audio, and cue metadata. Record which EEG marker and cue offset locate the start of the music. Stop if that start cannot be established. Otherwise, report the measured timing uncertainty and its unit in both the plot and the run metadata. If the source does not quantify the uncertainty, label it “unknown” in both outputs.

The two planned checks have different acceptance criteria.

- **Offline milestone (Signal Explorer).** Generate an audio onset and an EEG marker with a known time interval between them. The check will pass if the interval calculated from their sample positions matches the known interval within the timing resolution declared before the test.
- **Later replay milestone (Signal Observatory).** Start with a replay that matches the offline reference. In one test, shift only the EEG timestamps. In a separate test, shift only the audio envelope timestamps. Each shift must exceed the timestamp tolerance while keeping every point in its original window. The comparison must flag the shifted series in each test, even though its values and sample count still match. [Accuracy scenarios](10-quality-requirements.md#101-accuracy)

**A common start can hide clock drift.** A constant offset moves the whole trace. A sampling-rate discrepancy makes the mismatch grow over the excerpt. Where the recording supplies independent timing markers near both ends, compare the audio–EEG offset at the first marker with the offset at the last and report the difference in milliseconds. A single start marker leaves drift unverified. Use recording timestamps to align the signals. The replay clock paces chunk delivery and measures how late a result reaches the browser. [Runtime timing example](06-runtime-view.md#62-synchronize-a-window-when-eeg-arrives-late)

## 11.2 Scientific validity

**One trial can produce an apparent response by chance.** A blink, a noisy electrode, or the choice of a visually striking onset can all affect the plot. Label the first result as an illustration of one listening trial and identify the channel and preprocessing used. OpenMIIR’s investigators documented eye-movement artifacts and excluded a participant from their analysis because of movement artifacts. [OpenMIIR methods](https://doi.org/10.3389/fpsyg.2017.01255)

Before claiming a repeatable relationship, fix the channel selection, preprocessing, lag range, and artifact-exclusion rules. Compare the observed response across trials with responses obtained after shifting the onset sequence relative to the EEG. Use shifts that break the original pairing while preserving the spacing between onsets. Summarize repeated trials within each participant before assessing consistency across listeners. A result that survives these checks supports a timing association under the tested conditions. Establishing neural entrainment would require further evidence.

## 11.3 Operational overhead and accepted debt

| Design choice | Cost or failure mode | When to revisit |
| --- | --- | --- |
| Run the baseline and initial replay locally. | A broker, cluster, and hosted storage each add setup, monitoring, and recovery work for the sole maintainer. A laptop process can already exercise chunk delivery and window assembly. | Introduce a broker when an experiment needs independently restartable producers and consumers with a durable backlog. Consider hosting when the public demo needs it and its cost fits the [budget](02-constraints.md#22-limited-budget). |
| Restart a short trial from the beginning. | Recovery repeats earlier computation to rebuild filter state. Reusing the run ID and window keys makes retries safe for stored results. | Measure recovery time as recordings grow. Consider checkpoints when full replay exceeds the acceptable recovery time. Keep the write-before-acknowledgement test for either design. [Recovery scenario](06-runtime-view.md#63-recover-after-a-processor-interruption) |
| Set numerical tolerances when the sampling and detector settings are chosen. | A loose tolerance can hide shifted features. A tight one can reject harmless rounding differences. | Set the timing bound before the offline known-offset test. Before comparing replay with the reference, record the tolerances and units for each quantity and check that shifts beyond the timestamp tolerance are detected. [Quality requirements](10-quality-requirements.md#101-accuracy) |

For the first replay benchmark, record expected, completed, and late windows, missing sample ranges, and browser delivery delay. If fewer than 95% of expected windows meet the one-second target at 1× speed, inspect detector look-ahead, gaps, and delivery time before adding infrastructure. [Latency requirement](10-quality-requirements.md#102-latency)
