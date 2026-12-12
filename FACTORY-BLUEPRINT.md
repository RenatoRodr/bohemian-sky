# Project factory — blueprint

> Shared operating rule. Changes go through a reviewed GitHub pull request. See `MEMORY-CONTRACT.md`.

This folder is the factory root. The factory is the layer above any single project: it births projects adapted to their goal, keeps one portfolio file every project reports into, and improves its own templates from recorded lessons. The per-project machinery (control files, conductor skill, dashboard) is the chassis. Its retained build package is in `conductor-build-v1/`; the active procedure is the installed `conductor` skill.

## What lives at the factory root

| File | Role | Written by |
|---|---|---|
| AGENTS.md | Persistent ChatGPT/Codex operating rules for this local project | Reviewed GitHub pull request |
| CHATGPT-SETUP.md | How to run the factory in ChatGPT desktop, Goal mode, and scheduled tasks | Reviewed GitHub pull request |
| FACTORY-BLUEPRINT.md | This document; includes the factory changelog | Reviewed GitHub pull request |
| PORTFOLIO.md | Live register: one row per project. The chief-of-staff view. | Each project's close routine (own row only); portfolio review (whole file) |
| LESSONS.md | Append-only friction log feeding factory improvements | Any project's retro routine |
| PROJECT-ARCHETYPES.md | How a project's architecture flexes with its goal | Reviewed GitHub pull request |
| PORTFOLIO-SPECIFICATION.md | Format and rules for PORTFOLIO.md | Reviewed GitHub pull request |
| MASTER-PROMPTS.md | Ready-to-copy prompts: quick task, intake, resume, delegate, review, retro, briefing | Reviewed GitHub pull request |
| SECURITY-AND-AUTHORITY.md | Autonomy levels, approval gates, secrets, and preservation rules | Reviewed GitHub pull request |
| MEMORY-CONTRACT.md | Which store is which: writers, readers, retention, authority, promotion path | Reviewed GitHub pull request |
| proposals/ | Quarantine. Proposed changes to stores the proposer may not write. Nothing here is in force. | A review pass (portfolio review, retro, audit) |

For ChatGPT local-project work, new projects live under `projects/` unless the user names another attached writable folder. Existing projects may remain elsewhere. Each project's PROJECT.md frontmatter carries the portfolio path, so a session inside any project can find its way back here. A scheduled or unattended task can work only where its sandbox has write access.

## Project maturity

Start every project at **MAKE IT WORK**. Advance only when use, stakes, or
the user's request justifies the overhead.

| Level | Approach | When |
|---|---|---|
| **MAKE IT WORK** (default) | Define outcome → build autonomously → the user tries it → iterate. Keep it useful, attractive, and simple; minimal notes and no routine proposal paperwork. | Every new project until real use shows more structure is needed. |
| **MAKE IT RELIABLE** | Add the tests, recovery, monitoring, permissions, and continuity practices this project needs. | the user starts depending on it or failures have meaningful cost. |
| **MAKE IT ROBUST** | Use formal architecture gates, threat modelling, audits, Pattern IDs, Outcome Scores, retrospectives, portfolio learning, and proposal machinery where useful. | High-stakes, valuable, shared, or externally governed systems. |

## Lifecycle of a project

1. **Define outcome.** Capture the intended result and material constraints; infer routine details.
2. **Build autonomously.** Make a usable version without asking implementation questions unless the choice materially affects functionality, cost, security, irreversible actions, or user experience.
3. **User tries it.** Show the user the result early.
4. **Iterate.** Improve it from his feedback.
5. **Harden later.** Add reliability or robust governance when maturity warrants it.

The existing intake, scaffold, resume, delegate, ingest, close, retro,
portfolio, and audit machinery remains available as optional tools. It is not
the default front door or recurring checklist at MAKE IT WORK.

## Working roles

One accountable agent is the default. A coordinator owns delivery, integration,
and any working plan; it may maintain plan details and acceptance criteria
autonomously within the user's goal and constraints. An architect may advise on
structure and risks, but architecture review is not a default gate. A builder
implements one bounded assignment and returns evidence; delegated builders do
not edit the authoritative plan or acceptance criteria. An auditor independently
checks the result against the agreed goal and evidence and cannot certify work
they implemented. Use each role only when it adds value. Keep documentation and
gates minimal and verify in proportion to risk.

