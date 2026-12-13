# User Acceptance Testing (UAT)

Two UAT cycles (Nov 16 and Nov 23) on the frozen user stories. Full context: [Testing Documentation](Testing-Documentation).

## Plan

- **Participants and setting.** Two cycles, in person, with testers from outside our team. Cycle 1 (Nov 16) had a TA and a student from Team 5, on v10. Cycle 2 (Nov 23) had two students, from Team 9 and Team 4.
- **Stories.** Six user stories frozen at the end of Iteration 3, quoted unchanged from the [Iteration 4 UAT workbook][uat1] and mapped to Req & Spec §5.11:

| Frozen story | Req & Spec | Acceptance criteria (Cycle 2) | Test procedure (Cycle 2 steps) |
| --- | --- | --- | --- |
| **Upload slides, practice.** As a presenter, I want to upload my own decks and practice my presentation by recording, so that I can use my own resources. | US‑01, US‑02 | The deck opens with its slides and cues; recording starts after the countdown and continues across slides. | Covered by transcription & recording steps 1–9. |
| **Transcription and recording.** As a presenter, I want to replay each slide's recording with an accurate transcript, so that I can find the parts that need improvement without losing my original wording. | US‑03 | Each slide's transcript keeps the spoken words and follows playback; a retake replaces one slide only after confirmation, and the other slides stay unchanged. | 24 steps: record two slides, listen back, redo slide 1, choose the new or old take, check both slides. |
| **Speech habit analysis.** As a presenter, I want to review my speaking pace, time per slide, filler words and pauses, so that I can identify sections to shorten and improve my delivery habits. | US‑05 | Words per minute is shown; filler words are underlined in the transcript, and non-fillers are not. | 4 steps in Review and Listen back. |
| **AI grading.** As a presenter who wants accurate numerical grading on my presentation, I want to receive a score that is within +/- 10 points of a score given by a human grader. | US‑12 | Overall and slide scores appear after scoring; the AI score is within ±10 of the script's blind human rating on the same rubric. | Blind survey (3 steps) plus 12 app steps: change the audience, update, read the scores and feedback. |
| **AI feedback consistency.** As a presenter who wants to receive written feedback on multiple practice presentations, I want the feedback to remain consistent for the same speech. | US‑04, US‑12 | Feedback points to the right moment, and "You said" plays the matching audio. The same speech should receive consistent written advice. | 6 steps to open feedback, navigate it and play quoted audio. §8 measures score repeatability. |
| **Q&A, target audience.** As a presenter who wants to prepare for questions on my presentation, I want to receive Q&A that reflects the target audience. | US‑06, US‑11 | Questions refer to specific slides; answers get relevant feedback; after the audience changes, new questions reflect it. | 20 steps: open Q&A, answer one question, change the audience, update the questions and compare. |

- **What we record.** Each step is marked Accepted, Rejected or Not Tested, with a satisfaction score (1–5) and, for failures, a severity (1 Severe, 2 Significant, 3 Moderate, 4 Minor).
- **Pass criteria.** A story passes for a tester when every step of its expected (positive) path is accepted and, for AI grading, the AI score is within ±10 of the script's blind human rating.

## Results

**Cycle 1, Nov 16** · a TA and a student from Team 5 · v10. Upload and practice, transcription and recording, and speech habit analysis met their criteria. AI grading mostly passed, but the human comparison was not done; consistency was not tested because the repeated-talk steps took too long; and the Q&A audience effect was not established. We then rewrote the steps from the tester's view, added prepared scripts with a blind human survey, and set the Cycle 2 grading rule (within 10 points).

**Cycle 2, Nov 23** · 2 testers (Team 9, Team 4) · [workbook][uat2]

| Frozen story | Tester 1 (Nov 23) | Tester 2 (Nov 23) | Notes |
| --- | --- | --- | --- |
| Upload slides, practice | Pass | Pass | Uses transcription steps 1–9, so not counted again below. Tester 2 asked for clearer cue and record icons. |
| Transcription and recording | **Fail** (22/24) | Pass (24/24) | Tester 1: switching between old and new takes lagged (severity 2). Tester 2 noticed slight lag. Fixed Nov 25 (`3890d9e`). |
| Speech habit analysis | Pass (4/4) | Pass (4/4) | Tester 1: the transcript and overall feedback overlapped while scrolling (severity 1). Pauses are not shown as their own result (deferred, Req & Spec US-05). |
| AI grading | 12/15 steps accepted | 15/15 steps accepted | 3 survey steps and 12 app steps. Tester 1: 2 app steps and the in-range survey branch not tested; the update button was hard to see (severity 3). UAT grading target missed. Only 7/36 blind ratings were within ±10 (§8.2). |
| AI feedback consistency | 6/6 steps accepted | 6/6 steps accepted | Repeatability of written feedback remains unmeasured. Tester 2: tap to read the full feedback worked on some screens only. |
| Q&A, target audience | **Fail** (19/20) | **Fail** (19/20) | Tester 1: questions changed little with the new audience (severity 1). Tester 2: "Tap to update" did not appear after the change (step 16 rejected); the new questions did reflect the audience. |
| **All steps** | **63 / 69** | **68 / 69** | |

## Findings and changes

| Finding | Severity | Status in the final build |
| --- | --- | --- |
| Lag when switching takes | 2 Significant | Fixed Nov 25 ([`3890d9e`][c-3890d9e]); saved reads made faster in the beta fixes (§7.3) |
| Unclear update controls | 3 Moderate | Fixed: finished feedback opens without an update step, and the overall score shows "Scoring…" while it updates |
| Q&A barely changes with the audience | 1 Severe | Not changed: each question is generated for the chosen audience, but stronger differences are future work |
| Overlap while scrolling | 1 Severe | Fixed in the final build. The transcript and overall feedback no longer overlap. |
| Hard-to-find Q&A | — | Fixed: Q&A opens from Overall Review and states when it unlocks; the tutorial shows the swipe up |
| Score criteria not explained | — | Improved: slide feedback shows the level reached on each criterion |

[uat1]: https://docs.google.com/spreadsheets/d/1msuddEecIikY6-PvD1mlmtFlIzOmrz8frR-_GfDpQ7U/edit
[uat2]: https://docs.google.com/spreadsheets/d/1Cgv01ChQ8Kkxf2cPh_sQf2blVMMV2QJ7aUWwFB3nPM8/edit
[c-3890d9e]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/3890d9e
