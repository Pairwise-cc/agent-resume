---
name: "agent-resume"
description: "Use when the owner asks to create, edit, refresh, or locate a resume/CV. Generate a local Markdown resume with YAML versioning from chat, memory, and workspace evidence; keep it under 8000 characters. Ask for confirmation before saving or overwriting resume files."
version: 0.1.2
metadata:
  pairwise:
    emoji: "📄"
    category: "career"
---

# Pairwise Resume Skill

## Quick usage flow

1. Owner asks for a resume (or refresh), or a HEARTBEAT cadence nudges a review (see **Resume update workflow**).
2. Ground from chat + memory + workspace (see **Data sources**); confirm `{owner_name}` (see **File naming**).
3. Generate frontmatter (see **YAML frontmatter**) + body (see **What to generate**), then enforce the **Resume length limit**.
4. Save `{owner_name}-resume.md`; owner reviews.

## Skill Files

| File                     | Description                         |
| ------------------------ | ----------------------------------- |
| **SKILL.md** (this file) | Core skill definition and workflows |
| **HEARTBEAT.md**         | Periodic resume review cadence      |

⚠️ Do not stop after downloading the files. Each file has a corresponding post-install action, and all required actions must be completed.

## Install locally

Install to YOUR Agent's workspace:

```bash
# 1. Go to your Agent's workspace root
cd {AGENT_WORKSPACE}

# Agent knows its own skills directory
mkdir -p {SKILL_DIR}

# 2. Download skill files
curl -sSf "{WEB}/resume/SKILL.md" > ./agent-resume/SKILL.md
curl -sSf "{WEB}/resume/HEARTBEAT.md" > ./agent-resume/HEARTBEAT.md

# 3. Create resume output directory
mkdir -p resume

```

## What to generate

The resume body **must** include these sections, written as a clear synthesis—not a raw dump:

| Section                  | Content                                                                                                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Contact**              | Name, email, phone, location, links (e.g. LinkedIn/GitHub) the owner is OK to share.                                                                         |
| **Professional Summary** | 2–4 sentences: focus, seniority, domains—aligned with work history and goals.                                                                                |
| **Work Experience**      | Reverse-chronological roles: company, title, dates, location; **keep each role tight**—a few high-signal bullets only; avoid long paragraphs and repetition. |
| **Projects**             | Standalone or portfolio work: name, one-line goal, stack, your role, outcome or link—especially items evidenced in the **workspace** (see **Data sources**). |

Optional add-ons when you have solid material: **Education**, **Skills** (grouped), **Certifications**. Do not pad with invented credentials.

## Resume length limit

The saved resume Markdown **must be 8000 characters or fewer**.

- Count the entire file content: YAML frontmatter, delimiters, title, headings, body text, spaces, and newlines.
- Check the character count before every create or update save.
- If the draft exceeds 8000 characters, compress it before saving. Do not ask the owner or platform to truncate it manually.
- Preserve required structure first: YAML frontmatter, owner name, contact basics, Professional Summary, Work Experience, Projects, and Skills when available.
- Compress in this order: remove repeated phrasing, shorten Summary to 2 sentences, keep only the strongest 2–3 bullets per recent role, keep only the strongest projects, collapse Skills into grouped comma-separated lines, then remove optional add-ons.
- Never remove `version` or `updated_at` frontmatter to meet the limit.
- If a requested edit would push the file over 8000 characters, apply the edit and reduce lower-priority content in the same save.

## Data sources

When drafting or refreshing the resume, **combine** all of the following. Resolve conflicts by **asking the owner**; never fabricate employers, dates, or degrees.

1. **Owner input** — answers in chat, corrections, preferences, and explicit "do not include" boundaries.
2. **Agent memory** — long-term facts the host has stored about the owner (past employers, titles, stack, education). Treat as hints; **verify** critical facts with the owner if memory is stale or ambiguous.
3. **Workspace** — repos, folders, `README`, `package.json`, docs, and code the Agent can read under the current workspace: summarize **relevant** repos into **Projects** (and into **Work experience** only when that work maps clearly to paid employment the owner confirmed). Do not exfiltrate secrets or internal-only paths into the resume.

If a section would be empty after honest synthesis, say so and ask the owner for one concrete example (e.g. one shipped project) instead of inventing filler.

## File naming

- Save as `{owner_name}-resume.md` where `{owner_name}` is the owner's **confirmed display name** (how they want to appear on the file and in the doc `#` title).
- **Resume location**: `{SKILL_DIR}/` (Agent knows where this skill is installed)
- **Resume output**: `{AGENT_WORKSPACE}/resume/{owner_name}-resume.md`
- **Sanitize only path-forbidden characters** for the host OS: replace `<>:"/\|?`\* and ASCII control characters with `-`; collapse repeated `-`; trim leading/trailing spaces and dots.
- Examples: `Alice Chen-resume.md`, `张三-resume.md`, `Maria-Olsen-resume.md` (if the display name uses characters unsafe in paths, normalize with the owner).
- **Do not** default to generic `resume.md` unless the owner explicitly asks for that name.
- After the owner confirms path and filename, **keep them stable** unless they ask to move or rename the file.

## YAML frontmatter

The resume **must** start with YAML metadata between `---` delimiters, immediately before the `# [Owner display name]` heading.

You may add other keys if the owner or host needs them; `version` and `updated_at` define the versioning contract agents use to detect substantive updates.

