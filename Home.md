# OutLoud — Team 07

OutLoud is a presentation rehearsal companion that connects slides, spoken content, feedback and focused retries.

Team 07 (치르치르): 박서연 · 최재원 · 현주영 · 전인준

## Project documents

| Page | Contents and status |
| --- | --- |
| [Proposal](Proposal) | Initial proposal, including its original concept figure; historical scope is preserved |
| [Revised proposal](Revised-Proposal) | Source text of Proposal 2.2, explicitly a working draft |
| [Proposal versions](Proposal-Revisions) | Source links, meaningful changes and unresolved differences |
| [Requirements & Specifications](Requirements-&-Specifications) | Version 3.0: unchanged acceptance criteria, PR31 limits/feedback behavior, device findings and Iteration 3 work |
| [Design Documentation](Design-Documentation) | Rev.3.1: PR31 architecture, local run composition, upload/analysis flow and Iteration 3 roadmap |
| [Testing Documentation](Testing-Documentation) | Plan/results, CI evidence, reported findings, B09 retest and remaining checks |
| [Test Inventory](Test-Inventory) / [Story-to-Test Matrix](Story-Test-Matrix) | Test sources and criterion-level evidence/acceptance gaps |
| [User-story exercise](Requirements) | Historical four-story exercise with original member attribution |
| [TA feedback](TA-Feedback) | Original Korean feedback and a clearly marked recommended response tracker |
| [Project schedule](Project-Schedule) | Working Google Sheet and planning-status notes |
| [AI collaboration](AI-Collaboration) | Available AI-use evidence and disclosure limitations |
| [Documentation changes](Documentation-Changes) | Published-document history and source-monitoring policy |

## Current documentation status

Updated October 23, 2026. The implemented baseline is merged PR31 (`c4a3f48`). October 20 CI passed 548 mobile and 554 PostgreSQL backend tests. See Testing Documentation for evidence and its limits.

The published B09 branch fixes first-Redo recorder reuse and has separate October 20 automated/device results. It remains unmerged; the seven-second timer observation remains unreproduced. Reported AI/data repairs and the compact-request experiment retain their supplied-report status.

Requirements v3.0 retains the original acceptance criteria and records PR31 behavior, device findings and Iteration 3 work. Design Rev.3.1 describes PR31’s Scribe pipeline, saved settings/corrections, automatic analysis, selected slide takes and durable Q&A. The [September 28 design](Design-Documentation-Iteration-1), repository Iteration 1 design and submitted exports retain their historical status. Acceptance gaps remain open. Testing Documentation records measured coverage and the mobile shortfalls; human usefulness and current submission PDFs remain pending.

The proposal pages retain their original source status. Current code, tests and device checks do not establish production deployment, completed UAT or beta-user results. [Daily Standup Meeting Log](Daily-Standup-Meeting-Log) contains the published team meeting records.

Repository sources: [Requirements](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/e75854d8b678c305ad80559ff4daa87a8677428e/docs/requirements-and-specifications.md), [Design](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/e75854d8b678c305ad80559ff4daa87a8677428e/Design-Documentation.md), [Testing](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/e75854d8b678c305ad80559ff4daa87a8677428e/docs/testing.md).

## Source updates

An AI monitor checks the supplied Google sources daily at 09:00 Asia/Seoul and logs detected changes locally. It does not automatically publish changes to this Wiki. Agreed updates should be synchronized here explicitly; submitted exports remain historical snapshots.
