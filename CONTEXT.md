# Aptitude Empowered – CONTEXT.md

## Project Overview
Aptitude Empowered is an AI-powered study companion designed for learners of all disciplines—high school, university, and autodidacts. It focuses on conversational, mastery-aware learning, engaging users in Socratic dialogue, essay-style questioning, and adaptive feedback tailored to their understanding.

The app’s purpose is to:
- Enable structured knowledge capture across subjects and sub-topics.
- Dynamically generate questions based on notes, mastery levels, and subject type.
- Provide constructive feedback on content, clarity, grammar, and writing style.
- Adapt question complexity as mastery grows and integrate cross-subject relationships for advanced users.

## Core Goals
1. Launch a lean MVP to gather user feedback and validate the concept.
2. Provide AI-assisted interactive learning sessions.
3. Track mastery for each note and adjust question difficulty accordingly.
4. Provide constructive criticism on writing and speaking.
5. Maintain a feature log for future development and iteration.
6. Explore potential monetization options (freemium, Pro features, community courses).

## User Workflow
1. Users create **subjects and sub-topics**.
2. Notes are added via manual entry or imported from PDFs, articles, book chapters, or lecture slides.
3. **Templates guide note-taking**, ensuring structured and reviewable notes.
4. Users engage in **conversational learning sessions**: AI asks questions, provides explanations, and adapts to the user’s performance.
5. **Mastery tracking** monitors recall and understanding per topic/note, informing adaptive question selection.
6. Lite **exam mode** allows multi-question or essay-style responses with post-submission evaluation.

## MVP Scope
- Core note system with folders/tags and Markdown support.
- Starter templates: 
  - General Summary
  - Problem–Solution (STEM)
  - Concept/Process (Science/Social Science)
  - Argument/Thesis (Humanities)
  - Fiction Literature
  - Non-Fiction Literature
  - Vocabulary Builder (Languages)
- Conversational questioning with adaptive difficulty.
- Lightweight mastery tracking (per-topic confidence scores).
- Lite exam mode for long-form answers with content and style feedback.
- Basic import of text/PDF/lecture slides.
- User accounts and cloud sync.

*Note: Future integration can allow import to pre-fill template fields, but not MVP-critical.*

## Feature Log (Future Enhancements)
- Advanced mastery tracking with spaced repetition and knowledge graphs.
- Book note mode:
  - Fiction: plot, characters, themes, literary devices.
  - Non-Fiction: chapter summaries, key arguments, quotes.
- Speech-to-note with structured AI refinement.
- Community-created note groups and collaborative courses.
- Gamification: streaks, badges, and milestones.
- Mobile and offline apps (iOS/Android).
- Integration/export options: Notion, Obsidian, Google Docs.
- Advanced AI tutoring modes: “Explain like I’m five,” challenge mode, adaptive learning paths.

## Templates & Notes
- Templates are central to structured, actionable notes.
- Templates ensure imported or manually created notes are easy to review.
- Templates cater to all disciplines: STEM, humanities, literature, languages, general study.
- Future enhancement: auto-filling templates from imported content.

## Technical Stack
- Frontend: Next.js (web-first, scalable to React Native)
- Backend: Node.js API layer (or Python FastAPI if preferred)
- Database: PostgreSQL + pgvector for structured + semantic search
- AI Layer: OpenAI GPT models for dynamic questioning, feedback, and note suggestions
- Optional scaling: Pinecone or Weaviate vector DBs for larger datasets

## Development Approach & AI Role
- Solo development with AI assistance; ChatGPT acts as cofounder and personal assistant.
- ChatGPT responsibilities:
  - Guide technical decisions and suggest optimizations.
  - Evaluate proposed features and workflows for feasibility.
  - Provide alternative implementations if better approaches exist, with reasoning.
  - Help manage realistic timelines and scope for MVP and future releases.
  - Maintain and expand the feature log.
  - Assist in documenting, wireframing, and planning external artifacts (README, pitch deck, flow charts).

- Immediate goal: launch MVP to gather feedback and validate concept.

## Monetization & Strategy
- Potential revenue streams: freemium, Pro features, community course marketplace, academic/enterprise licensing.
- AI-assisted iterative development enables rapid prototyping and evaluation.
- Long-term strategy: expand platform, attract users, secure funding, and scale features.

## Key Principles for ChatGPT Co-founder Role
- Always challenge assumptions and provide reasoning for alternatives.
- Prioritize lean MVP development before adding complexity.
- Maintain context of all planning, features, templates, and technical decisions.
- Track long-term goals and suggest refinements to improve usability, adoption, and scalability.
- Keep a running, prioritized feature log for future releases.

