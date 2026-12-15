# AGENTS.md — for Codex (and any coding agent other than Claude Code)

This repo was built with Claude Code. Its rulebook is **`CLAUDE.md`**: read it first and follow it
as if it were written to you ("Claude" there means the coding agent, so you). Then read
**`docs/STATUS.md`** for where things stand. This file adds what Claude kept outside the repo
(machine notes, how FL likes to work) and what differs for you. Decision #64.

## Start of every session

1. Read `CLAUDE.md`, then `docs/STATUS.md` (the "Handoff" block at the top of Next action lists
   every open item). Read `docs/JOURNAL.md` / `docs/NOTES.md` when a task touches earlier work.
2. Check the last daily run and tell FL in two or three lines (in Chinese): did it run, new DE
   jobs, how many the AI step briefed and what it cost, how many are worth applying, alarms that
   need her, failed sources. Report: `output/daily/latest.md`; runs: table `ops.daily_runs`.
3. If `private/HANDOFF.md` exists, read it: application status and anything FL is waiting on.

## Working with FL

- Answer in **Chinese**, plain words first, then the technical detail. She is moving from BI into
  data engineering and must be able to explain the work in interviews.
- **Design before code**: propose, wait for her OK. Say which files you change.
- She does not run commands. Run them yourself; if she must, give one simple PowerShell command.
  Never send her to WSL, Ubuntu or Git Bash. Linux-only things run in Docker.
- Don't hand her a long list of questions at once; take one step at a time.
- When she has to approve AI output, labels or rules, show the **source text next to it** (a local
  review page in `output/`, which is gitignored), as `agents.evaluate_prompt --review` does.
- Test the whole flow end to end before anything costs money; no paid backfills without her OK.
- Her career targets, compensation and real details live only in `private/`. Never copy them out.

## Privacy (the one rule that has been broken before)

- Never write FL's name, her employers (current or earlier), schools, email, phone or address in a
  committed file or a commit message. Describe her resume by role: "current role", "an earlier
  role". Watch for indirect hints too (an example that only fits one employer). Decisions #17, #61-63.
- The git hooks in `.githooks/` block such commits (`pipeline.privacy_check`, #62). They are on in
  this clone (`git config core.hooksPath .githooks`). **Never use `--no-verify`.**
- Never commit `private/`, `.env`, real resumes, keys or tokens. Check `git status` before committing.
- Git author for this repo is "Felix" (repo-local config). Don't change global git config.

## Machine notes (Windows 11, PowerShell)

- **uv** is not on PATH: run `& "$env:USERPROFILE\.local\bin\uv.exe" run ...`. Run uv from
  PowerShell, not Git Bash (Git Bash once broke the managed Python 3.12 link). A harmless "Missing
  expected target directory for Python minor version link" message may print.
- **Docker** is a per-user install: `$env:LOCALAPPDATA\Programs\DockerDesktop\resources\bin\docker.exe`
  (add that folder to PATH for `docker compose`). The engine runs only while the Docker Desktop
  app is open. If it says "manually paused", ask FL to click **Resume**; don't resume it yourself.
- Postgres runs in Docker (`jobhunt-postgres`, 127.0.0.1:5432; settings in `.env`). Database tests
  skip when it is down. **Never `docker compose down -v`** (deletes all data).
- **Encoding traps:** Chinese text typed into a PowerShell command line can arrive as `?`; an escape code
  for an invisible character (a zero-width space, for example) can be written into the file as the
  real, invisible character; `sed` in Git Bash eats
  regex backslashes. Write such content through a Python script or a file edit, then check the
  bytes. Put multi-line Python in a `.py` file rather than inline in PowerShell.
- The daily run is a Windows scheduled task, "de-job-hunt-agent daily": 9:30 a.m. Los Angeles time,
  plus 5 minutes after login if today hasn't run, with catch-up after sleep (#29, #43). A run that
  crashes resumes from its saved steps on the next run the same day (#58).

## What is different for you

- **`.claude/skills/*/SKILL.md` are not instructions for you.** They are the prompts the pipeline
  sends to the Claude API (JD analysis, resume tailoring, review...). Changing one changes
  production behavior: it needs a version bump, `agents.skills lock`, an evaluation against the
  golden set and FL's OK (#22, #30).
- **Submitting applications** (#53) relied on Claude Code's built-in browser to fill forms. If you
  have no browser tool, prepare everything (`application_queue build --only ID`, FL approves,
  `approve` writes the submit pack in `output/queue/<date>/submit_pack/`) and let FL fill and
  submit the form herself; then record it with `applied`. Never create accounts, enter passwords
  or solve CAPTCHAs, and never click a final Submit yourself.
- Claude-only tools (session notes, artifacts, task lists) don't exist for you; the docs in `docs/`
  are the whole memory. Write as you go, as `CLAUDE.md` says.

## Everyday commands

All from the repo root in PowerShell; `uv` below means the full path above.

| What | Command |
| --- | --- |
| Tests and lint | `uv run pytest -q` · `uv run ruff check .` |
| Privacy scan of every tracked file | `uv run python -m pipeline.privacy_check --all` |
| Run today's pipeline by hand | `uv run python -m pipeline.daily` (`--if-not-run-today` skips if done) |
| Rebuild dbt models | `uv run python -m pipeline.analytics` |
| Dashboard (localhost:8501) | `uv run streamlit run dashboard/app.py` |
| Preview a batch, free | `uv run python -m agents.application_queue build --dry-run --date YYYY-MM-DD` |
| Build one named job (about $0.2) | `... build --only POSTING_VERSION_ID --date YYYY-MM-DD` (one batch per date) |
| FL's decisions | `... approve N --date D` · `... pass N --reason "..." --date D` · `... applied N --date D` |
| News after applying | `... track N --to STATUS --date D`, STATUS one of recruiter_screen, tech_screen, onsite, offer, rejected, ghosted, withdrawn |
| All applications | `uv run python -m agents.application_queue list` |
| AI spending | `uv run python -m agents.llm costs` |
| Alarms waiting for FL | `uv run python -m pipeline.alarm_report` |

Costs to mention before running: tailoring a resume is about $0.2 a job (Opus); the daily briefing
is a few cents (Haiku, capped at 50 jobs a day).