## Fixed versus flexible

Four safeguards apply from day one: secrets/API keys outside the repo; writes
only in user-authorized project locations; human approval for destructive
actions, external communications, deployments, and spending; and reversible,
version-controlled changes. Detailed tracking and governance are optional
until a later maturity level calls for them.

Flexible per archetype (see PROJECT-ARCHETYPES.md): which folders exist, whether DECISIONS.md and RESOURCES.md are separate files or inline sections, plan granularity, default autonomy, default delegate mix, dashboard on or off.

At MAKE IT WORK, use only the files that help build and continue the project.
Detailed state, decision and resource records are added when continuity or a
higher maturity level needs them.

## How the factory self-corrects

Two loops, different speeds.

In-project, immediate: the conductor validates structure at resume and close, names what is broken instead of guessing, and repairs on approval. Feedback in conversation ("do it this way") lands in the project's INSTRUCTIONS.md so it sticks.

Factory-level, deliberate: LESSONS.md accumulates tagged entries (template | skill | prompt | archetype | process). During a portfolio review, when the same tag+problem appears twice or more, the chief-of-staff proposes a concrete change to the relevant factory file or the conductor skill. The human approves; the change is made once, centrally; the changelog below records it. Lessons never edit the factory automatically — a factory that rewrites itself unsupervised will drift faster than it improves.

From 2026-09-16, `MEMORY-CONTRACT.md` declares which agent may write which store, and local hook checks supplement those rules. Their coverage depends on the local installation and should not be treated as complete enforcement. A review pass that wants to change a shared operating rule prepares a GitHub pull request. After Renato merges it, Codex may refresh local runtime copies through the versioned sync procedure, preserving private additions and stopping on conflicts. The private overlay stays outside this repository.

## Where problems get logged

Two buckets, not one — introduced after a categorisation issue showed that
project-specific lessons and cross-project tool problems need different destinations.

- **Project-specific** — a finding about this project's own content, process, template,
  or prompts. Would it *not* recur in a different project using the same tools? Then
  it's project-specific. Stays inside that project: DECISIONS.md for a choice with a
  reason, LESSONS.md-via-retro or a mid-flight friction note for what cost time. This
  is unchanged from the rest of this document.
- **Generic / transversal** — a tool, connector, or platform bug that would recur in
  any project using the same tool/connector/synced folder. Test: "would this bug recur
  in a different project that used the same tool/connector/synced folder?" If yes, it
  does not belong in any single project's LESSONS.md, and it does not belong in this
  factory's LESSONS.md either — LESSONS.md is for patterns in how *this factory*
  operates (templates, the conductor skill, archetypes, prompts), not for tool bugs.
  Route it to the automation system's bug log configured by the private local
  overlay. This public pack intentionally omits the destination, monitoring-task
  names, and session metadata format. The private local overlay must supply those
  settings for generic bug routing to work. Use the configured session/project
  metadata field when filing a report.

Default behaviour for every session, scheduled or interactive: project-specific
improvements stay in the project's own files. Once the private local overlay is
configured, generic errors are logged to its configured destination for the
matching local monitoring process; until then, that routing cannot be relied on.
Don't wait for a repeated pattern before filing a generic bug; file it the same
session it's found (mirrors the mid-flight friction rule above, just routed to
the other log).

### Where each kind of finding goes

Every agent, whichever tool it runs in, files a finding in a shared store that an
existing automation or review already reads. A tool's private memory or session
history is not a store. It may help recall, but it is never the only record.

| Finding | Store | Read by |
|---|---|---|
| Generic tool, connector or platform bug | The bug log named by the private local overlay | Automation health checks and the cross-project triage |
| Factory-level pattern (template, skill, prompt, archetype, process) | `LESSONS.md` | Portfolio review and the cross-project triage |
| Project choice with a reason | The project's `control/DECISIONS.md` | That project's sessions |
| Project requirement or outcome | The project's linked requirements record | Milestone and completion review |
| Unresolved item that waits on a decision, an action or a check (an open loop) | The open-loop register named by the private local overlay | Check-ins and the cross-project triage |
| Reflection (what worked or cost time, no fix proposed yet) | The project's `control/LOG.md`; promoted to `LESSONS.md` only with the lesson evidence fields | Portfolio review |

