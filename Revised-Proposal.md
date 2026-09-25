# Revised proposal — working draft

Source: [Proposal 2.2 [Injoon Edit]](https://docs.google.com/document/d/1Qe2__swmNup3n4YEU-P3852P581e2B45DpaxI9LdElY/edit?tab=t.pv5yxbte1dz8), observed 2026-09-25. This is a source-text transcription of that named draft, not a declaration of team approval or a verified submission. See [proposal versions and unresolved differences](Proposal-Revisions). The source tab title does not establish who made each edit.

Paragraph wording is retained; tables and headings are formatted for the Wiki. Embedded images and full visual formatting are not reproduced. Competitor statements below are claims in the draft and have not been independently verified.



## OutLoud: Presentation Practice Companion App

Team 07 · 치르치르: 박서연 [2022-16050] · 최재원 [2022-16822] · 현주영 [2022-19898] · 전인준 [2022-10058]

## Target Customers

University students, industry professionals, and startup founders preparing presentations. They need help improving delivery, adapting explanations to an audience, shortening presentations, and repeatedly practicing selected slides with useful feedback.

## Motivation

Problem: Practicing alone makes speaking habits, unclear explanations, and mismatches between the slides and the presentation are difficult to notice. Getting feedback by people on every attempt is impractical, while repeating an entire presentation to improve a few slides wastes time.

Idea: OutLoud is an Android presentation practice app that brings slides, recordings, transcripts, and feedback together. Users review feedback for each slide, retry the full presentation or selected slides, and compare attempts without losing earlier work.

## Positioning

| Capability | Microsoft Speaker Coach | Yoodli | OutLoud (Ours) |
| --- | --- | --- | --- |
| Delivery feedback | Pace, pitch & fillers | Pace, fillers & delivery | Pace; fillers & repetitions if validated |
| Slide/content feedback | Detects reading slides | Evaluates shared screen against a set of criteria | Checks explanations against slide content |
| Speech shown per slide | No transcript documented | Per-slide alignment not documented | Slide-aligned transcript + key ideas |
| Retry selected slides | Dedicated selected-slide retry workflow not documented | Slide-range retry not documented | Re-record selected slides |
| Compare the same slide | Not documented | General progress; slide comparison not documented | Compare audio, transcripts & feedback |
| Saved attempts | Report disappears after closing | Recording history | Full presentations + selected-slide retries |

## Main Features

1. Practice with slides: Upload a PDF, optionally describe the intended audience, and record while moving through slides; the app tracks which slide is displayed.

2. Review each slide: Replay its recording and read the detailed transcript or a separate summary of key ideas.

3. Get feedback: Review speaking speed and time per slide, with filler, repetition, and false-start feedback included only where early testing demonstrates reliable detection. Content suggestions explain possible mismatches or unclear explanations using slide images and speech, with links to the relevant recording. Audience suitability is an additional feedback category when an audience description is provided.

4. Retry selected slides: Re-record the full presentation or selected slides and receive new feedback while keeping earlier attempts.

5. Compare attempts: View the same slide’s recordings, transcripts, and feedback side by side, including full-presentation and selected-slide attempts.

Additional features: Audience Q&A, script uploads, teammate collaboration, and Korean support.

## Technical Approach

The Android app communicates with a backend that coordinates our processing code and the AI models. Proposed responsibilities are:

| Component | Responsibility |
| --- | --- |
| Android: Expo + React Native + TypeScript frontend — our code | Display PDFs, record microphone audio and slide-change times, and show results. |
| Python + Django REST backend — our code | Prepare slide images/text, match speech to slides, calculate statistics, and validate feedback references. |
| OpenAI whisper-1 — hosted speech-to-text API | Produce transcripts with word-level timestamps for slide alignment and audio replay; evaluate filler and repetition preservation on rehearsal recordings. |
| Gemini — candidate AI model | Interpret slide images and transcripts, generate content feedback, and produce separate key-ideas summaries. |
| PostgreSQL, file storage + background worker | Store attempts and files; process transcription and analysis in the background and retry failures. |

Speech-to-slide matching and transcription: Our backend calls OpenAI’s hosted whisper-1 API for transcripts with word-level timestamps, then uses slide changes recorded on the audio timeline for an initial match between speech and slides. Bounded windows of transcript before and after the slide interval may be included for context. Size will be determined during prototype testing. All recordings are saved and available to the user to be heard.

Delivery measurements: Our code calculates speaking speed from the transcript and timestamps, measures slide duration from slide-change events, and uses an audio-analysis library to measure pauses. Filler, repetition, and false-start feedback depends on validated transcript preservation and detection accuracy. Stuttering detection remains optional and requires separate validation against human annotations.

Content analysis: Gemini receives each rendered slide image, extracted text, the matching transcript and nearby transcript context, and an optional description of the intended audience. It considers charts and diagrams when checking for contradictions, unclear references, missing explanations, and terminology that may need explanation for the intended audience. Not every slide element must be spoken aloud. Analysis considers the selected practice range and does not treat slides outside that range as missing explanations. Uploaded slides are the reference source for slide–speech consistency checks; the MVP will not externally fact-check claims.

Evidence and validation: Each suggestion shows where the issue occurs, what information supports it, why a change may help, and how to improve it. For content feedback, the app points to the relevant slide information and part of the recording. For delivery feedback, it shows the measured issue, such as speaking speed. Our code checks that references point to existing slides and recording segments. During development, human reviewers check whether the suggestions are correct and useful. When the evidence is unclear the app presents the issue as something to review rather than a definite mistake.

Storage and retries: Every recording has a separate attempt ID and retains its audio, transcript, feedback, and slide IDs. Our code matches the same slide across attempts using the same uploaded deck for comparison. Earlier attempts are preserved, and failed analysis can be retried using the saved recording.

## Practice Workflow

*Transcription note: no workflow text was returned beneath this heading. Refer to the Google source for any figure; no missing workflow is reconstructed here.*

## Development Plan

| Iteration | Deliverable |
| --- | --- |
| 1 | Working PDF → recording → transcription → slide matching → feedback prototype; initial quality, time and cost measurements. |
| 2 | Word-level transcript and key-ideas views, slide review, saved attempts, selected-slide retries, and same-slide comparison; midterm demo. |
| 3 | Improve content and delivery feedback using human reviews; develop extras only after the core workflow is stable. |
| 4 | Complete committed features; test interrupted uploads, timeouts, failed analysis and duplicate requests; fix usability issues. |
| 5 | One week of student beta testing, interviews, evaluation of retries, and fixes based on observed problems. |

## Evaluation and Demo

Start in Iteration 1 with 3–5-slide presentations from the team and volunteers, including correct explanations, deliberate mismatches, unclear charts, background noise, and different microphones. Human review is for development and evaluation; normal app feedback is automatic.

Transcription and delivery: Test whisper-1 on representative rehearsal recordings, measuring word/timestamp errors, speech-to-slide matching, and missed or falsely detected fillers, repetitions, and false starts. Limit delivery feedback to measurements supported by these results. Evaluate stuttering separately before committing to it.

Content feedback: Review correctness, evidence, clarity, and usefulness; count missed issues and incorrect warnings. Compare extracted-text-only analysis with analysis that also includes slide images.

Reliability and cost: Measure processing time, cost per rehearsal, failures, and recovery. Check that attempts reopen, feedback links resolve, retries preserve earlier work, and failed analysis can restart without re-recording. Set acceptance targets after the pilot.

User benefit: Where feasible, compare improvement after app feedback with improvement after playback alone, using the same rubric and reviewers unaware of the condition; report sample size and limitations.

Demo: Record a short presentation, inspect a suggestion and its slide/audio evidence, retry selected slides, compare attempts, and demonstrate recovery from failed analysis.

Devices needed: One Samsung Galaxy S22 and one Galaxy S23 for Android recording and slide-viewing tests.

AI use: OpenAI Codex converted the retrieved draft text into this Wiki page. This publication does not establish implementation, evaluation results, or team acceptance.
