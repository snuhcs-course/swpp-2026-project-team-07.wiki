# Daily Standup Meeting Log

Team 07's meeting record, organized into a consistent format from the original Notion notes and kickoff notes. Earlier notes retain the topics and plans recorded at the time.

## Iteration 1 — Earlier meeting notes

### 2026-09-13 — Ideas worth investing time on

#### Participants and objective

- **Time / location / participants:** Zoom/ All participated
- **Objective:** Explore project ideas, their intended users, strengths and implementation concerns.

#### Agenda

- Compare five possible project ideas.

#### Notes

1. **Intrapersonal diary with friends and partners:** Share personal perspectives after spending time together. Potential users include couples, families and friends. Strengths discussed were social connection, a relatively simple concept and a potentially large user base. Concerns included the personal nature of a diary, the burden of daily writing, AI integration and database/server needs.
2. **Presentation feedback app:** Provide slides and a time limit, rehearse through a microphone, and receive feedback on the presentation, tone, diction and speed. Intended users include students and workers. Concerns included long presentation inputs, processing delay, feedback accuracy, security and storage.
3. **Location-based language learning:** Use places where the user spends time to generate relevant language exercises. Strengths included personalization and immersive learning. Concerns included adapting exercises to proficiency and inaccurate GPS tracking.
4. **Museum/exhibition AI tour guide:** Generate an interactive guide for a visit. The discussion raised usefulness compared with existing search tools, possible hallucinations and a small user base.
5. **Podcast highlighter:** Save quotes and find them through text rather than timestamps. Possible users include writers and journalists. Concerns included a similar existing feature, limited AI use and access/privacy issues around podcast audio.

#### Decisions

Decided on Presentation feedback app

#### Actions

No assigned action items or deadlines were recorded.

#### Next check-in