An open loop named in a lesson or log entry also gets its own register entry, with
a link back to the source. An agent that finds no matching store registers an open
loop for the gap instead of inventing a new log. Agents record facts; promotion
into shared rules follows `MEMORY-CONTRACT.md`. This adds no schedule and no
automatic edit of shared rules.

## Auditing the factory

The portfolio review routine (MASTER-PROMPTS.md, briefing prompt) is the audit instrument: cross-project status, stalled projects, claim overlaps, and open lesson patterns, in one pass. PORTFOLIO.md rows against project frontmatter answers "is the register honest"; LESSONS.md against the changelog answers "is the factory learning".

## Factory changelog

| Date | Change | Trigger |
|---|---|---|
| 2026-12-12 | `SECURITY-AND-AUTHORITY.md`: an explicit "ok" on a confirmation card that names the event is explicit approval for that one calendar event. | Renato chose option (a) for LESSONS 2026-11-23 (Captura calendar approval) at the 2026-12-12 portfolio review. |
| 2026-12-12 | `PORTFOLIO-SPECIFICATION.md` rule 6: the Path column holds a full absolute path; the worked example no longer uses an ellipsis. | Approved section 2 of proposal 2026-10-09-pr-ready-text at the 2026-12-12 portfolio review; section 1 rejected (retired gates). |
| 2026-12-12 | Conductor skill: every acceptance check must be able to fail; an access check per route at session start, recorded in RESOURCES.md; handoff rules in the delegate routine (no manual file transport, sourced constraints, path check, delegate access test, results as files, plain language, pinned hashes). Dashboard generator stops the resource table at the next heading. | Approved at the 2026-10-09 portfolio review (two lesson patterns) and the 2026-12-12 review (LESSONS 2026-11-24). |
| 2026-11-24 | Removed the Jev shadow pilot rules: the `Bounded Jev shadow pilot authorization` section and the `Jev shadow telemetry` store row in `MEMORY-CONTRACT.md`, the Gate A pilot references in `AGENTS.md`, and the shadow-telemetry observer section in the `factory-build` skill. The standing Jev authorization is unchanged. The `Pilot threshold` hypotheses in `PROJECT-ARCHETYPES.md` are left as they are. | Renato: the shadow pilot rule is obsolete and should be removed completely. |
| 2026-11-18 | Removed call and spend limits on Jev use: no budget, ceiling or usage-based stop in the standing authorization or Gate A records; agents default to calling Jev for any bounded judgment and use it before more expensive models. No-change short circuits now apply to frontier models only. Data handling, secrets, advice-only status, mandatory reviews and the no-unbounded-retries rule are unchanged. | Renato: Jev is very cheap (about 3 cents spent in total); the priority is to maximise Jev use and lower overall model cost. |
| 2026-11-03 | Extended "Project requirements and outcome review" in `AGENTS.md` to every build: constraints and non-goals are recorded, material ambiguity is asked about rather than assumed, quick tasks hold the list in conversation, and unresolved requirements are reported before completion. Adds no authority, gate or schedule. | Renato approved proposal 2026-09-29-requirements-record-and-completion-review at the 2026-11-02 portfolio review. |
| 2026-10-29 | Declared the agent-run observability ledger as a store in `MEMORY-CONTRACT.md`: derived, rebuildable, metadata only, 90-day raw retention with owner-approved deletion, no authority. Local note, not a rule: the build skill now logs the dispatched agent's observed model via `--session-id`, superseding the earlier `--model` requirement. | An Opus audit of the read-only observability pilot recommended declaring the ledger and its retention. |
| 2026-10-28 | Added "Where each kind of finding goes": one routing table for bugs, lessons, decisions, requirements, open loops and reflections, and a rule that findings go to shared stores rather than tool-private memory. No schedule or authority added. | Renato asked that everything an agent logs be picked up by the weekly and daily automations, whichever tool wrote it. |
| 2026-10-23 | Replaced repeated Jev project-use approval with standing authorization for bounded advisory use in new projects and tasks. First uses supply evidence for improving questions and considering existing routes and harder decisions; data and action boundaries remain. | Renato clarified that he wants Jev used across new work without repeated approval or a training phase. |
| 2026-10-23 | Set the Factory rules refresh design: bounded automatic prefetch outside SessionStart, protected atomic local publication, descriptor-based local consumption, and a 72-hour maximum result age. This is a design rule; it does not install or enable hooks or alter native security controls. | Renato selected the automatic prefetch and local SessionStart consumer design and chose a 72-hour freshness limit. |
| 2026-10-24 | Allow the SessionStart hook to start the bounded prefetch as a detached process when the verified bundle is older than a refresh threshold. The hook never waits for, reads or retries it, and still does no network access, fetching or composition itself. macOS blocks background launchd jobs from reading the Drive-hosted Factory, so a session-started prefetch replaces the scheduled one. | Renato chose the SessionStart trigger after the S37 attempt-4 LaunchAgent failed on macOS Drive access. |
| 2026-10-12 | Added a `MEMORY-CONTRACT.md` section letting a project built with the recurring-AI architecture use Jev under a per-project approval record (data, spend, calls, expiry, kill switch, fallback, rollback). No shadow period required; no action authority added. | Renato asked that new projects be built Jev-inclusive, not shadow-only. |
| 2026-10-12 | Added the recurring-AI architecture to `PROJECT-ARCHETYPES.md` and a pointer in `AGENTS.md`: projects with recurring model calls are built local-code-first, with Jev for bounded judgments, frontier models only when required, and humans for authority. Adds no approval or authority. | Renato asked that new projects be built Jev-inclusive wherever applicable. |
| 2026-10-15 | Clarified the one-agent default and coordinator, architect, builder, and auditor responsibilities. Plans and acceptance remain coordinator-owned; delegated builders cannot edit them, and auditors cannot certify their own implementation. | Factory Simplification and Security v3 proposal. |
| 2026-10-11 | Shortened the Jev shadow telemetry retention proposal from 90 to 30 days after the pilot ends. The rule still requires human-reviewed disposition. | Renato judged 90 days too long. |
| 2026-10-10 | Added an experimental Jev shadow telemetry store contract with explicit writer, reader, retention, and non-authority boundaries. This does not itself authorize a live API call or task-data disclosure. | Renato approved a bounded observational pilot; each external call remains separately gated. |
| 2026-09-29 | Introduced Fast-Start Factory v2: MAKE IT WORK is default; MAKE IT RELIABLE and MAKE IT ROBUST retain advanced governance as optional stages. | Recurring feedback identified excess routine decisions and paperwork; advanced controls remain available. |
| 2026-09-28 | Added a quick-task lane for single-session work with no delegate or ongoing tracking; defined promotion to Light when continuity is needed. | Recurring setup overhead and service-use cost motivated a lightweight single-session lane. |
| 2026-09-17 | Activated the factory hook integration through the platform's native trust interface; its status was verified at the time. | The user explicitly requested the activation step. |
| 2026-09-17 | Added the factory-local Codex build crew, invocation skill, tested hook guardrails, plan validation and attempt evidence. Source and design changes: build-agents-v1/codex/README.md. Hook trust remains a user activation step. | A request for a native build workflow led to documented agent roles, guardrails, and validation steps. |
| 2026-09-16 | Memory contract added: MEMORY-CONTRACT.md declares each store's writers, readers, retention, authority and promotion path; `proposals/` added as a quarantine store; LESSONS.md entries gained Evidence / Scope / Review by; local hook checks were added to supplement the writer column. a related project-frontmatter issue was resolved in the same pass. | Review of external memory-design ideas identified a need to declare stores, add quarantine, and document write boundaries |
| 2026-08-10 | Added ChatGPT/Codex local-project instructions, Goal mode setup, scheduled-task guidance, and the missing security/authority source | A setup review identified a need for local-project and background-execution guidance |
| 2026-07-19 | Factory created: blueprint, portfolio, archetypes, master prompts, lessons | Initial design |
| 2026-08-06 | Added "Where problems get logged": generic/transversal tool bugs route to the automation system's BUG_LOG.md, not LESSONS.md; project-specific stays in the project | A categorisation review showed that a cross-project file-access failure had been recorded as a project-specific lesson |
