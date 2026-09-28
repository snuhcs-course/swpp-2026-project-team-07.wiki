# Requirements & Specifications

**OutLoud — Team 07 (치르치르)** · Iteration 1 · Version 1.0 · 2026-09-28

This is the initial specification derived from the submitted final proposal and schedule. It describes intended behavior, not completed implementation. Acceptance scenarios below have not been executed as part of this documentation update. See [Design Documentation](Design-Documentation) for implementation design.

## Document revision history

| Version | Date | Major changes |
| --- | --- | --- |
| 1.0 | 2026-09-28 | Establish the final-proposal scope; define user stories, acceptance scenarios, quality requirements, and UI flows for Iteration 1 and later iterations. |

The earlier [Requirements](Requirements) page preserves the four attributed exercise stories. The specification below expands and refines them; new wording is not attributed to individual teammates. In particular, filler-related behavior is conditional on validation, as required by the final proposal.

## Project abstract

OutLoud is an Android app for practicing presentations with PDF slides. A presenter imports a deck, optionally describes the audience, and records a rehearsal while navigating slides. The app associates speech with the slides shown, then provides per-slide audio replay, a detailed transcript, separate key-ideas summaries, and feedback. Delivery feedback includes speaking speed and time per slide; other speaking-habit measures are enabled only when testing supports their reliability. Content feedback uses slide images and speech to identify possible inconsistencies or unclear explanations and links suggestions to supporting slide and recording evidence. Users can rehearse the full presentation or selected slides, preserve earlier attempts, and compare the same slide across attempts. The initial prototype tests the PDF-to-feedback flow. Later iterations add richer review, retries, comparison, and reliability improvements. Slides are the reference for consistency checks; the MVP does not externally fact-check claims.

## Customers and context

| Customer | Specific situation | Need |
| --- | --- | --- |
| University student | Preparing a class presentation alone | Locate weak slides and practice them again without repeating the whole deck. |
| Industry professional | Explaining a technical topic to nontechnical clients | Identify terminology or explanations that may need clarification for the stated audience. |
| Startup founder | Rehearsing a pitch with charts and a time limit | Check that spoken claims match the deck and review time spent on each slide. |

The primary actor is the presenter using their own Android phone. Audience members are described as context; they do not need accounts or participate live. Human reviewers assess quality during development, not during normal automatic feedback generation.

## Competitive landscape

This comparison describes documented capabilities, not an exhaustive product test. “Not established” means the cited sources do not establish that exact workflow; it does not mean the feature is absent. OutLoud entries are planned behavior.

| Capability | Microsoft Speaker Coach | Yoodli | OutLoud target |
| --- | --- | --- | --- |
| Rehearsal feedback | Documents pace, fillers, repeated language, and detecting reading from slides [C1] | Documents speech practice and screen sharing during practice [C2] | Pace and per-slide duration; additional delivery signals only after validation |
| Feedback involving presentation content | Documents slide-reading feedback [C1] | Documents rubric-based screen-sharing evaluation [C3] | Slide-image and speech consistency checks with evidence references |
| Selected-slide retry with preserved attempts and same-slide comparison | Exact combined workflow not established by C1 | Exact combined workflow not established by C2–C3 | Explicit core workflow: retry selected slides, then compare their audio, transcript, and feedback |

The intended differentiation is the connected per-slide review → focused retry → same-slide comparison workflow. Generic AI speaking feedback alone is not the differentiation.

