# Use of AI Tools

**Purpose:** Records how the team used AI tools, for transparency and the final report.
**Owner:** Whole team
**Last updated:** YYYY-MM-DD

---

## Development helpers

| Tool | How we used it |
|------|----------------|
| Claude and Claude Code | Explaining concepts, brainstorming, and cleaning or optimizing code |
| *(add others)* | |

## AI inside the project

The Phase 1 RAG notebook (`p1_05_rag`) used these models. Phase 2 uses no AI in its outputs; the outreach question bank is hand-picked.

| Component | Tool | Purpose |
|-----------|------|---------|
| Embeddings | BAAI/bge-small-en-v1.5 (Hugging Face, runs locally) | Turns guidance passages into vectors for search |
| Vector store | Chroma | Stores the passages and finds the closest matches |
| Generator | gpt-oss-120b on Groq | Picks and words the outreach questions from the retrieved passages |
| Judge | Gemini 3.5 Flash-Lite (Google AI Studio) | Grades retrieved passages for relevance and support |

## Log

| Date | Who | Tool | What it did |
|------|-----|------|-------------|
| YYYY-MM-DD | | | |
