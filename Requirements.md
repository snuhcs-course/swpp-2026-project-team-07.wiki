# Requirements — revised user stories

Source-based documentation, updated 2026-09-25. Source selected by the user on 2026-09-23: [Revised copy](https://docs.google.com/document/d/1Luup8CsCdOuLiFHJE2nzAjA6Etv9Robeo4Ow6YhdJGE/edit?tab=t.fe8ra537zczm). Retrieved 2026-09-25. Attribution and wording below are retained from that tab. Selection confirms which document version to use; it does not establish implementation or test results.

Week 4 Team Exercise: User Stories & User Acceptance Criteria

Team 07 OutLoud

## 1. User Stories

Connextra format: As a `role`, I want to `capability`, so that `<receive benefit>`

### 최재원

As a student preparing a presentation, I want to review feedback on individual slides from my rehearsal, so that I can focus my practice on the parts that need improvement.

### 박서연

As a business presenter, I want feedback on whether my pitch uses language appropriate for nontechnical clients, so that I can explain my ideas more clearly.

### 현주영

As a presenter, I want to identify filler words and pauses in my rehearsal, so that I can review my speaking habits and improve my delivery.

### 전인준

As a professor, I want feedback on explanations that may be difficult for my students, so that I can make complex topics easier to follow.

## 2. User Acceptance Criteria

Given–When–Then format: initial context, user action, expected outcome.

```text
GWT format :
Given <initial context>,
When <user action or triggering event>,
Then <expected outcome>
```

### 최재원

Given the student has a recorded rehearsal with feedback available,

When the student selects a slide to review,

Then the app displays feedback for that slide.

### 박서연

Given the presenter has selected a nontechnical audience and recorded a pitch containing potentially confusing language,

When the presenter requests feedback,

Then the app highlights that language and suggests clearer wording.

### 현주영

Given the presenter has recorded a rehearsal containing filler words and pauses,

When the presenter requests feedback,

Then the app flags the sections containing filler words and pauses for review.

### 전인준

Given the professor has specified the students’ knowledge level and recorded a presentation containing an explanation that assumes more advanced knowledge,

When the professor requests feedback,

Then the app highlights that explanation and suggests a simpler explanation.

## Specification work still needed

These four story/criterion pairs are the revised exercise content, not the entire requirements specification. Still needed: project abstract, competitive context, agreed scope, UI flows, measurable nonfunctional requirements, and executable acceptance-test cases with inputs and expected outputs. The course minimum is at least five acceptance tests; four GWT criteria are not evidence that this minimum is met. Define representative confusing-language examples, audience knowledge assumptions, filler vocabulary and pause thresholds before claiming these behaviors verified. These are recommendations for refinement, not newly adopted requirements.

AI use: Codex transcribed and organized the user-selected revised tab without rewriting the stories or attributing new work to teammates.

