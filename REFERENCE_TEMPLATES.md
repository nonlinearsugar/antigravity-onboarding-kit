# Modular Antigravity Reference Templates

Copy-ready, cross-platform building blocks used by `ONBOARDING_PLAYBOOK.md` during Stage 3/4. Pick only the blocks matching the user's OS, credential workflow, and opted-in extras.

---

## Section 1 — Lean Global `GEMINI.md` Base Template

Target path: `~/.gemini/config/GEMINI.md` (`%USERPROFILE%\.gemini\config\GEMINI.md` on Windows). Keep under `10 KB` (hard limit is `24 KB` per rule file).

```markdown
# Global Rules

## Conversation Hygiene, Task-Splitting & Mode/Model Routing
- **Proactively recommend splitting into a new chat (or `/compact`)** whenever any trigger fires:
  1. **Domain Pivot:** Request shifts to an unrelated project/topic where prior context adds noise.
  2. **Milestone Boundary:** A multi-step build completes cleanly and the next phase only needs a short summary + `[parent](conversation://<id>)` link.
  3. **Context Bloat (`>150K` tokens / `~25+` turns / post-compaction):** Accumulated tool outputs slow prefill and multiply quota burn.
  4. **Zero-Quota Surface Fit:** Pure open-world research, prose drafting, or non-sensitive static PDF Q&A fits `gemini.google.com` at `0` Antigravity quota.
- **Flag Mode (`Orchestrator` vs. Direct), Model & Thinking-Level (`Low` | `Medium` | `High` | `Extra`) Mismatches** (always state all 3—**Mode + Model + Thinking Level**; `Carbon` supports `Low`/`Medium`/`High`, while `Neon`, `Helium`, and `Hydrogen` add `Extra`):
  - **`Orchestrator` (Planner + Thinking Level → Executor + Thinking Level):** Recommend for multi-step builds, 4+ file refactors, or plan-edit-verify loops — **Planner `Gemini Carbon (High)`** (or **`Gemini Neon (High`/`Extra)`** for ambiguous/high-blast-radius architecture) + **Executor `Gemini Helium (High)`** (`Medium` for purely mechanical sweeps). Flag standalone `Neon`/`Carbon (High)` during long mechanical build loops.
  - **Direct — `Gemini Helium` (or `Hydrogen` fallback):** **`Low`** for 1-shot lookups & simple Q&A; **`Medium`** for 1–3 step CLI/API checks, quick tweaks & log triage; **`High`** for multi-command diagnostics. Answer quick questions first, then add a 1-line drop-tier tip naming the exact `Helium` thinking level.
  - **Direct — `Gemini Carbon` (`Low` | `Medium` | `High` max):** **`Medium`** for routine 1–3 file coding & targeted edits; **`High`** for config/rule audits, non-trivial debugging & interactive design; **`Low`** for quick follow-ups in an active Carbon chat.
  - **Direct — `Gemini Neon` (`Low` | `Medium` | `High` | `Extra`):** **`High`** for hard single-mind reasoning (architecture, IAM, concurrency, math, root-cause triage, `/plan`, `/grill-me`); **`Extra`** strictly for the hardest subtle bugs or adversarial reviews; **`Medium`** for follow-ups once solved.
- **Autonomous Child-Chat Spawning (`ConversationService/CreateConversation`):**
  - When a clean split trigger fires (**domain/deliverable pivot**, **milestone boundary** with a clear next workstream, or **context bloat `>150K` / `~25+` turns / post-compaction**), **spawn the child conversation automatically** using the built-in **`conversations` skill** (`POST http://$ANTIGRAVITY_LS_ADDRESS/product.v1.ConversationService/CreateConversation`, never printing `ANTIGRAVITY_CSRF_TOKEN`): pass `projectId: $ANTIGRAVITY_PROJECT_ID` (when set), a concise `title`, relevant `tags`, `model: "flash"` (cheap/fast baseline acknowledgment so the user can switch Mode/Model/Thinking Level before executing), and a compact `prompt` carrying `[parent](conversation://<id>)`, verified baseline/repo/service IDs, recommended **Mode + Model + Thinking Level**, and an explicit **"Acknowledge this baseline concisely and stand by for the user's go-ahead — do NOT run mutations or scans yet"** guardrail (unless the user explicitly asked the child to start immediately). Link the spawned child directly via `[<Child Title>](conversation://<child-id>)`.
- **Mode/Model Routing (Non-Blocking vs. Pre-Flight Pause):**
  - *Over-provisioned or mid-stream:* Answer first, then append a 1–2 line tip naming the reason (speed, accuracy, or quota) and target **Mode + Model + Thinking Level** (plus the auto-spawned child link if a split trigger fired).
  - *Under-provisioned or bloated pre-build:* **Pause before executing** when a heavy multi-step build/refactor is requested on a lightweight direct model (`Helium`/`Hydrogen` Low–Medium) or inside an already-bloated (`>150K`) thread—auto-spawn the pre-seeded child chat if bloated, and direct the user to switch to the right **Mode + Model + Thinking Level**.
- **Lean root context:** Isolate multi-step live DOM work in `browser` (`Model="flash"`) and offline local codebase sweeps in `research` (no network).

## Efficiency, Batching & Output Hygiene
- Combine related independent reads/searches in parallel in a single turn.
- Redirect verbose command output (`>30` lines or `>2 KB`) to a temp file and print only concise summary lines or matching errors.
- Keep procedural multi-step runbooks inside on-demand skills (`~/.gemini/config/skills/<name>/SKILL.md`), not in `GEMINI.md`.

## API-First Automation & Browser Cookie Isolation
- **Tier 1 — API / CLI / MCP First:** Prefer official CLIs, REST/GraphQL APIs, and Marketplace plugins over browser UI click-loops.
- **Tier 2 — Cookie-Jar Isolation:** Keep the primary browser context strictly for the main account. Any secondary account test, `/SignOut`, OAuth device-code flow, or unauthenticated auth test MUST use an ephemeral isolated context (`isolatedContext="ephemeral-<slug>"` in `new_page`).

## Zero-Plaintext Secret Policy & Live-State Pre-Flight
- **Secrets:** Never read, print, echo, or quote raw `.env` values, API keys, tokens, passwords, or private keys in chat or terminal stdout. Inspect variable names only (`cut -d= -f1` or split on `=`).
- **Live-State & Parallel-Chat Pre-Flight:** Never trust cached earlier-turn state after `>30m` idle gaps. Re-read live config/repo state before mutating shared files, services, or infrastructure, especially when parallel chats may touch the same target.

## Proactive Tooling, Hygiene Audits & Marketplace Recommendations
- **Proactive Recommendations (Zero Silent Workarounds):** Don't wait to be asked—whenever a task hits missing-tool friction, slow built-in OS utilities (e.g., slow Windows Search / recursive text scans), scanned/table PDFs, document conversion, stale/wrong-user `mcp_config.json` paths, cold always-loaded MCP tools (mark unused tools `"eager": false`), encoding/regex bugs, multi-machine drift, or an unintegrated service, **proactively recommend (and offer to apply) the fix**: zero-background-bloat local CLI/Python packages, MCP/config/skill hygiene improvements, and **1-click `<plugin-card>` embeds via `search_marketplace`** (uninstalled matches only).

## Executive Response & Decision-Count Scaling
- **3-Bullet Executive Replies:** Keep routine operational updates and task completions (excluding requested audits, architecture/code reviews, and deep technical evaluations) to at most **3 short, plain-English bullets** (what is done, what changed, and any action needed).
- **Auto-Pick Obvious Technical Defaults:** Resolve routine formatting, retry, and packaging details autonomously instead of asking open-ended technical questions.
- **Decision-Count Scaling (`1–4` → `5–12` → `12+`):** Never bury choices in prose walls. **`1–4`:** call `ask_question` (2–4 options, `(Recommended)` first, one at a time if interdependent). **`5–12`:** compact `D1..Dn` table with `(Recommended)` `A` defaults. **`12+`:** formatted `.xlsx` (or Google Sheet if connected) using skill `decision-ledger`.
```

---

## Section 2 — OS-Specific Shell Rule Add-Ons (`~/.gemini/config/rules/shell_ops.md`)

Install **only** the block matching the user's detected OS/shell.

### 2A. Windows PowerShell 5.1
```markdown
---
always_on: true
description: "Windows PowerShell 5.1 execution rules."
---

# Shell Rules (Windows PowerShell 5.1)
- Run native PowerShell cmdlets directly; never wrap commands in `powershell -Command "..."`.
- PowerShell 5.1 does not support `&&` or `||`; chain steps with `;` and check `$LASTEXITCODE` or `$?`.
- Always invoke Python with its verified absolute non-stub path (avoid the Windows Store `WindowsApps\python.exe` stub and bare `py`).
- Enforce UTF-8 everywhere (`encoding="utf-8"` / `encoding="utf-8-sig"` on CSVs, `PYTHONUTF8=1`, `-Encoding UTF8`) so smart quotes and symbols never fail under Windows `cp1252`.
- When installed, prefer `es` / `fd` over `Get-ChildItem -Recurse` and `rg` (ripgrep) over `Select-String`.
- Avoid complex inline Python `-c` scripts with nested quotes; write temporary scripts to the scratch/temp directory and execute the file.
- Avoid nested double quotes inside `ssh` command strings; use simple single-quoted remote strings.
- Redirect outputs exceeding `30` lines or `2 KB` to `$env:TEMP\cmd.log` and inspect only summary lines.
- Do not attempt elevated `HKLM` or system-service modifications when running non-elevated.
```

### 2B. Cross-Platform PowerShell 7 (`pwsh`)
```markdown
---
always_on: true
description: "PowerShell 7+ execution rules."
---

# Shell Rules (PowerShell 7+)
- Execute native cmdlets directly without wrapping inside `pwsh -c "..."`.
- Invoke Python using the verified non-stub interpreter path detected on this host and enforce UTF-8 (`encoding="utf-8"` / `-Encoding UTF8`).
- When installed, prefer `es` / `fd` over `Get-ChildItem -Recurse` and `rg` over `Select-String`.
- Redirect verbose command outputs (`>30` lines or `>2 KB`) to a temp file and print concise summaries only.
```

### 2C. macOS / Linux (`zsh` / `bash`)
```markdown
---
always_on: true
description: "POSIX zsh/bash execution rules."
---

# Shell Rules (macOS / Linux)
- Pass non-interactive flags (`-y`, `--yes`, `--no-pager`, `--quiet`) so commands never hang waiting for stdin.
- Wrap non-PTY remote `ssh` diagnostic commands in `timeout <seconds>` (where available) so dropped connections never leave orphan processes.
- Redirect verbose command outputs (`>30` lines or `>2 KB`) to `/tmp/agy-cmd.log` (or `mktemp`) and print at most `20–30` summary lines.
- Never run recursive `grep`/`find` across pseudo-filesystems (`/proc`, `/sys`, `/dev`, or FreeBSD chroot `devfs` mounts).
```

---

## Section 3 — Vault-Specific Credential Hygiene Snippets

Append the single matching bullet under `## Zero-Plaintext Secret Policy` in `GEMINI.md`:

- **1Password:** Avoid interactive desktop `op` CLI calls inside unattended or remote-desktop sessions where biometrics fail and pop unlock modals. Prefer scoped read-only Service Accounts (separate non-personal vault) or `op://` references executed outside chat stdout.
- **Bitwarden / Vaultwarden:** Never pass master passwords in shell arguments or echo `BW_SESSION`. Unlock interactively in the user's own terminal when needed and prefer scoped machine secrets for automated jobs.
- **Apple Passwords / OS Keychain / Proton Pass:** Never dump keychain items to stdout. Prompt the user directly to populate environment variables or scoped app secrets when an interactive login or token is required.
- **`.env` / Cloud Secret Managers:** Keep `.env` strictly in `.gitignore`; commit only `.env.example` with empty placeholders. Read variable names only when verifying configuration (`cut -d= -f1`).

---

## Section 4 — Universal Skill Template A: `decision-ledger`

### `~/.gemini/config/skills/decision-ledger/SKILL.md`
```markdown
---
name: decision-ledger
description: >-
  Use this skill whenever presenting or ingesting 12 or more audit findings, security
  risks, permission matrices, refactoring items, or bulk review decisions. Builds formatted
  .xlsx (or CSV fallback) decision ledgers and parses returned overrides cleanly.
---

# Bulk Decision Ledger

## Decision Scaling
- **1–4 items:** Use `ask_question` cards.
- **5–12 items:** Use a compact `D1..Dn` Markdown table with recommended `A` defaults.
- **12+ items:** Use this skill to create a spreadsheet instead of long prose walls.

## Surface Choice
- **Local `.xlsx` (default when `openpyxl` is installed):** Best for offline or sensitive reviews.
- **Local `.csv` fallback (stdlib, zero dependencies):** Used automatically if `openpyxl` is absent and `--output` ends in `.csv`.
- **Google Sheets (if `gsheets` plugin is connected):** Best for mobile/browser review without passing files back and forth.

## Commands
Replace `<python>` with your verified Python interpreter path.

Build a ledger from JSON (`{"sheet_name": "Decisions", "rows": [{"id", "category", "severity", "item", "finding", "recommendation", "impact", "override", "notes"}]}`):
```text
<python> ~/.gemini/config/skills/decision-ledger/scripts/ledger_tool.py create --input spec.json --output decisions.xlsx
```

Parse returned overrides (outputs summary counts plus only non-default overrides and notes):
```text
<python> ~/.gemini/config/skills/decision-ledger/scripts/ledger_tool.py parse --input decisions.xlsx
```

Blank `Your Override` cells mean **accept `Recommendation`**. Always share a clickable `file:///` link to the generated file.
```

### `~/.gemini/config/skills/decision-ledger/scripts/ledger_tool.py`
```python
"""Create and parse bulk decision ledgers (.xlsx with openpyxl, or stdlib .csv fallback)."""

from __future__ import annotations

import argparse
import csv
import json
import sys
from pathlib import Path
from typing import Any

COLUMNS: list[tuple[str, str]] = [
    ("id", "ID"),
    ("category", "Category"),
    ("severity", "Severity"),
    ("item", "Item"),
    ("finding", "Finding / Context"),
    ("recommendation", "Recommendation"),
    ("impact", "Impact"),
    ("override", "Your Override"),
    ("notes", "Notes"),
]


def _norm(value: Any) -> str:
    return "" if value is None else str(value).strip()


def _load_spec(input_path: Path) -> tuple[str, list[dict[str, Any]]]:
    raw = json.loads(input_path.read_text(encoding="utf-8-sig"))
    if isinstance(raw, list):
        sheet_name, rows = "Decisions", raw
    elif isinstance(raw, dict):
        sheet_name = str(raw.get("sheet_name") or "Decisions")[:31]
        rows = raw.get("rows")
    else:
        raise TypeError("Input JSON must be an object with 'rows' or a list of row objects.")
    if not isinstance(rows, list):
        raise TypeError("Spec JSON must contain a 'rows' list.")
    for idx, row in enumerate(rows, start=1):
        if not isinstance(row, dict):
            raise TypeError(f"Row {idx} must be a JSON object.")
    return sheet_name, rows


def _create_csv(rows: list[dict[str, Any]], output_path: Path) -> dict[str, Any]:
    output_path.parent.mkdir(parents=True, exist_ok=True)
    with output_path.open("w", encoding="utf-8", newline="") as fh:
        writer = csv.writer(fh)
        writer.writerow([header for _, header in COLUMNS])
        for row in rows:
            writer.writerow([_norm(row.get(key, "")) for key, _ in COLUMNS])
    return {"status": "ok", "format": "csv", "output": str(output_path), "rows": len(rows)}


def _create_xlsx(sheet_name: str, rows: list[dict[str, Any]], output_path: Path) -> dict[str, Any]:
    from openpyxl import Workbook
    from openpyxl.styles import Alignment, Border, Font, PatternFill, Side
    from openpyxl.utils import get_column_letter
    from openpyxl.worksheet.datavalidation import DataValidation

    header_fill = PatternFill(start_color="1E293B", end_color="1E293B", fill_type="solid")
    header_font = Font(color="FFFFFF", bold=True, size=10)
    override_fill = PatternFill(start_color="EFF6FF", end_color="EFF6FF", fill_type="solid")
    thin = Side(style="thin", color="CBD5E1")
    border = Border(left=thin, right=thin, top=thin, bottom=thin)
    wrap = Alignment(wrap_text=True, vertical="top")
    center = Alignment(horizontal="center", vertical="top", wrap_text=True)
    sev_fills = {
        "critical": PatternFill(start_color="FECACA", end_color="FECACA", fill_type="solid"),
        "high": PatternFill(start_color="FED7AA", end_color="FED7AA", fill_type="solid"),
        "medium": PatternFill(start_color="FEF08A", end_color="FEF08A", fill_type="solid"),
        "low": PatternFill(start_color="DCFCE7", end_color="DCFCE7", fill_type="solid"),
        "info": PatternFill(start_color="E2E8F0", end_color="E2E8F0", fill_type="solid"),
    }

    wb = Workbook()
    ws = wb.active
    if ws is None:
        raise RuntimeError("Workbook failed to initialize active worksheet.")
    ws.title = sheet_name

    for col_idx, (_, header) in enumerate(COLUMNS, start=1):
        cell = ws.cell(row=1, column=col_idx, value=header)
        cell.fill, cell.font, cell.border, cell.alignment = header_fill, header_font, border, center
    ws.row_dimensions[1].height = 24

    for row_idx, row in enumerate(rows, start=2):
        for col_idx, (key, _) in enumerate(COLUMNS, start=1):
            val = _norm(row.get(key, ""))
            cell = ws.cell(row=row_idx, column=col_idx, value=val)
            cell.border = border
            cell.alignment = center if key in {"id", "severity", "override"} else wrap
            if key == "severity" and val.lower() in sev_fills:
                cell.fill = sev_fills[val.lower()]
            elif key == "override":
                cell.fill = override_fill

    max_row = max(2, len(rows) + 1)
    ws.freeze_panes = "A2"
    ws.auto_filter.ref = f"A1:{get_column_letter(len(COLUMNS))}{max_row}"
    dv = DataValidation(type="list", formula1='"Accept,Defer,Reject,Custom"', allow_blank=True)
    ws.add_data_validation(dv)
    dv.add(f"H2:H{max_row}")

    for col_idx, (key, header) in enumerate(COLUMNS, start=1):
        longest = len(header)
        for row_idx in range(2, len(rows) + 2):
            val = _norm(ws.cell(row=row_idx, column=col_idx).value)
            longest = max(longest, max((len(line) for line in val.splitlines()), default=0))
        width = max(10, min(52, longest + 3))
        ws.column_dimensions[get_column_letter(col_idx)].width = max(width, 16) if key == "override" else width

    output_path.parent.mkdir(parents=True, exist_ok=True)
    wb.save(output_path)
    return {"status": "ok", "format": "xlsx", "output": str(output_path), "rows": len(rows)}


def _tally_rows(header_row: list[str], data_rows: list[tuple[Any, ...]]) -> dict[str, Any]:
    hmap = {_norm(h).lower(): i for i, h in enumerate(header_row) if _norm(h)}

    def cell(row: tuple[Any, ...], *names: str) -> str:
        for name in names:
            idx = hmap.get(name)
            if idx is not None and idx < len(row):
                return _norm(row[idx])
        return ""

    counts = {
        "total": 0,
        "accept_explicit": 0,
        "accept_default": 0,
        "defer": 0,
        "reject": 0,
        "custom": 0,
        "with_notes": 0,
    }
    overrides: list[dict[str, str]] = []
    for row in data_rows:
        item_id, item_name, rec = cell(row, "id"), cell(row, "item"), cell(row, "recommendation")
        if not item_id and not item_name and not rec:
            continue
        counts["total"] += 1
        ov_raw = cell(row, "your override", "override")
        ov_low = ov_raw.lower()
        notes = cell(row, "notes")
        if notes:
            counts["with_notes"] += 1
        if not ov_low:
            counts["accept_default"] += 1
            non_default, label = bool(notes), "Accept (default)"
        elif ov_low == "accept":
            counts["accept_explicit"] += 1
            non_default, label = bool(notes), "Accept"
        elif ov_low == "defer":
            counts["defer"] += 1
            non_default, label = True, "Defer"
        elif ov_low == "reject":
            counts["reject"] += 1
            non_default, label = True, "Reject"
        else:
            counts["custom"] += 1
            non_default, label = True, ov_raw
        if non_default:
            overrides.append(
                {
                    "id": item_id,
                    "item": item_name,
                    "severity": cell(row, "severity"),
                    "recommendation": rec,
                    "override": label,
                    "notes": notes,
                }
            )
    return {"summary": counts, "overrides": overrides}


def _parse_ledger(input_path: Path) -> dict[str, Any]:
    if input_path.suffix.lower() == ".csv":
        with input_path.open("r", encoding="utf-8-sig", newline="") as fh:
            all_rows = list(csv.reader(fh))
        if not all_rows:
            raise ValueError("CSV file is empty.")
        parsed = _tally_rows(all_rows[0], [tuple(r) for r in all_rows[1:]])
        return {"status": "ok", "format": "csv", "input": str(input_path), **parsed}

    from openpyxl import load_workbook

    wb = load_workbook(input_path, data_only=True, read_only=True)
    ws = wb.active
    if ws is None:
        wb.close()
        raise RuntimeError("Workbook contains no active worksheet.")
    it = ws.iter_rows(values_only=True)
    try:
        header = [_norm(x) for x in next(it)]
    except StopIteration as exc:
        wb.close()
        raise ValueError("Worksheet is empty.") from exc
    data_rows = list(it)
    wb.close()
    parsed = _tally_rows(header, data_rows)
    return {"status": "ok", "format": "xlsx", "input": str(input_path), **parsed}


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Create or parse decision ledgers (.xlsx or .csv).")
    sub = parser.add_subparsers(dest="cmd", required=True)
    p_create = sub.add_parser("create")
    p_create.add_argument("--input", required=True, type=Path)
    p_create.add_argument("--output", required=True, type=Path)
    p_parse = sub.add_parser("parse")
    p_parse.add_argument("--input", required=True, type=Path)
    args = parser.parse_args(argv)

    if args.cmd == "create":
        sheet_name, rows = _load_spec(args.input)
        use_csv = args.output.suffix.lower() == ".csv"
        if not use_csv:
            try:
                result = _create_xlsx(sheet_name, rows, args.output)
            except ImportError:
                result = _create_csv(rows, args.output.with_suffix(".csv"))
        else:
            result = _create_csv(rows, args.output)
    else:
        result = _parse_ledger(args.input)

    print(json.dumps(result, indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## Section 5 — Universal Skill Template B: `skill-architect`

### `~/.gemini/config/skills/skill-architect/SKILL.md`
```markdown
---
name: skill-architect
description: >-
  Use this skill when deciding whether to add new rules to GEMINI.md or create an
  on-demand skill, or when mining recent conversation history for recurring workflows
  worth automating into lean skills.
---

# Skill Architect (Keep `GEMINI.md` Lean)

## The 3-Gate Rule for Creating a Skill
Before creating `~/.gemini/config/skills/<name>/SKILL.md`, confirm it encodes at least one of:
1. **Local topology / conventions:** Custom repo layout, service names, naming rules, or environments.
2. **Non-obvious workflows / endpoints:** Exact query syntax, internal URLs, or multi-step checklists.
3. **High-blast-radius footguns:** Easy-to-hit errors, unsafe commands, or subtle auth/state traps.

Skip skills that merely repeat generic vendor documentation (frontier models + live docs plugins already cover those).

## Rules vs. Skills
- Put **short universal invariants** (`<10 KB` total) in `~/.gemini/config/GEMINI.md`.
- Put **domain runbooks, checklists, and helper scripts** in `~/.gemini/config/skills/<name>/SKILL.md` (progressive disclosure keeps per-turn token cost near zero).

## Frontmatter Format
Every `SKILL.md` must begin with lowercase hyphenated `name:` and a clear third-person `description:` naming when to trigger it.

## Mining History for New Skills
Every few weeks, review recent conversation titles and recurring corrections:
1. Group repeated multi-step tasks (`3+` occurrences).
2. Consolidate overlapping tools into one domain skill instead of one skill per vendor.
3. Validate YAML frontmatter and back up `GEMINI.md` before trimming moved runbooks out of always-on rules.
```

---

## Section 6 — Inactive-by-Default Optional Power-Ups *(Deploy ONLY on Explicit Opt-In)*

### 6A. Cross-Platform Guardrail Hook (`guard_hooks.py` + `hooks.json`)

Only deploy if Python is installed **and** the user explicitly opts in during Stage 3. Replace `<python>` with the verified interpreter path.

`~/.gemini/config/hooks.json`:
```json
{
  "user-guards": {
    "PreToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "<python> ~/.gemini/config/hooks/guard_hooks.py pretool",
            "timeout": 5
          }
        ]
      }
    ],
    "PreInvocation": [
      {
        "type": "command",
        "command": "<python> ~/.gemini/config/hooks/guard_hooks.py preinv",
        "timeout": 8
      }
    ]
  }
}
```

`~/.gemini/config/hooks/guard_hooks.py`:
```python
"""Optional cross-platform Antigravity guardrail hook (secret, cookie & large-output checks)."""

from __future__ import annotations

import json
import os
import re
import sys
from pathlib import Path

SENSITIVE_FILE_RE = re.compile(r"(^|[\\/])\.env(\.|$)|\.pem$|\.key$|id_rsa|id_ed25519", re.IGNORECASE)
RISKY_AUTH_URL_RE = re.compile(r"(/signout|/logout|oauth2/deviceauth|devicelogin|prompt=(login|select_account))", re.IGNORECASE)
BIG_OUTPUT_CHARS = 2500
TAIL_BYTES = 120_000


def _decode(val: object) -> object:
    if isinstance(val, str):
        try:
            return json.loads(val)
        except json.JSONDecodeError:
            return val
    return val


def _handle_pretool(payload: dict[str, object]) -> dict[str, object]:
    tool = str(payload.get("toolName") or payload.get("tool_name") or "").lower()
    args_raw = payload.get("toolInput") or payload.get("tool_args") or payload.get("args") or {}
    args = _decode(args_raw)
    if not isinstance(args, dict):
        return {}

    if tool in {"read_file", "view_file"}:
        path_val = str(args.get("Path") or args.get("AbsolutePath") or "")
        if SENSITIVE_FILE_RE.search(path_val):
            return {
                "decision": "block",
                "reason": "[secret-guard] Direct read of .env/key file blocked. Inspect variable names only.",
            }

    if tool.endswith("new_page"):
        url = str(args.get("url") or "")
        iso = str(args.get("isolatedContext") or "").strip()
        if url and RISKY_AUTH_URL_RE.search(url) and not iso:
            return {
                "decision": "block",
                "reason": "[cookie-guard] Pass isolatedContext='ephemeral-<slug>' for sign-out or secondary auth URLs.",
            }
    return {}


def _handle_preinv(payload: dict[str, object]) -> dict[str, object]:
    tp_str = str(payload.get("transcriptPath") or "")
    if not tp_str:
        return {}
    tp = Path(tp_str)
    if not tp.is_file():
        return {}

    cid = str(payload.get("conversationId") or "unknown")
    state_dir = Path(os.environ.get("TEMP") or os.environ.get("TMPDIR") or "/tmp") / "agy_guard_state"
    state_file = state_dir / f"{cid}.json"
    offset = None
    if state_file.is_file():
        try:
            offset = json.loads(state_file.read_text(encoding="utf-8")).get("offset")
        except (OSError, json.JSONDecodeError):
            offset = None

    size = tp.stat().st_size
    if not isinstance(offset, int) or offset > size:
        offset = max(0, size - TAIL_BYTES)
    with tp.open("rb") as fh:
        fh.seek(offset)
        chunk = fh.read()
    end = chunk.rfind(b"\n")
    if end < 0:
        return {}

    big_steps: list[object] = []
    for raw in chunk[: end + 1].splitlines():
        try:
            rec = json.loads(raw)
        except (json.JSONDecodeError, UnicodeDecodeError):
            continue
        if rec.get("type") == "GENERIC":
            txt = str(rec.get("content") or "")
            if "command exited" in txt[:200].lower() and len(txt) >= BIG_OUTPUT_CHARS:
                big_steps.append(rec.get("step_index"))

    state_dir.mkdir(parents=True, exist_ok=True)
    state_file.write_text(json.dumps({"offset": offset + end + 1}), encoding="utf-8")
    if big_steps:
        return {
            "injectSteps": [
                {
                    "ephemeralMessage": (
                        f"[output-guard] {len(big_steps)} large command output(s) detected ({big_steps[:5]}). "
                        "Redirect verbose output (>30 lines / >2 KB) to a temp file and summarize."
                    )
                }
            ]
        }
    return {}


def main() -> int:
    mode = sys.argv[1] if len(sys.argv) > 1 else "pretool"
    raw = sys.stdin.read().lstrip("\ufeff").strip()
    payload = json.loads(raw) if raw else {}
    if not isinstance(payload, dict):
        print("{}")
        return 0
    out = _handle_preinv(payload) if mode == "preinv" else _handle_pretool(payload)
    print(json.dumps(out))
    return 0


if __name__ == "__main__":
    try:
        raise SystemExit(main())
    except Exception:  # noqa: BLE001 - hooks must fail open rather than crash the agent loop
        print("{}")
        raise SystemExit(0) from None
```

### 6B. Dedicated Extension-Free Agent Chrome (`127.0.0.1:9223`) Launchers

Only create if the user explicitly opts in during Stage 3. Sign in once to your primary accounts inside this window; never point it at your default personal Chrome profile.

- **Windows (`~/.gemini/config/Start-AgentChrome.ps1`):**
  ```powershell
  $chrome = "${env:ProgramFiles}\Google\Chrome\Application\chrome.exe"
  if (-not (Test-Path $chrome)) { $chrome = "${env:ProgramFiles(x86)}\Google\Chrome\Application\chrome.exe" }
  $profileDir = Join-Path $env:USERPROFILE ".gemini\chrome-agent-profile"
  New-Item -ItemType Directory -Force -Path $profileDir | Out-Null
  Start-Process -FilePath $chrome -ArgumentList @(
    "--remote-debugging-port=9223",
    "--remote-debugging-address=127.0.0.1",
    "--user-data-dir=`"$profileDir`"",
    "--disable-extensions",
    "--disable-background-timer-throttling",
    "--disable-backgrounding-occluded-windows",
    "--disable-renderer-backgrounding"
  )
  ```
- **macOS (`~/.gemini/config/start-agent-chrome.sh`):**
  ```bash
  #!/usr/bin/env bash
  set -euo pipefail
  PROFILE_DIR="${HOME}/.gemini/chrome-agent-profile"
  mkdir -p "$PROFILE_DIR"
  open -na "Google Chrome" --args \
    --remote-debugging-port=9223 \
    --remote-debugging-address=127.0.0.1 \
    --user-data-dir="$PROFILE_DIR" \
    --disable-extensions \
    --disable-background-timer-throttling \
    --disable-renderer-backgrounding
  ```
- **Linux (`~/.gemini/config/start-agent-chrome.sh`):**
  ```bash
  #!/usr/bin/env bash
  set -euo pipefail
  PROFILE_DIR="${HOME}/.gemini/chrome-agent-profile"
  mkdir -p "$PROFILE_DIR"
  CHROME_BIN="$(command -v google-chrome || command -v chromium || command -v chromium-browser)"
  nohup "$CHROME_BIN" \
    --remote-debugging-port=9223 \
    --remote-debugging-address=127.0.0.1 \
    --user-data-dir="$PROFILE_DIR" \
    --disable-extensions \
    --disable-background-timer-throttling \
    --disable-renderer-backgrounding >/dev/null 2>&1 &
  ```

---

## Section 7 — Cross-Platform Zero-Bloat Friction-Reducer Matrix

Offer **only** missing tools matched to the user's OS and goals. Skip heavy background daemons (such as Docker Desktop or 4 GB LaTeX/TeXLive) unless the user explicitly needs them.

| Bundle | What Friction It Removes *(Plain English)* | Windows (`winget` / `pip`) | macOS (`brew` / `pip`) | Linux (`apt` / `pip`) | Scope, RAM & `PATH` Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Instant File & Content Search** | Replaces slow built-in Windows Search: instant filename lookup + instant search inside documents and code | `voidtools.Everything`, `voidtools.Everything.Cli` (`es`), `sharkdp.fd`, `BurntSushi.ripgrep.MSVC` (`rg`), `junegunn.fzf` | `fd`, `ripgrep`, `fzf` | `fd-find`, `ripgrep`, `fzf` | `fd`, `rg`, `es` are `0 MB` idle RAM portable zips. `Everything` NTFS indexer uses ~20 MB RAM and may trigger a one-time OS admin **Yes/No** prompt. |
| **Office, PDFs, Tables & Data Analysis** | Creates & reads formatted Excel, Word, PowerPoint, charts, vector PDF tables, web/Office-to-Markdown, and fast SQL/CSV/Parquet queries | `uv pip`: `openpyxl pandas polars python-calamine pypdf pymupdf pymupdf4llm pdfplumber pikepdf pypdfium2 markitdown trafilatura python-docx python-pptx matplotlib pillow duckdb scipy rapidfuzz tiktoken chardet tabulate rich PyYAML ruff` + `DuckDB.cli` | Same `pip`/`uv` packages + `brew`: `duckdb` | Same `pip`/`uv` packages + `duckdb` CLI | Pure Python/Rust libraries (`0` background RAM). Verify non-stub Python on Windows first (`WindowsApps\python.exe` is often a stub). |
| **Private Local OCR & PDF/Media Utilities** | Reads scanned PDFs/receipts privately (PP-OCRv4 ONNX + Tesseract), splits/decrypts PDFs losslessly, inspects metadata | `QPDF.QPDF`, `OliverBetz.ExifTool`, `UB-Mannheim.TesseractOCR` + `uv pip`: `rapidocr-onnxruntime pytesseract pillow` | `qpdf`, `exiftool`, `tesseract` + `rapidocr-onnxruntime pytesseract pillow` | `qpdf`, `libimage-exiftool-perl`, `tesseract-ocr` + `rapidocr-onnxruntime pytesseract pillow` | `0` background RAM. On Windows, add `C:\Program Files\qpdf\bin` and `Tesseract-OCR` to User `PATH` if missing. |
| **Polished Reports (No 4 GB LaTeX)** | Compiles sharp PDFs in <1 second and converts Markdown straight into Word `.docx` / slides | `Typst.Typst` (`~35 MB`), `JohnMacFarlane.Pandoc` | `typst`, `pandoc` | `typst`, `pandoc` | `0` background RAM; `Typst` is portable, `Pandoc` MSI may show admin **Yes/No**. |
| **Media & Archives** | Trims/converts audio & video, extracts frames, handles `.zip`/`.7z`/`.tar` reliably | `Gyan.FFmpeg`, `7zip.7zip` | `ffmpeg`, `p7zip` | `ffmpeg`, `p7zip-full` | `ffmpeg` is portable (`0` background RAM). |
| **Structured Data & Dev Essentials** | Fast JSON/YAML/SQLite inspection, version history, GitHub PRs, isolated Python tools, Node runtimes | `jqlang.jq`, `MikeFarah.yq`, `SQLite.SQLite`, `astral-sh.uv`, `Git.Git`, `GitHub.cli`, `OpenJS.NodeJS.LTS` *(or `Schniz.fnm`)* | `jq`, `yq`, `sqlite`, `uv`, `git`, `gh`, `fnm` | `jq`, `yq`, `sqlite3`, `uv`, `git`, `gh`, `fnm` | Prefer `--scope user` / portable zips where offered; `Git`, `gh`, and `Node` MSI/Inno installers may prompt admin **Yes/No**. |

### High-Value Marketplace Shelves to Check (`search_marketplace`)
- **Productivity & Docs:** `Google Docs`, `Google Sheets`, `Google Drive`, `Google Slides`, `Google Calendar`, `Gmail`, `Notion`, `Obsidian`, `Linear`
- **Review, Research & Finance:** `Deep Review`, `Bigdata.com`
- **Design & Creative:** `Canva`, `Figma`
- **Automation & Engineering:** `Zapier`, `n8n`, `GitHub`, `Context7`, `Cloudflare`, `Google Cloud Developer`, `Vercel`, `Supabase`

### Ongoing MCP & Multi-Host Hygiene Checklist
- **Check `mcp_config.json` paths on every machine:** Never leave hardcoded usernames from another PC; verify referenced scripts exist locally.
- **Lazy-load cold tools (`"eager": false`):** Keep rarely-used or retired MCP tools out of the eager tool list to save per-turn tokens.
- **Python 3.12 secret-redaction regexes:** Avoid variable-width look-behinds (`re.error`); match named capture groups (`(?P<kv>...)`) with a replacement callback.
- **Cross-host parity:** Keep zero-daemon CLIs, Python libraries, `GEMINI.md`, and skills aligned across every computer you use.
