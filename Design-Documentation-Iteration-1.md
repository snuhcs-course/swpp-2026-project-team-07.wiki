> Historical September 28 design. Read [current Design Documentation](Design-Documentation) for Iteration 2.

# Design Documentation

**OutLoud — Team 07 (치르치르)** · Iteration 1 · Version 1.0 · 2026-09-28

This page describes the initial implementation design for the [Requirements & Specifications](Requirements-&-Specifications). The architecture follows the submitted final proposal; detailed entities, contracts, and algorithms below are the proposed realization of that scope. They are not claims that endpoints or integrations have already been deployed. Test cases and results belong in separate Testing Documentation; this page records design, rationale, and prototype learning status.

## Document revision history

| Version | Date | Major changes |
| --- | --- | --- |
| 1.0 | 2026-09-28 | Define architecture, component responsibilities, data model, API contracts, alignment/evidence rules, asynchronous processing, and Iteration 1 learning checkpoints. |

## 1. System architecture

OutLoud uses an Android client and a Python backend. The client captures presentation events and shows results; the backend owns persistent data, coordinates AI calls, and validates outputs. Transcription and analysis run outside interactive HTTP requests because their latency and failures must not block recording or navigation.

```mermaid
flowchart TD
    U[Presenter] --> APP[Android app
Expo + React Native + TypeScript]
    APP -->|HTTPS REST: deck, attempt, status, results| API[Django REST API]
    API --> DB[(PostgreSQL
identities, events, status, results)]
    API --> FILES[(Private file storage
PDFs, slide images, audio)]
    API --> JOBS[Durable background jobs]
    JOBS --> WORKER[Python processing worker]
    WORKER --> FILES
    WORKER --> DB
    WORKER -->|Audio| STT[Hosted OpenAI whisper-1]
    STT -->|Transcript and word timestamps| WORKER
    WORKER -->|Slide image, text, aligned speech, context| LLM[Gemini candidate model]
    LLM -->|Structured candidate suggestions and key ideas| WORKER
    WORKER --> VALIDATE[Reference and schema validation]
    VALIDATE --> DB
```

### Components and ownership

| Component | Responsibility in our code | External dependency or unresolved choice |
| --- | --- | --- |
| Android screens/navigation | Library, setup, recording, processing state, slide review, history, retry, comparison | Expo, React Native, TypeScript; exact PDF/audio libraries and compatible Android build to be validated |
| Recording controller | Start/stop capture; collect monotonic elapsed-time slide events; retain local file until upload acknowledgment | Android microphone permission and audio module |
| API/service layer | Validate requests and ownership; persist deck/attempt records; enqueue work; expose status/results | Python and Django REST |
| Slide preparation | Validate PDF, render ordered page images, extract available text, assign stable slide IDs | PDF renderer/text extraction library to be selected; image-only pages must retain visual input |
| Transcription adapter | Submit saved audio; preserve provider output separately; normalize word/time records | Hosted `whisper-1`, as specified in final proposal; fidelity requires pilot validation |
| Alignment/statistics | Associate words with slide visits; compute elapsed-time pace and durations; optional audio pause analysis | Pause-analysis library/rule remains a pilot decision |
| Analysis adapter | Build bounded per-slide input; generate separate key ideas and candidate suggestions | Gemini is the proposed candidate; exact model/version and configuration remain open |
| Evidence validator | Check schema, IDs, ranges, and transcript quotations before publishing | Our Python code; structural validity does not establish semantic correctness |
| Persistence/worker | Save immutable rehearsal inputs, version derived analyses, retry failed stages | PostgreSQL and private file storage; durable job implementation/provider not yet fixed |

### Architectural decisions and rationale

- **Client–server separation:** phones handle presentation interaction and audio capture; server-side adapters centralize model credentials, validation, and processing recovery.
- **REST with asynchronous status:** clients create resources and query job state. Continuous live AI feedback is outside MVP scope, so a WebSocket channel is not required initially. Polling interval/backoff is a prototype decision.
- **Hosted transcription:** follow the final proposal's `whisper-1` choice and test word timing and disfluency preservation before relying on either. Model output is recognized text, not a guaranteed verbatim record.
- **Image plus text analysis:** the model receives slide images to retain charts/diagrams, together with extracted text and aligned speech. Text extraction alone is not assumed sufficient.
- **Our code controls identity and evidence:** stable slide IDs and attempt IDs determine comparison and replay; the model does not select arbitrary files or assign authoritative timestamps.
- **Background processing:** persist the recording first, then process it. Successful stages can be reused after later-stage failure. Job retry is distinct from recording a new rehearsal.
- **Explicit uncertainty:** the UI labels uncertain content feedback as a possible issue; no structural validator is described as proof that an AI interpretation is true.

