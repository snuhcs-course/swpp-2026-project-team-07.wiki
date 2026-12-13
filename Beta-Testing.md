# Beta Testing

Beta test, December 7–11, 2026, on the ONE Store build. Full context: [Testing Documentation](Testing-Documentation).

## Plan

- **Release.** Build 101 (commit [`6eac59e`][c-6eac59e], tag `outloud-onestore-v101-20261210`, added on Dec 10 when its source was committed) on ONE Store. The same app code was also posted in `#testing-team07` on Dec 6 as a sideload APK under a separate package, which did not include the Firebase configuration, so Firebase saw only ONE Store installs.
- **Participants and setting.** At least 3 external testers recruited through our own contacts, plus the classmates assigned by the TA, on personal phones, without a team member present, Dec 7–11 (the course-wide beta window; our plan first said Dec 3–11).
- **What we record.** Written feedback in a short form (liked, could be better, other comments), which replaced the daily checklist and optional interview in our plan; server data from every install; and Firebase crash, ANR and usage data from installs that turn on diagnostics.
- **Pass criteria.** The objectives and success criteria of our beta plan, submitted Nov 29 ([plan][betaplan]):

| Objective | Success criterion in the plan |
| --- | --- |
| 1. Testers use the app on their own | At least 2/3 of external testers finish setup, a rehearsal and AI feedback without help |
| 2. Scores improve with practice | Among testers with 2+ scored attempts, at least 60% gain 15+ points, and the median change is positive |
| 3. AI results are useful and grounded | At least 80% of sampled AI scores within 10 points of two independent reviewers' average score; at least 80% of feedback items supported; median usefulness at least 4/5 |
| Telemetry | ANR < 1%, crash count, feature use, feedback response time |

- **Feedback and bug handling.** Bugs reach us through the in-app Report a problem form and `#testing-team07`, and we review them daily. Lost recordings and bugs that block a rehearsal come first. Each fix is a commit on the release branch (linked in §7.3) and is closed only after a team member repeats the steps on a phone.

## Results

**Run:** Dec 7–11 · Build 101 (`6eac59e`) · 9 testers

**Participants.** 9 testers: the 3 classmates from the alpha (the course assignment carries over to the beta) and 6 users we invited. 2 of the classmates and all 6 invited users sent written feedback, in 5 responses; one was written jointly by 4 students who tested together. 11 installations were active on the server, including our own phones.

**Results against the plan.**

| Objective | Result | Against criterion |
| --- | --- | --- |
| 1. Use without help | Not measured as planned (no checklist). The 5 written responses comment on recording, feedback, redoing slides and Q&A, so those features were reached. | Not measured |
| 2. Scores improve with practice | 2 testers scored the same talk twice or more (Team Records): 44 → 60 (+16) across 14 rehearsals, and 42 → 67 (+25) over two attempts; median gain +20.5. | Met (2 of 2); too few testers to generalize |
| 3. AI useful and grounded | Testers liked that feedback found missing explanations; 2 of 5 responses found scores strict. With consent, Jooyoung graded two beta transcripts outside the planned study-site sample (§8.2). | Review completed. Planned agreement rate unmeasured. |

**Telemetry.**

| Metric (course requirement) | Target | Result | Verdict | Source | Related stories |
| --- | --- | --- | --- | --- | --- |
| ANR rate | < 1% | 0 ANRs from Nov 14 to Dec 13 (0%), from the 4 beta installs that turned on diagnostics and our own phones | Met | Firebase Crashlytics | All |
| Crashes | — | 0 crashes during the beta. 2 crashes on record, both before the beta (Dec 5 deliberate test crash; Dec 6 animation crash, fixed). Crash-free sessions 98.37% over 30 days. | Met (no beta crashes) | Firebase Crashlytics | All |
| Response time | < 500 ms | Median 77 ms, p95 1,182 ms (1,445 requests, Dec 13 00:05–11:03 KST); median 68 ms, p95 1,780 ms, 89% under 500 ms (290 requests, Dec 13 18:51–20:18 KST). The slow requests are slide-profile and Q&A status reads that wait on AI work. Measured on Dec 13 because the beta-week timing log was replaced by a server update. | Median met; p95 not met | Server timing log | All |
| Server errors | — | 0 (no 5xx responses): about 9,600 requests on Dec 7–11 (read on Dec 11, before that log was replaced by a server update) and both Dec 13 windows | Met | Server timing log | All |
| AI feedback runs (app-specific) | All finish | 20 of 20 finished; median 11.2 s, p90 41.4 s, max 87.5 s | Met | Server database | US‑04, US‑12 |

**Usage of each feature** (server database, Dec 7–11; includes our own phones):

