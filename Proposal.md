# Initial proposal

Source-based documentation, updated 2026-09-23. The user identified this [Google Doc](https://docs.google.com/document/d/1Qe2__swmNup3n4YEU-P3852P581e2B45DpaxI9LdElY/edit?tab=t.0) as the initial proposal on 2026-09-23. The following text is from its live revision retrieved that day; it is not a verified September 18 submission snapshot. Later working decisions prioritize phone-only rehearsal; the laptop wording below is retained as initial-proposal history. At the September 23 intake, no revised proposal was supplied. Later draft tabs are now documented in [Proposal versions](Proposal-Revisions), with the [Injoon Edit draft](Revised-Proposal) transcribed separately. Initial-proposal text was checked again on September 25 and is unchanged.

## Project Name: OutLoud: Presentation Practice Companion App

### Team Information

7조 치르치르

박서연 [2022-16050]  ·   최재원 [2022-16822]

현주영 [2022-19898]   ·   전인준 [2022-10058]

### Target Customers

- University students, Industry workers, Startup founders  who have to prepare presentations under fixed time constraints.

- People who need feedback on their tone, diction, delivery and pace when presenting.

- Presenters who need to cut back on time but don’t know what to delete

### Motivation: A good presentation is defined on delivery more than the information in the slides.

- Problem: Practicing a presentation alone limits external feedback. Because the rehearsal environment is low-pressure and the presenter already knows what they intend to communicate, they may overestimate how clear their delivery is. Moreover, key points may not receive enough emphasis and explanations that seem obvious to the presenter may be missing. There might also be issues with pacing, diction, or clarity that may go unnoticed. Although feedback from friends and teammates would help, having someone go over every attempt is impractical, and quality of advice may vary.

- Idea: OutLoud analyzes a presenter’s presentation alongside their slides and provides specific feedback on delivery and unsupported claims. It also allows users to repeatedly rehearse and answer AI generated questions.

### Main Features

- Presentation practice: Upload PDF slides and set the language, audience, time limit, and optional rubric. Record a full or partial presentation with your selected slides. View slides on a mobile device or a laptop and use its microphone to record.

- AI feedback: Speech-to-text converts the rehearsal into a timestamped transcript, while the app records when each slide is displayed. The app aligns each spoken segment with its corresponding slide and uses an LLM to identify missing explanations, unclear reasoning, unsupported claims, and mismatches between slides and the spoken presentation. Feedback is given alongside timestamps and slides so users can pinpoint each moment.

- Review and retry: Review what you said or the associated slide references, then regenerate new feedback. Record another attempt and compare it with previous attempts.

- Audience Q&A: See potential questions on screen and hear them aloud. Answer verbally and respond to follow-ups based on your answers. Review whether your answer addressed the question.

### Example Flow

![Original OutLoud concept flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-07/assets/proposal-concept-flow.png)

Original embedded image from the initial proposal. This concept figure illustrates intended behavior, not implementation evidence. Its optional Q&A path describes the user journey; Q&A remains in the planned semester scope.

### Development Plan

- Iteration 1: Build a working recording-to-feedback prototype. Test English/Korean transcription and API cost.

- Iteration 2: Add full/section practice, corrections, saved attempts, and tests. Prepare the midterm demo.

- Iteration 3: Add spoken Q&A with follow-ups. Evaluate AI features, run heuristic evaluation, and freeze core acceptance tests.

- Iteration 4: Fix usability and reliability issues. Finish committed features before user acceptance testing.

- Iteration 5: Deploy for one week of student beta testing. Collect usage data and interviews, refactor, and retest.

Each iteration will include a working demo, TA review, updated documents, and an AI-use report. We will rotate the project manager.

### Test and Demo

- Testing: Rehearse our own presentations and recruit classmates. Compare English/Korean feedback and Q&A with human reviews. Test earphones, background noise, and failed requests.

- Comparison: Compare improvements after app feedback with those after recording playback.

- Demo: Use our project slides to show a rehearsal, a comment, a retry, and Q&A.

### Devices Needed

- Proposed request: One Samsung Galaxy S22 and one Galaxy S23. We will use our laptops for slides and our earphones for hands-free practice.

## Provenance

Wording retained from the live initial proposal, including historical laptop and device-request statements. These are not new confirmations of product scope or device availability. Source text re-read on 2026-09-23 before publication.

AI use: Codex converted the live text into Markdown headings/lists; it did not create new proposal claims or verify submission status.