## 2. Data model

The following relational model is the proposed implementation contract. Primary IDs are opaque identifiers; page numbers are display/order fields, not cross-deck identities. Audio times are integer milliseconds from the start of the specific attempt recording.

```mermaid
erDiagram
    OWNER ||--o{ DECK : owns
    DECK ||--|{ SLIDE : contains
    DECK ||--o{ ATTEMPT : has
    ATTEMPT ||--|{ ATTEMPT_SLIDE : selects
    SLIDE ||--o{ ATTEMPT_SLIDE : identifies
    ATTEMPT ||--o{ SLIDE_VISIT : records
    SLIDE ||--o{ SLIDE_VISIT : displayed
    ATTEMPT ||--o{ ANALYSIS_RUN : processes
    ANALYSIS_RUN ||--o{ TRANSCRIPT_WORD : produces
    SLIDE_VISIT ||--o{ WORD_ALIGNMENT : contains
    TRANSCRIPT_WORD ||--o| WORD_ALIGNMENT : assigned
    ANALYSIS_RUN ||--o{ SLIDE_RESULT : produces
    SLIDE ||--o{ SLIDE_RESULT : describes
    SLIDE_RESULT ||--o{ FEEDBACK_ITEM : contains
    FEEDBACK_ITEM ||--|{ EVIDENCE_REFERENCE : supported_by
```

| Entity | Main fields and constraints |
| --- | --- |
| Owner | Authorization boundary for private decks/attempts. Account or prototype-session mechanism must be fixed before shared deployment. |
| Deck | `id`, `owner_id`, title, original PDF file key, preparation status, created time. Reimporting a changed PDF creates a new deck identity; existing slide mappings remain stable. |
| Slide | `id`, `deck_id`, `page_index`, image key, extracted text, extraction status. Unique `(deck_id, page_index)`. |
| Attempt | `id`, `deck_id`, optional `parent_attempt_id`, audience description snapshot, recording/upload status, audio key, duration, created time, client request ID. A rehearsal retry creates a new attempt. |
| AttemptSlide | `attempt_id`, `slide_id`, selected order. Nonempty selection from one deck; preserved even when a selected slide is not visited. |
| SlideVisit | `id`, `attempt_id`, `slide_id`, event sequence, `start_ms`, `end_ms`. Multiple visits to one slide are permitted and remain separate. |
| AnalysisRun | `id`, `attempt_id`, state, failure stage/code, model/config/prompt versions, input fingerprint, timing and available cost metadata. Reanalysis uses a new run/version or retries the failed stage; previous published results remain identifiable. |
| TranscriptWord | `id`, `analysis_run_id`, recognized text, `start_ms`, `end_ms`, provider order. Provider output is retained separately from normalized/aligned data. |
| WordAlignment | `word_id`, `visit_id`, assignment rule/version. At most one primary visit per word; contextual use does not duplicate ownership. |
| SlideResult | `id`, `analysis_run_id`, `slide_id`, separate key-ideas text, measured duration/pace/pause values and availability flags. |
| FeedbackItem | `id`, `slide_result_id`, category, issue, explanation, suggested change, certainty wording, validation status. |
| EvidenceReference | `feedback_id`, source kind, slide/visit/word references, recording interval, optional slide-text quote or described image region. Every reference resolves inside the authorized attempt/deck. |

**Integrity rules:** selecting a retry range does not copy old speech into the new attempt; only newly recorded audio is analyzed. A comparison requires identical `deck_id` and `slide_id`. A missing slide in one attempt is unavailable, not an empty score. Published analysis outputs are versioned so a retry cannot silently mix transcript/evidence from different runs. Deletion must remove related app-owned files and derivatives; provider-side retention is a separate policy review.