Sources checked 2026-09-28: [C1: Microsoft Speaker Coach](https://support.microsoft.com/en-us/powerpoint/rehearse-your-slide-show-with-speaker-coach), [C2: Practice with Yoodli](https://support.yoodli.ai/en/articles/9550465-practice-with-yoodli), [C3: Yoodli Screensharing Goals](https://support.yoodli.ai/en/articles/11591789-screensharing-goals).

## Scope and delivery stages

| Stage | Scope |
| --- | --- |
| Iteration 1 — planning and prototype | One runnable flow: PDF import → slide viewing and recording → timestamped transcription → slide alignment → initial evidence-linked feedback. Collect initial quality, processing-time, and cost observations. |
| Iteration 2 — core workflow | Detailed transcript and separate key ideas, saved attempts, slide review, full/selected-slide retries, same-slide comparison, delivery measures, and feedback-reference checks. |
| Iteration 3 — quality and evaluation | Improve feedback using human review, audience suitability, annotated transcription evaluation, and heuristic evaluation. Select and freeze UAT stories by the end of this iteration. |
| Iteration 4 — hardening | Complete committed features, deletion controls, interrupted-upload/analysis recovery, duplicate-request handling, and UAT. |
| Iteration 5 — release and beta | Student beta testing, interviews, retry-outcome evaluation, and fixes. |

**Core constraints:** Android; PDF input; English-first rehearsal; presentation practice on the phone; automatic post-rehearsal processing. An optional audience description is part of the core plan, while its feedback quality is refined later. No real-time feedback requirement is introduced.

**Conditional or deferred:** fillers, repetitions, and false starts require evidence of reliable preservation and detection. Stuttering detection requires separate validation and is optional. Audience Q&A, script uploads, teammate collaboration, Korean support, PPTX input, and export are not MVP commitments. No external factual verification or requirement to explain every slide element is included.

## Functional requirements: user stories and acceptance criteria

All core stories below describe intended final-product requirements. The iteration column identifies the initial delivery target, not verified completion. Each criterion is a planned acceptance scenario. AI semantic quality is evaluated with human review in addition to deterministic reference checks.

### US-01 — Import and inspect slides (core; Iteration 1)

As a presenter, I want to import and navigate a PDF presentation, so that I can rehearse using my own slides.

- **AC-01a:** Given a valid three-page PDF, when I import it, then the app shows three slides in their original order and lets me move between them.
- **AC-01b:** Given a corrupt, encrypted/unsupported, or non-PDF file, when I import it, then the app explains the failure and allows another selection without creating a ready-to-practice deck.

### US-02 — Record a slide-based rehearsal (core; Iteration 1)

As a presenter, I want to record my speech while changing slides, so that I can later review what I said on each slide.

- **AC-02a:** Given a loaded deck and microphone permission, when I record while visiting slides 1, 2, then 1 again, then one attempt retains the audio and all three ordered slide visits on the audio timeline.
- **AC-02b:** Given microphone permission is denied, when I select Record, then recording does not start and the app explains how to grant permission or return to the deck.

### US-03 — Review a transcript and replay audio (core; prototype Iteration 1, full view Iteration 2)

As a student preparing a presentation, I want to review each slide's transcript and recording, so that I can inspect the parts that need improvement.

- **AC-03a:** Given a processed attempt with speech on slide 2, when I open slide 2 and select a transcript segment, then the app displays that segment and plays its linked audio interval from that attempt.
- **AC-03b:** Given a visited slide with no recognized speech, when I review it, then the app distinguishes unavailable/no recognized transcript from successful speech recognition and still allows available audio replay.

### US-04 — Read separate key ideas (core; Iteration 2)

As a presenter, I want a short summary alongside the detailed transcript, so that I can quickly review the main ideas without losing the original wording.

- **AC-04:** Given an analyzed slide, when I switch between Transcript and Key ideas, then the detailed recognized words remain unchanged and the summary appears as a separately labeled AI-generated view.

### US-05 — Review evidence-linked content feedback (core; prototype Iteration 1, refinement Iterations 2–3)

As a presenter, I want suggestions grounded in my slides and speech, so that I can review possible inconsistencies and improve unclear explanations.

- **AC-05a:** Given an evaluation slide stating “Revenue increased by 20%” and a clear recording saying “Revenue decreased by 20%” about the same period, when analysis completes, then feedback should identify the possible mismatch, show the slide evidence and speech interval, explain the issue, and suggest checking or correcting the explanation. Human review determines whether the interpretation is correct.
- **AC-05b:** Given an AI result referencing a nonexistent slide or an out-of-range audio interval, when the backend validates it, then the result is not published as a valid evidence-linked suggestion.
- **AC-05c:** Given a rehearsal of slides 2–3 only, when content feedback is generated, then slides outside the selected range are not flagged as missing explanations. Decorative or irrelevant elements need not be spoken aloud.

### US-06 — Review delivery measurements (core measures; Iterations 1–2)

As a presenter, I want to review speaking speed and time per slide, so that I can identify sections to shorten or practice more.

- **AC-06a:** Given a deterministic fixture with 60 recognized words in a 30-second slide interval, when pace is calculated, then the displayed elapsed-time rate is 120 words/minute and the slide duration is 30 seconds.
- **AC-06b:** Given no valid speech or a zero-duration interval, when I review statistics, then unavailable pace is labeled unavailable rather than shown as a misleading normal score. Pause measurements are labeled with the configured detection rule.
- **AC-06c (conditional):** Given a filler/repetition/false-start detector has passed the team's documented pilot gate, when a labeled example is analyzed, then detected events link to the relevant audio; otherwise that category remains unavailable rather than claiming reliable detection.

### US-07 — Adapt explanations to an audience (core; Iteration 3)

As a business presenter, I want feedback on language that may be unfamiliar to my stated audience, so that I can explain my ideas more clearly.

- **AC-07a:** Given the audience description “nontechnical clients” and an explanation using “p95 latency” without defining it, when audience feedback is generated, then it should identify the term, link to the explanation, and suggest a plain-language clarification. Human review assesses usefulness and correctness.
- **AC-07b:** Given no audience description, when I request analysis, then regular feedback remains available and the app does not invent a specific audience profile.

### US-08 — Retry without losing previous work (core; Iteration 2)

As a presenter, I want to rehearse the whole deck or selected slides again, so that I can improve weak sections while keeping my earlier attempts.

- **AC-08a:** Given attempt A for slides 1–3, when I select slide 2 and complete a retry, then a distinct attempt B contains slide 2 and new audio/results, while A's audio, transcript, and feedback remain unchanged.
- **AC-08b:** Given no slides are selected, when I open retry setup, then Start remains unavailable until I choose at least one slide or select the whole deck.

### US-09 — Compare the same slide across attempts (core; Iteration 2)

As a presenter, I want to compare recordings, transcripts, and feedback for the same slide, so that I can judge whether my revision helped.

- **AC-09a:** Given full attempt A and selected-slide attempt B both include slide 2 of the same deck, when I compare that slide, then both attempts' audio, transcripts, and feedback are available with clear attempt labels.
- **AC-09b:** Given two attempts do not share a slide from the same uploaded deck, when I select comparison, then the app explains that no comparable slide is available; it does not silently pair unrelated slide numbers.

### US-10 — Reopen saved attempts and recover analysis (core; Iterations 2–4)

As a presenter, I want saved rehearsals to reopen and failed analysis to be retryable, so that a network or model failure does not require another recording.

- **AC-10a:** Given a saved attempt, when I close and reopen the app and select it, then its available audio, transcript, and results reopen with the correct processing status.
- **AC-10b:** Given saved audio and a failed analysis, when I select Retry analysis after the service recovers, then analysis uses the same recording and preserves earlier attempts. Repeating the request does not create duplicate rehearsal attempts.

### US-11 — Delete rehearsal data (core; Iteration 4)

As a presenter, I want to delete an attempt or deck I no longer need, so that I can control the rehearsal data retained by the app.

- **AC-11a:** Given a deletion confirmation naming the selected attempt, when I cancel, then nothing is deleted; when I confirm, then its app-owned audio and derived data are removed and it is no longer reopenable.
- **AC-11b:** Given a deck with several attempts, when I request deck deletion, then the confirmation explains the associated attempts that will be deleted. Other decks and their attempts remain intact.

## Nonfunctional requirements

These are quality requirements and validation plans, not measured results. Numeric latency, semantic-accuracy, cost, file-size, and duration targets will be set from the Iteration 1 pilot rather than invented here.

| ID | Requirement | Verification |
| --- | --- | --- |
| NFR-01 — Data integrity | New attempts must not overwrite earlier attempts. Each evidence link must resolve to the correct deck, slide, attempt, and valid time interval. | Compare persisted records/files before and after retry; exercise invalid references and repeated slide visits. |
| NFR-02 — Responsiveness | Recording and slide navigation must remain usable without waiting for transcription or feedback. Long processing must expose a status and failure/retry state. | Observe the UI during slow-service and timeout tests on Galaxy S22/S23; measure processing latency separately. |
| NFR-03 — AI quality and transparency | Distinguish transcripts, AI summaries, measured statistics, and suggestions. Ambiguous evidence must be phrased as a review prompt; unavailable categories must not appear as zero issues. | Human review of clean, contradictory, noisy, and ambiguous examples; report missed issues and false warnings with denominators. |
| NFR-04 — Recovery | Saved audio must survive analysis failure. Retryable requests must avoid duplicate attempts and duplicate active analysis jobs. | Inject upload failures, timeouts, and duplicate requests; reopen persisted attempts. Recording interruptions are explicitly marked rather than reported as complete. |
| NFR-05 — Privacy and security | Rehearsals must be private to their authorized owner; API credentials stay server-side. Explain external AI processing before upload; provide deletion controls before beta. | Test cross-owner access denial, inspect distributed app/configuration for secrets, and verify deletion of app-owned originals and derivatives. Provider retention terms require review before beta. |
| NFR-06 — Compatibility and usability | Support the agreed Android build on Galaxy S22/S23; expose readable status/error text and distinguish recording from processing. | Device checks and task-based review of every screen/error path. Minimum Android version remains a build-validation decision. |
| NFR-07 — Cost and maintainability | Record model/version, processing duration, failure stage, and cost where available; avoid unnecessary repeated model calls for unchanged input. | Pilot report per rehearsal and stage; verify retries reuse successful intermediate artifacts. |

## User interface requirements

The following low-fidelity wireframes specify behavior and transitions. They are design sketches, not screenshots of completed software. A single phone screen shows one panel at a time; comparison may stack attempt panels vertically for readability.

```text
S1  LIBRARY                         S2  DECK / PRACTICE SETUP
+----------------------------+     +----------------------------+
| OutLoud       [Import PDF]  |     | < Library   Deck title     |
| Deck title · 3 slides       | --> | Slide thumbnails 1 2 3     |
| [Open]                     |     | Audience (optional)        |
| Empty? Import your slides. |     | [All slides] [Select]      |
| Import error / Try again   |     | [Start practice]           |
+----------------------------+     | [Attempt history]          |
                                   +----------------------------+

S3  RECORDING                       S4  PROCESSING / RECOVERY
+----------------------------+     +----------------------------+
| Recording  00:30  Slide 2/3 |     | Attempt A · Saved audio    |
|                            |     | Upload / Transcribe /      |
|        SLIDE IMAGE         | --> | Align / Analyze            |
|                            |     | Working... [Back to deck]  |
| [Previous] [Next] [Stop]    |     | Failed? [Retry analysis]   |
+----------------------------+     | [Replay available audio]   |
                                   +----------------------------+

S5  SLIDE REVIEW                    S6  RETRY / COMPARE
+----------------------------+     +----------------------------+
| < History  Attempt A       |     | Retry: choose slides       |
| Slide 2   [Play interval]  |     | [ ] 1  [x] 2  [ ] 3        |
| [Transcript] [Key ideas]   | --> | [Record new attempt]       |
| Pace / Duration / Pauses   |     | Compare slide 2: A / B     |
| Suggestion · Review issue  |     | A: audio/text/feedback     |
| Slide evidence / [Audio]   |     | B: audio/text/feedback     |
| Why / Suggested change    |     | [Change attempts]          |
| [Retry slides] [Compare]   |     +----------------------------+
+----------------------------+
```

```mermaid
flowchart TD
    S1[Library] -->|Import valid PDF| S2[Deck and setup]
    S1 -->|Invalid import| E1[Explain error and choose another file]
    E1 --> S1
    S2 -->|Start with selected slides and microphone permission| S3[Record and navigate slides]
    S2 -->|Permission denied or empty selection| E2[Explain and correct input]
    E2 --> S2
    S3 -->|Stop and save| S4[Upload and processing status]
    S3 -->|Interruption| E3[Mark incomplete and retain available recording]
    S4 -->|Results ready| S5[Slide review]
    S4 -->|Processing failure| E4[Saved audio and retry action]
    E4 -->|Retry analysis| S4
    S5 -->|Retry whole deck or selected slides| S2
    S5 -->|Choose two compatible attempts| S6[Same-slide comparison]
    S2 -->|Open history| H[Attempt history]
    H --> S5
    H -->|Delete| D[Confirm affected data]
    D -->|Cancel or deletion complete| H
```

| Screen | Allowed input and result | Invalid input or failure behavior |
| --- | --- | --- |
| S1 Library | Import PDF; open an existing deck. | Reject unsupported/unreadable file and keep existing decks. Upload limits must be displayed once established. |
| S2 Setup | Optional audience text; whole-deck or nonempty slide selection; open history. | No selected slide or missing permission blocks recording with an explanation. |
| S3 Recording | Navigate within the chosen slides and stop recording. Revisit events are retained. | Interruption marks the recording incomplete; no fabricated complete transcript/results. Leaving recording requires an explicit stop/discard decision. |
| S4 Processing | Inspect stage, return to deck, replay saved audio, retry failed processing. | Do not show failure as success; disable duplicate active retries and show the current job state. |
| S5 Review | Select slide/visit; play audio; read transcript, key ideas, and linked evidence. | Missing speech, pending/failed analysis, or unavailable metrics receive distinct labels. |
| S6 Retry/compare | Create a new attempt; choose two attempts sharing a deck/slide identity. | Explain incompatible attempts; do not replace either attempt's data. |
| History/deletion | Reopen saved attempts; confirm deletion of named data. | Cancellation preserves data; incomplete deletion is reported without claiming success. |

## Iteration 1 acceptance and open decisions

The Iteration 1 demonstration must execute US-01 → US-02 → initial US-03/US-05 on a short 3–5-slide presentation. A static wireframe does not satisfy the runnable-prototype requirement. AC-01, AC-02, AC-03, and AC-05 are initial checks; later stories remain requirements for subsequent iterations.

Before closing Iteration 1, record actual prototype successes/failures and decide the context-window size, pause detector/rule, supported recording format and upload limits, exact Gemini model, deployment/authentication approach, and quantitative quality/time/cost targets. Do not enable conditional delivery features without annotated evaluation. By the end of Iteration 3, identify the UAT story set and freeze it according to the course guideline.

## Sources

- `Team07_Final_Proposal.pdf`, supplied final submission, pp. 1–4: customers, Android/PDF scope, pipeline, conditional feedback, retries, evaluation, and development plan.
- `team07_schedule.xlsx`, supplied snapshot, `Schedule` rows 2–11 (Iteration 1), 12–27 (Iteration 2), 28–66 (Iterations 3–5): delivery-stage mapping. Planned tasks are not evidence of completion.
- `team07_tasks.pdf`, supplied Iteration 1 breakdown: requirements/design, prototype, integration/testing, and documentation tasks. Its implementation/setup effort grouping differs from the spreadsheet; no effort figures are rewritten in this specification.
- [2 — Requirements & Specifications Guidelines](https://myetl.snu.ac.kr/courses/305891/files/9307190), current eTL copy reviewed 2026-09-28: revision history, abstract, customers, competitors, at least five stories with acceptance criteria, nonfunctional requirements, UI wireframes and failures.
- [Project Overview](https://myetl.snu.ac.kr/courses/305891/modules/items/1634708), pp. 17–19: Iteration 1 planning and runnable end-to-end prototype.

AI assistance: Codex organized the supplied sources and drafted this specification. Planned scenarios and design elaborations are not experimental findings or teammate-authored quotations.
