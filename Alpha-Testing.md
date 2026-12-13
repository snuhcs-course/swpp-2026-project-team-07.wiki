# Alpha Testing

Alpha test with three assigned classmates (Nov 30). Full context: [Testing Documentation](Testing-Documentation).

## Plan

- **Participants and setting.** Three classmates assigned to us through the course's alpha/beta sign-up, none of whom had used OutLoud before. One session on Nov 30, in class and in person, on the ONE Store build, with a team member observing.
- **Scenarios.** Five tasks based on the UAT stories: (1) record a presentation and check its transcripts, (2) read the AI feedback, (3) read and interpret the scores, (4) review speech habits, and (5) practice Q&A for a chosen audience.
- **What we record.** For each scenario: completion (unaided, with difficulty, or failed), where the tester got stuck, and their comments. Each tester then fills in the SUS questionnaire.
- **Pass criteria.** Each scenario is completed, unaided or with difficulty. No SUS target was set.
- **Feedback and bug handling.** Testers comment during the session and in the workbook. Each issue gets a severity on the UAT scale; the most severe are fixed first, before the beta where possible.

## Results

**Run:** Nov 30 · 3 testers · [Alpha workbook][alpha]

| Tester | Scenario outcomes | SUS score | Against criterion |
| --- | --- | ---: | --- |
| Tester 1 | 4 unaided, 1 with difficulty (Q&A) | 67.5 | Pass (5/5) |
| Tester 2 | 3 unaided, 2 with difficulty | 77.5 | Pass (5/5) |
| Tester 3 | 4 unaided, 1 with difficulty | 85.0 | Pass (5/5) |

All 15 scenario runs were completed: 11 unaided and 4 with difficulty.

## Findings and changes

| Finding | Severity | Status in the final build |
| --- | --- | --- |
| Q&A entry hard to find | 3 Moderate | Fixed in the beta fixes (§7.3) |
| Upload consent asked in the middle of use | 3 Moderate | Fixed in Build 99: consent on first launch ([`3bf30af`][c-3bf30af]) |
| Slide scores unclear (no maximum or criteria shown) | 3 Moderate | Improved: slide feedback shows the level reached on each criterion |
| First slide had no score | 4 Minor | Fixed: opening and closing slides are graded ([`c294a5d`][c-c294a5d]) |
| Mixed-language words in transcripts when speech is unclear | 4 Minor | Open |
| Recording seemed to stop when the screen locked | 4 Minor | Open: Android stops background microphone use |

[alpha]: https://docs.google.com/spreadsheets/d/1fELj5HecpkmochjR30NteAFvyFtfPWZFtb-Ic091qFw/edit
[c-3bf30af]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/3bf30af
[c-c294a5d]: https://github.com/snuhcs-course/swpp-2026-project-team-07/commit/c294a5d
