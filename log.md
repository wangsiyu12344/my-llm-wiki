# Log — Timeline

> Append-only chronological record of all wiki operations.

---

## [2026-06-08] ingest | LLM Fundamentals (SIYU)

- **Source**: SIYU — Discord #my-knowledge-base
- **Created**:
  - [[concepts/llm-fundamentals]] (zh/en/ja) — Transformer architecture, tokens, context windows, model types
- **Updated**: *none*
- **Conflict**: *none*
- **Key takeaway**: LLM fundamentals — stateless design (context IS memory), three model flavors (Base/Chat/Reasoning), GPT = Generative Pre-trained Transformer

---

## [2026-06-08] ingest | Agent Sandbox Development (SIYU)

- **Source**: SIYU — Discord #my-knowledge-base
- **Created**:
  - [[ai-development/sandbox-development]] (zh/en/ja) — Sandbox development: isolated environments, directory mounting for persistence
- **Updated**: *none*
- **Conflict**: *none*
- **Key takeaway**: Sandbox + mounted directory (Approach A) is the best practice, balancing safety isolation with code persistence.

---

## [2026-06-08] update | AGENTS.md improvements + multi-level dir support

- **Changes**:
  - AGENTS.md: added git-history-based integration step, multi-level directory support, PR workflow
  - Moved all pages into `frameworks/` subdirectory to dogfood multi-level structure
  - Updated INDEX.md with new directory structure
- **Conflict**: none

---

## [2026-06-08] fix | Trilingual consistency — en/ja pages rewritten from zh source

- **Changes**:
  - `wiki/en/hello-agents-framework.md`, `wiki/en/agent-paradigms.md`, `wiki/en/agent-llm-abstraction.md`
  - `wiki/ja/hello-agents-framework.md`, `wiki/ja/agent-paradigms.md`, `wiki/ja/agent-llm-abstraction.md`
  - All rewritten as faithful translations from the Chinese source
- **Conflict**: none

---

## [2026-06-08] ingest | Chapter 7: Building Your Agent Framework (Datawhale Hello Agents)

- **Source**: [GitHub - datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents/blob/main/docs/chapter7/第七章%20构建你的Agent框架.md)
- **Created**:
  - [[frameworks/hello-agents-framework]] (zh/en/ja) — HelloAgents framework overview
  - [[frameworks/agent-paradigms]] (zh/en/ja) — Five agent paradigms
  - [[frameworks/agent-llm-abstraction]] (zh/en/ja) — LLM abstraction layer design
- **Updated**: *none (first ingest)*
- **Conflict**: *none (empty wiki)*
- **Key takeaway**: HelloAgents uses "Everything is a Tool" as its core philosophy, unifying Memory/RAG/MCP abstractions, supporting multi-provider LLMs via inheritance + auto-detection, and progressively implementing five agent paradigms.

---

## [2026-06-22] lint | 9 issues found, 1 directory merged

- **Lint issues found**:
  - 🟠 2 translation drift: en/ja sandbox-development missing the agent-paradigms outbound link present in zh. Fixed.
  - 🟠 6 orphan pages: llm-fundamentals and sandbox-development had zero inbound links across all 3 languages. Added backlinks from agent-llm-abstraction → llm-fundamentals and hello-agents-framework → sandbox-development.
  - 🟡 1 directory merge: `ai-development/` (1 page) merged into `concepts/` (now 2 pages). Removed empty `ai-development/` directories.
  - 🟡 Category drift: all pages use `category: concepts` regardless of subdirectory — informational.
  - 🟢 Empty INDEX.md sections (tools, research, people, companies, notes) have no corresponding directories.
  - 🟢 No tag taxonomy in AGENTS.md; single-source pages lack confidence fields.
  - 🟢 No stale content detected (all pages updated 2026-06-08, only 14 days old).
  - 🟢 Log rotation not needed (58 entries, well under 500).
  - 🟢 MkDocs build: zero warnings after fixes.
- **Merge action**: `wiki/{zh,en,ja}/ai-development/sandbox-development.md` → `wiki/{zh,en,ja}/concepts/sandbox-development.md`
- **Files modified**: 15 files (6 wiki pages + INDEX.md + 3 language index.md + log.md; 3 file moves)
- **MkDocs build**: ✅ clean, zero warnings
