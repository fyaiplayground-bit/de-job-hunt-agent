# Status

**Last updated:** 2026-12-14 · **Phase:** Milestone 5: applying and tracking; FL travels and works with Codex for a while (handoff below, #64)

Update this file at the end of every work session: what got done, what's next, what's blocked.

## Where we are

- Design confirmed (see `docs/DESIGN.md`, `docs/DECISIONS.md`).
- Repo is on GitHub (public): https://github.com/fyaiplayground-bit/de-job-hunt-agent.
- **Milestone 1 complete (2026-10-31):** daily ingestion from Greenhouse, Lever and freehire into Postgres (raw, idempotent), safety gate with deterministic triage and the rules loop, cross-source dedupe, scheduled daily run with report. M1 interview note in `docs/INTERVIEW_NOTES.md`.
- FL's real resume and Evidence Bank are in `private/` (Milestone 5). Since 2026-11-15 the local `.env` sets `PROFILE_DIR=private`, so scoring, the report and the queue use her real profile; tests still use the fictional sample in `data/sample/` (decisions #16, #28).

## Waiting on FL

- [x] Put the starter kit in a folder named `de-job-hunt-agent` and open it in Claude Code
- [x] GitHub account + empty **public** repo named `de-job-hunt-agent` (no README, no .gitignore — we have our own)
- [x] Install Docker Desktop
- [x] Anthropic API key from the Claude Console (own workspace + monthly spending limit) in `.env`; first live `agents.llm ping` ok 2026-11-01. Key expires **2027-04-30**: remind FL to rotate around 2027-04-15 (new key in the same workspace, replace the line in `.env`, Claude runs `agents.llm ping`)
- [x] Personal AWS account + S3 bucket for backups (2026-11-09), with the 30-day `daily/` lifecycle rule (FL confirmed in the console; the backup key can't read it)
- [ ] Open questions (can wait until Milestone 5): target archetype(s); location / remote, comp floor, work-authorization answers; companies to exclude; daily application target

## Milestones

### Milestone 1 · Week 1 · Skeleton + ingestion
- [x] git init, first commit, push to GitHub
- [x] `docker-compose.yml` with Postgres; confirm it starts
- [x] Python project setup (dependencies, ruff, pytest)
- [x] JD safety gate (adapted from ai-job-search)
- [x] Ingestion: Greenhouse + Lever for a starter list of companies → raw tables (19 boards; the small-company target list comes in M5)
- [x] Ingestion: freehire.me; LinkedIn public listings behind a flag (default off) — LinkedIn built and tested, no live request yet (#24)
- [x] Idempotent load + dedupe (including the same job arriving from freehire and Greenhouse/Lever); daily run script — #21, #24, #27; scheduled daily (9:30 LA since #29), desktop shortcut to the report
- [x] Alarm triage + rules loop step A: deterministic tiers, `config/triage_rules.toml`, golden set, `pipeline.alarm_report` (#22)
- [x] Rules loop step B: labels table, labeling command, `evaluate_rules` comparing proposed vs current rules; walked once end to end (#23)
- [x] Fake sample profile in `data/sample/`: a made-up DE-transition candidate (resume, Evidence Bank, Applicant Profile) in exactly the formats the real ones will use — TOML + resume.md, checked by `agents.profile check` (#28)
- [x] M1 interview note in `docs/INTERVIEW_NOTES.md`

### Milestone 2 · Week 2 · Agents
- [x] Agent modules loading rules from `.claude/skills/` — 2.1: skill loader + prompt lock, LLM client with cache (#30)
- [x] Resume template: Typst (#30), one-page template with bundled fonts (2.4, #36)
- [x] jd-analysis (2.2: brief schema, golden set + evaluation, prompt v3, daily briefs of new jobs; #31–#33)
- [x] fit-scoring as code (2.3: vocabulary matching, 70/20 score, dealbreakers, daily "worth applying"; #35) and coverage checks (#34)
- [x] PDF compile-and-inspect; ATS text-layer check (2.4, `agents/pdf_checks.py`, `agents.render_resume`; #36)
- [x] Tailor → reviewer → revise loop (2.5, #38)
- [x] Approval queue output with a submit pack (2.6, #40); submitted from Claude Code since #53
- [x] End-to-end test: real JDs from the pipeline + the sample profile → tailored PDFs (5-job trial 2026-11-03; FL still to read them)

### Milestone 3 · Week 3 · Modeling + reporting
- [x] dbt models: staging → skills → marts (#41)
- [x] Daily coverage report (Agent 9, #41)
- [x] Streamlit dashboard (skill trends, application funnel, #41)

### Milestone 4 · Week 4 · Production polish
- [x] Airflow DAG calling the pipeline steps (4.3, 4.4 on 2026-11-09; run by hand only, the Windows task keeps 9:30: #45-#47)
- [x] ~~FastAPI endpoints~~: dropped with the cloud move (#59, 2026-11-17)
- [x] S3 backup after each daily run (#44; first real backup and restore check 2026-11-09)
- [x] README with architecture diagram; M4 interview note (2026-11-10)

### Milestone 5 · Go live with FL's real profile
- [x] FL provides her resume + summaries of GH Archive, Python Practice, Data Engineer career
- [x] Build the real Evidence Bank and Applicant Profile in `private/` (same format as the sample; 2026-11-12 to 11-14)
- [ ] Answer the open questions; fill `private/target_companies.md`
- [x] Point the config from `data/sample/` to `private/` (2026-11-15); first real tailored resumes reviewed (3 jobs, 2026-11-14)
- [x] Fit-scoring rules v5: skip only jobs outside the US during the test phase (#51)
- [ ] Start the daily submit queue (small companies first): first application sent 2026-11-16 (Sigma, #53)

## Next action

### Handoff (2026-12-14): FL travels and works with Codex

Codex reads `AGENTS.md`, which points to `CLAUDE.md` for every rule and adds the machine notes Claude kept outside the repo (#64). Application details, interviews and private files: `private/HANDOFF.md` (not committed).

- **State:** repo clean and pushed; daily runs ok every day the laptop was on (run 37 on 2026-12-14: 277 new jobs, 55 DE); 786 tests pass; pre-commit privacy hook on (#62).
- **Applications** (`application_queue list`): Sigma applied 11-16 (no reply, over 21 days), Disney in interviews, Rhythm rejected, Bison passed. Status updates come from FL; record them with `track` (#57).
- **Waiting on FL:** (1) resume headline without seniority words ("Data Engineer", not "Sr/Senior ..."): proposed 2026-12-01, not built; it changes the `resume-tailoring` skill (version bump) and adds a check in `agents/resume_checks.py`. (2) the clearance gap below. (3) 25 unlabeled review alarms (`pipeline.alarm_report`); none reach the LLM.
- **Submitting while Claude Code's browser isn't there:** build and approve as usual; FL fills the form from the submit pack and submits; then mark it `applied` (AGENTS.md).
- **Laptop off for more than 7 days:** the search window catches up at most 7 days, so some older freehire jobs are missed; nothing already stored is lost.

**FL, when ready:** the next job. Dry-run, `build --only ID` for the job she names (about $0.2), she approves, the form is filled, she clicks Submit (#53, #60). Batches are one per date. Jobs at FL's current employer are never queued (queue rules v4, #61).

**FL any time:** news on an application (screen, rejection, offer...): Claude records it with `application_queue track N --to STATUS --date BATCH` (#57); the dashboard's Applications tab shows where each stands.

**Claude, to propose:** clearance requirements cut off by freehire's shortened descriptions slip past the clearance rule (The Bison Group, TS/SCI, passed 2026-11-16); jd-analysis notes the likely clearance in `hidden_signals` but fit scoring reads only `clearance`. Options: fetch the full posting for jobs headed to the queue, or count a hidden clearance signal. Through the loop.

**FL any time:** send jobs found on LinkedIn (company + title); Claude runs `pipeline.find_job` and reports; `--stats` gives coverage.

**Claude, after a few more days of briefs:** run `agents.fit_scoring unmatched` and grow `config/skill_vocabulary.toml` through the loop.

**Claude, at a login:** the login trigger (#43) hasn't been seen firing for real yet; check `output/daily/daily.log` after FL's next sign-in on a day the 9:30 run was missed.

**FL's goal for later (2026-11-04):** automate submission as far as possible (first step taken 2026-11-16, #53). Design it with real sites: Claude can fill forms up to the final page, never enters passwords, creates accounts or solves CAPTCHAs, and a person approves every batch. Of today's 5 jobs, 4 are on sites that usually need an account and 1 is an aggregator link.

**Not built yet:** the outreach agent (DESIGN agents 3 and 7, skill `outreach-drafting` written, no module), and the submission flow FL wants automated as far as allowed (above). Both belong to Milestone 5 or after.

**Also for FL:** (1) 100 jobs in scope on 11/05, 50 over the cap: FL kept the cap at 50 and said to look again once there was more volume. (2) 25 unlabeled review alarms as of 2026-12-14 (`pipeline.alarm_report`, `pipeline.labels add`); none reach the LLM.

**Laptop sleep:** a run that starts and then the laptop sleeps freezes until it wakes (run 14 started 11/11 19:08, finished 11/12 20:26, all ok). The scheduled task then counts as still running, so the next day's 9:30 start is skipped; the following run's search window catches up the missed days, so nothing is lost.

**Cloud and FastAPI:** not doing them (#59); revisit only if submission itself becomes automatic. Airflow is stopped; start it only on request (NOTES, 常用操作).

Standing facts: JD briefs run on Claude Haiku 5.5 (`JD_ANALYSIS_MODEL` in `.env`) and resume work on Opus 5.5 until Milestone 5 (#48); remove that line to go back to Opus. Fit-scoring rules v4 (DE ranked above AE, #49) and vocabulary v3 are live (#42); the next daily run is their first real use. The 87 `jd-analysis@3` briefs stay as they are and are not re-briefed (FL, 2026-11-04); scoring and tailoring work from new jobs only. jd-analysis v4, resume-tailoring v4, resume-reviewer v2 and vocabulary v2 are live (#39). A skill named only in a posting's duties can drop out of the brief (totalwine's semantic layers); FL accepted this for now. The daily AI cap stays at 50 (FL, 2026-11-03). On a busy day the jobs over the cap are not briefed or retried: run 8 had 70 in scope and left 20, chosen by newest posting id rather than quality; the report shows the count, so revisit it once there are more days of volume. The clearance rule is on (fit-scoring rules v2, #37); FL fills in `has_security_clearance` and `can_obtain_security_clearance` at Milestone 5 (the sample has both false). Fit scoring skips only jobs outside the US during the test phase (rules v5, #51); salary is ignored for now (the profile's floor is a test value), and the big-tech phase will limit location to California, Washington, Texas. The daily run happens by itself at 9:30 LA (#29), catches up about 6 minutes after the laptop wakes, and also starts 5 minutes after login if today hasn't run (#43); check it at session start.

## Session log

- 2026-10-27 — Design finalized in the claude.ai Project; starter kit written.
- 2026-10-28 — Decided to build the full system first on a fake sample profile; real resume plugged in at Milestone 5.
- 2026-10-28 — Unzipped starter kit into place; git init on `main`; removed FL's name and employer from public files (decision #17); first commit pushed to GitHub. `.gitignore` now also covers `*.zip` and `.claude/settings.local.json`.
- 2026-10-28 — Cloned ai-job-search into `reference/` (gitignored, commit `83c788d`); added the "Borrowed from ai-job-search" table to DESIGN.md, the MIT header rule to CLAUDE.md, `LICENSES/ai-job-search-MIT.txt`, decision #18.
- 2026-10-28 — Docker Desktop installed (per-user, WSL 2). Added `docker-compose.yml`: Postgres 17, values from `.env`, port bound to 127.0.0.1, `pgdata` volume, health check. Verified: healthy, password login works, a test row survived `down` + `up`. `.env` created locally with a generated DB password (not committed).
- 2026-10-28 — Added `docs/JOURNAL.md` (step log with commits and undo) and `docs/NOTES.md` (study notes by topic); CLAUDE.md now says which doc holds what and to write the journal entry in the same commit as each step.
- 2026-10-30 — Python project set up with uv: Python 3.12.16, httpx / psycopg / python-dotenv, pytest + ruff, `pipeline/config.py`, smoke tests (4 pass with the DB up; DB test skips when it is down). Decision #19.
- 2026-10-30 — JD safety gate: copied the detection logic into `pipeline/posting_guard.py` (identical to upstream, 389 lines), our wrapper `pipeline/safety_gate.py`, their 59 tests ported plus 13 of ours; smoke tests split into unit (`test_config.py`) and smoke (`test_db_smoke.py`). Decision #20.
- 2026-10-30 — Greenhouse + Lever ingestion: 4 raw/gate tables via migrations, 19 boards, 2300 postings loaded; second same-day run added 0 (idempotent). Gate: 14 alarms, all false positives (10 "You are an AI pragmatist", 3 SSH in skill lists, 1 "as an AI/Tech evangelist"), 0 among 58 DE-type titles. DB host default → 127.0.0.1 (tests 69s → 2s). Decision #21.
- 2026-10-30 — Deterministic alarm triage (clean/benign/review/block) with rules in `config/triage_rules.toml` and a 39-case golden set; gate version now `d1-t1`, all 2300 postings recomputed from raw (clean 2286, benign 14, review 0, block 0), old results kept. Principle "code decides, AI proposes, rules change only through the loop" added to CLAUDE.md. Decision #22.
- 2026-10-30 — Rules loop step B: `gate.labels`, `pipeline.labels` (add/list/export), `pipeline.evaluate_rules`, `config/proposals/`. Walked the loop on real data: 14 false positives labeled → 5 golden cases; two weakening proposals rejected (one showed 0 changed postings and was caught only by the golden set), comment-only proposal passed. Rules stay v1. 191 tests pass. Decision #23.
- 2026-10-31 — freehire ingestion (7-day backfill, capped at 5000), LinkedIn built but off, exact cross-source dedupe views (7118 → 7073 jobs), `discover_boards`. Fixed a dedupe view that stalled at 7k rows (migration 007, 0.59 s). 211 tests pass. 9 new alarms await FL. Decision #24.
- 2026-10-31 — First real turn of the rules loop: 9 freehire alarms labeled false positive (13 golden cases), triage rules v2 adopted (zero-width editing artifacts no longer block; evaluation PASS, only the 5 labeled postings moved), recomputed 7,118 postings → block 0. HTTP identity per #25 (conventional crawler UA, Accept headers, jitter, LinkedIn 404 skip; no site-imitating header). 233 tests pass. Decisions #25, #26.
- 2026-10-31 — Daily run `pipeline.daily`: Docker auto-start, advisory lock, adaptive search window (2–7 days), report in `output/daily/` + `ops.daily_runs`; "new" by run ids. Two real runs ok, lock verified. CLAUDE.md: summarize the last daily run at session start. 244 tests pass. Decision #27.
- 2026-10-31 — Created the Windows scheduled task (8:30 LA, catch-up, on battery, headless) and the desktop shortcut "每日职位报告" with FL's OK; a manual trigger succeeded (result 0). Fixed a trigger saved with a fixed DST offset (would have run at 7:30 after Nov 1).
- 2026-10-31 — Fictional sample profile (Alex Sample, BI engineer → DE) in `data/sample/`: `evidence_bank.toml`, `applicant_profile.toml`, `resume.md`; `agents/profile.py` loads and checks them (resume traces to the Evidence Bank); `PROFILE_DIR` setting; private/README and skill files point at the profile folder; M1 interview note written. **Milestone 1 complete.** 269 tests pass. Decision #28.
- 2026-11-01 — First scheduled run (8:30) missed: laptop asleep 9:21 p.m.–9:03 a.m. Ran it manually (run 4: ok, 163 new, 30 DE, no alarms). Schedule moved to 9:30 with FL's OK (#29). Whether the catch-up fires stays unverified (see JOURNAL 1.12).
- 2026-11-01 — M2 design approved (#30: LLM reads and drafts, code scores and decides; Typst; Opus 5.5 at medium effort). Step 2.1: Anthropic SDK, `agents/skills.py` + `config/prompt_lock.toml` (prompt text can't change without a version bump), `agents/llm.py` (request builder, posting as data, structured output, fallback, `agents.llm_calls` cache with cost), `ping` and `costs` commands, migration 009. 297 tests pass. No live call yet: API key not set.
- 2026-11-01 — Step 2.2a: `config/analysis_scope.toml` (code pre-filter: 879 DE-titled → 442 in scope), strict brief schema, `jd-analysis` prompt v2, `agents.jd_briefs` (migration 010), `agents.jd_analysis run/show`. Live pilot: 20 briefs, $0.76, no declines. 308 tests pass. Decision #31.
- 2026-11-01 — Step 2.2b (part 1): golden set of 10 real postings (ids + expected values only), `agents.evaluate_prompt`, proposals jd-analysis v3 (years = overall requirement) and analysis scope v2 (skip snippets under 1,000 chars); board location moved out of the LLM input. Live eval: v3 years 10/10 (v2 7/10), must-haves 73/75 (v2 72/75), PASS; v3 at low effort equally good, $0.033 vs $0.038 a posting. Waiting for FL to review labels and approve. 317 tests pass.
- 2026-11-02 — 9:30 run missed (laptop asleep 9:18–19:33); the scheduled task caught up by itself at 19:39, 6 minutes after waking: catch-up verified (JOURNAL 1.13). Run 5 ok: 532 new jobs, 76 DE, 1 new alarm (CDW "AI forward company", likely false positive, FL to label). Local review page for the golden labels (`output/golden_review.html`, not committed) so FL can read each posting next to its labels.
- 2026-11-02 — FL reviewed the golden labels on the review page; nice-to-haves added to the golden set and checked by the evaluation (`--review` page built in). Adopted jd-analysis v3 (years = overall requirement), analysis scope v2 (skip snippets under 1,000 chars), effort stays medium. Decision #32. 425 postings in scope under v3. 320 tests pass.
- 2026-11-02 — Step 2.2c: the daily run now briefs that day's new in-scope jobs (cap `JD_ANALYSIS_DAILY_MAX` 50, switch `JD_ANALYSIS_ENABLED`), with an AI section in the report; an AI failure never costs the day's ingest; no backfill of the 425 existing postings (FL: test the whole flow first). Decision #33. Real runs 6 (partial: freehire read timeout) and 7 (ok) had no new in-scope jobs, so 0 briefed; first real use 11/03. 327 tests pass.
- 2026-11-02 — Labeled the CDW alarm a false positive (14 golden cases). Coverage checks: `pipeline.find_job` finds a job FL saw elsewhere or explains the miss with one live freehire check, logged in `ops.coverage_checks` (migration 011), `--stats` = measured recall. Trial: Netflix AE roles missed because they predate our first freehire backfill. FL answered the 2.3 questions (see Next action). Decision #34. 341 tests pass.
- 2026-11-02 — Fixed a silent data-loss bug in freehire paging (a short page mid-results was taken as the end; now paging follows `meta.total`). 30-day freehire backfill (FL approved, no AI): +4,939 postings, 15,434 jobs total; Netflix 10/20 AE role now found. Remaining gap: ~1,300 "data engineer" results beyond the API's 10,000 window only partly recovered via work-mode splits (daily 2-day runs are far below the window). 11 unlabeled review alarms wait for FL. 342 tests pass.
- 2026-11-02 — Step 2.3: fit-scoring as code (`agents/fit_scoring.py`, `config/fit_scoring.toml`, `config/skill_vocabulary.toml`, `agents.fit_scores` migration 012); the daily run scores the day's briefs and the report lists "今天值得投的". Trial on the 20 v2 pilot briefs: skip 11, apply 8, referral 1; a phrase-through-family false match (Snowflake) found and fixed. Decision #35. 361 tests pass.
- 2026-11-03 — 9:30 run missed again (laptop asleep until 19:03), catch-up started 19:09. Run 8 ok, the first full end-to-end test: 741 new jobs, 155 DE, 70 in scope, 50 briefed under `jd-analysis@3` for $2.08 (20 over the cap), 50 scored (22 worth applying, 28 skipped), 1 new review alarm, no failed sources; both new report sections present. Found: nothing checks security clearance, so a TS/SCI job ranked first.
- 2026-11-03 — Step 2.4: Typst one-page template with bundled Liberation Sans, `agents/resume_doc.py`, `agents/pdf_checks.py` (part copied from ai-job-search under MIT), `agents.render_resume` with a review page. Dates now use an ASCII hyphen; `resume-tailoring` v2. Sample renders to 1 page, all checks pass, byte-identical on re-render. Decision #36. 392 tests pass.
- 2026-11-03 — Clearance dealbreaker written as proposal `fit_scoring.v2` with `agents.evaluate_fit_rules` and 44 golden cases; two new Applicant Profile fields. Not adopted yet: waiting for FL's OK on the review page. 452 tests pass.
- 2026-11-03 — FL approved; clearance rule adopted as fit-scoring rules v2 (#37), skill v3, rescored: apply 20, skip 30, both Maxar TS/SCI jobs now skip. 452 tests pass.
- 2026-11-03 — FL kept the daily AI cap at 50 for now.
- 2026-11-03 — Step 2.5: tailoring loop (`agents/tailor.py`, `agents/resume_checks.py`, `resume-reviewer` v1, `resume-tailoring` v3, `ats-critic` v2, migration 013, review pages). Run by hand. Trial on 5 real jobs for the sample profile: all ready, one page, $1.02 total, about $0.18 each. Decision #38. 514 tests pass. FL still to read the results.
- 2026-11-04 — Run 9 ok on time: 59 new DE, 37 briefed for $1.42, 15 worth applying, 4 skipped by the clearance rule. FL's notes on the trial: proposals for resume wording, jd-analysis v4 (either/or lines are one must-have, job functions aren't skills) and vocabulary v2, evaluated, not adopted; review page labels now plain Chinese. $1.89. 535 tests pass.
- 2026-11-04 — FL approved: jd-analysis v4, resume-tailoring v4, resume-reviewer v2, vocabulary v2 adopted (#39). New briefs start with the next daily run; the 87 old briefs not re-briefed so far.
- 2026-11-04 — FL chose new jobs only: the 87 old briefs are not re-briefed.
- 2026-11-04 — Step 2.6: approval queue (`agents/application_queue.py`, `agents/queue_review.py`, `config/queue.toml`, migration 014), first real batch of 5 built for $0.23. Decision #40. M2 interview note written. **Milestone 2 complete** apart from FL's first approval.
- 2026-11-04 — FL approved the first batch (all 5). Submit pack written (SAMPLE_DO_NOT_SUBMIT); marking one applied was refused as designed. **Milestone 2 complete.** Form filling isn't built yet.
- 2026-11-04 — FL chose Milestone 3 next, before the S3 backup. dbt 1.12 with the Postgres adapter 1.11 and Streamlit 1.66 install together here (checked in a scratch environment).
- 2026-11-04 — Milestone 3: dbt project (56 steps pass), coverage report in the daily run, Streamlit dashboard. Two wrong numbers found by reading results, fixed. Coverage 47% of 87 postings for the sample. Decision #41. 593 tests pass. dbt's first real daily run is 11/05.
- 2026-11-05 — Run 10 ok, started by hand at 21:25 after a Windows Update reboot lost the 9:30 run: 165 new DE, 50 briefed for $1.96 (50 over the cap), 22 worth applying that day, dbt and the coverage section worked in a real daily run for the first time. Claude's mistake: a stray queue build cost $0.16 (JOURNAL 3.6).
- 2026-11-05 — FL approved: fit-scoring rules v3 and vocabulary v3 adopted (#42), which also corrects #39 on Sagility.
- 2026-11-05 — Daily run now also starts 5 minutes after login and skips if today already ran (#43). Skip verified through the real task; the login trigger itself awaits a real login.
- 2026-11-05 — FL agreed: deleted the stray 11/06 queue row (The Bison Group) and its page. Its resume and cached answers stay, so tailoring that job again is free.
- 2026-11-09 — Laptop asleep 11/06 2:16 a.m. to 11/09 8:13 p.m.: no runs for four days. The catch-up started 6 minutes after waking (run 11, ok, 5-day window: 249 new DE, 143 in scope, 50 briefed for $2.13, 93 over the cap). Step 4.1: S3 backup code (#44); a real 83 MB dump restored and matched; waiting for FL's AWS setup.
- 2026-11-09 — FL finished the AWS setup (bucket in us-east-1). First real backup: 83 MB daily and monthly copies, read back and restored, all tables matched; a restore from S3 matched too; the key can't delete.
- 2026-11-09 — FL confirmed the 30-day lifecycle rule on the backup bucket.
- 2026-11-09 — Step 4.3: the daily run split into saved steps for Airflow, behavior unchanged (#45). FastAPI set aside until the cloud decision.
- 2026-11-09 — Step 4.4: Airflow 3.3.2 in Docker runs the daily steps as a DAG, triggered by hand; run 12 green, backup fixed for the container and restore-checked (#46).
- 2026-11-10 — Laptop asleep until 19:06; the catch-up ran at 19:12 (run 13, first Windows run on the saved steps: every step ok, 502 new jobs, 45 briefed for $1.94, backup 86.1 MB). 4.5: the Windows task keeps 9:30, Airflow stays off (#47). README architecture diagram and M4 interview note: Milestone 4 done.
- 2026-11-10 — AI cost: Haiku and Sonnet tested on the jd-analysis golden set, and Opus's own run-to-run variation measured; JD briefs move to Haiku 5.5 until Milestone 5 (#48), resume work stays on Opus.
- 2026-11-10 — With FL's OK, backfilled the 164 open in-scope postings that had gone unbriefed over the daily cap, on Haiku 5.5 for $0.20; 325 current briefs scored, dbt rebuilt.
- 2026-11-12 — Run 14 (11/11) froze while the laptop slept and finished on wake: first daily briefing on Haiku 5.5, 50 briefed for $0.07 (Opus run 13: 45 for $1.94), backup 88.6 MB. No 11/12 run (the task was still running); 11/13 catches up.
- 2026-11-12 — Milestone 5 started: Evidence Bank round 1 (current role, 9 entries) drafted in private/, waiting on FL's last answers; round 2 is projects, education and earlier roles.
- 2026-11-12 — Evidence Bank round 1 done (current role: 11 entries, 30 skills, check passes; private/). Default one-page DE layout drafted. Next, round 2 from FL: earlier roles, education, projects, Applicant Profile answers. Claims stay at what FL has done: the dashboard CI/CD entry says she owns releases through the pipeline, upgraded only once she changes the pipeline herself.
- 2026-11-13 — After an AE interview FL confirmed the DE focus: fit-scoring rules v4 rank pipeline and infra DE above analytics engineering (#49); all 425 briefs rescored, top 20 now DE.
- 2026-11-14 — Evidence Bank round 2: earlier roles, education and both projects added (private/; check passes). Degrees may give the year only. Next: Applicant Profile answers, then the first real resume.
- 2026-11-14 — First real resume: Applicant Profile (contact real, other answers provisional) and a general DE resume in private/, one page, all checks pass. Next: FL confirms the provisional answers, then switch PROFILE_DIR to private.
- 2026-11-14 — First tailoring run on the real profile (top 3 jobs) exposed that the location check is off: two of the three were outside the US or onsite elsewhere. FL's call for the test phase: ignore salary and location except skip jobs outside the US. Next (new session): propose fit-scoring rules v5 with a US-only location check through the rules loop, then, with FL's OK, switch PROFILE_DIR to private and dry-run the first real approval queue.
- 2026-11-15 — Fit-scoring rules v5 adopted with FL's OK (#51): skip only jobs outside the US; 40 golden place cases; 13 jobs abroad moved to skip for FL's profile. `.env` now sets `PROFILE_DIR=private` (FL's OK): 453 briefs rescored (apply 179, referral 63, skip 211), dbt rebuilt. New `application_queue build --dry-run` shows the first real batch for free; building it waits for FL. Run 16 (11/15) started 17:40, before the switch, so its report still uses the sample; no 11/14 run. 737 tests pass.
- 2026-11-15 — Queue rules v2 adopted (#52): an exclude list for companies, starting with SynergisticIT; `build --dry-run --rules PROPOSAL` previews a proposal. The dry run now picks Sigma, Bison Group, Kaleidoscope, Disney and EdgeQ. FL chose not to build the batch yet: nothing tailored, $0.
- 2026-11-16 — First real application: Sigma Computing (Greenhouse, no account). Built for $0.17, FL approved, Claude filled the form in the app's built-in browser (Claude in Chrome not connected), FL attached the PDF and submitted; confirmation seen, marked applied. FL's form answers stored in the private profile. Submission now runs from Claude Code (#53). Found: the queue's title + host duplicate key blocks same-titled jobs at other companies on shared hosts (fixed in #54).
- 2026-11-16 — Queue rules v3 adopted with FL's OK (#54): the duplicate check compares the company's own application site (Greenhouse board, Lever board...), not the shared host; earlier batches are matched again with the current rules. Keebo, Willow, BrainStation, Alo Yoga and Carrot no longer hidden (EdgeQ was a real duplicate, not a victim). 755 tests pass. $0.
- 2026-11-16 — Second application under way: built Bison + Disney for $0.44 (11-17 batch); Bison passed (TS/SCI only on the live page). Disney's one-page trim had cut both current-role PySpark bullets; trim rule fixed with FL's OK (#55): the last work bullet for a keyword stays. Disney rebuilt from cache for $0; Sigma trims as before. 756 tests pass.
- 2026-11-16 — Trim tie rule (#56, FL's OK): fewer job keywords goes first, then no number. Disney rebuilt for $0 with the 2-billion-rows bullet kept; FL approved it. 757 tests pass.
- 2026-11-16 — Second real application: Disney Sr Data Engineer, filled in the built-in browser over 4 pages (no account; resume upload re-fills fields, so check after uploading), FL submitted, confirmation seen, marked applied.
- 2026-11-17 — Run 18 (started 20:10 after login) crashed when Docker restarted Postgres mid-run; resumed by hand from its saved steps: 818 new jobs, 135 DE, 35 briefed for $0.05. Application tracking built with FL's OK (#57): `track` and `list` commands, `mart_applications`, an Applications tab on the dashboard. 761 tests pass.
- 2026-11-17 — Daily run crash-safety with FL's OK (#58): reconnect and report from saved steps after a crash; the next run the same day resumes it; earlier days' stuck runs closed. 765 tests pass.
- 2026-11-17 — FL dropped FastAPI and the cloud move (#59): submitting needs the computer, and the daily run starts when it is on.
- 2026-11-17 — Third application: Rhythm Energy on Wellfound (first account site; FL signed up and submitted). `build --only` added (#60).
- 2026-11-22 — Runs 19 (11/20) and 20 (11/22) ok; no 11/18, 11/19 or 11/21 run (laptop off). Queue rules v4 with FL's OK (#61): never queue her current employer, read from the private profile. Employer names written into public docs on 11/16-17 removed; older commits still have them. 768 tests pass.
- 2026-11-22 — Pre-commit privacy check with FL's OK (#62): name, employers, schools and contact details read from private/ block a commit or message; whole tree scanned clean. Rewriting older history is FL's call, not done. 786 tests pass.
- 2026-11-23 — Application news recorded: Rhythm Energy rejected, Disney invited FL to an interview (a recruiter screen, FL confirmed). Public history rewritten and force-pushed with FL's OK (#63): no employer names in any commit; current files unchanged; 786 tests pass.
- 2026-12-14 — Handoff for FL's trip (#64): `AGENTS.md` for Codex (rules stay in CLAUDE.md; machine notes and working style moved in from Claude's private memory), STATUS handoff block, private/HANDOFF.md. Daily runs ok through run 37.
