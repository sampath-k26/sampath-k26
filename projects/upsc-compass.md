# UPSC Compass

[Selected projects](../README.md#selected-projects)

**AI study and assessment dashboard · Private source**

## What I built

UPSC Compass brings syllabus planning, practice questions, mock tests, and written-answer feedback into one workspace for civil services exam preparation. Attempt history and scores are saved in PostgreSQL so the learner can review progress across sessions.

## Engineering decisions

- **Keep assessments usable when an LLM request fails.** A server-side provider layer tries Gemini, Groq, and OpenRouter in order. Request timeouts bound the wait before fallback, so a slow provider does not indefinitely block the assessment.
- **Support handwritten submissions.** An OCR workflow extracts answer text from PDFs and handwritten submissions for descriptive-answer feedback.
- **Separate model calls from study records.** Next.js server routes handle provider requests. PostgreSQL stores syllabus progress and assessment attempts.

## Scope

Built for a single learner. This case study describes the workflow and public-facing technical choices. The application source and learner records are private.

**Stack** · Next.js, TypeScript, PostgreSQL, Supabase, Gemini, Groq, OpenRouter, OCR