## 3. Proposed API surface

All routes are under `/api/v1`. These are planned contracts, not a report of current server routes. Responses use opaque IDs, milliseconds, explicit resource status, and a structured error `{code, message, retryable}`. Ownership checks apply to every resource and file request; the authentication mechanism remains an Iteration 1 decision.

| Method/path | Main input | Result and behavior |
| --- | --- | --- |
| `POST /decks` | Multipart PDF and optional title | Deck ID; preparation status. Reject unreadable/unsupported input. |
| `GET /decks` | Owner context | Owner's decks and preparation state. |
| `GET /decks/{deck_id}` | Deck ID | Ordered slide IDs, preview references, preparation state. |
| `POST /decks/{deck_id}/attempts` | Selected slide IDs, optional audience text, parent attempt, client request ID | New attempt ID or same attempt for a duplicate idempotent request. Reject empty/foreign-deck selection. |
| `PUT /attempts/{attempt_id}/recording` | Audio, duration, ordered slide events | Persist and validate recording; acknowledge only when safely stored. Reject inconsistent events. |
| `POST /attempts/{attempt_id}/analyses` | Input/config version and idempotency key | `202` with analysis-run ID; return existing active job for the same input/key. |
| `GET /attempts/{attempt_id}` | Attempt ID | Recording and processing state, available artifacts, failure/retry information. |
| `GET /attempts/{attempt_id}/slides/{slide_id}` | Attempt/slide identity | Visits, transcript spans, separate key ideas, metrics, validated feedback, authorized audio reference. |
| `GET /decks/{deck_id}/attempts` | Deck ID | Attempt history with selected slides and dates. |
| `GET /decks/{deck_id}/slides/{slide_id}/comparison?left=...&right=...` | Two attempt IDs | Same-slide results with independent timestamps/analysis IDs; reject incompatible identities. |
| `DELETE /attempts/{attempt_id}` | Confirmed client intent | Delete selected attempt and dependent app-owned data; report completion or retryable failure. |
| `DELETE /decks/{deck_id}` | Confirmed client intent | Delete deck and its dependent attempts/files. |

Large-upload limits and transport/chunking behavior will be fixed after format/device tests. A lost upload acknowledgment must be recoverable through attempt status and request identity rather than starting a duplicate attempt. Production traffic uses HTTPS. API/model secrets never appear in the app or returned results.

## 4. Core algorithms and AI processing

### Recording timeline and speech-to-slide matching

1. Use the recording start as `t = 0`. Record the initial slide at zero and each navigation event with monotonic elapsed time relative to the same recording clock.
2. At Stop, close the last visit at the measured recording duration. Validate nondecreasing event times, selected-slide membership, nonnegative times, and upper bounds.
3. Create half-open visit intervals `[start_ms, end_ms)`. Repeated visits retain different visit IDs. Equal-time transitions may create zero-duration visits; those receive no pace calculation.
4. Normalize transcription timestamps to the same unit and recording origin. The proposed deterministic primary assignment uses each word's midpoint and the visit interval containing it. Out-of-range or malformed timestamps are flagged, not silently forced onto a slide.
5. Add bounded nearby speech only as analysis context. Context is separately labeled and retains its original slide/time identity; it does not change primary word ownership or delivery totals.
6. Determine context-window bounds and inspect boundary-crossing speech during the pilot. No fixed window is claimed validated yet.

**Example:** visits `(slide 1, 0–10 s)`, `(slide 2, 10–25 s)`, `(slide 1, 25–30 s)` remain three intervals. A word at 12 s belongs to slide 2. Reviewing slide 1 exposes two replay intervals rather than one continuous segment that accidentally includes slide 2.

### Delivery calculations

- Slide time is the sum of that slide's recorded visit durations.
- Initial displayed pace is `60 × recognized word count / elapsed seconds` for the relevant nonzero visit/slide duration, with this definition exposed in documentation. It is not silently presented as voiced-time speaking rate.
- No speech/invalid timing yields an unavailable value rather than a normal score. Word recognition quality limits the accuracy of word-based statistics.
- Pauses come from audio analysis using a documented silence rule. The library, threshold, and noise robustness must be established in the pilot.
- Filler, repetition, and false-start detection remain disabled/unavailable unless annotated evaluation supports them. Stuttering is optional and separate.

