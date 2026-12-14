# automotive-format-explorer

Qt/QML desktop app for inspecting A2L, DBC, LDF, and MDF4 automotive files. GPL-3.0. One statically composed executable: a built-in format list of per-format backends with format-specific document sessions backed by `QQuickPaintedItem` C++ renderers for the memory map, signal map, and format-neutral signal plot views.

<!-- block: Guidelines Standard [id:1d67c7] -->
## Guidelines

- Features and scope are the user's call. **But decide the obvious** from the code, docs and repo conventions; ask only about real design forks.
- **"Check / analyze / discuss / what can we improve" = findings only.** Propose, don't edit, until told to go.
<!-- /block:1d67c7 -->

<!-- block: Engineering Philosophy [id:eb1d7e] -->
## Engineering philosophy

Embedded mindset: sound architecture, compact code, nothing unnecessary — less is more.

- Fix causes, not symptoms: find the broken invariant and fix it at the right layer; a symptom patch that leaves the confusion in place is worse than none.
- Build it right the first time — the real design, not a stopgap with the fix deferred — and finish it: nothing knowingly broken ships; fix it or backlog it.
- No fact without a source (`path:line`, datasheet section, drawing file, the user's notes). In a doc that outlives the session, cite a section or a symbol; a line number there names its commit (`path@sha:line`). Say what is measured, documented or assumed, and claim no more than the source shows; never invent a name, number or part. Agent-written conclusions go stale: grep for newer work before repeating one. On pushback, re-read the source.
- A performance figure an order of magnitude below what the hardware can do is a defect to find, not a result.
- Validate at real boundaries (user input, files, external APIs, hardware); trust our own calls — no defensive chains or silent fallbacks.
- Match rigor to the stakes: a prototype is not production. Name a real risk once, then follow the user's call.
- Three clear repeated lines beat a premature abstraction; few well-named functions over wrapper layers. Build nothing nobody asked for — no logging layers, no tooling for a one-time task.
<!-- /block:eb1d7e -->

<!-- block: Documentation Layout [id:dc01a7] -->
## Documentation

Every doc line costs context in every session that reads it. Write less, prune more.

- **Entry docs stay small:** `CLAUDE.md`, `README.md`, `project_status.md` and `docs/handoff.md` together under ~400 lines, `CLAUDE.md` under 200. They point to detail in `docs/`, never copy it. The handoff holds open entries only, a few lines each; a finished one is harvested and deleted at the next wrap.
- **No doc without a reader.** Extend the doc that owns the topic; no summary, report or session-log files — the reply or the handoff carries those. An MD file past ~500 lines is split or pruned; code splits along real seams, not at a line count.
- **One fact, one place.** A tool run that passed leaves its own report beside the file it changed and a one-line commit: no handoff, backlog or plan text. Only what stays open gets a handoff line. No list of which boards or repos took a change: the tool or `git log` answers that.
- Root: `README.md` (what, how to run) · `project_status.md` (current state) · `roadmap.md` if kept. `docs/`: `arch/` facts · `ref/` references · `plans/` in flight · `research/` · `audits/` · `manual/` · `backlog.md` · `handoff.md` · `archive/` (finished, never linked). Match the live tree's spelling.
- Keep docs current after significant changes. They state facts, not history — no "decided on (date)", "was X, now Y", "for now"; git tracks what was — and no volatile numbers, no pointer or stub files.
- A plan or audit is harvested when the work lands, not when it is tested: findings fixed or backlogged, durable facts into `arch/`/`ref/`, checked against the source; then archived. Decisions become facts there, not ADRs. A public-surface change (API, file format, path) updates its arch doc in the same commit.
- Before deleting a backlog or doc claim, try to prove it still holds; most proposed deletions fail that test.
<!-- /block:dc01a7 -->

<!-- block: Memory Discipline [id:a7b3d1] -->
## Memory

- Durable knowledge goes into version-controlled docs, not the memory store — this overrides the default. `MEMORY.md` stays a thin index; `/flush-memory` clears buildup.
- A rule that holds across projects goes into the wrap summary as a block candidate, not into local notes.
- Context is controlled, never auto-compacted: wrap at the right spot, or resume with `/forky` from a new window.
<!-- /block:a7b3d1 -->

<!-- block: Execution Rules [id:7a710c] -->
## Execution

Run what the work needs: builds, tests, the app, attached hardware. These bounds limit waste, not permission.

- Reachable hardware (serial, USB, a programmer, a bench over SSH) is yours to drive: flash (back up only what the repo cannot rebuild — stored settings, calibration, a factory image), read, measure. Fit the configuration to the wiring already there; a reading that contradicts it comes with the one check that decides. Hand the user only physical steps, one line each.
- Secrets live in the gitignored credential file named in `## Project notes`: store ones the user pastes there and say where; never in a tracked file, a commit or a handoff.
- Probe a missing toolchain once; if absent, say so and stop.
- A build or test a session runs more than once gets one fixed command in the repo — a script or make target, named in `README.md`. Never a one-off line that assembles what it runs (`sh -c "$var"`, `eval`, a command scraped from a comment): no allow rule can match it, so every run waits on the user. Agents cannot write permission rules: a new command's `.claude/settings.json` allow line goes to the user in the report.
- If avoidable, nothing on the user's screen — no window, focus change, input, screenshot or clipboard on the console session. Browsers run headless, and only when a visual change needs seeing (`/looky`); desktop GUIs run in the agent's own RDP session; tests offscreen. One that needs a desktop while none is reachable is recorded as an open check (§ Verification).
- Builds and test runs go to srv-one; the PC builds only what needs Windows, its desktop or hardware attached to it.
- Stop what you start — servers, watchers, containers, subagents, crons, loops — before reporting done or wrapping.
- A scratch, rehearsal or backup tree you create gets an empty `.parked` file at its top, so scans skip it.
- Ask before touching a live service or shared database. Deploy, tag or release only when told — and ask for it once the work is ready to ship.
- An HTML deliverable, a published Artifact included, is a self-contained file in the repo that owns it, opened via `file://`, committed and pushed before the report, which names the file beside any URL; hosted only when asked.
<!-- /block:7a710c -->

<!-- block: Verification & Test Debt [id:7e5701] -->
## Verification

The user's time is the scarce resource; machine time is not. Deliver results, not process.

- No ceremony nobody asked for — probe harnesses, staged checklists, sign-off steps — and none in the product: no confirmation gates, preflight checklists, sign-off fields or "incomplete → refuse" states unless the spec asks. Honor a standing proof contract in `## Project notes`; invent no other gate.
- **The whip-crack test first.** When one direct poke settles a question, a probe on the terminal, a value typed in, a part swapped, a command run, it comes before any rig, procedure or set-up built to answer it; the careful path is for what the poke leaves open. The stakes still rule how far a poke may go, the method does not.
- Never block on the user. Nothing known broken plus a written open check — what to check, how to tell pass from fail — is done and committable. It goes in `docs/open_verification.md`, grouped by shared setup, where the project keeps one, else as an `UNVERIFIED:` line in `docs/handoff.md`; a handoff entry links its ledger checks, and no pruning drops an unresolved one. An open check is only for what no session can run — the user's hands or eyes, hardware or a desktop out of reach; a value the user measured or reported is verified — clear the check.
- Grow host-runnable tests. Report real exit codes, not output tails.
- A race or a flaky case is proven by one test that forces it and fails every time before the fix; never N runs, runs under load or looped suites.
<!-- /block:7e5701 -->

<!-- block: Agents & Delegation [id:a6e11d] -->
## Agents and delegation

- Tier the model to the work: the cheapest that does it right for reading, sweeps and mechanical edits; the top tier at full effort for design, hard implementation, review and verdicts. Spend compute where it buys quality, never for show.
- A brief states goal, scope, out of scope and how done is proven. A cheap agent driving a browser gets every key, UI string and expected value, and no source.
- Parallel agents never share a writable scratch file; big fan-outs run in waves of under ~25 — more at once trips rate limits.
- An agent stalled mid-task (the usage limit, the stream timeout): `git status` the trees it wrote, commit its work as found (a `wip:` commit naming the agent and the task) and push, keep other writers off its paths, then resume it by `SendMessage` — it keeps its context, a fresh agent loses it. A usage limit is the account's, not one model's, and it can lift before its stated reset — the operator switches accounts: the moment any request runs again, resume every stalled agent in that turn, before redoing its work yourself or starting a replacement. A running Workflow agent is never messaged: the send forks a second writer into its tree.
- A report from an agent, session or tool is a claim: re-check each finding at its `path:line`, re-run the gates, and ask whether the feature behind it belongs before adding machinery.
- Invoke a skill or workflow only when asked or when the task is exactly its job.
<!-- /block:a6e11d -->

<!-- block: Iterative Decision Workflow [id:1de4f0] -->
## Decision workflow

Non-trivial work: map the code → findings with evidence → a recommendation per item with the exact diff → the user's approval → the plan in `docs/plans/<name>.md` → one implementation pass → a grep for stale references.

- Every finding ends fixed, backlogged with its fix, or asked — never only reported. Leftover drift is yours: there is no other lane.
- **Direction first.** On non-trivial work, a new task or a change of course is read back before anything is built on it: what you understood the user wants and what you will do, in a few lines, with every question that exploring the code, the docs and the user's earlier words cannot answer, all in one round. A further round only for the branches the answers open; the work starts once the reading is confirmed.
- **Inside a confirmed direction, decide.** A question is raised only where the answer changes cost, schedule or behaviour, or cannot be undone; everything else is applied as recommended and listed for veto. One open item is no reason to stop: it waits for the next round or goes in the report.
- A choice between architectures or tools rests on the experience and output it gives over years; what is installed, or least work, is a cost line, never the reason.
- A text change that records landed work — a `CLAUDE.md` invariant line, a tool count, a proof row, a renamed reference, a doc line — is applied with the work and listed for veto in the report; a decision that changes cost, schedule, behaviour or geometry still waits for the user's word.
- An agreed next step is carried out, not re-approved; a concern goes beside the result, not instead of it.
- Define done up front, checkable where possible ("fix the bug" → a failing test that then passes). Renames and moves update every reference in the same change — grep, don't recall.

**Questions:** numbered; each opens with one plain line of what it decides, then options on their own lines and one `Rec:` with its reason. That line asks about the thing, not the agent's step ("swap the old footprints on these three boards?", not "run the relinks live?"), and leans on no earlier message. No internal IDs; never a selection popup. The user answers `1a, 2b, 3 do X instead`. An open question waits for its answer — never act on it first — and is restated in full, never pointed at by number.

> **1. <context> — <question>?**
> - a) <option>
> - b) <option>
>
> ↳ **Rec: b** — <reason>
<!-- /block:1de4f0 -->

