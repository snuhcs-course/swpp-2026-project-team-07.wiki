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
| Improve PDF-based AI feedback | Decide the types of AI feedback; consult the [existing AI feedback requirements](https://github.com/snuhcs-course/swpp-2026-project-team-07/blob/main/docs/ai-feedback.md#L106-L136). | 2026-10-16 (Friday) | 서연 |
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
- **Source:** “Meeting Iteration #2 10/14/26,” supplied by the user, with attendance and 3:00 PM meeting time confirmed in this chat.