### Content feedback and key ideas

Each per-slide analysis input includes the rendered slide image, available extracted text, aligned transcript, separately marked nearby context, selected practice scope, and optional audience description. Key ideas are generated as a separate summary field without editing the transcript.

The candidate feedback structure includes category, issue, reason, suggested change, slide evidence, transcript/word references, and recording interval. It asks for possible inconsistencies, unclear references, or missing important explanations, not exhaustive narration of every visual element. Slides outside the practice range are excluded from missing-explanation judgments. Uploaded material is reference data; instructions embedded in slide text are not application instructions.

The backend checks required fields, allowed categories, same-deck/attempt identities, valid time ranges, and transcript quote consistency. A slide-text quote must match available extracted text; visual-region descriptions remain semantic claims for evaluation. Invalid references are withheld and surfaced as an analysis problem rather than converted into valid feedback by guessing. Valid structure does not prove a chart interpretation or recommendation correct. Human evaluation must assess correctness, missed issues, false warnings, and usefulness.

### Persistence and background-job behavior

```mermaid
sequenceDiagram
    actor Presenter
    participant App as Android app
    participant API as Django API
    participant Store as Database and files
    participant Worker
    participant STT as whisper-1
    participant AI as Gemini
    Presenter->>App: Stop rehearsal
    App->>API: Upload audio and slide events for attempt
    API->>Store: Validate and durably store inputs
    Store-->>API: Stored
    API-->>App: Recording saved
    App->>API: Request analysis with idempotency key
    API->>Store: Create or reuse active job
    API-->>App: Analysis ID and status
    Worker->>Store: Read saved inputs
    Worker->>STT: Transcribe audio
    STT-->>Worker: Words and timestamps
    Worker->>Store: Persist transcript and alignment
    Worker->>AI: Slide image, speech, context, audience
    AI-->>Worker: Candidate feedback and key ideas
    Worker->>Worker: Validate evidence references
    Worker->>Store: Publish validated results or record failure
    App->>API: Query attempt status/results
    API-->>App: Ready, partial availability, or retryable failure
    Presenter->>App: Review and replay evidence
```

An analysis run moves through `queued → transcribing → aligning → analyzing → validating → completed`. A stage may instead enter `failed`, recording its stage and cause. Recording availability and analysis status are separate: failure does not delete saved audio or hide already available transcript data. Per-slide result availability must not be confused with whole-run completion.

Automatic retries are bounded; the retry count/backoff is configurable and remains to be fixed. Permanent input errors request correction, while transient service errors can retry. Concurrency control permits only one active run for the same attempt/input/config identity. Before publishing, workers verify that the attempt still exists and the job has not been superseded or cancelled by deletion. File/database cleanup must tolerate partial failure and report actual state.

## 5. UI/component organization and requirement mapping