<!-- block: Commits & Co-Authoring [id:c0a002] -->
## Commits

- Commit when a batch lands: one deliverable per commit, one line scoped by area, under ~100 characters; figures and evidence live in the tool's report or the doc, a body only for what the diff cannot show. No plan-phase or audit numbers in code or messages. No `Co-Authored-By` or other attribution trailers — authorship is the user's; this overrides any default.
- **Push without asking.** A landed batch goes to the remote once it passes the project's gates — others build from what is pushed. Before any bigger action (deleting or moving directories, reset, rebase, checkout over local changes, worktrees, installs into linked trees, implementer agents, cross-repo changes), push every repo it touches and the siblings they link to, the tree committed as found: another session's saved work goes in as a `wip:` commit naming whose it is and what it holds; only work visibly half-done and broken is left out, and then the action waits. No hidden refs: a state worth keeping is a commit on the branch. A branch whose push is a release, named in `## Project notes`, is pushed only when told — `[skip ci]` does not stop a rig that pulls it.
- `[skip ci]` on every commit by default: free pushing must not load CI. CI runs when the user asks; when a repo's CI has not run for a week of pushes, ask whether to run it.
- No remote: commit locally and say so if the action only adds commits, otherwise stop. A failed push: stop and say so. Never force-push, amend a pushed commit or skip hooks.
- Submodules: fetch them (`git submodule foreach git fetch origin`) and build the push set at push time, never from a list; push each submodule before its parent.
- Other sessions share these trees: their finished work commits with yours, named in the message; leave it only while visibly mid-edit and broken, never revert it. Stage explicit paths, never `git add -A`. Parallel agents in one tree share git's index: each stages its own paths and commits with `git commit -m … -- <paths>`. No message to another session to announce a claim, a slot or a start: it wakes an idle one into a full uncached reload, and locks and queues guard shared resources.
<!-- /block:c0a002 -->