| Feature | Count | Story |
| --- | ---: | --- |
| Active installations | 11 | — |
| Presentations uploaded | 27 | US‑01 |
| Rehearsals recorded | 58, plus 6 spoken Q&A answers (63 of 64 recordings completed) | US‑02 |
| Slide recordings transcribed | 143 of 143 | US‑03 |
| Slides redone (new takes) | 25 slides, 32 extra takes | US‑07 |
| Transcript word corrections | 0 | US‑03 |
| AI feedback runs | 20 | US‑04, US‑12 |
| Audience question sets | 19 (18 finished, 1 waiting on slide descriptions) | US‑11 |
| Spoken Q&A answers | 6 | US‑11 |
| Translated texts | 346 | US‑10 |

Firebase Analytics recorded 8,504 events from 7 users on Dec 7–13, most of them from our own final-build testing. Because diagnostics are opt-in, the feature counts above come from the server database, which covers every install.

**What testers said.**

- *Liked:* transcription in more than one language, sentence-by-sentence replay with the slides, several feedback points per slide, redoing only the slides that need it, feedback that found missing explanations, suggested sentences to say instead, realistic audience questions, and a clean interface with fast animations.
- *Could be better:* scores felt strict (2 of 5 responses); lag after many recordings on 10–11-slide presentations; the overall feedback page did not scroll; Q&A was hard to find and its questions quoted the talk awkwardly; swipes felt inconsistent; the opening slide got no feedback; no full transcript of the whole talk; no side-by-side comparison of feedback between rehearsals; worry about uploading slides to a small team's server (2 responses); awkward Korean wording; the tutorial was hard to reopen; a sample rehearsal with recorded audio and feedback was missing.

## Findings and changes

| Finding | Severity | Status in the final build |
| --- | --- | --- |
| Overall feedback page did not scroll | 2 Significant | Feedback pages always scroll ([`21bdffa`][c-21bdffa]) |
| Lag on long presentations after many recordings | 2 Significant | Cached reads, thumbnails decoded at size, no refetch on open ([`6198876`][c-6198876], [`b0347c5`][c-b0347c5], [`750328f`][c-750328f], [`4119646`][c-4119646]) |
| Transcription stopped (provider key rejected, Dec 11–12) (found by us) | 1 Severe | Transcription moved to the same model through OpenRouter, with a 2-hour daily audio limit per phone ([`84a0ffa`][c-84a0ffa]) |
| Leaving while recording lost the take without asking (found by us) | 1 Severe | Back asks whether to stop and save, discard, or keep recording ([`635abd5`][c-635abd5]) |
| Q&A hard to find | 3 Moderate | Q&A opens from Overall Review once more than half the slides are recorded with speech, and states the rule ([`699b676`][c-699b676], [`f471e0c`][c-f471e0c]) |
| Q&A questions quoted the talk awkwardly | 3 Moderate | Each question stays on the point it quotes ([`c294a5d`][c-c294a5d]) |
| Inconsistent swipes | 3 Moderate | Less sensitive swipes that work the same on every page ([`4119646`][c-4119646], [`be4fda5`][c-be4fda5], [`90b5057`][c-90b5057]) |
| Opening and closing slides were not graded | 3 Moderate | Graded on their own criteria, such as the hook and the takeaway ([`c294a5d`][c-c294a5d]) |
| Raw status codes in review (found by us) | 3 Moderate | Plain messages, with Try again for a failed transcription ([`4f6a1af`][c-4f6a1af]) |
| No way to remove a presentation (found by us) | 4 Minor | Deleting a presentation removes its rehearsals and audio on the phone and the server ([`635abd5`][c-635abd5], [`650fe3d`][c-650fe3d]) |
| No full transcript of the whole talk | 4 Minor | Listen back has a Full transcript view beside Line by line ([`49d34c7`][c-49d34c7]) |
| Scores feel strict | 3 Moderate | Not changed: calibration needs more human ratings (§8.2) |
| No side-by-side feedback across rehearsals | 4 Minor | Not changed: Compare takes shows time, fillers, key points and pace; comparing feedback is future work |
| Worry about uploading slides | 4 Minor | Not changed: the consent dialog states what is uploaded, to which providers, and the 30-day deletion; deleting a presentation removes it from the server |

[betaplan]: https://docs.google.com/document/d/10dwL_WBxxTKCWfE1_7T2gxQLj3JTkIP64cSvTiquV18/edit
[c-6eac59e]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/6eac59e
[c-21bdffa]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/21bdffa
[c-6198876]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/6198876
[c-b0347c5]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/b0347c5
[c-750328f]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/750328f
[c-4119646]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/4119646
[c-84a0ffa]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/84a0ffa
[c-635abd5]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/635abd5
[c-699b676]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/699b676
[c-f471e0c]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/f471e0c
[c-c294a5d]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/c294a5d
[c-be4fda5]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/be4fda5
[c-90b5057]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/90b5057
[c-4f6a1af]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/4f6a1af
[c-650fe3d]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/650fe3d
[c-49d34c7]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/49d34c7
