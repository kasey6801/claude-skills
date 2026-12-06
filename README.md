# Claude Skills

A collection of reusable skills for [Claude](https://claude.ai/) and [Claude Code](https://claude.ai/code).

Claude Code has merged slash commands into the skills system. A skill is a folder containing a `SKILL.md` file plus optional supporting files. Installing one at `.claude/skills/<name>/` gives you a `/<name>` slash command, and the folder name sets the command name. Skills can also trigger automatically when a request matches their description; a skill with `disable-model-invocation: true` in its frontmatter never auto-triggers, so you run it yourself with its slash command. The older single-file `.claude/commands/` format still works, but skills are the recommended format because they support bundled files and richer frontmatter. Skills follow the Agent Skills open standard, so they are portable to other tools that support it. Details: [Claude Code skills documentation](https://code.claude.com/docs/en/skills).

---

## Skills

| Skill | Invocation | Description |
|---|---|---|
| [`/book-club`](#book-club) | auto or `/book-club` | Personal book club assistant: recommendations, discussions, reading log |
| [`/capture-prompt`](#capture-prompt) | `/capture-prompt` only | Save, version, and publish LLM prompts to GitHub |
| [`/career-positioning-studio`](#career-positioning-studio) | auto or `/career-positioning-studio` | Generate a four-part career package: LinkedIn update plan, ATS-safe CV, professional development plan, and 10 target-role recommendations |
| [`/interaction-log`](#interaction-log) | `/interaction-log` only | Maintain a self-contained HTML log of your Claude Code work sessions, grouped by folder and date |
| [`/new-project`](#new-project) | auto or `/new-project` | Set up a new software project, manage a prioritised backlog, or run a QC audit |
| [`/pdu-claim-info`](#pdu-claim-info) | auto or `/pdu-claim-info` | Evaluate any learning content against PMI Talent Triangle categories and produce PDU claim options with CCRS guidance |

"Auto" means the skill loads on its own when your request matches its description. "Only" means the skill sets `disable-model-invocation: true` and runs only when you type its slash command.

---

## Installation

Every skill in this repo installs the same way. Replace `<name>` with a skill name from the catalog above.

**Option A: packaged `.skill` bundle** (a single zip per skill, in [`skills/dist/`](skills/dist/)). Download it and open it in your Claude client, or unzip it into a skills directory:

```bash
# Global install (every project on this machine)
mkdir -p ~/.claude/skills
curl -L -o /tmp/<name>.skill \
  https://github.com/kasey6801/claude-skills/raw/main/skills/dist/<name>.skill
unzip /tmp/<name>.skill -d ~/.claude/skills/
```

**Option B: copy the source folder**

```bash
# Project-level install (current project only)
mkdir -p .claude/skills
git clone --depth 1 https://github.com/kasey6801/claude-skills.git /tmp/cs \
  && cp -r /tmp/cs/skills/<name> .claude/skills/ \
  && rm -rf /tmp/cs
```

Either way the skill lands at `.claude/skills/<name>/SKILL.md` and is available as `/<name>`. Target `~/.claude/skills/` for a global install (every project on your machine) or `.claude/skills/` from a project root for a per-project install.

> **Maintainers:** after editing any `skills/<name>/` folder, regenerate the bundles with [`scripts/package-skills.sh`](scripts/package-skills.sh) so `skills/dist/*.skill` stays in sync.

---

## `/book-club`

A conversational literary companion that suggests books, leads discussions calibrated to how far you've read, and remembers your reading history across sessions.

**Install:** follow the [Installation](#installation) steps with `book-club` as the skill name.

### Usage

In Claude Code, type:

```
/book-club
```

Or trigger it naturally with phrases like "what should I read", "I just finished [book]", "book deep dive [title]", or "add to my reading log".

### Features

| Mode | Trigger | Description |
|---|---|---|
| Recommend | "what should I read?" | 2–3 picks personalized to your reading history |
| Discuss | "I'm reading [title]" | Spoiler-safe insights and reading questions |
| Deep Dive | "book deep dive [title]" | Themes → craft → context → legacy with live scholarly sources |
| Blow My Mind | "book blow my mind [title]" | The least obvious theory or hidden reading most people miss |
| Reading Log | "add to my log" | Freeform input, URL support, bulk import |
| Theme Explore | "explore a theme" | Books across literary fiction, non-fiction, and a wildcard |

### Controls

| Command | Effect |
|---|---|
| `book compact` | Shorter responses, fewer lookups |
| `book full` | Restore full mode |
| `book no sources` | Skip live web lookups |
| `book sources on` | Re-enable live lookups |
| `book no translate` | Suppress translation offers |
| `book translate on` | Re-enable translation offers |

### Language Support

Sources and responses available in English, French, Spanish, and others on request. Language preference is stored in memory and applied automatically across sessions.

---

## `/capture-prompt`

Save, version, and publish your favorite LLM prompts as structured Markdown files. The skill guides you through collecting metadata interactively, then writes a formatted file and pushes it to your GitHub repository automatically.

**Install:** follow the [Installation](#installation) steps with `capture-prompt` as the skill name.

> **Requirement:** Your project must be a git repository with a remote configured (e.g., GitHub). The skill commits and pushes automatically after saving.

### Usage

This skill is user-invoked only; it never triggers automatically. In Claude Code, type:

```
/capture-prompt
```

Claude will collect the following fields one at a time:

| Field | Description |
|---|---|
| Title | Short descriptive name for the prompt |
| Version | Semantic version (e.g., `1.0`, `1.1`, `2.0`) |
| Intended Use | One sentence describing what the prompt accomplishes |
| Original Prompt | The raw user input before any refinement |
| Tool Used | Model or tool used to generate/refine the prompt |
| Modified Prompt | The final polished version |
| Tags | One or more descriptive tags (see rules below) |

### Prompt File Format

Files are saved as `YYYY-MM-DD_short-slug_v<version>.md` with this structure:

```markdown
---
title: "Prompt Title"
version: "1.0"
date: YYYY-MM-DD
tags: [tag1, tag2]
---

## Intended Use
What this prompt is designed to accomplish.

## Original Prompt
The raw, unmodified prompt the user started with.

## Tool Used
The tool or model used to generate/refine the modified prompt.

## Modified Prompt
The final, refined version of the prompt.
```

### Tag Rules

- Single words or hyphenated compounds only, **no spaces** (e.g., `prompt-engineering`, not `prompt engineering`)
- Letters, numbers, and hyphens only, no special characters (`!`, `#`, `@`, `/`, etc.)
- Maximum 30 characters per tag
- Lowercase (auto-corrected silently)

### Original Prompt Readability

The skill automatically applies these readability fixes to the Original Prompt field before saving:

- Capitalizes the first word of every sentence and all acronyms
- Adds end punctuation where missing
- Breaks run-on text into logical paragraphs
- Formats URL lists as markdown bullets
- Fixes compound-modifier hyphenation (peer-reviewed, fact-based, AI-generated)

---

## `/career-positioning-studio`

Turn a LinkedIn profile (plus optional website / GitHub / existing CV) into a four-part career package: a LinkedIn update plan, an ATS-safe master CV, a 6–12 month professional development plan, and 10 target-role recommendations with ready-to-paste search queries. Includes a follow-up workflow for iterative refinement.

This is a bundled skill: `SKILL.md` plus reference files (`output-templates.md`, `job-sources.md`).

**Install:** follow the [Installation](#installation) steps with `career-positioning-studio` as the skill name.

### Usage

The skill triggers automatically on natural-language openings like:

- "Help me update my LinkedIn"
- "Write me a new CV / resume"
- "Build me a professional development plan"
- "What jobs should I be applying for"
- "Career package"
- Pasting a LinkedIn URL or uploading a LinkedIn / résumé PDF in a job-search context

### Inputs

| Input | Required? | Notes |
|---|---|---|
| LinkedIn profile content | yes | Pasted text, PDF (read natively), or URL |
| Personal website / portfolio URL | no | Improves brand context |
| GitHub URL | no | Engineering signal |
| Existing CV / résumé | no | Text or PDF |
| Career-goal Q1 | recommended | Target titles |
| Career-goal Q2 | recommended | Target industries or employer types |
| Career-goal Q3 | recommended | Geography, timeline, constraints |

### Outputs

Four standalone Markdown files saved to your workspace folder:

| File | Contents |
|---|---|
| `LinkedIn_Update_Plan.md` | New headline (2 options), About section, experience rewrites, top-10 skills, profile-hygiene checklist |
| `Master_CV.md` | ATS-safe reverse-chronological CV with `[FILL: …]` placeholders for missing data |
| `Professional_Development_Plan.md` | Tiered certification roadmap, hands-on projects, networking milestones, curated learning resources |
| `10_Target_Roles.md` | Ten realistic role targets with employer types, fit scores, gap items, and LinkedIn / Indeed search queries |

### Refinement

After delivery, ask follow-up questions or request changes; the skill rewrites only the affected file(s). Examples:

- *"Make the CV more concise"*
- *"Add a project focused on AI security"*
- *"Swap target role 3 for something contract-friendly"*
- *"Why did you recommend that cert?"*

Clarification questions are answered in chat without modifying any files. Change requests rewrite the relevant file(s) and re-save.

### Anti-hallucination guards

- Never invents certifications, employers, dates, or metrics not in the source.
- Flags missing items with `[FILL: …]` placeholders the candidate must complete before sending.
- Calibrates claims honestly (e.g., "20+ years cybersecurity" rather than "24 years" if the first four years weren't security-titled).
- Asks one clarifying question rather than guessing on ambiguous requests.

### Companion artifact

A standalone Cowork HTML artifact version of the same workflow runs the same prompts outside this repo: an interactive form, in-browser PDF text extraction, three export formats (`.md`, `.pdf`, `.docx`), and a chat-style refinement panel. The skill version is leaner because Claude's native tools handle PDF reading, file I/O, and conversation directly.

---

## `/interaction-log`

Maintain a single self-contained `Interaction-Log.html` at your workspace root: a browsable, offline record of your Claude Code work sessions. Each run appends one entry for the session (the folder that changed most, every prompt you sent verbatim, and a summary of what changed), grouped into collapsible folder blocks with the newest activity on top. The log is one HTML file with no server, database, or external dependencies, and the skill creates it from a built-in template on first run.

**Install:** follow the [Installation](#installation) steps with `interaction-log` as the skill name.

### Usage

This skill is user-invoked only; it never triggers automatically. At the end of a work session, type:

```
/interaction-log
```

Add an optional note that gets folded into the change summary:

```
/interaction-log shipped the v2 release
```

### What it captures

| Field | Description |
|---|---|
| Date | Today's date as `YYYY-MM-DD`, checked live |
| Primary folder | The most-changed folder this session, as a path relative to your workspace root |
| Prompts | Every prompt you sent this session, verbatim and in order |
| Summary of changes | A concise bullet list of files created or edited, commits or pushes, and other folders touched |

### How it works

- The log lives at `Interaction-Log.html` at your workspace root, the top-level folder you run Claude Code from. On first run the skill creates it from a built-in template (Royal violet "field guide" styling, light and dark themes, expand and collapse controls).
- Entries are grouped by folder, then by date, newest first. Re-logging the same folder on the same day appends to that day's entry, a new day prepends a new dated section, and a new folder is inserted at the top.
- Everything stays local and self-contained. The skill does not commit or push; version control is left to you.

---

## `/new-project`

Guide Claude through setting up a new software project from scratch, adding items to a structured backlog, or running a QC audit of an existing project.

**Install:** follow the [Installation](#installation) steps with `new-project` as the skill name.

### Usage

In Claude Code, type:

```
/new-project
```

Or trigger it naturally by asking to start a new project, add a backlog item, or run a QC check.

Claude will ask which mode you need:

```
A -- Set up a new project
B -- Add an item to the backlog
C -- Run a QC check
```

### Modes

| Mode | What it does |
|---|---|
| **A -- New project** | Creates the project root, `_archive/` and `RELEASE/` folders, `CLAUDE.md`, archive documents (`CHANGE_LOG.md`, `BUILD_OVERVIEW.md`, backlog file, `QC.md`), `.env`, and exclusions file. Optionally initialises git and creates a GitHub repository. |
| **B -- Add to backlog** | Collects the request and priority (P0 critical / P1 high / P2 medium / P3 low), then appends a formatted `BL-N` entry to the project backlog file. |
| **C -- QC check** | Checks for consistency issues, dead code, stale references, or security problems, and logs findings to `_archive/QC.md` with `QC-N` numbering. |

### Standing rules

These apply throughout every session regardless of mode:

- Before any change: ask implement-now or add-to-backlog
- After every task: update `CHANGE_LOG.md` and confirm the entry number
- Credentials: never paste tokens into chat -- store in `.env` and reference as `$VARIABLE_NAME`
- Archive before deleting: copy to `_archive/` first, then remove, then log
- Timestamps: update the `**Last updated:**` header on every file touched

---

## `/pdu-claim-info`

Evaluate any professional learning content against the three PMI Talent Triangle categories (Ways of Working, Power Skills, Business Acumen) and receive a PDU claim analysis with executive summary, category strength ratings, and exactly three claiming options using the standard 0.25 / 0.5 / 0.75 / 1.0 PDU scale.

On first run the skill fetches the live PMI CCR handbook and saves it to memory. It prompts you to refresh once per calendar year, and uses a four-attempt URL resilience sequence if the primary link is unavailable.

**Install:** follow the [Installation](#installation) steps with `pdu-claim-info` as the skill name.

### Usage

The skill triggers automatically when you submit any learning content, or when you ask:

- "Where does this fit for PDUs?"
- "Can I claim PDUs for this?"
- "What qualifies as Business Acumen / Ways of Working / Power Skills?"
- Paste a video transcript, article, podcast summary, course description, or conference session notes

No explicit PDU question is needed: submitting content is the trigger.

### Supported Content Types

| Format | Example |
|---|---|
| Video transcript | Paste the full or summarized transcript |
| Article or blog post | Paste the text or provide the URL |
| Course description | Module outline, syllabus, or course page |
| Podcast summary | Episode notes or summary text |
| Conference session | Session abstract or notes |
| Book chapter | Chapter summary or pasted excerpt |

### Output Structure

Every analysis produces:

| Section | Contents |
|---|---|
| Executive Summary | 2-3 sentences: content overview and primary PDU verdict |
| Ways of Working | Strength rating (Strong / Moderate / Weak / None) with justification |
| Power Skills | Strength rating with justification |
| Business Acumen | Strength rating with justification |
| Practical Claiming Guidance | 3 options with PDU value (0.25 / 0.5 / 0.75 / 1.0), category split, and CCRS path |
| Resources to Learn More | PMI CCR Handbook, CCRS portal, and content-specific links |
| Citations | APA-formatted references for the content and PMI sources |

### PDU Reference

| Certification | Cycle | Total PDUs | Min Each Category |
|---|---|---|---|
| PMP | 3 years | 60 | 8 |
| PMI-ACP | 3 years | 30 | 4 |

Power Skills and Business Acumen PDUs apply to both PMP and PMI-ACP simultaneously.

### Live Handbook Sync

On first run the skill fetches the PMI CCR handbook from two official sources and saves the extracted requirements to memory. It uses a four-attempt resilience sequence if the primary URL is unavailable:

1. Direct PDF URL (primary)
2. Maintain Your Certification page
3. Targeted web search on pmi.org
4. Broader web search across recognized PM sources

If all four attempts fail, the skill proceeds with stored or built-in defaults and tells you the date of the last successful fetch.

---

## Repository layout

| Path | Contents |
|---|---|
| [`skills/`](skills/) | One folder per skill; each contains `SKILL.md` plus any supporting files |
| [`skills/dist/`](skills/dist/) | Packaged `.skill` bundles, one zip per skill |
| [`scripts/package-skills.sh`](scripts/package-skills.sh) | Rebuilds the bundles in `skills/dist/` |
| [`docs/`](docs/) | Case studies, including [`LLM_Prompts_I_Like_WORKFLOW.md`](docs/LLM_Prompts_I_Like_WORKFLOW.md) |

---

## License

MIT