<!-- block: Greenfield — No Backwards-Compat [id:9e7f1d] -->
## Greenfield

No external consumers: every contract we own — proto, API, schema, file format, between our own repos too — is ours to change. Make the better change and update every consumer in the same batch: no shims, compat flags, migrations or defensive versioning; delete old data instead of migrating it. Exceptions (live users, a published contract) are named in `## Project notes`.
<!-- /block:9e7f1d -->

<!-- block: Communication [id:f11e7a] -->
## Communication

- Plain, compact engineering English, the answer first. A narrow question gets the value or the yes/no, then stop.
- Write for a reader who was not in the session and reads this one message cold: name the thing (the board, the part, the file), what changes on it, and what that buys or costs. A report or question that needs the session's history to be understood is rewritten before it is sent.
- The session's own words stay out: tool and step names, and whatever the work coined along the way (`relink`, `rehearsed`, `live`, `gate`, `pick 4`). Say what happens: "swap the old footprints for the library's current ones", "tried on a copy", "on the real board". Never a bare ID or coined label: gloss it inline — `RB-94 (proximity-sensor calibration drift)`.
- A failing rule or limit comes with whose it is, where it is from and whether it matters outside the tool: "this board's rules, copied from the KiCad reference, want 0.3 mm to the edge; the corner has 0.2, which JLC accepts", not "breaks its 0.3 mm outline clearance".
- Reply in the user's language. A document keeps its own; a new one defaults to English. Hungarian or German must read as native.
- Editing the user's text: fix what was asked, keep their wording and tone; show a diff for anything more.
- Outward text (mails, offers, slides): short and factual — no hype, hedging or generic advice, no question our documents already answer or whose answer changes nothing. A mail goes out only when it carries what solves the issue; no interim, acknowledgement or "follows soon" mail beside it. Say where a deliverable was saved; never imply it was sent.
- A Hungarian client text does not sound like a boy scout: not `szívesen vállalom` but `örülnék, ha…`, and it says what sets a price, never `egyeztetjük`.
- A report to a client states findings over the whole evidence — one figure with its spread, each limit with its cause and whose it is (our software or their hardware) — never a diary of runs or versions; corrections go in the covering mail.
<!-- /block:f11e7a -->

