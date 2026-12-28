# Antigravity Lessons-Learned Field Guide

Eight practical habits distilled from heavy daily use across everyday productivity, spreadsheets, document workflows, research, software builds, and system administration. Whether you prefer plain English or deep technical detail, these habits save time, shrink token costs, and keep answers sharp.

---

## 1. Beat the `150K` Context Cliff *(Biggest Cost & Accuracy Win)*

Every message inside a conversation resends the entire thread history. Long threads past **`150K` tokens** (roughly `25+` turns, or after heavy tool/browser dumps) slow down responses, burn `5x–10x` more quota on short follow-ups, and suffer "lost-in-the-middle" accuracy drift.

**Split into a new chat (or run `/compact`) on any of these 4 triggers:**
1. **Domain pivot:** Moving to an unrelated project, repo, or question.
2. **Milestone boundary:** A multi-step build finished cleanly and the next task only needs a 3-line baseline summary.
3. **Context bloat:** Thread feels sluggish, passed `~25+` turns, or already compacted once.
4. **Zero-quota surface fit:** Pure open-world research, prose drafting, or non-sensitive static PDF Q&A fits `gemini.google.com` (Deep Research / Canvas) with `0` Antigravity quota burn.

**Autonomous child-chat spawning (`ConversationService/CreateConversation`):** With this kit's `GEMINI.md` installed, Antigravity doesn't just ask you to copy-paste a handoff—when a split trigger fires, it automatically spawns a pre-seeded child conversation on `flash` (carrying the `[parent](conversation://<id>)` link, verified baseline, recommended Mode + Model, and a standby prompt so nothing mutates until you switch models and say go) and hands you a 1-click `[Child Title](conversation://<id>)` link.

---

## 2. Match Mode, Model & Thinking Level to Task Shape *(Speed & Frontier Quota Win)*

Running every turn on your heaviest standalone reasoning model at maximum thinking depth wastes frontier quota and wall-clock time on routine edits and quick lookups. Always pick all 3: **Mode (`Orchestrator` vs. Direct) + Model + Thinking Level (`Low`, `Medium`, `High`, or `Extra`)** (`Carbon` supports `Low`/`Medium`/`High`; `Neon`, `Helium`, and `Hydrogen` add `Extra`).

| Task Shape | Best Mode, Model & Thinking Level | Why |
| :--- | :--- | :--- |
| Multi-step builds, 4+ file refactors, plan-edit-verify loops | **`Orchestrator`** — Planner `Gemini Carbon (High)` (or `Gemini Neon (High)`/`Extra` for complex architecture) + Executor `Gemini Helium (High)` (`Medium` for mechanical sweeps) | Frontier planner writes the architecture and reviews friction while `Helium` runs edits/tests `2x–3x` faster. |
| 1-shot lookups, quick Q&A, 1–3 step CLI/API checks, log triage | **Direct — `Gemini Helium`** (`Low` for 1-shot lookups/Q&A; `Medium` for 1–3 step checks & small tweaks; `High` for multi-command diagnostics; `Hydrogen` fallback) | Lowest latency and minimal frontier quota burn. |
| Moderate 1–3 file coding, config/rule audits, targeted debugging | **Direct — `Gemini Carbon`** (`Medium` for routine edits; `High` for audits & interactive design; `Low` for quick follow-ups) | Fast single-thread synthesis with zero planner-to-executor handoff overhead. |
| Hard single-mind reasoning, subtle architecture/math/IAM bugs, `/plan`, `/grill-me` | **Direct — `Gemini Neon`** (`High` default; `Extra` strictly for the hardest subtle bugs or adversarial reviews; `Medium` once solved) | Full frontier depth on every turn without handoffs. |

---

## 3. Keep `GEMINI.md` Lean (`<10 KB`) — Move Procedures into Skills

- **`GEMINI.md`** (`always_on` rules) is injected into **every turn of every conversation**. Keep it crisp with universal guardrails only.
- **Skills** (`~/.gemini/config/skills/<name>/SKILL.md`) cost only ~25 tokens in the index until a relevant task triggers them.

**The 3-Gate Skill Rule:** Only create a skill when it captures at least one of:
1. Custom local topology, repos, or naming conventions.
2. Non-obvious local endpoints, query syntax, or multi-step workflows.
3. Sharp footguns or irreversible failure modes.

Skip creating generic skills for standard vendor docs—frontier models plus live docs lookup plugins (like Context7) already handle those.

---

## 4. API/CLI First, Isolated Browser Second

- **APIs beat clicking:** Official CLIs, REST/GraphQL APIs, and Marketplace plugins run `10x–40x` faster and far more reliably than driving web UI click-loops in a browser.
- **Isolate cookie jars:** Whenever testing secondary accounts, `/SignOut`, OAuth device codes, or unauthenticated flows, always use an **ephemeral isolated browser context** so your primary account login stays intact.
- **Optional dedicated automation browser:** If you automate authenticated web portals frequently, running a separate, extension-free Chrome profile on `127.0.0.1:9223` eliminates password-manager popups and cookie collisions with your personal browser.

