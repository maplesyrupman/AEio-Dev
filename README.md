# Aptitude Empowered

## Overview
Aptitude Empowered is an AI-powered study companion designed to engage students in interactive, conversational learning. Unlike flashcards or static quiz apps, it mimics real-life dialogue, essay-style questioning, and adaptive feedback based on mastery level.

Our mission is to empower learners of all disciplines—whether in high school, university, or self-study—to master material more deeply and efficiently.

---

## Key Features (Full Vision)
- **Conversational Questioning**: Dynamic Q&A sessions that adapt to the user’s mastery level.  
- **Custom Templates**: Structured note-taking tailored to disciplines (STEM, humanities, languages, literature, etc.).  
- **Mastery Tracking**: AI evaluates recall and understanding, then adjusts difficulty.  
- **Exam Mode**: Long-form responses graded for both content and writing style.  
- **Community Courses (future)**: Shared study guides & collaborative learning.  
- **Import & Auto-Notes (future)**: PDFs, articles, lecture slides → structured notes.  
- **Speech-to-Note (future)**: Dictation refined into clear, structured notes.

---

## MVP Scope
The MVP focuses on delivering the core interactive study experience:

1. **Subjects & Sub-topics**: Users create structured knowledge areas.  
2. **Templates**: Seven starter templates (Summary, Problem-Solution, Concept, Argument, Fiction, Non-fiction, Vocabulary).  
3. **Conversational Quizzing**: Natural-language, mastery-aware questioning.  
4. **Mastery Tracking**: Performance logged per note/topic for adaptive review.  
5. **Exam Mode (Lite)**: Multi-question, essay-style test with feedback.

*Future link: Import should be able to pre-fill template fields (e.g., PDF → Overview), but not MVP-critical.*

---

## Roadmap

### Phase 1: MVP (Solo dev, ~3–4 months)
- Basic subject + template system  
- Conversational study mode  
- Mastery tracking (file/log-based at first)  
- Lite exam mode  

### Phase 2: Enhanced Features
- Import (PDFs, articles, lecture slides)  
- Community note groups (courses)  
- Speech-to-note + AI refinement  

### Phase 3: Expansion
- Mobile + desktop native apps  
- Advanced writing feedback (tone, clarity, grammar)  
- Course marketplace / monetization  

---

## Tech Stack (Proposed)
- **Frontend:** Next.js (web-first, SSR, easy future expansion to React Native).  
- **Backend:** Node.js (API layer, integrates with LLM).  
- **Database:** PostgreSQL + pgvector (structured + semantic search).  
- **AI Layer:** OpenAI GPT models (dynamic questioning, feedback).  
- **Optional:** Pinecone/Weaviate (if scaling beyond pgvector).  

---

## For Developers / Contributors
*(Optional section for later, if you open source part of it)*  
- Setup instructions  
- Contribution guidelines  
- Branching model / issues
