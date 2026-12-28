# Antigravity Onboarding & Lessons-Learned Kit

A lightweight, cross-platform (**Windows, macOS, and Linux**) starter kit that adapts to your comfort level—from plain everyday English to full developer shorthand—and configures Google Antigravity with zero unnecessary bloat and zero changes without your approval.

## 60-Second Quickstart

### Option A (Easiest — No Unzipping Needed)
1. Open a new chat in Google Antigravity and choose **Orchestrator** (or your strongest reasoning model) in the model selector.
2. **Drag and drop `antigravity-onboarding-kit.zip` directly into the chat box** and send:

```text
/plan Unpack this onboarding kit to a temporary folder, read ONBOARDING_PLAYBOOK.md and REFERENCE_TEMPLATES.md, and walk me through my guided Antigravity setup.
```

### Option B (Unzipped Folder)
1. **Unzip** `antigravity-onboarding-kit.zip` into any folder (for example, `Downloads/antigravity-onboarding-kit`).
2. Open that folder via **Open Folder** in Google Antigravity and send:

```text
/plan Read ONBOARDING_PLAYBOOK.md and REFERENCE_TEMPLATES.md, then run my guided Antigravity onboarding interview and setup.
```

## Before You Start — Permission Mode Tip (`Auto` vs. `Turbo`)

- **`Auto`:** Pauses and asks before unfamiliar setup commands. Safer if you want to approve every step.
- **`Turbo`:** Lets already-approved setup commands finish smoothly without clicking approve repeatedly. *(Note: Even in `Turbo`, Windows or macOS may still show a standard system **Yes/No** prompt if an approved helper installer needs administrator permission.)*

## What Happens Next

- **Tailored language from Question 1:** The very first card asks how technical you are (`Plain English`, `Power User`, or `Developer / Sysadmin`) so the entire interview, plan, and final guide match your comfort level.
- **100% local & safe:** Configuration stays on your machine under `~/.gemini/config/` (`%USERPROFILE%\.gemini\config\` on Windows). Existing files are automatically backed up (`*.bak_<timestamp>`) before edits.
- **Optional lightweight helper software + 1-click plugins:** After a short clickable interview, Antigravity checks which zero-background-bloat tools are missing (instant file/document search, Excel/Word/PDF/chart builders, private local OCR, fast PDF/Word reports, media helpers) and recommends relevant Marketplace plugins—installing only what you approve.
- **Review before anything changes:** Using `/plan` ensures you review the exact plan in plain language before any file or software changes happen, and ends by saving a personalized `QUICK_GUIDE.md`.

## Files Included

- `START_HERE.md` — This quickstart guide.
- `ONBOARDING_PLAYBOOK.md` — The guided interview, software/plugin discovery, and setup playbook for Antigravity to execute.
- `LESSONS_LEARNED_GUIDE.md` — A crisp field guide covering the 8 highest-leverage Antigravity habits.
- `REFERENCE_TEMPLATES.md` — Modular `GEMINI.md`, shell, secret-hygiene, skill, opt-in guardrail/browser, and zero-bloat helper-tool templates.
