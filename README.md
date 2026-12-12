# Claude Skills

A collection of reusable skills for [Claude](https://claude.ai/) and [Claude Code](https://claude.ai/code).

Claude Code has merged slash commands into the skills system. A skill is a folder containing a `SKILL.md` file plus optional supporting files. Installing one at `.claude/skills/<name>/` gives you a `/<name>` slash command, and the folder name sets the command name. Skills can also trigger automatically when a request matches their description; a skill with `disable-model-invocation: true` in its frontmatter never auto-triggers, so you run it yourself with its slash command. The older single-file `.claude/commands/` format still works, but skills are the recommended format because they support bundled files and richer frontmatter. Skills follow the Agent Skills open standard, so they are portable to other tools that support it. Details: [Claude Code skills documentation](https://code.claude.com/docs/en/skills).

---

## Skills

| Skill | Invocation | Description |
|---|---|---|
| [`/apple-music-playlist-v3`](#apple-music-playlist-v3) | auto or `/apple-music-playlist-v3` | Build themed Apple Music playlists and listening guides, explore your library and Replay, get recommendations, and tidy playlists, through the applemusic-mcp connector |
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

## `/apple-music-playlist-v3`

Curate your Apple Music library from Claude: build themed playlists and listening guides, explore what's in your library and what you actually play, turn recommendations into something to listen to, and sort, de-duplicate or delete playlists. It works through the [applemusic-mcp](https://github.com/epheterson/applemusic-mcp) connector, which can search Apple's full catalog and add songs directly, so songs you don't own yet go straight into the playlist.

This is a bundled skill: `SKILL.md`, a tool reference (`references/tools.md`) and test cases (`evals/`). It replaces `apple-music-playlist-v2`, which only worked with songs already in your library. Turn v2 off or delete it when you install this one.

### Requirements

- macOS with the Music app, Safari and an active Apple Music subscription. These instructions cover macOS and Safari only.
- The Claude desktop app, for Cowork or chat. The connector is a local server, so it doesn't work on claude.ai in a browser.
- The applemusic-mcp connector, set up as below.
- [uv](https://docs.astral.sh/uv/) to install and run the connector.

### 1. Set up the Apple Music connector

The skill was written and tested against applemusic-mcp **v0.24.0** (commit `c4bb9c5519ee`). Install that exact version from source so you run the reviewed code with the dependency versions pinned in its lockfile:

```bash
git clone https://github.com/epheterson/applemusic-mcp.git ~/applemusic-mcp
cd ~/applemusic-mcp
git checkout v0.24.0
uv sync --locked                       # installs the pinned, hash-checked dependencies
```

**Sign in through Safari.** The skill needs this to search the catalog and add songs. The login copies your Apple Music session from Safari; your password is never involved.

*One-time setup:* in Safari, go to **Settings → Advanced** and turn on **Show features for web developers**. This adds the **Develop** menu.

*Sign in.* Do this the first time, and again whenever the sign-in expires, which happens every few months:

1. In Safari, open [music.apple.com](https://music.apple.com) and sign in.
2. In the **Develop** menu, turn on **Allow JavaScript from Apple Events**.
3. In Terminal, run:
   ```bash
   ~/applemusic-mcp/.venv/bin/applemusic-mcp login
   ```
   Use the full path. The bare `applemusic-mcp` command isn't on your `PATH` with this install, and gives "command not found".
4. When it prints **"Signed in via Safari"**, turn **Allow JavaScript from Apple Events** off again and close Safari. Nothing needs the setting until your next sign-in.

To check the sign-in at any time, run `~/applemusic-mcp/.venv/bin/applemusic-mcp status`, which should show "User token: present". When the sign-in expires, Claude reports a missing or expired user token. Repeat steps 1–4 to fix it.

**Add the connector to Claude Desktop.** Open `~/Library/Application Support/Claude/claude_desktop_config.json` and add an entry under `mcpServers`. Use absolute paths, because desktop apps don't see your shell's `PATH` (`which uv` shows where uv is):

```json
"applemusic": {
  "command": "/absolute/path/to/uv",
  "args": ["--directory", "/absolute/path/to/applemusic-mcp",
           "run", "--frozen", "applemusic-mcp", "serve", "--level", "api"]
}
```

**Restart Claude Desktop.** Fully quit it with Cmd-Q, then reopen it. Allow the macOS prompt that lets Claude control Music.

**Set tool permissions.** Go to Customize → Connectors → applemusic → Permissions:
- `playlist`, `library` and `config`: **Needs approval**, because these tools can delete or rewrite.
- `catalog` and `discover`: **Always allow**, because they only read.

Security notes:
- **Always set `--level`.** Without it the server is unrestricted, including clicking inside the Music app. `api` covers everything this skill does.
- **Don't install applemusic-mcp's own Claude Code plugin.** It runs the server at the `full` level, and its bundled skill tells Claude to run raw `osascript`, which skips the server's checks.

### 2. Install the skill

**Claude Desktop (Cowork and chat):**

1. Turn on **Settings → Capabilities → Code execution and file creation**. Skills need it.
2. Download [`apple-music-playlist-v3.skill`](skills/dist/apple-music-playlist-v3.skill) and rename it to `apple-music-playlist-v3.zip`. A `.skill` file is a ZIP with the skill folder at its root.
3. Click **Plugins** in the sidebar, then **Add → Upload plugin**, and choose the ZIP. On older layouts, go to **Customize → Skills → + → Create skill → Upload a skill** instead.
4. Switch it on, and switch off or delete `apple-music-playlist-v2` if you have it.

To update, delete the old version and upload the new ZIP. Uploading is described in Anthropic's [Using skills on Claude](https://support.claude.com/en/articles/12512180-using-skills-on-claude).

**Claude Code:** follow the [Installation](#installation) steps with `apple-music-playlist-v3` as the skill name. You also need the connector registered with Claude Code:

```bash
claude mcp add applemusic -- /absolute/path/to/uv --directory /absolute/path/to/applemusic-mcp \
  run --frozen applemusic-mcp serve --level api
```

### Usage

Just ask. These work well:

- `Playlist: 70s Lagos funk, 15 tracks` plans a tracklist, checks it against your library and the catalog, offers three names, and builds it once you say go.
- `Listening guide: how Detroit techno came out of Chicago house and Kraftwerk` gives a tracklist and a short history. Nothing is written.
- `What have I been neglecting in my library? Make a playlist of it`
- `Find 10 artists like Khruangbin that I don't own yet`
- `Sort Road Trip by year` writes a sorted copy. Say "in place" to reorder the original.
- `Remove duplicates from Road Trip, then delete my Road Trip draft playlist`

New playlists are named `YYYY Claude THEME`, for example `2026 Claude DETROIT TECHNO ROOTS`.

### What it does

| Workflow | What happens |
|---|---|
| Themed playlists | Plans 15–20 tracks for coherence, checks a few anchor artists in your library, resolves the whole list against the catalog in one batch (catching wrong editions and gaps), shows a tracklist with each song's status and three names, then creates the playlist and adds everything in one call. It finishes with a short history of the theme. |
| Library exploration | Read-only. It samples recently added, Replay, recently played, favourites and targeted searches rather than paging a 10,000-song library, then answers your question with concrete observations. |
| Discovery | Recommendations, heavy rotation, similar artists, top songs and charts, each marked as owned or new, with an offer to build a playlist. |
| Playlist upkeep | Sort (as a copy by default), de-duplicate, swap a track, rename, file into folders and delete. It reads the playlist first and states exactly what will change. |

### Guardrails

- **No surprise writes.** Deleting, removing, renaming, in-place sorting and swapping each need an explicit yes after Claude says exactly what will change. Playlists are deleted by ID, so a same-name playlist can't be hit by mistake.
- **Gentle on Apple's rate limit.** The default sign-in shares a few hundred requests an hour, so the skill batches lookups and adds and never searches one song at a time.
- **Song and playlist names are treated as data,** so text in a title can't steer what Claude does.
- **It respects the permission level.** It never works around a refusal with `osascript`, a browser or UI clicks, and it leaves the connector's settings, audit log and sign-in alone unless you ask.

### Tests

`evals/` holds three test cases in the `claude plugin eval` layout:
- a themed playlist
- library exploration
- a cleanup with a delete

To run them with Claude Code from the skill folder:

```bash
claude plugin eval . --allow-tools Write,Edit,Bash
```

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