---

## 5. Zero-Plaintext Secret Discipline

- Never paste, echo, print, or read raw `.env` values, API keys, passwords, or private keys into chat or terminal stdout.
- Inspect **variable names only** (for example, `cut -d= -f1 .env` on Unix or splitting lines on `=` in PowerShell).
- On headless or remote-desktop sessions, avoid desktop biometric CLI prompts (`1Password` / OS keychain popups) by using scoped service accounts or environment-injected secrets managed outside chat context.

---

## 6. Scale Decisions by Count (`1–4` → `5–12` → `12+`)

Never let important choices get buried in long paragraphs:
- **`1–4` choices:** Selectable multiple-choice cards (`(Recommended)` first, one at a time if interdependent).
- **`5–12` independent choices:** Compact `D1..Dn` Markdown table with a recommended `A` default per row so you can reply `"All A"` or `"1A 2B 3A"`.
- **`12+` audit/review/mapping items:** A formatted `.xlsx` spreadsheet (or Google Sheet for mobile review) with pre-filled recommendations, dropdown overrides, and notes—so blank overrides cleanly accept the recommendation.

---

## 7. Batch Calls, Redirect Verbose Output & Re-Check Shared State

- **Batch independent reads/checks** in parallel rather than taking one tiny turn per command.
- **Redirect verbose output** (`>30` lines or `>2 KB`) to a temporary file and inspect only summary lines or filtered errors—dumping megabytes of logs poisons your context window.
- **Respect subagent roles:** Delegate multi-step web UI work to `browser` (`flash`), air-gapped local code sweeps to `research` (no network), and parallel read-only checks to dedicated subagents.
- **Re-read live state:** After `>30` minutes idle—or when multiple chats touch the same repo, server, or service—always re-read live config before mutating so parallel work never clobbers itself.

---

## 8. Eliminate Tool Friction Continuously *(Zero-Bloat Helpers, MCP Hygiene & 1-Click Plugins)*

Most slow or frustrating Antigravity tasks happen because the assistant improvises with slow built-in OS tools, bloated always-loaded MCP servers, or stale config paths instead of tiny, single-purpose utilities:

- **Instant File & Content Search (Replacing Slow Windows Search):** Pair **voidtools Everything + `es`** (`<5 ms` instant NTFS filename search; ~20 MB indexer) with **`fd`** (instant folder finder), **`ripgrep` (`rg`)**, and **`fzf`** (`0 MB` background RAM).
- **PDF, Table, OCR & Web-to-Markdown Stack:** Combine **`local_parse_pdf`** (`pymupdf` + **`pdfplumber`** vector tables + **`rapidocr-onnxruntime`** PP-OCRv4 fallback), **`Tesseract OCR`**, **`qpdf`** / **`pikepdf`** (lossless split/decrypt/linearize), **`exiftool`** (metadata), **`markitdown`** (Office/HTML/email-to-Markdown), and **`trafilatura`** (clean web article extraction)—all private and local.
- **Polished PDF & Word Reports Without 4 GB Bloat:** **`Typst`** (`~35 MB`) compiles sharp PDFs in under a second (replacing multi-gigabyte LaTeX installs), while **`Pandoc`** converts Markdown straight into Word (`.docx`) and presentation files.
- **Fast Local Office, Data & Dev CLIs:** **`duckdb` CLI**, **`polars`**, **`python-calamine`** (fast Rust Excel reader), **`openpyxl`**, **`pandas`**, **`python-docx`**, **`python-pptx`**, **`matplotlib`**, **`rapidfuzz`**, **`scipy`**, **`tiktoken`**, **`chardet`**, `ffmpeg`, `7z`, `jq`, `yq`, `sqlite3`, `uv`, `git`, and `gh` remove everyday scripting friction with zero background daemons.
- **Keep MCP Configs & Multi-Machine Setups Lean:** Verify `mcp_config.json` paths match the current user profile (watch for stale usernames copied between machines), set cold/rarely-used tools to `"eager": false` so they don't bloat every turn's prompt, avoid Python 3.12 variable-width regex look-behinds in secret scrubbers, and mirror rules/skills/tools when working across two computers.
- **Agent Marketplace Plugins (1-Click Integrations):** Ask Antigravity to check the Marketplace (`search_marketplace`) whenever working with **Google Docs, Sheets, Drive, Slides, Calendar, Gmail, Deep Review, Canva, Figma, Bigdata.com, Notion, Obsidian, GitHub, Cloudflare, Context7, or n8n**—avoiding slow browser click-loops.