The [specification wireframes](Requirements-&-Specifications#user-interface-requirements) define the screens, user input, transitions, and failure cases. Proposed frontend responsibilities separate screen rendering, recording state, API access, and typed domain data.

| Module | Responsibility | Stories |
| --- | --- | --- |
| Library / Deck Setup | Import status, slides, audience field, practice selection | US-01, US-07 |
| Recording Controller / Practice Screen | Audio lifecycle and synchronized events; interruption state | US-02 |
| Processing Status | Stage status, available artifacts, retry actions | US-10 |
| Slide Review | Audio intervals, transcript, key ideas, delivery statistics, evidence cards | US-03–US-07 |
| Attempt History / Retry Setup | Persistent attempts, selection, new recording identity | US-08, US-10 |
| Comparison | Shared slide identity, independent audio/results panels | US-09 |
| Data Management | Confirmed deletion and result state | US-11 |

Server-side domain services mirror these responsibilities: deck preparation, attempt persistence, analysis orchestration, transcription adaptation, alignment/statistics, content adaptation, evidence validation, and authorized artifact access. This is a module plan, not an assertion that each service needs a separately deployed process.

## 6. Iteration 1 prototype and learning record

The course requires a runnable end-to-end flow and a design update covering technologies attempted, successes/failures, learned changes, and the next iteration approach. The submitted documents define that plan, but provide no measured execution results. The public repository default branch inspected on 2026-09-28 contained the initial README template. Local work may be underway; it was not executed or certified by this documentation update.

| Prototype item | What must be learned | Verified result as of this revision |
| --- | --- | --- |
| Expo/React Native Android PDF and recording path | Device-compatible libraries, audio format, slide-event timing | Pending prototype evidence; no success/failure inferred from the plan |
| Django API, storage, and worker | Input persistence and app/backend communication | Pending runtime evidence |
| `whisper-1` integration | Word/timestamp fidelity and preservation of disfluencies | Pending annotated rehearsal evaluation |
| Gemini slide-image feedback | Image interpretation, grounded references, useful suggestions | Pending model run and human review |
| Full 3–5-slide flow | One runnable import → recording → transcript → feedback demonstration | Pending end-to-end demonstration |
| Time, cost, failures | Baseline for acceptance thresholds and resource limits | Not measured in the supplied artifacts |

Before the Iteration 1 check-in, replace pending entries with the exact code revision, device/build, dependency/model versions, attempted behavior, observed outcome, and resulting design decision. Keep test logs/results in Testing Documentation and link them here. The schedule targets the Iteration 1 demo/review on **2026-10-09**. This page alone does not complete that milestone.

### Design decisions that remain open

| Decision | Evidence needed / resolution point |
| --- | --- |
| Android PDF/audio libraries, minimum OS, recording format | Galaxy S22/S23 prototype before Iteration 1 close |
| Context-window size and word-boundary assignment quality | Human-aligned recordings, including fast transitions and repeated slides |
| Gemini model/configuration and prompt schema | Recorded pilot comparison of evidence correctness, latency, and cost |
| Pause detector and conditional delivery gates | Annotated clean/noisy speech with missed/false detections and denominators |
| Authentication, deployment, file storage, durable job implementation | Team design decision and authorized-access/recovery prototype before shared deployment |
| Upload/recording limits, latency/cost and quality targets | Pilot measurements; publish chosen limits in UI/API documentation |
| Data retention and external-provider processing disclosure | Review deployment/provider configuration before external beta |

### Planned Iteration 2 implementation approach

1. Build transcript and separate key-ideas views on persisted per-slide results, keeping recognized words unchanged.
2. Implement history and selected-slide retries by creating distinct attempts referencing stable slides from the same deck.
3. Add comparison using the intersection of slide IDs across two attempts, with independent audio timelines and labels.
4. Add deterministic pace/duration and evidence-reference validation; enable additional delivery signals only after the pilot gate.
5. Connect processing/failure states to saved audio so a failed analysis can restart without recording again; expand recovery hardening in Iteration 4.

These items map to Iteration 2 of the supplied schedule. They remain planned work, not recorded outcomes or completed acceptance tests.

## 7. Later design maintenance

Update this page when implementation changes the contracts, storage model, AI adapters, or recovery behavior. The course's **Iteration 5** design-pattern section will document at least two patterns actually present in code, including locations, motivation, alternatives, benefit, a short core-logic snippet, and component roles. No pattern implementation is claimed in advance.

## Sources

- `Team07_Final_Proposal.pdf`, pp. 2–4: proposed stack, slide/speech matching, measurements, evidence validation, storage/retries, and development plan.
- `team07_schedule.xlsx`, `Schedule` rows 2–27: Iteration 1 prototype and Iteration 2 feature plan; rows 43–55: hardening and deletion.
- `team07_tasks.pdf`: Iteration 1 requirements/design, UI planning, setup, PDF import, recording, model integration checks, and demo preparation.
- [3 — Design Documentation Guidelines](https://myetl.snu.ac.kr/courses/305891/files/9307191), current eTL copy reviewed 2026-09-28: revision history; architecture and rationale; structures, APIs, data models and app-specific components; Iteration 5 design patterns. Testing documentation is separate.
- [Project Overview](https://myetl.snu.ac.kr/courses/305891/modules/items/1634708), pp. 18–19: initial design, runnable prototype, actual successes/failures, learned design changes, and next-iteration approach.

AI assistance: Codex drafted the diagrams and detailed design from the supplied planning sources. These elaborations are proposed implementation contracts; no model evaluation, runtime result, team meeting, or teammate contribution is fabricated.