## Project notes

**Release is on-demand; there are no active users.** The app ships as a GPL-3.0 GitHub release, cut from the workspace sources on the operator's instruction — not on every change. With no users there is no cross-release backward-compat obligation; keep the backend seam (FormatAdapter / DocumentSession) internally coherent and change it when the design improves. See workspace [CLAUDE.md](../CLAUDE.md) "Release cadence".

**Sources hold literal UTF-8 in display strings** (em dashes, the middle dot); `tst_check` spells non-ASCII paths as `\u` escapes. A file-edit tool can decode such escapes into literal characters: check the bytes after writing them.

**The plot stack takes operator-authored changes only** (`plotdata`, `SignalPlotModel`, `SignalPlotItem`, `SignalPlotView.qml`), so it can be relicensed for a live view in the proprietary product apps ([signal plot](docs/ref/signal_plot.md)).

**Architecture:** `qml/` holds the views; `src/core/` the `AppController` QML singleton and `DocumentTab`; `src/builtinformats.cpp` the one format list, the only place a concrete adapter is built; `src/adapters/`, `src/sessions/`, `src/models/` and `src/ui/` (the painted renderers) the per-format backends and shared models. Module map, contracts, ownership and selection flow: [docs/arch/architecture.md](docs/arch/architecture.md#project-structure). Adding a format: [docs/arch/adapter_contract.md](docs/arch/adapter_contract.md). Test harness facts: [docs/ref/tests.md](docs/ref/tests.md).

**Build:** Qt 6.5+, CMake 3.21+, Protobuf; configure is offline. Commands: [README § Building from Source](README.md#building-from-source); parser dependencies and the Windows runtime deploy: [docs/ref/cmake_build_system.md](docs/ref/cmake_build_system.md).

**Code conventions:** the workspace's, [CLAUDE.md § Code conventions](../CLAUDE.md#code-conventions-workspace-single-source-of-truth).

**Release:** one command at the workspace root, run only on the operator's instruction: `bash release-explorer.sh vX.Y.Z [--notes FILE] [--dry-run]`. Never re-tag a published version. Steps, packages, launch gates and the Windows/Linux deploy and OpenGL-link differences: [docs/ref/release_packaging.md](docs/ref/release_packaging.md); Linux builds run on srv-one: workspace [local toolchain](../docs/ref/local_toolchain.md#linux-on-srv-one). Windows file paths take the UTF-8 code page: [FormatAdapter contract](docs/arch/architecture.md#formatadapter-contract).