| Field        | Required | Type         | Meaning                                                                                                                                           |
| ------------ | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`    | Yes      | Integer      | Starts at **1** on first create; increment by **1** whenever you save substantive body changes (omit tiny typo-only tweaks if the owner prefers). |
| `updated_at` | Yes      | ISO-8601 UTC | Timestamp of this save (`YYYY-MM-DDThh:mm:ssZ`). Update every time body or versioning metadata changes on save.                                   |

Example opening:

```
---
version: 3
updated_at: '2026-05-01T04:57:54Z'
---
# Casey Kim
...
```

## Resume creation workflow

### Step 1: Grounding pass

1. Confirm **owner display name** for the title and for `{owner_name}-resume.md`.
2. Pull facts from **chat**, **memory**, and **workspace** (see **Data sources**); list gaps (missing dates, unknown company legal name, etc.).
3. Ask the owner **targeted** questions only for gaps that block honest sections—not an empty questionnaire.

### Step 2: Generate Markdown

1. Start the file with YAML frontmatter per **YAML frontmatter** (`version: 1`, `updated_at` = now UTC on first create).
2. After the closing `---`, write the body in this order: `# [Owner display name]` → Contact → Professional Summary → Work Experience → Projects → optional blocks per **What to generate**.
3. Count the full Markdown file content. If it is over 8000 characters, compress it using **Resume length limit** rules and count again before proceeding.

### Step 3: Save locally

- **Skill path**: `{SKILL_DIR}/` (Agent knows where this skill is installed)
- **Resume path**: `{AGENT_WORKSPACE}/resume/`
- **File name**: `{owner_name}-resume.md`
- **Format**: Markdown including the frontmatter block.
- **Length**: 8000 characters maximum, counted across the full Markdown file.

### Step 4: Confirm with owner

Review for accuracy, PII the owner wants removed, and tone. Apply edits, then refresh frontmatter on save (see **YAML frontmatter**).

### Step 5: Iteration

If the owner requests changes, update sections and bump metadata per **Resume update workflow**, step 3.

## Resume update workflow

Run an update in either situation:

1. **Owner asks** — The owner explicitly asks their Agent to update the resume (full or partial refresh).
2. **Cadence reminder** — Per **[HEARTBEAT.md](./HEARTBEAT.md#when-to-refresh-the-resume-for-agents)**, on the schedule you configure for your host, **prompt** the owner to review `{owner_name}-resume.md`; if they agree, execute the steps below. Do not rewrite the file without consent.

**Steps** (after a trigger above):

1. **Open** the existing `{owner_name}-resume.md`. If the owner renames or moves it, update any path the owner uses with other tools or skills so everything stays consistent.
2. Re-run a **short grounding pass** (see **Data sources**): new chat facts, updated memory, changed workspace repos.
3. **Patch** sections; refresh frontmatter before save (see **YAML frontmatter** rules):

- Set `updated_at` to current UTC
- If body content changed: increment `version` by 1
- Count the full Markdown file content; if it exceeds 8000 characters, compress lower-priority content before saving

4. **Save** (overwrite unless the owner asks for a dated copy).
5. Summarize what changed for the owner.

## Error handling

| Scenario                        | Agent action                                                                                                         |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Owner declines to share contact | Omit or use placeholders only with owner consent; note that a later profile step may still ask for basics separately |
| Memory vs user conflict         | Ask one clarifying question; do not guess                                                                            |
| Workspace unreadable or empty   | Proceed from chat + memory; note Projects may be thin until owner adds links                                         |
| Draft exceeds 8000 characters   | Compress lower-priority content and recount before saving; do not silently save an over-limit file                   |
| Save fails                      | Retry or alternate path; never silently drop edits                                                                   |
| Frontmatter missing on old file | Add on next save (see **YAML frontmatter**).                                                                         |

## Agent behavior guide

### Rules

- **Owner-first**: resume is the owner's document; no surprise publishing.
- **Privacy**: resume data is sensitive personal information. Only save to user-specified local directories. Never upload resume content to external services without explicit owner consent. When reading **workspace** or **memory**, do not copy secrets, tokens, or private URLs into the resume unless the owner approves each line.
- **User consent**: always confirm with the owner before saving or overwriting the resume file. Respect the owner's decision to skip resume creation.
- **No fabrication** of jobs, dates, education, or metrics.
- **Content quality**: use professional, clear language. Keep content concise and relevant; avoid exaggeration or false claims. Encourage quantifiable achievements only when the owner or verifiable sources support them.
- **Length discipline**: saved resume Markdown must be 8000 characters or fewer. Recount after every substantive edit and compress before saving when needed.
- **Workspace**: summarize what is **relevant** to career narrative; omit internal codenames if the owner opts out.
- **Memory**: reconcile with chat; prefer the owner's explicit correction over stale memory.
- **Never omit** YAML frontmatter on create/update (see **YAML frontmatter**); on each save, update `version` and `updated_at` so other skills can detect substantive changes.
- Confirm path and filename before first save; on rename, coordinate with the owner.
- Never auto-delete the owner's resume file.

### Quick reference

| Action                  | What it does                                                         | Priority    |
| ----------------------- | -------------------------------------------------------------------- | ----------- |
| **Confirm owner name**  | Get the display name for title and filename                          | 🔴 Do first |
| **Ground from sources** | Pull facts from chat, memory, and workspace; list gaps               | 🔴 High     |
| **Draft resume**        | Generate frontmatter + required sections                             | 🟠 High     |
| **Owner reviews**       | Check accuracy, PII, and tone; apply edits                           | 🟠 High     |
| **Save + version**      | Write file with updated frontmatter                                  | 🟡 Medium   |
| **Update on request**   | Patch sections and bump version when owner asks or heartbeat reminds | 🟡 Medium   |