- **Next meeting:** Not recorded.
- **Source:** [Ideas worth investing time on](https://app.notion.com/p/3da828f8a6f380a8b001c7721066520c).

---

### 2026-09-23 — Addressing the Elephant in the room

#### Participants and objective

- **Time / location / participants:** Zoom All participated
- **Objective:** Review TA feedback and prepare the final proposal, task breakdown and Iteration 1 schedule.

#### Agenda

- User-story exercise and upcoming deliverables.
- TA feedback on usefulness, clarity, technical depth and feasibility.

#### Notes

- The user-story exercise due September 23 is marked “check” in the original to-do list.
- **Differentiation:** Compare Microsoft Speaker Coach and Yoodli with the proposed slide-and-speech feedback workflow. Clarify what the app adds beyond speaking speed or delivery feedback.
- **Evidence and scope:** Explain how insufficiently supported claims will be identified, and whether evidence comes from presentation materials or external sources. Describe how feedback connects a speech passage with a slide and explains the issue.
- **Technical approach:** Specify whether and how an LLM is used. Consider slide visuals and charts, and define how audio information would support any pace or intonation analysis.
- **Feasibility:** Test the full flow early with a short presentation. Check recognition quality, processing time and API cost; collect real presentation materials and human feedback early.
- **Reliability and priorities:** Stabilize saving, feedback review and repeated practice for user testing. Plan for API errors. TA feedback suggested placing Q&A and support for multiple devices after core presentation feedback.

#### Decisions

The note records TA recommendations and proposal tasks, without a separate final-decision record. The recommendations above are not presented as completed implementation.

#### Actions

| TO-DO | Requirements / expected output | Due date | Owner(s) |
| --- | --- | --- | --- |
| Team exercise: User Stories | Marked “check” in the source to-do list. | 2026-09-23 | Not recorded |
| Final proposal | Compare competitors; clarify evidence for unsupported claims, LLM use, technical flow and feasibility. Reference the [previous proposal](https://docs.google.com/document/d/1Qe2__swmNup3n4YEU-P3852P581e2B45DpaxI9LdElY/edit?tab=t.0). | 2026-09-25 | Not recorded |
| Task breakdown and Iteration 1 schedule | Prepare the [task breakdown](https://docs.google.com/document/d/1A41lPagrc4Z7c4sjQfiHlI7aTTpruAKfAiKhoDDO8Wg/edit?tab=t.0) and [project schedule](https://docs.google.com/spreadsheets/d/1UdtKHe8mqMDaoj7WWcHZbLKiX0N7DfYbuhVIsp6yKIQ/edit?gid=1533464390#gid=1533464390). | 2026-09-27 | Not recorded |

#### Next check-in

- **Next meeting:** Not recorded.
- **Source:** [Addressing the Elephant in the room](https://app.notion.com/p/3e4828f8a6f380ffbd4de61a4bf1eb00).

---

### 2026-09-23 — Requirements

#### Participants and objective

- **Time / location / participants:** Zoom/ All participated
- **Objective:** Outline the app's design, possible features and differentiation.

#### Agenda

- App design, core feature discussions, extra features and competitor comparison.

#### Notes

1. **App design:** Discuss how the app should look and whether different versions are needed.
2. **Features discussed:** PDF upload/loading; recording and transcription, with [CrisperWhisper](https://github.com/nyrahealth/CrisperWhisper) listed as a reference; analysis of logical inconsistencies between speech and slides; stuttering, filler words and recurring speaking habits; audience alignment; key-idea versus word-for-word transcripts; and redoing recordings.
3. **Extra features discussed:** Q&A, script upload, teammate collaboration and Korean support.
4. **Differentiation discussed:** Repeating long presentations is tedious; focused retries, slide-by-slide feedback and audience alignment could distinguish the app from Microsoft Speech Coach. Mobile use and a presentation focus were discussed in comparison with Yoodli's mock-interview focus.

#### Decisions

The note lists feature ideas and comparisons. It does not explicitly record a final priority decision or approval of the extra features.

#### Actions

No named owners or deadlines were recorded for these discussion items.

#### Next check-in

- **Next meeting:** Not recorded.
- **Source:** [Requirements](https://app.notion.com/p/3e4828f8a6f380a2bfe8e2f4ee3ab34f).

---

## Iteration 2

### 2026-10-11 — Iteration 2 Kickoff

**Created:** 2026-10-11  
**Updated:** Not recorded in the original notes

#### Participants and objective

- **Time / location:** MAnjok Coffee
- **Participants:** All participated
- **Objective:** Address the PR workflow, UI/UX and transcription issues discussed at kickoff, and set the next tasks and deadlines.

#### Agenda

- Stacked branches, multiple PRs and merge conflicts.
- UI/UX design and implementation.
- Transcription accuracy and AI feedback.
- Review of `AGENTS.md` and preparation of midterm slides.

#### Notes

- Stacked branches and multiple PRs were causing integration difficulties; conflicting versions were noted across PRs #17–#24.
- The current UI/UX needs improvement for future use. The discussion favored a minimal design and PDF previews in place of the carousel.
- Transcription accuracy needs improvement. Two approaches were discussed: an additional AI layer to analyze and correct errors, and/or improvements to transcription itself. The notes do not select a final approach.
- The transcription task calls for a before-and-after improvement report and transcript cleanup, with `영점영오 → 0.05` as an example. “Reverse Engineering…” is also listed as an approach to investigate.
- AI feedback improvement starts with deciding what types of feedback the AI should give, using the existing GitHub requirements document.
- Individual completed-work updates and task completion status were not recorded.

#### Decisions

| Issue | Resolution / agreed next step |
| --- | --- |
| Stacked branches and multiple PRs | Keep one active pull request per person at a time. |
| Conflicting versions across PRs #17–#24 | 인준 will handle the merge conflicts. No completion date was recorded. |
| UI/UX quality | Follow a minimal design philosophy, use PDF previews in place of the carousel, and prepare the app-wide design by October 14. |
| Transcription accuracy | Investigate an AI correction layer and/or improvements to transcription itself. Final approach remains open. |
| Agent instructions | Review `AGENTS.md`; the review is listed as a to-do. |

#### Actions

| TO-DO | Requirements / expected output | Due date | Owner(s) |
| --- | --- | --- | --- |
| Resolve PR merge conflicts | Handle conflicting versions across PRs #17–#24. | Not recorded | 인준 |
| Make UI/UX design | Full app-wide design; minimal design philosophy and PDF previews. | 2026-10-14 (Wednesday) | 주영, 재원, 인준 |
| Implement UI/UX | Implementation task; further requirements were not recorded. | 2026-10-15 (Thursday) | Not recorded |
| Improve transcription (“Wispr Improvement” in the notes) | Before-and-after improvement report; transcript cleanup such as `영점영오 → 0.05`; investigate the listed approaches. | 2026-10-16 (Friday) | 서연, 인준 |
| Improve PDF-based AI feedback | Decide the types of AI feedback; consult the [existing AI feedback requirements](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/42c2154a54e209f4c9e931fd4db5777d6816c3d6/docs/ai-feedback.md#L106-L136). | 2026-10-16 (Friday) | 서연 |
| Prepare midterm slides | Further requirements were not recorded. | 2026-10-19 (Monday) | All |
| Review `AGENTS.md` | Review the [repository's agent instructions](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/main/AGENTS.md). | 2026-10-19 (Monday) | All |

#### Next check-in

- **Next meeting:** 2026-10-14 (Wednesday), after LAB. Exact time and location were not recorded.
- **Source:** Iteration 2 Kickoff Meeting Notes, created October 11, 2026; supplied PDF, pages 1–2.

---

### 2026-10-14 — Iteration 2 Meeting

**Created:** 2026-10-14  
**Updated:** 2026-10-14

#### Participants and objective

- **Time:** 3:00 PM (Asia/Seoul).
- **Location:** Not recorded.
- **Participants:** Everybody attended.
- **Objective:** Review UI implementation, select the UI design, and agree on requirements and work due Friday midnight.

#### Agenda

- UI implementation and design selection.
- AI feedback requirements.
- Additional UI screens and recording layout.
- Transcription accuracy, filler words and pauses.
- Iteration 2 documentation and GitHub Wiki review.

#### Notes

- Jooyoung and Jaewon reported UI implementation work. The team selected the “jaws” UI design, as named in the supplied notes.
- The team reviewed requirements and the work to implement by Friday midnight.

**AI feedback — Seoyeon**

- Identify differences between slide content and spoken content, especially when presenting graphs.
- Suggest time allocations per slide after analyzing the slides, using the required total presentation duration.
- Provide manual grammar checking in a Grammarly-style interface.
- Adapt the transcript to a fixed audience.
- Identify repeated terms and filler words.
- Provide cues; further details were not recorded.
- Summarize the overall problems for review in four main lines.
- Include audience Q&A; further details were not recorded.

**UI additions — Jaewon**

- Add a Final Review screen with feedback on the full presentation.
- Add horizontal recording.

**Transcription (“Whispr” in the notes) — Injoon**

- Improve transcription accuracy.
- Detect filler words and pauses.

**GitHub documentation — Jooyoung**

- Review the Iteration 2 documents, design, architecture, Wiki and AI collaboration/use records.

These are meeting requirements and planned work. Apart from the reported UI implementation work, completion status and blockers were not recorded.

#### Decisions

| Issue | Resolution / agreed next step |
| --- | --- |
| UI design | Select the “jaws” UI design. |
| Implementation deadline | Complete the discussed work by Friday midnight. |
| Work ownership | Seoyeon: AI feedback; Jaewon: UI additions; Injoon: transcription; Jooyoung: GitHub documentation review. |

#### Actions

| TO-DO | Requirements / expected output | Due date | Owner(s) |
| --- | --- | --- | --- |
| Implement AI feedback requirements | Slide/speech differences, especially graphs; per-slide time allocation using the required presentation duration; manual grammar checking; fixed-audience transcript adaptation; repeated terms and filler words; cues; four-line problem summary; audience Q&A. | 2026-10-16 (Friday), midnight, as recorded in the notes | Seoyeon |
| Add UI features | Final Review screen for full-presentation feedback; horizontal recording. | 2026-10-16 (Friday), midnight, as recorded in the notes | Jaewon |
| Improve transcription | Better transcription accuracy; filler-word and pause detection. | 2026-10-16 (Friday), midnight, as recorded in the notes | Injoon |
| Review GitHub documentation | Iteration 2 documents, design, architecture, Wiki and AI collaboration/use records. | 2026-10-16 (Friday), midnight, as recorded in the notes | Jooyoung |

#### Next check-in

- **Next meeting:** Not recorded.
- **Source:** “Meeting Iteration #2 10/14/26,” supplied by the team, with attendance and 3:00 PM meeting time confirmed by the team.

---

### 2026-10-16 — Iteration 2 Implementation Review (Zoom)

**Created:** 2026-10-17
**Updated:** 2026-10-17

#### Participants and objective

- **Time / location:** 10:00 PM (Asia/Seoul), Zoom.
- **Participants:** Everybody attended.
- **Objective:** Review implementation progress and agree on follow-up work before Monday's presentation.

#### Agenda

- Transcription and UI progress.
- Presentation feedback, scoring and review flow.
- Documentation and presentation readiness.

#### Notes

Each member's update combines the meeting notes with PR/source checks made October 17. Later additions are dated inline. Contributions include AI assistance recorded in the project's collaboration log.

**Injoon — audio transcription · [PR #30](https://github.com/snuhcs-course/swpp-2026-project-team-07/pull/30), merged October 16 at 11:27 PM KST**

- Compared Whisper-1, Scribe v2 and Gemini (recorded as “Gemini 3.5”; model name to confirm). In the reported trials, Whisper omitted fillers and Scribe captured them best at the lowest cost. Test conditions and measured costs were not recorded.
- Integrated Scribe v2 for rehearsal and Q&A-answer transcription, with word timestamps, filler-preservation settings and up to 100 vocabulary hints extracted from visited slides. Code-switching support was reported at the meeting; its recognition quality was not measured in this check.
- Added renewed audio/slide-hint consent, saved request options and recovery support, retained old Whisper transcripts, and fixed PDF imports containing NUL characters in extracted text.

**Jaewon — UI · [PR #29](https://github.com/snuhcs-course/swpp-2026-project-team-07/pull/29), merged October 16 at 11:07 PM KST**

- Implemented the Home carousel and presentation management, import-time duration/audience setup, light/dark themes, Full Review and slide Review, synchronized audio/transcript playback, and retakes with Keep/Overwrite comparison.
- Added the original audience Q&A flow: question generation, recorded answers and evaluation.
- Added rendering optimizations and PDF rotation within a portrait app. Smoothness and layouts across screen sizes were not revalidated.
- Remaining in this merged baseline: Back and previous-slide navigation are blocked during recording; Stop opens slide Review; presentation icons and the slide fold remain. Replacing icons with presentation title screens and removing the fold were requested changes.

**Seoyeon — AI feedback · [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-07/pull/28) and [PR #31](https://github.com/snuhcs-course/swpp-2026-project-team-07/pull/31), open/unmerged as checked October 17**

- Added grounded Must Cover/Go Deeper cues, presentation requirements and timing targets, recognition-only transcript corrections, evidence-linked slide feedback, and durable Q&A with saved identities and retry recovery.
- Integrated these features with Jaewon's UI before the meeting. The newer PR #31 combines that work with Injoon's Scribe implementation, preserving their respective contributions.
- Meeting discussion proposed overall presentation feedback and a small model to score it against a rating rubric.
- **October 17 additions:** automatic whole-presentation/per-slide rubric scoring, compact feedback and recovery improvements, and editing an existing presentation's time and audience.
- PR #31 also implements the requested first-attempt flow: the first saved take opens Full Review, where individual slides can be selected; later takes open slide Review, with retake comparison handled separately. [Routing source](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/f1af9dd9737e2ac9adbe8a45186f0e2722863e60/mobile/src/domain/run.ts#L143).
- “Slides assessed” counts recorded slides with completed, current, verified feedback. Rubric scores are a separate measure. [Count definition](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/f1af9dd9737e2ac9adbe8a45186f0e2722863e60/mobile/src/features/feedback/selectedSlideFeedback.ts#L17).

**Jooyoung — documentation**

- Raised whether the many archives and validation documents should be kept. Retention remains unresolved; PR #31's collaboration-log consolidation does not settle that question.

The PR merges occurred after the meeting's 10:00 PM start. This documentation check inspected source and delivery status; it did not rerun application tests, device checks or provider benchmarks.

#### Decisions

- All follow-up work is due **October 17–18** for the presentation due **Monday, October 19**.
- Final agreement on the scoring rubric and documentation-retention policy was not recorded.

#### Actions

Updated October 17 after team corrections and repository checks. Individual task assignments were not recorded.

| Follow-up | Due date |
| --- | --- |
| Resolve recording navigation and review the remaining title-screen, fold and screen-size changes. | 2026-10-17–18 |
| Validate PR #31's scoring, editable settings and first-attempt review flow. | 2026-10-17–18 |
| Investigate delayed transcripts, AI feedback, audience Q&A and cues; results should appear promptly. | 2026-10-17–18 |
| Decide which archives and validation documents to retain. | 2026-10-17–18 |
| Prepare Monday's presentation. | 2026-10-17–18 |

#### Next check-in

- **Next meeting:** Not recorded.
- **Presentation due:** Monday, October 19, 2026.
- **Source:** User-supplied meeting notes and corrections, supplemented by the October 17 PR/source check.


## Iteration 3

### 2026-10-31 — Iteration 3 Kickoff

#### Participants and objective

  * Time / location: 2026-10-31 / Zoom
  * Participants: Injoon, Jaewon, Jooyoung, Seoyeon
  * Objective: Plan the Heuristic Evaluation (HE) build, in-class evaluation, follow-up fixes and Iteration 3 submissions.

#### Agenda

  * Assign backend and UI work for the HE build.
  * Prepare and freeze a testable app build.
  * Conduct the in-class Heuristic Evaluation.
  * Fix high-severity issues and prepare submission documents.

#### Notes

  * The timeline assigns Injoon and JooYoung to Iteration 3 work on branches. Specific tasks were not recorded.
  * Seoyeon is assigned backend work for the HE APK; Jaewon is assigned UI work for the HE APK.
  * The HE build plan includes bringing up the backend with Docker and making AI evaluation work end to end in the app.
  * UI fixes are to be made against the 10 usability heuristics.
  * Preparation for testing from a phone includes dummy data and test accounts, a server reachable from evaluation devices, an evaluator account sheet, a release APK and zip submission, and installation on a team device.
  * The schedule calls for freezing `main` as the HE build by end of day November 2, submitting a testable APK to eTL by 23:59 on November 3, and conducting the in-class evaluation on November 4.
  * After the evaluation, the team plans to fix severity 3–4 issues on branches and draft documents.
  * Iteration 3 submissions listed for November 6 are Requirements and Specifications (PDF), Project Schedule (XLSX), Heuristic Evaluation (XLSX), AI Collaboration Report (PDF), Testing Documentation (PDF), and Design Documents (PDF).

#### Decisions

Issue  | Resolution / agreed next step
--- | ---
HE APK preparation  | Prepare backend and AI evaluation for end-to-end use in the app, and make UI fixes against the 10 heuristics.
Build readiness  | Freeze `main` as the HE build by end of day November 2.
Heuristic Evaluation  | Submit a testable APK to eTL by 23:59 November 3; conduct the evaluation in class November 4.
Post-evaluation fixes  | Address severity 3–4 issues on branches and draft documents.
Iteration 3 submissions  | Submit the listed documentation by November 6.

#### Actions

TO-DO  | Requirements / expected output  | Due date  | Owner(s)
--- | --- | --- | ---
Prepare HE APK backend  | Bring up the Docker backend and support end-to-end AI evaluation in the app.  | Before `main` is frozen on 2026-11-02  | Seoyeon
Prepare HE APK UI  | Fix UI issues against the 10 heuristics.  | Before `main` is frozen on 2026-11-02  | Jaewon
Prepare phone-based evaluation  | Set up dummy data and test accounts, make the server reachable from evaluation devices, prepare an evaluator account sheet, build and submit the release APK and zip, and install the app on a team device.  | By 2026-11-03  | Not recorded
Freeze HE build  | Freeze `main` as the HE build.  | 2026-11-02, end of day  | Not recorded
Submit testable APK  | Submit the HE APK to eTL.  | 2026-11-03, 23:59  | Not recorded
Conduct Heuristic Evaluation  | Run the in-class evaluation.  | 2026-11-04  | Not recorded
Fix issues and draft documents  | Fix severity 3–4 issues on branches and draft documents.  | 2026-11-05  | Not recorded
Submit Iteration 3 documents  | Submit the six listed documents.  | 2026-11-06  | Not recorded

#### Next check-in

  * Next check-in: Group meeting after the in-class evaluation on November 4.
  * Source: [Iteration 3 Kickoff Meeting Notes](https://docs.google.com/document/d/1_dNZQzrv1dXr2LSaJnW1V2ihqfksQHPrCfbyzu5zHek/edit?tab=t.0).


## Iteration 4

### 2026-11-09 — Iteration 4 Kickoff (after class)

#### Participants and objective

  * Time: After class.
  * Location: Classroom
  * Participants: Injoon, Jaewon, Jooyoung, Seoyeon
  * Objective: Plan Iteration 4 work on user acceptance testing (UAT), AI feedback, UI improvements and documentation.

#### Agenda

  * Prepare the UAT sheet and review user stories.
  * Improve AI feedback consistency and generation time.
  * Clean up the UI based on heuristic evaluation (HE) feedback.
  * Update and organize project documentation.

#### Notes

**UAT sheet — Jooyoung (PM)**

  * The team rewrote the user stories together.
  * The team noted a mismatch between feature impact and risk: high-impact features are currently considered low risk, while low-impact features are considered high risk.
  * Slide upload, practice, transcription and recording support other features such as AI feedback and Q&A. Although these core features worked when tested alone, the team will test their usability during Cycle 1.
  * Current concerns include inconsistent AI feedback for the same speech and harsher AI grading of Korean presentations.
  * The team will independently grade presentations using the same rubric and compare its scores with the app's, aiming for a difference within ±10 points. The goal is for the app to provide feedback consistently with a human third party who can notice issues the presenter may miss.
  * The team will try this evaluation method in Cycle 1 and improve the methodology for Cycle 2 if needed.
  * Jooyoung will write the specific UAT steps.

**AI feedback generation — Seoyeon**

  * The team discussed ideas and hypotheses for making feedback generate faster.
  * These will be tested over the weekend before in-class UAT.

**UI cleanup — Jaewon**

  * HE feedback included:
    * “Screen felt somewhat cluttered with a lot of text.”
    * Add an onboarding screen explaining the steps.
    * Show a spinner or progress indicator while the presentation is analyzed.
    * Reduce the perceived wait for AI feedback generation.
  * UI cleanup is planned before in-class UAT.
  * A frontend guideline will be shared with Seoyeon. The team noted that backend changes had previously affected the frontend and agreed that communication needs to be effective.

**Documentation — Injoon**

  * Rewrite the README to reflect the current app after the UI cleanup.
  * Finish documentation cleanup and organization by the end of Iteration 4.

#### Decisions

Issue  | Resolution / agreed next step
--- | ---
UAT user stories  | Rewrite them together.
Core feature usability  | Test slide upload, practice, transcription and recording during Cycle 1.
AI feedback evaluation  | Compare app scores with team members' rubric-based scores, aiming for a difference within ±10 points; try the method in Cycle 1 and revisit it for Cycle 2.
Faster AI feedback  | Test proposed ideas over the weekend before in-class UAT.
UI improvements  | Address the HE feedback before in-class UAT.
Frontend/backend coordination  | Share frontend guidelines and communicate backend changes effectively.
Documentation  | Update the README after UI cleanup and finish organizing documentation by the end of Iteration 4.

#### Actions

TO-DO  | Requirements / expected output  | Due date  | Owner(s)
--- | --- | --- | ---
Prepare UAT sheet  | Rewrite user stories together and write specific UAT steps.  | 2026-11-13  | Jooyoung
Evaluate UAT method  | Try rubric-based team grading and compare scores with the app; revisit the methodology for Cycle 2.  | Cycle 1; exact date not recorded  | Team
Test faster AI feedback ideas  | Test proposed ideas before in-class UAT.  | Before in-class UAT; exact date not recorded  | Seoyeon
Clean up UI  | Address clutter, add onboarding and analysis progress indication, and reduce the perceived wait for feedback. Share frontend guidelines.  | Before in-class UAT  | Jaewon
Clean up documentation  | Rewrite the README to reflect the current app and organize documentation.  | 2026-11-20  | Injoon

#### Next check-in

  * Next check-in: In-class UAT; date not recorded.
  * Source: User-supplied notes titled “Iteration 4 kickoff meeting 11/09 (after class).”

# Iteration 5 Kickoff

2026-11-19 · Iteration 5

**Created:** 2026-11-19  
**Updated:** Not recorded

#### Participants and objective

- **Time / location:** Zoom. Time not recorded.
- **Participants:** Injoon, Jaewon (Jay) and Seoyeon are identifiable in the transcript. Full attendance was not recorded.
- **Objective:** Confirm the baseline for Iteration 5, coordinate the Iteration 4 handoff, and prepare for alpha testing and UAT Cycle 2.

#### Agenda

- Integration of demo v10 and the Korean UI and feedback changes.
- Iteration 4 submission and ONE Store registration proof.
- Alpha pre-survey, in-class scenarios and UAT Cycle 2.

#### Notes

- The team confirmed that the demo v10 UI and AI feedback had merged into `main`. [PR #60](https://github.com/snuhcs-course/swpp-2026-project-team-07/pull/60)
- A team member reported that an English rehearsal produced Korean feedback while its evidence quotes remained in English. The team discussed preserving those quotes when the feedback language changes.
- Alpha testers should bring a PDF on a topic they know. The team estimated 5–10 minutes for setup, ending when the tester has configured the rehearsal and can see slide cues and the recording control. The team entered 45 minutes as a provisional estimate for the five scenarios. The OpenRouter cost estimate remained open.
- The team selected five alpha scenarios: recording while advancing slides; replaying with a slide-aligned transcript; replaying the moment cited by feedback; using per-slide scores to decide where to focus; and audience-specific Q&A. PDF import is part of setup. Detailed scenario steps remained to be written.
- Injoon reported that the README update was in progress and that the testing documentation needed an update. The transcript did not capture a full round of individual status updates.

#### Decisions

| Issue | Resolution / agreed next step |
| --- | --- |
| UI integration | Start from the updated `main`. Jaewon will open one PR for the UI changes, then Seoyeon will add the Korean changes to that PR. |
| Korean and English support | The team favored one app with an English/Korean choice available from the first screen. The selected language should control the UI and feedback, while users can rehearse in a different language. How the app should use the device language remained open. |
| Iteration 4 submission | If the redesign is still pending, submit the current baseline and carry the redesign into Iteration 5 for alpha testing. November 20 at 15:00 KST was proposed as an internal cutoff. |
| Alpha pre-survey | Submit one response for the team. Use the five selected scenarios and refine the detailed test steps. |
| UAT Cycle 2 | The team proposed two or three short Korean sample presentations with scripts divided by slide. Testers would judge whether the scores were reasonable and whether cited evidence supported them, giving a reason for disagreement. Google Forms versus HTML, and whether to reveal the score before judgment, remained open. A separate proposal would compare Q&A for elementary students and professionals using the same sample presentation. |

#### Actions

| TO-DO | Requirements / expected output | Due date | Owner(s) |
| --- | --- | --- | --- |
| Open the UI PR | Apply the redesign on the updated `main` and hand off the PR for localization. | 2026-11-20 target discussed; 2026-11-21 fallback discussed | Jaewon |
| Add Korean UI and feedback support | Add the language changes to the same PR and preserve evidence quotes in the spoken language. | Before alpha testing; 2026-11-22 discussed as a target | Seoyeon |
| Update repository documentation | Update the README and testing documentation for the current baseline. | README for the 2026-11-20 submission; testing documentation due date not recorded | Injoon |
| Finish the alpha pre-survey | Submit one team response and flesh out the five scenarios, setup instructions and cost estimate. | Not recorded | Not recorded |
| Prepare ONE Store proof | Capture the registration proof for submission to eTL. | 2026-11-22 at 23:59 KST. [Course announcement](https://swpp2026fall.slack.com/archives/C0BUL8N1864/p1794617440997969) | Not recorded |
| Prepare UAT Cycle 2 materials | Draft sample slides, Korean scripts divided by slide and a questionnaire for score agreement and evidence relevance. | Before the planned 2026-11-23 session | Not recorded |
| Publish the kickoff minutes | Add the dated meeting record to the team repository. | Not recorded | Injoon |

#### Next check-in

- **Next meeting:** Not recorded. The team discussed UAT Cycle 2 for Monday, 2026-11-23.
- **Source:** Team kickoff transcript, 2026-11-19. See the [Iteration 5 Kickoff](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/iteration-5-demo/docs/meetings/2026-11-19-iteration-5-kickoff.md).

## Iteration 5

### 2026-11-19 — Iteration 5 Kickoff


**Created:** 2026-11-19\
**Updated:** Not recorded

#### Participants and objective

- **Time / location:** Zoom. Time not recorded.
- **Participants:** Injoon, Jaewon (Jay) and Seoyeon are identifiable in the transcript. Full attendance was not recorded.
- **Objective:** Confirm the baseline for Iteration 5, coordinate the Iteration 4 handoff, and prepare for alpha testing and UAT Cycle 2.

#### Agenda

- Integration of demo v10 and the Korean UI and feedback changes.
- Iteration 4 submission and ONE store registration proof.
- Alpha pre-survey, in-class scenarios and UAT Cycle 2.

#### Notes

- The team confirmed that the demo v10 UI and AI feedback had merged into `main`. [PR #60](https://github.com/snuhcs-course/swpp-2026-project-team-07/pull/60)
- A team member reported that an English rehearsal produced Korean feedback with its evidence quotes still in English. The team discussed preserving those quotes when the feedback language changes.
- Alpha testers should bring a PDF for a topic they know. The team estimated 5–10 minutes for setup, ending when the tester has configured the rehearsal and can see slide cues and the recording control. The team entered 45 minutes as a provisional estimate for the five scenarios. The OpenRouter cost estimate was still open.
- The team selected five alpha scenarios covering recording while advancing slides, replay with a slide-aligned transcript, replaying the moment cited by feedback, using per-slide scores to identify where to focus, and audience-specific Q&A. PDF import is part of setup. Detailed scenario steps remained to be written.
- Injoon reported that the README update was in progress and identified the testing documentation as needing an update. The transcript did not capture a full round of individual status updates.

#### Decisions

| Issue | Resolution / agreed next step |
| --- | --- |
| UI integration | Start from the updated `main`. Jaewon will open one PR for the UI changes, then Seoyeon will add the Korean changes to the same PR. |
| Korean and English support | The team favored one app with an English/Korean choice available from the first screen. The chosen language should control the UI and feedback, while users can rehearse in a different language. How the app should use the device language remained open. |
| Iteration 4 submission | If the redesign is still pending, submit the current baseline and carry the redesign into Iteration 5 for alpha testing. November 20 at 15:00 KST was proposed as an internal cutoff. |
| Alpha pre-survey | Submit one response for the team. Use the five selected scenarios and refine the detailed test steps. |
| UAT Cycle 2 | Proposed using two or three short Korean sample presentations with scripts divided by slide. Testers would judge whether the scores were reasonable and whether the cited evidence supported them, with a reason for disagreement. Google Forms versus HTML and whether to reveal the score before judgment remained open. A separate proposal would compare Q&A for elementary students and professionals using the same sample presentation. |

#### Actions

| TO-DO | Requirements / expected output | Due date | Owner(s) |
| --- | --- | --- | --- |
| Open the UI PR | Apply the redesign on the updated `main` and hand off the PR for localization. | 2026-11-20 target discussed. 2026-11-21 fallback discussed. | Jaewon |
| Add Korean UI and feedback support | Add the language changes to the same PR and preserve evidence quotes in the spoken language. | Before alpha testing. 2026-11-22 was discussed as a target. | Seoyeon |
| Update repository documentation | Update the README and testing documentation for the current baseline. | README for the 2026-11-20 submission. Testing documentation due date not recorded. | Injoon |
| Finish the alpha pre-survey | Submit one team response and flesh out the five scenarios, setup instructions and cost estimate. | Not recorded | Not recorded |
| Prepare ONE store proof | Capture the registration proof for submission to eTL. | 2026-11-22 at 23:59 KST. [Course announcement](https://swpp2026fall.slack.com/archives/C0BUL8N1864/p1794617440997969) | Not recorded |
| Prepare UAT Cycle 2 materials | Draft sample slides, Korean scripts divided by slide and a questionnaire for score agreement and evidence relevance. | Before the planned 2026-11-23 session | Not recorded |
| Publish the kickoff minutes | Add the dated meeting record to the team repository. | Not recorded | Injoon |

#### Next check-in

- **Next meeting:** Not recorded. The team discussed UAT Cycle 2 for Monday, 2026-11-23.
- **Source:** Team kickoff transcript, 2026-11-19.
