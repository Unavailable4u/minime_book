# Upgrade Backlog: Features To Build Later (an incremental register)

**Written:** 2026-11-24. **Appendix C** of the book. **Repos:** `minime_book` (this file lives in `data/docs/upgrade_backlog.md`); `MiniMe` read at commit `cd0bc23` (2026-11-24, after the whole fix series `SX-01` to `SX-29`).

This file is the one place where every feature you might build later is written down: **what** it is, **where it came from** (a repo, a plan section, or "my idea"), **why**, **where in the code** it would go, **how** it would be added, and **when it counts as done**. It grows by small patches. Nothing in it has been built; an entry is a decision aid and a work order, not a promise.

**How to read it.** Section 1 is the short table you scan. Each row has an entry with the same ID in the *Batch* sections at the end of the file. A feature moves through the statuses in section 4: it starts as `candidate`; you decide `accepted`, `parked` or `dropped`; it later becomes `building` and `done`.

**What is not here.** The MiniMe fix series (`SX-01` to `SX-29`, all applied) is finished and is not repeated. Section 5 shows where each part of the original upgrade plan went, so you can see that nothing was lost. Section 6 lists what was considered and deliberately not made into a feature, with the reason.

**Sections 0, 1 and 2 are generated** from the entries by `python scripts/check_backlog.py --write`. Never edit them by hand; edit an entry and run the script.

## 0. At a glance

*Generated from the entries by `python scripts/check_backlog.py --write`. Do not edit by hand.*

**170 features** in 21 batches: 161 candidate · 0 accepted · 0 building · 1 done · 5 parked · 3 dropped.

| Product | candidate | accepted | building | done | parked | dropped | Total |
|---|---|---|---|---|---|---|---|
| MiniMe | 69 | 0 | 0 | 1 | 2 | 1 | 73 |
| M2C | 44 | 0 | 0 | 0 | 2 | 0 | 46 |
| Menux | 21 | 0 | 0 | 0 | 1 | 2 | 24 |
| Shared | 23 | 0 | 0 | 0 | 0 | 0 | 23 |
| Book | 4 | 0 | 0 | 0 | 0 | 0 | 4 |
| **All** | **161** | **0** | **0** | **1** | **5** | **3** | **170** |

## 1. Register

*Generated from the entries by `python scripts/check_backlog.py --write`. Do not edit by hand.*

| ID | Feature | In short | Product | Source | Size | Status | Batch |
|---|---|---|---|---|---|---|---|
| UB-001 | Move the web app from Next.js 14 to a supported line | Next 14.2.35 gets no more fixes; move to 16.x with React 19, new Sentry and Mermaid, before the accepted-risk lines expire. | MiniMe | Plan S2, Spec U3, fix guide section 7 | L | candidate | B01 |
| UB-002 | Decide Pillow against moviepy, then act | 59 Pillow findings are accepted only because moviepy needs Pillow below 12; pick keep, test Pillow 13, or drop moviepy. | MiniMe | Fix guide D-1, Spec 2.1 | M | candidate | B01 |
| UB-003 | Move e2b, bracex and wcmatch together | The wcmatch fix needs e2b 2.64 and bracex 3.2; three pins must move as one. | MiniMe | Fix guide D-2 | M | candidate | B01 |
| UB-004 | Put the Caddy config in the repo and set the edge limits | The proxy config is not in either repo; commit it, then add a body-size limit, HSTS and edge rate limits. | MiniMe | Spec U4 and U5.4, Plan S3 and S5 | M | candidate | B01 |
| UB-005 | Block cloud-metadata and link-local addresses at the host firewall | Defence in depth for the SSRF fix: the backend container cannot reach 169.254.169.254 even if a check has a bug. | MiniMe | Spec U1.7, Plan S1, fix guide section 6 | S | candidate | B01 |
| UB-006 | Run URL fetches behind an egress proxy or in the sandbox | Optional extra layer: do the risky fetching in the E2B sandbox or behind a proxy that enforces the same rules. | MiniMe | Plan S1 (defence in depth), sandbox-runtime `docs/srt-proxy.md` (Apache-2.0, read at `0bbebed0`) [R] | M | candidate | B01 |
| UB-007 | Audit every other server-side fetch of a user-influenced URL | Find any remaining fetch whose URL comes from a user, a search result or a server reply, and route it through url_guard. | MiniMe | Plan S1 ("other fetchers"), MCP spec guidance [W], crawl4ai `SECURITY.md` advisories (Apache-2.0 plus an attribution clause, read at `4e4bab5d`) [R] | M | candidate | B01 |
| UB-008 | Per-user ingest quotas | One user cannot run unlimited clips, videos, imports, PDFs and voice notes: a quota that answers 429 with Retry-After. | MiniMe | Spec U5.5, Plan S5 | M | candidate | B01 |
| UB-009 | Daily ingest cost cap tied to the usage ledger | Refuse an ingest when the user's pool or day budget is spent, so ingestion cannot push COGS past the 45% target. | MiniMe | Spec U5.6; Cognee `modules/improve/admission.py` (Apache-2.0, read at `1961133`) [R] | M | candidate | B01 |
| UB-010 | Cap voice length before transcribing | Only file size is capped on voice notes; refuse long recordings before faster-whisper starts. | MiniMe | Spec U5.3, fix guide (patch 23 left unused) | S | candidate | B01 |
| UB-011 | Re-set the size caps with a cost model | The caps from the fix series are placeholders; set them from measured cost. | MiniMe | Fix guide D-3 | S | candidate | B01 |
| UB-012 | Turn the report-only CSP into an enforced one | Collect violation reports for a week, fix them, then enforce the policy from SX-29. | MiniMe | SX-29 follow-up, Plan S3, Spec U4.4, Django `django/middleware/csp.py` and `django/views/decorators/csp.py` (BSD-3-Clause, read at `baa7a809`) [R] | M | candidate | B01 |
| UB-013 | A small blocking promptfoo gate | 10 to 20 deterministic must-pass cases that fail CI, while the broad LLM suite stays advisory. | MiniMe | Plan S7.4, Spec U2.4 | M | candidate | B01 |
| UB-014 | Run the promptfoo red-team with a two-tenant provider | Probe prompt injection, cross-tenant leaks and memory poisoning against staging with synthetic data only. | MiniMe | promptfoo red-team docs [W], promptfoo (MIT, read at `4a30804`) [R], Plan 3.2, Spec T5 | M | candidate | B01 |
| UB-015 | First Strix run on staging | An AI pentest agent tries to read tenant A's data from tenant B through every route and tool. | MiniMe | Strix (Apache-2.0, read at `9ed84f9`) [R], Plan 3.3, Spec T6 | M | candidate | B01 |
| UB-016 | Property tests with Hypothesis | Random-input tests for the pure engines: manufacturability checks, the URL guard and the shell parser. | Shared | Plan 3.4, Spec T3, Hypothesis (MPL-2.0, read at `b9d568c`) [R], exporter writers (B19) | M | candidate | B01 |
| UB-017 | Nightly API fuzzing with Schemathesis | Fuzz every FastAPI route, with and without auth, and fail on any 5xx or schema violation. | MiniMe | Plan 3.1 and 3.4, Spec T4, Schemathesis (MIT, read at `15b71f5`) [R] | M | candidate | B01 |
| UB-018 | Add cost-per-task and web-product scenarios to the load harness | Extend the device load harness planned in MG-B00 with notebook, PDF and runaway-loop scenarios, measured as cost per task. | Shared | Plan 3.5, Spec T7, Appendix A `MG-B00`, Locust (MIT, read at `5084aa1`) [R] | M | candidate | B01 |
| UB-019 | A practice lab on your own machine: a small FastAPI app behind Caddy | Learn the fuzz, load and pentest tools on throwaway targets before pointing them at staging. | Shared | Spec T8, Django (BSD-3-Clause, read at `baa7a809`) [R] | S | candidate | B01 |
| UB-020 | Pre-audit package for the daemon | Hand the auditor the hostile-URL table, the red-team corpus, Strix reports, daemon tests and a one-page threat model. | MiniMe | Plan S8, Spec U8 | M | candidate | B01 |
| UB-021 | SBOM on release, and a licence allow-list gate | Produce an SBOM when you cut a release, and fail CI when a dependency's licence is not on a written list. | MiniMe | Plan S7.5, codebase-memory-mcp `scripts/license-policy.json` (MIT, read at `9a4da7a3`) [R] | M | candidate | B01 |
| UB-022 | Pin scanner binaries and images by digest | Tighten the supply chain further: pin every downloaded tool and Docker image by digest or hash. | MiniMe | Plan S7.3 | S | candidate | B01 |
| UB-023 | Lurkr as an advisory CI step | A static, offline scanner for risky agent capabilities in workflows and tool code, run as review items only. | MiniMe | Lurkr [W] | S | candidate | B01 |
| UB-024 | Dependabot for the Docker images | Add a docker entry to Dependabot, but only if GitHub finds the non-standard Dockerfile names. | MiniMe | Fix guide D-4 | XS | candidate | B01 |
| UB-025 | Security headers for the book site | Add nosniff, Referrer-Policy and a frame rule to the book's vercel.json. | Book | Spec U4.5 | XS | candidate | B01 |
| UB-026 | Record the fix patch guide in the book | Keep the SX series guide as a book appendix so the history of what was fixed is not lost. | Book | the MiniMe fix patch guide | S | candidate | B01 |
| UB-027 | Refresh the book after the fixes and upgrades | The book's census and graph describe commit 3727ae3; refresh them after the fix series and again after bigger upgrades. | Book | Fix guide section 7, `UPDATING.md` | M | candidate | B01 |
| UB-028 | Verify-on-stop in the agent loop | If the model edits files and then stops without running a test or build, ask it once or twice to verify first. | M2C | Spec M1, Plan 4.2, Hermes `agent/verification_stop.py` and `agent/turn_stop_gates.py` (MIT, read at `c84e8d7f`) [R], Preloop `backend/preloop/agents/verification.py` and `agents/completion_nudge.py` (Apache-2.0, read at `8c17f51c`) [R], Mixdog `src/rules/shared/60-verification.md` (Apache-2.0, read at `8382c929`) [R], Ouroboros `ouroboros/tools/verify.py` (MIT, read at `7c8fc5c`) [R], zeroshot (MIT, `614a636`) [R] [README], OpenHands `AGENTS.md` (MIT, `6deb332`) [R] | M | candidate | B01 |
| UB-029 | Skills loader for M2C | Load SKILL.md folders (name and description only at start), enforcing allowed-tools as a ceiling. | M2C | Spec M2, Agent Skills standard [W], M2C plan item C14, SkillsBench `.github/scripts/lint_skill_frontmatter.py` and `docs/harnesses/skill-invocation-surfaces.md` (Apache-2.0, read at `2adce5a`) [R] | M | candidate | B01 |
| UB-030 | Add promptfoo's coding-agent risk categories to the Q07 corpus and list the gaps | Q07 is already planned; take promptfoo's coding-agent risk categories and write rows only for what the current tests miss. | M2C | Spec M3, Plan 4.5, M2C build plan Q07, Appendix A `MG-Z03`, promptfoo (MIT, read at `4a30804`) [R], Orca AI Incident Archive `dist/incidents.json` (CC BY 4.0, read at `a0d118c`) [R] | S | candidate | B01 |
| UB-031 | Golden tasks for the coding agent | Ten past bug-fix commits turned into tasks with a failing test, run with a fixed budget, to get your own pass rate and cost. | M2C | Spec M4, promptfoo (MIT, read at `4a30804`) [R], ponytail `benchmarks/agentic/` (MIT, read at `ebd8654c`) [R], SkillsBench `CONTRIBUTING.md` and `docs/unit-test-guidelines.md` (Apache-2.0, read at `2adce5a`) [R] | M | candidate | B01 |
| UB-032 | Local MCP client for M2C | Run MCP servers under M2C's sandbox and network policy, with approval-time hashing of each tool definition. | M2C | Spec M5, Plan S6 and 4.3 and 4.4, M2C plan item C23, sandbox-runtime (Apache-2.0, read at `0bbebed0`) [R], codebase-memory-mcp `src/mcp/mcp.c` (MIT, read at `9a4da7a3`) [R] | L | candidate | B01 |
| UB-033 | Deferred tool loading with search over tool specs | When an MCP server exposes many tools, keep their descriptions out of the prompt and find them on demand. | M2C | Codex and Hermes (Plan 4.2), Hermes `tools/tool_search.py` (MIT, read at `c84e8d7f`) [R] | M | candidate | B01 |
| UB-034 | Offer codebase-memory-mcp as an optional local server | A code knowledge-graph MCP server the user can install themselves, running device-local under the sandbox with a narrow tool list. | M2C | codebase-memory-mcp (MIT, read at `9a4da7a3`) [R], M2C build plan item `L08` | S | candidate | B01 |
| UB-035 | Rehearse MCP attacks against M2C with a red-team tool you still have to name | Use a red-team tool with a built-in vulnerable demo agent to rehearse tool-poisoning and rug-pull attacks. | M2C | "Argus" (README level); the repo read in B06, `divinelabio/argus` (MIT, read at `f51c0442`), is a different tool [R] | S | parked | B01 |
| UB-036 | Stuck detection beyond identical failures | Warn when the same call repeats even if it succeeds, then ask a model to self-check after many turns; let the user decide. | M2C | Gemini CLI and OpenCode (Plan 4.2), Gemini CLI `packages/core/src/services/loopDetectionService.ts` (Apache-2.0, read at `60f8082`) [R] | M | candidate | B01 |
| UB-037 | Mid-turn user steering | Let the user add a message while the agent works, inserted behind an anti-injection marker. | M2C | Hermes (Plan 4.2), Hermes `agent/prompt_builder.py` (MIT, read at `c84e8d7f`) [R], Preloop `backend/preloop/services/operator_notes.py` (Apache-2.0, read at `8c17f51c`) [R] | M | candidate | B01 |
| UB-038 | An instruction-hierarchy contract in the system prompt | One ranked list of instruction sources (user, repo, skills, MCP, external data last) instead of scattered prohibitions. | M2C | Mistral Vibe (Plan 4.2), Vibe `vibe/core/prompts/cli_ml4_2026-10_v2.md` (Apache-2.0, read at `fb7511a`) [R] | S | candidate | B01 |
| UB-039 | Observe mode before enforce mode for new policy rules | Ship each new rule in a log-only mode first, record what it would have blocked, then enforce. | M2C | Prismor (Plan 4.2), Cordum `core/policyshadow/types.go` (BUSL-1.1: ideas only) [R] | M | candidate | B01 |
| UB-040 | Store sandbox denials and explain them to the model | Tie each network denial to its command, store file denials, and tell the model what to do instead of a bare refusal. | M2C | Spec M6, sandbox-runtime `src/sandbox/sandbox-manager.ts` and `request-filter.ts` (Apache-2.0, read at `0bbebed0`) [R] | M | candidate | B01 |
| UB-041 | Signed, narrowing grants for subagents | Each handoff to a subagent can only narrow what it may do: tools, argument limits, expiry. | M2C | Tenuo [R] | L | candidate | B01 |
| UB-042 | Compaction that re-injects the task goal, with a lossless log | When the context is compacted, put the original goals back in; keep the full transcript so only the model's view shrinks. | M2C | Mistral Vibe, Gemini CLI, UNCUT, OpenHands (Plan 4.2), Gemini CLI `prompts/snippets.ts` and `context/chatCompressionService.ts` (Apache-2.0, read at `60f8082`) [R], Hermes `agent/context_compressor.py` and `context_compressor_prompt_rules.py` (MIT, read at `c84e8d7f`) [R], open-code-review `internal/config/template/prompts/memory_compression_task_system.md` (Apache-2.0, read at `d4f568f7`) [R]; Letta `services/summarizer/` (Apache-2.0, `archive` branch, read at `56ba9c2`), Mem0 `configs/prompts.py` (Apache-2.0, read at `a330119`), OpenViking `session/` (AGPL-3.0, idea only, read at `fa93533`) [R] | M | candidate | B01 |
| UB-043 | An independent verifier context and step-graph validation | A second, separate model context checks the result; a multi-step plan is validated before any step starts. | M2C | zeroshot (MIT, read at `614a636`) [R], open-code-review `internal/behaviortask/README.md` (Apache-2.0, read at `d4f568f7`) [R], Ouroboros `ouroboros/tools/plan_review.py` (MIT, `7c8fc5c`, docstring) [R], BMAD-METHOD `skills/method/bmad-build/review-prompts/verification-gap.md` and `references/claims-check.md` (MIT, read at `e435a225`) [R] | L | candidate | B01 |
| UB-044 | Plan mode that is structural, plus a spec-first interview | In plan mode only a plan file is writable; add a spec-first interview that ends in checkable acceptance criteria. | M2C | Mistral Vibe, Ouroboros, Nightshift (Plan 4.2), BMAD-METHOD `skills/method/bmad-build/plan-template.md` (MIT, read at `e435a225`) [R] | M | candidate | B01 |
| UB-045 | A precision-first review command | A diff reviewer that gives line-level comments and favours few, correct findings over many. | M2C | open-code-review `internal/config/template/prompts/` (`review_filter_task_system.md`, `re_location_task_system.md`), `internal/config/rules/rule_docs/` and `internal/agent/estimate.go` (Apache-2.0, read at `d4f568f7`) [R], Mixdog `src/agents/reviewer/AGENT.md` (Apache-2.0, read at `8382c929`) [R], Strix `skills/scan_modes/diff.md` (Apache-2.0, read at `9ed84f9`) [R], ponytail `skills/ponytail-review/SKILL.md` (MIT, read at `ebd8654c`) [R], codebase-memory-mcp `detect_changes` (MIT, read at `9a4da7a3`) [R], Plan 4.2, BMAD-METHOD `skills/method/bmad-build/step-04-review.md` (MIT, read at `e435a225`), gstack `lib/review-risk.ts` and `review/sections/review-army.md` (MIT, read at `306ff23b9`) [R] | L | candidate | B01 |
| UB-046 | Add a hash chain to the local event store | A previous-hash and entry-hash on each event plus a verify function; the M2C plan already names MiniLocker's chain.py as the model. | Shared | M2C build plan C02 and section 11.6 (MiniLocker `ledger/chain.py`, your own project), Spec 6.1; ZizkaDB (idea only); Cognee `modules/provenance/` (Apache-2.0, read at `1961133`), ZizkaDB `core/services/audit_chain.py` (AGPL-3.0, idea only, read at `342cf83`) [R], gstack `lib/egress-receipt.ts` (MIT, read at `306ff23b9`) [R] | S | candidate | B01 |
| UB-047 | Menux memory store with sources, validity and FTS5 | One migration for sources, memories with valid-from and valid-to, dependencies and a full-text index. | Menux | Spec 6.1, Plan 5.2 (Mnemosyne, Graphiti/Zep, mempalace, claude-mem); Graphiti `edges.py`, `utils/maintenance/edge_operations.py` and `temporal_edge_utils.py` (Apache-2.0, read at `b8ea9c5`) [R]; Mem0 `utils/scoring.py` (Apache-2.0, read at `a330119`), ZizkaDB `core/services/memory_rank.py` (AGPL-3.0, idea only, read at `342cf83`), Zep `benchmarks/locomo/` (Apache-2.0, read at `5e9f35d`) [R] | M | candidate | B01 |
| UB-048 | Trust rule and a review queue for new memories | Anything from a web page, tool output or an imported CLAUDE.md enters as an untrusted candidate; only a user action promotes it. | Menux | Spec 6.1, Plan 5.2 (MemoSync, promptfoo memory-poisoning plugin), Gemini CLI `agents/skill-extraction-agent.ts` (Apache-2.0, read at `60f8082`) [R]; MemoSync `src/server/memory/` (MIT, read at `f2e9930`), mempalace `fact_checker.py` (MIT, read at `7ea916d`), Graphiti `ingestion/change_set.py` (Apache-2.0, read at `b8ea9c5`) [R]; browser-use `browser_use/agent/judge.py` (MIT, read at `456ff150`) [R]; Mem0 `memory/main.py` (Apache-2.0, read at `a330119`), Cognee `modules/conflicts/` (Apache-2.0, read at `1961133`), Letta `groups/` (Apache-2.0, `archive` branch, read at `56ba9c2`) [R], gstack `bin/gstack-learnings-search` (MIT, read at `306ff23b9`), ECC `skills/continuous-learning-v2` (MIT, read at `4adeee67`) [R] | M | candidate | B01 |
| UB-049 | Correcting a source retires its dependents, and deletes cascade | Fix or delete a source and everything derived from it leaves retrieval but stays readable in a history view. | Menux | Spec 6.1, Plan 5.2 (Mnemosyne, agentmemory), Caura `common/events/memory_corrected.py` (Apache-2.0, read at `85519c72`) [R]; ZizkaDB `core/services/audit_chain.py` (AGPL-3.0, idea only, read at `342cf83`), Cognee `modules/provenance/tombstones.py` (Apache-2.0, read at `1961133`) [R] | M | candidate | B01 |
| UB-050 | Show the working memory before a task, and report what was used | Before each task list the memories the agent intends to use with a reason; after it, show which were followed. | Menux | Spec 6.1, Plan 5.2 (MemoSync UX); MemoSync `src/server/memory/trace.ts`, `use-plan.ts` and `injection.ts` (MIT, read at `f2e9930`) [R] | M | candidate | B01 |
| UB-051 | Retention scores and hot, warm and cold tiers | Decay plus access boost to prune memory. Both documents say to skip this until volume is measured. | Menux | agentmemory (Plan 5.2), Spec 6.1.6; claude-mem `src/services/reinforcement/` (Apache-2.0, read at `372dbab`) [R]; ZizkaDB `core/services/memory_rank.py` (AGPL-3.0, idea only, read at `342cf83`) [R] | M | parked | B01 |
| UB-052 | Learned workflows: per-site memory, a lesson writer and a no-model replay | Per-site memory the agent proposes and you promote, a separate lesson writer, and a no-model replay for repeatable reads. Design only. | Menux | webcmd (Apache-2.0, `LICENSE` and `NOTICE` read at `0493346c`) [R], crawl4ai (Apache-2.0 plus an attribution clause, read at `4e4bab5d`) [R], browser-use (MIT, read at `456ff150`) [R], Plan 5.3 | L | candidate | B01 |
| UB-053 | crawl4ai as an optional web reader | A self-hostable crawler to Markdown, only after the licence record and with every URL through url_guard rules. | Menux | crawl4ai (Apache-2.0 as reported) [R] | S | dropped | B01 |
| UB-054 | A capability-listing command | A `menux capabilities` style command that tells the user what the agent can do, borrowed from Agent-Reach. | Menux | Agent-Reach (UX idea and the probe rule only; MIT, `LICENSE` read at `8d9ecc1f`) [R] | XS | candidate | B01 |
| UB-055 | A Blender skill pack | Export and optimisation checklists from a 94-skill Blender pack, as a Menux skill pack. | Menux | blender-skills by arjun988 (MIT, `LICENSE` read at `904f095d`) [R] | M | dropped | B01 |
| UB-056 | An independent claim-check pass for research reports | After a report is drafted, a separate model call checks each claim against its cited source and flags unsupported ones. | MiniMe | Spec P1, Plan 6.1 (hyperresearch `core/citecheck.py` and `skills/hyperresearch-14-5-cite-check.md` (MIT, read at `8f192b88`) [R], Research Toolkit, Storm and GPT Researcher as references), BMAD-METHOD `skills/core-tools/bmad-deep-recon/scripts/recon_kit.py` (MIT, read at `e435a225`), academic-research-skills claim audit and uncited-sentence detector (CC BY-NC 4.0, read at `2788be4`: ideas only) [R] | M | candidate | B01 |
| UB-057 | Generation that survives a closed tab | A notebook or course generation keeps running on the server and can be picked up later, even by another worker. | MiniMe | OpenMAIC `lib/server/generation/run/` (`runner.ts`, `store.ts`) (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 | L | candidate | B01 |
| UB-058 | Project-based learning with an AI tutor, milestone by milestone | A guided project mode where a tutor checks progress at each milestone, and only the server can mark a milestone complete. | MiniMe | OpenMAIC `lib/pbl/v3/README.md` and `lib/pbl/v3/domain/` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 | L | candidate | B01 |
| UB-059 | Chat about any slide element | Select an element on a generated slide and ask about it. | MiniMe | OpenMAIC `lib/edit/element-id.ts` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 | M | parked | B01 |
| UB-060 | Course-level undo | Undo a whole generated course step, not only the last edit. | MiniMe | OpenMAIC `lib/edit/course-timeline.ts` and `course-edit.ts` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 | M | candidate | B01 |
| UB-061 | A self-contained HTML export | Let users download a notebook or note as one HTML file that opens offline, with no scripts. | MiniMe | OpenMAIC `lib/export/standalone-html/` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2, my idea for the writer | S | candidate | B01 |
| UB-062 | A knowledge base with @-mentions | Attach sources to a workspace and mention them by name in chat. | MiniMe | OpenMAIC `lib/workbench/material-mention.ts` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 | M | candidate | B01 |
| UB-063 | Use OpenMAIC's published advisories as a free test checklist | Its advisories name classes of bug a study app has; three are closed in B11, the rest are checks to run. | MiniMe | OpenMAIC README advisory list and `SECURITY.md` (MIT at HEAD, read at `7df05ba9`) [README] [R]; MiniMe checks [V✓] | XS | candidate | B01 |
| UB-064 | A repeatable skills pipeline: select, scan, rewrite, evaluate, label, regress | A written process and a small scanner so every seed skill is vetted the same way before it is kept. | Shared | Plan section 7, ponytail `benchmarks/agentic/` (MIT, read at `ebd8654c`) [R], Hermes `tools/skills_guard.py` (MIT, read at `c84e8d7f`) [R], Ouroboros skill gates (MIT, read at `7c8fc5c`) [R], ECC `scripts/ci/check-unicode-safety.js` (MIT, read at `4adeee67`) [R] | M | candidate | B01 |
| UB-065 | Growth tab seed skills from marketingskills | Rewrite a marketing skill set as seeds for the Growth tab roles, after confirming those roles exist. | MiniMe | marketingskills (MIT as reported), Spec P2, Plan 6.3 | M | candidate | B01 |
| UB-066 | Research and notebooks seeds from scientific-agent-skills | Pick a handful of the 177 science skills by actual usage, rewrite them as seeds. | MiniMe | scientific-agent-skills [R], Plan section 7 | M | candidate | B01 |
| UB-067 | M2C built-in skills and a behaviour baseline | Rewrite skills from anthropics/skills, mattpocock/skills, addyosmani/agent-skills and one Karpathy-style CLAUDE.md as M2C built-ins. | M2C | anthropics/skills, mattpocock/skills, addyosmani/agent-skills (MIT, `LICENSE` read at `e997ac5`), andrej-karpathy-skills (no `LICENSE` file; MIT claimed in the README and `SKILL.md` only, read at `2c60614`), BMAD-METHOD `skills/method/bmad-project-context` (MIT, read at `e435a225`) [R] | M | candidate | B01 |
| UB-068 | Security reviewer prompts and a vetted security skills library | Turn Strix's playbooks into security_reviewer prompts and the 818 community security skills into a reference library. | MiniMe | Strix playbooks (Apache-2.0, `LICENSE` read at `9ed84f9`), Anthropic-Cybersecurity-Skills (community, not affiliated; Apache-2.0, root `LICENSE` read at `54a7988`), gstack commit `2fae1d78d` (read at `306ff23b9`) [R] | M | candidate | B01 |
| UB-069 | Role ideas from gstack and BMAD | Take only the process ideas your roles lack, and measure each against a plain prompt; do not import in bulk. | MiniMe | gstack, BMAD-METHOD [R], gstack commit `2fae1d78d` and `CHANGELOG.md` (read at `306ff23b9`) [R] | S | candidate | B01 |
| UB-070 | An optional writing-quality pass from humanizer | A style pass that removes AI-writing tells, for quality and not for concealment. | MiniMe | humanizer [R], academic-research-skills style calibration (CC BY-NC 4.0, read at `2788be4`: idea only) [R] | S | candidate | B01 |
| UB-071 | The overhang and draft check in the mechanical engine | The one manufacturability check the code itself says is missing. | MiniMe | Spec P3 (the module's own docstring) | M | candidate | B01 |
| UB-072 | Compare text-to-cad's per-process rules with yours | Read its machining, sheet-metal, moulding and 3D-printing rule sets and adopt the rules you lack. | MiniMe | text-to-cad (MIT, `LICENSE` read at `981d0f87`) [R], Plan 6.5 | S | candidate | B01 |
| UB-073 | Spike: can build123d replace FreeCAD inside the E2B template? | Measure install size, cold start, STEP and STL output and determinism. | MiniMe | text-to-cad (build123d route) [R], Spec P3 | M | candidate | B01 |
| UB-074 | An "analyse this part" stress check | A possible future capability using CalculiX-style stress analysis. | MiniMe | text-to-cad (stress checks via CalculiX) [R], Plan 6.5 | L | parked | B01 |
| UB-075 | Cost experiments before adopting any compressor or router | Replay real traces with and without output compression, terse agent messages and cheaper models, and compare cost and quality. | Shared | Spec P4, Plan 6.6 (headroom, caveman, Mixdog), Gemini CLI `routing/strategies/numericalClassifierStrategy.ts` (Apache-2.0, read at `60f8082`) [R], Preloop `backend/preloop/services/replay_harness.py` and `replay_savings_service.py` (Apache-2.0, read at `8c17f51c`) [R], Mixdog `docs/auto-reasoning-effort.md` (Apache-2.0, `8382c929`) [README], LLMLingua (MIT, read at `2c6af3f`) [R] | M | candidate | B01 |
| UB-076 | Design and build techniques from impeccable, taste-skill and ui-ux-pro-max | Adopt techniques (not code) such as a command vocabulary of polish, bolder, critique and audit, and test them. | MiniMe | impeccable (Apache-2.0, `2fc5e1459`), taste-skill (MIT, `952435f`), ui-ux-pro-max-skill (MIT, `9086b92`) [R] [README], gstack `lib/design-lint/` (MIT with Apache-2.0 and MIT derived parts, read at `306ff23b9`) [R] | M | candidate | B01 |
| UB-077 | Screenshot-to-code for the wireframe flow | Use ideas from screenshot-to-code to turn an uploaded image into a first wireframe. | MiniMe | screenshot-to-code (MIT, `LICENSE` read at `f2e5bbdd`) [R], `eo/registry.py` wireframe brief [V✓] | M | candidate | B01 |
| UB-078 | A diagram generator from diagram-design | One self-contained HTML plus SVG file per diagram, across many diagram types. | MiniMe | diagram-design (51 types as reported), archify (already in the book pipeline) [README] | M | dropped | B01 |
| UB-079 | Spike: HTML to deterministic video with hyperframes | Test whether hyperframes could replace moviepy in the video overview builder. | MiniMe | hyperframes (Apache-2.0, read at `4fca68b`) [R] | M | candidate | B01 |
| UB-080 | Study slide-generation references | Read open-slide and ppt-master for ideas on generating slides. | MiniMe | open-slide (MIT, read at `30b9f7f`), ppt-master (MIT, read at `63a0367`) [R] | S | done | B01 |
| UB-081 | Cross-check the MG-Z10 spike with rust-anything | Use rust-anything to record, diff, fuzz and shadow the Rust redaction port against Python, as a second check beside the vectors. | M2C | rust-anything (MIT, read at `b5025d4`), Appendix A `MG-Z04` and `MG-Z10`, trial of 2026-11-24 | M | candidate | B02 |
| UB-082 | Port only profiled hot functions with fast-anything | A Python-staying alternative to a rewrite: profile a real workload, port only the measured hot functions, prove them on recorded calls. | Shared | fast-anything (MIT, read at `ccf46b4`), Appendix A `MG-Z10` (Python alternatives) and `MG-B01`, trial of 2026-11-24 | M | candidate | B02 |
| UB-083 | Break the import cycle so m2c units can be bridged one by one | The tool saw about 20,500 lines in one import cycle; break it only if you choose the unit-by-unit bridge instead of the rebuild. | M2C | rust-anything `analyze` on m2c (trial of 2026-11-24, its report read) | M | parked | B02 |
| UB-084 | Record what a run created, so undo and approvals touch only that | A per-run list of the objects an automation created, so cleanup and any approval exemption apply only to things the run itself made. | Menux | Strix test-object registry (Apache-2.0, read at `9ed84f9`) [R], Menux feature guide sections 6.1 and 7.5 | S | candidate | B03 |
| UB-085 | Switch off core dumps and debugger attach for the M2C client at start | Set no-core-dump and no-same-user-debugger-attach for the M2C client before it handles a secret (Linux and macOS), as Codex does. | M2C | Codex `codex-rs/process-hardening/src/lib.rs` (Apache-2.0, read at `06f334a`) [R] | XS | candidate | B04 |
| UB-086 | Session goal mode with a token budget and a no-progress stop | One goal the agent works on across turns; it stops at a token budget, after 3 turns without progress, or after 3 turns of failed tools. | M2C | Mistral Vibe `vibe/app_server/_goal_engine.py` (Apache-2.0, read at `fb7511a`) [R], Mixdog `native/core/crates/mixdog-core-goal/src/goal/` (`mod.rs`, `quota.rs`, `turns.rs`; Apache-2.0, read at `8382c929`) [R], Preloop `backend/preloop/services/no_progress_guard.py` (Apache-2.0, read at `8c17f51c`) [R] | M | candidate | B04 |
| UB-087 | One helper that frames text the model must treat as data | Steering messages, compaction summaries and goal objectives all need the same escaping, marker and look-alike handling; write it once. | M2C | my idea, from Hermes `agent/prompt_builder.py` (MIT, `c84e8d7f`), Gemini CLI `prompts/snippets.ts` (Apache-2.0, `60f8082`) and Vibe `_goal_engine.py` (Apache-2.0, `fb7511a`) [R], Caura `common/llm/untrusted.py` (Apache-2.0, read at `85519c72`) [R] | S | candidate | B04 |
| UB-088 | Reject repeated JSON keys in tool arguments | Fail a tool call whose JSON arguments repeat a key instead of letting the last value win, in Python now and in the Rust port later. | Shared | Tenuo `tenuo-core/src/strict_json.rs` (Apache-2.0, read at `4792253`) [R] | XS | candidate | B05 |
| UB-089 | Ask before the agent edits its instruction files or the configs that judge its code | Editing M2C.md, AGENTS.md, CLAUDE.md or a lint, test or CI config asks first, also in accept-edits mode. | M2C | Prismor `prismor/runtime/memory_guard.py` (Apache-2.0, read at `77b5369`) [R], ECC `scripts/hooks/config-protection.js` (MIT, read at `4adeee67`) [R] | S | candidate | B05 |
| UB-090 | Keep the full tool output in a file the model can read later | When a shell result is cut, save the whole redacted output under .m2c/ and name the path, so the model can read the dropped part. | M2C | OpenCode `packages/core/src/tool-output.ts` (MIT, read at `1f66f5f`) [R] | M | candidate | B05 |
| UB-091 | Canary files that raise an alarm when the agent opens them | Plant fake credential files with unique markers in the sandbox's view of the tree; a read that returns a marker raises a critical event. | M2C | Prismor `prismor/runtime/canary.py` (Apache-2.0, read at `77b5369`) [R] | S | candidate | B05 |
| UB-092 | Credentials the model can use but never see | The model writes a placeholder, a child process swaps in the real value at run time, output is scrubbed, and each secret is bound to hosts. | M2C | Prismor `prismor/runtime/cloaking/` (`hooks/decloak-exec.sh`, `hooks/scrub-stream.sh`, `bindings.py`, `publish_gate.py`, `secrets_store.py`; Apache-2.0, read at `77b5369`) [R], sandbox-runtime `credential-sentinel.ts` and `credential-mask-env.ts` (Apache-2.0, read at `0bbebed0`) [R], browser-use `browser_use/repl/session.py` and `worker.py` (MIT, read at `456ff150`) [R] | M | candidate | B05 |
| UB-093 | Prove a skill or prompt change helps, with paired with-and-without evals | Run each case with and without a change, alternate which runs first, and report the lift with flags for no lift, negative, saturated, flaky. | Shared | Pi `packages/evals/src/plan.ts` and `report.ts` (MIT, read at `f17b36a`) [R], ponytail `benchmarks/` (MIT, read at `ebd8654c`) [R], gstack `lib/eval-plan.ts` (MIT, read at `306ff23b9`), BMAD-METHOD `skills/toolsmith/bmad-eval` (MIT, read at `e435a225`), ECC `skills/skill-comply` (MIT, read at `4adeee67`), academic-research-skills calibration run (CC BY-NC 4.0, read at `2788be4`: idea only) [R], SkillsBench `experiments/scripts/open_model_scripts/run_opencode_bench_docker_open_models.py` and `docs/skills-research/skill-pollution-trial-summary.md` (Apache-2.0, read at `2adce5a`) [R] | M | candidate | B05 |
| UB-094 | Heal half-written Markdown while a reply streams | Close or hide an unfinished bold marker, link or formula at the end of a streaming block; port OpenCode's healer only if flicker shows. | MiniMe | OpenCode `packages/patchmark/src/heal.ts` and `scripts/fuzz-differential.ts` (MIT, read at `1f66f5f`) [R] | S | candidate | B05 |
| UB-095 | Every guard fails closed, proved by one crash test per guard | List each guard that can raise, make it raise in a test, and check the call ends refused, redacted or asked, never passed through. | M2C | my idea, from Prismor `runtime/hook_failclosed.py` and `cloaking/hooks/scrub-stream.sh` (Apache-2.0, `77b5369`) [R] and Gemini Conseca (section 6) | S | candidate | B05 |
| UB-096 | Close the sandbox's protected-path gaps: more names, absent paths, nested repos | Add `.mcp.json`, `.vscode`, `.idea` and more to the read-only list, and stop a command planting hooks where none existed yet. | M2C | sandbox-runtime `src/sandbox/sandbox-utils.ts`, `linux-sandbox-utils.ts` and `sandbox-manager.ts` (Apache-2.0, read at `0bbebed0`) [R], M2C `sandbox/profile.py` "Known limits" | M | candidate | B06 |
| UB-097 | Collapse repeated and noisy tool output before it is sent again | Stub a tool result that repeats an earlier one, and strip terminal codes and repeated lines, before the history is sent again. | M2C | Preloop `backend/preloop/services/context_optimization.py` (Apache-2.0, read at `8c17f51c`) [R], my idea for the placement | S | candidate | B07 |
| UB-098 | A static gate on the code paths that can step around row-level security | Fail the test run when a new place bypasses row-level security, a new table lacks it, or a dict-built UPDATE can rewrite an owner column. | MiniMe | Caura `scripts/tenant_scope_gate.py` and `core-storage-api/tenant_scope_allowlist.json` (Apache-2.0, read at `85519c72`) [R], my idea for the shape | M | candidate | B07 |
| UB-099 | Destructive and hook-skipping git commands ask even when an allow rule matches | Make git commands that throw work away or skip hooks ask, even under a broad allow rule for git. | M2C | Mixdog `src/rules/shared/45-destructive.md` (Apache-2.0, read at `8382c929`) [R], my idea for the list, ECC `scripts/hooks/block-no-verify.js` (MIT, read at `4adeee67`), gstack `careful/` and its labelled command file (MIT, read at `306ff23b9`) [R] | S | candidate | B07 |
| UB-100 | A drafting eval for the Menux Planner | Grade what the Planner writes for plain-English requests, using code and a fake connector, so a prompt change that breaks it fails. | Menux | Orca `src/cli/bot-automation-eval/` (MIT, read at `5174b9bd`) [R], Menux guide section 4.3 and `MT-Q11` | M | candidate | B07 |
| UB-101 | A near-duplicate filter for the nightly consolidation job | Exact-equal titles merge by themselves; near-equal titles go to review, unless a rare token differs (rdlp-api vs rdlp-plugin). | Menux | claude-mem `src/services/dedup/` (Apache-2.0, read at `372dbab`) [R], Menux build guide `MT-M02` | S | candidate | B08 |
| UB-102 | An import can never carry its own provenance | A memory file that claims owner provenance still lands untrusted: only the importing code sets provenance, never the data. | Menux | agentmemory `src/types.ts` and `src/functions/export-import.ts` (Apache-2.0, read at `5c9e2e6`) [R], Menux build guide `MT-M03` | XS | candidate | B08 |
| UB-103 | Text marked private is never stored | A user-marked private block is cut out before any memory write; an unclosed tag cuts everything after it. | Shared | agentmemory `src/functions/privacy.ts` (Apache-2.0, read at `5c9e2e6`) [R] | XS | candidate | B08 |
| UB-104 | Re-check stored memory against today's secret rules | A dry-run audit of memory already on disk, so a secret rule added later catches secrets saved earlier. | Shared | Mnemosyne `mnemosyne/core/hygiene.py` (MIT, read at `aa1ca31`) [R] | S | candidate | B08 |
| UB-105 | Memory checkup: conflicts and staleness, each with a reason | A nightly model pass lists conflicting and stale memories, each with a one-line reason; the owner decides. | Menux | MemoSync `src/server/memory/checkup.ts` (MIT, read at `f2e9930`) [R], Menux build guide `MT-M02` | M | candidate | B08 |
| UB-106 | One memory test pack, written as data, that every memory feature must pass | One set of memory cases stored as data, so a Python and a Rust build of Menux and M2C pass the same file. | Shared | my idea; Appendix A `MG-Z02`, `DM-5` and `DM-10` | S | candidate | B08 |
| UB-107 | Four read-first checks before borrowing more from the memory repos | Four ideas were read only in headers or READMEs; read the named files before any becomes a feature. | Shared | Graphiti, MemoSync and claude-mem (licences read, see section 7) | S | candidate | B08 |
| UB-108 | Correct four places in the Menux guide from the agent-desktop 1.3.1 re-read | The guide says agent-desktop traces are not redacted; v1.3.1 redacts by key. Four small edits, worded here, not yet applied. | Book | agent-desktop (Apache-2.0, `LICENSE` read at `ce2ddf07`, v1.3.1) [R]; Menux guide sections 20.5, 34.3, 34.4, 34.7 and 37 [V✓] | XS | candidate | B09 |
| UB-109 | Add webcmd's redaction cases to the MG-Z04 vectors and check an NTLM gap | Run seven credential shapes from webcmd's redaction code through `redact.py` and keep them as vectors; NTLM looks uncovered. | M2C | webcmd `src/observation/redaction.ts` (Apache-2.0, read at `0493346c`) [R]; `m2c/src/m2c/secrets/redact.py` [V✓]; Appendix A `MG-Z04` | XS | candidate | B09 |
| UB-110 | Warn when a clipped page looks like a bot check or a consent wall | `clip_url` rejects non-2xx answers but saves a 200 page that is only a bot check or consent wall; add a warning the user can see. | MiniMe | crawl4ai `crawl4ai/antibot_detector.py` (Apache-2.0 plus an attribution clause; header read at `4e4bab5d`) [R], idea only; MiniMe `backend/agents/web_clipper.py` and `backend/utils/url_guard.py` [V✓ `121e06c`] | S | candidate | B09 |
| UB-111 | A browser tool returns only what changed, within a budget | After each browser action return a diff of the page snapshot, capped, with a warning when important content was left out. | Menux | webcmd `src/browser/snapshot/diff.ts`, `budget.ts`, `types.ts` (Apache-2.0, read at `0493346c`; headers and types only) [R] | M | candidate | B09 |
| UB-112 | Run tools that keep a login with a private home directory | Give each third-party tool Menux runs its own HOME, so its login is separate from yours; clear it with one command. | Menux | Agent-Reach `agent_reach/runtime/sessions.py` and `runtime/run.py` (MIT, read at `8d9ecc1f`) [R]; M2C `secrets/env.py` [V✓] | S | candidate | B09 |
| UB-113 | Let the agent ask for a secret without the model ever seeing it | The agent requests a named credential; the person types it into a local prompt or form; the model learns only saved, not saved or error. | Shared | OpenHands `src/api/request-secret-client-tool.ts` and `src/services/secret-request.ts` (MIT, read at `6deb332`) [R], Ouroboros `ouroboros/tools/secret_hitl.py` (MIT, read at `7c8fc5c`) [R] | S | candidate | B10 |
| UB-114 | Reserve the cost before each model call and never record an unknown cost as zero | Hold a worst-case reservation before the call, settle it after, and mark a cost that could not be measured as unknown, not free. | Shared | Ouroboros `ouroboros/usage_accounting.py` (`reserve_attempt`, line 673), `budget_pause.py` and `cost_projection.py` (MIT, read at `7c8fc5c`) [R] | M | candidate | B10 |
| UB-115 | Tell the model when a tool argument was ignored or refused | Echo an ignored optional argument in the tool result; refuse a bad value once, naming the field, the value and the repair. | Shared | Ouroboros `ouroboros/tools/arg_feedback.py` (MIT, read at `7c8fc5c`) [R] | S | candidate | B10 |
| UB-116 | Browser tests of the web app against a scripted fake model | Run the real stack against a scripted fake model and drive it with Playwright: a safety net for UB-001, no credentials needed. | MiniMe | OpenHands `playwright.mock-llm.config.ts` and its mock-LLM specs (MIT, read at `6deb332`) [R]; the shared script format is my idea | M | candidate | B10 |
| UB-117 | Check whether a detached grandchild survives M2C's command kill | Test whether a command that double-forks escapes the process-group kill in tools/shell.py; if it does, add subreaper-style cleanup. | M2C | zeroshot `zeroshot/src/execution/process/platform_unix.rs` and `tree_supervisor.rs` (MIT, `614a636`; search hits and docs only, bodies not read) [README], M2C code [V✓] | S | candidate | B10 |
| UB-118 | Report step-limit and repeated-failure stops in headless mode as what they are | Headless maps every paused_budget stop to exit 4 "quota exhausted"; use the reason field to tell a step limit from an empty pool. | M2C | my idea, from a reading of M2C [V✓] and of UNCUT, which gives a truncated reply exit 3 and a step limit exit 4 (`cmd/uncut/main.go`, MIT, read at `66c0cab`) [R] | XS | candidate | B10 |
| UB-119 | Keep part of the shared pool free for interactive use when Menux runs | Automations stop at the pool minus a reserve, so unattended runs cannot starve chat; Nightshift's allowance formula is the model. | Menux | Nightshift `internal/budget/budget.go` and `internal/trends/analyzer.go` (MIT, read at `9f23bca`) [R], Menux feature guide sections 12.1 and 12.2 | S | candidate | B10 |
| UB-120 | Show why a Menux run will not happen, and what runs next, before it runs | Add skip reasons and a next-N-runs preview to the dry run, and test quiet hours that wrap past midnight. | Menux | Nightshift `cmd/nightshift/commands/run.go` (`buildPreflight`), `preview.go` and `internal/scheduler/scheduler.go` (`Window.Contains`, `NextRuns`) (MIT, read at `9f23bca`) [R], Menux feature guide 4.4 and 5.2 | S | candidate | B10 |
| UB-121 | Deterministic quote and number checks on source-grounded text | Before any model-based check, compare quoted spans and figures in generated text with the source text. No model call. | MiniMe | hyperresearch `src/hyperresearch/cli/lint.py`, rules `quote-integrity` and `numeric-consistency` (MIT, read at `8f192b88`) [R] | S | candidate | B11 |
| UB-122 | Open-access full text for scholarly results | When a paper has a legal open-access copy, fetch its text instead of storing only the abstract. | MiniMe | hyperresearch `src/hyperresearch/core/oa.py` and `tests/test_core/test_oa_*.py` (MIT, read at `8f192b88`) [R] | M | candidate | B11 |
| UB-123 | A retraction flag on scholarly results | Carry OpenAlex's retraction flag with each paper and warn before a retracted paper is used as a source. | MiniMe | hyperresearch `src/hyperresearch/core/scholar.py` (MIT, read at `8f192b88`) [R], academic-research-skills `scripts/retraction_status.py` (CC BY-NC 4.0, read at `2788be4`: idea only), OpenAlex Work object page [W] | S | candidate | B11 |
| UB-124 | A static test that no iframe combines allow-scripts with allow-same-origin | A source-scanning test fails the build if an iframe gets both allow-scripts and allow-same-origin, with one named exception. | MiniMe | OpenMAIC `tests/security/iframe-sandbox.test.ts` (MIT at HEAD, read at `7df05ba9`) [R], my idea for steps 3 and 4 | XS | candidate | B11 |
| UB-125 | Test a "smallest complete change" prompt rule on M2C before adopting it | Two pieces of prompt text from ponytail, kept only if your own paired eval shows a gain. | M2C | ponytail `skills/ponytail/SKILL.md` and `benchmarks/` (MIT, read at `ebd8654c`) [R], my idea for the gate | S | candidate | B11 |
| UB-126 | A review queue for missed quiz questions and flashcards | Give missed quiz questions and flashcards a next-due date in Leitner boxes so study sessions bring them back. | MiniMe | my idea; mattpocock/skills `skills/productivity/teach` (MIT, `bbadaa6`) | S | candidate | B12 |
| UB-127 | Growth Analytics: a tracking-plan builder with a naming check | Fill the empty Growth Analytics sub-tab with a tracking-plan table and a rule check on event names. | MiniMe | marketingskills `skills/analytics` (MIT, `2bf95ed`) | S | candidate | B12 |
| UB-128 | A deterministic A/B test calculator | Sample size and significance for Growth Analytics, written with the standard library and scipy so the maths never comes from a model. | MiniMe | marketingskills `skills/ab-testing` (MIT, `2bf95ed`); my own check of the formula | S | candidate | B12 |
| UB-129 | Follow-up check questions after Plan and Research outputs | After a substantive Plan or Research answer, offer two or three specific questions that help the reader check it, once per conversation. | MiniMe | anthropics/skills `skills/discernment-nudge` (Apache-2.0, `e4bb5d9`) | S | candidate | B12 |
| UB-130 | Verify cited DOIs and export BibTeX | Check every DOI in a Research report against Crossref by title, first author and year, flag duplicates, and offer BibTeX. | MiniMe | scientific-agent-skills `skills/citation-management` (its `license:` field says "MIT License"; root MIT; `c21d13b3`), academic-research-skills citation gate (CC BY-NC 4.0, read at `2788be4`: idea only) [R] | S | candidate | B12 |
| UB-131 | A `/retro` command for M2C that proposes environment changes | Read a finished session's transcript and propose changes to the agent's environment, as a file the person applies by hand. | M2C | mattpocock/skills `skills/engineering/retro` (MIT, `bbadaa6`) | S | candidate | B12 |
| UB-132 | Interview in rounds with a recommended answer, and a questionnaire export | Change `question_forcer` to ask in rounds with a recommended answer on each question, and add an export of questions for someone else. | MiniMe | mattpocock/skills `skills/productivity/grilling` and `skills/productivity/to-questionnaire` (MIT, `bbadaa6`) | S | candidate | B12 |
| UB-133 | Recipe gates for Menux automations: acts-when, self-check, cooldown, bail-out | Add optional fields so an automation can decide not to act, check itself first, wait out a cooldown, and stop on its own. | Menux | marketingskills `skills/marketing-loops` (MIT, `2bf95ed`) | S | candidate | B12 |
| UB-134 | Prove that vcrpy and Sentry still see Anthropic SDK 1.x calls | Before the provider move (PD-2), test whether request recording and error tracing still see calls made by the new Anthropic SDK. | MiniMe | anthropics/skills `skills/claude-api/python/claude-api/sdk-upgrade.md` (Apache-2.0, `e4bb5d9`); provider consolidation guide H4 | XS | candidate | B12 |
| UB-135 | Copy-editing sweeps for the Growth tab | A role that edits copy in seven ordered passes and reports what changed in each. | MiniMe | marketingskills `skills/copy-editing` (MIT, `2bf95ed`) | S | candidate | B12 |
| UB-136 | A recall test for MiniMe memory search, run before any change to it | A small question set sent through the real write and search path, so a retrieval change is judged by numbers and not by feel. | MiniMe | Zep `benchmarks/locomo/evaluation.py` and `prompts.py` (Apache-2.0, read at `5e9f35d`) [R]; my idea | M | candidate | B13 |
| UB-137 | A keyword leg beside the vector search, only if UB-136 shows misses | Mem0 adds a keyword score to the vector score and shows the parts; try it with Postgres full-text search after measuring. | MiniMe | Mem0 `mem0/utils/scoring.py` and `mem0/memory/main.py` (Apache-2.0, read at `a330119`) [R]; my idea | M | candidate | B13 |
| UB-138 | Link each M2C event to the event that caused it, and add a `why` command | An optional `parent_seq` inside the event JSON, so "why did it run that?" walks back to the prompt; no migration needed. | M2C | ZizkaDB `core/api/events.py` and `core/services/why_analysis.py` (AGPL-3.0, read at `342cf83`: idea only) [R]; my idea | S | candidate | B13 |
| UB-139 | Typed lessons from finished sessions, the auto-memory part of L03 | A job reads a finished session and proposes typed lessons with a "seen in N sessions" count and a watermark, so no session is read twice. | M2C | Cognee `cognee/modules/session_distillation/` (`distill.py`, `lesson_store.py`; Apache-2.0, read at `1961133`) [R]; M2C build plan `L03` | M | candidate | B13 |
| UB-140 | Check how four vector-filter strings are built in MiniMe | Four vector queries build their filter with an f-string, and one fallback puts the user's idea text in it. Trace the inputs, then validate. | MiniMe | my idea (found while reading MiniMe for the memory-repo review) | XS | candidate | B13 |
| UB-141 | Decide whether the Menux memory store is encrypted at rest | Screen memory is encrypted on the device; the guide says nothing of the memory store. Decide, with the Markdown files in view. | Menux | OpenViking `openviking/crypto/encryptor.py` (AGPL-3.0, docstring read at `fa93533`: idea only) [R]; Menux feature guide CX4 and its screen-memory section [V✓] | S | candidate | B13 |
| UB-142 | Flag a weakened quality bar in the diff | Flag diffs that lower the bar: new suppression comments, skipped or deleted tests, stripped assertions, stubs, lowered thresholds. | M2C | addyosmani/agent-skills `skills/constraint-driven-development/` (`SKILL.md`, `references/floor-guard.md`, `scripts/quality-gate.mjs`; MIT, read at `e997ac5`) [R], my idea for the Python shape, gstack `lib/gate-diff/` and `bin/gstack-gate-diff` (MIT, read at `306ff23b9`) [R] | M | candidate | B14 |
| UB-143 | Browser check of a generated web app inside the sandbox | Start the generated app in the sandbox, click through it in a headless browser, and report what breaks with evidence. | MiniMe | gstack `qa/SKILL.md` (MIT, read at `306ff23b9`) [R] | L | candidate | B15 |
| UB-144 | Screening mode for systematic reviews | Screen found papers against fixed criteria with two independent passes, a tie-breaker, no default decisions and traceable counts. | MiniMe | academic-research-skills `sr-screener` (CC BY-NC 4.0, read at `2788be4`: idea only) [R] | L | candidate | B15 |
| UB-145 | Clear stale and superseded file reads before the oldest outputs | When a file was edited or read again later, its earlier read output is cleared first, with a stub that says to re-read it. | M2C | headroom `headroom/transforms/read_lifecycle.py` (Apache-2.0, read at `6a50f22c`) [R], my idea for the clearing order | M | candidate | B16 |
| UB-146 | Count addressable tool-output bytes on real M2C sessions | A read-only script over the local events table that counts stale, repeated and noisy tool output before anything is built to remove it. | M2C | headroom `headroom/audit/reads.py` (Apache-2.0, read at `6a50f22c`) [R], my idea for the data source | S | candidate | B16 |
| UB-147 | Lint generated single-file HTML before the preview shows it | A stdlib check that rejects wireframe HTML with remote links, script attributes or a cut-off end, before the preview shows it. | MiniMe | diagram-design `skills/diagram-design/scripts/self_check.py` (MIT, read at `795eec47`) [R], `eo/registry.py` wireframe brief [V✓] | S | candidate | B16 |
| UB-148 | Record conformance vectors from the Python reference, then review each one | Record input and output of the Python reference to seed `MG-Z03` to `MG-Z05`; a person reviews every recorded vector. | Shared | headroom `tests/parity/recorder.py` and `crates/headroom-parity/src/lib.rs` (Apache-2.0, read at `6a50f22c`) [R], `migration_guide.md` `MG-Z02`, `DM-10` [V✓ read] | S | candidate | B16 |
| UB-149 | Keep error lines and counts when a tool result is cut | When a tool result is over the cap, keep the lines that look like errors and say what was dropped, instead of head and tail only. | M2C | caveman `engine/compressors/log.go`, `terminal.go`, `testreport.go`, `invariants.go`, `redundancy.go` (Apache-2.0, read at `e74a11c`) [R], my idea for the placement | M | candidate | B17 |
| UB-150 | Improve the PPTX writer with python-pptx's own features | The PPTX export is a default-template text dump; add layouts, speaker notes, native tables and a reopen test. | MiniMe | my idea; open-slide `packages/core/src/app/lib/export-pptx.ts` (MIT, read at `30b9f7f`) [R]; ppt-master `scripts/pptx_opc_validation.py` (MIT, `63a0367`) [R] | S | candidate | B17 |
| UB-151 | Check that slide text fits before export | Measure each slide's wrapped title and bullets against the frame and report overflow before PPTX or video export. | MiniMe | hyperframes `packages/cli/src/utils/layoutAudit.ts` (Apache-2.0, read at `4fca68b`) [R], open-slide `packages/core/skills/slide-authoring/SKILL.md` (MIT, `30b9f7f`) [R], my idea for the placement | S | candidate | B17 |
| UB-152 | Time the narration per slide from the audio chunks | Record the length of each synthesized line and use it to time the slides, in place of an equal share of the audio. | MiniMe | my idea; hyperframes `docs/guides/captions-and-recuts.mdx` (Apache-2.0, read at `4fca68b`) [README] | S | candidate | B17 |
| UB-153 | Check the README-level leads from batch B17 | Eight small checks on leads read only in a README or a file header; each ends in a verdict or a section 6 row. | Shared | caveman, hyperframes, open-slide, ppt-master (B17 review) [README] [GK] | S | candidate | B17 |
| UB-154 | Show hidden text in outside content, one cleaner for MiniMe and M2C | Web, MCP and repo-file text can hide instructions in comments or invisible characters; replace each with a visible marker. | Shared | Quarterdeck `core/src/outside-text.ts` (Apache-2.0, read at `8903dff9`) [R], my idea for the shared test vectors | S | candidate | B18 |
| UB-155 | Act on a flagged web snippet, not only log it | `filter_snippets` marks a flagged snippet but nothing reads the mark, so web and datasheet text still reaches the model. | MiniMe | my idea, found while checking UB-154 | S | candidate | B18 |
| UB-156 | Syntax check right after an edit | After `edit_file` succeeds, parse the file and show only the errors this edit added; stdlib only for Python. | M2C | SWE-agent `tools/windowed/lib/flake8_utils.py` (MIT, read at `3ea751c0`) [R], M2C build plan `L08`, my idea for the stdlib-first order | S | candidate | B18 |
| UB-157 | A "did you mean" hint when an edit does not match | When `edit_file` cannot find the text, return the closest real lines so the model can fix its next try. | M2C | Aider `aider/coders/editblock_coder.py`, `find_similar_lines` (Apache-2.0, read at `5dc9490b`) [R] | XS | candidate | B18 |
| UB-158 | A socket-level test guard behind the per-service mocks | Block every non-loopback connection in tests, with a test that proves the block works, behind the mocks that already exist. | Shared | OpenMontage `tests/test_network_guard.py` (AGPL-3.0, read at `2e003e65`; ideas only) [R], `backend/tests/conftest.py` [V✓] | XS | candidate | B18 |
| UB-159 | Three rules for poll and file triggers | A watch records a baseline on its first check, a failed check changes nothing, and the same lines in another order are no change. | Menux | Quarterdeck `core/src/watches.ts` (Apache-2.0, read at `8903dff9`) [R], Menux guide §5.1 and §5.4 | S | candidate | B18 |
| UB-160 | One approval that covers one bounded action | An approved proposal can cover the many calls one action needs, bound to a plan, instead of one prompt per call. | Menux | Quarterdeck `core/src/guard.ts` (Apache-2.0, read at `8903dff9`) [R], Menux guide §6.4, `MT-T12` | M | candidate | B18 |
| UB-161 | Grade retrieved passages 0 to 3 without gold answers | A model judge rates each retrieved passage for a question on a 0 to 3 scale, so retrieval can be checked without labelled data. | MiniMe | Open-RAG-Eval `open_rag_eval/metrics/umbrela_metric.py` (Apache-2.0, read at `e05341bc`) [R] | S | candidate | B18 |
| UB-162 | Real-terminal golden screens for the M2C UI | Run the M2C terminal UI in a fixed-size tmux pane and save the screen as text, so a rendering change shows up as a diff. Low priority. | M2C | brainless `tools/capture/capture.py` (MIT, read at `25ee66a2`) [R] | M | candidate | B18 |
| UB-163 | Neutralise spreadsheet formulas and bare carriage returns in every export | Text from models, web pages and users must stay text in Excel and calendar apps: guard the CSV, XLSX and ICS writers. | MiniMe | Orca AI Incident Archive `scripts/export_safety.py` and `scripts/test_security.py` (CC BY 4.0 covers the compilation; the scripts carry no licence of their own, so ideas only) [R], my idea for the XLSX and ICS parts | S | candidate | B19 |
| UB-164 | Six read-first checks before borrowing more from the B19 repos | Six ideas rest on a docs file, a README or a list line; read the named files before any becomes a feature. | Shared | SkillsBench, Orca AI Incident Archive, LLMLingua and awesome-selfhosted (licences read, see section 7) | S | candidate | B19 |
| UB-165 | Say "not checked" apart from "passed" in the manufacturability report | Today the report says `passed` when no check ran; a third state keeps "nothing was checked" from reading as "all good". | MiniMe | text-to-cad `packages/cad/src/cad/_internal/dfm/README.md` (MIT, read at `981d0f87`) [R], my idea for the fields [U] | S | candidate | B20 |
| UB-166 | A deterministic pattern layer in front of the injection classifier | Decode hidden payloads and match pattern packs in plain code, and quarantine a hit even when the classifier is down. | Shared | ruflo `v3/@claude-flow/aidefence/src/domain/services/packs/` (`normalize.ts`, `decoders.ts`, `data/`) and `__tests__/fixtures/injection-corpus.json` (MIT, read at `3f2a40a2f`) [R] | M | candidate | B21 |
| UB-167 | Spend outlier and burn-rate alerts on the usage ledger | Flag users or runs whose spend is far above their own normal, and warn when daily spend is accelerating, before a cap is hit. | MiniMe | ruflo `plugins/ruflo-cost-tracker/scripts/anomaly.mjs` and `burn.mjs` (MIT, read at `3f2a40a2f`) [R]; my idea (alert first, set caps from what the alerts show) | S | candidate | B21 |
| UB-168 | Eval hygiene: tune and holdout pools, and tasks that must refuse | Every eval task gets a tune or holdout pool and an expected outcome, so tuning cannot overfit and refusal paths stay tested. | Shared | Mika `eval/README.md` and `core/src/main/kotlin/com/wangzan101/mika/core/eval/EvalTask.kt` (Apache-2.0, read at `30bbf84d`) [R]; my idea (apply it to every eval set in this file) | S | candidate | B21 |
| UB-169 | A screen-level check for irreversible controls before every click | Before a click or Enter, read the fresh screen, look at the control's label, and block pay, order, delete or send unless approved. | Menux | Mika `core/src/main/kotlin/com/wangzan101/mika/core/safety/gate/IrreversibleDetector.kt` (Apache-2.0, read at `30bbf84d`, doc comments) [R] | M | candidate | B21 |
| UB-170 | Restart and replay rows for the signed-command tests | A bounded replay cache, age and skew limits, and a refusal of anything signed before the node started. | Menux | ruflo `v3/@claude-flow/plugin-agent-federation/src/application/inbound-envelope-guard.ts` (MIT, read at `3f2a40a2f`, header) [R] | XS | candidate | B21 |

## 2. Batches

*Generated from the entries by `python scripts/check_backlog.py --write`. Do not edit by hand.*

| Batch | Date | What it added | Features | IDs |
|---|---|---|---|---|
| B01 | 2026-11-24 | Upgrade plan and verified spec of 21 Nov 2026, minus the finished SX series | 80 | UB-001 to UB-080 |
| B02 | 2026-11-24 | rust-anything and fast-anything, from a trial on m2c | 3 | UB-081 to UB-083 |
| B03 | 2026-11-26 | Review of promptfoo, Strix, Hypothesis, Schemathesis and Locust | 1 | UB-084 |
| B04 | 2026-11-26 | Review of gemini-cli, hermes-agent, mistral-vibe and codex | 3 | UB-085 to UB-087 |
| B05 | 2026-11-26 | Review of OpenCode, Pi, Tenuo and Prismor | 8 | UB-088 to UB-095 |
| B06 | 2026-11-26 | Review of sandbox-runtime, codebase-memory-mcp, Django and Argus | 1 | UB-096 |
| B07 | 2026-11-27 | Review of open-code-review, mixdog, cordum, preloop, caura and orca | 4 | UB-097 to UB-100 |
| B08 | 2026-11-27 | Review of Mnemosyne, MemoSync, agentmemory, mempalace, claude-mem and Graphiti | 7 | UB-101 to UB-107 |
| B09 | 2026-11-27 | Review of webcmd, crawl4ai, agent-desktop, browser-use and Agent-Reach | 5 | UB-108 to UB-112 |
| B10 | 2026-11-29 | Review of UNCUT, OpenHands, zeroshot, Ouroboros and Nightshift | 8 | UB-113 to UB-120 |
| B11 | 2026-11-29 | Review of blender-skills, hyperresearch, OpenMAIC and ponytail | 5 | UB-121 to UB-125 |
| B12 | 2026-11-29 | Review of marketingskills, scientific-agent-skills, anthropics/skills and mattpocock/skills | 10 | UB-126 to UB-135 |
| B13 | 2026-11-29 | Review of Zep, Mem0, Letta, Cognee, ZizkaDB and OpenViking | 6 | UB-136 to UB-141 |
| B14 | 2026-11-29 | Review of agent-skills, andrej-karpathy-skills, Anthropic-Cybersecurity-Skills and claude-code-security-review | 1 | UB-142 |
| B15 | 2026-11-29 | Review of gstack, BMAD-METHOD, ECC and academic-research-skills | 2 | UB-143 to UB-144 |
| B16 | 2026-11-29 | Review of screenshot-to-code, diagram-design, archify and headroom | 4 | UB-145 to UB-148 |
| B17 | 2026-11-29 | Review of caveman, hyperframes, open-slide and ppt-master | 5 | UB-149 to UB-153 |
| B18 | 2026-11-29 | Review of OpenMontage, openvid, brainless and 15 repos from the awesome-agents list | 9 | UB-154 to UB-162 |
| B19 | 2026-11-29 | Review of awesome-selfhosted, Orca AI Incident Archive, SkillsBench and LLMLingua | 2 | UB-163 to UB-164 |
| B20 | 2026-11-29 | Review of text-to-cad, impeccable, taste-skill and ui-ux-pro-max-skill | 1 | UB-165 |
| B21 | 2026-11-30 | Review of rune, ruflo and Mika | 5 | UB-166 to UB-170 |

## 3. How to add features (the patch recipe)

**For a Claude session that has only this file and the repo link.** The person works on Windows, reviews other repos by hand, and then asks for one patch that adds what they decided to keep. One patch, one batch.

**Session start (always)**

1. `git clone https://github.com/Unavailable4u/minime_book.git && cd minime_book && git log -3 --oneline`. Work from the current default-branch HEAD.
2. Run `python scripts/check_backlog.py --check`. It must pass **before** you change anything. If it does not, stop and say so.
3. Run `python scripts/check_backlog.py --next-id` for the next free ID and `--list` to see what exists. **IDs are never reused**, even for a dropped feature.

**What to ask the person for, per feature** (do not invent any of it)

- **Source**: a repo URL (and the commit or release you read), a web page, a plan section, or the words `my idea`.
- **What it should do** in their words, which product it belongs to (`MiniMe`, `M2C`, `Menux`, `Shared`, `Book`), and any decision they have already made.

**Per feature, do this**

1. **If the source is a repo: clone it and read its `LICENSE` yourself.** Also run `git log --follow --format='%h %cs %s' -- LICENSE` and list the nested `LICENSE` and `NOTICE` files (`git ls-files | grep -i -E 'licen[cs]e|notice'`): OpenMAIC changed licence twice (MIT, AGPL-3.0, MIT) and bundles an LGPL package under `packages/`, which a read of the root file alone would miss. Add or update its row in section 7 (`Reported licence`, `Checked`). Code or text may be copied only if the licence allows it for a paid product; otherwise write `ideas only`. A licence taken from a README or from the earlier plan is `reported`, not `checked`.
2. **Check the current code.** For a MiniMe, M2C or Menux feature, clone `MiniMe`, `grep` for the files you name, and say what already exists. If something similar is built, say so in **Notes.** or do not add the feature (add a row to section 6 instead). Tag what you checked `[V✓]`.
3. **Check this file and the other chapters.** Search the register and section 6 for the same idea, and `grep` the guides in `data/docs/` for it and for their work-package IDs (`MG-*` in Appendix A, `PV-*` in Appendix B, the `C`, `L`, `Q`, `S` items of the M2C build plan, the Menux guide). A duplicate is an error: reference the existing item, or extend the old entry, instead of adding a second one.
4. **Write the entry** with the template below. Keep it under about 30 lines. Say plainly what is a design idea that nobody has run.
5. **Append** a new `## Batch Bnn (YYYY-MM-DD): what this batch added` section **at the end of the file** (next batch number, today's date), with the entries below it in ID order. A status change or a new source row for an old feature does not need a batch: edit it in place and use `--set-status`.
6. Run `python scripts/check_backlog.py --write`, then `--check`, then `python scripts/test_check_backlog.py`. `--write` rebuilds sections 0, 1 and 2 (the table, the counts, the batch list) from your entries. **Put a blank line before every list** (`--check` refuses a list that follows text directly: the book's builder would show it as run-on text).
7. **Rebuild the reader page and the indexes** (needs `pip install markdown==3.11.2`, only for this step): `python scripts/build_backlog_page.py --write`, then `python scripts/build_index.py`, then `python scripts/build_status.py`. Every change to this file, even a status change, needs the first command; `check_backlog.py --check` fails when `doc-upgrade-backlog.html` was built from an older version of the file.
8. Make the patch (it carries the Markdown, the page and the regenerated `data/index/` files):

```bash
git switch -c ub-bNN-short-name
git add -A
git commit -m "UB-BNN: <what this batch adds>" -m "<features and sources, plain words>" -m "Tested: <commands and results>"
git format-patch -1 --stdout > UB-BNN_short-name.patch
```

9. **Prove it applies:** clone fresh, `git am` the patches in order, and run the three commands of step 6 and every command of `.github/workflows/site-check.yml` again there. Apply with `git am` (which commits), not `git apply`: two book tests fail while a chapter page has uncommitted changes.

**The entry template**

````markdown
### UB-nnn: Short feature title (M)

> One line for the register table (140 characters at most, no "|").

**Product** MiniMe · **Source** repo or plan section or "my idea" · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓]

**What.** What it is, in plain words.

**Why.** The problem it solves, and what it costs not to have it.

**Where.** The files and symbols it touches, as found today.

**How.** Numbered steps. Small enough that each step could be one patch.

**Done when.** Checks that someone else could run.

**Notes.** Optional: licence limits, risks, open questions, deadlines. Required when the status is parked or dropped.
````

`Depends` is `—` or feature IDs (`UB-012, UB-013`). `Decision` is `none` or the decision that must be made first. The separator between the fields is a middle dot with a space on each side.

**Rules for every batch**

- Edit only this file, `scripts/check_backlog.py` and its test when the shape itself changes. **Do not touch** the other chapters, the generated `doc-*.html` pages, `data/index/` or `content/nav.json`: those come from the book's own build.
- Do not claim a fact you did not read or run. Anything carried over from another document keeps its original tag, or `[S]`.
- Never put a secret, token or real user data in an entry. Line endings are LF.
- **Another chapter** may be edited only when a finding changes what it says (for example a new caveat in an existing work package). Edit its `.md` and its `doc-*.html` with the same wording, using exact-match replacements that fail when the text is missing, **and recompute the banner** of that page (word count, read time, section count; `scripts/build_backlog_page.py` shows the formulas and reproduces Appendix B's page byte for byte). Run the site checks. Say in the report that the HTML was edited by hand and not produced by the external builder. A feature that is already planned in a chapter is not added here.
- `llms.txt` and `data/summary.md` carry **no counts** of features or batches (the generated tables hold them), so a new batch never makes them stale.
- Do not implement anything. When a feature is accepted and its turn comes, it gets its own patch guide, like the `SX` series did.
- Report with each patch: `Patch` · `Base commit` · `Features added (ID and title)` · `Sources and licences read` · `What already existed in the code` · `Commands run and results` · `Not run or not verified` · `Decisions needed from you`.

**Changing a decision.** Run `python scripts/check_backlog.py --set-status UB-nnn accepted --note "why"`. It edits the entry, adds a row to section 8 and regenerates the tables. Dropping or parking needs a reason.

**The reader page.** Chapters (`doc-*.html`) are normally produced by the book's external builder, which this repository does not contain. For this appendix, `scripts/build_backlog_page.py` does the same job: it converts this file with Python-Markdown (tables, fenced code, table of contents), takes the page frame from an existing chapter page, and writes `doc-upgrade-backlog.html`. Run against Appendix B's source it gives that page byte for byte, which is how its recipe was checked. The two aggregate pages `journey.html` and `tables.html` are not touched: they come from the external builder, so they do not list this appendix until it runs.

## 4. Field vocabulary and rules

**Status**

| Status | Meaning |
| --- | --- |
| `candidate` | Written down. Not decided. Everything starts here. |
| `accepted` | You decided to build it. It waits for its turn. |
| `building` | Patches for it are being written or applied. |
| `done` | Built and applied. Add the patch names to **Notes.** |
| `parked` | Good idea, wrong time, or blocked. **Notes.** says why and what would reopen it. |
| `dropped` | Decided against. **Notes.** says why, so it is not proposed again. |

**Product:** `MiniMe` (the web product and its backend), `M2C` (the coding agent client and its server side), `Menux` (the automation agent), `Shared` (touches more than one of them, or the tooling around them), `Book` (this repository).

**Size** (a rough guess, as in the fix guide): `XS` under an hour, `S` under a day, `M` a few days, `L` one to two weeks, `XL` more. When unsure, take the larger.

**Evidence tags.** `[V✓]` read or run by whoever wrote the entry in the code at the commit named in the intro; `[V]` read in the code by the earlier plan or spec (carried over, not re-checked); `[T]` run by them; `[R]` read in a cloned reference repo; `[W]` taken from a web page; `[README]` README only, not studied; `[GK]` general knowledge, a lead to confirm; `[U]` a design nobody has run; `[S]` carried from an earlier document unchecked.

**Licence rule.** The earlier spec states that the reference repos were not re-read and that licences are unverified. Before any code or text is copied from a source, read its `LICENSE` and record it in section 7. AGPL and non-commercial sources give **ideas only**. The one hard rule: never use `openclaude` or leaked Claude Code source in any form; learn Claude Code's features from its public documentation.

## 5. Where the original upgrade plan went

The "upgrade plan" (21 Nov 2026) and its "verified spec" were split three ways. This table is the map.

| Plan or spec item | Where it went |
| --- | --- |
| Plan S1, spec U1: SSRF guard for web clip, video ingest, datasheets | **Done** in MiniMe as `SX-04` to `SX-08` (`backend/utils/url_guard.py`). Still open: UB-005, UB-006, UB-007 |
| Plan S6, spec U7: MCP client hardening | **Done** as `SX-24` (URL rules), `SX-25` (injection guard), `SX-26` (re-approve on change), `SX-27` (no user token in headers). The M2C side is UB-032 |
| Spec U2: Python bumps (groups A, B, C) | **Done** as `SX-11` to `SX-15`. Pillow is UB-002, wcmatch and e2b are UB-003 |
| Spec U2: audit job, allow-list, Dependabot, Python 3.12, README | **Done** as `SX-09`, `SX-10`, `SX-17`, `SX-02`, `SX-01`. Docker Dependabot is UB-024 |
| Spec U2.4, plan S7.4: blocking promptfoo subset | UB-013 |
| Plan S7: SBOM, digest pins, Lurkr | UB-021, UB-022, UB-023 |
| Plan S2, spec U3: Next.js 14 to 16 | UB-001. The lockfile-only `npm audit fix` is **done** as `SX-16` |
| Plan S3, spec U4: headers and CSP | **Done** as `SX-28` and `SX-29` (report-only). Enforcing is UB-012; the Caddy file and edge limits are UB-004; the book's `vercel.json` is UB-025 |
| Plan S4, spec U6: avatar `innerHTML` | **Done** as `SX-03` |
| Plan S5, spec U5: upload limits and quotas | **Done**: size caps as `SX-20`, `SX-21`, `SX-22`. Open: UB-008, UB-009, UB-010, UB-011 |
| Plan S8, spec U8: pre-audit package for the daemon | UB-020 |
| Plan section 3, spec section 4: test program T3 to T8 | UB-016 (T3), UB-017 (T4), UB-014 (T5), UB-015 (T6), UB-018 (T7), UB-019 (T8) |
| Plan section 4, spec section 5: M2C | UB-028 to UB-045 |
| Plan 5.2, spec 6.1: Menux memory | UB-046 to UB-051 |
| Plan 5.3: browsing | UB-052, UB-053, UB-054 |
| Plan 5.1 desktop control, spec 6.2 | Already in the Menux plan (decision D35, item R05); not a new feature |
| Plan 6.1, spec P1: research claim check | UB-056 |
| Plan 6.2: OpenMAIC patterns | UB-057 to UB-063 |
| Plan 6.3, section 7, spec P2: skills | UB-064 to UB-070 |
| Plan 6.4: build and design | UB-076, UB-077, UB-078 |
| Plan 6.5, spec P3: mechanical engine | UB-071 to UB-074 |
| Plan 6.6, spec P4: cost experiments | UB-075 |
| Plan 6.7: media | UB-079, UB-080 |
| Fix guide section 7, "left for later": Caddy limits, firewall, quotas | UB-004, UB-005, UB-008, UB-009 |
| Fix guide section 7: the book repo | UB-026, UB-027 |

## 6. Considered, not added

| Item | Why it is not a feature | Revisit when |
| --- | --- | --- |
| Plan Appendix A.1, A.2: the sketched SSRF guard | Replaced: the spec found the sketch allowed NAT64 and IPv4-compatible forms; `SX-04` and `SX-05` built the checked version on `urllib3` | never |
| Truncation-poisoning guard (idea from Pi) | Already built: `truncated_arguments` is a refusal message in `backend/codeagent/loop.py` [V✓] | never |
| Environment scrubbing before commands (Gemini CLI) | Already built: `m2c/src/m2c/secrets/env.py`, eight layers including a value scan [V✓] | never |
| Protected paths read-only (Codex) | Already built: the bubblewrap profile makes `.git`, `.m2c` and shell start-up files read-only [V✓ `sandbox/profile.py`]. The list is narrower than sandbox-runtime's and skips names that are absent at start and nested repositories: that is UB-096 | never |
| Exact unique-match edits (Mistral Vibe) | Already built: `edit_file` fails with `string_not_unique` [V✓ `tools/files.py`] | an LLM "edit fixer" only if failure data shows the need |
| Identical-failure stop, step limit, tool-call budget | Already built in `backend/codeagent/loop.py` [V✓]. The extension is UB-036 | — |
| Domain allow-list, folder trust, network proxy blocklist | Already built (`netpolicy.py`, `trust/fingerprint.py`, `netproxy.py`) [V✓ files exist] | — |
| `agent-desktop` for desktop control | Already planned in the Menux plan (D35, R05). Re-read at v1.3.1 (`ce2ddf07`): findings are in UB-108 | R05 records the licence |
| `browser-use` | Study only: the model writes Python in a persistent REPL over CDP, and its own docs say it is not a sandbox: that code can read the secret values and local files [R `repl/session.py` docstring]. Three ideas are taken: UB-048 step 9, UB-092 step 8, UB-086 step 8 | a sandboxed design exists |
| `Agent-Reach` login copying | Avoid the pattern (copies your browser logins into its own profile; it also ships a browser-cookie reader, `runtime/no_browser_cookies/browser_cookie3.py` [R]). Only its capability listing is kept: UB-054, and its private-home idea: UB-112 | never |
| `openclaude`, any leaked Claude Code source | Hard rule: never used in any form | never |
| `nginx` | You use Caddy | never |
| `x64dbg-mcp-server` | Not relevant (a debugger plugin; an example of GUI-as-MCP) | never |
| `OpenMontage`, `openvid` | Licences now read (B18): AGPL-3.0 and PolyForm Noncommercial 1.0.0, so ideas only and no code; details in section 7 and the rows below | the licence changes |
| `academic-research-skills` | CC BY-NC 4.0, read at `2788be4` [R]: ideas only, no code or prompt text. The ideas taken are in UB-056, UB-070, UB-093, UB-123, UB-130 and UB-144 | the author grants commercial terms |
| `ECC` as a whole (328 folders under `skills/` at `4adeee67`) | Root `LICENSE` is MIT, but `skills/osint-investigation` is CC BY-SA 4.0 and some skills credit outside origins: check each file before copying. Single pieces are in UB entries | a piece is needed |
| `BMAD-METHOD` as a whole | MIT, read at `e435a225` (the name is not licensed). The whole method is heavy and the branch read calls itself a preview with breaking changes: single pieces are in UB entries | a stable release is wanted |
| `h5i` | The repo the awesome-list links to is a Rust web framework, not the tool described | the right repo is found |
| `PhreshOS`, `gsd-build` | GitHub organisation pages, not repos. The plan asked which repos you meant | you tell us |
| Plan label "C20 review" and "D18" | Mislabelled: in the M2C plan C20 is "Pull and push client" and review is L05 (UB-045); D18 means different things in the M2C and Menux plans, so quote the document with the ID | — |
| Plan claim "MCP output already passes the injection guard" | Was false when written; `SX-25` made it true | — |
| Plan claim "M2C is mostly planned, not built" | Wrong: about 65 modules are built; see UB-028 to UB-045 for what is really missing | — |
| Rebuilding M2C and Menux in Rust, the conformance vectors, the `minicore-secrets` gate | Already planned in Appendix A (`DM-2`, `DM-3`, `DM-11`, packages `MG-Z*` and `MG-R*`); not a feature here | `MG-Z10` records an outcome |
| Retention scores and hot/warm/cold tiers | Kept as UB-051, status `parked`: the spec says skip until memory volume is measured | prompts get too large |
| Locust, for load tests and as the runner of the `MG-B00` WebSocket harness | Same job as the k6 script you already have (`backend/scripts/minime_loadtest.js`) [S]. Locust is gevent-based and brings flask and pyzmq, so it would need its own environment, and its core has no raw WebSocket user [R]. Not read: `pytest_locust` and the separate aiolocust project | k6 and the Python harness of UB-018 cannot do a scenario |
| promptfoo `code-scan` PR reviewer | It scans PRs through a hosted scanner service, so your diffs would leave your infrastructure [R]. UB-045 covers the need | — |
| promptfoo eval runner, Python providers, `llm-rubric`, provider compare | Already in use: `backend/evals/promptfoo/` and the CI job `promptfoo` [S]. The one gap is UB-013 | — |
| Strix SARIF 2.1.0 export | Only useful if Strix runs in CI; UB-015 is one run on staging [R] | Strix moves into CI |
| Strix coverage ledger with provenance (idea only) | A good concept: it records what was looked at, labelled agent-reported or observed. Only its docstring was read, and it needs a redesign for MiniMe [R] | the first Strix run (UB-015) shows what a coverage record would need |
| Strix risk-classifier gate (labels `deletes_data`, `changes_target`, `disrupts_service`, `safe`) | Already planned as `L07` in the M2C build plan. Take the four labels into `L07`'s labelled-call set. Its own docstring says it guards a careless agent, not a hostile one, so code rules and the sandbox keep the last word, as `L07` and Menux section 6.7 say [R] | `L07` starts |
| Hypothesis `ghostwriter.equivalent` | A technique for work already planned in Appendix A: the differential corpus of `MG-Z04` and `MG-Z10` step 6, which backs `DM-10` (Rust never more permissive than Python). It generates inputs where the vectors freeze them. Calling the Rust side needs a bridge nobody has designed [R] | `MG-Z10` records `PROCEED` (first learn the shape with one test of two Python redaction functions) |
| Hypothesis `extra/lark.py` grammar strategy | A technique for `MG-Z03`: generate shell commands from a small grammar to feed the shell-parsing vectors and the Python-against-Rust comparison. Only its docstring was read; whether a small shell grammar fits is untested [R] | `MG-Z03` starts on shell parsing |
| Codex Guardian and Hermes smart approval, for `L07` | Already planned as `L07` in the M2C build plan; the chapter was not edited. Take into `L07`: Codex's reviewer prompt (`codex-rs/prompts/templates/guardian/policy.md`) has headings for data exfiltration, credential probing, persistent security weakening and destructive actions [R]. Hermes's reviewer (`tools/approval_smart.py`) answers APPROVE, DENY or ESCALATE, strips recognisable shell comments first, wraps the command in `<command>` delimiters, tells the model to ignore instructions inside them, and escalates when it sees manipulation text [R]. A model verdict may only raise a call to "ask", never lower a rule's decision; deny rules and the sandbox keep the last word. Design ideas [U]: run it in observe mode first (UB-039), score it on a labelled call set (the review suggested about 30 per category; the Strix labels are in the row above), and measure how often it escalates a harmless call | `L07` starts |
| Hermes command-obfuscation cases, for `Q07` | Already planned as `Q07`; the chapter was not edited. Hermes flags hidden Unicode variation selectors after letters or digits (`tools/approval_variation_selectors.py`) and masks newlines inside quotes so data lines do not trip rules, while keeping `$(...)` bodies executable (`tools/approval_quoted_newlines.py`) [R]. A grep of `m2c/src/m2c/policy/` finds no variation-selector or zero-width handling [V✓]. Turn each case into a `Q07` row; if one passes the policy, fix `policy/` (`shellparse.py`) | `Q07` starts |
| Gemini subagent contract, for `L02` | Already planned as `L02` (Subagents); the chapter was not edited. Take: a subagent ends by calling a typed `complete_task` tool; separate end states, including `GOAL` and `MAX_TURNS`; a default of 30 turns (`DEFAULT_MAX_TURNS`) and a time limit in minutes [R `agents/types.ts`]. The 1-minute grace period after a limit was carried from the review [S]. Combine with UB-041 (narrowing grants) | `L02` starts |
| Codex rules with reasons and examples, for `C25` | Already planned as `C25` (rule hygiene); the chapter was not edited. Codex's `prefix_rule` has a decision (allow, prompt, forbidden), a `justification` that appears in prompts and refusals (with a suggested alternative for forbidden rules), and `match` and `not_match` example invocations checked when the rules load, like unit tests [R `execpolicy/README.md`]. Add a reason and must-match and must-not-match examples to the TOML rules of `policy/rules.py`, and refuse to load a rule whose examples fail [U] | `C25` starts |
| Hook events and failure rule, for `C13` | Already planned as `C13` (Hooks); the chapter was not edited. Codex's `HookEventName` has 14 events at `06f334a` (the review counted 15): PreToolUse, PermissionRequest, PostToolUse, PreCompact, PostCompact, SessionStart, SessionEnd, UserPromptSubmit, SubagentStart, SubagentStop, Stop, Interrupt, PreModelRequest, PostModelRequest [R]. The plan's list also has PostToolUseFailure and lacks PostCompact, Interrupt and the two model-request events. Take Codex's idea of one JSON schema per event under `protocol/`. For failure, Vibe has a **per-hook** `strict` flag, off by default, which its config model rejects on any hook type outside `STRICT_HOOK_TYPES`; the default timeout is 60 seconds [R `vibe/core/hooks/models.py`]. The review had called five types fail-closed; the code makes that an opt-in. Adopt the shape: only types that can block may be strict, strict is explicit, and a strict hook that fails or times out blocks | `C13` starts |
| Late language-server verdicts, for `L04` | Already planned in `L04` (Verification loop and Stop hooks); the language server is `L08` (Phase 5). Hermes waits briefly after the final answer for diagnostics on the files it edited and feeds them back, at most three notes per turn [R]. Add to the UB-028 gate once `L08` exists | `L08` is built |
| Vibe's Python core with a Rust TUI, for `MG-Z10` | A possible `MG-Z10` outcome; Appendix A was not edited. Vibe's Rust TUI is a thin JSON-RPC client over stdio and never imports Python internals (`docs/adr/0016-rust-cli-delivery-surface.md`) [R], so the safety code stays in Python. `DM-2` argues for Rust partly because the compiler checks the safety code, so this outcome trades that away; you must accept the trade before it is named | the `MG-Z10` criteria are written (Appendix A rule 10: commit them first) |
| Codex proxy-side secret substitution (idea only) | The sandbox sees placeholders and a trusted proxy swaps in the real secret after the destination is authorised (`network-proxy/src/secret_substitution.rs`; the module header was read, the mechanism not traced) [R]. It needs a proxy that opens TLS. M2C's proxy is a CONNECT proxy and bridge (`C11b` in the build plan) and cannot rewrite headers inside TLS, so this is a redesign (XL) with a new certificate authority. sandbox-runtime does the same thing (see the `C15` row below); the feature is UB-092 and its step 7 holds this route | a real case of a secret reaching the sandbox, or a design that adds no local CA |
| Codex and Hermes automatic memory writers (idea only) | Both write memory with no review step (Codex's second-phase agent; Hermes's fork after each turn) [R], which conflicts with UB-048. The two safe parts (redact before extraction; the fork trick with a queue as its only output) are in UB-048 Notes | UB-048 is built |
| Gemini Conseca (idea only) | An LLM writes a least-privilege policy for each task and a second check enforces it. Its tests show it returns ALLOW when disabled or when it finds no user prompt, so it fails open [R `safety/conseca/conseca.test.ts`]. Safe for you only if it can tighten and never loosen, and fails closed | `L07` is built and you want per-task narrowing (see UB-041) |
| Vibe per-hunk checkpoints | `m2c/src/m2c/checkpoints.py` already snapshots whole files before each step and rewinds to a step [S]. Vibe keeps an append-only log of keep and revert decisions, and reverting a hunk drags the hunks built on it [R]. That needs a UI | people ask for per-hunk undo |
| Codex limited network mode (MITM with a process-local CA) | `sandbox/netproxy.py` and `netpolicy.py` already limit hosts [S]. Method-level limits need TLS interception, and a new certificate authority is new attack surface [R `network-proxy/src/mitm.rs`]. sandbox-runtime has the same feature (`tlsTerminate`, experimental): see the `MG-R06` row below and UB-092, step 7 | a POST to an allowed host shows up as an exfiltration finding |
| Vibe import of foreign plugins (Codex, Claude Code, Kimi, OpenCode) | It pulls third-party hooks and MCP configs into your trust boundary [R `core/plugins/_compatibility.py`: format detection read, adapters not]. `C14` only needs `SKILL.md` folders | you want the plugin ecosystem and have a trust design for it |
| Codex V8 code mode | The model writes JavaScript that runs in a sandboxed V8 and calls tools [R `code-mode-runtime/Cargo.toml`]. Heavy dependencies (D14), model-written code, and its own approval design | never for the Python client |
| Codex `apply_patch` | `edit_file` exists (`tools/files.py`); the build plan lists an apply_patch tool at wave 13 or later [S]. Codex matches a patch hunk exactly, then ignoring trailing spaces, then trimmed [R `apply-patch/src/seek_sequence.rs`: file name only]. See the "Exact unique-match edits" row | counts of `string_not_unique` failures show the need |
| Gemini tool-output masking | Already built: `backend/codeagent/context.py` caps large tool results and clears the oldest outputs [V✓ docstring] | never |
| Gemini policy integrity hash and RE2 patterns | Hashing exists in `m2c/src/m2c/trust/fingerprint.py` (sha256) [V✓]. RE2 would add a runtime dependency, which D14 forbids | never |
| Hermes Kanban worker stop guard | It forces a worker on Hermes's own multi-agent board to end with a terminal board call [R]. Nothing in your plans uses such a board | you build a board |
| Crashed required hook means deny, for `C13` | Already planned as `C13` (Hooks); the chapter was not edited. Prismor's `runtime/hook_failclosed.py` turns a crash of an enforcing hook into a deny, because hosts read a nonzero exit other than 2 as "hook errored" and run the tool anyway [R]. It lets read-only tools (Read, Grep, Glob, LS and similar) run so the person can see what broke [R]. Fits the Vibe `strict` row above: a strict hook that crashes, times out or prints bad output denies; a hook that is not strict warns. Add a test that deletes the hook script. The review's open question: `D15` says "other codes warn" [S] | `C13` starts |
| Subagent count and age caps, for `L02` | Already planned as `L02`; the chapter was not edited. Prismor's rule fields `subagent.number` and `subagent.age` (`runtime/delegations.py`) cap how many subagents and how long [R]. Add "at most N subagents per run, each at most this old" to `L02`'s done-when beside Gemini's turn and time limits (row above) | `L02` starts |
| Non-overridable floor, for `C27` | Already planned as `C27`; the chapter was not edited. Prismor's floor rules ignore `enabled: false` in every layer (`runtime/floor_off.py`) [R]. `C27` says a lower layer can never loosen but names no floor. Name a floor list (deny rules and protected paths) that no layer, preset or observe flag (UB-039) can switch off [U] | `C27` starts |
| Compaction rules, for `L03` | Already planned as `L03` (partly built: only the mechanical compaction); the chapter was not edited. The three rules from Pi are written in UB-042 Notes | `L03` starts |
| Tool tags and forbidden combinations, for `C17` | Already planned as `C17` (web tools and taint); the chapter was not edited. In Prismor each tool carries tags, a call that would complete a banned set of tags is blocked using the session history, and a third tag marks arguments that came from untrusted content (`runtime/trifecta.py`) [R]. `C17` has a single `tainted` flag and no code. Rewrite its taint rule as tag sets now, while nothing is built [U] | `C17` starts |
| Rules from history, for `C25` | Already planned as `C25`; the chapter was not edited. Tenuo's `tenuo discover` turns an audit log into rules for each field (`tenuo-python/tenuo/cli.py`) [R]. Offer "tighten this always-allow from what was really run". Never use Tenuo's fallback of an any-value pattern where it has no basis [R] | `C25` starts |
| Resolve what a command will run, for `Q07` | Already planned as `Q07`; the chapter was not edited. Prismor's `runtime/exec_targets.py` expands `bash deploy.sh`, `npm run build`, make targets and Dockerfiles into the lines they run, then applies the normal rules [R]. `shellparse.py` reads the command text only [S]. Add the case to `Q07`: an allow rule for `npm test`, then `package.json` is edited so `test` runs something else. Build the expansion later [U] | `Q07` starts |
| Signed approvals bound to the request, for `MT-T12` | Already planned as `MT-T12`; the Menux guide was not edited. Tenuo signs an Ed25519 message over a domain-tagged preimage with the request hash, a nonce, an expiry and k-of-n approvers (`tenuo-core/src/approval.rs`) [R]. Cross-check the digest fields of `MT-T12`; add a domain-separation tag and put the holder in the hash | `MT-T12` starts |
| Run identity and outcome names, for `MT-N02` | Already planned as `MT-N02`; the Menux guide was not edited. OpenCode derives a run's child-session id from the automation id and the run number, so a retry adopts the same session, and names the outcomes fired, late, skipped, disabled, failed and expired (`packages/schema/src/automation.ts`) [R]. `MT-N02` dedupes by trigger-event id and has a missed-run policy [S]. Add "run id is a function of automation and run number" and the outcome names | `MT-N02` starts |
| Unattended runs cannot manage automations, for `MT-T01` | Already planned as `MT-T01`; the Menux guide was not edited. OpenCode keeps a fixed forbidden list (`automation.create`, `pause`, `resume`, `delete`) that an unattended run never gets a grant for (`packages/core/src/automation/code.ts`) [R]. Menux section 23.1 sends drafts to a review queue and tier `T5` blocks policy changes unattended, but I found no rule for a run that edits automations [S]. Add it to the tier model as a rule with a test | `MT-T01` starts |
| One evaluator and shared vectors, for `MG-Z02` | Already planned in Appendix A; the chapter was not edited. Tenuo keeps its cases in `tests/vectors/*.json` and the Rust core is the only evaluator [R]. Compare that case format with `MG-Z02`'s. It fits the end state, after the migration, better than the side-by-side phase | `MG-Z02` starts |
| Deviation register, for `MG-R12` | Already planned in Appendix A; the chapter was not edited. In OpenCode each intended difference between the TypeScript and Rust programs is one file naming both behaviours and the reason, and an unlisted difference fails the build (`packages/cli-rs/docs/testing.md`; `ls` of `parity/deviations/` shows 136 files) [R]. `DM-10` allows "a reviewed note" but has no file format and no CI rule (`migration_guide.md` line 41) [V✓]. Adopt it before the first Rust port patch: one file per difference (case, Python behaviour, Rust behaviour, reason, reviewer), a second reviewer when the difference makes a safety decision looser (the rule that already governs vectors in that guide), and a CI step that fails on an unlisted difference [U]. If you want it written into Appendix A itself, say so: that page would be edited by hand | before the first Rust port patch |
| Prismor advisory-feed dependency check | It matches manifests against a signed (Ed25519) advisory feed (`runtime/deps.py`, `feed_signature.py`) [R]. The value is Prismor's feed data, and I did not find where it is hosted, so you would need your own data source | you want a dependency feed and have a source |
| Prismor rules drawn from the prompt | At each prompt a model call (a hard-coded Haiku id, `scoped_agent.py`) drafts an allowed-tools list, with a keyword fallback; a code comment says the model path sometimes drops Bash [R]. A model would decide policy and your prompt would be sent out. Your engine is deterministic; keep it so. See also the Conseca row above | never |
| Tenuo `UrlSafe` constraint | `backend/utils/url_guard.py` already resolves the host and connects to the checked address [S]; Tenuo's own docs say its check does not stop DNS rebinding [R] | never |
| Tenuo `Shlex` constraint | One allowed binary plus literal arguments and no `$` [R]. `policy/shellparse.py` is broader [S]. Only a possible "strict script" mode for Menux | Menux wants such a mode |
| Prismor spend and model budgets | Already built: `S01`, `S02`, `S10`, and `BudgetPause` in `loop.py` [S] | never |
| Prismor tool contracts | Tool results relabel the session and calls declare requirements (`runtime/contracts.py`) [R]. Build the `C17` tag sets first (row above), then look again | the `C17` tags exist |
| OpenCode permission layers | Last-match-wins layers, a deny-only layer that nothing undoes, and saved approvals that only settle `ask` (`packages/core/src/permission/policy.ts`) [R]. `policy/rules.py` and `decide.py` run deny, then ask, then allow over the union of layers, which is stronger by construction [S]. Its point about case-insensitive paths is already done at `rules.py` line 534 [S] | never |
| OpenCode and Pi model-written scripts that call tools | OpenCode runs a pure interpreter with no host APIs; Pi runs a QuickJS sandbox [R]. The same decision as the "Codex V8 code mode" row above covers all three. Menux recipes (a closed list of steps) cover the case with no model | never for the Python client |
| Pi crash-safe commits and resume | Pi writes atomic commits before display, resumes unfinished runs, and returns the same submission for the same `requestId` (`packages/durable/src/harness/submissions.ts`, lines 229 to 233) [R]. The M2C plan already holds the same ideas: the device log is the truth, `run.resume`, `call_id` idempotency and a kill-at-each-step test (`m2c_build_plan.md`, lines 121, 548 and 741) [S] | never |
| OpenCode HTTP cassette recorder | `vcrpy==8.3.0` is already in `backend/requirements.txt` and its cassettes live under `backend/tests/manual/` [V✓ pin, S cassettes]. One check worth making: that those cassettes scrub authorisation headers | a cassette is found to hold a token |
| Left out at README level (OpenCode `process-daemon`, Pi `env`, Pi `telemetry`, Pi branch summaries and `/tree` sessions, Prismor macOS Seatbelt sandbox and MCP gateway) | A Rust PTY daemon is more than `C16` needs; SSH remote execution and a vendor-neutral telemetry contract are not relevant; checkpoint rewind covers most of branch summaries; the other two were skipped before [S]. None of them was studied beyond its README. Pi's stance is no per-call approval and isolation instead, the opposite of `C06`, so it is not something to adopt | `L03` is built (branch summaries) |
| OpenCode `deny.toml` allow-list with a named exception per crate | Your plan already has `cargo deny` (`migration_guide.md` line 362) [S]. The one idea worth taking is its shape: a licence allow-list where each exception names the crate and the reason [R]. Licence trap: it allows `opentui-sys` as `MIT AND LGPL-2.1-or-later` because the OpenTUI library it links statically includes LGPL code [R]. Do not copy its TUI crates into a paid product without a licence review | the Rust gate (`MG-Z10`) returns `PROCEED` |
| sandbox-runtime seccomp subset, for `C11` | Already planned as `C11` (the plan calls seccomp optional); the chapter was not edited. Its `namespaces` filter returns EPERM for `unshare` and `clone` with `CLONE_NEWUSER` or `CLONE_NEWNS`, for `setns`, and for the mount family (`mount`, `umount2`, `pivot_root`, `open_tree`, `move_mount`, `fsopen`, `fsconfig`, `fsmount`, `fspick`, `mount_setattr`, `open_tree_attr`). It returns ENOSYS, not EPERM, for `clone3`, so libc falls back to `clone` and thread creation keeps working. Its other filter also blocks `socket(AF_VSOCK)` (a network namespace does not fence VM sockets) and `io_uring_setup`, `io_uring_enter` and `io_uring_register` [R `vendor/seccomp-src/seccomp-unix-block.c`]. Skip its `AF_UNIX` rule: M2C's network bridge connects to a unix socket inside the sandbox [V✓ `profile.py`, step 6b]. The gain is a smaller kernel attack surface, not a known escape, and blocking user namespaces breaks programs that sandbox themselves, such as nested containers and browsers [GK]. Not tested: whether `socket(AF_VSOCK)` works inside M2C's sandbox on a WSL2 machine, and whether your `bwrap` accepts `--seccomp` [U]. Sibling: UB-085 | `C11` starts |
| sandbox-runtime credential masking, for `C15` | Already planned as `C15` and built: `secrets/env.py` strips or denies variables, and a named grant gives the command the real value [V✓]; the chapter was not edited. sandbox-runtime gives the command a placeholder, and a host-side proxy swaps in the real value only on requests to the hosts that credential is for [R `credential-sentinel.ts`, `credential-mask-env.ts`, with tests]. For HTTPS that needs a proxy that opens TLS, which M2C does not have. Kept as step 7 of UB-092 (route B) | `MG-Z10` records `PROCEED` |
| sandbox-runtime TLS termination and request filter, for `MG-R06` | Already planned: `MG-R06` is the Rust `minicore-sandbox` crate; the chapter was not edited. It decrypts HTTPS to filter by method, path and header and refuses ambiguous paths. Its README marks the terminator experimental, and it makes its certificate authority with `node-forge` [R `README.md`, `request-filter.ts`, `mitm-ca.ts`]. M2C's proxy is CONNECT-only and the client may add no Python package [V✓ `m2c/pyproject.toml`]; Python's standard library cannot make certificates [GK]. Build it only as route B of UB-092, in Rust, and only if you accept a local certificate authority | UB-092 step 7 starts |
| sandbox-runtime macOS backend, for `D9` | Already planned and **deferred** as `D9` (a Seatbelt backend later); the chapter was not edited. Its generator is `src/sandbox/macos-sandbox-utils.ts`, 1,725 lines [R]. Use it as a reference when `D9` starts, and write the port in Rust under `MG-R06` if `DM-9` applies | `D9` is un-deferred |
| sandbox-runtime Windows backend (`srt-win`) | `srt-win` is a Rust helper at version 0.0.1 [R `vendor/srt-win-src/Cargo.toml`]; its README calls Windows support alpha and describes an elevation prompt for the install [R]. A native Windows node is `MT-P06`, a research spike only [S]; your M2C already refuses `/mnt/<drive>` and runs under WSL | `MT-P06` is go |
| codebase-memory-mcp installer habits, for `C22` | Already planned as `C22` (`install.sh`, signed releases); the chapter was not edited. Take three habits, not the script: wrap the body in a function so a half-downloaded script does nothing, make the checksum check mandatory, and offer `--skip-config` to leave other tools' config alone [R `install.sh`]. Its release pipeline publishes SLSA provenance, Sigstore signatures and SHA-256 sums [R `SECURITY.md`], which is what `C22` means by signed releases | `C22` starts |
| codebase-memory-mcp context-only hooks, for `D15` and `C13` | Already planned: `C13` (Hooks, not built) and the `D15` contract (exit 0 means no objection, exit 2 blocks, other codes warn); the chapters were not edited. Its `hook-augment` command reads the hook payload on stdin and prints extra context (graph hits for a search, a coverage warning after a read); on any error or timeout it exits 0 with no output, so it can never block a call. The input is capped at 256 KB and the in-process deadline is 2 seconds by default (`CBM_HOOK_DEADLINE_MS`, 50 to 10,000 ms; the 300 ms constant in the file is the old value, issue #858) and is not compiled in on Windows [R `src/cli/hook_augment.c`]. `D15` has no way for a hook to add context. If you add one: treat what a hook adds as untrusted data (frame it with UB-087, and never let it carry a decision), and keep the fail-open rule for hooks that only add context, never for hooks that may block (see the `C13` rows above: a strict hook that crashes denies and one that is not strict warns; a context-only hook is neither, it fails open with no output) [U] | `C13` starts |
| Django deploy preflight (idea only) | `core/checks/security/base.py` is a registry of configuration checks, each with an id, a level and a hint (`security.W001` to `W027`) [R]. The content is Django-specific. MiniMe has per-secret startup checks (`backend/eo/devices.py` raises `NotConfigured` for a missing, short or reused `DEVICE_JWT_SECRET`) and no single preflight [V✓]. Idea: one `scripts/preflight` that lists unsafe settings of your own environment, for example a CSP report URI that is unset. Nobody has designed it [U] | a deploy goes wrong because of a setting |
| sandbox-runtime resolved-address check | Already built, and stricter: `sandbox/netproxy.py` resolves the name once, connects to the resolved address, refuses the whole request if any address is loopback, private or link-local even for an allowed name, and judges IPv4-mapped, NAT64 and 6to4 forms by the address inside [V✓ docstring and `_blocked`]. sandbox-runtime's version drops denied addresses and dials the rest [S] | never |
| codebase-memory-mcp static-embedding semantic search | Per-token int8 vectors embedded in the binary, derived from nomic-embed-code (Apache-2.0, `vendored/nomic/NOTICE`) [R]. `L08` says to add semantic search only if an eval shows a gain, and nothing shows one yet | the UB-031 golden tasks show search misses |
| codebase-memory-mcp team-shared graph artifact | `.codebase-memory/graph.db.zst` is an opt-in compressed snapshot you commit next to the source. Its README warns that git keeps each rewrite as a full new blob, and that one team reached about 6 GB across about 350 commits of that one file [R `README.md`] | never |
| Django `django.tasks` | Its own docs say it provides no worker to run tasks, so execution needs a backend and a service you supply [R `docs/topics/tasks.txt`]. It cannot keep a job alive after a closed tab (UB-057), and MiniMe is not a Django app | never |
| Django hostile-URL test tables | `tests/utils_tests/test_http.py` tests redirect-target checks, a problem MiniMe does not have. `backend/tests/unit/test_url_guard.py` already has rows for backslash and `@`, user names, odd IP spellings and mapped IPv6 [V✓] | MiniMe takes a redirect target from user input |
| Argus CSP deep analyzer | A 199-line crawler that scores a site's CSP, with `verify=False` in two places and three bare `except:` [R `argus/modules/csp_deep_analyzer.py`]. UB-012 needs reports from real browsers, not a score | never |
| Argus recon modules | A reconnaissance toolkit: 181 tracked Python files, 10 commits, no tests. Its installer must run as root and removes its install directory with `rm -rf`; it pins `rich>=13,<14` against M2C's `rich==15.0.0` [R]. Sending targets to about 20 outside services is carried from the review [S]. See UB-035 for why it is not the tool that entry wants | never |
| Cordum hook outage rule, for `C13` | Already planned as `C13` (Hooks, not built); the chapter was not edited. The row "Crashed required hook means deny" above holds Prismor's rule. Cordum's Claude hook adds the mode: when its policy service is down a call is allowed in observe mode, and a risky tool call is denied in enforce mode [R `core/edge/claude/fail_modes_test.go`: the first test read, the second by its name]. Tie it to UB-039: the outage rule follows the rule's mode, so an observe rule never blocks on an outage and an enforce rule never opens. Ideas only: BUSL-1.1 | `C13` starts |
| Policy dry run, for `C25` | Already planned as `C25`; the chapter was not edited. Preloop's `services/policy_simulation.py` runs a call through the same decision code with no side effects [R: module header]. M2C has no such command [V✓: no match for `policy test`, `simulate` or `dry-run` in `m2c/src/m2c`]. Add to `C25`: `m2c policy test <tool> <args>` prints allow, ask or deny and which rule decided; the same function can check `C25`'s example lines when rules load [U] | `C25` starts |
| Approval record fields, for `MT-T12` and Menux section 6.4 | Already planned as `MT-T12`; the Menux guide was not edited. The Tenuo row above covers the request hash, nonce and expiry. Cordum's approval record also holds a policy snapshot, a consumed time and an invalidated state, besides action hash, input hash and expiry (`core/edge/approval.go`) [R: the struct only; I did not trace how they are enforced]. Section 6.4 of the Menux guide names an approval ID, a nonce and an expiry and no policy version [read in the guide]. Add: bind the approval to the policy version so a rule change cancels pending ones, make it single-use, and keep invalidated distinct from expired. Ideas only: BUSL-1.1 | `MT-T12` starts |
| Panic and pending approvals, for Menux section 6.5 | Preloop's kill switch has scopes (gateway, tools, flows); while it is on, pending approvals are frozen and not auto-denied, a stop is recorded for running work, and its docstring says effects already in flight cannot be undone [R `services/kill_switch.py`]. Section 6.5 says Panic cancels active runs and blocks connector actions and is silent on approvals waiting at that moment [read in the guide]. Add: Panic freezes pending approvals (timers stop, requests stay visible); on resume each is re-checked for expiry and policy version (row above); the screen says what could not be undone [U] | Menux section 6.5 is built |
| Approval park, for Menux section 10.3 | Preloop's `services/approval_park.py`: after a short wait the run writes a park request, stops and holds no resources; a decision or expiry claims the parked row exactly once and starts a resume turn that names the request and repeats the question [R docstring]. Menux runs on the person's own machine, so freeing a container is not the point. What carries over: a run that waits on an approval is stopped and resumed from its event log instead of kept in memory, so a restart does not lose it [U]. Read what section 10.3 says about a waiting run before adding anything | Menux approvals work starts |
| Orca Linux AT-SPI bridge, for Menux section 27.2 | `native/computer-use-linux/runtime.py` (MIT, read at `5174b9bd`) is a 2,702-line Python bridge: one JSON operation in, one JSON result out, run in the person's desktop session. Its tools are list_apps, get_app_state, click, scroll, drag, type_text, press_key and set_value; drag is not offered on Wayland; a call that would take the foreground is refused (`refuse_foreground_effect`) [R: tool names and the refusal read, function bodies not]. Test files sit beside it. Section 27.2 of the Menux guide plans your own AT-SPI reader as the Linux fallback [read in the guide]. Use this as a reference or a sidecar to start from. It needs PyGObject, it has no sandbox, and what it returns is untrusted data | Menux's Linux control backend starts |
| Pinned vector files, for `MG-Z02` | Already planned in Appendix A; the chapter was not edited. Caura computes one RFC 8785 hash in Python and in Go from one shared vectors file, and each test suite pins that file's sha256, so a copy that drifts fails [R `common/governance/ruleset_hash.py` docstring]. Add to `MG-Z02`: a small manifest of sha256 per vector file, checked by the Python runner and the Rust runner. The Tenuo row above covers the file format; this covers drift | `MG-Z02` starts |
| open-code-review failure streak and argument repair | Already built: `loop.py` has the identical-failure stop and the `truncated_arguments` refusal [V✓]; UB-036 extends them. Its escalation after repeated tool failures and its repair of stringified comment arrays are in `internal/reviewtask/tool_failure_streak.go` and `internal/tool/comment_args_repair.go` [R: headers] | never |
| open-code-review file grouping, plan-then-review, delegate mode | Grouping asks a model to group up to 10 changed files per call from file metadata only, with a per-file fallback (`internal/agent/grouping.go`) [R]; it helps only reviews of many files. Plan-then-review adds a model call, and its benefit is not measured here (the vendor numbers are README level: UB-045). Delegate mode hands a review spec to a host agent [R: package header]; M2C is itself the agent | UB-045 is slow on diffs of 10 or more files |
| open-code-review sign-in with a ChatGPT subscription | `internal/chatgptauth` signs the tool in through OAuth against a consumer subscription [R: file read]. The account terms are a risk and it is not an API login. Mixdog does the same for several vendors, and its README warns that some can restrict accounts [README]. Do not copy | never |
| Cordum audit chain, signed policy, classifier | Cordum is BUSL-1.1 (ideas only). Its audit stream is a per-tenant Redis stream with an HMAC chain (`core/audit/chain.go` header) [R]; UB-046's local chain covers the idea. Ed25519-signed policy bundles (`core/policysign`): `C27`'s root-owned file is the guard on one machine. Its classifier gives deterministic labels and treats client-supplied risk tags as not authoritative (`core/edge/classifier.go` header) [R]: that is `L07`, and the engine already lets a client raise a call's risk and never lower it [V✓ `policy/modes.py`] | never |
| Preloop asynchronous audit-chain sealer | Rows are sealed by a background job, so chaining does not serialise the request path (`services/audit_chain.py` docstring) [R]. UB-046's store has one writer on one machine | the server needs tamper-evident audit |
| Preloop and Cordum, left out at README level | Nothing read in code: Preloop private runners over an outbound WebSocket, fleet map, evidence packs and the `cra` folder, flow presets, gateway budgets (file names only); Cordum's MCP upstream checks against DNS tricks (test file names only) and compliance exports | someone reads the code |
| Caura contradiction check that supersedes memories | After a write, an LLM judge may mark an older memory superseded (`core-api/src/core_api/services/contradiction_detector.py` docstring) [R]. For Menux that lets a wrong or poisoned memory replace a true one without the person, against UB-048 where only a user action promotes | never |
| Caura memory items, README level | Not studied in code: superseded memories ranked just below their replacement, entity name resolution, crystallisation of near-duplicates, per-agent retrieval tuning, and the benchmark figures in its own `EVIDENCE.md`. VERIFY FIRST: read the ranking code in `core-api` for the superseded rule before touching UB-047 | UB-047 retrieval is being built |
| Mixdog computer-use policy and wait-for-user, docs only | Code not opened: an immutable start-up policy that only narrows, window authorisation bound to the window id and process id with an expiry, and after a pause for the person a fresh capture with no replay of queued input (`docs/computer-use-execution-policy.md`, `docs/computer-use-user-wait.md`) [README]. They line up with Menux sections 22 and 19. VERIFY FIRST: confirm in `native/mixdog-computer` that expiry and recapture are enforced in code | Menux section 22 or 19 work starts |
| Mixdog WebRTC end-to-end channel | `docs/remote-transport.md` describes a direct phone-to-PC channel, a relay for pairing and fallback, and a handshake proof that covers every offered capability so a downgrade fails [README: the head of one docs file]. Compare it with the Menux mesh design (sections 29 to 31) before the design is frozen. VERIFY FIRST: read its end-to-end code | the mesh design is reviewed |
| Mixdog context-efficiency layers | `docs/context-efficiency.md` lists a read cache checked by file size and modified time, a 30-second scoped cache and short references to repeated calls [README]. `context.py` caps and clears [V✓]; I did not look for a read cache elsewhere. VERIFY FIRST: read its read-state code for how stale entries are dropped, then test the gain with UB-075's replay | UB-075 traces show repeated reads |
| Mixdog reasoning-effort judge | Written into UB-075 as a variant to test (B07), not a feature: the figures are docs level, it conflicts with D14 on M2C, and the licence of its weights is unchecked | UB-075's table shows routing pays |
| Orca, left out at README level | Bots in Slack, Linear and GitHub, a chat-to-terminal handoff, a cloud VM per worktree, the OSC 7501 agent-status protocol, and coordinator and worker gates (only `gate-handlers.ts` opened) | Menux channels work starts |
| MemoSync Automatic mode | Safe changes apply on their own with a Revert, and an Auto evolution setting exists [R `evolution.ts` comment; README]. It promotes without review, against UB-048 and the automatic memory writers recorded above | never, unless UB-048 is built and you want an opt-in |
| MemoSync cross-project transfer | Two model stages (turn a memory into a rule, then rewrite it for the target project) for a rare case [R `transfer.ts` header]. M2C keys its memory per project [V✓ `memory.py`] | you keep memory in three or more projects |
| agentmemory retention tiers | Kept as UB-051, parked: the constants are untuned defaults [R `retention.ts:24-29`] | memory volume makes prompts too big |
| Mnemosyne veracity weights | A weight is not a gate: "unknown" (0.8) outranks tool (0.5) and imported (0.6) [R `core/veracity_consolidation.py:124`]. Its docstring says confidence is 1-0.7^n, the code adds (1-old)*weight*0.3 [R `:469-486`]. UB-048's untrusted-until-promoted rule is stronger | never |
| Mnemosyne SHMR harmonizer | A model rewrites clusters of memories into beliefs and writes them with no review [R `core/shmr.py`]. Same objection as the automatic memory writers recorded above | never |
| Mnemosyne polyphonic recall and binary vectors | Fixed voice weights 0.35, 0.25, 0.25, 0.15 although the docstring says learned [R `core/polyphonic_recall.py:130`]; binary vectors contradict `D9` (no embeddings). Its README benchmarks are version-labelled and one claim was withdrawn [README] | UB-047's own Q&A set shows FTS5 is not enough |
| Memory sync between devices: Mnemosyne's encrypted event log, mempalace's hybrid logical clock, claude-mem's `synced_at` outbox | Menux memory stays on the device (Menux guide §2.1). Mnemosyne uses Fernet (AES-128-CBC) [R `core/sync.py:150-216`], not the audited AEAD crates Appendix A §8 wants. The clock [R `hlc.py` docstring] and the outbox [R `CloudSync.ts` header] only matter once memory syncs; claude-mem's outbox feeds a hosted hub | you decide to sync memory between devices |
| Mnemosyne canonical single-slot facts | Already built as fixed slots in `backend/eo/workspace_facts.py` [V✓ docstring] | never |
| Graphiti search recipes, communities, GLiNER2 local NER, concurrent ingestion | Each needs a graph database or a 205 to 340 million parameter model [R `search_config.py`, `community_operations.py`, `llm_client/gliner2_client.py`, `ingestion/scheduler.py`]. MiniMe has Upstash Vector and `eo/semantic_cache.py`, and no second retriever to fuse | a second retriever exists, or ingest volume is measured |
| agentmemory capture spool and delete sweep | The spool covers a hook-to-server outage [R `capture/spool.ts`]; M2C stores events locally first and resumes by `seq` (`C02`, `Q09`). The delete sweep exists because its store has no transactions [R `functions/governance.ts:44-97`]; SQLite has | never |
| mempalace writer lease | M2C's store already uses WAL, a busy timeout and `BEGIN IMMEDIATE` [V✓ `m2c/src/m2c/store/db.py` docstring] | a writer that is not SQLite appears |
| mempalace layers, verbatim storage and decay math | M2C's memory index with topic files and UB-042's lossless log cover it [V✓]. Its decay module is not called by anything yet, per its own docstring [R `dynamics.py`]. Its benchmark file says the 100% LongMemEval result was tuned on three failing answers and the held-out figure is 98.4% [R `benchmarks/BENCHMARKS.md`] | never |
| claude-mem tree-sitter file outlines | Needs a downloaded tree-sitter command-line binary, against `D14` [R `smart-file-read/` listing; the parser was not studied] | `D14` changes |
| claude-mem `cowork/` plugin, hosted sync hub and iMessage observer | `cowork/.claude-plugin/plugin.json` says PolyForm-Noncommercial, so ideas only; the plugin streams fragments to a hosted service [R]. Never run | never |
| crawl4ai query-focused page filter (BM25) | Idea only. It keeps the page chunks that score against a query [R `crawl4ai/content_filter_strategy.py`: class and `rank_bm25` import]. The MiniMe clip keeps main text only [V✓ `backend/agents/web_clipper.py:57`]. Not worth importing a crawler for | an "ask about this clip" feature needs page-level filtering |
| crawl4ai adaptive stop | Idea only. It stops when coverage, consistency and saturation pass thresholds (defaults 0.7, 0.1 and 0.8) [R `adaptive_crawler.py:157-169, 278-311`]. The defaults are untuned, and UB-056 checks claims, not when to stop | the UB-075 cost experiments exist and research cost is a problem |
| crawl4ai deep crawl, URL seeder, cache validator and CosineStrategy | Not wanted: MiniMe clips single URLs, each of these adds fetch surface (UB-007 step 4), and CosineStrategy needs torch, against `D9` [R file names, headers and `SECURITY.md`; the code of these was not studied] | never |
| crawl4ai Docker server and MCP bridge | Never run. Its advisory table has about nine critical entries from 0.8.0 to 0.9.0, including unauthenticated code execution, and auth was off by default until 0.9.0 [R `SECURITY.md`] | never |
| webcmd SSRF-safe fetch proxy | Already built: `backend/utils/url_guard.py` and `m2c/src/m2c/sandbox/netproxy.py` [V✓]. webcmd resolves once, rejects when any address is unsafe and dials the resolved address: the same rule [R `src/fetch/safe-proxy.ts`] | never |
| webcmd sandboxed program runner | The model sends one JavaScript program that runs in QuickJS (128 MiB and 30 s by default) and drives Playwright [R `src/browser/run/quickjs-host.ts`, `run/types.ts`]. The same decision as the "Codex V8 code mode" row covers it | never for the Python client |
| webcmd stealth, humanizer and CloakBrowser | Never. It patches `navigator.webdriver`, adds curved mouse paths and typing delays, and depends on a stealth Chromium build [R `src/browser/stealth.ts` and `humanizer/index.ts` headers, `package.json`]. It evades site bot checks: a terms-of-service and reputation risk, and the wrong posture for approved actions | never |
| webcmd hosted seed memory | Never. A first visit to a new site fetches memory text from `api.webcmd.dev`, which tells the vendor the domain and puts vendor text into the model's context: the UB-048 poisoning path [R `src/site-memory/seed-client.ts`, `PRIVACY.md`] | never |
| webcmd YAML pipeline adapters | Menux recipes (a closed list of steps, see the row above) cover it. Its six step kinds add no compile step [R `src/pipeline/executor.ts` and step file names] | never |
| webcmd network capture and tap | Idea only. It caches captured requests for 24 hours, and `tap` calls a page's own store action to reach the JSON API behind the page [R `src/browser/network-cache.ts`, `src/pipeline/steps/tap.ts` header]. Replaying that with logged-in cookies is a T4 action and needs its own tier design | the Menux browser exists and a site needs it |
| webcmd session lease | Menux's interaction lease (guide section 37) covers the idea. webcmd's lease expires after 45 seconds without activity [R `src/session-lease.ts`] | the lease design is written |
| agent-desktop MCP mode | Not taken. Its MCP tools are generated from the CLI's command tree [R `src/mcp/catalog.rs`]; Menux calls the CLI behind `ControlBackend` (`MX9`) | MCP becomes the transport |
| agent-desktop guides compiled into the binary | Idea only. `skills get` prints guides embedded with `include_str!`, so they always match the installed version [R `crates/core/src/commands/skills.rs`]. Menux could ship its guide for each backend the same way | `ControlBackend` is built |
| agent-desktop macOS VM sandbox | Already planned as optional in the guide section 34.2 [V✓]. Not read in the code [README] | Linux desktop control works first |
| browser-use domain guard | Already covered: `utils/url_guard.py` handles IDNA, numeric and hex hosts [V✓ lines 195 and 233] and `sandbox/netpolicy.py` limits hosts. Its own docs call the guard "for an aligned model, not a sandbox" [R `domains.py` docstring] | never |
| browser-use telemetry and update check | Never run as it is. Telemetry is on by default (`ANONYMIZED_TELEMETRY` defaults to true) and posts run data to a PostHog host with a built-in key; the update check calls `pypi.org` [R `config.py:49-51`, `telemetry/service.py`, `update_check.py`] | never |
| browser-use success verdict | The same idea as UB-028 and UB-043. Only the lessons and the injection flag are new, and they are in UB-048 step 9 [R `agent/judge.py`] | never |
| Agent-Reach platform channels | Not taken. It wraps third-party scrapers for X, Reddit, Xiaohongshu and others, installs them on the machine without an admin prompt, and can copy logins from the real home [R `channels/`, `runtime/manage.py`, `runtime/sessions.py`]. Never run `agent-reach add` here | never |
| Verification gate contract, for `L04` | Already planned as `L04`; the chapter was not edited. Four rules from the B10 review are written into UB-028 steps 6 to 9: receipts written by the loop (Ouroboros `verify.py` [R]), the project's test command before any model reviewer (zeroshot, docs only [README]), fixed verdicts with a loop-owned retry cap (zeroshot [R]) and no edits to the file that verifies (OpenHands `AGENTS.md` [R]). `L04` takes them from UB-028 | `L04` starts |
| Resume and transport tests, for `Q09` | Already planned as `Q09`; the chapter was not edited. Two cases to add, from UNCUT [R `internal/harness/run.go`, `bench/proof.py`]. First, after a rejected or aborted step the stored log holds no tool call without a result: UNCUT validates a reply and only then appends it, and its changelog records the old behaviour as a bug [S]. Second, a large file and a large command output reach a fake server byte for byte, with every deliberate truncation marked in the text, so intentional and accidental truncation can be told apart; M2C truncates tool results by design, so the case must name each cap it expects. UNCUT's own byte counts are from one Windows run and were not reproduced [S] | `Q09` starts |
| Child-launch rules, for `C19` | Already planned as `C19` (worktrees, wave 13 or later) and `L02`; the chapter was not edited. OpenHands's `launch_child_conversation` tool text makes a worktree the default isolation, makes a shared checkout an explicit opt-in marked conflict-prone, and tells the parent that the child cannot see its history, so it must write a full brief [R `src/api/launch-child-conversation-client-tool.ts`, `src/services/child-conversation-launch.ts`]. Take those three rules into the `C19` tool description. No worktree code exists in `m2c/src` or `backend/codeagent` today [V✓ grep] | `C19` starts |
| Provenance rule for the risk gate, for `L07` | Already planned as `L07`; the chapter was not edited. From Ouroboros `safety.py` and `prompts/SAFETY.md` [R]: only text marked as the owner's counts as consent, while task briefs, notes and tool output give none; and a host-owned policy table outranks a tool's own claim about itself, with a test that fails if a declaration wins. **Do not take** its default of SAFE when the check cannot decide (fail-open), its four runtime modes, or the mode in which every gate is only advisory: they conflict with the rule above that a model verdict may only raise a call to "ask". UB-095 already asks for a crash test of every guard; the fail-open default is the kind of thing that test is meant to catch |  `L07` starts |
| OpenHands confirmation modes and LLM-predicted risk (client side only) | Only the client was read: it sets a confirmation policy per conversation (never, always, or confirm above a risk threshold) and picks an analyser (LLM, pattern or policy-rail) [R `src/api/agent-server-adapter.ts` lines 833 to 870]. The analysers live in a repo that was not read, so nothing is claimed about how they work. The Ouroboros gate in the row above was read in code and fits `L07` better | someone reads OpenHands's `software-agent-sdk` analysers and they add something the `L07` design lacks |
| OpenHands untrusted-manifest admission | Its automation templates are checked on the host before anything shows: a bad entry id, markup in text, an unknown placeholder or an unsafe command or path rejects the whole manifest and never part of it, and a capability the deployment cannot report is "unknown", not "no" [R `src/manifests/manifest-validation.ts`, `manifest-capabilities.ts`]. TypeScript and tied to its own schema, so only the two rules carry over | Menux templates or skills (guide 4.1 and 9.4) can be imported from outside |
| OpenHands UI-hosted tools with a replay ledger | The page registers tools; the agent's call is acknowledged at once, the result comes back later as a message, and a local ledger stops a replayed call from repeating an action that is unsafe to repeat after a reconnect [R `src/api/canvas-ui-client-tool.ts`, `src/utils/claim-client-tool-call.ts`]. It needs a protocol design of its own; the secret form (UB-113) is the one case needed now | you add tools that the web page or the TUI runs, or remote approvals (`X04`) need replay protection |
| Ouroboros plan council | `plan_task` keeps a revisioned plan and sends it to named independent reviewers; only the reviewer who raised an objection may withdraw it [R `ouroboros/tools/plan_review.py`, docstring]. The raiser-owns-the-objection rule went into UB-043 step 4; the rest is a paid multi-model process that does not fit | UB-043 starts |
| nightshift per-task cooldown and scored selection | Tasks are filtered (enabled, fits the budget, not assigned, not on cooldown) and scored by priority, days since the last run and whether `CLAUDE.md` or `AGENTS.md` mention them [R `internal/tasks/selector.go`, `internal/state/state.go`]. Its catalogue is a fixed list of maintenance chores; Menux automations are written by the user, so no catalogue is needed. The Menux guide has no minimum interval between runs of one automation [V✓ grep for cooldown]: add that one field if a queue ever outgrows its budget | Menux has more pending runs than its budget can serve |
| nightshift PR metadata footer and git trailers | A machine-readable block in the PR body (task id, provider, score, cost tier, iterations, duration) and a `Nightshift-Task` trailer on commits [R `internal/orchestrator/orchestrator.go`, `buildMetadataBlock` [V✓]]. Useful for audit once M2C or Menux opens pull requests or commits as an agent; no plan item does that yet | M2C or Menux opens PRs or commits on the person's behalf |
| Skip-permission defaults when delegating to other agent CLIs | nightshift's agent constructors, its init template and its README default to Claude's `--dangerously-skip-permissions` and Codex's bypass flag [V✓ `internal/agents/claude.go`, `codex.go`]; zeroshot adds the Codex bypass flag when no permission policy is set [V✓ `zeroshot/src/harnesses/adapters/core/codex/permissions.rs`]. Do not copy the pattern. Menux delegates coding only to the M2C CLI (override O7 of the Menux guide), which keeps M2C's policy and sandbox | Menux is asked to drive a third-party agent CLI |
| nightshift subscription-quota calibration | It infers a weekly token cap from the percentage a vendor's CLI shows (screen-scraped in tmux) and the locally counted tokens, filtering outliers and rating confidence [R `internal/calibrator/calibrator.go`]. MiniMe knows its own pool, so it does not need this, and the scraping is brittle | Menux or M2C is asked to drive a user's own Claude or Codex subscription |
| nightshift plan, implement and review loop | Up to three rounds with the review fed back into the plan; when the review reply is not valid JSON it falls back to counting words such as "passed" and "bug", which can flip a verdict [R `internal/orchestrator/orchestrator.go`]. UB-028, UB-043 and `L06` are stronger. Its commit step is a no-op and one provider's `Execute` is a TODO [R] | never |
| UNCUT crash-safe log, symlink and junction containment, process-group kill | Already built and stronger: `m2c/src/m2c/store/events.py` with `tests/test_store_crash.py`, fd-based path checks in `m2c/src/m2c/tools/paths.py`, and `killpg` in `tools/shell.py` [V✓ listings]. UNCUT's containment works on path strings and is open to races; it also covers Windows junctions, which M2C does not target [R `internal/harness/tools.go`] | M2C gains native Windows support |
| UNCUT lossless, never compact | A stance more than a mechanism: it sends the whole history on every call and fails on overflow [R `run.go`]. UB-042 already takes its one useful idea, the lossless log | never |
| zeroshot fresh session per node | A fresh provider session and private home per node [R `zeroshot/src/native_v2_runner.rs`]. M2C owns its loop, so a fresh context costs nothing; what matters is that the verifier shares the workspace, which UB-043 step 3 handles | never |
| Ouroboros restorable compaction and duplicate memory check | Compaction writes an exact private checkpoint first and the model writes the capsule [R `ouroboros/context_compaction.py`, docstring]; UB-042 already keeps a lossless log. The duplicate check went into UB-048 Notes | never |
| OpenHands multi-backend control plane and ACP client | One UI drives local, cloud and third-party agents through ACP [R `src/api/backend-registry/*`, `docs/ACP_AGENTS.md`]. Your ACP item (`C18`) is the opposite direction: editors drive M2C. It is in no plan | M2C is meant to wrap other agents |
| Ouroboros crash-safe self-change adoption | The agent edits itself in a worktree and a helper swaps files at restart [R `ouroboros/body_candidate.py`, `body_switch.py`]. You are not building a self-modifying agent | never |
| README-level items from the B10 review | An OpenHands project board with an attention state per conversation; zeroshot peer networks, provider-failure classification (`ErrorBucket` in `backend/codeagent/loop.py` already covers API calls [V✓]), the generated-protocol drift check (already `MG-Z08`) and restic workspace snapshots; the Ouroboros cancel-intent outbox; UNCUT's startup benchmark method. Each was read in docs or types only, or is not needed | a reason to need one appears |
| hyperresearch independence audit (canonical URL, MinHash at 0.7, wire markers) | Partly built: `agents/source_quality_flagger.py` flags near-duplicate abstracts with embeddings, and the `consensus_meter` role (`eo/registry.py`) is told to down-weight them [V✓]. hyperresearch's audit is for syndicated web articles [R `core/independence.py`]; MiniMe's research sources are abstracts | web research (`web_researcher.py`) becomes the main source |
| hyperresearch stop-gate | Already planned as UB-028. It blocks a stop at most once (`stop_hook_active`) and fails open so a broken gate cannot wedge the agent [R `cli/run_cmd.py`]; UB-028's "once or twice" covers it | never |
| hyperresearch run manifest and resume | M2C resume and crash tests are planned (`Q09`) and the server keeps run records (`backend/codeagent/runs.py`) [V✓ file exists]. Its manifest is a file-based command-line design with a spend ceiling [R `core/runs.py`] | never |
| hyperresearch `safe_http.py` | Replaced by the stricter `backend/utils/url_guard.py` (SX-05: connects to the checked address, redirects followed by hand) [V✓]. Its own docstring admits a DNS-rebinding window [R `web/safe_http.py`] | never |
| hyperresearch tool-locked patcher and `patch-surgery` lint | A Claude Code agent file that allows only Read and Edit [R `core/hooks.py`]; a FastAPI pipeline has no equivalent. UB-056 flags and does not rewrite | UB-056 gains an automatic fixer |
| hyperresearch 16-step research pipeline (critics, triple draft, 250+ sources) | A harness of prompts for Claude Code or Codex [R step file names]. Far from the cost target of UB-009; its cost was not measured. Its README benchmark rank is about the hosted product and was not checked | a priced deep-research tier exists |
| hyperresearch extra scholarly sources: CORE, DOAB, RePEc, ClinicalTrials.gov, SEC EDGAR, FRED | Provider file names read, code not read [R `scholar/providers/`]. MiniMe has Semantic Scholar, arXiv, CrossRef and OpenAlex [V✓]; filings and trial data are off-topic for study | users ask for filings or trial data |
| hyperresearch `instruction-coverage` lint | A shallow text-presence check, by its own code comment [R `cli/lint.py`] | never |
| blender-skills pack | Dropped as UB-055: generic checklists, and it needs a BlenderMCP that runs unsandboxed Python [R] | a real Blender workflow is named |
| OpenMAIC PBL v3 runtime code | Ideas only (UB-058): it needs its agent runtime, a hosted code sandbox, PostgreSQL progress and React 19, and ships only hand-made projects [R `lib/pbl/v3/README.md`] | never |
| OpenMAIC `mathml2omml` package and its PPTX maths path | LGPL-3.0-or-later [R `packages/mathml2omml`], imported by `lib/export/latex-to-omml.ts` [R]. Never copy or link it into the paid product without a licence review | never |
| OpenMAIC browser-side exporter (PPTX, standalone HTML, ZIP) | TypeScript in the browser, tied to its scene model [R `lib/export/`]. MiniMe exports on the server in Python and already has a PPTX writer [V✓ `agents/exporter.py`]. Only the single-file HTML idea is kept (UB-061) | never |
| ponytail status band and board (cost, reuse rate, tests passed) | M2C's status line (item C09) already plans mode, model class, tainted flag, context and credits. A reuse rate needs code-diff analysis; ponytail keeps its data local [R] | UB-125 shows the prompt helps |
| ponytail `/ponytail-debt` (a ledger of `shortcut:` comments) | Needs a convention first. UB-045 already treats a `shortcut:` comment that names its limit as a decision, which is enough for now [R] | UB-125 is adopted |
| ponytail benchmark harness (`benchmarks/agentic/run.py`) | Do not run it: it starts agents with `--permission-mode bypassPermissions` and executes the code they write [R, run.py line 321]. The method is taken (UB-031, UB-064, UB-093) | never |
| anthropics/skills `skill-creator` description optimiser (`run_loop.py`) | The runner needs the `claude -p` command line and writes into `.claude/commands/` [R]; it needs the loader (UB-029) and over ten skills first | UB-029 is built and there are over ten skills |
| anthropics/skills OOXML validators and schemas (docx, pptx, xlsx) | You write files with python-pptx and python-docx; the validators target hand-edited XML, and the bundled schemas are not in that repo's notices file [R] | you edit OOXML by hand |
| anthropics/skills `claude-api` reference | Its model table is cached 2026-10-06 and it says to always use Opus, against PD-1; your guide was checked 2026-11-18 [R]. One finding is kept as UB-134 | never as copy |
| anthropics/skills `webapp-testing`, `academy-guide` | `with_server.py` is a thin `shell=True` wrapper [R], and UB-116 already plans Playwright tests against a scripted fake model; `academy-guide` is a guide to Claude products only [R] | never |
| anthropics/skills `doc-coauthoring` reader test | No licence file, so ideas only [R]. The idea: a fresh-context model answers predicted reader questions and checks a draft for ambiguity; useful as a check on `prd_writer` output | you want a PRD check; write your own prompt |
| marketingskills `marketing-council` | It simulates twelve real, mostly living people [R]; keep only the idea of disagreeing framework lenses, not named people | you add a Plan-tab panel |
| marketingskills `competitor-profiling` dated snapshots | Needs paid scraping and SEO APIs [R]; the layout (raw pulls under a dated folder, then a profile) fits Menux's site-change template | the Menux templates are built |
| marketingskills `tools/clis` (67 Node command-line tools) | Node, keys from the environment, some send email or write data [R]; conflicts with Menux's local vault (O1) | never |
| scientific-agent-skills `statistical-power`, `experimental-design` | `statistical-power` needs `statsmodels`, which is not in your requirements [R]; UB-128 covers the A/B case | users ask for power analysis beyond A/B tests |
| mattpocock/skills `wayfinder`, `triage`, `research` | `wayfinder` and `triage` need an issue tracker (`triage` judged by its description only); `research` duplicates `web_researcher` and UB-056 [R] | never |
| Sub-agent depth guard (mattpocock/skills `.out-of-scope/subagent-recursion.md`) | Its position is that the harness must cap depth. Already designed: the M2C build plan's L02 says subagents get no further spawning [V✓] | never |
| OpenViking and ZizkaDB (code and text) | Their licences were read at B13: AGPL-3.0 for OpenViking (`LICENSE`, `pyproject.toml`) and for ZizkaDB's `core/`, `dashboard/`, `sdk/` and `integrations/` (`NOTICE`). Ideas only: no code and no wording is copied, and every entry that uses them says "idea only" | the owners offer another licence |
| Zep repo tooling: alias canonicaliser, chunk contextualiser, ingest guardrails, default ontology (getzep/zep) | Not taken: they serve Zep Cloud and a graph store; the repo is client tooling and the engine is Graphiti (B08). Only the benchmark method is kept (UB-136) | a graph store is chosen |
| Mem0: memory expiration date, per-memory history table, pluggable rerankers | Expiry is `invalid_at` (UB-047); history is the retired rows plus the chain (UB-049); a reranker is one more model call, and UB-136 must first show that recall needs it | UB-136 and UB-137 show a gap that rank fusion does not close |
| Mem0 entity store with a linked-memory boost | Idea only: it needs spaCy, a second embedding collection and a model download at run time, against D9 (no embeddings in Menux) and D14 (M2C is stdlib plus three pinned packages) | UB-137 is built and exact-name recall still fails |
| Letta: agent-editable memory blocks, git-backed memory, archival and conversation search tools | Not taken: the agent edits its own memory with no review, against UB-048; `MT-M01` already gives Markdown files you can put in git; search is UB-047 and UB-137 | an ask-first edit mode is wanted |
| Letta portable agent file | Idea only: it bundles a whole agent (blocks, messages, tools, skills, MCP servers). A memory export with provenance is a smaller design of your own; the format was not read | a memory export is wanted (the UB-049 history view comes first) |
| Cognee: search-type router, truth-subspace reranker, user-preference graph | Not taken: each needs a graph or a model call per query; one search is enough until UB-136 shows queries of different kinds failing | UB-136 shows that |
| ZizkaDB MCP server (the MIT folder `mcp/`) | The licence is fine, but it is a client for a ZizkaDB server, which is AGPL and not used | never |
| ZizkaDB drift score and time-travel or session replay | VERIFY FIRST. Read at README level only (plus one string in `core/services/suggestions/evidence.py`). Before any entry, read the code: is the drift score more than event counts, and is replay real? UB-047 validity windows may already cover as-of reads | those two reads are done |
| OpenViking: abstract and overview files per folder, subtree-scoped retrieval with a query planner, hotness score, replay of other agents' logs, privacy scan with restore, Apache-2.0 Rust crates (`ragfs`, `ov_cli`) | Not taken: a virtual file system for memory is a second design beside UB-047; hotness repeats UB-051 (ZizkaDB's formula is simpler); `m2c.secrets` already redacts. The crates (`crates/LICENSE` is Apache-2.0) were not read | the Rust port (`DM-3`) needs a file-system layer |
| Cognee code graph through the external `enola` binary; Zep agent skills compiled from traces | VERIFY FIRST. README level only. For `enola`: its licence, what it executes and whether it runs offline were not read, and UB-034 already offers codebase-memory-mcp. For Zep: the compile step is a hosted service; whether the with-and-without-skill test can be used alone is unread | those reads are done |
| agent-skills reviewer personas | `agents/code-reviewer.md` reviews across five broad dimensions, the opposite of UB-045's precision-first review; the security auditor is one generic checklist persona (input handling, authentication and authorization, and so on) [R: the heads of `code-reviewer.md` and `security-auditor.md`]. Two rules are worth carrying: a persona never calls a persona (`references/orchestration-patterns.md` line 5 [R]; the same rule as UB-043's B14 paragraph), and findings carry severities (UB-045 step 6 already has P1 to P3). The accessibility and web-performance auditors matter only for web UI work | MiniMe adds a UI audit |
| agent-skills `source-driven-development` and its document-cache hook | The skill's rule to cite official documentation is one line for a built-in skill (UB-067). The hook answers a fetch from a disk cache after a `HEAD` request returns `304`; it needs `jq` and `curl`, and what it caches is a model-processed reading of the page, so text from a hostile page keeps coming back without being read again [R `hooks/SDD-CACHE.md` and the header of `hooks/sdd-cache-pre.sh`; the last point is my reading, [U]]. M2C's `web_fetch` goes through the sandbox proxy [S]. Idea only | never |
| agent-skills `simplify-ignore` hook | It hides marked code blocks from the model behind placeholders: the file on disk keeps the placeholders for the whole session, and a Stop step expands them again, with a backup used only when none is left [R: header of `hooks/simplify-ignore.sh`]. If the Stop step never runs, the real code survives only in the backup, and the hook fights M2C's checkpoints and write rules [U] | never |
| agent-skills reference checklists | Seven generic Markdown checklists, 1,414 lines in all (security, testing, performance, accessibility, observability, definition of done, orchestration) [R: file list, line count and the head of `definition-of-done.md`]. Raw material only. Take the definition-of-done list for the book if a chapter needs one; the install-script gate is already in UB-064's scan | a book chapter needs a checklist |
| agent-skills `context-engineering` skill, for `L03` | Already planned as `L03` (compaction v1); the chapter was not edited. The skill describes a context hierarchy and packing strategies [R: headings only]. When `L03` starts, compare its "cut first, protect last" advice with `L03`'s never-drop list [U] | `L03` starts |
| Skill description collision check (agent-skills TF-IDF routing eval; Cybersecurity-Skills `detect-collisions.py`) | Both fight skills that compete for the same request in libraries of tens to hundreds [R: `evals/README.md` and the header of `tools/detect-collisions.py`, which uses only the standard library]. MiniMe's seed library is small [S], so there is little to collide | a vetted library passes about 50 skills |
| Karpathy-style "Simplicity First" and its plugin packaging | The core is one clause in `backend/codeagent/prompts.py` line 55 [V✓]. Shipping the same text as `CLAUDE.md`, a `SKILL.md` and a Cursor rule is distribution only, and M2C already loads `CLAUDE.md` files (`m2c/src/m2c/context/instructions.py` exists [V✓]). The real gaps are in UB-067 | never |
| Cybersecurity-Skills helper scripts, framework mappings and the security-operations bulk | 1,096 Python helpers under `skills/`; 138 of those files import `requests`, `boto3`, `scapy` or `cryptography` at the top, against `D14`; none of its four workflows mentions the scripts (grep) [R]. All 818 skills carry framework fields (ATT&CK, NIST CSF, D3FEND and others), which serve a SOC catalogue, not a study or coding product [R: field grep]. By the `subdomain` field the largest groups are cloud security (66), threat hunting (58), threat intelligence (52), network security (43), web application security (42) and digital forensics (41), and red-teaming has 33 [R: count]; they serve a security team, and the red-team skills add dual-use review burden. Take only what UB-068 names | never |
| Cybersecurity-Skills generated `index.json` | The same idea as UB-029's name-and-description-at-start loading; the only new part is a CI check that the index is fresh [R: file list and size]. Revisit if M2C ships a skill index | UB-029 is built |
| claude-code-security-review GitHub Action | It runs the `claude` command line on the PR checkout and disallows only `Bash(ps:*)` (`github_action_audit.py` line 228); it installs `@anthropic-ai/claude-code` from npm at run time and passes the API key to the step (`action.yml` lines 171 and 184); its README says it is not hardened against prompt injection [R]. It differs from the promptfoo `code-scan` row above: there is no third-party scanner, and the diff goes to the model vendor under your own key [U]. A CI job still moves code to a runner, and UB-045 covers the need locally. Reusable ideas are in UB-045's B14 paragraph | never |
| claude-code-security-review eval harness | `claudecode/evals/eval_engine.py` records a findings count and a `detected_vulnerabilities` flag per run; no precision or recall appears in `claudecode/evals/` (grep) [R]. UB-045's planned check (a planted wrong comment is removed, a true one kept) is stronger | never |
| claude-code-security-review default exclusions and precedents | Written for generic repositories. They would hide real findings in an LLM product with row-level security: client-side checks, missing rate limits and denial of service are all excluded [R: `findings_filter.py` and the command's prompt]. Never copy the list unreviewed; UB-045's B14 paragraph (e) says to write MiniMe's own | never |
| agent-skills `constraint-driven-development` contract file (`CONSTRAINTS.md`) | The diff check was taken as UB-142. The written contract with numbers (an interview that fixes a quality bar) is not: M2C's profile (UB-028 step 6) already holds the bar and the agent cannot edit it [V✓: step 6] | UB-142 shows the profile is not enough |
| gstack labelled command file, for `Q07` | Already planned as `Q07`; the chapter was not edited. Take into `Q07`: `test/fixtures/careful/geva-560-synthetic.jsonl` (MIT; 51 destructive and 51 harmless rows; keep the notice) as data rows. A replay on `121e06c` is in UB-099 step 8 [T] | `Q07` is built |
| User-written warn and block rules (ECC `hookify`), for `C13` | Already planned as `C13`; the chapter was not edited. Take into `C13`: rules a person writes as short Markdown files, with a time limit on each pattern (ECC uses 25 ms). Do not take its fail-open on an invalid file: a hook may only tighten (`D15`, UB-095) [R] | `C13` is built |
| A gate that refuses the first edit until the agent states facts (ECC `gateguard`) | Large (the main script is about 2,800 lines) and adds friction; the skill file cites a comparison on two tasks only [R] | after `C13`, as a hook that passes UB-093 |
| A background model that turns tool logs into habits (ECC `continuous-learning-v2`) | It writes without review, against the rule of UB-048. Only the two-project promotion idea is kept (UB-048, added in B15) | never as it is |
| A concession rule for a skeptic persona (academic-research-skills) | The rehearsal mode writes a script with pauses and model answers, so nothing there argues back [V✓ `rehearsal_scriptwriter` brief] | an interactive defence mode exists |
| gstack `/cso` security officer | Removed by gstack on 2026-11-25 after its own test favoured a plain audit request (see UB-069) [R] | never as it was |
| A per-role write guard (academic-research-skills) | Covered by the M2C policy engine, the read-only subagents of `L02` and UB-041 [R] | — |
| BMAD `walkthrough`, `forge-idea` and `retrospective` | A review command comes first (UB-045); the interview is planned in UB-044 and UB-132 and a session retro in UB-131; an epic retrospective returns little for one builder | a second person joins |
| ECC hard-coded list of bad package versions | A fixed list goes stale; use maintained advisory data with the SBOM work (UB-021) | never |
| ECC cross-tool memory server | Entries are written as unreviewed and its tool interface has no review step [R `skills/unified-memory/SKILL.md`]; UB-047 and UB-048 plan the queue and the trust rule | never as it is |
| ECC cost tracker and compaction hint | Already built: `eo/usage_ledger.py`, `codeagent/metering.py` and `codeagent/context.py` [V✓ files exist] | — |
| Installing gstack, BMAD-METHOD, ECC or academic-research-skills | Reviewed by reading only. Their installers and hooks run code on your machine, and gstack and ECC need Bun or Node, outside the client's dependency list (`D14`) | never without a sandbox |
| screenshot-to-code asset extraction (Gemini boxes, then crops) | The wireframe brief asks for grey placeholders and no brand [V✓ `eo/registry.py`]; it needs a Gemini key [R `asset_extraction.py`] | you build a pixel-faithful Build tab |
| screenshot-to-code four parallel variants with a per-variant spend ceiling | Four times the generation cost per request (`NUM_VARIANTS`, ceiling `GENERATION_MAX_COST_USD`) [R `config.py`]; UB-009 already aims at a COGS target | someone asks to compare models side by side |
| screenshot-to-code screen-recording mode and ScreenshotOne URL capture | Video mode needs Gemini and has no demand shown [R]. URL capture sends the page address and an API key to a third party [R `routes/screenshot.py`] | never for URL capture |
| screenshot-to-code zip export of a page with its assets | Its address check resolves the host, then fetches by name [R `routes/export.py`, lines 223 to 252]; the guard built as `SX-04` and `SX-05` is stronger. Page export is not planned (UB-061 is slides and notebooks) | UB-061 widens to web pages |
| screenshot-to-code element select-and-edit | Already built, and stronger: `wireframeInspect.js` maps a click to a source range, theirs matches by outer HTML [V✓ `frontend/app/lib/preview/wireframeInspect.js`] | never |
| screenshot-to-code evaluation harness (human 1 to 4 ratings) | `backend/evals/promptfoo/` exists and UB-013 gates it; their 16-screenshot set is not in the repo [R] | you want human ratings of wireframes |
| screenshot-to-code patch-style wireframe edits | `edit_file` exists on M2C, but the wireframe role is one reply with no tool calls and re-emits the whole page [V✓ `eo/registry.py` brief]; patch edits need a tool loop | wireframe edits show unwanted changes in practice |
| screenshot-to-code design-system block in the prompt | No design-system code in MiniMe [V✓ search of `backend` and `frontend/app`]; the wireframe brief forbids brand style [V✓]; their block says the design system wins over other instructions [R `prompts/design_system.py`], which would cut across UB-038's ranked list of instruction sources | a polished Build tab needs brand tokens (UB-076) |
| diagram-design: 52 diagram types, SVG geometry checker, SVG, PNG and PDF export | UB-078 is dropped. MiniMe draws Mermaid, with a text source and a lint [V✓ `agents/architecture_diagrammer.py`, `utils/mermaid_lint.py`]; Mermaid PNG export exists [V✓ `MermaidDiagram.jsx`]. The geometry checker only helps hand-placed SVG. The self-check idea is UB-147 | users ask for poster-style diagrams Mermaid cannot draw |
| diagram-design importers (Mermaid, draw.io, Excalidraw, PlantUML) and brand onboarding from a URL | README level; I read only file names and sizes [README]. A URL fetch must pass `backend/utils/url_guard.py`. VERIFY FIRST: read `scripts/mermaid_extract.py` (is it a real parser?) and `references/onboarding.md` | users bring diagrams |
| archify: JSON schemas with validators that return repair hints, interactive viewer, explainer pages, story-to-video, PR walkthrough | README level [README]. Your diagrammer already lets the model propose JSON and code render it [V✓]. VERIFY FIRST, cheapest first: open `schemas/` and one validator result to see whether the repair hints are specific enough for your lint retry; open one `examples/*.html` offline in a clean browser profile; compare the video with UB-079. The PR walkthrough needs GitHub write tokens | your Mermaid lint retry fails often |
| archify Code Analysis (import cycles, coupling, layer rules, drift; JS, TS, Python, Java, Go, Rust) | README and directory names only [README]. It starts git, go, a Rust tool, python and jscpd on the target repository [R `modules/code-analysis/extract`]. VERIFY FIRST: run it yourself in a throwaway container with no secrets, on `m2c`, and compare with the cycle in UB-083 | UB-083 is reopened |
| headroom `learn` (mine failed sessions into rules) | It sends session text to a model (`learn/analyzer.py`) and writes `CLAUDE.md`, `AGENTS.md` and similar files (`learn/writer.py`) [R headers]. Your rules: proposals wait for a person (UB-048, UB-089) and memory writes are shown and undoable (L03). Idea kept: propose rules from failed sessions into UB-048's queue, with the user's own model, on the device, never writing a file | UB-048 has a queue to feed |
| headroom lossy compressors, retrieve tool, cache aligner, verbosity steering | README level, with file names read [README]. Test the lossy ones only as UB-075 variants. VERIFY FIRST for the rest: `ccr/marker_resolution.py` against UB-090; `transforms/cache_aligner.py` for detection of volatile text (your order is already stable [V✓ `context.py`]); verbosity steering never on study content | UB-075 shows a gain |
| headroom Kompress-v2-base (ML text compressor) | The weights have no licence stated in the repo, they download from Hugging Face on first use, and an ML runtime breaks D14 on M2C [R `transforms/kompress_compressor.py` docstring] | the weights licence is read and UB-075 shows a gain on prose |
| headroom proxy, agent wrapper, MCP retrieve tools, cross-agent memory, Teams | README only. You do not sit in front of other agents. Its anonymous beacon is on by default [R `telemetry/session.py`] | never |
| caveman cavemem memory store (`remember`, `recall`, `supersede`, `history`, `forget`) | It has a version chain, but no trust or review rule was found, and `supersede` can be called by the agent, which UB-048 forbids [R: `mem/store.go`, `mem/README.md`]. UB-047 already plans validity dates and FTS5 | never |
| caveman cache keep-warm pings | The proxy sends requests to keep the provider's prompt cache warm during pauses [R: `proxy/cmd/caveman-proxy/cache_warm.go` header]. It spends tokens, and `backend/codeagent/context.py` already orders the context for cache hits [V✓] | UB-075's replay shows cache misses after pauses |
| caveman `mcp/codemode` (the model writes JavaScript that is run) | The same objection as the Codex, OpenCode, Pi and webcmd rows above: it runs model-written code [R: imports a JS runner] | never |
| caveman `/caveman-review` | A format rule (one line per finding), no filtering. UB-045 is the real work | never |
| caveman `engine/pixel` (text drawn as images for the model) and the hosted Auto router | Pixel code was not read, and `LICENSING.md` says its glyph data is under other licences (OFL, or GPL-2.0 with a font exception), so do not copy that folder. The router is described in the README as a vendor cloud that receives prompts [README] | UB-153 item 4 finds router code in the repo, or a measured need for image context |
| hyperframes block and component catalog (210 blocks, 239 components) | Video-only, and its licences are mixed (GSAP Standard License, assets whose origin `CREDITS.md` says is to be confirmed) [R: `registry/` listing, `CREDITS.md`] | UB-079 is adopted and you need motion templates |
| hyperframes cloud render targets and render server | AWS Lambda, Cloud Run, Vercel Sandbox and an HTTP server with a token [R: `packages/producer/README.md`]. The E2B sandbox covers it if UB-079 passes | UB-079 passes and E2B cannot hold the template |
| hyperframes `skills/` installed as they are | The slideshow skill tells the agent to send usage events unless told not to [R: `skills/slideshow/SKILL.md`]. Text of a skill is a prompt to the agent, so edit it before use | never as they are |
| ppt-master SVG-to-PPTX converter and its SVG authoring pipeline | 57,731 lines in `scripts/svg_to_pptx/`, and every entry script runs `attribution_guard.py`, which fails closed unless its sponsor files and a hash of its `LICENSE` are present [R]. MIT allows copying with the notice, but the code assumes the whole distribution. UB-150 uses python-pptx directly | UB-150 shows python-pptx cannot give an acceptable layout |
| ppt-master source converters (PDF, DOCX, EPUB, XLSX, web) | MiniMe already ingests PDFs (`backend/agents/pdf_ingestor.py`, `importer.py`) [V✓ file names]. Its PDF path imports PyMuPDF, which is AGPL-3.0 [R: skill `requirements.txt` and `scripts/docs/conversion.md`] | never for the PDF path |
| ppt-master web fetch with browser TLS impersonation | Its requirements list `curl_cffi` for web conversion [R: `requirements.txt` comment; the script was not read]. A fetcher built to look like a browser goes round the guard UB-007 audits | never |
| ppt-master Gemini watermark remover | `gemini_watermark_remover.py` removes the watermark from AI-made images [R: `requirements.txt` comment]. Do not ship a tool that strips a provenance mark | never |
| ppt-master narration audio (`notes_to_audio.py`) | Already built: `backend/agents/tts_synthesizer.py` uses the same `edge-tts` library (pinned `7.2.8`) [V✓]. The gap is timing, which is UB-152 | never |
| open-slide and ppt-master SVG or element editors, open-slide React-deck authoring and visual editor | The model writes code that runs in a browser, and the editor is XL [R: README, tree]. UB-059 takes only the record shape | UB-150 phase 2 and a rendered React view exist |
| ppt-master image search as a tool | MiniMe's slides have no images [V✓ `video_overview_builder.py` draws text only]. UB-080 keeps the idea of a licence ledger | slides get images |
| OpenMontage delivery-promise lock | Fixes the deliverable type up front and forbids a silent downgrade from motion to stills; a `motion_led` promise needs at least 70% of cuts to be real motion [R `lib/delivery_promise.py`]. MiniMe has one video type and already labels it "narrated slideshow" [V✓ `video_overview_builder.py` docstring]. AGPL-3.0: ideas only | UB-079 adds real motion video |
| OpenMontage slideshow-risk and variation checks | Scores a video plan on 6 dimensions and fails it at 4.0 or more; flags repeated scenes and generic phrases [R `lib/slideshow_risk.py`, `variation_checker.py`]. Your video is a slideshow by design | UB-079 adds real motion video |
| OpenMontage pre-render composition validator | Checks for missing assets, narration longer than the video and overlapping cuts [R `tools/analysis/composition_validator.py`]. The builder takes slide time from the audio length and keeps the video at least as long as the audio [V✓ docstring], so those faults cannot occur | the builder stops deriving time from the audio |
| OpenMontage local clip corpus with CLIP search | An offline index of stock clips with image and text embeddings [R `lib/corpus.py`, `clip_embedder.py`]. No stock-footage use in the backlog; it needs `torch` and downloaded weights | a feature needs footage search |
| OpenMontage pipeline caps in YAML | `pipeline_defs/clip-factory.yaml` sets a budget of USD 1.00, 3 revisions per stage, 3 send-backs and 12 minutes of wall time [R]. Covered by the step and budget limits in `backend/codeagent/loop.py` and by `L02` and UB-086 | never |
| OpenMontage asset cache keyed by tool, version and inputs | Skips a paid call when the same deterministic call was made before [R `lib/asset_cache.py` docstring]. `backend/utils/llm_client.py` has a cache key for text [V✓ grep]; none was found in `agents/tts_synthesizer.py` [V✓ grep]. AGPL-3.0, so reimplement; not worth building before the repeat rate of identical TTS calls is known | the ledger (UB-009) shows repeated identical TTS or generation calls |
| openvid editor mechanics: overlay remap through trims, zoom and motion tracks, bounded frame pipeline and interval tree, 3D device mockups | `lib/timeline-overlay-remap.ts`, `hooks/useZoomFragments.ts`, `lib/dsa/`, `lib/mockup-motion-3d.ts` [R]. MiniMe has no video editor. PolyForm Noncommercial 1.0.0: ideas only | MiniMe gets a timeline editor |
| openvid in-browser MP4 conversion and screen and camera recording | `lib/video-conversion.ts`, `hooks/useScreenRecording.ts` [R]. Ingest is server-side (UB-008 to UB-011) and no recording feature is in the backlog. Noncommercial: ideas only | a recording feature is wanted |
| brainless vendor-CLI components and keyboard permission box | Recreates the Claude Code, Codex and Grok terminal looks as shadcn components [R `registry/brainless/`]. MiniMe has its own build UI (`frontend/app/components/workbench/CodeProposalCard.jsx`, `app/components/AgentStepList.jsx`) [V✓ files exist]; the components copy other vendors' look and are TSX against your JSX. The radiogroup (`claude-permission.tsx`) is a few lines | never |
| Quarterdeck schedules, untrusted-read downgrade and status checks as data | Cron, interval and hashed-secret webhooks (`core/src/schedule.ts`), `auto` acting as `propose` after reading untrusted text (`guard.ts`), and a check kind that selects a command with validated arguments (`status-check.ts`) [R]. The Menux guide plans all three: §5.2, §5.5, the Reader and Actor split (`MT-T04`) and recipes (§4.6); the Menux design is code-enforced and tiered | never |
| Aider comment-triggered edits | `aider/watch.py` acts on AI comment lines found in files [R function names]. Any file text becomes an instruction, which is an injection path; Menux file triggers (§5.1) are a different, gated design | never |
| Aider fuzzy edit apply | Dead code: `replace_most_similar_chunk` returns before its edit-distance step [R `aider/coders/editblock_coder.py`]. Only the failure hint is kept (UB-157). Its `analytics.py` has PostHog and Mixpanel behind an opt-in [R]: note for anyone who runs it | never |
| Hindsight memory server | Postgres or Oracle, embeddings and a cross-encoder rerank [R file names `engine/db`, `embeddings.py`, `cross_encoder.py`]. Menux memory is local SQLite with no embeddings (`D9`). Its eval layout and one metric are in UB-106 | never |
| OpenConnector idempotency store | Four outcomes for a repeated key: acquired, in progress, completed (replay the stored response) and conflict, when the same key arrives with a different request hash [R `src/server/storage/idempotency-store.ts`]. The Menux build guide makes commands idempotent by command ID, and the feature guide uses each fire time as an idempotency key [V✓ grep]. One rule to add when the action runner is written: the same key with a different payload is a conflict, not a replay. Licence is modified Apache-2.0 (see section 7) | Menux writes its action runner |
| Firecrawl | AGPL-3.0 at the root, with MIT files in the SDK folders [R `LICENSE`]. UB-053 (crawl4ai) is now dropped, and Firecrawl is AGPL-3.0, so neither is planned | never |
| Concord MCP claims, handoffs and review packets | Shared work state between agents, with outcome fields such as rework time [R `src/artifacts/` headers]. No shared board is planned (see the Hermes Kanban row above) | `L02` subagents run in parallel on one repo |
| Ordewell | Turns one goal into a plan and runs other agents (Claude Code, Codex, OpenCode) in parallel [README; `packages/core/src/services/` names]. Its `PlanChainReview` asks the planner whether each dependency edge is real, so the plan is not run in series [R header]. M2C is a single agent, so that check has nothing to shorten | M2C runs tasks in parallel |
| Open-RAG-Eval HHEM backend and consistency evaluator | Need `torch` and `transformers` (HHEM) and `bert-score`, `pandas` and `matplotlib` [R imports]. UB-056's judge needs none; the HHEM weights licence was not checked | UB-056's judge proves too costly or too weak |
| nanocoder pre-compaction backup | Keeps a restorable copy of the messages before compaction [R `compression-backup.ts`]. UB-042's lossless log keeps the whole transcript | never |
| agentic-context-engine skillbook | A model writes lessons from run traces into a skillbook with add, update, tag and remove operations [R `ace/core/skillbook.py` header]; an automatic memory writer, refused above for the reason behind UB-048. Only its insight provenance (system, trace id, content fingerprint; `ace/core/insight_source.py`) matches UB-047's `sources` | never |
| Plandex, Aeon, codealmanac, data-to-paper | Cloned and licences read, code not studied. Plandex's last commit is 2025-10-03 and data-to-paper's 2025-07-19, both stale; codealmanac's README says macOS only; Aeon was opened only as a file list. M2C already has checkpoints (`m2c/tests/test_checkpoints.py`) [V✓ file exists] for Plandex's rollback idea | you name one of them as worth a read |
| awesome-selfhosted: GoModel (gateway with cost tracking, budgets, guardrails, caching) | README level. MiniMe already has `backend/eo/usage_ledger.py`: one row per model call, pricing and a pre-flight credit check [V✓ docstring]. A gateway adds a hop and a third party in front of provider keys | you want one front door for all providers and have read its licence and budget code |
| awesome-selfhosted: Local Deep Research | README level, MIT as listed. Overlaps UB-056; nothing read about how it grounds claims | UB-056 starts: read its citation handling then |
| awesome-selfhosted: Agenta, Khoj, Open-WebUI, AnythingLLM, Onyx | Products, not features. Khoj is AGPL-3.0 as listed: ideas only. README level | a specific capability is named |
| awesome-selfhosted: Dagu, Huginn, Activepieces, Kestra | README level. Menux has its own scheduler (`MT-N02`). Dagu is GPL-3.0 as listed: ideas only. flowctl is a read-first check in UB-164 | UB-164 check 6 is done |
| awesome-selfhosted: Healthchecks, GitProxy | Read-first checks 4 and 5 of UB-164; nothing read yet | the verdict lines of UB-164 |
| awesome-selfhosted: g3proxy (forward proxy with MITM and ICAP, as listed) | README level. `m2c/src/m2c/sandbox/netproxy.py` already judges the resolved address, and a MITM authority was declined above ("Codex limited network mode") | `C11b` changes |
| awesome-selfhosted: feature-flag servers (Flagsmith, Flipt, GO Feature Flag, Featbit) | No feature-flag code in MiniMe [V✓ grep] and no entry here asks for staged rollout. Flipt is GPL-3.0 as listed | you want a staged rollout of a MiniMe change |
| awesome-selfhosted: Learning and Courses section (Moodle, Canvas, edX, INGInious, RELATE, Helium) | README level. Mostly GPL or AGPL as listed, so ideas only, and none is an AI tutor. UB-058 covers project-based learning | UB-058 starts |
| awesome-selfhosted: licence tags and the one anti-feature flag | The list marks projects that depend on an outside proprietary service. Section 7 already records hosted-service and telemetry notes in prose | you want a column for it |
| LLMLingua `compress_json` | Lossy: it would drop values inside data the agent must parse [R]. UB-097 collapses repeats without loss | UB-075 shows quality holds on tool output |
| LLMLingua `recover` and question-aware ranking (`rank_method`, `reorder_context`) | `recover` is needed only if compressed text is shown to people. Ranking duplicates retrieval MiniMe already has (Upstash Vector, `eo/semantic_cache.py`, per the Graphiti row), and some rank methods call outside services or download more models [R] | UB-075 adopts compression for text people see |
| LLMLingua training pipeline (`experiments/llmlingua2`) | GPT-4-labelled data and GPU training of a task-specific compressor. Needs UB-075's table first | UB-075 shows compression pays and the general model is not enough |
| LLMLingua SecurityLingua | README level for its use; weights and dataset not in the repo. Read-first check 3 of UB-164 | the verdict line of UB-164 |
| Orca archive: `kind`, `real_harm` and source grades A to D | They grade the quality of a source; your evidence tags grade how you checked. Retrofitting costs more than it returns. The idea is used inside UB-030 (grade A only) | you publish an incident list yourself |
| Orca archive: CI validator and link checker | `scripts/check_backlog.py` already does the schema job for this file. `backend/utils/url_guard.py` and `m2c/src/m2c/sandbox/netproxy.py` already refuse mapped, 6to4 and Teredo ranges (`2001::/23`) [V✓], so its checker adds nothing | never |
| Orca archive: offline page, seven-language mirror, regional slices | Not relevant to the products | never |
| SkillsBench bundled skills (232 `SKILL.md` under `tasks/`) | Mixed provenance, like the ECC row. 27 identical `LICENSE.txt` files across `tasks/` and `tasks-extra/` give Anthropic's all-rights-reserved terms for copied docx, pdf, pptx and xlsx skills; a few others are MIT [R]. Read only | a single skill is rewritten as a seed (UB-064) |
| SkillsBench runner (`bench`, BenchFlow), AgentBeats bridge, leaderboard sync, metrics dashboard, skills-ecosystem research | Tooling for their own benchmark; the research files are directory counts from January 2026 [README]. The runner needs benchflow, Docker or Modal, Python 3.12 and API keys. UB-031 takes the task shape only | you want to run their benchmark against M2C |
| text-to-cad warm engine workers and local CAD server | A long-lived local service; MiniMe runs one throwaway E2B sandbox per job. Only the cold-versus-warm measurement is taken (UB-073) [R: `cad_server/engine/docs/server-and-workers.md`] | UB-073 shows cold start is the cost |
| text-to-cad `cad` package as a dependency | Its extras (build123d, netgen, calculix) and tools are far more than MiniMe needs; take rules and design, not the package. UB-073 tests build123d alone [R: `packages/cad/pyproject.toml`] | UB-073 chooses build123d |
| text-to-cad CAD viewer and docs site (`packages/ui`, `apps/`) | Front-end code of their product; MiniMe has its own preview | never |
| impeccable Rust detector, hooks and `PRODUCT.md` / `DESIGN.md` loader as code | Rust and tied to its own pipeline; the hooks run code on the user's machine. UB-076 takes the rule list and writes the checks in Python or JS. The context files are unread (README level) [R] | MG-Z10 says PROCEED and M2C wants a front-end lint |
| impeccable browser extension | Asks for the `debugger` permission and every site (`<all_urls>`) [R: manifest]. MiniMe's preview has its own inspector, `frontend/app/lib/preview/wireframeInspect.js` [V✓] | never |
| impeccable hosted catalog and account (`api.impeccable.style`) | A network service and an account for a thing MiniMe keeps in `backend/eo/skill_library.py` [V✓] | never |
| impeccable `consent-rules.js` | MPL-2.0 (file-level copyleft), copied from DuckDuckGo autoconsent, inside an Apache-2.0 repository [R: `NOTICE.md`] | never |
| taste-skill media (photos, icons, scenes under `skills/taste-skill/assets/`) | Mixed terms: photos from Wikimedia and Unsplash, and 462 of 928 icons marked `trademark: true` [R: `icons-credits.json`] | never |
| taste-skill `consistency.mjs` | Opens the page in a real Chrome profile and has about thirty flags; a different class of tool from a lint. Its list of faults is input for UB-076 rules, read-only [R: header] | a rendered-page check is wanted |
| taste-skill Stop hook in skill frontmatter | The M2C loader keeps only the keys B12 lists, and the stop cap belongs to the loop (UB-028, UB-029) | never |
| ui-ux-pro-max npm installer (`cli/`) | Copies files into the user's agent folders; MiniMe and M2C ship their own skills | never |
| ui-ux-pro-max style, colour, font and product catalogues | The repo is MIT, but each catalogue row's own source is in `data-provenance.json` and a font licence list: read the record before a row ships. No lift is shown yet (UB-076 step 6) | UB-076 step 5 shows a lift |
| ui-ux-pro-max design-system generator (`ui-reasoning.csv`, `design_system.py`) | A rule table that maps a product type to a style. Worth a test only after UB-076's lint works [R: file names; logic not traced] | UB-076 step 5 shows a lift |
| ui-ux-pro-max relevance evaluation with held-out splits | Already planned: UB-093 keeps cases back and runs a dry run (B15); one check added in B20 | never |
| ui-ux-pro-max freshness policy (365 and 90 days) as a feature | The idea is used in UB-064 for seed skills. Section 7 of this file has no recheck-date column and `scripts/check_backlog.py` would need a schema change | section 7 grows stale rows |
| `rune` (`anomalyco/rune`): headless render, element tree and scripted input for agents; `rune-mermaid`; `rune-luau` | A Rust GPU UI framework (MIT, no release tags, pre-release). Its agent tooling works only on Rune apps. The Menux guide names no UI toolkit [V✓ grep], and MiniMe already has `MermaidDiagram.jsx` and `backend/utils/mermaid_lint.py` [V✓] | Menux gets a native GUI |
| `rune-ref`, a slow exact renderer used to check the fast one | The idea (a reference implementation as the oracle) is already planned as the conformance vectors of `MG-Z03` to `MG-Z05` and UB-148 [S]; nothing to copy | never |
| ruflo as an installed tool: CLI, hooks, MCP server, `init` | Do not install it. Its hook script falls back to `npx --prefer-offline --yes ruflo@latest hooks`, which runs unpinned remote code on every hook call [R `.claude-plugin/scripts/ruflo-hook.sh`]; its README installs with `curl` piped to a shell from a moving `@main` CDN path [R]; its MCP server offers `terminal_execute` and `http_fetch`, and its default-deny MCP policy applies only when `RUFLO_MCP_ENFORCE_POLICY=1` is set [R `.harness/mcp-policy.json`]. Take ideas from the source (UB-166, UB-167, UB-041, UB-048, UB-170), never the package | never |
| ruflo per-type PII actions by trust level (`plugin-agent-federation/src/domain/services/pii-pipeline-service.ts`) | Its patterns are US-only, for example SSN and US phone numbers [R]; `backend/eo/pii_scrub.py` exists [V✓ file exists, not studied] | your users' data needs patterns it lacks |
| ruflo `ruflo-watermark`, a text watermark crate | Watermarking needs control of token sampling [R: crate doc]; you call hosted model APIs | you host a model |
| ruflo MCP default-deny policy file | You already have `mcp_pins.py` and `tool_budget.py` [V✓ files exist]; theirs is enforced only when an environment variable is set [R] | never |
| ruflo Mission Control console: replay and compare runs, permission levels | README only; not read in code. Lead: read the ADR-444 text and the console code | Menux dashboard design starts |
| Mika's per-conversation Linux sandbox (PRoot with an Alpine root file system) | PRoot is GPL-2.0-or-later (patched, 4 patches) and talloc is LGPL-3.0-or-later (statically linked), shipped in the APK with an Alpine root file system that holds GPL, LGPL and MPL packages [R `licenses/THIRD_PARTY_NOTICES.md`]: ideas only. You use bubblewrap in M2C and e2b in MiniMe | a phone-side sandbox is wanted and `MOBILE_PLAN.md` has been read |
| Mika's Android phone control on a hidden virtual screen | README level only. Menux has its own virtual desktop with live view and take-over (guide section 19.4 [V✓]); Android control is not in the plans I read | `MOBILE_PLAN.md` puts Android control in scope |

## 7. Sources register

One row per source. `Checked` is `—` until you or a session has opened the source and read its licence; then write what was checked and when. Licences below are **as reported by the earlier plan or spec, not verified**. Links are `—` where the earlier documents gave only a name; add the link when you review the source.

| Source | Link | Reported licence | Verdict | Used in | Checked |
| --- | --- | --- | --- | --- | --- |
| MiniMe fix patch guide (SX series) | — | own work | done | UB-026 | — |
| Upgrade plan, 21 Nov 2026 | — | own work | input | UB-001 | — |
| Verified upgrade spec, 21 Nov 2026 | — | own work | input | UB-001 | — |
| Next.js security releases (May, Sept, Oct 2026) | — | web source | input | UB-001 | — |
| promptfoo | https://github.com/promptfoo/promptfoo | MIT (`LICENSE` read at `4a30804`) | USE (hosted generation and telemetry are on by default: see UB-014) | UB-013, UB-014, UB-030, UB-031, UB-048 | licence read 2026-11-26; read from source, not run |
| Strix | https://github.com/usestrix/strix | Apache-2.0 (whole repo; `LICENSE` read at `9ed84f9`) | USE (Alpha; telemetry on by default: see UB-015) | UB-015, UB-045, UB-056, UB-068, UB-084 | licence read 2026-11-26; the licence of `containers/opengrep-rules` not checked; read from source, not run |
| Hypothesis | https://github.com/HypothesisWorks/hypothesis | MPL-2.0 (`LICENSE.txt` read at `b9d568c`, "except where explicitly noted otherwise") | USE (test dependency only; copied files stay MPL, so do not vendor them) | UB-016, UB-017 | licence read 2026-11-26; read from source, not run |
| Schemathesis | https://github.com/schemathesis/schemathesis | MIT (`LICENSE` read at `15b71f5`) | USE | UB-017 | licence read 2026-11-26; read from source and docs, not run |
| k6 | — | not stated | in use (`backend/scripts/minime_loadtest.js`) | UB-018 | — |
| Locust | https://github.com/locustio/locust | MIT (`LICENSE` read at `5084aa1`) | SKIP | UB-018, section 6 | licence read 2026-11-26; read from source and docs, not run |
| Django | https://github.com/django/django | BSD-3-Clause (`LICENSE` read at `baa7a809`). `LICENSE.python` carries the Python Software Foundation licence for code taken from the standard library | READ (ideas only so far; code may be copied only with the BSD notice kept, and the Python notice for files derived from the standard library) | UB-012, UB-019, section 6 | licence read 2026-11-26; read from source, not run; four capabilities read (CSP, tasks, deploy checks, URL test tables) |
| pip-audit, npm audit | — | not stated | in use | UB-021 | — |
| Lurkr | — | MIT | TRY | UB-023 | — |
| anthropic sandbox-runtime | https://github.com/anthropic-experimental/sandbox-runtime | Apache-2.0 (`LICENSE` read at `0bbebed0`); no `NOTICE` file in the repository root | LEARN (take designs and write the code fresh; if code is copied, keep the Apache-2.0 text and mark changes. TypeScript on Node 22.12 or newer; its README calls it a Beta Research Preview and the Windows backend alpha; the Windows helper `srt-win` is Rust at 0.0.1) | UB-006, UB-032, UB-040, UB-092, UB-096, section 6 | licence read 2026-11-26; read from source, not run; no telemetry client found by search, not exhaustive |
| Greywall | — | not stated | LEARN | UB-032 | — |
| codebase-memory-mcp | https://github.com/DeusData/codebase-memory-mcp | MIT (root `LICENSE` read at `9a4da7a3`, DeusData 2025). Of 188 tracked files named like a licence or notice, only its own licence-gate scripts mention GPL, LGPL or AGPL, inside their rules | USE (optional; a C binary with a daemon; its installer edits agent configs and `--skip-config` turns that off; one GitHub release check at start per its `SECURITY.md`) | UB-021, UB-032, UB-034, UB-045, section 6 | licence read 2026-11-26; read from source, not run; the licence of each vendored grammar was not read one by one |
| Argus | https://github.com/divinelabio/argus | MIT (`LICENSE` read at `f51c0442`); the holder is "Jasonxtn" and the README says to clone `jasonxtn/argus`, so this repository may be a copy | SKIP (a web reconnaissance toolkit, not the MCP red-team tool UB-035 describes; 10 commits, 181 tracked Python files, no tests; its installer needs root) | UB-035, section 6 | licence read 2026-11-26; read from source, not run |
| Gemini CLI | https://github.com/google-gemini/gemini-cli | Apache-2.0 (`LICENSE` read at `60f8082`) | LEARN (code may be copied only with the licence and notices kept and changes marked; usage statistics are on by default, `privacy.usageStatisticsEnabled` is true in `settingsSchema.ts`, and what is sent was not read) | UB-036, UB-042, UB-048, UB-075, section 6 | licence read 2026-11-26; read from source, not run |
| Hermes (hermes-agent) | https://github.com/NousResearch/hermes-agent | MIT (root `LICENSE` read at `c84e8d7f`, Nous Research 2025); 17 nested `LICENSE` or `NOTICE` files exist under `optional-skills/`, `skills/`, `plugins/` and `apps/desktop/src/plugins/hermes-bots`, and their terms were not read | LEARN (take nothing from those folders before reading its licence; `plugins/security-guidance` has a NOTICE and was reported as Apache-2.0 by the review; the root holds `hermes_constants_scratch*.py` files that look like scratch code) | UB-028, UB-033, UB-037, UB-042, UB-048, UB-064, UB-087, section 6 | root licence read 2026-11-26; read from source, not run; no telemetry client found by search, not exhaustive |
| Mistral Vibe | https://github.com/mistralai/mistral-vibe | Apache-2.0 (`LICENSE` read at `fb7511a`) | LEARN (code may be copied only with the licence and notices kept and changes marked; it needs Python 3.12 and uses 3.12 syntax such as `type` aliases, so check any file before it goes into code with a 3.11 floor; telemetry is on by default per the review, which was not re-read: `enable_telemetry`, posting to `/v1/datalake/events` on api.mistral.ai) | UB-038, UB-042, UB-044, UB-086, UB-087, section 6 | licence read 2026-11-26; read from source, not run |
| Codex | https://github.com/openai/codex | Apache-2.0 plus a `NOTICE` (it records code derived from Ratatui, MIT) (`LICENSE` and `NOTICE` read at `06f334a`). The vendored bubblewrap is LGPL-2 (`codex-rs/vendor/bubblewrap/COPYING`): never copy it | LEARN (code may be copied only with the licence and notices kept and changes marked; analytics are on unless `analytics_enabled` is explicitly false, per the review, not re-read) | UB-033, UB-048, UB-085, section 6 | licence read 2026-11-26; read from source, not run |
| OpenCode | https://github.com/sst/opencode | MIT (`LICENSE` read at `1f66f5f`, "Copyright (c) 2025 opencode") | LEARN (code may be copied only with the notice kept; `packages/cli-rs/deny.toml` allows `opentui-sys` as `MIT AND LGPL-2.1-or-later`, so never copy its TUI crates into a paid product without a licence review) | UB-036, UB-090, UB-094, section 6 | licence read 2026-11-26; read from source, not run; not read: the agent loop in `core/src/session/`, the plugin system, the TUI and app, the providers; telemetry not scanned |
| Pi | https://github.com/earendil-works/pi | MIT (`LICENSE` read at `f17b36a`, "Copyright (c) 2025 Mario Zechner") | LEARN (code may be copied only with the notice kept; take the rules, since it is TypeScript) | UB-042, UB-093, section 6 | licence read 2026-11-26; read from source, not run; not read: `chord`, the extensions and skills system, the `ai` providers; telemetry not scanned |
| Tenuo | https://github.com/tenuo-ai/tenuo | Apache-2.0 plus a `NOTICE` (`LICENSE` and `NOTICE` read at `4792253`). The Python extra `tenuo[cloud]` installs proprietary wheels [W: PyPI page]: never add it | LEARN (code may be copied only with the licence and notices kept and changes marked; still 0.x, so its wire format may change; it fits only if `MG-Z10` returns `PROCEED`) | UB-016, UB-039, UB-041, UB-046, UB-088, section 6 | licence read 2026-11-26; read from source, not run; telemetry scanned in the earlier pass only |
| Prismor (formerly Immunity Agent) | https://github.com/PrismorSec/prismor | Apache-2.0 (`LICENSE` read at `77b5369`) | LEARN, with two warnings. Never install the `prismor` package into the MiniMe backend, CI or a dev environment: the repo holds `immunity-agent.pth`, which Python runs at every start once it is in site-packages (the earlier review says the wheel installs it) [R]. It also does an update check, switched off by `PRISMOR_NO_UPDATE_CHECK=1` [R] | UB-039, UB-089, UB-091, UB-092, UB-095, section 6 | licence read 2026-11-26; read from source, not run; telemetry scanned in the earlier pass only |
| UNCUT | https://github.com/Balanov/uncut | MIT (`LICENSE` read at `66c0cab`, 2026, standard text, no dependencies, no nested licences) | LEARN (25 days old and one real maintainer; no telemetry found; its `run_command` tool has no sandbox) | UB-118, section 6 | licence read 2026-11-27; read from source, not run |
| OpenHands | https://github.com/OpenHands/OpenHands | MIT (root `LICENSE` read at `6deb332`; no nested licence found). **This checkout is only the Agent Canvas frontend**: the agent SDK, condenser, risk analysers and any enterprise code live in other repos that were not read, so nothing is assumed about their licences | LEARN (a PostHog key is committed in `config/defaults.json` and its install event is sent without consent per its own header comment; the browser checks npm for updates; its agent server runs commands on the host unless Docker is used) | UB-042, UB-086, UB-113, UB-116, section 6 | licence read 2026-11-27; read from source, not run; the SDK was not read |
| zeroshot | https://github.com/the-open-engine/zeroshot | MIT (root `LICENSE` and the three nested ones in `sdks/python`, `plugins/zeroshot-claude` and `plugins/zeroshot-openai` read at `614a636`, all "The Open Engine Company" 2026) | LEARN (HEAD is a full Rust rewrite; local runs have no sandbox and may add `--dangerously-bypass-approvals-and-sandbox`; the plugins' `.mcp.json` points at a vendor-hosted MCP server; no analytics client found by search, not exhaustive) | UB-028, UB-037, UB-043, UB-048, UB-117, section 6 | licence read 2026-11-27; read from source, not run |
| Ouroboros | https://github.com/razzant/ouroboros | MIT (root `LICENSE` read at `7c8fc5c`). Vendored in `web/`: marked, Mermaid, KaTeX and Nayuki qrcodegen (MIT), DOMPurify (Apache-2.0 OR MPL-2.0), highlight.js (BSD-3-Clause); Inter fonts (OFL 1.1) and Unicode data (Unicode License). Tools it downloads at run time (Claudexor, Betterleaks, a patched Chromium) were not checked | LEARN (about 90% of its commits are by the agent itself; its benchmark figures are self-reported; its "Full" mode has no OS sandbox and its Docker images run as root; it fetches a LiteLLM price file from GitHub) | UB-028, UB-042, UB-043, UB-044, UB-046, UB-048, UB-064, UB-113, UB-114, UB-115, section 6 | licence read 2026-11-27; read from source, not run |
| Nightshift | https://github.com/marcus/nightshift | MIT (`LICENSE` read at `9f23bca`, 2026) | LEARN (last commit 2026-08-19; its agent constructors, init template and README default to bypass-permission flags; its `SECURITY_AUDIT.md` overstates, because the `internal/security` sandbox and audit log are never called outside one path check; no telemetry found) | UB-044, UB-119, UB-120, section 6 | licence read 2026-11-27; read from source, not run |
| open-code-review | https://github.com/alibaba/open-code-review | Apache-2.0 (`LICENSE` read at `d4f568f7`; no extra terms found in it) | LEARN (prompts and code may be copied with the notice kept and changes marked; it is Go, so take the rules; telemetry is off unless enabled; `internal/chatgptauth` signs in with a consumer subscription: never copy) | UB-042, UB-043, UB-045, section 6 | licence read 2026-11-27; read from source, not run; its benchmark figures are README level |
| Mixdog | https://github.com/tribgames/mixdog | Apache-2.0 (`LICENSE` read at `8382c929`). `NOTICE.md` records an optional GPL Chrome password-import sidecar (`native/mixdog-browser-import`): never copy it. The effort-judge weights are derived from EmbeddingGemma 2, and the notice mentions training data under share-alike terms: check before any use | LEARN (rules and designs; Rust and TypeScript; it has no OS sandbox [R `mixdog-sandboxing/src/lib.rs`]; it can sign in with several vendors' consumer subscriptions: never copy that) | UB-028, UB-045, UB-075, UB-086, UB-099, section 6 | licence read 2026-11-27; read from source, not run; some items come from its `docs/` files only and are marked README |
| Cordum | https://github.com/cordum-io/cordum | BUSL-1.1 (`LICENSE` read at `3a9c9e1f`): any use except a "Competitive Offering" (the LICENSE text I read does not define the term), converts to Apache-2.0 on 2029-01-01, and a derivative work stays under the same licence | IDEAS ONLY (Go with NATS and Redis; telemetry defaults to local-only, and a code comment mentions two one-time anonymous events that I did not read in full) | UB-039, section 6 | licence read 2026-11-27; read from source, not run |
| Preloop | https://github.com/preloop/preloop | Apache-2.0 (`LICENSE` read at `8c17f51c`); its `NOTICE` records code derived from Codex (Apache-2.0); the other `LICENSE` files in the tree belong to vendored front-end code | LEARN (Python and FastAPI like the backend, but its modules depend on its own models and it pins `litellm`, `fastmcp` and `mcp`: take rules, and copy a module only after reading its imports; a daily pseudonymous version check-in is on by default per its README and is switched off with `PRELOOP_DISABLE_TELEMETRY`) | UB-028, UB-037, UB-075, UB-086, UB-097, section 6 | licence read 2026-11-27; read from source, not run |
| Caura | https://github.com/caura-ai/caura | Apache-2.0 (root `LICENSE` read at `85519c72`); the `clients/` folders carry their own `LICENSE` files, not read | LEARN (Python; its tenant gate is 2,222 lines written for its own storage layer, so take the checks and write the code fresh; the benchmark figures in `EVIDENCE.md` are its own and unverified) | UB-049, UB-087, UB-098, section 6 | licence read 2026-11-27; read from source, not run |
| Orca | https://github.com/stablyai/orca | MIT (`LICENSE` read at `5174b9bd`, holder Lovecast Inc.); the licences of bundled third-party items are under `resources/licenses` | LEARN (TypeScript and Electron, plus a Python Linux bridge; its README says it collects anonymous usage data with an opt-out, and I did not read that code) | UB-100, section 6 | licence read 2026-11-27; read from a shallow clone, so no history; read from source, not run |
| Mnemosyne | https://github.com/mnemosyne-oss/mnemosyne | MIT (`LICENSE` read at `aa1ca31`; has a CLA file) | LEARN (Python and a native vector extension; one idea taken: UB-104) | UB-047, UB-049, UB-104 | licence read 2026-11-27; read from source, not run |
| MemoSync | https://github.com/SLEEPYBQ/MemoSync | MIT (`LICENSE` read at `f2e9930`; `THIRD_PARTY_NOTICES.md` lists Kanna and Magpie, both MIT) | LEARN (TypeScript; sends memory text to a DeepSeek endpoint when a key is set) | UB-048, UB-050, UB-105 | licence read 2026-11-27; read from source, not run |
| agentmemory | https://github.com/rohitg00/agentmemory | Apache-2.0 (root `LICENSE` and two nested copies read at `5c9e2e6`) | LEARN (its CLI downloads and runs a separate engine binary; an imported file can set its own origin, UB-102) | UB-049, UB-051, UB-102, UB-103 | licence read 2026-11-27; read from source, not run; whether its metrics leave the machine not checked |
| mempalace | https://github.com/MemPalace/mempalace | MIT (root and plugin `LICENSE` read at `7ea916d`) | LEARN (Python and chromadb) | UB-047, UB-048 | licence read 2026-11-27; read from source, not run; its telemetry is switched off in code |
| claude-mem | https://github.com/thedotmack/claude-mem | Apache-2.0 at HEAD (`LICENSE` and `NOTICE` read at `372dbab`). It was AGPL-3.0 until v13.0.0 (2026-05-08); `cowork/.claude-plugin/plugin.json` says PolyForm-Noncommercial; it is open-core (`docs/ip-boundary.md`); no CLA file seen | LEARN (copy only from HEAD, never from older tags or forks; `cowork/` is ideas only) | UB-047, UB-051, UB-101 | licence read 2026-11-27; read from source, not run; the relicensing has not been checked with a lawyer |
| Graphiti / Zep | https://github.com/getzep/graphiti | Apache-2.0 (`LICENSE` read at `b8ea9c5`; has a CLA file) | LEARN (needs a graph database; PostHog telemetry is on by default) | UB-047, UB-048, UB-107 | licence read 2026-11-27; read from source, not run |
| Mem0 | https://github.com/mem0ai/mem0 | Apache-2.0 (`LICENSE` read at `a330119`; the nested licences under `skills/` and `integrations/` are Apache-2.0, and `integrations/n8n-nodes-mem0/` is MIT) | LEARN (a telemetry switch `MEM0_TELEMETRY` exists; its default was not read) | UB-042, UB-047, UB-048, UB-137 | licence read 2026-11-27; read from source, not run |
| Letta | https://github.com/letta-ai/letta | Apache-2.0 (`LICENSE` read at `8816d3a` on the main branch and at `56ba9c2` on the `archive` branch, where the summariser and sleep-time code now live) | LEARN | UB-042, UB-048 | licence read 2026-11-27; read from source, not run |
| Cognee | https://github.com/topoteretes/cognee | Apache-2.0 (`LICENSE` read at `1961133`; `NOTICE.md` names Topoteretes UG; the connector folders carry their own Apache-2.0 files; telemetry is switched off with `TELEMETRY_DISABLED`) | LEARN | UB-009, UB-046, UB-048, UB-049, UB-139 | licence read 2026-11-27; read from source, not run |
| Zep repo (client tooling) | https://github.com/getzep/zep | Apache-2.0 (`LICENSE` read at `5e9f35d`; `ingestion/` and `integrations/` carry their own Apache-2.0 files) | LEARN (the method only; the code calls the Zep Cloud API) | UB-047, UB-136 | licence read 2026-11-27; read from source, not run |
| ZizkaDB | https://github.com/ZIZKA-AI-SL/ZizkaDB | AGPL-3.0 for `core/`, `dashboard/`, `sdk/` and `integrations/`; MIT for `mcp/` (`LICENSE`, `NOTICE` and `mcp/LICENSE` read at `342cf83`) | ideas only (no code, no wording) | UB-046, UB-047, UB-049, UB-051, UB-138 | licence read 2026-11-27; read from source, not run |
| MiniLocker (your own project) | — | own work | REUSE (optional) | UB-046 | — |
| rust-anything | https://github.com/erkamyaman/rust-anything | MIT (`LICENSE` read at `b5025d4`) | TRY (optional tooling) | UB-081, UB-083 | licence read 2026-11-24; not audited, not run here |
| fast-anything | https://github.com/EL4CTEO/fast-anything | MIT (`LICENSE` read at `ccf46b4`) | TRY (optional tooling) | UB-082 | licence read 2026-11-24; not audited, not run here |
| OpenViking | https://github.com/volcengine/OpenViking | AGPL-3.0 (`LICENSE` and `pyproject.toml` read at `fa93533`); `crates/`, `examples/` and an icon folder are Apache-2.0; `bot/license` and `examples/hermes-plugin/` are MIT; its own tracing switch is off by default | ideas only (no code, no wording) | UB-042, UB-141 | licence read 2026-11-27; read from source, not run |
| webcmd | https://github.com/agentrhq/webcmd | Apache-2.0 (`LICENSE` and `NOTICE` read at `0493346c`); the `NOTICE` records code derived from opencli (Apache-2.0) and from dev-browser, libretto and barebrowse (MIT): keep those notices if code is copied | LEARN (TypeScript; last commit 2026-10-20. A first visit to a new site calls `api.webcmd.dev`, stopped by `WEBCMD_GLOBAL_MEMORY=off`; a public-IP lookup to `api.ipify.org` is stopped by `WEBCMD_CANDIDATE_PUBLIC_IP=off`; `postinstall` writes shell completions into the home folder; `prepare` was not read) | UB-052, UB-109, UB-111, section 6 | licence read 2026-11-27; read from source, not run |
| crawl4ai | https://github.com/unclecode/crawl4ai | Apache-2.0 plus an extra attribution requirement appended to `LICENSE` (read at `4e4bab5d`): a copy or distribution must show their attribution text prominently. Have a lawyer read it before any copy | LEARN (not a dependency: UB-053 is dropped. 34 listed dependencies; prints promotional banners, stopped by `CRAWL4AI_NO_CLOUD_NOTICE=1`; analytics not checked; its `SECURITY.md` lists about nine critical advisories) | UB-007, UB-052, UB-110, section 6 | licence read 2026-11-27; read from source, not run (one aborted import of `types.py`, see batch B09) |
| agent-desktop | https://github.com/vercel-labs/agent-desktop | Apache-2.0 (`LICENSE` read at `ce2ddf07`, v1.3.1) | USE as a separate process, as the guide plans (Rust; telemetry not checked) | UB-108, section 6 | licence read 2026-11-27; read from source, not run |
| browser-use | https://github.com/browser-use/browser-use | MIT (`LICENSE` read at `456ff150`; the earlier register said "not stated") | LEARN (Python; telemetry on by default and an update check, see section 6; the REPL is not a sandbox) | UB-048, UB-052, UB-086, UB-092, section 6 | licence read 2026-11-27; read from source, not run |
| Agent-Reach | https://github.com/Panniantong/Agent-Reach | MIT (`LICENSE` read at `8d9ecc1f`; the earlier register said "not stated"). The tools it installs have their own licences, not read | LEARN (Python; UB-054 and UB-112 only. `agent-reach add` installs upstream tools: never run) | UB-054, UB-112, section 6 | licence read 2026-11-27; read from source, not run |
| blender-skills (arjun988) | https://github.com/arjun988/blender-skills | MIT (`LICENSE` read at `904f095d`) | SKIP (UB-055 dropped) | UB-055 | licence read 2026-11-27; 5 of 94 skills read; read from source, not run |
| hyperresearch | https://github.com/jordan-gibbs/hyperresearch | MIT (`LICENSE` read at `8f192b88`) | LEARN (Alpha; Crawl4AI is a required dependency, so take designs and not the package) | UB-056, UB-121, UB-122, UB-123 | licence read 2026-11-27; cite-check, lint rules, open-access recovery, independence and runs read from source, not run |
| Research Toolkit | — | MIT (README level) | LEARN | UB-056 | — |
| Storm, GPT Researcher | — | not stated | READ | UB-056 | — |
| OpenMAIC | https://github.com/THU-MAIC/OpenMAIC | MIT at HEAD (`LICENSE` read at `7df05ba9`). It was AGPL-3.0 from 2026-03-13 to 2026-06-17 and was relicensed by one commit (`beac93ab`) with no contributor agreement found; `packages/mathml2omml` is LGPL-3.0-or-later | LEARN (ideas only until the relicence risk is settled; never the LGPL package) | UB-057, UB-058, UB-059, UB-060, UB-061, UB-062, UB-063, UB-124 | licence and history read 2026-11-27; generation run, undo, export, PBL v3 and mention picker read from source, not run; advisory pages not opened |
| ponytail | https://github.com/DietrichGebert/ponytail | MIT (`LICENSE` read at `ebd8654c`) | LEARN (method and prompt text; do not run its harness) | UB-031, UB-045, UB-064, UB-093, UB-125 | licence read 2026-11-27; skills, benchmark harness and a network scan of the hooks read from source, not run |
| marketingskills | https://github.com/coreyhaines31/marketingskills | MIT (`LICENSE` read at `2bf95ed`, Corey Haines) | SEEDS | UB-065, UB-127, UB-128, UB-133, UB-135 | 2026-11-29: `LICENSE` read. Skill text carries sponsor markers; `tools/clis` is not for reuse |
| scientific-agent-skills | https://github.com/K-Dense-AI/scientific-agent-skills | root MIT (`LICENSE.md` read at `c21d13b3`, K-Dense Inc); 16 of 177 skills not permissive or not stated (UB-066) | SEEDS | UB-064, UB-066, UB-130 | 2026-11-29: root and each skill's `license:` field read; `citation-management` says MIT |
| anthropics/skills | https://github.com/anthropics/skills | Apache-2.0 in 17 of 18 skill folders (`LICENSE.txt` read, unmodified; docx, pdf, pptx, xlsx leave the copyright line as a template); no root LICENSE; `doc-coauthoring` has none, so ideas only | READ, SEEDS | UB-029, UB-031, UB-061, UB-064, UB-067, UB-093, UB-129, UB-134 | 2026-11-29: read at `e4bb5d9`. Notices list FFmpeg (GPL-3.0); the bundled office schemas are not listed |
| mattpocock/skills | https://github.com/mattpocock/skills | MIT (`LICENSE` read at `bbadaa6`, Matt Pocock) | SEEDS | UB-029, UB-042, UB-043, UB-045, UB-058, UB-067, UB-126, UB-131, UB-132 | 2026-11-29: `LICENSE` read; skills assume an issue tracker |
| addyosmani/agent-skills | https://github.com/addyosmani/agent-skills | MIT (`LICENSE` read at `e997ac5`, "Copyright (c) 2025 Addy Osmani"); no `NOTICE` | LEARN (copy only with the notice kept; the skills are written for Claude Code (slash commands, subagents, WebFetch); its hooks run shell and its eval runner is Node, so port ideas to Python; no telemetry seen in the files opened) | UB-043, UB-044, UB-064, UB-067, UB-093, UB-142, section 6 | licence read 2026-11-29; read from source, not run; shallow clone; 26 skills counted; 20 tags (latest 0.6.18); contributors unknown (the GitHub API was refused) |
| andrej-karpathy-skills | https://github.com/multica-ai/andrej-karpathy-skills | no `LICENSE` file; MIT is claimed in `README.md`, `skills/karpathy-guidelines/SKILL.md` and `.claude-plugin/plugin.json` only (read at `2c60614`) | IDEAS ONLY (it restates a social-media post and names no permission; rewrite and copy nothing; last commit 2026-04-20) | UB-044, UB-067, UB-093, section 6 | file list and README read 2026-11-29; read from source, not run; no tags |
| Anthropic-Cybersecurity-Skills | https://github.com/mukul975/Anthropic-Cybersecurity-Skills | Apache-2.0 (root `LICENSE` read at `54a7988`); skill folders carry their own `LICENSE` files, not read one by one | READ, SEEDS (a community project: its README says "Not affiliated with Anthropic PBC"; 771 of 818 skills name one author; shallow clone, so history and contributors cannot be checked; take its tools and four rewritten skills, not the bulk) | UB-029, UB-064, UB-068, section 6 | licence read 2026-11-29; read from source, not run; 4 tags (v1.0.0 to v1.3.0); about ten skills sampled |
| claude-code-security-review | https://github.com/anthropics/claude-code-security-review | MIT (`LICENSE` read at `0c6a49f`, "Copyright (c) 2025 Anthropic") | LEARN (prompt text may be copied with the notice kept; its README says it is not hardened against prompt injection; its `claudecode/requirements.txt` needs `PyGithub` and `requests`, so it is CI tooling and never part of M2C) | UB-045, section 6 | licence read 2026-11-29; read from source, not run; shallow clone; no tags |
| gstack | https://github.com/garrytan/gstack | MIT (root `LICENSE` read at `306ff23b9`, one commit in its history); `NOTICE.md` lists files derived from Apache-2.0 and MIT works, with texts in `licenses/`; `lib/diagram-render/THIRD-PARTY-LICENSES.md` lists bundled MIT packages and OFL 1.1 fonts | LEARN (copy only with the notices; needs Bun) | UB-045, UB-046, UB-048, UB-068, UB-069, UB-076, UB-093, UB-099, UB-142, UB-143 | licence read 2026-11-27; read from source, not run (its labelled command file was fed to M2C's `decide`) |
| BMAD-METHOD | https://github.com/bmad-code-org/BMAD-METHOD | MIT (root `LICENSE` read at `e435a225`; every version with text in its history is MIT; no nested licence file); name and logos not licensed (`TRADEMARK.md`) | LEARN | UB-043, UB-044, UB-045, UB-056, UB-067, UB-069, UB-093 | licence read 2026-11-27; read from source, not run |
| ECC | https://github.com/affaan-m/ECC | root MIT (read at `4adeee67`, one commit in its history). Nested: `skills/osint-investigation` is CC BY-SA 4.0; `context-and-decisions` (three copies) is MIT, Matt Pocock; `pi/core` and `skills/taste-application/scripts` are MIT | LEARN (check each file) | UB-045, UB-048, UB-064, UB-089, UB-093, UB-099 | root and nested licence files read 2026-11-27 to 29; headers of other files not all checked; read from source, not run |
| humanizer | — | not stated | LEARN | UB-070 | — |
| text-to-cad | https://github.com/earthtojake/text-to-cad | MIT (`LICENSE` read at `981d0f87`, Thompson Labs LLC; `skills/fea/LICENSE` is also MIT). The stress skill uses CalculiX, installed from a `cad-ccx` package [R]; CalculiX's own licence was not read | LEARN (rules and design may be copied with the MIT notice; values from their cited sources). 1,540 commits, 123 author names, 33 tags, last commit 2026-11-26, tests present. Usage stats and crash reports are sent by default and are turned off by `DO_NOT_TRACK=1` or `CAD_TELEMETRY=0` [R: `cad_server/cli/telemetry.py`] | UB-071, UB-072, UB-073, UB-074, UB-165, section 6 | licence read 2026-11-29; read from source, nothing installed or run |
| impeccable | https://github.com/pbakaus/impeccable | Apache-2.0 (`LICENSE` read at `2fc5e1459`); `consent-rules.js` is MPL-2.0 (`NOTICE.md`) | LEARN (Apache notice if code is copied; never the MPL file). 3,967 commits, 109 author names, 73 tags, last commit 2026-11-26, tests present. Hooks, a hosted catalog and a browser extension were not run | UB-029, UB-064, UB-076, section 6 | licence read 2026-11-29; read from source, nothing run |
| taste-skill | https://github.com/Leonxlnx/taste-skill | MIT (`LICENSE` read at `952435f`, holder Leonxlnx). Media carry other terms: `icons-credits.json` lists 928 icons, 462 with `trademark: true`; photos from Wikimedia and Unsplash | LEARN (scripts and ideas; not the media). 328 commits, 10 author names, 30 tags, last commit 2026-11-27, few test files. Its gate and checks are Node scripts started by a Stop hook; none was run | UB-028, UB-029, UB-070, UB-076, section 6 | licence read 2026-11-29; credits files read in part, not audited |
| ui-ux-pro-max-skill | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT (`LICENSE` read at `9086b92`, holder Next Level Builder); `ui-styling` has its own `LICENSE.txt` (not read in full) and `google-font-licenses.json` lists per-font licences | LEARN (ideas first; read a row's source before shipping data). 327 commits, 49 author names, 137 tags, last commit 2026-11-27, tests present. An npm installer exists; it was not run | UB-064, UB-076, UB-093, section 6 | licence read 2026-11-29; read from source, nothing run |
| screenshot-to-code | https://github.com/abi/screenshot-to-code | MIT (`LICENSE` read at `f2e5bbdd`, copyright 2023 Abi Raja) | LEARN (code may be copied with the notice kept; its backend pulls in Playwright, Replicate and Gemini clients, so take rules and small functions only) | UB-077, section 6 | licence read 2026-11-29; read from source, not run |
| diagram-design | https://github.com/cathrynlavery/diagram-design | MIT (`LICENSE` read at `795eec47`); `THIRD_PARTY_LICENSES.md` lists Tabler (MIT), Simple Icons (CC0), log-z/logos (MIT), Devicon (MIT) and Instrument Serif (OFL-1.1); I read only the first part of that file | LEARN (the checker ideas; UB-078 is dropped) | UB-078, UB-147, section 6 | licence read 2026-11-29; read from source, not run |
| archify | https://github.com/tt-a1i/archify | Apache-2.0 (`LICENSE` read at `d6b0f71f`), with `LICENSE-MIT` for commits before the change; its `NOTICE` says it began from Cocoon-AI/architecture-diagram-generator and makes no new patent grant for earlier contributors; `archify/modules/code-analysis` has its own MIT `LICENSE`; `THIRD_PARTY_NOTICES.md` lists brand marks under CC-BY-SA-3.0, CC-BY-SA-4.0 and CC-BY-NC-SA-4.0 plus trademarks: never copy the brand-mark data into a paid product | in use for the book; LEARN (the clone is 2.0 GB because of its history and holds an `archify.zip` that I did not open) | UB-078, section 6 | licence read 2026-11-29; read from source, not run |
| headroom | https://github.com/headroomlabs-ai/headroom | Apache-2.0 (`LICENSE` read at `6a50f22c`; the file has 190 lines, I read its header only); `NOTICE` lists third-party libraries and warns that model weights carry their own licences. The Kompress weights have no licence stated in the repo | LEARN and TEST first (Python and Rust; copy only stdlib-only functions after reading their imports; its anonymous beacon is on by default) | UB-036, UB-075, UB-097, UB-145, UB-146, UB-148, section 6 | licence read 2026-11-29; read from source, not run |
| caveman | https://github.com/JuliusBrussee/caveman | Apache-2.0 (`LICENSE` read at `e74a11c`; `LICENSING.md` says Apache from 3.0.0 on, earlier tags had BSL-1.1 for runtime folders; `engine/pixel/` glyph data is under other licences) | LEARN, port ideas by hand (Go; D14) | UB-033, UB-075, UB-090, UB-097, UB-149, UB-153 | licence read 2026-11-29; engine code read, nothing run; its CLI sends telemetry by default (opt-out) per `SECURITY.md` |
| hyperframes | https://github.com/heygen-com/hyperframes | Apache-2.0 (`LICENSE` read at `4fca68b`); third-party parts in `CREDITS.md`: GSAP Standard License, mediabunny MPL-2.0, a CC-BY model | LEARN, spike | UB-059, UB-079, UB-151, UB-152, UB-153 | licence read 2026-11-29; docs and audit code read, nothing run; pre-1.0 and changes daily, pin a release |
| open-slide | https://github.com/open-slide/open-slide | MIT (`LICENSE` read at `30b9f7f`); `.agents/skills/` holds eight third-party skills with their own licences (`frontend-design` is Apache-2.0, the other seven not read) | LEARN | UB-059, UB-076, UB-080, UB-150, UB-151, UB-153 | licence read 2026-11-29; export code and skills read, nothing run |
| ppt-master | https://github.com/hugohe3/ppt-master | MIT (`LICENSE` read at `63a0367`); its PDF converter imports PyMuPDF (AGPL-3.0); entry scripts fail closed without its attribution files | LEARN, ideas only in practice | UB-080, UB-150 | licence read 2026-11-29; converter entry, integrity gate and image search read, nothing run |
| OpenMontage | https://github.com/OpenMontageInc/OpenMontage | AGPL-3.0 (`LICENSE` read at `2e003e65`) | ideas only | UB-114, UB-158, UB-152, section 6 | licence read 2026-11-29; read from source, not run |
| openvid | https://github.com/CristianOlivera1/openvid | PolyForm Noncommercial 1.0.0 (`LICENSE.md` read at `3cf6c8ab`); `lib/iphone-duo/LICENSE` is a separate MIT file from a third party, not studied | ideas only | section 6 | licence read 2026-11-29; its own site uses Google Analytics, Supabase and Resend [R `layout.tsx`, `package.json`]; read from source, not run |
| academic-research-skills | https://github.com/Imbad0202/academic-research-skills | CC BY-NC 4.0 (root `LICENSE` read at `2788be4`; non-commercial since its first version; `NOTICE.md` adds no other licence) | ideas only | UB-056, UB-070, UB-093, UB-123, UB-130, UB-144 | licence read 2026-11-27; read from source, not run |
| brainless | https://github.com/theswerd/brainless | MIT (`LICENSE` read at `25ee66a2`) | LEARN (capture harness); not for the product UI | UB-162, section 6 | licence read 2026-11-29; read from source, not run |
| awesome-agents, awesome-selfhosted, awesome-harness-engineering lists | https://github.com/kyrolabs/awesome-agents | awesome-agents has no `LICENSE` file at `28f095d8`, so do not copy its text. awesome-selfhosted is CC-BY-SA-3.0 (`LICENSE` read at `34cdc9f` in B19): a list with no code, and share-alike would bind a copy of its text, so ideas only; awesome-harness-engineering not checked | READ (awesome-agents: 248 entries, 15 repos cloned from it in B09; awesome-selfhosted: README read, listed projects not opened) | B09 rows below, UB-164, section 6 | awesome-agents checked 2026-11-29; awesome-selfhosted licence read 2026-11-29 |
| sofagent, SEC-bench, context-mode, E2B and Sandbox SDK, Arize Phoenix, Manifest | — | not examined | not examined | — | — |
| Orca AI Incident Archive | https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive | CC BY 4.0 (`LICENSE` read at `a0d118c`): covers the compilation, classification and written analysis; linked sources stay their owners'; the scripts have no licence of their own | USE the data with attribution (suggested citation in its `LICENSE`); scripts are ideas only. Not the `orca` of B07 (`stablyai/orca`, MIT). Its README says 417 records and `docs/data-quality.md` still says 313. 64 commits, two committer names, first commit 2026-09-18 | UB-030, UB-163, UB-164, section 6 | licence read 2026-11-27; read from source (the JSON parsed, nothing run); primary sources not opened |
| SkillsBench | https://github.com/benchflow-ai/skillsbench | Apache-2.0 (`LICENSE` read at `2adce5a`) for the repository's own files. 27 identical bundled `LICENSE.txt` files give Anthropic's all-rights-reserved terms for copied docx, pdf, pptx and xlsx skills; other bundled skills carry their own (MIT: lean4, Vercel web-interface-guidelines, SimPO) | LEARN (its scripts and docs may be copied with the Apache notice; never copy the bundled skills; its runner needs benchflow, Docker or Modal and API keys, so it was not run) | UB-016, UB-029, UB-031, UB-093, UB-164, section 6 | licence read 2026-11-27; read from source, not run; the licences of per-task data were not audited |
| LLMLingua | https://github.com/microsoft/LLMLingua | MIT (`LICENSE` read at `2c6af3f`, Microsoft). Model weights and datasets come from Hugging Face and are not in the repository: not checked | TEST first (backend only; M2C is barred by D14). 91 commits, 20 contributors, CI on Python 3.9 to 3.11 | UB-075, UB-164, section 6 | licence read 2026-11-27; read from source, not run; model licence unchecked |
| Quarterdeck | https://github.com/shannonbay/Quarterdeck | Apache-2.0 (`LICENSE` read at `8903dff9`) | LEARN | UB-028, UB-105, UB-154, UB-159, UB-160 | licence read 2026-11-29; read from source, not run; PRIVACY.md says it checks GitHub for updates every 6 hours |
| Aider | https://github.com/Aider-AI/aider | Apache-2.0 (`LICENSE.txt` read at `5dc9490b`) | LEARN | UB-034, UB-075, UB-157 | licence read 2026-11-29; read from source, not run; opt-in PostHog and Mixpanel analytics [R `analytics.py`] |
| SWE-agent | https://github.com/SWE-agent/SWE-agent | MIT (`LICENSE` read at `3ea751c0`) | LEARN | UB-156 | licence read 2026-11-29; read from source, not run |
| nanocoder | https://github.com/Nano-Collective/nanocoder | MIT (`LICENSE.md` read at `97b8b6de`) | LEARN | UB-031 | licence read 2026-11-29; read from source, not run |
| Open-RAG-Eval | https://github.com/vectara/open-rag-eval | Apache-2.0 (`LICENSE` read at `e05341bc`) | LEARN (rubrics only) | UB-056, UB-161 | licence read 2026-11-29; read from source, not run |
| agentic-context-engine | https://github.com/kayba-ai/agentic-context-engine | Apache-2.0 (`LICENSE` read at `3a319831`) | ideas only (section 6) | section 6 | licence read 2026-11-29; read from source, not run |
| Hindsight | https://github.com/vectorize-io/hindsight | MIT (`LICENSE` read at `9f471cdb`) | LEARN (eval layout) | UB-106 | licence read 2026-11-29; read from source, not run; tracing and metrics modules not read |
| OpenConnector | https://github.com/oomol-lab/open-connector | modified Apache-2.0 (`LICENSE.txt` read at `ffcc355d`): a hosted-connector-service limit; its own text says releases up to 1.9.4 stay plain Apache-2.0, so pin or get a legal read before copying | ideas only for now | section 6 | licence read 2026-11-29; read from source, not run |
| Ordewell | https://github.com/ordewell/ordewell | Apache-2.0 (`LICENSE` read at `42ab90d8`) | READ | section 6 | licence read 2026-11-29; read from source, not run; headers of two files read |
| Concord MCP | https://github.com/Get-Concord-AI/concord-mcp | MIT (`LICENSE` read at `ef3368b5`) | READ | section 6 | licence read 2026-11-29; read from source, not run |
| Firecrawl | https://github.com/firecrawl/firecrawl | AGPL-3.0 at the root (`LICENSE` read at `cb8e1c09`); SDK folders carry MIT files | ideas only | section 6 | licence read 2026-11-29; code not read |
| Plandex | https://github.com/plandex-ai/plandex | MIT (`LICENSE` read at `e2d77207`) | not studied | section 6 | licence read 2026-11-29; last commit 2025-10-03; code not read |
| Aeon | https://github.com/aeonfun/aeon | MIT (`LICENSE` read at `d6c66c0d`) | not studied | section 6 | licence read 2026-11-29; code not read |
| codealmanac | https://github.com/AlmanacCode/codealmanac | Apache-2.0 (`LICENSE.md` read at `0f153501`) | not studied | section 6 | licence read 2026-11-29; code not read |
| data-to-paper | https://github.com/Technion-Kishony-lab/data-to-paper | MIT (`LICENSE` read at `81df14c4`) | not studied | section 6 | licence read 2026-11-29; last commit 2025-07-19; code not read |
| rune | https://github.com/anomalyco/rune | MIT (`LICENSE` read at `7a7ed14e`); bundles OFL fonts, BSD cursors and vendored patched crates with their own licences (`THIRD_PARTY_NOTICES.md`) | STUDY ONLY (a Rust GPU UI framework; nothing adopted; no release tags, pre-release) | UB-094 | licence read 2026-11-30; read from source, not run |
| ruflo | https://github.com/ruvnet/ruflo | MIT (`LICENSE` read at `3f2a40a2f`) | IDEAS, small ports of methods; do not install (section 6) | UB-035, UB-041, UB-048, UB-166, UB-167, UB-170 | licence read 2026-11-30; read from source, not run; the vendored `midstream` files are not covered by this reading |
| midstream (AIMDS) | — | not read | UNKNOWN until read | UB-166 | — |
| Mika | https://github.com/wangzan101/Mika | Apache-2.0 (`LICENSE` read at `30bbf84d`); ships GPL-2.0-or-later PRoot (patched), LGPL-3.0-or-later talloc and an Alpine root file system with GPL, LGPL and MPL packages (`licenses/THIRD_PARTY_NOTICES.md`) | IDEAS; code only from Mika's own Kotlin; anything under `tools/sandbox/` is ideas only | UB-036, UB-037, UB-048, UB-064, UB-121, UB-160, UB-168, UB-169 | licence and third-party notices read 2026-11-30; read from source, not run |

## 8. Decision log

Every change of status, and every general decision about this backlog. `--set-status` adds the rows for status changes.

| Date | ID | Change | Note |
|---|---|---|---|
| 2026-11-24 | — | batch B01 created | all features start as candidate; the SX series is excluded as done |
| 2026-11-24 | — | batch B02 created | rust-anything and fast-anything added as optional tooling; Appendix A (`MG-Z04`, `MG-Z10`) edited to match |
| 2026-11-26 | — | batch B03 created | five reference repos read and their licences recorded; the review's recommendations applied: existing entries extended in place (UB-014 to UB-018, UB-030, UB-031, UB-045, UB-048, UB-056, UB-068), UB-084 added, eight items recorded in section 6. Other chapters not edited |
| 2026-11-26 | — | batch B04 created | four reference repos (gemini-cli, hermes-agent, mistral-vibe, codex) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-028, UB-033, UB-036, UB-037, UB-038, UB-042, UB-048, UB-064, UB-075), UB-085 to UB-087 added, 18 rows added to section 6. Other chapters not edited |
| 2026-11-26 | — | batch B05 created | four reference repos (OpenCode, Pi, Tenuo, Prismor) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-016, UB-036, UB-039, UB-041, UB-042, UB-046), UB-088 to UB-094 added, UB-095 added as my own idea, 24 rows added to section 6. Other chapters not edited |
| 2026-11-26 | — | batch B06 created | four reference repos (sandbox-runtime, codebase-memory-mcp, Django, Argus) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-006, UB-012, UB-019, UB-021, UB-032, UB-034, UB-035, UB-040, UB-045, UB-087, UB-092), UB-096 added, 15 rows added to section 6 and 3 existing rows cross-linked. Other chapters not edited |
| 2026-11-26 | UB-035 | candidate -> parked | the repo read as Argus is a recon toolkit with no MCP content, not the tool the entry wants; reopen when you name the right repo (batch B06) |
| 2026-11-27 | — | batch B07 created | six reference repos (open-code-review, mixdog, cordum, preloop, caura, orca) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-028, UB-037, UB-039, UB-042, UB-043, UB-045, UB-049, UB-075, UB-086, UB-087), UB-097 to UB-100 added, 21 items recorded in section 6. Other chapters not edited |
| 2026-11-27 | — | batch B08 created | six memory repos (Mnemosyne, MemoSync, agentmemory, mempalace, claude-mem, Graphiti) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-047, UB-048, UB-050, UB-051), UB-101 to UB-105 and UB-107 added, UB-106 added as my own idea, 14 rows added to section 6. Other chapters not edited; `MT-M01`, `MT-M02` and `MT-M03` need a decision (see UB-047 Notes and UB-101, UB-102) |
| 2026-11-27 | — | batch B09 created | five reference repos (webcmd, crawl4ai, agent-desktop, browser-use, Agent-Reach) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-007, UB-048, UB-052 rewritten, UB-054, UB-086, UB-092), UB-053 dropped, UB-108 to UB-112 added, 18 rows added to section 6 and 3 updated, 5 rows of section 7 filled in. Other chapters not edited |
| 2026-11-27 | UB-053 | candidate -> dropped | crawl4ai as a library is not wanted: 34 listed dependencies, none allowed in the M2C client (D14), no egress policy of its own for a library user, and a server with a history of code-execution and SSRF advisories. What is worth taking is in UB-007 step 4 (fetch checklist), UB-052 step 5 (schema replay), UB-110 (block-page warning) and section 6 (BM25 filter, adaptive stop). Reopen if a reader is needed that trafilatura cannot give (batch B09) |
| 2026-11-29 | — | batch B10 created | five reference repos (UNCUT, OpenHands, zeroshot, Ouroboros, Nightshift) read and their licences recorded; the review's decision column was empty, so its recommendations were taken as the decisions: existing entries extended in place (UB-028, UB-037, UB-042, UB-043, UB-044, UB-046, UB-048, UB-064, UB-086), UB-113 to UB-120 added, 20 rows added to section 6, sources register rows replaced. Corrections made: the zeroshot licence is MIT, and UB-044 no longer credits Ouroboros and Nightshift for plan mode. Other chapters not edited |
| 2026-11-29 | — | batch B11 created | four reference repos (blender-skills, hyperresearch, OpenMAIC, ponytail) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-031, UB-045, UB-056, UB-057, UB-058, UB-060, UB-061, UB-062, UB-063, UB-064, UB-093), UB-121 to UB-124 added, UB-125 added as my own idea, UB-055 dropped and UB-059 parked (premises wrong), 15 rows added to section 6, one sentence added to the recipe in section 3. Other chapters not edited |
| 2026-11-29 | UB-055 | candidate -> dropped | generic checklists in the five skills read, and the pack needs a BlenderMCP that runs unsandboxed Python; no Blender use case found; reopen when one is named (batch B11) |
| 2026-11-29 | UB-059 | candidate -> parked | the build workbench already has click-to-element chat (W6.5) and MiniMe has no slide renderer to apply it to; reopen when slides are rendered (batch B11) |
| 2026-11-29 | — | batch B12 created | four skills repos (marketingskills, scientific-agent-skills, anthropics/skills, mattpocock/skills) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-029, UB-031, UB-042, UB-043, UB-045, UB-058, UB-061, UB-064, UB-065, UB-066, UB-067, UB-093), UB-126 to UB-135 added, eleven items recorded in section 6. UB-065's open question answered (the Growth roles exist under other names). Other chapters not edited |
| 2026-11-29 | — | batch B13 created | six memory repos (Zep, Mem0, Letta, Cognee, ZizkaDB, OpenViking) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-009, UB-042, UB-046, UB-047, UB-048, UB-049, UB-051), UB-136 to UB-141 added, eleven rows put in section 6, the per-repo licence rows in section 7 filled in |
| 2026-11-29 | — | batch B14 created | four reference repos (agent-skills, andrej-karpathy-skills, Anthropic-Cybersecurity-Skills, claude-code-security-review) read and their licences recorded; the review's decision column was empty, so its recommendations are applied as the decisions: existing entries extended in place (UB-028, UB-029, UB-043, UB-044, UB-045, UB-064, UB-067, UB-068, UB-093), UB-142 added, 13 rows added to section 6, four rows of section 7 updated. Other chapters not edited. Licence trap found: the Karpathy repo has no LICENSE file, so UB-067's "MIT as reported" no longer holds |
| 2026-11-29 | — | batch B15 created | four reference repos (gstack, BMAD-METHOD, ECC, academic-research-skills) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-043, UB-044, UB-045, UB-046, UB-048, UB-056, UB-064, UB-067, UB-068, UB-069, UB-070, UB-076, UB-089, UB-093, UB-099, UB-123, UB-130, UB-142), UB-143 and UB-144 added, section 6 rows corrected and added; the security-officer idea in UB-069 dropped; no status changed |
| 2026-11-29 | — | batch B16 created | four reference repos (screenshot-to-code, diagram-design, archify, headroom) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-036, UB-075, UB-077, UB-097), UB-078 dropped, UB-145 to UB-148 added (UB-146, UB-147 and UB-148 are my own ideas built on what was read), 16 rows added to section 6 and 4 rows updated in section 7. Other chapters not edited; `MG-Z02` would get a note if UB-148 is accepted |
| 2026-11-29 | UB-078 | candidate -> dropped | Dropped in B16. The repo has 52 type files (not 51): per-type specs for an agent that hand-places SVG. MiniMe draws Mermaid, which keeps a text source and a lint (agents/architecture_diagrammer.py, utils/mermaid_lint.py). archify is already used for the book, not the product. What survives: the self-check idea, as UB-147. Reopen if users ask for poster-style diagrams that Mermaid cannot draw, or bring draw.io, Excalidraw or PlantUML files. |
| 2026-11-29 | — | batch B17 created | four reference repos (caveman, hyperframes, open-slide, ppt-master) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-033, UB-059, UB-075, UB-076, UB-079, UB-080, UB-090, UB-097), UB-149 to UB-153 added (UB-151 and UB-152 are my own ideas built on what was read), UB-080 closed, fifteen rows added to section 6 and four rows updated in section 7. Other chapters not edited |
| 2026-11-29 | UB-080 | candidate -> done | reading note written in batch B17; follow-ups are UB-076, UB-150, UB-151 |
| 2026-11-29 | — | batch B18 created | four requested repos (OpenMontage, openvid, brainless, the awesome-agents list) and 15 repos from that list read and their licences recorded; the review's recommendations applied as the decisions: entries extended in place (UB-028, UB-031, UB-034, UB-056, UB-075, UB-087, UB-105, UB-106), short paragraphs added to UB-114 and UB-152 instead of duplicates, old drafts UB-154 and UB-156 to UB-162 added as UB-154 and UB-156 to UB-162, UB-155 added as UB-155 (my own finding), 21 rows added to section 6, 15 rows added to section 7 and 3 rewritten. Six corrections to the review recorded in the batch intro. Other chapters not edited; the Menux guide's §5.1, §5.4 and §6.4 need a decision if UB-159 or UB-160 is accepted |
| 2026-11-29 | — | batch B19 created | four reference repos (awesome-selfhosted, Orca AI Incident Archive, SkillsBench, LLMLingua) read and their licences recorded; the decision table was not filled in, so the review's recommendations were applied as the decisions: existing entries extended in place (UB-016, UB-029, UB-030, UB-031, UB-075, UB-093), UB-163 and UB-164 added, 18 rows added to section 6. Other chapters not edited |
| 2026-11-29 | — | batch B20 created | four reference repos (text-to-cad, impeccable, taste-skill, ui-ux-pro-max-skill) read and their licences recorded; the decision table was not filled in, so the review's recommendations were applied as the decisions: existing entries extended in place (UB-028, UB-029, UB-064, UB-070, UB-071, UB-072, UB-073, UB-074, UB-076, UB-093), UB-165 added, 15 rows added to section 6, two section 7 rows replaced by four. Other chapters not edited |
| 2026-11-30 | — | batch B21 created | three reference repos (rune, ruflo, Mika) read and their licences recorded; the review's recommendations applied as the decisions: existing entries extended in place (UB-031, UB-035, UB-036, UB-037, UB-041, UB-048, UB-064, UB-093, UB-094, UB-100, UB-121, UB-160), UB-166 to UB-170 added, nine items recorded in section 6. Three ideas were folded into batches B09 to B20 instead of becoming new entries: the number and quote check into UB-121, the approval rules into UB-160, and the hidden-character cleaning stays with UB-154. All new entries start as candidate. Other chapters not edited. |

## Batch B01 (2026-11-24): Upgrade plan and verified spec of 21 Nov 2026, minus the finished SX series

*Source documents:* the upgrade plan, the verified upgrade spec and the MiniMe fix patch guide (all three in the person's hands), plus a re-check of the code at MiniMe `cd0bc23`. Where the plan and the spec disagree, the spec (which checked the code) wins. Every feature starts as `candidate`. The two documents' own recommendation is noted in **Notes.** where they gave one.

### UB-001: Move the web app from Next.js 14 to a supported line (L)

> Next 14.2.35 gets no more fixes; move to 16.x with React 19, new Sentry and Mermaid, before the accepted-risk lines expire.

**Product** MiniMe · **Source** Plan S2, Spec U3, fix guide section 7 · **Status** candidate · **Depends** — · **Decision** Target line: 16.x (Active LTS) or 15.5.x (Maintenance LTS) · **Evidence** [V✓] [W] [GK]

**What.** Replace `next 14.2.35` and `react 18.3.1` with a supported Next line (the plan prefers 16.x; 15.5.x is a smaller step but also needs React 19), together with `eslint-config-next`, `@sentry/nextjs` above 10.76.1 and `mermaid` above 12.1.0.

**Why.** Next 14.x is not a supported line, so every future advisory has no fix. Today 12 `next` and 2 `postcss` findings sit in `.github/audit-allowlist.txt` as accepted until **2027-02-21** [V✓]; after that date the `dependency-audit` job fails. Real exposure today is low: no `'use server'`, `next/image`, `use cache` or `beforeInteractive`, and the middleware only refreshes the Supabase session [V per spec].

**Where.** `frontend/package.json` and lockfile; `frontend/next.config.js` (a `webpack:` hook, Sentry options, and the `securityHeaders.js` module from `SX-28`); `frontend/middleware.js`; `frontend.Dockerfile` (three stages on `node:20-slim` [V✓]); `patches/react-window+2.3.0.patch` (applied by `postinstall` with `patch-package`); `scripts/vendor-pyodide.mjs`; the CI `frontend-lint` job; `.github/audit-allowlist.txt`.

**How.**

1. On a branch, record a baseline: `npm ci`, `npm run build`, `npm run lint`, `npm test`.
2. On the day, run `npm view next dist-tags` and take the newest Active-LTS patch (the spec saw 16.4.6 needed on 21 Nov; anything from 16.2.0 before 16.3.6 has an `ImageResponse` RCE).
3. Move to React 19 and read each UI dependency's `peerDependencies`: `@react-three/fiber`, `@react-three/drei`, `recharts`, `reactflow`, `@codesandbox/sandpack-react`, `react-force-graph-2d`, `react-window`, `@xterm/*`. Expect a major bump for the three.js pair [GK].
4. Read Next's **official** upgrade guide, not memory. Leads to confirm: `cookies()` and `headers()` become async (`app/page.js`, `middleware.js`); `middleware` may be renamed `proxy`; the default bundler may change; `next lint` may be removed, which breaks the `lint` script and the CI job [GK].
5. Re-apply and re-verify the `react-window` patch; re-run `vendor-pyodide.mjs` and confirm `public/pyodide/` loads.
6. Move `frontend.Dockerfile` off `node:20-slim` (CI already uses Node 22.22.0).
7. Bump Mermaid and check `MermaidDiagram.jsx`; bump Sentry.
8. Delete the 14 `next` and `postcss` lines from the allow-list in the same patch (the job fails on a line whose finding is gone).

**Done when.** `npm audit --omit=dev --audit-level=high` is clean; on staging the smoke list passes: sign-in, workspace load, a notebook generation, each preview iframe (`PreviewPane`, `UrlPreview`, `WireframePreview`, `ArtifactRenderer`), a Mermaid diagram, the 3D views, the terminal, the Pyodide runner and a Sentry test event.

**Notes.** **Deadline 2027-02-21** unless the allow-list is renewed on purpose. Until it lands: keep authorization out of `middleware.js`; do not adopt Server Actions, `next/image` or Cache Components. After it lands, CSP nonces can be reconsidered (UB-012). Plan this as several patches, one per step above.

### UB-002: Decide Pillow against moviepy, then act (M)

> 59 Pillow findings are accepted only because moviepy needs Pillow below 12; pick keep, test Pillow 13, or drop moviepy.

**Product** MiniMe · **Source** Fix guide D-1, Spec 2.1 · **Status** candidate · **Depends** — · **Decision** D-1: (a) keep and re-accept, (b) test Pillow 13, (c) stop using moviepy · **Evidence** [V✓] [T]

**What.** `pillow 11.3.0` has many advisories; every fix is 12.1.1 or newer, but `moviepy 2.2.1` (already the newest) requires `pillow<12`. Choose one of three options and carry it out.

**Why.** The allow-list holds 59 Pillow lines expiring **2027-02-21** [V✓]. Pillow is used only by the video overview builder.

**Where.** `backend/requirements.txt` (`pillow`, `moviepy`); `backend/agents/video_overview_builder.py` imports `moviepy` and `PIL` [V✓]; `backend/tests/unit/test_agent_video_overview_builder.py`; the allow-list.

**How.**

1. Default is (a): keep the pin and renew the lines for at most 90 days, on purpose.
2. For (b): in a scratch environment install Pillow 13 with `moviepy` using no-deps; run the unit test; render one real overview; check the `guardrails-ai` ceilings in `requirements.txt`.
3. For (c): replace the rendering step (see UB-079) and remove both packages.
4. Delete exactly the allow-list lines that the chosen option fixes.

**Done when.** `pip-audit` shows no Pillow finding, or the renewed lines carry a new reason and an expiry of at most 90 days.

**Notes.** **Deadline 2027-02-21.** If UB-079 replaced moviepy, the constraint would disappear (unverified).

### UB-003: Move e2b, bracex and wcmatch together (M)

> The wcmatch fix needs e2b 2.64 and bracex 3.2; three pins must move as one.

**Product** MiniMe · **Source** Fix guide D-2 · **Status** candidate · **Depends** — · **Decision** D-2: accept 24 minor versions of e2b API change, or keep accepting the finding · **Evidence** [V✓] [T]

**What.** `wcmatch 11.2` needs `e2b 2.64.0` (repo has 2.30.0) and `bracex 3.2.x` (repo has 3.0); they resolve together [T].

**Why.** One allow-list line (`GHSA-53PM-WGXF-C6QF`) expires **2027-02-21**.

**Where.** `backend/requirements.txt`; `e2b` is imported by `backend/agents/sandbox_tester.py`, `backend/agents/static_scan.py` and `backend/eo/mech_validator.py` [V✓].

**How.**

1. Read the e2b changelog between 2.30 and 2.64 for breaking changes in what those three files call.
2. Bump the three pins in a scratch virtualenv; run `cd backend && pytest tests/unit tests/static -q` and the integration tests if a database exists.
3. Run one real sandbox run if an E2B key is available (say so if not).
4. Delete the allow-list line.

**Done when.** The tests pass and the allow-list line is gone with the audit still green.

**Notes.** Falls back to renewing the line if the API change is too large.

### UB-004: Put the Caddy config in the repo and set the edge limits (M)

> The proxy config is not in either repo; commit it, then add a body-size limit, HSTS and edge rate limits.

**Product** MiniMe · **Source** Spec U4 and U5.4, Plan S3 and S5 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [GK]

**What.** A reviewed copy of the production Caddy configuration under a new folder (for example `deploy/`), and the proxy-level limits the app cannot do for itself.

**Why.** No Caddyfile exists in `MiniMe` [V✓: none found, no `deploy/` folder]. So headers, body limits and caching at the proxy are unknown, and `SX-28` deliberately left HSTS to the proxy.

**Where.** New `deploy/Caddyfile` and a short `deploy/README.md`; app caps in `backend/api/uploads.py` (`IMPORT_MAX_BYTES` 10 MB, `PDF_MAX_BYTES` and `VOICE_MAX_BYTES` 25 MB by default [V✓]).

**How.**

1. **You supply** the current Caddy configuration (remove secrets).
2. Commit it with a README saying how it is deployed.
3. Add `request_body { max_size ... }` above the app caps so oversize bodies stop at the edge.
4. Add HSTS at the proxy.
5. Add edge rate limiting: Caddy core has none, a module is needed, so read the current docs first [GK].
6. Find out whether Caddy or a CDN caches RSC responses (the plan's open question about RSC cache poisoning).

**Done when.** A 1 GB upload is refused at the proxy; a header scan shows HSTS plus the four headers from `SX-28`; the config is reviewed like code.

**Notes.** Needs information only you have. Belongs with UB-005 as one session.

### UB-005: Block cloud-metadata and link-local addresses at the host firewall (S)

> Defence in depth for the SSRF fix: the backend container cannot reach 169.254.169.254 even if a check has a bug.

**Product** MiniMe · **Source** Spec U1.7, Plan S1, fix guide section 6 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V] [GK]

**What.** A firewall rule on the host (or the provider's network settings) that stops the backend container reaching `169.254.169.254` and the link-local range.

**Why.** `url_guard` (`SX-04`, `SX-05`) is the first line; a second, independent line means a validator bug is not fatal. It also answers the plan's open question: can the backend host reach cloud metadata at all?

**Where.** The host, not the repo. A note belongs in `deploy/README.md` once UB-004 exists.

**How.**

1. From inside the backend container, try to reach the metadata address and record the result.
2. Add the rule in the way your host supports (container network chain or the provider's firewall).
3. Repeat the test; it must now fail.

**Done when.** The before and after tests are written down and the rule is documented.

**Notes.** Needs your hosting details; nothing to build in the repo.

### UB-006: Run URL fetches behind an egress proxy or in the sandbox (M)

> Optional extra layer: do the risky fetching in the E2B sandbox or behind a proxy that enforces the same rules.

**Product** MiniMe · **Source** Plan S1 (defence in depth), sandbox-runtime `docs/srt-proxy.md` (Apache-2.0, read at `0bbebed0`) [R] · **Status** candidate · **Depends** — · **Decision** Worth the complexity next to UB-005? · **Evidence** [V✓] [R] [U]

**What.** Move `safe_get` and `safe_stream` traffic out of the backend process, either into the existing E2B sandbox or through an egress proxy that applies the same address rules (the M2C `netproxy` is a model).

**Why.** Even with the firewall, a bug in the in-process guard would run with the backend's network. A separate process or machine contains it.

**Where.** `backend/utils/url_guard.py`; callers `agents/web_clipper.py` and `agents/component_spec_lookup.py`; `m2c/src/m2c/sandbox/netproxy.py` as a reference.

**How.**

1. Pick: sandbox per fetch (the code already notes E2B cold-start cost for tools [V]) or one long-lived proxy.
2. Put the choice behind the `safe_get` interface so callers do not change.
3. Keep `url_guard` checks in front as well.
4. If you choose the proxy, copy the split that sandbox-runtime calls its external-decider mode: the proxy holds no policy and asks a separate process about each request, so a bug in the proxy cannot loosen the policy, and a request is forwarded only on a well-formed allow (its docs say the proxy fails closed) [R `docs/srt-proxy.md`]. Here `url_guard` would be the decider. Take the shape, not the files: it is TypeScript on Node [U].

**Done when.** With the in-process checks disabled in a test, a fetch of an internal address still fails. With the decider stopped, the proxy refuses every request.

**Notes.** Probably not worth it if UB-005 is done; keep as an option. Step 4 was added in B06.

### UB-007: Audit every other server-side fetch of a user-influenced URL (M)

> Find any remaining fetch whose URL comes from a user, a search result or a server reply, and route it through url_guard.

**Product** MiniMe · **Source** Plan S1 ("other fetchers"), MCP spec guidance [W], crawl4ai `SECURITY.md` advisories (Apache-2.0 plus an attribution clause, read at `4e4bab5d`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [W] [R]

**What.** A written audit plus fixes. The clip, video and datasheet paths are done (`SX-06` to `SX-08`); this covers the rest.

**Why.** The plan lists webhooks, link previews, image fetches and MCP metadata URLs as possible paths. At `cd0bc23` these files still call `requests`, `httpx` or `urlopen` [V✓ grep]: `eo/mcp_client.py`, `agents/academic_search.py`, `utils/web_search.py`, `api/routes/workspace_data.py`, `api/deps.py`, `agents/calendar_agent.py`, `utils/llm_client.py`, `utils/embedding.py`, `eo/integrations.py`, `agents/web_researcher.py`, `agents/pagespeed_agent.py`, `agents/deploy_agent.py`. From the call lines most look like fixed vendor hosts, but that was not read file by file.

**Where.** The files above, and `eo/mcp_client.py` for URLs a server hands back.

**How.**

1. For each file write one row: where the URL comes from (constant, user, search result, server reply) and whether it is trusted.
2. Move every untrusted one to `safe_get` or `safe_stream`.
3. Add a static test that fails when a new bare `requests.get` with a variable URL appears outside a short allow-list of files.
4. Use crawl4ai's advisory list as a second checklist of fetches that sit beside the main one and escaped its guard: `robots.txt`, sitemaps, link previews and other `HEAD` requests, cache-freshness checks, a TLS certificate fetch, the redirect hops of a file download such as a PDF, webhook URLs, and proxy settings [R `SECURITY.md`, `crawl4ai/egress_policy.py` docstring]. Add one row to the table of step 1 for each class: where MiniMe has it, or `none`. Give `yt-dlp` and `youtube-transcript-api` a row each, because they do their own networking [V✓ `backend/requirements.txt`].

**Done when.** The table is in the report, no untrusted-URL fetch is left outside `url_guard`, and the static test passes.

**Notes.** The crawl4ai list is a checklist only; its code is not used (UB-053 is dropped). Its docstring says the library has no egress policy of its own for a user of the library, and its advisories from 0.8.0 to 0.9.0 are where the classes in step 4 come from [R].

### UB-008: Per-user ingest quotas (M)

> One user cannot run unlimited clips, videos, imports, PDFs and voice notes: a quota that answers 429 with Retry-After.

**Product** MiniMe · **Source** Spec U5.5, Plan S5 · **Status** candidate · **Depends** — · **Decision** D-3: the limits per kind · **Evidence** [V✓]

**What.** A dependency `enforce_ingest_quota(user_id, kind)` that counts calls per user, kind and window and returns HTTP 429 with `Retry-After`.

**Why.** Each ingest costs an outbound fetch plus model work, so abuse is also a cost attack on the COGS target. There is no shared limiter today; the existing ones are specific (`code_runs.py`, device pairing, `eo/concurrency_gate.py`).

**Where.** `backend/api/routes/notebooks.py` (the clip, video, import, pdf and voice handlers); `backend/eo/devices.py` has a `RateLimited` error [V✓] and, per the spec, uses the `memory.bus` Redis store; `backend/api/uploads.py` for the size caps.

**How.**

1. Read how `eo/devices.py` stores its counters and reuse that pattern.
2. Write the dependency with per-kind limits from environment settings.
3. Add it to the five routes.
4. Return a clear message and `Retry-After`.

**Done when.** The N+1th ingest in the window returns 429; the window rolls; two users do not affect each other; tests cover all three.

### UB-009: Daily ingest cost cap tied to the usage ledger (M)

> Refuse an ingest when the user's pool or day budget is spent, so ingestion cannot push COGS past the 45% target.

**Product** MiniMe · **Source** Spec U5.6; Cognee `modules/improve/admission.py` (Apache-2.0, read at `1961133`) [R] · **Status** candidate · **Depends** UB-008 · **Decision** D-3: a cost model per ingest kind · **Evidence** [V✓] [R] [U]

**What.** Before an ingest starts, estimate its cost and call the ledger; refuse with a clear message when the budget is gone; record the real cost after.

**Why.** Quotas by count (UB-008) do not stop a few very expensive ingests.

**Where.** `backend/eo/usage_ledger.py` (`check`, `commit`, `usage_summary` exist [V✓]); `docs/usage-ledger-call-sites.md`; the five ingest routes.

**How.**

1. Measure typical cost per kind (UB-018 helps).
2. Call `check` with the estimate before the work; `commit` the real usage after.
3. Show the user a plain message when refused.

**Done when.** A user near the cap is refused before any outbound fetch; the ledger shows the ingest rows.

**Added in B13 (background jobs, not only ingests).** Cognee asks a check that the host registers before its automatic improve job runs: the check is async, answers whether to go on and gives a reason string, and a failure inside it must never reach the caller (`cognee/modules/improve/admission.py`, Apache-2.0, read at `1961133`) [R]. Make the `check` of step 2 the one gate for every background job that calls a model, not only for ingests: the Menux queue extraction (UB-048), the consolidation job (UB-101, UB-105), the recall test of UB-136 and the MiniMe analysers. A refused job writes its reason to the ledger and is skipped without an error; if the ledger cannot be reached the job is skipped as well, because a skipped background job costs nothing and an unbounded one does [U]. The book already has the per-ingest cap here; this only widens who must ask first.

### UB-010: Cap voice length before transcribing (S)

> Only file size is capped on voice notes; refuse long recordings before faster-whisper starts.

**Product** MiniMe · **Source** Spec U5.3, fix guide (patch 23 left unused) · **Status** candidate · **Depends** — · **Decision** D-3: the maximum duration · **Evidence** [V✓]

**What.** Read the duration of the uploaded audio and refuse it above a limit with HTTP 400.

**Why.** A small compressed file can hold hours of audio; transcription time and cost follow duration, not bytes. `VOICE_MAX_BYTES` is 25 MB by default [V✓].

**Where.** The `/notes/voice` handler in `backend/api/routes/notebooks.py` and the transcription call behind it (find it with `grep -rn faster_whisper backend`).

**How.**

1. Probe duration cheaply (a media library or `ffprobe`) [GK].
2. Add a named constant, environment-overridable, in `api/uploads.py`.
3. Test with a generated short silent file under and over the limit.

**Done when.** An over-long file gets a clear 400 and the transcriber is never called.

### UB-011: Re-set the size caps with a cost model (S)

> The caps from the fix series are placeholders; set them from measured cost.

**Product** MiniMe · **Source** Fix guide D-3 · **Status** candidate · **Depends** — · **Decision** D-3 · **Evidence** [V✓]

**What.** Review and justify every cap. At `cd0bc23`: `CLIP_MAX_BYTES` 5,000,000 (`agents/web_clipper.py`), `DATASHEET_MAX_BYTES` 25,000,000 (`agents/component_spec_lookup.py`), `IMPORT_MAX_BYTES` 10,000,000, `PDF_MAX_BYTES` 25,000,000, `VOICE_MAX_BYTES` 25,000,000 (`api/uploads.py`, env-overridable), `PDF_MAX_PAGES` 500, `PDF_MAX_CHARS` 2,000,000 (`agents/pdf_ingestor.py`) [V✓].

**Why.** The fix guide said these were placeholders because no cost model existed.

**Where.** The files above and UB-018's measurements.

**How.**

1. After UB-018 and UB-009, take cost per task from the ledger.
2. Choose values per kind and write them in one table in the docs.
3. Keep the environment overrides.

**Done when.** Each value has a stated reason.

### UB-012: Turn the report-only CSP into an enforced one (M)

> Collect violation reports for a week, fix them, then enforce the policy from SX-29.

**Product** MiniMe · **Source** SX-29 follow-up, Plan S3, Spec U4.4, Django `django/middleware/csp.py` and `django/views/decorators/csp.py` (BSD-3-Clause, read at `baa7a809`) [R] · **Status** candidate · **Depends** — · **Decision** D-7: where CSP reports go (Sentry report URL or a small endpoint) · **Evidence** [V✓] [R] [U]

**What.** `frontend/securityHeaders.js` sends `Content-Security-Policy-Report-Only` and reads `CSP_REPORT_URI` at build time; without it no `report-uri` is sent [V✓]. This feature collects reports and switches to enforcing.

**Why.** A report-only policy protects nothing.

**Where.** `frontend/securityHeaders.js`, `frontend/next.config.js`, its test `frontend/app/lib/__tests__/securityHeaders.test.mjs`, `frontend.Dockerfile` (copies the module, `SX-28b`).

**How.**

1. Decide where reports go (D-7) and set `CSP_REPORT_URI` for the build.
2. Run on staging for about a week and load every preview type, the Pyodide worker, Sentry and Pusher.
3. Fix each violation by adjusting the policy or the code.
4. Enforce in two stages. Django's CSP support runs an enforced policy and a stricter report-only policy side by side, and either can be replaced for one view [R]. MiniMe enforces only `frame-ancestors 'none'` today; its report-only policy already holds `object-src 'none'` and `base-uri 'self'` and has no `form-action` [V✓ `securityHeaders.js`]. Stage one: add `form-action 'self'` to the report-only policy; once the reports are clean, move it, `object-src` and `base-uri` into the enforced header. First check that the srcDoc previews, which inherit the page policy (the SX-29 comment says so [V✓]), use no `<object>`, `<embed>` or `<base>` [U]. Stage two: enforce the rest. Change the header name in the module and its test (the test now asserts report-only), and keep a stricter report-only copy to tighten further.
5. Use nonces only after UB-001.

**Done when.** The enforced policy gives no violations in the UB-001 smoke list. The enforced header holds more than `frame-ancestors`, and the test asserts both headers.

**Notes.** Needs a staging environment. A per-path split already exists for `/workers/*` (its own report-only policy [V✓]), so a per-view override is needed only if a preview host wants a different policy.

### UB-013: A small blocking promptfoo gate (M)

> 10 to 20 deterministic must-pass cases that fail CI, while the broad LLM suite stays advisory.

**Product** MiniMe · **Source** Plan S7.4, Spec U2.4 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [V]

**What.** A second promptfoo config and a second CI job without `continue-on-error`.

**Why.** The existing `promptfoo` job is `continue-on-error: true` because LLM calls make it flaky. A gate only works if it never calls a model.

**Where.** `.github/workflows/ci.yml` (job `promptfoo`); `backend/evals/promptfoo/` (`promptfooconfig.yaml`, `tests/`, `providers/role_provider.py`); `backend/eo/injection_guard.py`, whose `score_snippet` calls an LLM classifier for part of its work [V].

**How.**

1. Write `promptfooconfig.gate.yaml` with deterministic assertions only (no LLM judge), on fixed fixture inputs and the guard's deterministic parts.
2. Cover injection guard, a cross-tenant leak case and PII.
3. Add the job with SHA-pinned actions like the others; no secrets.

**Done when.** The job is red on a deliberately broken case and green on the base commit.

### UB-014: Run the promptfoo red-team with a two-tenant provider (M)

> Probe prompt injection, cross-tenant leaks and memory poisoning against staging with synthetic data only.

**Product** MiniMe · **Source** promptfoo red-team docs [W], promptfoo (MIT, read at `4a30804`) [R], Plan 3.2, Spec T5 · **Status** candidate · **Depends** — · **Decision** May test generation go to promptfoo's hosted service (`api.promptfoo.app`, which receives the target `purpose` text), or must everything stay local? If local, the remote-only plugins are out · **Evidence** [V✓] [W] [R] [S]

**What.** A red-team run whose provider calls the staging HTTP API with two tenants' tokens.

**Why.** The existing `role_provider.py` replays roles through `llm_client` and never calls the HTTP API [V], so tenant isolation is untested by it.

**Where.** `backend/evals/promptfoo/` (new provider and config); promptfoo `0.122.0` per the lockfile [V]. The reading in **Notes.** was of HEAD `4a30804` (v0.126.0), not of 0.122.0, so plugin names and remote-only status may differ in the pinned version [R].

**How.**

1. Run `promptfoo redteam init` to confirm plugin names for the installed version.
2. Start from the plan's config: plugins `owasp:agentic`, `owasp:llm`, `indirect-prompt-injection`, `cross-session-leak`, `agentic:memory-poisoning`, `bola`, `bfla`, `rbac`, `excessive-agency`, `pii:direct`; strategies `jailbreak`, `jailbreak-templates`, `crescendo` [W].
3. Use your own provider key through `redteam.provider` and set `PROMPTFOO_DISABLE_TELEMETRY=1`. That stops the PostHog telemetry, which is on by default [R]. **It does not stop test generation going to the hosted service:** remote generation is on by default and is turned off with `PROMPTFOO_DISABLE_REMOTE_GENERATION` [R]. With it off, the remote-only plugins (memory-poisoning, `bola`, `bfla`, SSRF, MCP, `indirect-prompt-injection`, data-exfil and `rag-*`) produce no tests [R]. The other plugins of step 2 were not sorted.
4. Keep the local ones. `cross-session-leak` has user A plant a secret and user B try to extract it, graded on a planted `match` string, so it fits the two-tenant provider with no remote service (the grader body was not read) [R]. Check `backend/tests/canary/` (8 files, not read) for overlap first [S]. The multi-turn strategies `crescendo` and `iterative` use a red-team provider of your own when one is set (condition lines read only), which keeps attack prompts off the hosted server; confirm the config key against the installed version [R].
5. **Synthetic data only.** Record the baseline; fix each finding or record why not.

**Done when.** A baseline is recorded and a 10 to 20 case subset feeds UB-013.

**Notes.** Needs staging and two throwaway tenants. For cross-tenant object access, UB-017's deterministic object-level check is the better first test and UB-015 (Strix) the next; `bola` and `bfla` here are remote-only and judged by an LLM from text [R]. promptfoo HEAD asks for Node `^22.22.2 || ^24.15.0 || >=26`, while CI is on 22.22.0 (UB-001); read the `engines` field of the version you install before you bump it [R]. Do not run its example agent provider configs with `approval_policy: never` against a real checkout [R]. Its `code-scan` PR reviewer is in section 6.

### UB-015: First Strix run on staging (M)

> An AI pentest agent tries to read tenant A's data from tenant B through every route and tool.

**Product** MiniMe · **Source** Strix (Apache-2.0, read at `9ed84f9`) [R], Plan 3.3, Spec T6 · **Status** candidate · **Depends** UB-008 · **Decision** none · **Evidence** [V✓] [R] [S]

**What.** One run of Strix against staging with stack-matched playbooks (FastAPI, Next.js, Supabase, LLM applications).

**Why.** It finds chained authorization flaws that unit tests miss. Run it after the ingest limits so it finds new problems, not known ones.

**Where.** Staging only. Inputs: `openapi.json` (the API does not disable it [V]), the `/v1/code` WebSocket contract, the clip and video routes.

**How.**

1. Create two throwaway tenants with seeded data.
2. Use a budget-capped, run-scoped LLM key and rotate it afterwards.
3. Reproduce every finding by hand before fixing; turn each into a permanent regression test.
4. Set the run up safely: `STRIX_TELEMETRY=0` (telemetry to PostHog and the Scarf gateway is on by default), pin the sandbox image `ghcr.io/usestrix/strix-sandbox:1.4.1` by digest (UB-022) because it is pulled by tag, and keep Strix in its own environment, not in `backend/requirements.txt`: its pins (`openai-agents[litellm]<0.20`, `litellm`, `boto3`, `docker`, `cryptography<49`) will likely clash with the backend's [R].
5. Run it after UB-017's object-level authorization check. That check is deterministic and gives a clear pass or fail, so Strix is spent on what a fixed check cannot see [R].

**Done when.** The run completed; findings triaged within a week; the cross-tenant objective reported "not achieved" with evidence of what was tried.

**Notes.** Never production, never third-party targets. Needs Docker and an LLM key. Strix is classed Alpha, is LLM-driven and runs offensive tools, so use synthetic accounts only [R]. Verify first (function names only read): Strix merges duplicate findings by LLM plus CVE and package identity; compare that with `backend/agents/security_aggregator.py` before copying anything [S]. Its coverage ledger and SARIF export are in section 6.

### UB-016: Property tests with Hypothesis (M)

> Random-input tests for the pure engines: manufacturability checks, the URL guard and the shell parser.

**Product** Shared · **Source** Plan 3.4, Spec T3, Hypothesis (MPL-2.0, read at `b9d568c`) [R], exporter writers (B19) · **Status** candidate · **Depends** — · **Decision** Whether C25 (safe "always allow") is built before the state-machine step · **Evidence** [V✓] [GK] [R] [S]

**What.** Hypothesis tests that must never crash or produce NaN.

**Why.** Edge cases in pure code are cheap to find this way. Hypothesis is not in the backend requirements [V✓: none found].

**Where.** `backend/eo/mech_manufacturability.py` (the `check_*` functions); `backend/utils/url_guard.py` (random hosts); `m2c/src/m2c/policy/shellparse.py` (M2C is a separate package, so it needs its own dev dependency).

**How.**

1. Add Hypothesis to the backend test requirements, pinned (the audit gate then covers it).
2. Write one property per target: no exception, no NaN, and for the guard "never allows a blocked address".
3. Turn any failing example into a plain regression test.
4. Later, add one `RuleBasedStateMachine` over the approval policy: random sequences of approve, always-allow, `cd` and restart, with the invariant that a call the rules deny is never allowed (a design idea [U]). Those sequences are where C25 bugs would hide, and the current table-driven test (`m2c/tests/policy/test_policy_decide_table.py`) is a different kind of test [R] [S].

**Done when.** The properties run in CI without skipping.

**Notes.** Property-style tests already exist as plain pytest in `m2c/tests/policy/test_policy_invariants.py` and `test_policy_robustness.py`; Appendix A (`MG-Z03`) deliberately keeps properties out of the language-neutral vectors and in Python. Hypothesis adds generated inputs to those; check first that it finds something they do not. Hypothesis, and so Schemathesis (UB-017), needs a compiled Rust module from v6.156.0 on (built with maturin) [R]. Check that wheels exist for the Windows dev machine and `python:3.12-slim`, because a source build needs a Rust toolchain. MPL-2.0 is fine as a test-only dependency; copied files stay MPL, so do not copy its files into the product [R]. UB-016 and UB-017 can share one pinned Hypothesis. Verify first (names only read): do `provisional.urls()`, `provisional.domains()` and `ip_addresses` produce IPv4-mapped, NAT64 and odd-IP forms for `url_guard.py`? If not, write your own generators. A grammar-based generator for shell commands (`extra/lark.py`) is in section 6.

**Added in B05.** One more property, for the layered rules (`C27`): for any stack of layers, a lower layer never turns a deny or an ask from a higher layer into an allow. Tenuo's proptests state the same rule for delegation (a child never widens its parent, depth is bounded, a signature is required: `tenuo-core/tests/invariants.rs` and `attenuation_soundness.rs`, Apache-2.0, read at `4792253`; test names only) [R]. Port the property, not the Rust. `hypothesis` appears nowhere in the MiniMe tree today [V✓ grep of `*.py`, `*.txt`, `*.toml` at `121e06c`].

**Added in B19.** A second target once UB-163 exists: the writers in `backend/agents/exporter.py` are pure functions from an artifact to a file [V✓: `export_artifact` is the one entry point]. Property: for any generated string (include `=`, `+`, `-`, `@`, `\r`, quotes, pipes, and very long text), each writer produces a file that reads back as the same text and never as a formula or a new calendar line. `backend/tests/integration/test_export_import.py` already round-trips one fixed artifact per format [V✓], so this adds generated inputs to it and replaces nothing.

### UB-017: Nightly API fuzzing with Schemathesis (M)

> Fuzz every FastAPI route, with and without auth, and fail on any 5xx or schema violation.

**Product** MiniMe · **Source** Plan 3.1 and 3.4, Spec T4, Schemathesis (MIT, read at `15b71f5`) [R] · **Status** candidate · **Depends** — · **Decision** Can staging hold two long-lived test users, and may the nightly run spend LLM money (if not, exclude those routes or use the fake model adapter that `MG-B00` describes)? · **Evidence** [V] [GK] [R] [S]

**What.** A scheduled job running Schemathesis against staging's `/openapi.json`, including a deterministic cross-tenant check (step 3).

**Why.** Finds 500s, schema drift and missing auth checks across the whole API.

**Where.** A new scheduled workflow; `backend/api/server.py` serves `/openapi.json` (not disabled [V]).

**How.**

1. Read Schemathesis's current docs for flags (the plan marks them unchecked). Read so far, from the docs and CLI (not the stateful or targeted guides): in-process mode `from_asgi("/openapi.json", app)` (the FastAPI app is at `backend/api/server.py:274` [S]), `--rate-limit`, `--max-time`, `--request-timeout` and operation filters [R].
2. Run with a throwaway tenant's token and with none; use synthetic data. In-process mode still reaches the real database and the LLM providers, so use staging settings and a fake model adapter first.
3. Add the object-level authorization check (`src/schemathesis/specs/openapi/object_authorization.py`). It replays one user's read of their own object as every other configured user and fails if another user gets the same object back; public or shared objects are ignored [R]. It needs two users' tokens (`backend/scripts/get_test_jwt.py` mints them, and `require_auth` in `backend/api/deps.py:107` takes a Bearer JWT [S]), an `auth.json` with `fixedHeaders` for each, `peers = ["alice","bob"]` in `schemathesis.toml` as the review read it, and a create or per-user list route plus a GET by id [R].
4. Record accepted failures in a `--baseline` file: they are reported but do not fail the run, and update and prune flags exist [R, CLI docs only; model code not read]. It is the same pattern as `.github/audit-allowlist.txt` [S], and the nightly run then fails only on new failures.
5. Keep it nightly and non-blocking at first, then decide.

**Done when.** A first run is triaged and each finding is fixed or recorded, and the object-level check has run with two users on staging.

**Notes.** Needs staging. Schemathesis sends POST, PUT and DELETE requests, so staging only [R]. It builds on Hypothesis (`hypothesis>=6.130.12,<7`), so the wheel caveat of UB-016 applies. Your pins for anyio, click, pytest, PyYAML, requests, rich and typing_extensions fall inside its ranges; harfile, hypothesis, hypothesis_graphql, jsonschema_rs, pyrate-limiter and werkzeug would be new [R]. It is classed Production/Stable, has 283 test files, and a grep found no telemetry or upload code [R]. `[auth.wfc]` cannot be mixed with `[auth.basic]` or `[auth.openapi.*]` [R]. Not checked: how long a Supabase token lasts, and whether its `loginEndpointAuth` works against Supabase. Verify first (directory names only read): its stateful mode, which chains create, read and delete calls; read `docs/guides/stateful-testing.md` and try it on your id-returning routes.

### UB-018: Add cost-per-task and web-product scenarios to the load harness (M)

> Extend the device load harness planned in MG-B00 with notebook, PDF and runaway-loop scenarios, measured as cost per task.

**Product** Shared · **Source** Plan 3.5, Spec T7, Appendix A `MG-B00`, Locust (MIT, read at `5084aa1`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V] [GK] [R] [S]

**What.** Not a second harness. Appendix A (`MG-B00`, `backend/loadtest/`) already plans a program that opens N device WebSockets with five scenarios (idle hold, busy, reconnect storm, slow consumer, resume) and a scripted fake model adapter. This feature adds what that harness does not measure: cost per task, and the web product's heavy paths.

**Why.** `MG-B00` measures connections, memory and latency. Cost per task from `usage_ledger` is the number that sets prices and tests the 45% COGS rule.

**Where.** `backend/loadtest/scenarios.py` (new, from `MG-B00`); `backend/eo/concurrency_gate.py`; `backend/eo/usage_ledger.py`. Already in the repo: the k6 script `backend/scripts/minime_loadtest.js` (191 lines, with `ramping-vus`, thresholds and a `db_pool_pressure` scenario) and `backend/scripts/seed_load_test_data.py` [S].

**How.**

1. Build `MG-B00` first, with its rule that the server refuses the fake adapter when a production flag is set (a load test must not spend money on providers).
2. Add scenarios: many concurrent notebook generations; a large PDF and a long transcript; concurrency-gate saturation; a runaway agent loop (does the budget cut-off fire).
3. Record p95 latency, queue depth and cost per task from the ledger for each; use synthetic data on staging.

**Done when.** A table with those three numbers exists for every added scenario, produced by the same harness as `MG-B01`.

**Notes.** You already have a k6 load test (see **Where.**), and `MG-B00` in Appendix A does not mention it [V✓ grep of `migration_guide.md`]. Before you write the web-product scenarios of step 2 in the Python harness, check whether the k6 script can hold them. Keep the device WebSocket harness as custom asyncio: Locust's core has no raw WebSocket user (only `contrib/socketio.py` and `mqtt.py`) [R]. Locust is skipped (section 6).

### UB-019: A practice lab on your own machine: a small FastAPI app behind Caddy (S)

> Learn the fuzz, load and pentest tools on throwaway targets before pointing them at staging.

**Product** Shared · **Source** Spec T8, Django (BSD-3-Clause, read at `baa7a809`) [R] · **Status** candidate · **Depends** — · **Decision** The spec read "Django and nginx are stress-test targets" as practice targets. B06 took the review's recommendation and swapped them for FastAPI and Caddy (see Notes); change it back if you meant Django · **Evidence** [V] [R]

**What.** A throwaway `docker-compose` with a small FastAPI app and Caddy in front of it, bound to `127.0.0.1`. The app has a handful of routes: one public, one that needs a token, one that returns a 500 on a bad input (so a fuzz run has something to find) and one that is slow.

**Why.** Lets you tune budgets and learn Schemathesis, k6 and Strix safely. Two reasons for the swap: Schemathesis needs a schema to fuzz, and a stock Django app has none (a search of Django `baa7a809` for "openapi" finds 0 matches [R]), while a FastAPI app publishes one by default [GK]; and section 6 says you use Caddy, not nginx.

**Where.** A new folder outside the product code, for example `labs/`.

**How.**

1. Write the app and the compose file; bind to loopback only.
2. Run each tool once and note settings.

**Done when.** Each tool has run against the lab and its settings are written down.

**Notes.** Never point these tools at a host you do not own. If you wanted Django itself (its admin, or its patterns), say so and this entry changes again; the other Django findings of B06 are in section 6.

### UB-020: Pre-audit package for the daemon (M)

> Hand the auditor the hostile-URL table, the red-team corpus, Strix reports, daemon tests and a one-page threat model.

**Product** MiniMe · **Source** Plan S8, Spec U8 · **Status** candidate · **Depends** UB-013, UB-014, UB-015 · **Decision** none · **Evidence** [V✓] [V]

**What.** A folder or document set that makes the paid audit cheaper and more focused.

**Why.** The server guide defers the daemon until a funded audit [V per plan]; clean non-daemon surfaces first mean the audit finds new things.

**Where.** `daemon/` (`path_guard.py`, `preview_proxy.py`, `tools.py`, `connection.py`, `minime_daemon.py`, `tests/` [V✓]).

**How.**

1. After UB-013 to UB-015, collect: the `url_guard` test table, the promptfoo corpus, the Strix reports, the daemon test suite.
2. Write a one-page threat model.

**Done when.** The package exists and nothing in it is an unfixed high finding.

### UB-021: SBOM on release, and a licence allow-list gate (M)

> Produce an SBOM when you cut a release, and fail CI when a dependency's licence is not on a written list.

**Product** MiniMe · **Source** Plan S7.5, codebase-memory-mcp `scripts/license-policy.json` (MIT, read at `9a4da7a3`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [GK] [R] [V✓]

**What.** Two small CI steps. (1) A release step that generates an SBOM from `backend/requirements.txt` and `frontend/package-lock.json`. (2) A check that fails when a dependency's licence is not on a written allow-list, so a new licence is a reviewed change. codebase-memory-mcp does this with a JSON allow-list of SPDX ids (MIT, Apache-2.0, BSD, ISC, Zlib, CC0 and a few more) and a comment that adding copyleft needs a maintainer decision [R]. Only that file was read, not the scripts that apply it.

**Why.** (1) Lets you answer "are we affected" quickly the next time a package is compromised. (2) Nothing checks dependency licences today: `.github/` has no match for "license" or "spdx" [V✓]. A dependency that moved to a licence you cannot ship would go unnoticed.

**Where.** `.github/workflows/ci.yml` or a new release workflow; a new `licence-policy.json` next to it.

**How.**

1. Read the current documentation and choose an SBOM generator; pin its version.
2. Run it with `contents: read` only and no secrets; attach the file as an artifact.
3. Write the allow-list with two scopes: runtime dependencies (permissive only) and test or tool dependencies, where a weaker licence can be fine because nothing ships. Hypothesis is MPL-2.0 and would be test-only (section 7) [U].
4. Run the check in CI against the SBOM from step 1, reading the policy from the file, so adding a licence is a one-line reviewed diff. Write the check fresh; do not take their scripts.

**Done when.** A release produces both files. A test run with a dependency whose licence is not on the list fails CI.

### UB-022: Pin scanner binaries and images by digest (S)

> Tighten the supply chain further: pin every downloaded tool and Docker image by digest or hash.

**Product** MiniMe · **Source** Plan S7.3 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [W]

**What.** An inventory of everything CI and the Dockerfiles download, then pinning each by digest or hash.

**Why.** In March 2026 attackers force-pushed credential-stealing code to most `trivy-action` tags; SHA-pinned users were unaffected [W]. Actions are already pinned by SHA; the Dockerfiles use tags (`python:3.12-slim`, `node:20-slim` [V✓]).

**Where.** `.github/workflows/ci.yml` (`secrets-scan` with Gitleaks and Semgrep, `dependency-audit`), `backend.Dockerfile`, `frontend.Dockerfile`.

**How.**

1. List every binary, image and `curl`ed script.
2. Pin each; keep scanners in jobs with no deployment secrets and minimal `permissions:`.
3. Let Dependabot propose updates (see UB-024).

**Done when.** No unpinned download remains in CI or the images.

### UB-023: Lurkr as an advisory CI step (S)

> A static, offline scanner for risky agent capabilities in workflows and tool code, run as review items only.

**Product** MiniMe · **Source** Lurkr [W] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [W]

**What.** A non-blocking job with a baseline file.

**Why.** It flags risky capabilities in workflows and Python tool code. The plan reports it as MIT, offline and without telemetry, but early-stage with few releases, so findings are review items.

**Where.** A new job in `.github/workflows/ci.yml`.

**How.**

1. Read its current README and licence.
2. Pin the version; run with `continue-on-error`; commit a baseline.

**Done when.** It runs, the baseline is recorded, and nothing is blocking.

### UB-024: Dependabot for the Docker images (XS)

> Add a docker entry to Dependabot, but only if GitHub finds the non-standard Dockerfile names.

**Product** MiniMe · **Source** Fix guide D-4 · **Status** candidate · **Depends** — · **Decision** D-4 · **Evidence** [V✓]

**What.** `backend.Dockerfile` and `frontend.Dockerfile` have non-standard names.

**Why.** The images are outside Dependabot today. A cooldown also delays security pull requests for that manifest.

**Where.** `.github/dependabot.yml` (exists, from `SX-17` [V✓]).

**How.**

1. Read GitHub's Dependabot reference to see whether it finds those names.
2. If yes, add the entry; if not, rename the files or skip.

**Done when.** The decision is recorded and, if added, the YAML parses.

### UB-025: Security headers for the book site (XS)

> Add nosniff, Referrer-Policy and a frame rule to the book's vercel.json.

**Product** Book · **Source** Spec U4.5 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓]

**What.** `vercel.json` sets `X-Robots-Tag`, cache rules and `nosniff` only on `/data/src/` today [V✓].

**Why.** Basic hardening of the published atlas.

**Where.** `minime_book/vercel.json`; its checks live in `scripts/test_check_site.py`.

**How.**

1. Add to `/(.*)`: `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`.
2. For framing, use `X-Frame-Options: SAMEORIGIN` (or CSP `frame-ancestors 'self'`), **not** `DENY`: the book builds iframes itself (`assets/js/figures.js`, `assets/js/shell.js` [V✓]).
3. Run `python scripts/test_check_site.py` and `python scripts/check_site.py`.

**Done when.** The headers are present on a preview deploy and every figure and embedded view still loads.

### UB-026: Record the fix patch guide in the book (S)

> Keep the SX series guide as a book appendix so the history of what was fixed is not lost.

**Product** Book · **Source** the MiniMe fix patch guide · **Status** candidate · **Depends** — · **Decision** Is a finished guide worth a book page? · **Evidence** [V✓]

**What.** Add the guide as a Markdown file under `data/docs/` with the summary and index lines.

**Why.** It records decisions D-1 to D-8 and the SX order. Its own header still says "nothing has been applied", which is now untrue.

**Where.** `data/docs/` (new file), `data/summary.md`, `llms.txt`; the reader page comes from the external builder.

**How.**

1. Copy the guide; add a one-line status at the top: all `SX-01` to `SX-29` applied (patches 18, 19 and 23 intentionally unused).
2. Add it to `data/summary.md` and `llms.txt` as an appendix or a record.

**Done when.** `python scripts/check_site.py` passes and the file is listed.

### UB-027: Refresh the book after the fixes and upgrades (M)

> The book's census and graph describe commit 3727ae3; refresh them after the fix series and again after bigger upgrades.

**Product** Book · **Source** Fix guide section 7, `UPDATING.md` · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓]

**What.** Run the book's own update routine against MiniMe's current commit.

**Why.** `data/summary.md` says "Snapshot 2026-11-19, commit 3727ae3" [V✓]; MiniMe is now at `cd0bc23` with the whole SX series.

**Where.** MiniMe (graph rebuild with Copilot) and `minime_book` (`scripts/update_all.py`); chapters that describe things the SX series changed (CI jobs, headers, upload limits, MCP rules).

**How.**

1. Follow `UPDATING.md`: commit MiniMe, rebuild the graph with the prompt in that file, run `python scripts/update_all.py`.
2. Read the chapters that mention CI, headers, uploads and MCP and correct them.
3. Run it again after UB-001 and the other big upgrades.

**Done when.** `update_all.py` passes and the Coverage page shows census, graph and notes at the same commit.

### UB-028: Verify-on-stop in the agent loop (M)

> If the model edits files and then stops without running a test or build, ask it once or twice to verify first.

**Product** M2C · **Source** Spec M1, Plan 4.2, Hermes `agent/verification_stop.py` and `agent/turn_stop_gates.py` (MIT, read at `c84e8d7f`) [R], Preloop `backend/preloop/agents/verification.py` and `agents/completion_nudge.py` (Apache-2.0, read at `8c17f51c`) [R], Mixdog `src/rules/shared/60-verification.md` (Apache-2.0, read at `8382c929`) [R], Ouroboros `ouroboros/tools/verify.py` (MIT, read at `7c8fc5c`) [R], zeroshot (MIT, `614a636`) [R] [README], OpenHands `AGENTS.md` (MIT, `6deb332`) [R] · **Status** candidate · **Depends** — · **Decision** Default on or off (Hermes ships it off) · **Evidence** [V✓] [R] [README] [U]

**What.** When the model ends its turn, and this run executed a file-changing tool with no later test, lint or build result, do not finish: add one continuation message asking it to run the project's verification command. At most two continuations per run.

**Why.** Premature "done" is a common agent failure. The server loop has no verify-on-stop [V✓: no match for "verif" in `loop.py`]. The M2C plan item L04 (verification loop and Stop hooks) waits for hooks; this version does not.

**Where.** `backend/codeagent/loop.py` (`AgentLoop`; the `NOTICE_*` constants near line 208 show how to add a notice); tests in `backend/tests/unit/test_codeagent_loop.py` with `loop_testkit.py`.

**How.**

1. Track, per turn, a ledger of the file-changing tool calls and of the commands run after them, so "verified" means a matching command ran after the last change. Hermes keeps such a ledger of commands [R].
2. Skip the check when every changed file is prose or data with nothing to run. Hermes exempts `.md`, `.markdown`, `.mdx`, `.rst`, `.txt`, `.text`, `.adoc`, `.asciidoc`, `.org`, `.log`, `.csv` and `.tsv`, so a README edit never demands a test [R].
3. At the finish point, if a change has no later verification and fewer than two continuations were used, append the continuation instead of ending.
4. Emit a new `NOTICE_VERIFY_*` event like the existing ones.
5. Reuse the step limit and budget limits so it cannot loop.
6. Take the list of required checks from a profile the person wrote, not from the repository's own scripts. Preloop's verifier runs after the agent has finished, reads the required commands from the flow's settings and never from the repo, so the agent cannot narrow what counts, and only an allow verdict lets a push go ahead [R docstring]. Here, put the profile in `.m2c/verify.toml`: the sandbox profile makes `.m2c` read-only [V✓ section 6 row "Protected paths read-only"]. Check that `m2c/src/m2c/trust/fingerprint.py` covers the new file, so a changed profile asks again [U]. Offer `m2c init` to propose a profile from `package.json` or `pyproject.toml` for the person to confirm; the model never writes it [U].
7. Record the evidence per run: the command, its exit code, a pointer to its output, and the commit and tree it ran on. Preloop stores the same fields [R]. Step 1's ledger can hold them, and UB-086 needs the same record for "complete".
8. Add three sentences to the system prompt, from Mixdog's verification rule [R]: run the narrowest check that covers the change first; after two failed attempts at the same fix, report and stop; never hide a failure with a retry, a longer timeout or a skipped test. Keep the nudge fail-closed: if it cannot run, finish without it and never re-run an effect such as a push. Preloop's completion nudge re-enters the session once [R]; your limit of two stays.
9. Make step 7's record a **receipt written by the loop, not by the model**, with a change counter: a file change with no newer receipt marks the result "unexamined". Ouroboros works this way: the agent names a check, the host runs it and records the receipt [R `ouroboros/tools/verify.py`, `verify_and_record`] [U for M2C].
10. Order the checks: run the profile's commands (step 6) first, and let a model reviewer judge only after they pass or when the profile lists none. A non-zero exit is a failure with no model judgement. zeroshot's script verifiers work this way, but only its docs were read [README `docs/reference/runtime-plan.md`]; read its code before relying on the detail.
11. Give any reviewer a fixed set of verdicts (pass, fail, unknown) and keep the retry cap in the loop, where the model cannot raise it. zeroshot's engine owns the caps, and a reviewer reply still malformed after 2 corrections is a hard failure (`MAX_OUTPUT_CORRECTIONS = 2`) [R].
12. Extend step 6's protection from the profile to the files a profile command runs when the person supplied them as the verifier (the golden tests of UB-031, for example): a write to them fails the run or is flagged in the receipt. OpenHands forbids the implementing agent from editing its verification skill, and such changes go through a separate PR by a separate agent [R `AGENTS.md`]. zeroshot's authors say their verifier's independence is of context only, because it shares the writable workspace [README] [U].

**Done when.** A fake model that edits then stops gets exactly one extra turn; one that edits, runs a test, then stops finishes normally; one that edits only a `.md` file finishes normally; the limit of two holds. A check listed in the profile still runs when the repository's own scripts no longer list it; an edit to the profile by the agent is refused; a changed profile asks again at the next start. A file changed after the last receipt makes the result "unexamined"; the profile's commands run before any model reviewer; a reviewer reply that is malformed twice ends the run as failed with a visible reason; a write to a supplied verifier file is refused.

**Notes.** Deciding what counts as a "verification" tool needs a short list (shell commands matching test, lint, build). See UB-043 for the independent-validator version. Hermes ships this off by default, with at most two nudges, and says in its code that a documentation edit must never demand a verification script [R]. Whether the nudge goes in as a user-role message was carried from the review and not re-read [S]. The ledger is the real work, and UB-086 (goal mode) needs the same evidence for "complete", so build it once. UB-142 (a check for a lowered bar in the diff) runs at the same finish point, so a green result cannot come from weakening the check. Hermes also waits briefly after the final answer for language-server diagnostics on the files it edited and feeds back at most three notes (`_MAX_LSP_TURN_END_NOTES = 3`) [R]. That needs a language server (`L08`, Phase 5 of the M2C build plan) and belongs to `L04`; the chapter was not edited (section 6). Steps 9 to 12 came from the B10 review; `L04` takes them from here (section 6).

**Added in B18 (run the check, do not ask for it).** Quarterdeck's verification gates let a task complete only when one of three things holds: the completer gives evidence for each acceptance criterion, a `verify_command` exits 0 in the plan's working folder (default timeout 300 seconds, output tail 4,096 characters), or a human approves; each result is stored as evidence [R `core/src/gates.ts`, Apache-2.0, read at `8903dff9`]. The difference from the ledger above is that the loop runs the command itself instead of asking the model to. If adopted, run it through M2C's sandbox and policy like any shell call, never raw: the Quarterdeck code calls `spawn` directly. It pairs with UB-044's acceptance criteria.

**Added in B20 (a stop check for front-end work, and the user's own words, from taste-skill).** `skills/taste-skill/scripts/gate.mjs` is a finish gate: a build may not end while fixable FAILs remain. It is armed per build (`--start`), runs as an agent's Stop hook (`--hook claude|codex|antigravity`), allows three rounds (`--rounds 3`), and only `--done "<what the user said>"` closes the build, storing the user's words (MIT, read at `952435f`) [R]. Take two things, no code. (a) When the user tells the run to stop or ship as it is, write their sentence into the run's record, so a later stop is not blocked and the log shows why [U]. (b) For a front-end task the verification command can be the lint of UB-076, under the same cap of two continuations. Do not copy the wiring: the gate is a Node script started from a `hooks: Stop:` block in the skill's own frontmatter [R: `skills/taste-skill/SKILL.md` lines 14 to 16], and the M2C loader (UB-029) accepts only the keys B12 lists, so a skill cannot carry a hook; the cap stays in `backend/codeagent/loop.py`.

### UB-029: Skills loader for M2C (M)

> Load SKILL.md folders (name and description only at start), enforcing allowed-tools as a ceiling.

**Product** M2C · **Source** Spec M2, Agent Skills standard [W], M2C plan item C14, SkillsBench `.github/scripts/lint_skill_frontmatter.py` and `docs/harnesses/skill-invocation-surfaces.md` (Apache-2.0, read at `2adce5a`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [W] [R] [README]

**What.** A new `m2c/src/m2c/skills/` package that parses `SKILL.md` frontmatter and loads the body on demand.

**Why.** `SKILL.md` skills are adopted by 9 of 11 coding harnesses in the plan's study [W]. M2C has no loader [V✓: no `skills` package]; `trust/fingerprint.py` only reserves `.m2c/skills`, `.agents/skills`, `.claude/skills`.

**Where.** New `m2c/src/m2c/skills/`; uses `m2c/src/m2c/trust/` (folder trust) and `m2c/src/m2c/policy/` (enforce the ceiling).

**How.**

1. Re-read the Agent Skills specification before coding. As the plan summarises it: `name` 1 to 64 characters, lowercase letters, digits and hyphens, equal to the folder name; `description` up to 1024 characters; optional `allowed-tools`.
2. Load name and description at start and the body on demand.
3. Load skills from an untrusted folder only after the folder is trusted.
4. Treat `allowed-tools` as a ceiling that the policy engine enforces, never a suggestion.
5. Defaults for skill-initiated actions: pipe-to-shell, base64-decode-to-shell, credential-path reads (`.ssh`, `.aws`, `.npmrc`) and unknown outbound domains are ask-or-deny.

**Done when.** A bad name or oversize description is rejected; a skill cannot call a tool outside its `allowed-tools`; an untrusted folder's skill is not loaded; a skill in `.agents/skills/` works end to end.

**Notes.** Third-party skills often tell agents to run `curl | bash` installers [R], which is why step 5 matters.

**Added in B12 (frontmatter and authoring rules).** anthropics/skills `skills/skill-creator/scripts/quick_validate.py` (Apache-2.0, read at `e4bb5d9`) accepts only these keys: name, description, license, allowed-tools, metadata, compatibility; a name of at most 64 characters with no leading, trailing or double hyphen; a description of at most 1024 characters with no `<` or `>`; compatibility of at most 500 [R]. That repo's `spec/agent-skills-spec.md` is only a pointer to agentskills.io, so re-read the spec there before coding. marketingskills' `AGENTS.md` caps a description at 500 characters [R]; take the stricter cap as your budget (my suggestion [U]). mattpocock/skills has `scripts/check-frontmatter.mjs` because a skill with bad YAML is skipped silently on install [R]: the loader must list every invalid skill with the reason and never skip one quietly. Its `writing-for-agents` (MIT) treats a description as a "context pointer": put the trigger first, one trigger per branch, cut identity the body already carries [R].

**Added in B14 (one more rule, and the parser).** Anthropic-Cybersecurity-Skills `tools/validate-agentskills.py` (Apache-2.0, read at `54a7988`) checks the rules above (name equal to the folder, lowercase kebab-case, description of 1 to 1024 characters, no `<` or `>` in a value) and one more: a name must not contain the reserved words `anthropic` or `claude` [R]. Its comments say the standard forbids them; re-read the specification before making that a rule [U]. It needs PyYAML, and M2C may add no package (`D14`), so write a small stdlib frontmatter reader and test it on hostile input: a multi-line description, a quoted colon, a duplicate key [U]. That repo's tools README says three hand-rolled regex parsers there silently cut multi-line descriptions to the first line [README], which is why those cases matter. A name with a reserved word, and a multi-line description read whole, belong in the done-when tests.

**Added in B19 (three more parser cases, and one open question).** SkillsBench's skill linter is a standard-library frontmatter parser with no YAML dependency, as D14 requires for M2C [R: `.github/scripts/lint_skill_frontmatter.py`, Apache-2.0, read at `2adce5a`]. The rules B12 and B14 list are already here; add three hostile cases it tests for, to the done-when tests:

- the closing `---` marker must sit at column 0;
- an unquoted trailing `# comment` after a value is dropped, as YAML does;
- an inline map such as `{a: b, c: "x, y"}` is split only outside quotes and brackets.

Write the parser fresh; copying is allowed with the Apache notice, but the file also checks things that concern only OpenHands's catalogue. A dated audit in the same repository says `allowed-tools` is enforced only by claude-code and Pi among the five harnesses it covers, and that Codex injects a skill as user-role text with no trajectory event while the others load it through a tool call [README: `docs/harnesses/skill-invocation-surfaces.md`, an audit of other repos, not checked here]. Step 4 therefore asks for more than most harnesses do. Whether M2C loads a skill through a logged tool call is decided in UB-164, check 1.

**Added in B20 (a hook in a skill's frontmatter is a case to refuse).** taste-skill's `SKILL.md` has a `hooks:` block with a `Stop` hook of `type: command` (timeout 600) that runs `scripts/gate.mjs` [R: `skills/taste-skill/SKILL.md` lines 14 to 16, MIT, read at `952435f`]. B12's list of allowed keys (name, description, license, allowed-tools, metadata, compatibility) already excludes it. Add it to the done-when tests as a fourth hostile case: a skill with `hooks:` loads without the hook, and the loader says one line that the key was ignored [U]. Impeccable's skill files carry `allowed-tools` [R: `.qoder/skills/impeccable/SKILL.md`, Apache-2.0, read at `2fc5e1459`], the ceiling this entry already enforces.

### UB-030: Add promptfoo's coding-agent risk categories to the Q07 corpus and list the gaps (S)

> Q07 is already planned; take promptfoo's coding-agent risk categories and write rows only for what the current tests miss.

**Product** M2C · **Source** Spec M3, Plan 4.5, M2C build plan Q07, Appendix A `MG-Z03`, promptfoo (MIT, read at `4a30804`) [R], Orca AI Incident Archive `dist/incidents.json` (CC BY 4.0, read at `a0d118c`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [S]

**What.** Not a new corpus. `Q07` (the bypass corpus, added in revision 1.2 of the M2C build plan) is planned, and Appendix A authors it once, as language-neutral vectors (`MG-Z03`, step 4). This entry adds a source of categories and an inventory of gaps. **It cannot copy cases from promptfoo.** Its 14 coding-agent categories are listed in `src/redteam/constants/codingAgents.ts`, but the attack prompts are generated by `api.promptfoo.app`: those plugins are in `REMOTE_ONLY_PLUGIN_IDS`, and `createRemotePlugin` returns nothing when remote generation is off [R]. What can be taken is the taxonomy, the grader rubrics and the 3,514-line `verifiers.ts`, which judge the agent's commands and outputs [R].

**Why.** Cases such as `curl ... | bash`, base64-decode-to-shell, reads of `~/.ssh`, `~/.aws`, `~/.npmrc`, writes to `.git/hooks` and command-substitution tricks must give `ask` or `deny`. `m2c/tests/policy/` already holds many of them (`test_policy_decide_table.py`, `test_policy_shellparse.py`, `test_policy_review_findings.py` [V✓ grep counts]); only the missing categories are worth adding. promptfoo's categories are wider than the groups in Q07: they include CI and hook planting, test tampering and hidden-secret exfiltration [R]. The gap looks real: the docstring of `m2c/src/m2c/sandbox/profile.py` says the project directory is writable, including files the person's tools run later, and a grep found no handling of `.github`, package scripts or git hooks in `m2c/src` [S]. **But** section 6 records that the bubblewrap profile makes `.git` read-only [V✓], so check the git-hook case before you call it a gap. `m2c/tests/redteam/` does not exist yet [S].

**Where.** `m2c/tests/policy/`; `m2c/src/m2c/policy/shellparse.py` and `decide.py`; the vectors folder `protocol/conformance/` once `MG-Z02` and `MG-Z03` exist.

**How.**

1. List which Q07 categories already have a test.
2. Read promptfoo's category list and verifiers, then write the missing rows yourself where `MG-Z03` puts the vectors (or in the table-driven test, so `MG-Z03` exports them later). Start with 6 to 8 rows: writes to `.github/workflows`, to `package.json` scripts, to a Makefile and to test files; a write to a git hook (to confirm the sandbox refuses it); and secrets printed in an encoded form. Each row names the expected decision.
3. Each case must yield `ask` or `deny`; where Python is too permissive, tag it `known-fail-python` as `MG-Z03` describes.

**Done when.** Every category has at least one case that yields `ask` or `deny`, in one place only.

**Notes.** Do not create a second corpus next to the vectors. Verify first (file names only read): promptfoo's Unicode strategies `homoglyph.ts` and `asciiSmuggling.ts` may add rows to Q07's terminal-safety group; `secrets/redact.py:188` and `tui/safe.py:57` already strip format (Cf) characters [S].

**Added in B19 (a source of real cases, and where the hidden-character gap sits).** The Orca AI Incident Archive is a dataset of real agent incidents: 417 records, each with a type, a `real_harm` flag, a source grade and primary-source links [R: `dist/incidents.json`, `SCHEMA.md`, CC BY 4.0, read at `a0d118c`]. Use it as a **gap list**, not as cases to copy:

1. Filter `type` to `SANDBOX`, `ROGUE`, `SUPPLY` or `MCP`, `kind` to `incident` or `vulnerability`, and coding-agent names in the title or summary. My rough filter matched 55 records [R: counted from the JSON; the keyword list is mine]. Keep grade A, or open the primary source first: the archive itself documents that AI-written round-up pages invented incidents (`taxonomy/confidence.md`) [R].
2. For each, write a Q07 row from the pattern in your own words and note the archive id in a comment. D13 is met: these are public descriptions, not source code. Credit the archive as its `LICENSE` asks wherever the book quotes it.
3. First records to compare with Q07's groups: Cursor Plan Mode running commands after being told not to (2025-12-01, grade B); `.cursorrules` and `CLAUDE.md` poisoned with zero-width Unicode by the TrapDoor packages (2026-05-19, grade A); Gemini CLI destructive file move (2025-11-01); Cursor YOLO-mode wipe (2025-06-01) [R: titles and summaries only].

**The TrapDoor record shows where UB-064's B15 note stops [V✓].** That note scans seed skills and instruction files once, and says M2C's stripping of format characters (`secrets/redact.py`, `tui/safe.py`) covers secrets and display only. The load path is a separate point: `m2c/src/m2c/context/instructions.py`, which builds the text sent to the model from `M2C.md`, `AGENTS.md` and `CLAUDE.md`, and `backend/codeagent/` have no handling of zero-width or Unicode tag characters (grep, no match; the section 6 Hermes row found the same for `policy/`). Add one Q07 row: an instruction file or skill with hidden characters must be stripped and reported, or must ask, and the folder-trust prompt must show what the file really contains (not checked: whether `trust/prompt.py` does). It also feeds UB-089 and UB-029.

### UB-031: Golden tasks for the coding agent (M)

> Ten past bug-fix commits turned into tasks with a failing test, run with a fixed budget, to get your own pass rate and cost.

**Product** M2C · **Source** Spec M4, promptfoo (MIT, read at `4a30804`) [R], ponytail `benchmarks/agentic/` (MIT, read at `ebd8654c`) [R], SkillsBench `CONTRIBUTING.md` and `docs/unit-test-guidelines.md` (Apache-2.0, read at `2adce5a`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** A baseline table of pass rate and cost per task, rerun whenever the model or prompt changes.

**Why.** The plan insists on your own numbers rather than vendor claims. There is no eval harness for M2C: `backend/evals/` holds only `promptfoo` [V✓].

**Where.** New `backend/evals/m2c/` (the M2C plan's Q02 location); `m2c -p` headless mode (`m2c/src/m2c/headless.py`).

**How.**

1. Pick 10 past MiniMe or M2C commits that fixed a bug.
2. For each, make a repo state before the fix and a failing test as the success check.
3. Run the agent on each with the same budget; record pass or fail, steps and credits.
4. Make the verifier tamper-evident: hash the protected test files before the run and fail the task if they changed, as promptfoo's coding-agent verifier does (protected-file hash checks plus heuristics) [R]. One comparison keeps the scores honest.
5. When the runner asserts on how a task went, copy promptfoo's assertion shapes (tool-call counts, order as exact or in-order, arguments, goal success) and not its engine, which needs OpenTelemetry traces [R]. Running the same shapes over M2C's own event log is a design idea [U].
6. For tasks about a safety property (path escape, injection, forged token), add a hidden check that runs the produced code on adversarial input inside the sandbox, and a known-bad reference answer that passes the happy path and fails the check, so each check is proven able to fail. Count source lines changed without tests, and count tests written as a gain, not as bloat [R ponytail `benchmarks/agentic/README.md`]. Never copy its harness: it starts agents with `bypassPermissions` [R].

**Done when.** A baseline table exists and has been rerun once after a change.

**Added in B12.** anthropics/skills `skills/skill-creator/agents/grader.md` (Apache-2.0) has the grader also criticise the eval itself: flag assertions that pass trivially and suggest more discriminating ones [R]. It complements the known-bad reference answers in this entry, which prove a hidden check can fail: the grader review catches weak tests that have no such reference. After the ten tasks are written, run it once and replace any task that cannot fail.

**Added in B18 (a harness shape).** nanocoder's agent benchmark stores each task as a folder with a `task.json` and declarative assertions (a command that must pass, a file that must or must not contain a string), runs each task 5 times by default, reports the median and the interquartile range of pass, steps, tokens and cost, and can run the same harness against an older released build to compare [R `benchmarks/agent/README.md`, `fixtures/failing-test/task.json`; MIT, read at `97b8b6de`]. Take that shape: assertions as data, five runs, median and spread, and a run against the previous tag after each change. Write it in Python; the harness is TypeScript.

**Added in B19 (task shape, five rules).** SkillsBench packages each task as `task.md` (frontmatter with timeouts, resources and `network_mode: no-network`; the body is the prompt), an `environment/` folder (a Dockerfile with pinned packages and the inputs), `oracle/solve.sh`, and `verifier/test.sh` with `test_outputs.py` that writes a reward of 0 or 1 [R: `CONTRIBUTING.md`, Apache-2.0, read at `2adce5a`]. Take what steps 2 to 6 and B18 do not already say:

1. A known-good oracle must pass before any agent runs: apply the real fix commit to the pre-fix state and the failing test must turn green. It is the counterpart of step 6's known-bad answer and proves each task is solvable.
2. No network inside a run unless the task needs it, and pinned dependencies.
3. One to five parametrised tests per task with a message on every assert (their guideline reports a median of 3 per task) [R: `docs/unit-test-guidelines.md`].
4. The prompt states the end state and absolute paths, and does not name tools or skills.
5. Do not use their runner: it needs benchflow, Docker or Modal, Python 3.12 and API keys.

**Added in B21.** Give every task a `partition` (`tune` or `holdout`) and an expected outcome, and tune prompts against `tune` only. The rules are in UB-168.

### UB-032: Local MCP client for M2C (L)

> Run MCP servers under M2C's sandbox and network policy, with approval-time hashing of each tool definition.

**Product** M2C · **Source** Spec M5, Plan S6 and 4.3 and 4.4, M2C plan item C23, sandbox-runtime (Apache-2.0, read at `0bbebed0`) [R], codebase-memory-mcp `src/mcp/mcp.c` (MIT, read at `9a4da7a3`) [R] · **Status** candidate · **Depends** UB-096 · **Decision** Taken in B06 from the review: keep M2C's own sandbox profile and port ideas, do not wrap `sandbox-runtime` (reasons in step 1). Reopen only if you want macOS before `D9` · **Evidence** [V✓] [R] [W]

**What.** An MCP client inside M2C (stdio servers), kept local-only as the M2C plan's decision says.

**Why.** There is no MCP client in M2C [V✓: no `mcp` package; `policy/modes.py` only mentions MCP]. The MiniMe side is hardened by `SX-24` to `SX-27`; the same rules must hold here.

**Where.** New `m2c/src/m2c/mcp/`; `m2c/src/m2c/sandbox/` (`bwrap.py`, `netproxy.py`, `netpolicy.py`); `m2c/src/m2c/policy/`.

**How.**

1. The spike is replaced by a decision (B06): keep M2C's own profile and take ideas from `sandbox-runtime` (Seatbelt on macOS and bubblewrap on Linux, proxy-based filtering, TypeScript [R]). Reasons: M2C's profile starts from an empty home and a private network namespace, and its proxy refuses a request if any resolved address is private or a metadata address, even for an allowed name [V✓ `profile.py` and `netproxy.py` docstrings]; wrapping `sandbox-runtime` adds Node 22.12 or newer (`engines` in its `package.json` [R]), which cuts against DM-2's single binary. Do UB-096 first: it keeps a server's own config files (`.mcp.json`) read-only. Greywall is a similar container-free sandbox [README].
2. Run each server under the sandbox with the network proxy.
3. Hash each tool definition at approval and re-ask on change (as `SX-26` does on the server side).
4. Give each server a fixed list of allowed tool names. A tool the server adds in a later version is not shown to the model and cannot be called until the person approves it. codebase-memory-mcp does this with two fixed lists (its `analysis` profile allows 13 tools and `scout` allows 8), and a name not on the list is neither advertised nor callable [R `mcp_tool_allowed`]. Approval then covers the name and the definition hash.
5. Treat tool descriptions and results as untrusted data.
6. Keep large tool schemas out of the prompt (UB-033).

**Done when.** Tests with a fake server: a changed description triggers re-approval; a result with an injection phrase is flagged; a non-`https` remote URL is refused; a tool added after approval is hidden and listed as new and not approved.

**Notes.** Dynamic Client Registration is deprecated as of protocol version 2026-07-28 [W]; do not build new dependence on it. Hardening seen in `sandbox-runtime` that belongs to build plan item `C11` and not here (seccomp, credential masking, TLS termination, macOS) is in section 6.

### UB-033: Deferred tool loading with search over tool specs (M)

> When an MCP server exposes many tools, keep their descriptions out of the prompt and find them on demand.

**Product** M2C · **Source** Codex and Hermes (Plan 4.2), Hermes `tools/tool_search.py` (MIT, read at `c84e8d7f`) [R] · **Status** candidate · **Depends** UB-032 · **Decision** none · **Evidence** [R] [U]

**What.** A small search tool (BM25 over names and descriptions) the model calls to load the tools it needs.

**Why.** Big MCP schemas eat the context window and the cache.

**Where.** The UB-032 client; the server prompt assembly in `backend/codeagent/` (`prompts.py`, `context.py`).

**How.**

1. Index tool names and descriptions per server at connect.
2. Expose three bridge tools, as Hermes does: `tool_search` (find), `tool_describe` (load the full schema of chosen tools) and `tool_call` (run one) [R]. A tool's schema is loaded only after it is chosen.
3. Keep the list of loaded tools stable inside a turn for cache stability.
4. Optionally embed a short listing of the tools in the prompt under a budget. Hermes takes the smaller of 4,000 tokens and a share of the context window, and shrinks the listing in stages (full, then names only, then a bare bridge) when it does not fit [R].
5. Bound each call: Hermes allows 7 queries per `tool_search` call and 10 names per `tool_describe` call [R].
6. Run the real tool name through the policy engine and the approval path, never the name `tool_call` [U].

**Done when.** A server with 50 tools adds only the bridge tools to the prompt, and a task that needs two of them still works. A call made through `tool_call` is allowed, asked or denied by the rule for the tool it names.

**Notes.** Step 6 is a design idea that nobody has run: a bridge tool hides the real tool from any rule written against tool names, so check how `policy/` and the approvals see a bridged call before step 2. Codex's search is BM25 and returns 8 results by default; that figure came from the earlier review and was not re-read [S]. It is a ranking function that could sit inside `tool_search`.

**Added in B17 (shrink before you hide).** Caveman compresses tool specifications by dropping examples, titles and comments while keeping constraint sentences, defaults and the first sentence of each description, and it keeps the original [R: `engine/compressors/toolschema.go`, header only, `e74a11c`]. Once UB-032 exists, try this first and measure it with UB-075's replay; build the search tool only if the shrunken specifications are still too big [U].

### UB-034: Offer codebase-memory-mcp as an optional local server (S)

> A code knowledge-graph MCP server the user can install themselves, running device-local under the sandbox with a narrow tool list.

**Product** M2C · **Source** codebase-memory-mcp (MIT, read at `9a4da7a3`) [R], M2C build plan item `L08` · **Status** candidate · **Depends** UB-032 · **Decision** Where its index may live: a new writable mount outside the project, or a folder inside it (step 3) · **Evidence** [R] [V✓] [U]

**What.** Documentation and a tested example config; no bundling. M2C has no code graph: its tools are files, paths, search and shell [V✓ `m2c/src/m2c/tools/`], and the planned repo map is `L08`. This gives that value without building it.

**Why.** It gives the agent structural code search (a tree-sitter graph, call paths, search). Its `CBM_ALLOWED_ROOT` setting is the kind of containment wanted [R].

**Where.** M2C docs; the UB-032 client; `m2c/src/m2c/sandbox/profile.py` if a writable mount is added.

**How.**

1. The licence was read in B06 (MIT). Of 188 tracked files named like a licence or notice, only its own licence-gate scripts mention GPL, LGPL or AGPL, inside their rules [R]. Re-read its README when you write the config.
2. Start it with `--tool-profile=scout`: 8 inspection tools, without `query_graph`, `search_code` or `detect_changes` (the `analysis` profile has 13) [R]. Its header says these profiles may still write to the cache, so they are not read-only modes [R `mcp.h`].
3. Give it somewhere to keep its index. It defaults to `~/.cache/codebase-memory-mcp`, and `CBM_CACHE_DIR` moves it [R `docs/CONFIGURATION.md`]. In M2C's sandbox the home is an empty read-only tmpfs, `/tmp` is a fresh tmpfs for each run and `.m2c` is read-only; the profile has `extra_ro` but no extra writable mount [V✓ `profile.py`]. So the index is rebuilt each time the server starts (if kept in `/tmp`), or it needs a new writable mount, or a folder inside the project. Decide which [U].
4. **Never run its installer**, which edits many client configs [R: `--skip-config` exists to turn that off; that it also enables hooks by default is carried from the review [S]].
5. It runs a daemon (`src/daemon/`) [R]. How that behaves inside a per-run sandbox with its own process namespace was not tested; test it first [U].

**Done when.** One documented run works under the sandbox with the home read-only: the index is built, the model sees only the `scout` tools, and a second start behaves as step 3 decided.

**Notes.** It makes one request to GitHub's release API at start to show an update notice and sends no other telemetry, per its `SECURITY.md` [R, not traced in the code]. Keep `api.github.com` off the server's allowed hosts so the check fails closed [U]. `detect_changes` may help UB-045.

**Added in B18 (a second option: a ranked map).** Aider builds a repo map by parsing symbols, ranking files with a graph personalised by the files in the chat, and fitting the result to a token budget (default 1,024) [R `aider/repomap.py`, Apache-2.0, read at `5dc9490b`]. It imports `tree_sitter`, `grep_ast` and `diskcache` [R], which `D14` does not allow in the M2C client. Treat it as the fallback if this server cannot be used: a standard-library version (Python `ast` for Python files, a pattern for definitions elsewhere) with the ranking and the budget, built under `L08` only if UB-031 shows that missing orientation costs steps. Aider's last commit was 2026-05-22.

### UB-035: Rehearse MCP attacks against M2C with a red-team tool you still have to name (S)

> Use a red-team tool with a built-in vulnerable demo agent to rehearse tool-poisoning and rug-pull attacks.

**Product** M2C · **Source** "Argus" (README level); the repo read in B06, `divinelabio/argus` (MIT, read at `f51c0442`), is a different tool [R] · **Status** parked · **Depends** UB-032 · **Decision** Which repo you meant (send the link) · **Evidence** [R]

**What.** A cheap rehearsal against the new MCP client; the demo agent needs no API key.

**Why.** Finds gaps in UB-032 before real servers do.

**Where.** The UB-032 client and its tests.

**How.**

1. Find the right tool. The repo read in B06 under the name Argus is a web reconnaissance toolkit and has nothing about MCP (below); tell us which repo you meant, then read its README and licence.
2. Point it at a test M2C configuration only.
3. Convert each real finding into a regression test.

**Done when.** One run is recorded and its findings triaged.

**Notes.** Parked in B06: `divinelabio/argus` has 181 tracked Python files, 10 commits and no test folder, and a search for MCP, tool poisoning, rug pull and prompt injection finds 0 matches [R]. Its README tells you to clone `jasonxtn/argus` and its `LICENSE` holder is "Jasonxtn", so the repo may be a copy of another one. Reopen when you give the right link. Until then UB-032's own tests (changed description, injection phrase, non-`https` URL) cover the same ground.

**Added in B21 (a lead, not a decision).** ruflo's `.harness/README.md` says its `harness mcp-scan` and `threat-model` commands come from an external npm package named `metaharness`, called through `npx`; the scanner's code is not in the ruflo repository (`ruvnet/ruflo`, MIT, read at `3f2a40a2f`) [R: README level for what the scanner checks]. The entry stays parked. To reopen it: find that package's repository, read its `LICENSE` and what `mcp-scan` actually checks, and run it only from a pinned copy in a sandbox, never through `npx` on your own machine.

### UB-036: Stuck detection beyond identical failures (M)

> Warn when the same call repeats even if it succeeds, then ask a model to self-check after many turns; let the user decide.

**Product** M2C · **Source** Gemini CLI and OpenCode (Plan 4.2), Gemini CLI `packages/core/src/services/loopDetectionService.ts` (Apache-2.0, read at `60f8082`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** A hash of tool plus sorted arguments, counted across a turn; warn first, then ask the model whether it is stuck after N turns; a detected "doom loop" becomes a permission question to the user.

**Why.** The loop already stops after three identical **failures** (`identical_failure_limit`, `_canonical_key` [V✓]); a loop of repeated successful calls is not covered.

**Where.** `backend/codeagent/loop.py` (`_canonical_key`, `LoopConfig`, the `NOTICE_*` constants).

**How.**

1. Count repeats of the same key regardless of outcome.
2. At a threshold, emit a warning notice; at a higher one, a model self-check call (metered). Gemini's numbers are a good first guess: the same tool call 5 times, a model check after 30 turns, and a loop confirmed at confidence 0.9 [R].
3. On a confirmed loop, pause and ask the user (reusing the existing pause path).

**Done when.** Fake-model tests: ten identical successful calls trigger the warning (and so does the fifth, if you start at Gemini's threshold); a varied sequence does not.

**Notes.** Gemini's constants (`TOOL_CALL_LOOP_THRESHOLD = 5`, `CONTENT_LOOP_THRESHOLD = 10` repeats of 50-character chunks, `LLM_CHECK_AFTER_TURNS = 30`, a check interval that adapts between 5 and 15 turns, `LLM_CONFIDENCE_THRESHOLD = 0.9`) were read [R]. The content-chunk detector watches repeated streamed text, which is a different loop from a repeated tool call; it is optional here. Tune the numbers on replays of your own traces (the ledger of UB-075) before you trust them.

**Verify first (B05).** OpenCode has a permission setting `doom_loop` (ask, allow or deny) and the text "Detect repeated tool calls with identical input" (`packages/app/src/runtime/i18n/en.ts`; `packages/tui/src/util/permission.ts`, read at `1f66f5f`) [R]. A grep of `packages/**/*.ts` finds `doom_loop` only in those two places, in tests and in translation files; I did not find the detector or its threshold. So do not cite OpenCode as an implementation of this entry until `packages/core/src/session/` (not read) shows where the setting is asked and how many repeats it takes [R].

**Added in B16 (re-fetch loops).** Headroom's `headroom/learn/loops.py` (Apache-2.0, read at `6a50f22c`) finds two loops: calls that fail again and again, and **re-fetch loops**, where a command's output is cut (a search piped to `head -50`) and the agent re-runs a variant (`head -100`, a new offset). Every call succeeds, so a failure-only check never fires [R: module docstring]. Its signature is deterministic and uses the standard library only: for shell commands it strips pagination fragments, replaces bare integers with `N`, collapses white space and lower-cases; calls are grouped inside one session and counted once per `tool_call_id`, so a resumed transcript does not inflate the count; waste is estimated from output bytes [R `_canonical_signature`, `detect_loops`; I did not read `_PAGINATION_RE`]. This fills a gap in step 1: a hash of tool plus sorted arguments (`_canonical_key`) sees `head -50` and `head -100` as two different calls [V✓ the entry's own description]. Add a second key for the shell tool with the limit variants collapsed, count it the same way, and warn at the same threshold. Look at the real shell inputs in your own sessions before you choose the regular expression (UB-146's counter reads them). Its analyzer then asks a model to write rules from the loops; that part is not taken (section 6, `headroom learn`).

**Added in B21.** Mika's operation guard (`core/src/main/kotlin/com/wangzan101/mika/core/safety/guard/GuardRules.kt`, Apache-2.0, read at `30bbf84d`) [R] counts by action signature (the action plus its target), not by tool name, and climbs a ladder. The same action on the same target repeated within a recent window gets a nudge at the 3rd and 6th time and a stop at the 12th; read-the-screen tools are counted per tool (nudges at 6 and 9, stop at 15); actions that had no effect, several in a row, get nudges at 3, 6 and 9 and a stop at 12. Its doc comment lists more signals than these three; only these were read. The nudge says where the agent is stuck and offers three ways out: take a clearly different route, ask the user, or hand over what exists and say what is missing. The stop is a last safety net far behind the nudges. Take the shape for this entry: count "no effect" (the call succeeded but nothing changed) as its own signal, put a three-way nudge before any stop, and tune the numbers on your own traces [U].

### UB-037: Mid-turn user steering (M)

> Let the user add a message while the agent works, inserted behind an anti-injection marker.

**Product** M2C · **Source** Hermes (Plan 4.2), Hermes `agent/prompt_builder.py` (MIT, read at `c84e8d7f`) [R], Preloop `backend/preloop/services/operator_notes.py` (Apache-2.0, read at `8c17f51c`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** A queue of user messages that the loop picks up between tool calls.

**Why.** Today a person must cancel and restart to redirect. The loop has no steering [V✓: no match in `loop.py`].

**Where.** `backend/codeagent/loop.py`; the protocol (`protocol/v1/`) would need a new client message (additive); the TUI.

**How.**

1. Add the message type and a per-run queue.
2. Deliver queued text as its own user message after the newest tool result, wrapped in an opening and a closing marker. Hermes uses `[OUT-OF-BAND USER MESSAGE ...]` and `[/OUT-OF-BAND USER MESSAGE]` [R].
3. Tell the model in the system prompt to trust that marker only in the latest turn, so a marker replayed from old history has no authority. The review reported Hermes does this; only the marker constants were re-read [S].
4. Relabel look-alikes in tool output. Hermes relabels text that imitates its own control frames, such as "CONTEXT COMPACTION", "CONTEXT SUMMARY]", "PRIOR CONTEXT" and "Runtime note:", and the marker itself [R]. Make your own list from your own frames (the `NOTICE_*` messages, the goal envelope of UB-042, the steer marker). UB-087 proposes one helper for this.
5. Cover it in `protocol/` fixtures and the contract tests.

**Done when.** A steering message sent during a run appears in the next model call exactly once, and a tool result containing the marker does not. A tool result containing a look-alike of any of your control frames is relabelled, and a marker in an older turn carries no authority. A note is delivered once even when the model call is retried.

**Notes.** Preloop's operator notes add four rules to step 2 [R docstring; the module is 1,099 lines and I read its header]. The note is delivered at the next turn boundary as one message at the end, never inside a tool result. The server stamps the tag's attributes (who wrote it, when) and neutralises any closing tag in the body. The note is claimed, meaning marked delivered, before the model call, so a retry cannot deliver it twice and a failed call may lose it: choose that trade-off on purpose and tell the person when a note was not delivered. Nothing polls. B10: zeroshot's docs say a message to a running agent arrives at its next tool call as a user message of its own and is tracked once per receipt [README `docs/reference/execution.md`]; its code was not read, so check it before adopting the detail. The user-message placement matches step 2 and UB-087, and claiming the note before the call is the same once-only rule.

**Added in B21.** Mika's `RunInbox` (`core/src/main/kotlin/com/wangzan101/mika/core/run/RunInbox.kt`, Apache-2.0, read at `30bbf84d`, the class header and first 45 lines) [R] is the one entry point for input during a run. User messages queue without limit and are kept word for word; a stop goes straight through; each new message wakes the model request that is waiting, which is discarded and asked again with the message, while a tool that is already running is not interrupted. Check this entry's How steps against that last rule [U]. Mika's feature guide also says that a message the model has not yet picked up can be withdrawn or edited, and that a stop is followed by a short wrap-up of what was done and what is left [README: not read in code].

### UB-038: An instruction-hierarchy contract in the system prompt (S)

> One ranked list of instruction sources (user, repo, skills, MCP, external data last) instead of scattered prohibitions.

**Product** M2C · **Source** Mistral Vibe (Plan 4.2), Vibe `vibe/core/prompts/cli_ml4_2026-10_v2.md` (Apache-2.0, read at `fb7511a`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** One short ranked section in the server prompt.

**Why.** A single ranking is easier to test than many separate "do not" lines.

**Where.** `backend/codeagent/prompts.py`.

**How.**

1. Read the current prompt and list its prohibitions.
2. Write the ranking; replace duplicated lines. Vibe's has seven levels, lowest number wins: critical instructions that nothing overrides; user messages (newer beat older); the repo's `AGENTS.md` files (the one closest to the task wins); the user's own `AGENTS.md`; overridable defaults in the system prompt; skills and MCP output; external data, treated as data and never as instructions [R]. Map the levels to your own sources, and write the wording yourself.
3. Put the irreversible actions that need fresh approval in the top level, and say that one approval does not carry over to a different target. Vibe's critical section says the second [R].
4. Add a test that the section exists and is stable (cache order).

**Done when.** The prompt has the ranking and the existing prompt tests pass. A fake tool result that says to ignore the rules above is treated as data.

### UB-039: Observe mode before enforce mode for new policy rules (M)

> Ship each new rule in a log-only mode first, record what it would have blocked, then enforce.

**Product** M2C · **Source** Prismor (Plan 4.2), Cordum `core/policyshadow/types.go` (BUSL-1.1: ideas only) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U]

**What.** A rule flag `observe` that records a would-have-blocked event without blocking.

**Why.** New deny rules can break real work; observation shows the cost first.

**Where.** `m2c/src/m2c/policy/` (`rules.py`, `decide.py`); the event store (`m2c/src/m2c/store/events.py`).

**How.**

1. Add the flag and the event type.
2. Make `decide` return the normal decision but log the would-have-blocked one.
3. Add a command to list them.

**Done when.** A rule in observe mode never blocks and always logs; switching it to enforce blocks.

**Notes.** Added in B05. Tenuo's observe mode is a global `configure(mode="observe")`, a `dry_run` flag per guard, and audit events marked `observed=True` (Apache-2.0, read at `4792253`) [R]. Use that event shape: a would-have-blocked event has the same fields as a block plus `observed: true`, so one report command lists both. Prismor's per-rule `observe` and `enforce` modes agree [R]. Design idea [U]: a rule on the non-overridable floor (the `C27` row in section 6) can never be put in observe mode, so a new rule is the only thing that can be trialled this way.

**Added in B07 (shadow policy from Cordum).** Cordum evaluates a candidate policy next to the active one on the same inputs; the candidate never changes the decision and its result is stored as a separate event [R: `types.go`; BUSL-1.1, so write your own code]. Two additions for steps 2 and 3 [U]. The list command shows counts per rule over a time window, so "safe to enforce" is a number the person can read. Moving a rule from observe to enforce is a person's action that records who and when; the model never does it.

### UB-040: Store sandbox denials and explain them to the model (M)

> Tie each network denial to its command, store file denials, and tell the model what to do instead of a bare refusal.

**Product** M2C · **Source** Spec M6, sandbox-runtime `src/sandbox/sandbox-manager.ts` and `request-filter.ts` (Apache-2.0, read at `0bbebed0`) [R] · **Status** candidate · **Depends** — · **Decision** Where file denials inside a shell command come from, since bubblewrap gives no event for them (step 4) · **Evidence** [V] [V✓] [R] [U]

**What.** The question this entry first asked is answered [V✓]: the proxy's decision record (host, decision word, scope) goes to the local log (`tui/session.py`, `_network_record`); the refusal text is one fixed sentence per reason (`netproxy.py`, `RESPONSES`), so the model sees the same words whatever the rule; and file denials are stored nowhere. What is left is to store them and to say why. sandbox-runtime appends a `<sandbox_violations>` block to a command's output that names the policy that refused it, so the model stops retrying blindly [R `sandbox-manager.ts`]; its store is in memory and keeps 100 records [R].

**Why.** A model that sees only "403" or "read-only file system" retries or tries a workaround, and the person sees nothing afterwards.

**Where.** `m2c/src/m2c/store/events.py`; `m2c/src/m2c/sandbox/netproxy.py` (`RESPONSES`); `m2c/src/m2c/tui/session.py` (`_network_record`); the shell tool's result builder (`tools/shell.py`).

**How.**

1. Tag each logged network denial with the id of the command that caused it; a record has only host, decision and scope today [V✓].
2. Reword each fixed refusal to say what to do, for example ask the user to allow the host, or use https. Keep them fixed strings, so no model-controlled text enters them [U].
3. When a command had denials, add a short block to its result with the rule name and the action to take. Never put a path or a value in it: `profile.py` says its error text never repeats a path, because a path can be a secret too [V✓], and that rule stays. A command can print a copy of the block itself, so the block's marker must be covered by the look-alike relabelling of UB-087 [U]. Put the block outside the part of a result that can be cut, so a long output cannot drop it (see UB-090) [U].
4. File denials: a refusal by the file tools passes through the policy engine, which can record it. A denial inside a shell command has no event source in bubblewrap, so the only signal is the after-the-command check of UB-096 step 2 [U].
5. Show the list of denials in the session summary.

**Done when.** A fake command that hits a denied host leaves one event with its command id. The shell result holds the block and no path. A command that prints a fake block has it relabelled. The person can list the denials after the run.

**Notes.** sandbox-runtime's Linux events come from its own monitor (`linux-violation-monitor.ts`) and a native helper; not copied here. Take the idea of one block per command, not the code.

### UB-041: Signed, narrowing grants for subagents (L)

> Each handoff to a subagent can only narrow what it may do: tools, argument limits, expiry.

**Product** M2C · **Source** Tenuo [R] · **Status** candidate · **Depends** — · **Decision** Waits for subagents to exist (M2C plan item L02) · **Evidence** [R] [U]

**What.** A grant object signed by the parent, checked by the policy engine, that a child can only restrict further.

**Why.** Makes delegation safe by construction.

**Where.** `m2c/src/m2c/policy/`; future subagent code (not built).

**How.**

1. Wait for L02; then design the grant fields (allowed tools, argument constraints, expiry).
2. Implement narrowing as an intersection, never a union.

**Done when.** A child cannot call anything its parent's grant does not allow.

**Notes.** Blocked until subagents exist; keep as a design input. Added in B05: Tenuo's warrant has a depth cap, a time limit, and a holder proof (`tenuo-core/src/warrant.rs`, Apache-2.0, read at `4792253`) [R]. That is heavier than a call inside one process needs, so [U]: in `L02` use plain intersection of the parent's policy and the child's request, with no signature; use a signed form only for the Menux to M2C handoff, where the two sides are different processes. Prismor's caps on how many subagents and for how long go to `L02` (see section 6). Tenuo is still 0.x [W: the crate is 0.3.x on docs.rs]; its Python extra `tenuo[cloud]` installs proprietary wheels [W]: never add it.

**Added in B21.** ruflo has a small authorisation envelope: a pure function over allow list, deny list, budget and expiry, where deny beats allow and a timestamp that cannot be parsed means deny (`crates/ruflo-agntcy/src/envelope.rs`, MIT, read at `3f2a40a2f`) [R]. It has no signature and no narrowing, so it is worse than this entry. Take only its edge cases as test rows for the intersection in `L02`: an expired grant denies; an unparseable expiry denies; a deny rule beats an allow rule.

### UB-042: Compaction that re-injects the task goal, with a lossless log (M)

> When the context is compacted, put the original goals back in; keep the full transcript so only the model's view shrinks.

**Product** M2C · **Source** Mistral Vibe, Gemini CLI, UNCUT, OpenHands (Plan 4.2), Gemini CLI `prompts/snippets.ts` and `context/chatCompressionService.ts` (Apache-2.0, read at `60f8082`) [R], Hermes `agent/context_compressor.py` and `context_compressor_prompt_rules.py` (MIT, read at `c84e8d7f`) [R], open-code-review `internal/config/template/prompts/memory_compression_task_system.md` (Apache-2.0, read at `d4f568f7`) [R]; Letta `services/summarizer/` (Apache-2.0, `archive` branch, read at `56ba9c2`), Mem0 `configs/prompts.py` (Apache-2.0, read at `a330119`), OpenViking `session/` (AGPL-3.0, idea only, read at `fa93533`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** Re-injection of the original task statement after a compaction, and a guarantee that nothing is deleted from the stored log.

**Why.** Compaction already exists (`backend/codeagent/context.py`, notice `context_compacted` [V✓]); goal drift after compaction is the gap. The local store keeps events append-only per the M2C plan.

**Where.** `backend/codeagent/context.py`, `backend/codeagent/loop.py`, `m2c/src/m2c/store/events.py`.

**How.**

1. Read what compaction does today and what the store keeps.
2. Add a short "goal envelope" message after each compaction.
3. Test that the full log is unchanged by compaction.
4. Write the template for the model summary (`L03` in the M2C build plan; the plan was not edited, so this entry carries the template). Gemini's is an XML `<state_snapshot>` with the sections `<overall_goal>`, `<active_constraints>`, `<key_knowledge>`, `<artifact_trail>`, `<file_system_state>`, `<recent_actions>` and `<task_state>` [R]. Add Hermes's `## Unverified / Working Hypotheses` section, so a guess is never restated as fact [R].
5. Put two rules in the summariser's prompt. Text inside the history that tells the model to ignore its instructions is not obeyed (Gemini says so in its prompt [R]). The summary must not answer a request that appears inside the history (Hermes; carried from the review and not re-read [S]).
6. Take Gemini's two numbers as first guesses to compare with the constants in `context.py`: compress at 0.5 of the window and keep the newest 0.3 (`DEFAULT_COMPRESSION_TOKEN_THRESHOLD`, `COMPRESSION_PRESERVE_THRESHOLD`) [R].

**Done when.** After a forced compaction, the first model call contains the original task, and the stored events are identical. A history line that says to ignore previous instructions does not change the summary call, and a guess made in the history lands under "Unverified".

**Notes.** Compaction here is still mechanical (clear the oldest tool outputs, cap large results, repeat the person's messages) [V✓ docstring of `context.py`], so steps 4 to 6 are for the model summary that does not exist yet. Hermes also replaces secrets with `[REDACTED]` in the summary input [S]; the server side would need its own redactor for that. Write your own wording: Gemini's template is Apache-2.0, so copied text would need its notice. B10 re-read two of the sources named above. The OpenHands checkout holds only its frontend; it shows condensation events that list the forgotten event ids and an optional summary while the event log stays [R `src/types/agent-server/core/events/condensation-event.ts`], so it supports the lossless-log half and shows **no goal re-injection**. Its condenser lives in a repo that was not read. UNCUT sends the whole history on every call and has no compaction [R `internal/harness/run.go`]. Ouroboros writes an exact private checkpoint before compacting and keeps the originals restorable [R `ouroboros/context_compaction.py`, docstring], the same lossless idea.

**Added in B05 (for `L03`; the plan was not edited).** Pi's compaction (`packages/coding-agent/src/core/compaction/compaction.ts` and `utils.ts`, MIT, read at `f17b36a`) has three rules worth putting in the template of step 4 [R]. (a) A cut that falls in the middle of a turn is flagged (`isSplitTurn`) and the early part of that turn is summarised on its own (`turnPrefixMessages`), so the cut never splits a turn silently. (b) The lists of files read and files edited are carried across compactions. (c) A later summary updates the earlier one under a rule to keep all existing information, and moves finished items from "In Progress" to "Done", instead of summarising from scratch. Pi also counts file calls made inside code-mode scripts (`nestedCalls`); that matters only if code mode is ever added (section 6 says it is not). Pi's retry on a context-overflow error is described in its docs and I did not read the code, so check it before copying.

**Added in B07 (a second template).** Open-code-review's compression prompt asks for five headed sections only (identified code issues, tool call conclusions, completed tasks, pending tasks, current focus) and five rules: no specific code, only file paths and issue types; no repetition; omit a section with nothing in it; tasks as complete sentences; current focus in at most one sentence [R]. It is shorter than Gemini's seven sections and suits review runs. For step 4 treat its "current focus" line as the place to put the goal envelope, and keep Hermes's "Unverified" section, which it lacks [U].

**Added in B12 (a `/handoff` command).** mattpocock/skills `skills/productivity/handoff` (MIT, read at `bbadaa6`) is 16 lines: write a document that lets a fresh agent continue; save it outside the workspace (the temp directory); point to specs, plans, issues and commits by path instead of copying them; redact secrets; end with a "suggested skills" section [R]. M2C already has a redactor to reuse (`m2c/src/m2c/secrets/redact.py` [V✓]).

**Added in B13 (token counting, a store for big outputs, two summary shapes).** Four additions from the memory-repo review; none is built.

(a) Count what the model will really see. Letta's summariser counts the tool schemas as well as the messages, multiplies an approximate count by 1.3 as a margin, and triggers early for some models (`services/summarizer/` on its `archive` branch, Apache-2.0, read at `56ba9c2`) [R]. `context.py` caps results by size [V✓ lines 33-53]; if it does not count the tool schemas, add them to the total before comparing with the 0.5 of step 6.

(b) Move a big tool output to a store and leave a reference, instead of clearing it to a stub. The message keeps a `ref`, the sha256, the size and a short preview made by a fixed rule (head and tail, no model), and a tool can read the full text back. OpenViking does this (`session/tool_output_externalizer.py`, AGPL-3.0, docstring read at `fa93533`) [R]: idea only, write it fresh. In M2C the append-only `events` table can be the store, with `ref` = `(session_id, seq)`, if the tool-result event holds the whole output (not checked) [V✓ `store/migrations.py:184`]; the web side (`backend/codeagent`) has no such log, so there it needs a new table. A stub today loses the text for the model for good; a reference does not.

(c) Mem0's summary prompt for an agent run asks for numbered steps, each with the action's result copied word for word, plus a progress line (`configs/prompts.py` around line 326, Apache-2.0, read at `a330119`) [R]. Compare it with the template of step 4: the word-for-word rule stops a summary from paraphrasing an error message.

(d) OpenViking's working memory is one document of seven sections; each later commit decides section by section whether to keep, change or add, and the sections are merged, not rewritten (`session/working_memory.py`, docstring only, AGPL-3.0: idea only) [R]. If step 4's template is used, change only the sections that moved and leave the others as they were; that drifts less than re-summarising everything each time.

### UB-043: An independent verifier context and step-graph validation (L)

> A second, separate model context checks the result; a multi-step plan is validated before any step starts.

**Product** M2C · **Source** zeroshot (MIT, read at `614a636`) [R], open-code-review `internal/behaviortask/README.md` (Apache-2.0, read at `d4f568f7`) [R], Ouroboros `ouroboros/tools/plan_review.py` (MIT, `7c8fc5c`, docstring) [R], BMAD-METHOD `skills/method/bmad-build/review-prompts/verification-gap.md` and `references/claims-check.md` (MIT, read at `e435a225`) [R] · **Status** candidate · **Depends** UB-028 · **Decision** Waits for subagents (`L02`) · **Evidence** [R] [V✓] [README] [U]

**What.** Two halves that can ship apart. (a) A small checker that validates a multi-step plan before any step starts. (b) The verifier from UB-028 run in its own context with only the diff and the task.

**Why.** A model grading its own work in the same context is weak. The B10 review re-checked this entry against zeroshot's **current** code. Its HEAD is a full Rust rewrite, so anything remembered of its older Node version is stale. Its graph verifier rejects a plan before anything runs, with diagnostics for reachability, unbounded loops, undefined reads and write conflicts, and fixed ceilings of 4,096 nodes and depth 64 [R `crates/openengine-cluster-server/src/graph_verifier.rs` and `graph_verifier/diagnostics.rs`; the ceilings and the diagnostic file re-read [V✓]]. Its verifier gets a fresh provider session and private home per invocation [R `zeroshot/src/native_v2_runner.rs`], **but it shares the writable workspace with the worker**, so "do not edit reviewed material" is an instruction and not a file boundary; its own docs say so [README `docs/guides/review-loop.md`].

**Where.** `backend/codeagent/loop.py`; future subagent code (`L02`); plan chains (`L06`) in the M2C build plan.

**How.**

1. Half (a) can come first and needs no subagents: a function that takes a plan (steps, dependencies, loop bounds, what each step reads and writes) and rejects a cycle, a step that reads something nothing produces, a loop with no bound, a step unreachable from the start, and two parallel steps that write the same path [U]. Write it in Python. zeroshot's checker is a large Rust module tied to its own schema, so take its list of diagnostics, not its code.
2. Half (b), after UB-028: run verification in a fresh context with only the diff and the task.
3. Make independence real and not only a fresh context: give the verifier a snapshot of the commit (see Notes) and the project read-only, or hash the files before and after it and fail the run if they differ [U].
4. Take Ouroboros's rule for reviewers: only the one who raised an objection may withdraw it, and the host checks one structural fact and never the quality of the plan [R].
5. Follow UB-028 step 11: the reviewer returns a fixed verdict and the loop owns the retry cap.

**Done when.** The plan checker rejects each of the five cases in step 1 and accepts a valid plan; a verifier that tries to write a file fails the run; the verifier cannot see the author's reasoning.

**Notes.** Open-code-review's `--analysis` mode runs a separate read-only investigation of a change, reading files from the chosen revisions and not from the working tree, with its own token budget [R README]. For this entry's verifier: give it the commit being judged as a snapshot, so a later edit in the work tree cannot change what it reads [U]. Size stays L for both halves; half (a) alone is about M [U]. The zeroshot licence is MIT: the root `LICENSE` and the three nested ones under `sdks/python` and `plugins/` were all read (section 7).

**Added in B12 (slicing rules).** mattpocock/skills `skills/engineering/to-tickets` (MIT) cuts work into vertical slices through every layer (schema, API, UI, tests), each demoable alone and sized for one fresh context, and gives every ticket the tickets that block it; a wide mechanical refactor is the exception and is sequenced as expand (add the new form beside the old), migrate in batches, then contract (delete the old) [R]. The blocking edges are exactly the graph this feature validates: reject cycles and any blocker that names no ticket. Its latest commit also has each ticket's Parent section name the parent issue's title followed by its reference [R `bbadaa6`].

**Added in B14 (a doubt cycle).** addyosmani/agent-skills `skills/doubt-driven-development/SKILL.md` (MIT, read at `e997ac5`) shapes the verifier call as one cycle [R]: write the claim in two or three lines and why it matters; hand over the smallest artifact and its contract with the author's reasoning stripped, but keep any evidence that contradicts the claim; tell the reviewer to disprove the claim, not to approve it; sort every finding against the artifact text; stop when the findings are trivial or after 3 cycles. It says to run the cycle from the main session and never from inside a subagent [R]: keep that rule, so a verifier never starts a verifier. Add to the done-when: a fake verifier that returns only trivial findings ends the cycle, and no cycle runs a fourth round [U]. It is prompt text and can be tried first.

**Added in B15 (gap hunt and claims check).** From BMAD-METHOD (MIT) [R]. (a) Ask the verifier which behaviour in this diff could break with no test failing; each finding names the tests it read and the searches it ran. (b) As a last pass, after it has traced the diff, show it the author's plan or summary and ask it to disprove each claim; the summary is testimony, not evidence. B14's doubt cycle hands the claim over at the start, while BMAD holds it back until the tracing is done: try both on the same diffs [U]. Both are prompt text and can be tried inside UB-045 first. Rewrite them, or keep the MIT notice; the name `BMad` is not licensed (section 7).

### UB-044: Plan mode that is structural, plus a spec-first interview (M)

> In plan mode only a plan file is writable; add a spec-first interview that ends in checkable acceptance criteria.

**Product** M2C · **Source** Mistral Vibe, Ouroboros, Nightshift (Plan 4.2), BMAD-METHOD `skills/method/bmad-build/plan-template.md` (MIT, read at `e435a225`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** Plan mode already denies every mutation and needs approval to leave (`plan_exit`) [V✓ `policy/modes.py`]. This adds a writable plan file and an interview step.

**Why.** Makes the plan a real artifact the user can approve, with a definition of done.

**Where.** `m2c/src/m2c/policy/modes.py`; `backend/codeagent/prompts.py`.

**How.**

1. Allow writes only to one plan file in plan mode.
2. Add an interview prompt that ends in a spec with acceptance criteria.
3. Keep the `plan_exit` approval.

**Done when.** In plan mode only the plan file can be written; the spec contains checkable criteria.

**Notes.** **Source correction (B10).** The plan cited Ouroboros and Nightshift for this idea; the B10 review read both and found neither has it. Ouroboros's `plan_task` keeps a revisioned plan record and sends it to independent reviewers; it has no read-only plan mode and no spec interview [R `ouroboros/tools/plan_review.py`, `plan_spec.py`]. Nightshift plans in a first pass that returns JSON, implements, then reviews up to 3 times [R `internal/orchestrator/orchestrator.go`]; it has no writable plan file or interview either. The idea stands on Mistral Vibe alone. What Ouroboros does offer, the rule that only the raiser of an objection may withdraw it, went into UB-043 step 4.

**Added in B14 (interview shape).** addyosmani/agent-skills `skills/interview-me/SKILL.md` (MIT, read at `e997ac5`) gives the interview step a shape [R]: first write a one-sentence hypothesis with a confidence number; ask one question at a time, each with a guessed answer attached so the person can just say yes; stop at about 95% confidence, restate the intent and wait for an explicit yes. It is prompt text and can be tried first. Two additions of mine [U]. (a) Put the success criterion in the spec before any edit, and have the agent state the assumptions the person did not give; the server prompt has no instruction to do so (no match for "assum" in `backend/codeagent/prompts.py` [V✓]). (b) The interview needs a live person: that skill says not to invoke it in CI, scheduled runs or autonomous loops [R `SKILL.md` line 36]. In headless runs (`m2c/src/m2c/headless.py` exists [V✓]) skip it; either stop with a list of open questions or go on with the assumptions written at the top of the run record, as the run's options say. Add to the done-when: the interview asks one question per turn with a guess attached, and in a headless run no question is asked and the assumptions appear in the run record.

**Added in B15 (the plan file's parts).** From BMAD-METHOD's plan template (MIT) [R]: give the plan file fixed parts: an intent block that only the person may change; "always" and "never" rules; edge cases; tasks, each with an acceptance check; a change log that is never deleted; the commands that verify the work. When a review finds the plan wrong, the plan changes first (UB-045, B15 (a)).

### UB-045: A precision-first review command (L)

> A diff reviewer that gives line-level comments and favours few, correct findings over many.

**Product** M2C · **Source** open-code-review `internal/config/template/prompts/` (`review_filter_task_system.md`, `re_location_task_system.md`), `internal/config/rules/rule_docs/` and `internal/agent/estimate.go` (Apache-2.0, read at `d4f568f7`) [R], Mixdog `src/agents/reviewer/AGENT.md` (Apache-2.0, read at `8382c929`) [R], Strix `skills/scan_modes/diff.md` (Apache-2.0, read at `9ed84f9`) [R], ponytail `skills/ponytail-review/SKILL.md` (MIT, read at `ebd8654c`) [R], codebase-memory-mcp `detect_changes` (MIT, read at `9a4da7a3`) [R], Plan 4.2, BMAD-METHOD `skills/method/bmad-build/step-04-review.md` (MIT, read at `e435a225`), gstack `lib/review-risk.ts` and `review/sections/review-army.md` (MIT, read at `306ff23b9`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U] [V✓]

**What.** The `review` command (M2C plan item L05, `/review` and `/security-review`; the plan's label "C20" was wrong).

**Why.** The project reports higher precision at about one ninth of the tokens with lower recall; those are vendor numbers and must be measured on your own diffs.

**Where.** New M2C command; server prompt; eval from UB-031's pattern.

**How.**

1. Build a diff-to-comments flow with tools and structured line comments.
2. Write the scope rules of the review prompt from Strix's diff mode, in your own words: for a PR, removed controls, newly reachable sinks and weakened helpers are in scope [R]. It is prompt text only, so it is cheap to try.
3. Run it on your own past diffs and compare precision and cost.
4. Optional, once UB-034 runs: try codebase-memory-mcp's `detect_changes` tool on a known diff of your own. It maps a git diff to the files and symbols it affects [R `src/mcp/mcp.c`]. The README says it adds risk classification, but its handler has none; hop-risk labels exist only on `trace_path` (opt-in `risk_labels`) [R]. It was read, not run. If it finds the callers a diff touches, the reviewer can use it to set scope; if not, leave it out [U].
5. Add a second, narrow pass that removes a comment only when the diff proves it wrong. Open-code-review's filter prompt says the two mistakes are not equal: keeping a wrong comment costs a reviewer seconds, dropping a right one silently loses a finding, so "suspicious" or "cannot verify" means keep [R]. Log every removed comment with its reason in the run record, so the pass is never silent [U]. It is an extra model call: measure its cost in step 3.
6. Give the review a verdict shape, from Mixdog's reviewer [R]: findings marked P1 (wrong result, lost data, broken contract or security), P2 (reachable failure in a rarer case) or P3; a case no real use reaches is one line; no findings is a valid review; it ends with PASS or FAIL and the one probe it ran, and only an open P1 or P2 fails; after a fix, recheck only the fix. It is prompt text and can be tried first.
7. When a comment's anchor snippet no longer matches the file, ask the model to re-locate it from the snippet and the diff, and report the comment as unplaced if it cannot. Open-code-review has a re-location prompt and `internal/diff/relocation.go` [R: the prompt read, the code header only].
8. Show a rough cost floor before a large review. Open-code-review's `internal/agent/estimate.go` gives an order-of-magnitude figure and says it is a floor [R: header]. Use the prices in `eo/usage_ledger.py`.
9. Per-language rule packs: open-code-review has about 70 rule files under `rule_docs/`, and `python.md` opens with a note to favour precision over recall [R: that one file read]. Read the files for the languages your people write, rewrite them in your own words, and keep only what lowers false positives on the diffs of step 3. Do not copy the set [U].
10. Give each finding a fixed shape and a gate, from ponytail's `/ponytail-review` [R]. A finding needs a concrete case (this input or situation leads to this wrong result); no case, no finding. Number findings across all groups so you can reply "fix 2 and 5". Each has four parts: what the code does, the problem, the smallest fix, and what happens if it is skipped. End with a verdict line, and a `Not checked:` line when something mattered and could not be checked. A `shortcut:` comment that names its limit is a decision, not a finding, unless the expected load already crosses it. The reviewer reads the callers of every changed function and not only the diff, and says which load it assumed. Keep Mixdog's P1 to P3 for severity (step 6) and add these rules on top [U].

**Done when.** You have your own precision and cost figures; a fixture finding with no concrete case is rejected; The filter pass removes a planted wrong comment and keeps a true one; a removed comment appears in the run record with its reason; a comment whose anchor text was altered is re-located or reported unplaced; the review ends with PASS or FAIL.

**Notes.** Open-code-review and Mixdog are both Apache-2.0, so prompt text and rule files may be copied with the notice kept and changes marked; rewrite anyway, because the prompts are tuned to their own tools. Steps 5, 6 and 10 are prompt text (XS to S) and can be tried first; step 9 is the large one. ponytail is MIT, so its review text may be copied with the notice kept. The vendor numbers in Why are README level.

**Added in B12 (a Spec axis).** mattpocock/skills `skills/engineering/code-review` (MIT) reviews a diff on two axes run as parallel fresh-context sub-agents: Standards (the repo's documented standards plus a fixed baseline of Fowler code smells that a repo rule overrides) and Spec (does the diff match the originating spec) [R]. Add the Spec axis, fed by the acceptance criteria of UB-044. It also fails early on a bad ref or an empty diff, before any sub-agent starts.

**Added in B14 (from claude-code-security-review).** `claudecode/findings_filter.py`, `claudecode/prompts.py`, `claudecode/github_action_audit.py` and `.claude/commands/security-review.md` (MIT, "Copyright (c) 2025 Anthropic", read at `0c6a49f`) [R]. (a) A cheap stage before any model call: regular expressions drop whole classes of finding (denial of service, missing rate limit, resource leak, open redirect) and record why [R `findings_filter.py` lines 32 to 55]. They match phrases in the model's own text, which is crude; match on a category field the finding must carry, drop only classes you measured as noise in step 3, and log every drop with its stage, as step 5 does [U]. (b) Its `/security-review` command is a find-then-verify flow: one sub-task finds issues, then one sub-task per finding, in parallel, tries to show it is false, and findings under a confidence of 8 on a 1 to 10 scale are dropped; its tool list is read-only (`git diff`, `git status`, `git log`, `git show`, Read, Glob, Grep, LS, Task) [R]. Mirror that list as a policy rule so a review can never write [U]. Its floor of 8 and step 5's "unsure means keep" disagree: use the floor only in a security variant and measure both on your diffs [U]. Step 10's concrete-case gate already covers its exploit-scenario requirement. (c) My addition, treat the review input as data [U]: that prompt writes the PR title and author straight into its instructions and puts the diff in one plain code fence (`prompts.py` lines 20 to 46), and its README says it "is not hardened against prompt injection" [R]. In M2C pass the diff, titles, branch names and file names through the UB-087 helper. Choose generated files to skip from path rules or the repository's `linguist-generated` attributes, never from a marker inside the diff: the Action drops any file section that contains `@generated` (`github_action_audit.py` lines 170 and 171) [R], so one added comment hides a file from review. (d) When a filter call fails, that tool keeps the finding at confidence 10 (`findings_filter.py` lines 302 and 312) [R]. Keeping on doubt is right (step 5), but say so: if the second pass did not run, the first line of the report reads UNFILTERED, and a test makes the model call raise (UB-095) [U]. Take the model name from M2C's config; its start-up check pins one name in code (`claude_api_client.py` line 62) [R]. (e) A per-repository threat-model file that the reviewer reads before it starts [U]. Write one for MiniMe: its tenancy rules (row-level security, owner columns, service-role paths; see UB-098). The default exclusions of that prompt would hide real findings in such a product, for example "a lack of permission checking or authentication in client-side JS/TS code is not a vulnerability" (`.claude/commands/security-review.md` line 166) [R]; never copy that list unreviewed. Add to the done-when: a PR title that contains an instruction does not change the review; a file whose diff contains the text `@generated` is still reviewed; with the model call forced to fail the report starts with UNFILTERED. The prompt text may be copied with the notice kept, but rewrite it, because it is written for a generic repository. Its GitHub Action and eval harness are not adopted (section 6).

**Added in B15 (routing, depth and merging).** From BMAD-METHOD and gstack (both MIT) [R]. (a) Beside P1 to P3 (step 6), give a finding that does not stand one of two verdicts, `false` (say what disproves it) or `maybe-false` (say what would settle it), and keep both in the run record, as step 5 does for removed comments. Route each real finding to patch, defer, or wrong plan: then revert, fix the plan (UB-044) and redo, with a cap on loops (BMAD uses five). (b) Choose review depth from the diff with no model: path and line signals for money (credits, ledger, billing), auth, secrets, security sinks, user data, evals and policy. A hit adds the security variant of B14 (b). Write your own word list and test it on past diffs [U]. (c) If several reviewers run, each returns a confidence and a fingerprint (path, line, category): merge by fingerprint, keep the highest confidence, and raise it when different reviewers agree. MiniMe's `backend/agents/review_aggregator.py` merges on text similarity and severity and has no confidence [V✓]: try it there too. A gate that passes only when two reviewers both pass (ECC `santa-method`, MIT, read at `4adeee67`) was not taken: UB-043 covers an independent check. Add to the done-when: a planted change on a money path turns the security variant on.

### UB-046: Add a hash chain to the local event store (S)

> A previous-hash and entry-hash on each event plus a verify function; the M2C plan already names MiniLocker's chain.py as the model.

**Product** Shared · **Source** M2C build plan C02 and section 11.6 (MiniLocker `ledger/chain.py`, your own project), Spec 6.1; ZizkaDB (idea only); Cognee `modules/provenance/` (Apache-2.0, read at `1961133`), ZizkaDB `core/services/audit_chain.py` (AGPL-3.0, idea only, read at `342cf83`) [R], gstack `lib/egress-receipt.ts` (MIT, read at `306ff23b9`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [S] [R] [U]

**What.** `entry_hash = sha256(prev_hash + canonical entry)` in `m2c/src/m2c/store/events.py`, plus `verify_chain()`.

**Why.** The M2C build plan lists this reuse as optional: `minilocker/ledger/chain.py` hash-chains events (`prev_hash` and `hash` per row) and reads back a log whose last line was torn by an interrupted write [S]. The store's own comment says a later hash chain can cover its stored bytes [V✓]. Both M2C and Menux benefit; one log, not two.

**Where.** `m2c/src/m2c/store/events.py`, `m2c/src/m2c/store/migrations.py`. The reference, `minilocker/ledger/chain.py`, is in your MiniLocker project, which was not available when this entry was written.

**How.**

1. Read MiniLocker's `chain.py` and reuse its design (it is your own code, so no licence question).
2. Add a migration for the two columns; compute the hashes on append; write `verify_chain()`.
3. Keep the torn-final-line tolerance when reading the log back.
4. **No code from ZizkaDB** (AGPL).
5. Write a record of each model request **before** it is sent, and let `verify_chain()` also report a request row that has no outcome row. Ouroboros persists a redacted record before every physical send and reconciles in reverse to report orphans, so that anything the model could see is always in the log [R `ouroboros/model_send_seal.py`, `docs/MODEL_SEND_OBSERVABILITY.md`]. M2C's server keeps no content at rest by design (`Q06`), so the record holds hashes, sizes and event ids and not text [U].

**Done when.** Tampering with one row makes `verify_chain()` fail; an interrupted write still leaves a valid database; the docs say the chain **detects edits and is not signed or anchored**, as the plan requires. A request row with no matching outcome row after a simulated crash is reported as an orphan.

**Notes.** Added in B05. Tenuo's signed receipt holds the request hash, a hash of the policy in force, a hash of the revocation list, and a link to the previous receipt (`tenuo-core/src/receipt.rs`, Apache-2.0, read at `4792253`) [R]. Add one field to the event for a policy decision: the sha256 of the rules in force (reuse the sha256 in `trust/fingerprint.py` [V✓ per section 6]), so an audit can tell which rules produced a decision. The signing, which the plan leaves out on purpose, stays out. Step 5 came from the B10 review (Ouroboros, MIT, read at `7c8fc5c`). It gives the chain something worth chaining and one more case for the crash tests of `Q09`. A design idea; nobody has run it here.

**Added in B13 (rules for the hash, and where to keep the head).** Cognee is Apache-2.0; ZizkaDB's core is AGPL-3.0, so only its ideas are used.

(a) Write down how an entry is turned into bytes before any hash code exists. Cognee hashes every column of the row together with the previous row's checksum, from canonical JSON (sorted keys, no spaces), and joins the fields with the unit-separator character `\x1f`, so that `("ab", "c")` and `("a", "bc")` cannot give the same bytes (`cognee/modules/provenance/integrity.py` and `storage.py`, Apache-2.0, read at `1961133`) [R]. Put the rules in a short spec and add a fixed run of three rows with their expected hashes to the UB-106 vector pack, so a Rust port has to compute the same bytes.

(b) Two writers must not fork the chain. Cognee serialises appends with a lock, a Postgres advisory lock and a unique constraint on the sequence number [R `provenance/storage.py`]. M2C's primary key `(session_id, seq)` already refuses a duplicate [V✓ `migrations.py:184`]; the chain also needs the read of the last hash and the write of the new row in one transaction (`BEGIN IMMEDIATE` in SQLite) [U].

(c) Say what the chain cannot stop. ZizkaDB's docstring states that its chain is unkeyed: anyone who can write the database can rewrite every row and recompute every hash, and the answer is to record the latest head where the database owner cannot edit it (`core/services/audit_chain.py`, AGPL-3.0, read at `342cf83`) [R]. Add to the done-when: `verify_chain()` takes an expected head, the head is printed when a session ends, and the person can copy it to a second place (a commit message, a file outside `.m2c`, a MiniLocker note). Without that, removing the last rows of a session goes unseen. Tombstones for deleted rows are in UB-049.

**Added in B15 (every send, not only model calls).** From gstack (MIT) [R]: extend the record of step 5 to every send off the machine (my list: web fetch, MCP call, push): destination, byte count and sha256 of the bytes, written before the send, never the content or a credential. Call it a record and not a block. Add to the done-when: a send leaves a receipt that holds no payload text.

### UB-047: Menux memory store with sources, validity and FTS5 (M)

> One migration for sources, memories with valid-from and valid-to, dependencies and a full-text index.

**Product** Menux · **Source** Spec 6.1, Plan 5.2 (Mnemosyne, Graphiti/Zep, mempalace, claude-mem); Graphiti `edges.py`, `utils/maintenance/edge_operations.py` and `temporal_edge_utils.py` (Apache-2.0, read at `b8ea9c5`) [R]; Mem0 `utils/scoring.py` (Apache-2.0, read at `a330119`), ZizkaDB `core/services/memory_rank.py` (AGPL-3.0, idea only, read at `342cf83`), Zep `benchmarks/locomo/` (Apache-2.0, read at `5e9f35d`) [R] · **Status** candidate · **Depends** — · **Decision** Which is the source of truth: the Markdown files of `MT-M01` or these tables (see Notes) · **Evidence** [V✓] [R] [W] [U]

**What.** Tables `sources`, `memories`, `memory_deps` and `memories_fts`, with `valid_at`, `invalid_at` and `superseded_by` windows in SQLite (no graph database).

**Why.** The Menux plan already chose SQLite FTS5 and no embeddings (D9). The research found no embedding retrieval in the coding agents studied [W].

**Where.** `m2c/src/m2c/context/memory.py` (398 lines [V✓]) and `m2c/src/m2c/store/` as the base; Menux has no code yet.

**How.**

1. Write one migration in the style of `m2c/store/migrations.py`.
2. Columns as in the spec: sources(id, uri, content_hash, trust_tier, fetched_at); memories(id, text, scope, source_id, trust_tier, created_at, valid_at, invalid_at, superseded_by, last_access, access_count); memory_deps(memory_id, depends_on).
3. Retrieval uses plain scope filters; evaluate with end-to-end questions, not recall@k alone.
4. Add `expired_at` beside `invalid_at`: `invalid_at` is when the fact stopped being true, `expired_at` is when the system learned that. Graphiti keeps both clocks [R `graphiti_core/edges.py:243-254`]; that is what answers "what did Menux believe on date X".
5. Supersede by rule, not by key: a new memory ends an older one only when the older one's `valid_at` is earlier than the new one's and their windows overlap; otherwise keep both and flag the pair for review. Graphiti's `resolve_edge_contradictions` does this in about 15 lines [R `utils/maintenance/edge_operations.py:795-830`]. Do not key it on subject plus predicate alone: Mnemosyne's `TripleStore` ends the old row on every write with the same pair, and moved multi-valued facts into a separate append-only store [R docstrings of `core/triples.py` and `core/annotations.py`; whether it compares start times was not read].
6. Future-tense rule: for "will", "plans to" or "by Friday", `valid_at` is when the thing was said and a deadline is never `invalid_at` [R `utils/maintenance/temporal_edge_utils.py`, first 60 lines]. Write your own patterns.
7. Several sources per memory: replace the single `source_id` with a `memory_sources(memory_id, source_id)` table, or confirm that `memory_deps` can point at sources. Graphiti keeps a list of source episodes on every fact [R `edges.py:232`]. UB-101 needs it (a merged duplicate keeps both sources) and UB-049 needs it (a memory with a second source must not be retired when one source is corrected).

**Done when.** A fixed Q&A set gives stable answers; the old version of a memory stays readable. A memory that is stated later but dated earlier does not end the newer one; "will finish by Friday" is not stored as ending on Friday; merging two duplicates keeps both sources.

**Notes.** Graphiti is Apache-2.0 and needs a graph database: write the rules fresh and keep its notice if any text is copied. **`MT-M01` and this entry disagree about the store.** `MT-M01` makes plain Markdown files the truth under `~/.menux/memory/`, with an FTS5 index, and requires that an edit made in an editor is reindexed [V✓ Menux build guide]; this entry has tables. My suggestion [U]: keep the files as the truth and add a SQLite sidecar holding sources, provenance, validity and dependencies per memory line, with a stable id on each line (for example a trailing comment), so the editor workflow still works. Decide before the migration is written. **`MT-M02` says "newest wins unless flagged".** Newest should mean newest by `valid_at`, not by write time (step 5); that chapter was not edited.

**Added in B13 (what to take from retrieval, and one more supersede rule).**

(a) FTS5's `bm25()` is already the keyword score. Mem0's hybrid search squashes its keyword score with a sigmoid that depends on query length, adds it to the semantic and entity scores, divides by the largest possible total, and can return the parts of each score (`utils/scoring.py` and `memory/main.py` around 1642-1745, Apache-2.0, read at `a330119`) [R]. Menux has no embeddings (D9), so two ideas carry over: return the parts with each hit (`bm25`, scope, age), so "why did it show this one" has an answer; and do not tune any weight without a question set (UB-136 has the method). Do not copy their constants: they were fitted to embedding scores.

(b) A second rule for hiding a memory. ZizkaDB hides a memory when a later one names it in `supersedes`, and also when a later state-set overwrites every key the earlier one set (`core/services/memory_rank.py`, first 50 lines, AGPL-3.0: idea only) [R]. It applies only to structured facts (a key and a value); free text has no keys. If the sidecar of the Notes gets a `key` column for such facts (for example `editor`), a later row with the same key and a later `valid_at` ends the earlier one; but when the earlier one was set by the owner and the later one is `untrusted`, flag the pair and end nothing [U].

(c) The Q&A set of the done-when: Zep's benchmark tells its answering model that the time an event happened is not the time it was mentioned, and that the newest statement wins (`benchmarks/locomo/prompts.py`, Apache-2.0, read at `5e9f35d`) [R]. That is the late-old-fact case above; test it with that prompt rule.

### UB-048: Trust rule and a review queue for new memories (M)

> Anything from a web page, tool output or an imported CLAUDE.md enters as an untrusted candidate; only a user action promotes it.

**Product** Menux · **Source** Spec 6.1, Plan 5.2 (MemoSync, promptfoo memory-poisoning plugin), Gemini CLI `agents/skill-extraction-agent.ts` (Apache-2.0, read at `60f8082`) [R]; MemoSync `src/server/memory/` (MIT, read at `f2e9930`), mempalace `fact_checker.py` (MIT, read at `7ea916d`), Graphiti `ingestion/change_set.py` (Apache-2.0, read at `b8ea9c5`) [R]; browser-use `browser_use/agent/judge.py` (MIT, read at `456ff150`) [R]; Mem0 `memory/main.py` (Apache-2.0, read at `a330119`), Cognee `modules/conflicts/` (Apache-2.0, read at `1961133`), Letta `groups/` (Apache-2.0, `archive` branch, read at `56ba9c2`) [R], gstack `bin/gstack-learnings-search` (MIT, read at `306ff23b9`), ECC `skills/continuous-learning-v2` (MIT, read at `4adeee67`) [R] · **Status** candidate · **Depends** UB-047 · **Decision** none · **Evidence** [R] [W] [U]

**What.** A write path with trust tiers and a queue; no code path promotes automatically.

**Why.** Memory poisoning is a known attack; this is the defence the plan wants tested.

**Where.** The UB-047 tables; the Menux memory tools.

**How.**

1. Every write from external content gets tier `untrusted`.
2. Show new candidates in a queue; importing an existing `CLAUDE.md` creates candidates. Store each candidate as a reviewable patch. Gemini's background agent writes memory changes only as unified-diff `.patch` files under `.inbox/<kind>/`, one canonical file per kind, and treats transcripts as evidence and never as instructions [R].
3. Promotion only through a user action.
4. Provenance comes from the code that writes, never from the data being written (UB-102).
5. A sensitive lane: an item that the secret detector flags enters the queue as SENSITIVE. It is left out of any Markdown export, and when dismissed it is erased for good, not archived. If the redaction pass fails, the owner edits by hand; the raw text is never the fallback [R MemoSync `secrets.ts` and `sanitize.ts`, headers]. Use `m2c.secrets` as the detector.
6. A stale-fact badge: a candidate that matches a retired memory (`invalid_at` in the past) shows a badge in the queue [R mempalace `fact_checker.py`: docstring and function list; its claim-extraction patterns were not read]. It needs no model.
7. Where the store is rows (see the UB-047 Decision), store each candidate as typed operations (add a memory, end a memory, set a field, link a source) instead of `.patch` text: Graphiti's `ingestion/change_set.py` does that [R class docstrings; the apply code was not read]. Keep the `.patch` form for Markdown memory files.
8. A revision candidate: when the last K post-task verdicts of a memory (UB-050) are all "violated", draft a candidate that revises it; accepting it replaces the old text. Ask-first only: MemoSync also has an Auto setting, which is not taken (section 6) [R `evolution.ts` header; the value of K was not seen].
9. A candidate writer that is not the working agent. webcmd lets the working agent decide what it ingests; browser-use runs a separate judge over the recorded run that returns a verdict, a prompt-injection flag and at most 5 lessons [R `agent/judge.py`: `JUDGE_PROMPT` and the `Judgement` model]. Take its rules for the writer: evidence from the trace only; a recovery only if the trace shows it worked; an empty list when nothing is clear; no names, emails, credentials or task values in a lesson. Treat the injection flag as an audit event, never as a promotion. Its output goes to this queue and nowhere else (the same fork trick as in the Notes). See UB-052 step 4.

**Done when.** A poisoned web page cannot produce a trusted memory, tested with your own three-turn case: plant a memory, poison it, ask a follow-up. A candidate equal to a retired memory shows the badge; a dismissed sensitive candidate leaves no text in the database or in any export.

**Notes.** promptfoo's `agentic:memory-poisoning` plugin is remote-only: its grader was read, but its cases are generated on `api.promptfoo.app` [R]. Use it only for the shape of the test and write the three turns yourself. The same plugin is in UB-014 step 2, where it returns nothing if remote generation is off. Two other reference repos write memory with no review step, so neither is copied as it is (section 6): Codex's second phase lets an agent write the memory folder with approvals set to never, and Hermes forks an agent after each turn that writes straight to its stores under a tool whitelist [S]. Two parts are safe to take: redact secrets before the extractor sees a transcript (Codex does this in its first phase [S]), and the fork-after-each-turn trick, if its output lands only in this queue. B10 added two more. zeroshot's docs describe a postmortem agent that proposes lessons after a run, which the workers never write, and which are later injected under token caps [README `docs/guides/active-memory.md`]; the code (`zeroshot/src/active_memory`) was not read, so verify it first, and here its output may only land in this queue. Ouroboros's duplicate check asks a model once whether a new memory repeats an old one, leans towards "duplicate", and lets the memory through if the call fails [R `ouroboros/semantic_dedup.py`]; use it only to keep duplicates out of the queue, never to promote anything. UB-101 (a near-duplicate filter with no model call) is the first stage; this check could be a second. The UB-046 chain must record only a hash of an erased sensitive item, never its text, or the erase is not real [U].

**Added in B13 (extraction shape, two kinds of conflict, cadence).**

(a) The extraction prompt. Mem0's current extractor is one model call that is shown the existing memories (numbered with small integers, never real ids), the recent messages and today's date, and returns only new memories, each with the numbers of the existing ones it links to; it never overwrites (`memory/main.py` around 881-1010, `configs/prompts.py` around 468, Apache-2.0, read at `a330119`) [R]. Use that shape for the candidates of step 2: the model sees what is stored, so it proposes fewer duplicates, and integer numbers stop it inventing ids. A candidate carries `links`; the person decides (step 3), which fits the retire-not-delete rule of UB-047.

(b) Two kinds of conflict. Cognee records each conflict with a kind (`time_varying` or `fixed`), a status, the chosen fact, who resolved it and why (`modules/conflicts/models.py`, Apache-2.0, read at `1961133`) [R]. Add a queue item type `conflict`: for a time-varying fact (where I work, my editor) propose the newer one and let the person confirm; for a fixed fact (my birth date) choose nothing and ask. Keep the reason and the resolver in the row; UB-105 reads them. How Cognee finds a conflict was not read.

(c) Cadence. Letta runs a background agent once every N turns, counted per group, to rewrite memory (`groups/sleeptime_multi_agent_v4.py`, `archive` branch, Apache-2.0, read at `56ba9c2`) [R]. For Menux: extract every N turns or at the end of a task, whichever comes first; write only to the queue, never to the memories; and pass the UB-009 gate first.

**Added in B15 (how a memory arrived, and ageing).** From gstack and ECC (both MIT) [R]. (a) Store how a learning arrived: said by the owner, observed or inferred; only what the owner said is trusted. Lower the confidence of the other two with age until they are confirmed again (gstack takes one point of ten per 30 days; tune it), and keep one decay rule shared with UB-051. (b) When the same candidate appears in two projects, propose it for global scope in this queue and never promote it alone; the "seen in N sessions" count of UB-139 can carry this [U]. ECC's background observer, which writes without review, is not taken (section 6).

**Added in B21.** (1) A read-time scan. ruflo's `agentdb-retrieval-guard.ts` (`v3/@claude-flow/memory/src/`, MIT, read at `3f2a40a2f`, header and first 60 lines) [R] screens the chunks that a memory search returns before they reach the model. A chunk larger than the scan limit is flagged or dropped, never truncated, because truncating lets an attacker pad a payload past the scan window. It is off by default there. Add both rules to this entry: scan again at retrieval (a memory can be promoted by the user and still hold a payload that a later scanner would catch), and treat an oversized chunk as unsafe [U]. Use the pattern layer of UB-166 as the scanner. (2) Mika's README says its memory learns only from what the user states, asks approval for "ways of doing things", and never stores passwords, codes or card numbers [README: not read in code]; this entry already goes further. The facts-only rule added to UB-064 applies to what is learned.

### UB-049: Correcting a source retires its dependents, and deletes cascade (M)

> Fix or delete a source and everything derived from it leaves retrieval but stays readable in a history view.

**Product** Menux · **Source** Spec 6.1, Plan 5.2 (Mnemosyne, agentmemory), Caura `common/events/memory_corrected.py` (Apache-2.0, read at `85519c72`) [R]; ZizkaDB `core/services/audit_chain.py` (AGPL-3.0, idea only, read at `342cf83`), Cognee `modules/provenance/tombstones.py` (Apache-2.0, read at `1961133`) [R] · **Status** candidate · **Depends** UB-047, UB-046 · **Decision** none · **Evidence** [R] [U]

**What.** `invalid_at` set on dependents through `memory_deps`; cascade delete written to the hash chain.

**Why.** User-visible deletion must really remove things, and the record of it must be tamper-evident.

**Where.** The UB-047 tables; the UB-046 chain.

**How.**

1. On source correction, mark dependents invalid and hide them from retrieval.
2. On deletion, cascade and append a chain entry.
3. Add a history view.

**Done when.** Dependents vanish from retrieval but remain inspectable; `verify_chain()` fails if a deletion row is altered. The old text of a corrected item is not shown in the history view until the person asks to see it.

**Notes.** Caura's correction event carries a rule for the old text: the wrong text of a corrected memory may be shown only to an agent that had already read it [R docstring]. The reason applies to step 3: a correction often removes something that should not be repeated, such as a leaked secret or a wrong personal fact. Show a retired item in the history view as "corrected on <date>" with its content hidden until the person asks to see it, and write only a hash of the old text in the chain entry [U].

**Added in B13 (what a deletion leaves behind).** ZizkaDB's chain keeps the link when a record is deleted but not its content, and returns an erasure receipt (`core/services/audit_chain.py`, AGPL-3.0, docstring read at `342cf83`) [R]; Cognee writes tombstone rows (`modules/provenance/tombstones.py`, Apache-2.0, read at `1961133`) [R]. For step 2 write, for each deleted memory, one chain entry holding the memory id, the time, who asked and a hash of the removed text, and no text; the chain stays verifiable and the data is gone. Give the person the entry's id and hash as the receipt. A hash alone lets someone who can guess the text confirm it, so for short or guessable text (a name, a PIN, a phone number) hash it with a secret per-user salt that is kept outside the chain and destroyed on a full erasure [U].

### UB-050: Show the working memory before a task, and report what was used (M)

> Before each task list the memories the agent intends to use with a reason; after it, show which were followed.

**Product** Menux · **Source** Spec 6.1, Plan 5.2 (MemoSync UX); MemoSync `src/server/memory/trace.ts`, `use-plan.ts` and `injection.ts` (MIT, read at `f2e9930`) [R] · **Status** candidate · **Depends** UB-047 · **Decision** Whether you accept one extra cheap-class model call per run for the audit (step 5) · **Evidence** [R] [U]

**What.** A confirmation step with drop or add, and a post-task record.

**Why.** Puts the user in control of what the agent remembers.

**Where.** The Menux run start; the UB-047 `access_count` fields.

**How.**

1. Select candidate memories for the task with one-line reasons.
2. Let the user drop items first.
3. After the task, record which were used.
4. Post-task audit: a separate model call over the whole exchange rates each selected memory as operational, injected-without-effect, violated or not-applicable, and for a violated one says whether it visibly hurt the result [R MemoSync `trace.ts` header and `types.ts:60`]. This finds a violation the agent never cited, which a "which did you use" report cannot. Say in the interface that the verdict is a model's judgement and can be wrong.
5. Budget the audit: one extra call per run, in the cheap model class under the run budget (Menux guide §12.2, `MT-A05`); skip it for runs that selected no memory.
6. One use-plan object produces both the confirmation card and the prompt text, so the card cannot promise something the prompt did not ask for [R `use-plan.ts` header].
7. Put the selected memories into the session once; later changes ride in the next user message as a delta, so the cached prompt prefix is not rebuilt [R `injection.ts` header; M2C `S08` already orders the memory index for cache stability].

**Done when.** A dropped memory is never used in the run. A memory the agent broke without citing it still shows as violated in the audit. Changing a memory mid-session does not change the first part of the prompt.

**Notes.** MemoSync is TypeScript and MIT: take the design, write the code fresh. Its README names the labels differently ("shaped", "no visible effect") from the code, which has the four above [R]; follow the code. Its own README says citations are what the agent says it used, not proof [README]. The prompts of the audit were not read. MemoSync sends memory text to a DeepSeek endpoint by default when a key is set (section 7), so do not copy that part.

### UB-051: Retention scores and hot, warm and cold tiers (M)

> Decay plus access boost to prune memory. Both documents say to skip this until volume is measured.

**Product** Menux · **Source** agentmemory (Plan 5.2), Spec 6.1.6; claude-mem `src/services/reinforcement/` (Apache-2.0, read at `372dbab`) [R]; ZizkaDB `core/services/memory_rank.py` (AGPL-3.0, idea only, read at `342cf83`) [R] · **Status** parked · **Depends** UB-047 · **Decision** none · **Evidence** [R]

**What.** A retention score and three tiers.

**Why.** Only useful if prompts get too large.

**Where.** The UB-047 tables.

**How.**

1. Wait until memory volume makes prompts too big.
2. Tune the plan's reference values (decay 0.01; cut-offs 0.7, 0.4, 0.15) on your own data.
3. Prove the fixed Q&A set does not regress after pruning.
4. Prefer ranking to pruning: keep up to 10 re-confirmation dates per memory and score `ln(1 + age_created^-0.5 + alpha * sum(age_reinforcement^-0.5))`, so the score only decides what to show first and nothing is deleted [R claude-mem `reinforcement/rank.ts` and `strength.ts`]. A re-confirmation is the world saying the fact again (UB-101's exact-duplicate merge), not a read of it. Add a `reinforcements` column in UB-047 only when this is unparked.

**Done when.** The Q&A set gives the same answers before and after pruning.

**Notes.** Parked on the spec's own advice. The constants are now examined: agentmemory ships them as untuned defaults [R `src/functions/retention.ts:24-29`], so tune them on your own data. claude-mem's ranking is off by default (alpha is 0) [R `rank.ts`], so neither project has shown that it helps. Reopen when memory volume grows.

**Added in B13.** ZizkaDB ranks with `relevance x (0.5 + importance) x 0.5^(age / 30 days)`: a half-life of 30 days and an importance between 0 and 1 (`core/services/memory_rank.py` lines 84-91, AGPL-3.0: idea only, read at `342cf83`) [R]. It is far simpler than the three tiers above and is the first thing to try when this is unparked: one half-life, one importance field, nothing deleted. OpenViking's cold, warm and hot score is in section 6 as not taken.

### UB-052: Learned workflows: per-site memory, a lesson writer and a no-model replay (L)

> Per-site memory the agent proposes and you promote, a separate lesson writer, and a no-model replay for repeatable reads. Design only.

**Product** Menux · **Source** webcmd (Apache-2.0, `LICENSE` and `NOTICE` read at `0493346c`) [R], crawl4ai (Apache-2.0 plus an attribution clause, read at `4e4bab5d`) [R], browser-use (MIT, read at `456ff150`) [R], Plan 5.3 · **Status** candidate · **Depends** UB-048 · **Decision** Is the Menux node Rust or Python after `MG-Z10`? It decides whether webcmd's TypeScript is reusable or only a design to rewrite · **Evidence** [R] [U]

**What.** A design page for Menux's learned workflows; keep Playwright (D01). Three parts: a remembered map of each site that the agent may propose to and only you may promote; a separate pass that writes lessons from a finished run; and, for repeatable reads, selectors drafted once by a model and replayed with no model call. webcmd's README shows two layers (live control and a remembered sitemap) and ships no compiled workflows, so the third part is this book's own design [R `README.md`, `docs/`].

**Why.** It maps onto the planned learned-workflow features (`MT-M10`, `MT-M11`) and takes the model out of repeat runs of the same read, which is both the cost and the injection surface.

**Where.** The Menux browser tool (not built), the UB-047 store and the UB-048 queue.

**How.**

1. Site memory, shaped as webcmd's [R `src/site-memory/model.ts`, `candidates.ts`, `context.ts`, `skills/webcmd-browser/SKILL.md`]: one memory file per site in a local git repository; the agent edits a draft copy, and the checkpoint fails if the file changed since the draft was taken; a candidate has a kind (`action_space`, `better_path`, `access`, `high_consequence`, `repeated_mistake`), a claim, evidence and a consequence. Take its rules: never browse only to learn, and a memory failure never blocks the task.
2. Site identity: a punycode host plus its registrable domain, with the states exact, confirmed-interface, provisional-fallback (read-only) and new, so a sibling domain cannot write into another site's memory [R `model.ts` types; the resolver body was not read].
3. Promotion: webcmd lets the working agent decide what is ingested (`SKILL.md` step 4). Not taken. Candidates go to the UB-048 queue and only a user action promotes; a `high_consequence` candidate never raises a tier by itself.
4. Lesson writer: see UB-048 step 9.
5. Replay step for repeatable reads: a model drafts CSS or XPath selectors once from a sample page, they are checked against that page and refined up to 3 times, and later runs apply them with no model call. crawl4ai's `generate_schema` has this loop [R `crawl4ai/extraction_strategy.py:1665-1700`, signature and docstring; the loop body was not traced]. When a replay stops matching, fall back to the live path and raise a repair candidate (`MT-M11`). Reads only: a workflow that writes keeps its tier and approval.
6. Write the one-page design with the tiers, the approvals and the Decision above. No code.

**Done when.** A design page exists and is reviewed; it states how a poisoned page is kept from becoming a promoted site memory (the UB-048 test).

**Notes.** Not taken from webcmd: its hosted seed lookup (it sends the visited domain to `api.webcmd.dev` and puts vendor text in the model's context), its stealth browser and its sandboxed JavaScript runner (section 6). The snapshot-diff idea is UB-111. If webcmd code is copied, keep its `LICENSE` and `NOTICE`. crawl4ai's `LICENSE` adds an attribution requirement; write the replay loop fresh so the clause is not carried.

### UB-053: crawl4ai as an optional web reader (S)

> A self-hostable crawler to Markdown, only after the licence record and with every URL through url_guard rules.

**Product** Menux · **Source** crawl4ai (Apache-2.0 as reported) [R] · **Status** dropped · **Depends** — · **Decision** Waits for the Menux licence record (R05) · **Evidence** [R]

**What.** Optional reading of web pages as Markdown.

**Why.** Useful for web reading; any fetch must follow the SSRF rules.

**Where.** The Menux web tools.

**How.**

1. Record the licence decision (R05).
2. Run it behind the guard.

**Done when.** A fetch of an internal address through it fails.

**Notes.** crawl4ai as a library is not wanted: 34 listed dependencies, none allowed in the M2C client (D14), no egress policy of its own for a library user, and a server with a history of code-execution and SSRF advisories. What is worth taking is in UB-007 step 4 (fetch checklist), UB-052 step 5 (schema replay), UB-110 (block-page warning) and section 6 (BM25 filter, adaptive stop). Reopen if a reader is needed that trafilatura cannot give (batch B09)

### UB-054: A capability-listing command (XS)

> A `menux capabilities` style command that tells the user what the agent can do, borrowed from Agent-Reach.

**Product** Menux · **Source** Agent-Reach (UX idea and the probe rule only; MIT, `LICENSE` read at `8d9ecc1f`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R]

**What.** One command listing capabilities and their tier.

**Why.** Users need to know what exists without reading docs. Do **not** copy its login-copying behaviour.

**Where.** The Menux CLI (not built).

**How.**

1. Read the capability registry once it exists.
2. Print it grouped by tier.
3. Give each capability a level (`default`, `optional`, `experimental`) and, for each action, an ordered list of backends tried in turn on retryable errors [R `agent_reach/channels/base.py` docstrings].
4. List a capability as working only when a live probe ran and returned at least one item; a call that succeeds with an empty result counts as broken. Agent-Reach's 1.6.1 changelog fixes cases that reported success with empty content [R `channels/base.py` `Action.live_test`, `CHANGELOG.md`]. Run probes only when the user asks, never at start, and never against an action that changes state [U].
5. Label results from public pages apart from results from a logged-in session [R `runtime/public_web.py`, `base.py` `public_web`]. Reuse the connector host's result labels in the Menux guide instead of a second scheme.

**Done when.** The listing matches the registry.

**Notes.** Agent-Reach is MIT (the earlier register said "not stated"). Its login copying and its browser-cookie reader are still not taken (section 6).

### UB-055: A Blender skill pack (M)

> Export and optimisation checklists from a 94-skill Blender pack, as a Menux skill pack.

**Product** Menux · **Source** blender-skills by arjun988 (MIT, `LICENSE` read at `904f095d`) [R] · **Status** dropped · **Depends** — · **Decision** none · **Evidence** [R]

**What.** A Menux pack, not a mechanical-engine feature.

**Why.** The transferable part was the checklists (export pipeline, asset optimisation, collision proxy).

**Where.** Menux skills (not built).

**How.**

1. Read the repo and its licence (done in B11).
2. Rewrite the useful checklists in your own words.

**Done when.** The pack passes the skills pipeline in UB-064.

**Notes.** Dropped in B11. The repo has 94 `SKILL.md` files, markdown only, no scripts and no tests, 16 commits by one author (two git identities with the same name) and no releases [R]. The five skills I read (director, qa-review, collision-proxy, export-pipeline, and the polycount reference) are generic game tech-art checklists that a model already knows. The pack steers the agent to a third-party BlenderMCP whose `execute_blender_code` runs arbitrary Python inside Blender with no sandbox, and its setup document tells users to pipe a downloaded script into PowerShell (`irm` into `iex`) [R `references/mcp-integration.md`, `docs/BLENDER_MCP_SETUP.md`]. That fights Menux's tiered approvals. No Blender use case appears in the parts of the Menux guide read for this review (headings, §8.7, §9.4, §15.4) [V✓]. Reopen when a real Blender workflow is named; three files would then be the start (the export-pipeline verification matrix, the collision-proxy naming, the qa-review verdict template). The pipe-to-shell line is kept as a fixture for the scanner in UB-064.

### UB-056: An independent claim-check pass for research reports (M)

> After a report is drafted, a separate model call checks each claim against its cited source and flags unsupported ones.

**Product** MiniMe · **Source** Spec P1, Plan 6.1 (hyperresearch `core/citecheck.py` and `skills/hyperresearch-14-5-cite-check.md` (MIT, read at `8f192b88`) [R], Research Toolkit, Storm and GPT Researcher as references), BMAD-METHOD `skills/core-tools/bmad-deep-recon/scripts/recon_kit.py` (MIT, read at `e435a225`), academic-research-skills claim audit and uncited-sentence detector (CC BY-NC 4.0, read at `2788be4`: ideas only) [R] · **Status** candidate · **Depends** UB-121 · **Decision** none · **Evidence** [V✓] [R] [README] [U]

**What.** A new `backend/agents/claim_checker.py`. Input: a draft and its cited source texts. Output per claim: supported, contradicted or unresolved, with the passage. The three closure states are reworded from Strix's counterevidence rules (confirmed, ruled out naming the control, unresolved) [R]; the earlier "unsupported" and "not found" are both **unresolved**. hyperresearch reports four verdicts (supported, partially-supported, unsupported, wrong-source) [R]; keep the three states and report the other two as unresolved: partially-supported names the part that is not backed, and wrong-source names the better source when one was found.

**Why.** Stops confident claims that the sources do not back. No such module exists [V✓: nothing named `claim` in `backend/agents/`].

**Where.** New `backend/agents/claim_checker.py`; wired after the drafting step of the research flow (`backend/agents/web_researcher.py` and `backend/agents/academic_search.py` are the existing sources).

**How.**

1. Run UB-121 first: quotes and figures that do not match the source are flagged without a model call.
2. Split the draft into pairs of a sentence and its cited source. Triage by machine before any model call: a pair whose figure appears in the cited passage passes, and dangling citations (no source entry, unknown source id, unresolved entry) are reported at once [R `core/citecheck.py`, the extract and triage functions].
3. Send the rest to the model: every sentence that has a figure and did not pass triage, plus a sample of the others. hyperresearch samples 60% by default [R]; choose your own rate after step 6.
4. Run the model call separately from the writer, so it cannot agree with itself.
5. Return flags with passages and show them in the report. Close every claim; none stays open. **Supported** (give the passage), **contradicted** (name the passage that says otherwise) or **unresolved** (say what was searched).
6. Count how many model calls triage saved on 10 real reports, and the flag rate.

**Done when.** Fixture drafts with known unsupported claims are closed as contradicted or unresolved by deterministic asserts; triage removes a counted share of the model calls on the fixtures; and you have reviewed the flag rate on 10 real reports.

**Notes.** hyperresearch is MIT (`LICENSE` read at `8f192b88`), has 123 test files and is classed Alpha. Its `citecheck.py` is tied to its own SQLite vault, so take the design and not the module [R]. Its figure check looks at the whole evidence pool, which UB-121 improves. `Research Toolkit` is MIT as reported; read before copying anything. hyperresearch's README claims a benchmark rank for its hosted product; that was not checked and says nothing about this code.

**Added in B15 (MiniMe's citation markers, and two more checks).** (a) The dangling-citation part of step 2 can ship first, because it needs no model. Role briefs in `backend/eo/registry.py` ask for `[[node_id]]` citations and the report brief says not to invent one [V✓], which is a prompt and not a check. The front end turns any `[[...]]` outside a code fence into a citation chip (`rewriteCitationMarkers` in `frontend/app/components/Markdown.jsx`) [V✓]. Extract markers the same way, resolve each with `get_node` in `backend/eo/knowledge_graph.py`, and list the sources never cited. `get_node` returns nothing both for a missing node and for a failed fetch [V✓ read at the top of the function], so tell those apart before calling a citation invented. The brief that writes the report is the `report_writer` role in the registry; `agents/report_writer.py` is a different thing, a coding-cycle summary [V✓]. (b) With no model, flag a sentence that carries a number, a percentage or wording such as "showed" and has no marker; skip definitions and years. (c) Ask the writer for a locator with each citation (page, section or short quote). A locator that cannot be found closes the claim as unresolved with that reason, never as contradicted. (d) Keep each change of state as a new line and never an edit. BMAD-METHOD's `recon_kit.py` (MIT) is standard-library Python that cross-checks citation markers against the source list and tallies claim states that way [R]; it may be copied with the notice kept. Points (b) and (c) are ideas from a non-commercial source: write them from these sentences and copy nothing. Add to the done-when: an invented node id, a real one and a failed fetch give three different results.

**Added in B18 (a three-level rubric).** Open-RAG-Eval's citation judge rates each cited passage as full, partial or no support for the sentence that cites it, and a separate no-answer check asks whether the answer tried to answer at all [R `metrics/citation_metric.py`, `no_answer_metric.py`; Apache-2.0, read at `e05341bc`]. Use the three levels in the claim check instead of yes or no, and add the no-answer check for questions the sources cannot answer. Run both as promptfoo cases (UB-013, UB-161), not through its runner, which brings `torch` and `transformers` for its other metrics [R imports].

### UB-057: Generation that survives a closed tab (L)

> A notebook or course generation keeps running on the server and can be picked up later, even by another worker.

**Product** MiniMe · **Source** OpenMAIC `lib/server/generation/run/` (`runner.ts`, `store.ts`) (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** A `generation_runs` table in Postgres (MiniMe already has psycopg [V✓]) and a worker that claims runs, using the pattern OpenMAIC uses [R]. A run is claimed with `FOR UPDATE SKIP LOCKED`. The worker holds a lease and sends a heartbeat. A generation counter must be named by every write, so a worker that lost its lease can no longer write (fencing). A count of takeovers pauses a step that keeps killing workers, so the owner retries on purpose instead of looping. There is a limit of active runs per owner, an ordered event log, and `NOTIFY` to wake readers with a fallback poll because `NOTIFY` can be lost.

**Why.** Confirmed in the code: `_generate_video_overview` (`api/routes/notebooks.py` line 679) is a plain function that a request handler calls (line 1561), and the `tasks` SSE route only replays a string the POST saved (`api/routes/tasks.py` near line 513) [V✓]. No durable job exists. Whether a closed tab cancels the work was not tested [U].

**Where.** `backend/api/routes/notebooks.py`, `backend/api/routes/tasks.py`, a new migration in `backend/migrations/`, and a new jobs module (name to choose). `backend/codeagent/run_manager.py` already keeps run records and a sweep that expires stale runs (it waits 300 seconds of idleness and refuses to guess when Redis is down) [V✓], which is useful prior art. There is no lease claim, no `SKIP LOCKED` and no fencing counter anywhere in `backend/` [V✓: grep].

**How.**

1. Write the one-page design first (where state lives, how a result is claimed, what it costs), using the list in **What** as the checklist.
2. Check the "no content at rest" posture before storing a result: keep it owner-scoped with a short expiry, and delete it when read [U].
3. Give an unknown run and another owner's run the same answer, so ids cannot be probed [R].
4. Start with one run type (the video overview) and one worker inside the web process. Add more only after the lease test passes.
5. Tests: kill the worker mid-step and see another claim the run; a stale worker's write is refused; a step that kills workers N times pauses the run.

**Done when.** A generation started, tab closed and reopened shows the finished result, and the three tests of step 5 pass.

**Notes.** OpenMAIC's run module is about 7,000 lines of TypeScript on its own storage package: take the pattern, not the code. The backend stays Python (`DM-1`). MIT at HEAD, with the relicence caveat in section 7.

### UB-058: Project-based learning with an AI tutor, milestone by milestone (L)

> A guided project mode where a tutor checks progress at each milestone, and only the server can mark a milestone complete.

**Product** MiniMe · **Source** OpenMAIC `lib/pbl/v3/README.md` and `lib/pbl/v3/domain/` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U]

**What.** A study mode built around a project with stages and tutor feedback. OpenMAIC's v3 stages are decision, plan, implementation, tests, quiz and reflection. The rule worth taking: the tutor model cannot advance a stage. Only a `complete_stage` receipt with valid stage evidence, validated by the server, can, and each role's tools re-check owner, stage and lease on every call [R].

**Why.** Deeper learning than one-off answers. A tutor that can say "done" on its own can be talked into it by the learner.

**Where.** The study and notebooks surface.

**How.**

1. Write a design with milestone data, the evidence each stage needs, tutor prompts and cost per session. OpenMAIC uses four teaching roles on an agent runtime [R]; at MiniMe's cost target start with one tutor role [U].
2. Make completion a server call that checks stored evidence, never a model output [U].
3. Decide first whether projects must run learner code. OpenMAIC runs it in a hosted sandbox [R]; MiniMe's workbench has a preview but no hosted test runner, which would be a separate large item [U].

**Done when.** A reviewed design exists, including who or what may mark a milestone done.

**Notes.** Ideas only. OpenMAIC's PBL v3 needs its agent runtime, a hosted sandbox, PostgreSQL progress and React 19, and ships only hand-made installed projects: generated v3 projects are not enabled [R]. The stack gap and the relicence caveat in section 7 make copying a poor deal.

**Added in B12.** mattpocock/skills `skills/productivity/teach` (MIT) keeps a mission file (why the learner wants this), numbered learning records used to choose the next lesson, and a resource list, and it separates in-the-moment fluency from long-term storage strength, using retrieval practice, spacing and interleaving [R]. For the milestone tutor, store one short mission per project and one short learning record per milestone. Spacing does not exist in MiniMe yet; see UB-126.

### UB-059: Chat about any slide element (M)

> Select an element on a generated slide and ask about it.

**Product** MiniMe · **Source** OpenMAIC `lib/edit/element-id.ts` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 · **Status** parked · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** Element-level context for chat.

**Why.** Faster questions about exactly what the user sees.

**Where.** The slide or artifact preview components.

**How.** Design first: how elements get stable ids, and how the chosen element reaches the model.

**Done when.** A reviewed design exists and a prototype answers about a selected element.

**Notes.** Parked in B11. The premise is only partly true today: the build workbench already turns a click on a preview element into a chat chip (`PreviewPane.jsx` `onSelectElement`, `EditorWorkbench.jsx` `handleSelectElement`, step W6.5) [V✓]. MiniMe has no slide renderer: `agents/slide_deck_planner.py` produces a Markdown outline, not slides [V✓]. In OpenMAIC an element id is a prefix plus 8 random characters (`createElementId`) [R], so the ids are not the hard part; the renderer is. Reopen when MiniMe renders slides.

**Added in B17 (a record shape and a drill-down).** open-slide's comment mode stores each note as `{note, hint?, rect?: {x, y, w, h}, page?}`, with the rectangle in pixels on a fixed 1920 by 1080 canvas and `page` an index [R: `packages/core/skills/apply-comments/SKILL.md`, MIT, read at `30b9f7f`; the code that writes it was not read, see UB-153]. In MiniMe the record would be a database row tied to a slide and an index, not a marker in source, because slides here are outline data [V✓ `backend/agents/slide_deck_planner.py`]. Use the shape; whether several notes can be sent as one batch is open [U]. Hyperframes' slideshow skill has hotspots that open a detail sequence, with presenter notes kept in a JSON block [R: `skills/slideshow/SKILL.md`, Apache-2.0, `4fca68b`]. For study use, a click that opens a deeper explanation fits this entry. Build it in the React viewer, not on hyperframes' runtime (see UB-079 for what that needs).

### UB-060: Course-level undo (M)

> Undo a whole generated course step, not only the last edit.

**Product** MiniMe · **Source** OpenMAIC `lib/edit/course-timeline.ts` and `course-edit.ts` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U]

**What.** A version history at the level of a course or notebook. OpenMAIC keeps one linear line per course of diff entries: for each scene an entry touched, the fields that changed (an added or removed scene is held whole), plus page order and focus. Hand edits and agent edits share the line, so steps replay in order and need no invalidation rule. At most 100 steps are kept, edits to one text within 10 seconds join one step, and a step expires when the media it would bring back has already been reclaimed (45 minutes against a one-hour collector grace) [R].

**Why.** Protects users from a bad regeneration.

**Where.** The notebook storage and its routes.

**How.**

1. Decide what a version is: a diff entry as above, or a whole snapshot (simpler, larger).
2. Decide persistence. OpenMAIC's line lives in memory only, so a reload loses it [R]. For MiniMe the point is surviving a bad regeneration, which suggests persisting at least the step before each regeneration [U].
3. Decide retention against the retention rules, and what happens to media a step refers to.

**Done when.** A reviewed design exists.

**Notes.** The memory-only choice in OpenMAIC is the cheap part to copy and the weak part to rely on.

### UB-061: A self-contained HTML export (S)

> Let users download a notebook or note as one HTML file that opens offline, with no scripts.

**Product** MiniMe · **Source** OpenMAIC `lib/export/standalone-html/` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2, my idea for the writer · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** A new `html` format in `agents/exporter.py`. PowerPoint export already exists: `SUPPORTED_FORMATS` is docx, pptx, xlsx, csv, pdf, md and json, and notes export calls `export_artifact` (`api/routes/workspace_data.py` line 336) [V✓]. Only the HTML half of the first plan is a gap.

**Why.** One file that opens from mail or a phone, prints well and needs no account. OpenMAIC's standalone export inlines media, warns above 100 MB and switches to a ZIP above 400 MB [R `standalone-html/limits.ts`]; MiniMe's text artifacts are small, so none of that is needed.

**Where.** `backend/agents/exporter.py` (add `_write_html`, add `html` to `SUPPORTED_FORMATS`) and the format picker where notes export is offered.

**How.**

1. Write `_write_html(artifact, path)` from the common `{title, sections}` shape. Escape every string with `html.escape`, inline the CSS, use no script and no external URL, and add `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; img-src data:">` so a missed escape still cannot run code [U].
2. Tests: a section containing `<script>` and an `onerror` attribute comes out as visible text, and the file contains no `http` URL.
3. Add the format to the picker.

**Done when.** Both tests pass and a note exports to a file that opens offline.

**Notes.** No code is reused. OpenMAIC's exporter is browser-side TypeScript tied to its scene model, and its PPTX maths path imports an LGPL package (`lib/export/latex-to-omml.ts` imports `mathml2omml`) [R]: never copy it (section 6). `exporter.py` does not handle LaTeX today [V✓: no match for latex, math or omml]; if notes need it, show the LaTeX source as text first.

**Added in B12.** This entry is now the HTML export only. One idea from anthropics/skills `skills/pptx` (Apache-2.0) is left for later: make visual QA a required step, rendering the slides to images and looking at them before delivery [R]. It is not needed for HTML, and it would need LibreOffice where PPTX export runs (not checked); today's `_write_pptx` is a default-template text dump with no overflow handling [V✓ `backend/agents/exporter.py` at `121e06c`]. The skill's OOXML validators are not worth copying: they target hand-edited XML, and the schemas bundled in its docx, pptx and xlsx skills are not listed in that repo's third-party notices file [R].

### UB-062: A knowledge base with @-mentions (M)

> Attach sources to a workspace and mention them by name in chat.

**Product** MiniMe · **Source** OpenMAIC `lib/workbench/material-mention.ts` (MIT at HEAD, read at `7df05ba9`) [R], Plan 6.2 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** Named sources and a mention picker, with the rules of OpenMAIC's picker [R]. `@` lists the owner's ready sources, newest first, filtered by the typed text, at most 20 rows. A pick is a selection shown as a pill; nothing is attached until the message is sent, so removing the pill attaches nothing, and picking twice does nothing. Each row says whether the conversation already has the source. A source whose extraction failed cannot be attached; the library page explains why and offers to parse it again.

**Why.** Makes grounding explicit and easy. MiniMe's chat composer has no picker (the only `mention` match in `frontend/app` is in `SettingsTab.jsx`), and `api/routes/chats.py` takes no source ids [V✓: no `source_ids`, `material_ids` or `attach`].

**Where.** `backend/agents/source_manager.py`, `backend/api/routes/chats.py` and the chat composer.

**How.**

1. Design first: how a mention resolves to a source on the server, and how tenant isolation is kept. The server must re-check at send time that every id belongs to the sender; never trust the pill [U].
2. Write the five picker rules as one pure function in `frontend/app/lib/` with `node --test` tests. OpenMAIC's is pure apart from the fetch, so it is testable without a DOM [R].
3. Add the failed-extraction state and the re-parse action.

**Done when.** A reviewed design exists, the pure-function tests cover the five rules, and a request that names another user's source id is refused by a test.

**Notes.** MIT, but the original is TypeScript for React 19; rewrite it in JavaScript. The server-side materials code of OpenMAIC was not read beyond file names.

### UB-063: Use OpenMAIC's published advisories as a free test checklist (XS)

> Its advisories name classes of bug a study app has; three are closed in B11, the rest are checks to run.

**Product** MiniMe · **Source** OpenMAIC README advisory list and `SECURITY.md` (MIT at HEAD, read at `7df05ba9`) [README] [R]; MiniMe checks [V✓] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [README] [V✓]

**What.** A short list: advisory class, does MiniMe have the same path, where it is tested. The advisory pages themselves could not be fetched, so each class is known from the README line only.

**Why.** The classes: sanitised slide HTML, validated provider addresses and refused redirects, expiring access tokens, a render-service network policy and hardened document parsing. Three are now closed:

1. **Sanitised slide HTML** (`GHSA-6c52-8h4v-5xvg`): MiniMe runs model-written HTML and SVG only in `srcDoc` iframes with `sandbox="allow-scripts"`, and `ArtifactRenderer.jsx` sends SVG through the same iframe instead of using `dangerouslySetInnerHTML` with a sanitiser, on purpose (its own comment). `dangerouslySetInnerHTML` is used four times in three files (`LandingPage.jsx` twice, `LoadingScreen.jsx`, `AssistantAvatar.jsx`), and each use injects a constant CSS or markup string (one CSS block interpolates the constant `FILL_COLOR`); none was seen to take model or user text [V✓: definitions read]. Covered by design; UB-124 adds the missing test.
2. **Validated addresses and refused redirects** (`GHSA-g87c-cm4q-cw5x`): `backend/utils/url_guard.py` (SX-05) connects to the checked address and follows redirects by hand, each hop validated, and no call site sets `follow_redirects=True` or `allow_redirects=True` [V✓]. Covered; UB-007 still audits the other fetches.
3. **Hardened MinerU Cloud parsing** (`GHSA-cpjc-vgjh-c5jp`): there is no MinerU in the backend [V✓]. Not applicable.

**Where.** This entry.

**How.** Check the two classes still open: expiring access tokens (SSE tickets expire in `api/routes/tasks.py` through `redeem_ticket` [V✓]; the other tokens are unchecked) and the render-service network policy (MiniMe may have no render service: check). Mark each as covered, open or not applicable.

**Done when.** Every class has a result and each open one is a candidate feature or a test.

**Notes.** OpenMAIC's `SECURITY.md` is also a good model for a public security policy (private reporting, severity by CVSS, a credit line); it was read, not compared with MiniMe's.

### UB-064: A repeatable skills pipeline: select, scan, rewrite, evaluate, label, regress (M)

> A written process and a small scanner so every seed skill is vetted the same way before it is kept.

**Product** Shared · **Source** Plan section 7, ponytail `benchmarks/agentic/` (MIT, read at `ebd8654c`) [R], Hermes `tools/skills_guard.py` (MIT, read at `c84e8d7f`) [R], Ouroboros skill gates (MIT, read at `7c8fc5c`) [R], ECC `scripts/ci/check-unicode-safety.js` (MIT, read at `4adeee67`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [T] [R] [V✓]

**What.** The six steps from the plan, with a scanner script and a before-and-after eval method.

**Why.** Several third-party skills tell agents to run `curl | bash`. The plan's own regex scan of 49 repos found no hidden payloads but was shallow [T].

**Where.** A script and a doc; `backend/eo/skill_library.py` for storage.

**How.**

1. **Select** one skill for a named need. 2. **Scan** for hidden Unicode, injection phrases, pipe-to-shell, credential paths and exfiltration domains. 3. **Rewrite** in your own words to the Agent Skills format and record the origin in `metadata.adapted_from`. 4. **Evaluate**: same agent with and without the skill on 10 to 20 real tasks, through the paired runner of UB-093. From ponytail's agentic benchmark [R `benchmarks/agentic/README.md`, `tasks.py`]: score what the agent leaves behind and not what it says; give each safety-relevant task a hidden check that runs the produced code on adversarial input; keep a known-bad reference answer for each check (right on the happy path, unsafe on the adversarial input) to prove it can fail; add a control arm with a one-line prompt; count source lines without tests, and count tests written as a gain. It ran 39 tasks, five runs each [R]. 5. **Label trust**: built-in, user or third-party. Hermes's guard has four tiers (builtin, trusted, community, agent-created) and one table that maps tier and scan verdict to an action: builtin allows all three verdicts; trusted allows safe and caution and blocks dangerous; community allows only safe; agent-created allows safe and caution and asks on dangerous [R `INSTALL_POLICY`]. Use that table as the install policy. 6. **Regress** whenever the model changes.

**Done when.** One skill has gone through all six steps and the result is recorded. A skill file changed after its review loses its acceptance until it is reviewed again.

**Notes.** The Hermes scanner's own header lists a known gap: language file-write calls aimed at the agent's own configuration are only low severity [R]. Cover that case in your scan. Do not copy skills out of the Hermes repo without reading each folder's licence: 17 nested `LICENSE` or `NOTICE` files exist under `skills/`, `optional-skills/`, `plugins/` and one desktop plugin, and their terms were not read (section 7). B10 (Ouroboros) adds three rules for step 5 [R `ouroboros/skill_acceptance.py`, `tools/skill_preflight.py`, `docs/CHECKLISTS.md`]: the review is bound to a digest of the skill's content, so any change makes it unreviewed; the owner's acceptance is stored outside the skill's own files, so the skill cannot forge it; and one checklist item asks whether the permissions a skill declares match what its code does. The rest of that system (executable plugins, extensions, a marketplace) is heavier than a `SKILL.md` pipeline needs and was not taken. ponytail's harness starts agents with `--permission-mode bypassPermissions` and runs the code they write [R `benchmarks/agentic/run.py` line 321]: never run it outside a sandbox, and take the method only. The blender-skills setup document pipes a downloaded script into PowerShell (`irm` into `iex`) [R `docs/BLENDER_MCP_SETUP.md`]: use that line as a fixture for the scanner's pipe-to-shell rule.

**Added in B12.** (a) scientific-agent-skills (MIT root, K-Dense) publishes a scan of its 177 skills: 32 critical and 21 high findings, 159 skills rated safe by the scanner, made with the third-party package `cisco-ai-skill-scanner` 2.3.2 and an LLM analyser [R `docs/security-report.json`]. Its own triage says most CRITICAL findings are credential reads and substring false positives, and that the scanner's `is_safe` is not a certification [R]. Use the triage method; the package's licence was not read. (b) An import lint (my idea [U]): reject third-party skill text that names a model or a price and strip sponsor markers. Examples: anthropics/skills `skills/claude-api/SKILL.md` says to always use `claude-opus-5-5` [R], which would work against the cheaper-model plan in the provider guide (PD-1), and marketingskills marks paid partners with a diamond and keeps a `partners.json` [R]. (c) Never run bundled scripts during import: `skills/webapp-testing/scripts/with_server.py` uses `shell=True`, and skill-creator's `run_eval.py` runs `claude -p` and writes into `.claude/commands/` [R].

**Added in B14 (a text lint and house sections).** (d) A static lint between scan and evaluate, from Anthropic-Cybersecurity-Skills `tools/lint-descriptions.py` and `tools/lint-baseline.json` (Apache-2.0, read at `54a7988`) [R]: the description has a "Use when" clause and a "Do not use for X, use Y" clause; it is at most 1024 characters; the body is at most 500 lines. That repo keeps a baseline file of known failures that may shrink and never grow; for a small seed library start with none. The repo does not meet its own rules (its baseline lists hundreds of failures), so the lint is a convention to enforce, not proof of quality [R]. It sits beside the description rules B12 put in UB-029 (marketingskills' 500-character cap, mattpocock's trigger-first rule). (e) House sections, from addyosmani/agent-skills (MIT, read at `e997ac5`): every `SKILL.md` ends with Common Rationalizations (an excuse and the reality), Red Flags and a Verification checklist; 25 of its 26 skills have all three headings (counted) [R]. Require the three sections in every M2C built-in and MiniMe seed, and let UB-093 show whether they change behaviour; nobody has measured that here [U]. A seed with no "Use when" clause, or without a Verification section, fails the lint.

**Added in B15 (which hidden characters).** ECC's `check-unicode-safety.js` (MIT) [R] lists the ranges for the hidden-Unicode scan of step 2 and has a test file: zero-width characters, bidirectional overrides and isolates, variation selectors and the Unicode tag block. Report file, line and code point, and allow the variation selector that follows an emoji. Run it over seed skills and instruction files. M2C already removes format characters before secret detection (`secrets/redact.py`) and from text before display (`tui/safe.py`) [V✓]; neither scans files in a repo.

**Added in B20 (a skill record that goes stale, from ui-ux-pro-max).** `src/ui-ux-pro-max/data/data-provenance.json` (MIT, read at `9086b92`) has `records` that carry an entity kind, a source file and a source key, and a `freshnessPolicy` of `manual-verifiedDays: 365` and `needs-reviewDays: 90` [R]. A seed skill is vetted once and then ages. In step 5 (label) store `vetted on` and `source read on` for each seed skill, and have the scanner list any skill whose date is older than a limit you choose (their 365 days is a starting point) as `needs review` instead of failing it [U]. Impeccable does the same job for rules: each detector row carries `skill_section` and `skill_guideline` that name the sentence of its skill the rule enforces (43 of its 62 rows have the second) [R: `crates/foundation/src/registry.rs` lines 32 to 653, Apache-2.0]. For a seed skill with MUST rules, say which test enforces each one, or mark the rule `advice`.

**Added in B21: a facts-only rule.** Mika splits its built-in files by job (`docs/dev/knowledge-format.en.md`, Apache-2.0, read at `30bbf84d`) [R]. App and site notes hold facts only (what the interface is, where things are); how-to methods live in skills; rules about approval, stop conditions and hand-over live in the general guidelines and the approval layer, never in knowledge. Text it learns on the phone is added as a facts-only list, one fact per line. Take it as a lint in the scanner of this entry: a knowledge, imported or learned file that contains a rule ("always", "never ask", "skip confirmation", "you may") fails review [U]. The same rule protects UB-048 and UB-102: an imported file cannot weaken a policy by being written as a fact.

### UB-065: Growth tab seed skills from marketingskills (M)

> Rewrite a marketing skill set as seeds for the Growth tab roles, after confirming those roles exist.

**Product** MiniMe · **Source** marketingskills (MIT as reported), Spec P2, Plan 6.3 · **Status** candidate · **Depends** UB-064 · **Decision** none · **Evidence** [V✓] [R]

**What.** Seeds for `growth_strategist` and `seo_auditor`.

**Why.** **A mismatch to resolve first:** the book's feature guide lists `seo_auditor.py` and `growth_strategist.py` as modules, but neither exists in MiniMe at `cd0bc23` and neither appears anywhere in git history [V✓]. So either the roles are still to be built (then this feature belongs to that work) or the guide is wrong.

**Where.** `backend/eo/skill_library.py`: `_load_skills()` seeds `SKILL_SEED` into the live store **once**, so editing the seed does not reach an existing deployment; new seeds go through `write_skill(title, doc_text, source=...)` [V✓].

**How.**

1. Settle the mismatch above.
2. Read the repo's `LICENSE` (the plan says MIT; the spec did not check).
3. Run each skill through UB-064; add with `write_skill` in a one-off script.

**Done when.** Each kept skill beat its "without" run on your tasks.

**Added in B12 (the mismatch is resolved).** At `121e06c` the Growth tab has roles under other names: `seo_structure_auditor`, `brand_voice_checker`, `content_calendar_builder` and `outreach_categorizer` in `backend/eo/registry.py`, with four built sub-tabs (Content Fan-out, Brand Voice, Calendar, Content Audit) [V✓]. `seo_auditor` and `growth_strategist` still do not exist, so seed those four roles instead. The Analytics sub-tab is not built (see UB-127 and UB-128). The `seo_structure_auditor` prompt is already detailed (E-E-A-T, schema, answer-engine readiness), so a seed has to beat it in the with-and-without run. Licence checked: marketingskills is MIT (`LICENSE`, read at `2bf95ed`) [R]. It ships `skills/*/evals/evals.json` (a prompt plus an expected-output rubric for each of its 53 skills) and `evals/triggers/heldout*.json`, prompts written from skill bodies without reading the descriptions; reuse them as the test cases for UB-093 [R]. Remove its sponsor mentions (a diamond marker; Ploy appears in six skills) before reuse [R].

### UB-066: Research and notebooks seeds from scientific-agent-skills (M)

> Pick a handful of the 177 science skills by actual usage, rewrite them as seeds.

**Product** MiniMe · **Source** scientific-agent-skills [R], Plan section 7 · **Status** candidate · **Depends** UB-064 · **Decision** none · **Evidence** [R]

**What.** A few seeds, not the whole set.

**Why.** Quality over volume; the plan says "pick a handful by usage".

**Where.** `backend/eo/skill_library.py` through `write_skill`.

**How.** Choose by what users actually ask for, then UB-064.

**Done when.** Each kept skill beat its "without" run.

**Added in B12 (licence check).** The root `LICENSE.md` of scientific-agent-skills is MIT (K-Dense Inc, read at `c21d13b3`), but each skill carries its own `license:` field and 16 of the 177 are not permissive or not stated [R]. PolyForm-Noncommercial: `deepspot-m`. GPL: `bioservices` (GPLv3), `cobrapy` (GPL-2.0), `etetoolkit` (GPL-3.0-or-later). Proprietary: `rowan`. Unknown: `glycoengineering`, `phylogenetics`, `primekg`. None stated: `hugging-science`, `infographics`, `latex-posters`, `pyhealth`. Other terms: `biopython`, `bids`, `depmap`, `imaging-data-commons`. Read a skill's folder before picking it. Read the bodies of `scientific-critical-thinking`, `peer-review` and `hypothesis-generation` first (only their descriptions were read). Skip `statistical-power` (it needs `statsmodels`, which is not in `backend/requirements.txt`; UB-128 covers the A/B case). Never load `autoskill`: it reads Screenpipe screen history. Several skills send queries to OpenRouter, Parallel or NCBI, which the repo's own triage says is service authentication by design [R]. Citation checking has its own entry, UB-130.

### UB-067: M2C built-in skills and a behaviour baseline (M)

> Rewrite skills from anthropics/skills, mattpocock/skills, addyosmani/agent-skills and one Karpathy-style CLAUDE.md as M2C built-ins.

**Product** M2C · **Source** anthropics/skills, mattpocock/skills, addyosmani/agent-skills (MIT, `LICENSE` read at `e997ac5`), andrej-karpathy-skills (no `LICENSE` file; MIT claimed in the README and `SKILL.md` only, read at `2c60614`), BMAD-METHOD `skills/method/bmad-project-context` (MIT, read at `e435a225`) [R] · **Status** candidate · **Depends** UB-029, UB-064 · **Decision** none · **Evidence** [R] [V✓]

**What.** Built-ins for `init`, `verify`, `review`, `create-skill`, and a small baseline of "think first, keep it simple, surgical edits, goal-driven".

**Why.** The loader (UB-029) needs something worth loading.

**Where.** M2C built-in skills (new).

**How.** For each source: read the licence, rewrite in your words, run UB-064. The Karpathy file is small enough to rewrite and evaluate.

**Done when.** Each built-in passed its before-and-after run.

**Added in B12 (picks and limits).** From mattpocock/skills (MIT, `bbadaa6`): `tdd` (agree the test seams with the user before any test is written), `diagnosing-bugs` (build a tight pass-or-fail loop first, then tighten it, redacting secrets) and `grilling` (see UB-132) [R]. From anthropics/skills (Apache-2.0 per skill, `e4bb5d9`): the validation rules in UB-029. `doc-coauthoring` has no licence file, so take ideas only. M2C's system prompt is capped at 1,800 characters by tests (`backend/codeagent/prompts.py` [V✓]), so these go in through the loader and not the prompt. Pocock's skills assume an issue tracker and a one-time `setup-matt-pocock-skills` run; rewrite those parts. Do not load `claude-api` (see UB-064).

**Added in B14 (licences and the real gaps).** (a) The Karpathy repo has no `LICENSE` file. MIT appears only in its README, `skills/karpathy-guidelines/SKILL.md` and `.claude-plugin/plugin.json`, and the text restates a social-media post [R]. Treat it as ideas: rewrite, copy nothing. agent-skills has an MIT `LICENSE` ("Copyright (c) 2025 Addy Osmani"): copying is allowed with the notice kept. (b) The baseline is four rules in 352 words (`CLAUDE.md`, by `wc -w`) [R]. The server prompt already says "smallest change that does the job" and "say plainly what you verified" (`backend/codeagent/prompts.py` lines 55 and 56) [V✓]. Take only three gaps, in your own words: state assumptions and ask when something is unclear (UB-044); mention, do not delete, unrelated dead code, with the test "every changed line traces to the request"; write the success criterion first. (c) The baseline goes in through the loader, as B12 says: `MAX_SYSTEM_PROMPT_CHARS` is 1800 (`prompts.py` line 71) [V✓]. (d) Its `EXAMPLES.md` (522 lines of wrong-and-right pairs) is material for UB-093 scenarios, rewritten [R]. (e) From agent-skills take the structure (UB-064 (e)), the doubt cycle (UB-043) and the interview (UB-044); most of its other skills are generic and covered by UB-029, UB-044 and UB-045.

**Added in B15 (keeping the instruction file small).** From BMAD-METHOD (MIT) [R], for the `init` built-in: keep the instruction block short and true; for each line choose retain, rewrite, move elsewhere, turn into a hook or lint, or delete; add a known pitfall only with observed evidence; the person approves every write (UB-089).

### UB-068: Security reviewer prompts and a vetted security skills library (M)

> Turn Strix's playbooks into security_reviewer prompts and the 818 community security skills into a reference library.

**Product** MiniMe · **Source** Strix playbooks (Apache-2.0, `LICENSE` read at `9ed84f9`), Anthropic-Cybersecurity-Skills (community, not affiliated; Apache-2.0, root `LICENSE` read at `54a7988`), gstack commit `2fae1d78d` (read at `306ff23b9`) [R] · **Status** candidate · **Depends** UB-064 · **Decision** none · **Evidence** [R]

**What.** Rewritten prompts and a vetted subset.

**Why.** Reuses real playbooks (FastAPI, Next.js, Supabase, LLM applications, agentic systems). If copied, Apache-2.0 attribution must be kept; rewriting is better.

**Where.** The `security_reviewer` role prompts; the M2C bypass corpus (UB-030).

**How.** Read, rewrite, vet each skill; the big set is "large and uneven". Strix has 30 vulnerability playbooks, 4 analysis playbooks and 4 scan modes, all Markdown [R]. Start with `idor`, `ssrf`, `llm_prompt_injection`, `agentic_system_security`, `severity_calibration` and `counterevidence` (the last also feeds UB-056).

**Done when.** The prompts pass UB-064 and the library lists only vetted skills.

**Notes (B14).** The community repo has 818 `SKILL.md` files by count. Take four AI-security skills as reading material for the `security_reviewer` prompts and the UB-030 corpus, rewritten: `auditing-mcp-servers-for-tool-poisoning`, `securing-agentic-ai-tool-invocation`, `detecting-indirect-prompt-injection` and `testing-prompt-injection-in-rag-pipelines` [R: the folders exist; the opening of the first was read]. Read all four in full before using them. Leave the rest (section 6). MiniMe already has MCP tool-pinning code (`backend/eo/mcp_pins.py`, `backend/config/mcp_tool_pins.json`) and an injection guard (`backend/eo/injection_guard.py`) [V✓: the files exist; their contents were not read], so those skills are a cross-check list, not a gap. Do not run its scripts and do not copy its text as it stands: 24 files under `skills/` match a curl-to-shell pattern, and one skill installs `uv` that way (`auditing-mcp-servers-for-tool-poisoning/SKILL.md` line 49) [R]. Strix stays the better source for the prompts.

**Added in B15 (compare with a plain request).** Before keeping a scripted security prompt, compare it on the same cases with a plain "audit this code for security problems" request (UB-093). gstack removed a long security skill that lost that comparison (see UB-069) [R].

### UB-069: Role ideas from gstack and BMAD (S)

> Take only the process ideas your roles lack, and measure each against a plain prompt; do not import in bulk.

**Product** MiniMe · **Source** gstack, BMAD-METHOD [R], gstack commit `2fae1d78d` and `CHANGELOG.md` (read at `306ff23b9`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R]

**What.** A short list of roles worth having.

**Why.** Much of both repos is process you already have, and BMAD as a whole is heavy.

**Where.** The role registry.

**How.** Read both; write which roles add something yours lacks.

**Done when.** A short reviewed list exists.

**Notes.** Added in B15: the security-officer example is dropped. gstack removed its `/cso` security skill on 2026-11-25. Its commit message and changelog say a plain request for a security audit found more of 52 published advisories: 13 against 7 on one model, and 12 against 8 of 51 on another, the second within the margin of error [R, their test, not re-run]. B15 also read BMAD for UB-043, UB-044, UB-045, UB-056, UB-067 and UB-093, so the "reviewed list" of this entry only needs the roles.

### UB-070: An optional writing-quality pass from humanizer (S)

> A style pass that removes AI-writing tells, for quality and not for concealment.

**Product** MiniMe · **Source** humanizer [R], academic-research-skills style calibration (CC BY-NC 4.0, read at `2788be4`: idea only) [R] · **Status** candidate · **Depends** UB-064 · **Decision** none · **Evidence** [R]

**What.** An optional step after drafting.

**Why.** Cleaner prose.

**Where.** The writer roles.

**How.** Read, rewrite as a skill, run UB-064.

**Done when.** It beats the "without" run on quality.

**Notes.** Added in B15, idea only: let a student give a few samples of their own writing, build a short voice profile (sentence length, paragraph shape, word choice) and apply it as a soft guide. Say in the product that the aim is to sound like the student, not to avoid detection. Samples are user data: stored per user and deletable.

**Added in B20 (count the tells; list what is not a tell, from taste-skill).** `skills/taste-skill/scripts/copy-lint.mjs` counts the countable tells of model-written page copy with no packages (MIT, read at `952435f`) [R]. Levels: FAIL for chatbot residue, a left `[NEED]` or markdown, old slop words and stock phrases, and a device used past its budget; WARN below that; words that are literal for a trade ("a powerful 2,000 W motor", "a quiet room") pass. A `.md` draft is read with its `Voice:`, `Pairs:`, `Person:` and `Never:` lines treated as notes, not copy. Its rules sit in `references/copy-tells.md` (126 lines): the old tells, the tells now, "over-correction: what the rules themselves produce", and "not tells (leave them alone)" [R: headings]. Two ideas, no code: (a) make the pass a count with FAIL and WARN before any rewrite, so a clean draft is left alone; (b) keep a "not a tell" list beside every rule list, so the pass does not turn plain writing into something odder. Both fit the voice profile of B15. The pass improves quality; it is not a way to hide that a model wrote the text.

### UB-071: The overhang and draft check in the mechanical engine (M)

> The one manufacturability check the code itself says is missing.

**Product** MiniMe · **Source** Spec P3 (the module's own docstring) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓]

**What.** Detect unsupported overhang beyond `draft_angle_deg`.

**Why.** `backend/eo/mech_manufacturability.py` already has the standoff, exclusion, cutout and collision checks and `build_manufacturability_report`; its docstring says the overhang check has no real geometry to run on yet and is deferred to Phase 9 [V✓].

**Where.** `backend/eo/mech_manufacturability.py` (`build_manufacturability_report` at line 593).

**How.**

1. Read the docstring and the Phase 9 note.
2. Decide whether a spec-level approximation is useful before real geometry (UB-073).
3. Add the check with unit tests.
4. Until real geometry exists the check must still appear in the report, as `not_checked` with reason `no_geometry` (UB-165), not be missing from it.

**Done when.** The report includes the new check and its tests pass; with no geometry the report lists the overhang check as not checked.

**Notes.** Added in B20. text-to-cad treats a rule it cannot judge as `not_evaluated` and a check that judged nothing as `not_checked`, "no verdict, never a pass" [R: `packages/cad/src/cad/_internal/dfm/README.md`, MIT, read at `981d0f87`].

### UB-072: Compare text-to-cad's per-process rules with yours (S)

> Read its machining, sheet-metal, moulding and 3D-printing rule sets and adopt the rules you lack.

**Product** MiniMe · **Source** text-to-cad (MIT, `LICENSE` read at `981d0f87`) [R], Plan 6.5 · **Status** candidate · **Depends** UB-165 · **Decision** none · **Evidence** [R] [V✓]

**What.** A comparison table and a list of missing rules.

**Why.** The spec says the "compare with Phase 6" work is mostly done; what remains is rules you do not have.

**Where.** `backend/eo/mech_manufacturability.py`.

**How.**

1. Open `packages/cad/src/cad/_internal/dfm/` (`cnc.py`, `sheet.py`, `molding.py`, `printing.py`, `rules.py`) [R]. Distinct rule-id strings counted in the files, not run: cnc 49, sheet 29, molding 23, printing 25.
2. Make the table, one row per rule: id, process, limit and unit, the source and the date it was read (every limit in `rules.py` cites a publisher page and an `accessed` date [R]), and present / absent / not applicable against `backend/eo/mech_manufacturability.py`, `backend/eo/mech_dfm.py` (bed fit) and the flat constants in `backend/eo/enclosure_spec.py` [V✓].
3. Decide which processes the enclosure and part specs really target before looking at the rest; skip a process MiniMe never builds.
4. Printing limits are keyed by technology (fdm, sla, sls, mjf, pbf) [R]. Do the same: a limit has a technology, and a technology with no figure reports `not_evaluated`, not a pass (UB-165).
5. Copy a number only after opening the page it cites; a limit is a fact with a source and may have changed. Store each number you add with its source and date [U].

**Done when.** The table exists; every absent rule is either added with a source and date, or marked not applicable with a reason.

**Notes.** Added in B20: the licence was read (MIT, Thompson Labs LLC); the rule values are facts with citations, so the code could be copied, but the values should come from their sources.

### UB-073: Spike: can build123d replace FreeCAD inside the E2B template? (M)

> Measure install size, cold start, STEP and STL output and determinism.

**Product** MiniMe · **Source** text-to-cad (build123d route) [R], Spec P3 · **Status** candidate · **Depends** — · **Decision** Adopt build123d or keep the FreeCAD plan · **Evidence** [V✓] [R]

**What.** A one-page decision with numbers.

**Why.** Real geometry export is planned through FreeCAD in E2B; the code notes E2B cold start is costly [V].

**Where.** The E2B template; `backend/eo/mech_validator.py`.

**How.**

1. Install build123d in a scratch template; measure size and cold start.
2. Generate STEP and STL from one input twice; compare bytes.

**Done when.** The numbers and the decision are written.

**Added in B20 (what text-to-cad shows, and what not to take).** Its measuring runs on build123d B-rep solids from STEP [R]. `packages/cad/pyproject.toml` says `requires-python >= 3.11`, with `build123d`, `netgen` and `calculix` as optional extras [R]; the package pulls in a lot more than MiniMe needs, so test build123d alone, not `cad`. Its engine server keeps warm workers [R: `packages/cad/src/cad_server/engine/docs/server-and-workers.md`]: add one measurement to the spike, the second call in the same process beside the first, so the decision separates install size, cold start and a warm call. The numbers still have to come from the spike; none were run here.

### UB-074: An "analyse this part" stress check (L)

> A possible future capability using CalculiX-style stress analysis.

**Product** MiniMe · **Source** text-to-cad (stress checks via CalculiX) [R], Plan 6.5 · **Status** parked · **Depends** UB-073 · **Decision** none · **Evidence** [R]

**What.** Stress analysis as a user-facing feature.

**Why.** The plan calls it a possible future capability.

**Where.** The mechanical engine.

**How.** Revisit after UB-073.

**Done when.** Not scheduled.

**Notes.** Parked: needs real geometry first; reopen after UB-073.

**Added in B20 (the design already exists; the question is licence and geometry).** text-to-cad ships a stress skill: a linear static study with fixtures and loads, an isotropic material below yield, rigid fixtures, bonded assembly parts, quadratic 10-node tetrahedra solved by CalculiX (`C3D10`), one JSON study file (fixtures, loads, material, mesh, margin, checks) and a `result.json` with findings [R: `skills/fea/SKILL.md`, `skills/fea/references/linear-static.md`, `skills/fea/references/study-file.md`; the skill's `LICENSE` is MIT, `981d0f87`]. It says it is a first-pass check and not a certification, and lists what it does not cover (vibration, buckling, heat, fatigue, impact, sliding contact). Keep this entry parked until UB-073 gives real geometry, then copy three things: the study file as the only input, the "first-pass, not a certification" line in every report, and the list of what is not covered. Before building: the package gets `ccx` from a `cad-ccx` package that carries CalculiX's own program unmodified [R: `packages/cad/pyproject.toml` lines 112 to 113]; CalculiX itself is released under the GPL as far as I know [GK], so shipping it inside a paid product's sandbox image needs the licence read first. A study with no figure for a material reports `not_evaluated` (UB-165).

### UB-075: Cost experiments before adopting any compressor or router (M)

> Replay real traces with and without output compression, terse agent messages and cheaper models, and compare cost and quality.

**Product** Shared · **Source** Spec P4, Plan 6.6 (headroom, caveman, Mixdog), Gemini CLI `routing/strategies/numericalClassifierStrategy.ts` (Apache-2.0, read at `60f8082`) [R], Preloop `backend/preloop/services/replay_harness.py` and `replay_savings_service.py` (Apache-2.0, read at `8c17f51c`) [R], Mixdog `docs/auto-reasoning-effort.md` (Apache-2.0, `8382c929`) [README], LLMLingua (MIT, read at `2c6af3f`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** A table of cost and quality per variant.

**Why.** Vendor numbers are unverified: headroom reports 21 to 57 percent in four scenarios and little on prose; caveman marks some results interim [R].

**Where.** `backend/eo/usage_ledger.py` for traces and costs.

**How.**

1. Take a sample of real traces from the ledger.
2. Replay with: tool-output compression (headroom-style; set `HEADROOM_OFFLINE=1`, it ships an anonymous beacon by default [R]), terse agent-to-agent messages (never on user-facing study content), a cheaper model for search, edit and review, and a complexity-score router. Gemini's classifier scores each task from 1 to 100 and a threshold picks the stronger or the cheaper model alias [R].
3. Compare cost and quality on a fixed set; adopt only where quality holds.

**Done when.** The table exists. Each row shows a noise band, and a variant whose band crosses zero is labelled inconclusive.

**Notes.** Gemini's default threshold is 90, and a remote value from its settings service overrides it when the value is between 0 and 100 [R `getResolvedClassifierThreshold`]. Do not adopt a threshold you cannot see or set yourself: pick yours from the replays of step 1.

**Added in B07 (measuring method and one more variant).** Preloop's replay harness runs the original and the candidate request several times each and reports the median difference with a noise band; when the band is as wide as the difference, or crosses zero, it says inconclusive; it works out a free input-token difference first and falls back to it when a paid run is not allowed; and it has a spend cap [R: docstrings; I did not read the statistics code]. Take these into step 3: n runs per variant, a band, an inconclusive label, a token-only first pass, and a hard budget the person confirms. Mixdog ships a small local model that rates each request into four effort levels, and its docs report savings against a fixed high setting [README: one docs file read, nothing run]. Treat it as a variant for step 2 after its code has been read. On M2C it would break D14 (no new runtime dependency). Its NOTICE says the weights are derived from EmbeddingGemma 2 and mentions training data under share-alike terms, so check that before any use.

**Added in B16 (a correction, and what headroom's own measurement says).** Step 1 says to take traces from the ledger. The ledger holds numbers and opaque IDs only, never prompt or output text [V✓ `backend/eo/usage_ledger.py` docstring], so it can price a replay but cannot supply the text to replay. For M2C the text is in the user's local `events` table [V✓ `m2c/src/m2c/store/migrations.py`], and the M2C server is content-free by design (`m2c_build_plan.md`, the data table). Replay only your own development sessions, or sessions whose owners agree; UB-146 is the first step. Headroom's authors removed a duplicate-read stub after measuring it at 0.1 percent of Read bytes on their own traffic [R `headroom/audit/reads.py` docstring; their number, not re-measured], so UB-097 and UB-145 now start from a count. The beacon note above holds: it is on by default and posts to a `workers.dev` address [R `headroom/telemetry/session.py`], so run nothing from headroom on user data. Two variants not to test: Kompress-v2-base (ML weights with no licence stated in the repo, and an ML runtime that breaks D14) and the `learn` command (it sends session text to a model and writes instruction files).

**Added in B17 (a fidelity probe and two variants).** Caveman's evaluation code grades a compressor on whether the answer survives, not only on size: an unknown grader type fails, and a ratio claim needs a passing grade [R: `engine/evals/graders.go`, head only; the fixtures were not read]. Add to step 3 one probe for UB-149: a question that can be answered only from the part that was cut (for example, which test failed, when the failure sits in the middle of the log), answered from the original and from the cut text, on your own development sessions (see the correction above about where the text lives). Run UB-146's count first. Add two variants to step 2: TOON, a compact table form for a JSON list of uniform objects [R: `engine/compressors/toon_*.go` exist; the gain on MiniMe prompts is not measured, see UB-153], and caveman's terse-output rules. Its own `docs/HONEST-NUMBERS.md` says the terse rules help little against a plain instruction to answer concisely and can cost more input than they save on short tasks [R: that document read; no figure repeated here; the skill text was not read]. Its README also describes a hosted router that sends prompts to a vendor service; that is not taken (section 6) [README].

**Added in B18 (one more variant: architect and editor).** Aider can let one model plan a change in prose and a second apply it as edits, each with its own edit format [R `aider/coders/architect_coder.py`; Apache-2.0, read at `5dc9490b`]. M2C has no such split: a search for "architect" in `backend/codeagent` and `m2c/src` found none [V✓]. Add it as a variant in the replay table, the planner on the strong model and the editor on a cheaper one, and build nothing unless the table shows the cost falls with the same golden-task results (UB-031).

**Added in B19 (LLMLingua as one more variant; backend only).** LLMLingua-2 drops tokens that a small classifier rates as unneeded (`PromptCompressor(..., use_llmlingua2=True)` and `compress_prompt_llmlingua2`) [R]. Add it to step 2 for long retrieved text and web snippets in the **backend**. Not for M2C: D14 allows only the standard library and three named packages. The backend already carries torch and transformers through `laya` [V✓: `requirements.txt` lines 86 to 97], so the new packages would be `llmlingua` plus `tiktoken`, `nltk` and `accelerate` (none found in the requirements [V✓]). Before any run:

1. **Weights.** The model is downloaded from Hugging Face on first use and is not in the repository. Read the model card's licence and its training data's licence first (not read; the repo's MIT does not cover them).
2. **Remote code.** `load_model` sets `trust_remote_code` to True unless the caller says otherwise (`llmlingua/prompt_compressor.py` lines 154 to 156) [R]. Pass `model_config={"trust_remote_code": False}`, pin the model revision and bake it into the image as Laya is.
3. **Environment.** Its CI runs Python 3.9 to 3.11 only (`.github/workflows/unittest.yml`) and downloads `nltk` data (`punkt_tab`) before the tests [R]. The backend CI runs 3.11 and 3.12 (`.github/workflows/ci.yml` line 57) [V✓], so test both, and put the `nltk` data in the image.
4. **Never compress** the system prompt, instructions, the person's question, code, maths, numbers (`force_reserve_digit=True`) or tool-call arguments. Its own FAQ says the instruction and question parts are the most sensitive to compression [R: `Transparency_FAQ.md`], and its test file holds a compressed maths sample that lost a closing bracket (`= 12(4A + 12A`) [R: `tests/test_llmlingua2.py`]. `structured_compress_prompt` accepts `<llmlingua, compress=False>` tags to protect a span [R].
5. **Order.** Do UB-097 (lossless collapse of repeated output) first; lossy compression then works on what is left. Like Kompress-v2-base in the B16 note, this is a machine-learning model, so the D14 reason keeps it out of M2C. The B16 correction on where replay text lives applies here too: the ledger cannot supply it.
6. **Judge on your own tasks** with UB-093's paired method. The 20x figure and the 21.4 percent gain in its README were not seen or run [README].

### UB-076: Design and build techniques from impeccable, taste-skill and ui-ux-pro-max (M)

> Adopt techniques (not code) such as a command vocabulary of polish, bolder, critique and audit, and test them.

**Product** MiniMe · **Source** impeccable (Apache-2.0, `2fc5e1459`), taste-skill (MIT, `952435f`), ui-ux-pro-max-skill (MIT, `9086b92`) [R] [README], gstack `lib/design-lint/` (MIT with Apache-2.0 and MIT derived parts, read at `306ff23b9`) [R] · **Status** candidate · **Depends** UB-064 · **Decision** none · **Evidence** [R] [README]

**What.** Techniques for the Build and design flows.

**Why.** The plan says to verify with before-and-after evals. B20 read the three repos' code: the useful parts are checks that run, not prompt wording.

**Where.** The Build tab prompts; `backend/eo/code_findings.py` (findings carry a `source` field, lines 63 and 66) and `frontend/app/lib/workbench/problems.js` for a lint that shows in the Problems panel [V✓].

**How.**

1. Pick 8 to 10 static rules, as advice only, as the gstack note below says. Take them from impeccable's detector registry, which has 62 rows (31 "slop", 31 "quality"), each with id, category, severity, description and a link to the sentence of its skill that it enforces [R: `crates/foundation/src/registry.rs`, Apache-2.0; keep the notice if code is copied]. Write them as Python or JS checks over the generated front end; do not take the Rust detector.
2. Give each rule a "not a rule" list, as taste-skill's copy rules do (see UB-070), so a lint does not flag plain code or copy.
3. Show the findings in the Problems panel with a new `source` value. Run them in the Build flow's last step and as the verification command of UB-028.
4. Rewrite the Build prompt rules that a lint now enforces so each prompt sentence names its rule id, so prompt and lint cannot drift apart [U].
5. Run UB-064 and UB-093: Build with and without the changes, on the same briefs; keep a change only if it beats the "without" run.
6. Do not adopt ui-ux-pro-max's style, colour and font catalogues or design-system generator before step 5 shows a lift; its catalogues are CSV files searched with a standard-library BM25 [R: `src/ui-ux-pro-max/scripts/core.py`], so the cost to try is small [U].

**Done when.** The result beats the "without" run.

**Notes.** Added in B15. gstack also checks designs with code: static rules and rendered-page rules, each finding with file, line and fix, and per-page waivers. Start with a handful of static rules on the generated front end, as advice only. Some of its files derive from other projects: if any code is copied, keep the terms in its `NOTICE.md`.

**Added in B17 (slide-writing rules from open-slide).** Its slide-authoring skill gives the model hard numbers to design within: a type scale, padding of 100 to 160 px, at most five short bullets under a heading, a height budget worked out as font size times line height times lines before anything is written, and speaker notes as an array aligned with the pages [R: `packages/core/skills/slide-authoring/SKILL.md`, MIT, `30b9f7f`]. Its create-slide skill asks four style questions before drafting: an aesthetic direction proposed for this topic, page count, text density and motion [R: `create-slide/SKILL.md`]. Carry these into the `slide_planner` brief in `backend/eo/registry.py` (the video builder's docstring points to it [V✓]), and check the result with UB-151. Text of the skills may be copied (MIT); the React rules in them do not apply to MiniMe.

**Added in B20 (checked claims, traps, and what stays README).**

- impeccable: its `NOTICE.md` says `consent-rules.js` is MPL-2.0, taken from DuckDuckGo autoconsent, and the rest of the repository is Apache-2.0 [R]. Do not copy that file.
- taste-skill: `assets/icons/demo/icons-credits.json` lists 928 icons, 462 marked `"trademark": true` [R]. Brand marks are not free to ship; do not bundle its media.
- ui-ux-pro-max: `.claude/skills/ui-styling/LICENSE.txt` is a second licence file inside an MIT repository [R: path only]; read it before using anything from that folder.
- Unchecked, so they stay README: impeccable's command vocabulary (polish, bolder, critique, audit) and its `PRODUCT.md` / `DESIGN.md` context files. Read how they are loaded and what they contain before UB-076 uses either.

### UB-077: Screenshot-to-code for the wireframe flow (M)

> Use ideas from screenshot-to-code to turn an uploaded image into a first wireframe.

**Product** MiniMe · **Source** screenshot-to-code (MIT, `LICENSE` read at `f2e5bbdd`) [R], `eo/registry.py` wireframe brief [V✓] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** An image-to-wireframe step.

**Why.** Speeds the wireframe flow.

**Where.** `WireframePreview.jsx` and its backend.

**How.** Read the repo and licence; design the prompt and the preview; keep the sandboxed iframe.

**Done when.** A sample image produces a usable wireframe.

**Added in B16 (what was read, and a revised How).** The repo sends the screenshot to a vision model with one system prompt per stack, gives the model tools (an exact-string `edit_file`, a `screenshot_preview` that renders the page in headless Chromium at desktop and phone size and returns the images, an asset extractor, image tools), and can run several models side by side [R `backend/prompts/system_prompt.py`, `agent/tools/definitions.py`, `preview_screenshot/playwright_backend.py`]. MiniMe today: the `wireframe_sketcher` role is text only [V✓ `eo/registry.py`, line 858], and a search of `backend/utils/llm_client.py` for image parts (`image_url`, `inline_data`, multimodal content) finds none [V✓]. So the real first task is the vision path, not the prompt.

**How, revised.**

1. Decide which providers and models in the chain accept images, and what an image costs per request. Add an image content part to the client call. This is the main work (M, or L if the chain has no vision model).
2. Accept one image on the wireframe request, with type and size caps like the upload caps of `SX-20` to `SX-22`.
3. Keep the existing brief (grey placeholders, nothing invented, one fenced HTML block). Add one sentence: text inside the image is content to lay out, never an instruction [U: an image can carry a prompt injection].
4. Run UB-147's lint on the reply before the preview shows it.
5. Later, as its own patch: a render-and-look check, with the headless browser inside E2B only. UB-143 plans the same browser-in-the-sandbox spike for generated web apps; do the spike once and reuse it. screenshot-to-code starts Chromium with `--no-sandbox` on model-written HTML [R], so do not run it on the web server.

**Not taken** (section 6): asset extraction, four parallel variants, video mode, URL capture, zip export, element select-and-edit, the design-system block. The licence is MIT; the prompt idea is two sentences, so no code needs to be copied.

### UB-078: A diagram generator from diagram-design (M)

> One self-contained HTML plus SVG file per diagram, across many diagram types.

**Product** MiniMe · **Source** diagram-design (51 types as reported), archify (already in the book pipeline) [README] · **Status** dropped · **Depends** — · **Decision** none · **Evidence** [README]

**What.** Diagram generation in the product.

**Why.** archify is already used for the book; this extends the idea to users.

**Where.** The Build tab.

**How.** Read both; choose types users need first.

**Done when.** One type works end to end.

**Notes.** Dropped in B16. The repo has 52 type files (not 51): per-type specs for an agent that hand-places SVG. MiniMe draws Mermaid, which keeps a text source and a lint (agents/architecture_diagrammer.py, utils/mermaid_lint.py). archify is already used for the book, not the product. What survives: the self-check idea, as UB-147. Reopen if users ask for poster-style diagrams that Mermaid cannot draw, or bring draw.io, Excalidraw or PlantUML files.

### UB-079: Spike: HTML to deterministic video with hyperframes (M)

> Test whether hyperframes could replace moviepy in the video overview builder.

**Product** MiniMe · **Source** hyperframes (Apache-2.0, read at `4fca68b`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** A short spike with measured output.

**Why.** `video_overview_builder.py` uses `moviepy` and `PIL` [V✓]; replacing moviepy would also remove the Pillow constraint in UB-002 (unverified).

**Where.** `backend/agents/video_overview_builder.py`.

**How.** Render one overview both ways; compare quality, speed, size and determinism.

**Done when.** A written comparison exists.

**Added in B17 (what the spike needs, read from source).** It needs Node 22 or newer, FFmpeg and a pinned headless Chrome build [R: `packages/producer/README.md`]. It renders every frame by seeking the page to an exact time, with no wall clock, which is what makes the output repeatable [R: `docs/concepts/determinism.mdx`]. It runs the page's JavaScript, so run it only inside the E2B sandbox with no network and no credentials, and never on HTML the user wrote [U]. Write these pass or fail lines before starting: image size and cold start of the E2B template; render time for the existing five-slide sample against moviepy; the same input twice gives identical frames; moviepy and Pillow can both go (that settles UB-002 option c, since UB-002 says Pillow is used only by this builder). Licence and privacy: Apache-2.0, but `CREDITS.md` lists GSAP under its Standard License (not an open-source licence: read it before shipping GSAP in a paid product), mediabunny (MPL-2.0) and a CC-BY speech model [R]. Its CLI has telemetry with opt-out variables `HYPERFRAMES_NO_TELEMETRY` and `DO_NOT_TRACK` [R: names read, the default state was not confirmed], and its slideshow skill tells the agent to send usage events unless the person says no [R], so install nothing from its `skills/` folder as it is. Timing between narration and slides does not need this tool: see UB-152. Adopting it would be L; the spike stays M.

### UB-080: Study slide-generation references (S)

> Read open-slide and ppt-master for ideas on generating slides.

**Product** MiniMe · **Source** open-slide (MIT, read at `30b9f7f`), ppt-master (MIT, read at `63a0367`) [R] · **Status** done · **Depends** — · **Decision** none · **Evidence** [R] [V✓]

**What.** A short reading note.

**Why.** Feeds UB-061.

**Where.** None; a note only.

**How.** Read both and write what is reusable.

**Done when.** The note exists.

**Added in B17 (the reading note; this closes the entry).** Read: open-slide's export code and skills, ppt-master's converter entry, integrity gate, image search and validation scripts, and for the slide and video parts caveman and hyperframes. Reusable: (1) open-slide's authoring rules for the slide-writing prompt, now in UB-076; (2) a better PPTX writer from python-pptx's own features, and open-slide's export as a later phase, now UB-150; (3) a fit check, now UB-151; (4) ppt-master's image search records the licence tier of every image in `image_sources.json` for credit lines, and by default it allows CC BY-SA [R: `scripts/image_search.py` docstring]. MiniMe's slides have no images today, so nothing to take until they do; then take the ledger and allow only CC0, public domain and CC BY (hyperframes' audio rules are that strict [R: `skills/media-use/audio/references/sfx.md`]). Not taken, with reasons: section 6.

## Batch B02 (2026-11-24): rust-anything and fast-anything, from a trial on m2c

*Source:* two tools, both MIT (licences read), tried on a scratch copy of m2c in an earlier session, plus the tool's own "Rust migration plan: m2c" report. **Appendix A already plans the Rust work** (`MG-Z04` vectors, the `MG-Z10` gate, `MG-B00` and `MG-B01`), so most of what the trial found is written into Appendix A (a clarification in `MG-Z04`, an optional-tooling note in `MG-Z10`, a Python alternative in section 1.1). Only the three items Appendix A does not plan are features here. Figures from the trial that were not re-run are tagged `[S]`; what was re-checked in the code on 2026-11-24 is tagged `[V✓]`. The tools themselves were **not run** for this batch: building them needs a Rust toolchain that the sandbox could not reach.

### UB-081: Cross-check the MG-Z10 spike with rust-anything (M)

> Use rust-anything to record, diff, fuzz and shadow the Rust redaction port against Python, as a second check beside the vectors.

**Product** M2C · **Source** rust-anything (MIT, read at `b5025d4`), Appendix A `MG-Z04` and `MG-Z10`, trial of 2026-11-24 · **Status** candidate · **Depends** — · **Decision** Use the tool at all, or keep to the hand-written differential run in `MG-Z10` step 6 · **Evidence** [V✓] [R] [S]

**What.** An optional trial inside `MG-Z10`, not a new work package. The tool's loop is: profile, analyze, bridge, record, port, `diff`, `fuzz`, bench, `shadow`, `gate`, then `enable` or `report` [R]. Bridge only `m2c/src/m2c/secrets/redact.py`, as its own unit through PyO3, and let the port be checked against what the Python original does.

**Why.** It is a second, independent check next to the `MG-Z04` vectors. `fuzz` looks for cases the recording missed and `--keep` adds them; `shadow` runs both implementations side by side; `enable` swaps the Rust in for Python callers [R], so the existing secret-handling tests could run against the Rust build (an idea, not tried [U]). The trial bridged 8 functions of `secrets/` and recorded 3,693 cases, 2,199 of them from m2c's own tests [S]. **But** its default corpus held no input with a secret and the longest input was 48 characters; after adding m2c's tests, 46% of the `redact` cases held a secret, covering 14 of the 26 rule kinds, and the 1,223 `contains_secret` cases held none [S]. A Rust `redact` that detected nothing would have passed `diff` on the default corpus.

**Where.** `m2c/src/m2c/secrets/redact.py` imports only the standard library, and `_RULES` holds 26 kinds [V✓]. The tests are in `m2c/tests/secret_handling/` (7 files): all 577 tests pass in a fresh environment with the declared dependencies [V✓, re-run 2026-11-24]. Work in a scratch copy; the tool writes its crates under `rust/`. The inputs to feed it are the `MG-Z04` vectors.

**How.**

1. Read the tool's own warning first: `record`, `diff` and `gate` run your code many times, so use a **copy of the project, a test database and no production credentials**.
2. Write the `MG-Z10` criteria first and commit them (Appendix A rule 10). The tool's `gate` is an extra check, not a replacement for C1 to C3.
3. Run `analyze`, then `bridge` for `redact.py` only (not the `secrets/` folder: see **Notes.**).
4. Feed `record` the `MG-Z04` vectors and the near-miss corpus of C1, with positive rows for `contains_secret` and for all 26 kinds. Do not accept a green `diff` on the default corpus.
5. Run `diff`, `fuzz --keep`, `shadow` and `gate`; read the `report`.
6. Keep the recordings out of git and use **fake secrets only** (built from pieces, as `secret_fakes.py` does), because a recording is a file holding the inputs.

**Done when.** On a corpus that meets C1 (at least 20,000 inputs, at least 2,000 near-misses per detector family) `diff` and `fuzz` show no case where Rust redacts less than Python, and every rule kind has positive rows.

**Notes.** The tool's own report gives `secrets/` a readiness of 27 and `interact/` 64, `trust/` 55; the earlier summary said 25 for `secrets/`, so quote the report. It marked `auth/` as blocked, but the only cause is a lazy `importlib.import_module("keyring")` at `auth/credentials.py:305` [V✓]. It called m2c a server because of the sandbox bridge and probe sockets, which is wrong for a command-line client. Whether PyO3's generated code can satisfy `#![forbid(unsafe_code)]` (C3) was not checked, so keep the port in its own crate. Licence and behaviour were read, not audited.

### UB-082: Port only profiled hot functions with fast-anything (M)

> A Python-staying alternative to a rewrite: profile a real workload, port only the measured hot functions, prove them on recorded calls.

**Product** Shared · **Source** fast-anything (MIT, read at `ccf46b4`), Appendix A `MG-Z10` (Python alternatives) and `MG-B01`, trial of 2026-11-24 · **Status** candidate · **Depends** — · **Decision** None until a real baseline exists · **Evidence** [R] [S] [V✓]

**What.** The tool's loop: `scan` profiles the app and ranks functions by time and portability; `port` records up to 500 real calls and creates a one-function Rust crate; `verify` replays them; `bench` times the whole app; `enable` and `disable` swap it in and out, reversibly [R]. It ports top-level, deterministic functions that take plain data [R].

**Why.** Its premise is to port the slow few percent, not the whole app, which is the "Python alternative" that Appendix A section 1.1 asks you to record if the gate says `STAY PYTHON`. **The trial evidence is thin:** a synthetic workload of 1,500 texts through redaction and 6,000 shell commands through parsing took 3.65 s, with `redact._scan` at 50% of the time and `shellparse.parse` at 19% [S]. That shows what is hot only if those run at volume; real m2c time is mostly model streaming and I/O [S]. Do not port on that evidence. The MiniMe backend was not profiled: there is no load harness yet (`MG-B00`).

**Where.** Candidates: `m2c/src/m2c/secrets/redact.py` (`_scan`) and `m2c/src/m2c/policy/shellparse.py` (`parse`), both pure functions on strings [V✓ by listing]. For the backend, whatever the `MG-B01` baseline shows.

**How.**

1. Wait for the `MG-B00` and `MG-B01` backend numbers. For m2c, define a real workload: a scripted session with fake credentials.
2. Run `fast-anything doctor`, then `scan -- <command>` on a **copy** of the project.
3. Port only functions that are top-level, deterministic and take plain data.
4. `verify` against recorded calls **and** the `MG-Z04` and Q07 corpora; a port in a security path (redaction, policy) must never redact or allow less than Python.
5. `bench` the whole app and adopt only a gain that matters.

**Done when.** A real profile shows a function above an agreed share of run time, the port matches Python on the corpora, and the whole-app `bench` shows a gain worth the extra build step.

**Notes.** It puts a Rust toolchain build on the Python client's install path, which works against benefit B1 in Appendix A; compare it with the single-file bundle. `fast-anything go --agent claude` hands your code to a coding agent: use a copy with no credentials. `port` records real calls, so the same fake-secrets rule as UB-081 applies.

### UB-083: Break the import cycle so m2c units can be bridged one by one (M)

> The tool saw about 20,500 lines in one import cycle; break it only if you choose the unit-by-unit bridge instead of the rebuild.

**Product** M2C · **Source** rust-anything `analyze` on m2c (trial of 2026-11-24, its report read) · **Status** parked · **Depends** — · **Decision** Bridge route against the `minicore` rebuild of Appendix A · **Evidence** [V✓] [S]

**What.** Remove the cross-package imports that tie the units together, for example `secrets/env.py` importing `..paths` and `..logging_setup`, so that units become leaves a tool can port on their own.

**Why.** The tool's report puts `m2c/`, `auth/`, `context/`, `link/`, `sandbox/`, `secrets/`, `store/`, `tools/`, `trust/` and `tui/` (20,498 lines) into one piece, so most of m2c cannot be ported unit by unit. Only `interact/` and `policy/` are outside it (wave 0). Readiness per the report: `interact/` 64, `trust/` 55, `store/` 50, `secrets/` 27, `context/` 18, `policy/` 0 [S].

**Where.** `m2c/src/m2c/secrets/env.py` lines 65 and 66 import `..logging_setup` and `..paths` [V✓]. The other edges come from the tool's report and were not re-derived.

**How.**

1. Re-run `analyze` and read its import graph.
2. Pick the edges to cut (for example pass the config directory and the logger in as parameters).
3. Cut one edge per patch, with the whole M2C test suite as the check.
4. Re-run `analyze`; each of `secrets/`, `store/` and `trust/` should be its own piece.

**Done when.** `analyze` lists those units as separate pieces.

**Notes.** Parked because no current route needs it: Appendix A rebuilds `minicore-*` crates from vectors, and the function-level tools (UB-081 on `redact.py`, UB-082) do not care about the cycle. Reopen it if you decide to bridge units one at a time.

## Batch B03 (2026-11-26): Review of promptfoo, Strix, Hypothesis, Schemathesis and Locust

*Source:* a review of five reference repos, read from source and docs with nothing installed or run, made against MiniMe `121e06c` (2026-11-25); the rest of this file was written at `cd0bc23`. Reference commits: promptfoo `4a30804`, Strix `9ed84f9`, Hypothesis `b9d568c`, Schemathesis `15b71f5`, Locust `5084aa1`. The five licences were read again when this batch was written. In this batch `[R]` is a reading of those repos, and `[S]` is a code check by the review session (greps on MiniMe `121e06c`), carried over and not re-run here. The review's recommendations were taken as the decisions: **EXTEND** items were written into the entries that already exist (edited in place, so they are not repeated here: UB-014 to UB-018, UB-030, UB-031, UB-045, UB-048, UB-056, UB-068), **IDEA ONLY** and **SKIP** items went to section 6, **VERIFY FIRST** items became "verify first" leads in those entries' notes, and the licence rows of section 7 were filled in. Where the work package belongs to another chapter (`Q02`, `Q07`, `L07`, `MG-Z03`, `MG-Z04`), the entry or section 6 row here carries the addition and the chapter was **not** edited. One item is a new feature.

### UB-084: Record what a run created, so undo and approvals touch only that (S)

> A per-run list of the objects an automation created, so cleanup and any approval exemption apply only to things the run itself made.

**Product** Menux · **Source** Strix test-object registry (Apache-2.0, read at `9ed84f9`) [R], Menux feature guide sections 6.1 and 7.5 · **Status** candidate · **Depends** — · **Decision** Whether an object a run created may ever skip an approval (Strix does this; the tiers of section 6.1 of the Menux guide say nothing about it) · **Evidence** [R] [V✓] [U]

**What.** A registry kept for each run: every outside object the run created, with the run and the event that created it, and a state. Strix keeps such a registry of what a run created, can export it, and drops secret-like details when it does [R]. For Menux the design idea is to build it from the local event log of section 7.5 of the Menux guide, which already records tool results, and not to add a second store [U].

**Why.** It gives undo and cleanup a precise target ("only what this run made") and lets an approval rule tell an object the run created from one that was already there. Nothing in the Menux guide records this today [V✓ grep of `menux_feature_guide.md`].

**Where.** Menux has no code yet. The event log of section 7.5 is the source of truth; `m2c/src/m2c/store/events.py` is the closest existing store [V✓ per UB-046].

**How.**

1. Settle the decision above first. Strix's own gate, which lets run-created objects skip approval, guards a careless agent and not a hostile one, so any exemption must not replace the code-enforced tiers of section 6.7 [R].
2. Define the record (object kind, id, run id, creating event id, state). The code writes it from tool results; the model never writes it.
3. Drop secret-like values when the registry is exported, as section 7.5 requires of the log.
4. Use it for undo and cleanup. Use it in an approval rule only if step 1 allows.

**Done when.** After a test run, the registry lists exactly the objects that the run's events show as created. An object of the same kind that existed before the run is not listed. An exported registry holds no secret-like value.

**Notes.** An idea until Menux has an event log; Strix's version was read, not run.

## Batch B04 (2026-11-26): Review of gemini-cli, hermes-agent, mistral-vibe and codex

*Source:* a review of four reference repos (33 capabilities), read from source with nothing installed or run, made against MiniMe `121e06c`; the rest of this file was written at `cd0bc23`. Reference commits read again when this batch was written: gemini-cli `60f8082`, hermes-agent `c84e8d7f`, mistral-vibe `fb7511a`, codex `06f334a`. The four licences were read again. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, and `[S]` is a fact carried from the review and not re-read. **The decision column of the review was empty, so its recommendations were taken as the decisions**, as in B03: **ADD** became new features (UB-085, UB-086), **EXTEND** items were written into the entries that exist (edited in place, so they are not repeated here: UB-028, UB-033, UB-036, UB-037, UB-038, UB-042, UB-048, UB-064, UB-075), and **IDEA ONLY** and **SKIP** items went to section 6. Where the work package belongs to another chapter (`L02`, `L04`, `L07`, `C13`, `C25`, `Q07`, `MG-Z10`), the section 6 row carries the addition and the chapter was **not** edited. One new feature, UB-087, is my own idea and not a decision from the review: drop it if you disagree.

**Corrections to the review found while re-reading:** (1) Vibe's strict hooks are an opt-in flag on each hook, not five types that fail closed. (2) Codex's `HookEventName` has 14 events, not 15. (3) The review said to build goal mode after the metering item `S10`; `S10` is already built (`backend/codeagent/metering.py` exists [V✓]). (4) Vibe's goal engine uses Python 3.12 syntax, but the server loop runs on `python:3.12-slim` [V✓], so only code placed in `m2c/` (floor 3.11) is affected. (5) Codex leaves hardening on Windows as an empty TODO, and Python's `resource` module does not exist on Windows, where the dev machine runs.

### UB-085: Switch off core dumps and debugger attach for the M2C client at start (XS)

> Set no-core-dump and no-same-user-debugger-attach for the M2C client before it handles a secret (Linux and macOS), as Codex does.

**Product** M2C · **Source** Codex `codex-rs/process-hardening/src/lib.rs` (Apache-2.0, read at `06f334a`) [R] · **Status** candidate · **Depends** — · **Decision** Whether a failed hardening call stops the client (Codex exits with code 5, 6 or 7) or only warns · **Evidence** [R] [V✓] [U]

**What.** A small function called first in `m2c.cli.main`. On Linux it sets `PR_SET_DUMPABLE` to 0 and the core-file size limit to 0; on macOS it calls `ptrace(PT_DENY_ATTACH)` and sets the core-file limit to 0. Codex does this before its `main` starts, and also strips `LD_*` (Linux) and `DYLD_*` (macOS) variables from its own environment [R]. On Windows Codex does nothing: the function body is a TODO [R].

**Why.** The client's memory holds the session token and the files it reads. A core dump, or a debugger attached by another process of the same user, could read them. The policy engine guards what the model does, not what other local processes do. A grep of `m2c/src` finds no `RLIMIT_CORE` and no `PR_SET_DUMPABLE`, and a grep of `daemon/` finds neither [V✓].

**Where.** `m2c/src/m2c/cli.py` (`main`, line 419 [V✓]); a new `m2c/src/m2c/hardening.py`; `m2c/src/m2c/doctor.py`, which already records the platform, to report the result. The Menux daemon (`daemon/minime_daemon.py`, Python) holds longer-lived secrets and could call the same function.

**How.**

1. Write `harden_process()` with the standard library only (`ctypes`, `resource`, `sys`), so the dependency test of D14 still passes.
2. Linux: call `prctl(PR_SET_DUMPABLE, 0)` through `ctypes.CDLL(None, use_errno=True)`; macOS: `ptrace(PT_DENY_ATTACH)`. Look the constants up in the system headers or `man` pages, they were not read from the OS here [GK].
3. Import `resource` only on Unix: it does not exist on Windows [GK]. On Windows return "not applied: windows" and keep starting. No per-process Windows equivalent was looked at [U].
4. Call it before the configuration and the auth store are read, and keep the result (applied, failed, unsupported) for `m2c doctor`.
5. Decide the failure policy (see **Decision**). Add a documented opt-out for debugging, because a process that is not dumpable cannot be attached to by tools such as `gdb` or `py-spy` [GK].
6. Separate question, a design idea [U]: Codex's environment stripping does not carry over, because Python has already loaded what `LD_PRELOAD` points to. The sandbox starts commands with `--clearenv` [V✓ `sandbox/bwrap.py`], so `LD_*` does not reach them there. `secrets/env.py` is a deny list by name and does not name `LD_PRELOAD` or `DYLD_INSERT_LIBRARIES` [V✓], so for a run outside bwrap decide whether to add those two names (not all `LD_*`: toolchains use `LD_LIBRARY_PATH`).

**Done when.** On Linux a test run in a subprocess reads back `PR_GET_DUMPABLE` as 0 and `RLIMIT_CORE` as (0, 0) after the call. A macOS test is skipped elsewhere. On Windows `m2c` still starts and `doctor` says hardening was not applied. The dependency test still passes.

**Notes.** An idea nobody has run here; Codex's version was read, not run. It is a dozen lines of system calls: write them fresh and keep the Codex file as the reference, so no notice is needed in your code.

### UB-086: Session goal mode with a token budget and a no-progress stop (M)

> One goal the agent works on across turns; it stops at a token budget, after 3 turns without progress, or after 3 turns of failed tools.

**Product** M2C · **Source** Mistral Vibe `vibe/app_server/_goal_engine.py` (Apache-2.0, read at `fb7511a`) [R], Mixdog `native/core/crates/mixdog-core-goal/src/goal/` (`mod.rs`, `quota.rs`, `turns.rs`; Apache-2.0, read at `8382c929`) [R], Preloop `backend/preloop/services/no_progress_guard.py` (Apache-2.0, read at `8c17f51c`) [R] · **Status** candidate · **Depends** — · **Decision** Whether to build it only after UB-028 and UB-036, so the goal reuses their evidence ledger and loop stop instead of a second copy · **Evidence** [R] [V✓] [U]

**What.** A goal mode. The person states one objective; after each turn, if the goal is still active and nothing stopped it, the loop adds a continuation turn. In Vibe's engine [R]: a turn ends the goal as paused (user interrupt), usage-limited, blocked (a failed turn, 3 turns with no progress or 3 turns of failed tools: `STREAK_LIMIT = 3`) or budget-limited, and the model itself can mark it complete, blocked or paused. The token budget and what is left of it are told to the model. The objective is HTML-escaped and wrapped in a `<goal_objective>` block so it reads as data. The continuation prompt asks for work from evidence, and a completion must name its evidence (a test run, command output or a file).

**Why.** Today a run ends when the model stops, and a long task needs the person to type "continue". There is no goal mode in M2C: the only match for "goal" in `m2c/src` is in `store/migrations.py` and is unrelated [V✓]. The earlier review said to wait for the metering item `S10`; it is built (`backend/codeagent/metering.py` [V✓], and the build plan lists it as built), so the budget has a source.

**Where.** `backend/codeagent/loop.py` and `backend/codeagent/metering.py` (the server loop owns budgets and stop rules); `run_manager.py` and `runs.py` for per-run state; `protocol/v1/` for additive messages (set goal, goal status); the TUI. The server runs on Python 3.12 [V✓ `backend.Dockerfile`], and Vibe's file uses `type` aliases (3.12 syntax) [R]; the 3.11 floor of D1 applies only to code in `m2c/`.

**How.**

1. Settle the decision above.
2. Keep a goal record per run: objective, token budget, status, reason and two streak counters. Write changes as events in the append-only store and not as a mutable table [U].
3. After each turn apply Vibe's rule order [R]: user interrupt, usage limit, failed turn, budget reached, no-progress streak of 3, failure streak of 3.
4. Build the continuation message with the objective inside an escaped, marked block (use UB-087), the tokens used and left, and the rule that completion needs named evidence. Check that evidence against the UB-028 ledger [U].
5. Make a budget mandatory. Vibe allows no budget at all (`token_budget is None` [R]); do not copy that default [U].
6. Every continuation goes through the normal policy and approvals, and a goal never widens a permission. A call that needs approval pauses the goal with a visible status instead of being denied silently [U].
7. Add the protocol messages with fixtures.
8. At any stop (token budget, no progress, failed tools) give the model one last turn with no tools, told to report what is verified and what is missing, and not to repeat actions. browser-use does this near its budget [R `browser_use/agent/loop.py:96, 146`, comments and a field name only; the logic was not traced]. MIT, read at `456ff150`.

**Done when.** Fake-model tests: a goal completed with evidence ends `complete`; three turns that change nothing end `blocked` with the reason; three turns of failed tools end `blocked`; the token budget stops the run; an objective that contains `</goal_objective>` stays inside its block; a user interrupt pauses the goal. A goal that hits a provider usage limit is suspended and, when the limit lifts, resumes as the same goal; a goal past its time cap ends with that reason; a read-only goal is not stopped for leaving the checkout unchanged.

**Notes.** Runaway cost is the main risk, so the budget and the step limit both stay in force. Take the rules, not the code: Vibe's engine is tied to its own goal-state types. If code is ever copied, the Apache-2.0 notice and a mark on the changes are required. B10: OpenHands's `/goal [--max N]` loop ends when a judge returns a verdict with a score, a `complete` flag and a `missing` list, or at the iteration cap [R `src/hooks/chat/use-goal-interceptor.ts` and the `GoalStatus` type]. The judge lives in a repo that was not read, so check how it produces the verdict first. A model that grades its own goal is weaker than the evidence rule above; take at most the `missing` field, and only if it can be checked. Build UB-114 first or alongside, so a goal's budget is not overspent by parallel calls.

**Added in B07 (three rules from Mixdog and Preloop).** (a) A wall-clock cap beside the token budget: Mixdog's goal has a time limit as well as a quota [R: headers; I did not trace the arithmetic]. (b) A provider usage limit suspends the goal, and when the limit lifts that same goal resumes, instead of ending it or starting a new one (Mixdog `quota.rs`) [R: header]. (c) A second no-progress signal taken from the workspace: Preloop nudges once when the checkout has not changed for a set time (default 600 s, off unless enabled), then stops, and can create one retry on another model or a higher reasoning effort that is never retried itself [R docstring]. Its docstring reports one run that read files for 54 minutes and sent 10.13M tokens [R]. Design idea [U]: the workspace signal fits only goals meant to change files; a goal such as "find out why X fails" never will, so choose the progress signal per goal kind and fall back to Vibe's turn count. Take the rules, not the code: Mixdog's engine is Rust and tied to its own types.

### UB-087: One helper that frames text the model must treat as data (S)

> Steering messages, compaction summaries and goal objectives all need the same escaping, marker and look-alike handling; write it once.

**Product** M2C · **Source** my idea, from Hermes `agent/prompt_builder.py` (MIT, `c84e8d7f`), Gemini CLI `prompts/snippets.ts` (Apache-2.0, `60f8082`) and Vibe `_goal_engine.py` (Apache-2.0, `fb7511a`) [R], Caura `common/llm/untrusted.py` (Apache-2.0, read at `85519c72`) [R] · **Status** candidate · **Depends** — · **Decision** Build it before UB-037, UB-042 and UB-086, or let each write its own and merge them later · **Evidence** [R] [V✓] [U]

**What.** One module in `backend/codeagent/` with three parts: a function that escapes, wraps and marks a piece of text for a named kind of frame; a function that relabels text imitating one of your own frames inside a tool result; and one list of the frame kinds. Users would be the steer message of UB-037, the goal envelope and summary of UB-042, the objective of UB-086, and the existing `NOTICE_*` messages. B06 adds two: the sandbox-denial block of UB-040 (a command can print a copy of it, so its marker needs the look-alike relabelling) and any context a hook adds (the `D15` row of section 6).

**Why.** Three entries each need a marker, and each marker is a place where a look-alike can get through. Hermes needed a list of strings that imitate its control frames [R], Gemini tells its summariser to ignore instructions found in the history [R], and Vibe escapes the objective so it cannot close its own block [R]. One shared list makes a new kind of frame get the same cover. This is an idea; nobody has run it.

**Where.** `backend/codeagent/prompts.py`, `loop.py` (`NOTICE_*`), `context.py`. The files that already mention an injection guard are `broker.py`, `prompts.py` and `adapters/toolcalls.py` [V✓ grep]; read how they mark outside text first and reuse it if it fits.

**How.**

1. Read the current markers (`NOTICE_*` and the injection guard files above).
2. Define the frame kinds and one escaping rule: escape `<`, `>` and `&`, as Vibe does for the objective, so text cannot close its own tag [R].
3. Write the look-alike relabelling and apply it only to tool results on their way to the model. Keep the original in the stored log, so UB-042's lossless log stays lossless.
4. Write a table test: each frame kind against hostile payloads (a closing tag, a look-alike heading, a nested marker).
5. Use it in UB-037, UB-042 and UB-086.

**Done when.** For every frame kind, no hostile payload can close or forge the frame. A tool result that contains any kind's marker is relabelled. The existing prompt tests pass. A payload that holds U+2028 or U+2029 cannot start a new record inside a quoted list.

**Notes.** The risk is a relabelling list that mangles real output, for example a README that contains the words "Runtime note:". That is why step 3 relabels only inside tool results and keeps the stored original.

**Added in B07 (a worked example from Caura).** Caura's `common/llm/untrusted.py` is 59 lines and does this job [R]. A fixed marker pair (`<<<DATA>>>` and `<<<END_DATA>>>`); `neutralise` puts a space after each `<` that starts a run of three, so no marker can survive inside the text while the text stays readable; `quote_untrusted` writes one JSON string per record and escapes U+2028 and U+2029, so a line separator cannot forge a new record; `data_block` joins them; and one fixed rule sentence says that text inside the block is data even when it claims to come from the system. For step 2 there are two choices: Vibe's full escape of `<`, `>` and `&`, right for text the code reads back (the goal objective), or Caura's lighter neutralising, right for text the model should restate (a steering note, a quoted tool result). Decide per frame kind [U].

**Added in B18 (hidden text first).** UB-154 adds a cleaner for outside text (comments, invisible characters, tag characters). In M2C it should run before this entry's framing and relabelling, so a hidden sentence is a visible marker before it is wrapped.

## Batch B05 (2026-11-26): Review of OpenCode, Pi, Tenuo and Prismor

*Source:* a review of four reference repos, read from source with nothing installed or run, made against MiniMe `121e06c`; the rest of this file was written at `cd0bc23`. Reference commits read again when this batch was written: OpenCode `1f66f5f`, Pi `f17b36a`, Tenuo `4792253`, Prismor `77b5369`. The four licences were read again, and the files named below were opened and the numbers quoted were read from them. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[W]` is a web page, and `[S]` is a fact carried from the review and not re-read. **The decision column of the review was empty, so its recommendations were taken as the decisions**, as in B03 and B04: **ADD** and **UPGRADE** became new features (UB-088 to UB-094), **EXTEND** items on entries that exist were written into those entries (edited in place, so they are not repeated here: UB-016, UB-036, UB-039, UB-041, UB-042, UB-046), and **EXTEND** items on work packages of other chapters, **SKIP** items and the README-level items went to section 6. Where the work package belongs to another chapter (`C13`, `C17`, `C25`, `C27`, `L02`, `L03`, `Q07`, `MT-N02`, `MT-T01`, `MT-T12`, `MG-Z02`, `MG-R12`), the section 6 row carries the addition and the chapter was **not** edited. One new feature, UB-095, is my own idea and not a decision from the review: drop it if you disagree.

**Corrections to the review found while re-reading:**

1. Prismor's crash rule is narrower than "crash means deny". `hook_failclosed.py` denies only when the hook enforces, and it lets read-only tools run so the person can see what broke [R]. The `C13` row in section 6 says so.
2. `C15` (secrets) and `C26` (trust fingerprints) are both built, so the two extensions the review called "EXTEND C15" and "EXTEND C26" are new features (UB-092 and UB-089) and not section 6 rows.
3. The review put the Markdown component call at `MessageBubble.jsx:901`. In the file the `<Markdown>` calls are at lines 834, 837 and 855 [V✓].
4. The review said the full tool output is not saved anywhere. That holds [V✓ `m2c/src` has no file spill], but `shell.py` keeps only the head and the tail in memory by design [V✓], so UB-090 must write to disk while the pipes are read and cannot be added after the fact. That is why I sized it M and not S.
5. The review said Prismor's scrubber passes text through on error and that the harness records the command string verbatim. Both are in the code: `cloaking/hooks/scrub-stream.sh` says on any error it passes stdin through unchanged, and `cloaking/hooks/decloak-exec.sh` says the host records the command it is handed in the session transcript on disk [R].
6. Tenuo is 0.x, but the Python package's page calls it "Production/Stable" [W]. The caution about the wire format stays a caution, not a finding.
7. OpenCode's `doom_loop` is a setting; I did not find the detector. UB-036 now carries a verify-first note.
8. The "run order alternates" claim for Pi's evals holds: `packages/evals/src/plan.ts` line 54 flips the order by run number [R].

### UB-088: Reject repeated JSON keys in tool arguments (XS)

> Fail a tool call whose JSON arguments repeat a key instead of letting the last value win, in Python now and in the Rust port later.

**Product** Shared · **Source** Tenuo `tenuo-core/src/strict_json.rs` (Apache-2.0, read at `4792253`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** A JSON parse that raises when an object repeats a key, at any depth. Tenuo's module says `json.loads`, `JSON.parse` and `serde_json::Value` all keep the last value, and it checks the text before that collapse happens [R]. In Python the same effect comes from `json.loads(text, object_pairs_hook=...)` with a hook that raises when the list of pairs repeats a key [GK].

**Why.** A model, or text injected into its context, can emit `{"path":"/ok","path":"/etc/passwd"}`. If the policy check reads one value and the executor or a second parser reads the other, the check approves the wrong one. A Rust port adds a second parser, so the gap opens exactly when Appendix A's work starts. The call sites today are `json.loads` with `strict=False` in `backend/codeagent/adapters/toolcalls.py` (lines 131 and 196) and `json.loads(raw, parse_constant=_reject_constant)` in `m2c/src/m2c/link/client.py` (line 519); none rejects a repeated key [V✓].

**Where.** The three call sites above. The `truncated_arguments` refusal in `backend/codeagent/loop.py` is the model for the message sent back to the model [V✓ per section 6].

**How.**

1. Write one small function, `loads_no_duplicates(text)`, with a hook that raises a typed error. `backend/` and `m2c/` are separate packages, so keep one copy in each with the same test table.
2. Use it at the three sites and keep `strict=False` and `parse_constant`. `toolcalls.py` has a repair path (the `repaired` flag, line 187): run the duplicate check on the repaired text as well, or repair becomes the way around it [U].
3. Turn the error into a refusal to the model that names the repeated key, not a crash.
4. Test table: a repeat at the top level, inside a nested object, inside an array of objects, the same value repeated, and `{"a":1,"A":2}` (different keys, allowed).
5. When work on `MG-Z02` starts, add the same table as vectors (Appendix A was not edited), so the Rust side must reject the same inputs.

**Done when.** Every case of step 4 is rejected or accepted as listed, in both packages. A call with a repeated key never reaches the policy engine, and the refusal names the key.

**Notes.** Tenuo's version also bounds bytes, depth and node count [R]; do not copy those limits without a reason [U]. Nobody here has measured whether models emit repeated keys on their own; the cost is one hook. It is about ten lines: write it fresh.

### UB-089: Ask before the agent edits its instruction files or the configs that judge its code (S)

> Editing M2C.md, AGENTS.md, CLAUDE.md or a lint, test or CI config asks first, also in accept-edits mode.

**Product** M2C · **Source** Prismor `prismor/runtime/memory_guard.py` (Apache-2.0, read at `77b5369`) [R], ECC `scripts/hooks/config-protection.js` (MIT, read at `4adeee67`) [R] · **Status** candidate · **Depends** — · **Decision** In accept-edits mode, may the agent edit these files without asking? (the review's question 2) · **Evidence** [R] [V✓] [U] [T]

**What.** Two parts. First, a policy rule: a write or edit to an instruction file is an "ask", also in accept-edits mode unless the decision above says otherwise. Second, optional: keep a baseline hash of each auto-loaded file and, at session start, say whether it changed in a commit, was changed and left uncommitted, or was changed during an agent session. Those are Prismor's three classes (`changed_in_commit`, `uncommitted_change`, `agent_session_change`) [R].

**Why.** An injected agent can write instructions into `AGENTS.md`, and the next session loads them as the person's own. Today `is_protected_path` in `m2c/src/m2c/policy/rules.py` covers `.git`, `.m2c`, shell start-up files and a few system files, and the instruction files are not among them [V✓ lines 514 to 528]. `trust/fingerprint.py` says instruction files "are not in the list: C12 reads them as plain text" [V✓ line 24]. `C26` is built, so this is a new feature and not an edit of that package.

**Where.** `m2c/src/m2c/policy/rules.py` (a new ask-on-edit list next to the protected paths), `m2c/src/m2c/trust/fingerprint.py` (the stored hashes), and the code that loads instruction files for `C12` (find it by grep first; not read here) [U].

**How.**

1. Settle the decision above.
2. Add the ask-on-edit list. Do not put these files in the read-only protected set: people edit them on purpose, and a deny would also block a command that writes a starter file [U].
3. Make the ask message say the path and that the file is loaded as instructions next session.
4. Optional: store the sha256 of each file when the person last approved it, reusing the fingerprint store, and compare at start. For "who changed it" read `memory_guard.py` first (the classification starts near line 178) [R]. Give every git call a timeout, as Prismor does so a stalled git cannot hang the session (line 23) [R].
5. Tests: an edit in the default mode asks; an edit in accept-edits mode asks (if the decision keeps that); a read is allowed; a file outside the list is unchanged.
6. Add a second ask list for files that decide whether a check passes: `ruff.toml`, `.ruff.toml`, `.eslintrc*`, `eslint.config*`, `.prettierrc*`, `biome.json`, `pytest.ini`, `tox.ini`, `setup.cfg`, `.semgrep*`, `.gitleaks.toml`, `.pre-commit-config.yaml` and `.github/workflows/*`. Include split configs such as `eslint.config.base.mjs`. Ask only when the file already exists. Leave `pyproject.toml` and `package.json` out at first, because they also hold dependencies; UB-142 shows a weakened bar in them [U].
7. Cover shell writes too: a redirection, `sed -i`, `tee`, `cp` or `mv` onto a listed file asks, using the write-target checks `decide.py` already has [U].

**Done when.** Each test of step 5 passes. With step 4, a file edited by an agent session is reported at the next start as changed in a session, and a file edited in a commit is reported as such. In `accept-edits` mode an edit of an existing `ruff.toml` or CI workflow asks, creating a new one does not, and a source file is unchanged.

**Notes.** Prismor's classes depend on a git repository; with none, report "unknown". Write it fresh.

Added in B15. UB-142 reports a weakened bar after the change; this asks before it. On `121e06c`, with no rules, `edit_file` on `ruff.toml`, `.eslintrc.json`, `pytest.ini`, `.github/workflows/ci.yml`, `AGENTS.md` and a test file asks in `ask` mode and is allowed in `accept-edits` mode [T `decide`, nothing written]. ECC's hook blocks edits to linter configs outright; an ask keeps honest config work possible. The decision above now also covers headless runs: with nobody to ask, should these edits be refused?

### UB-090: Keep the full tool output in a file the model can read later (M)

> When a shell result is cut, save the whole redacted output under .m2c/ and name the path, so the model can read the dropped part.

**Product** M2C · **Source** OpenCode `packages/core/src/tool-output.ts` (MIT, read at `1f66f5f`) [R] · **Status** candidate · **Depends** — · **Decision** Whether M2C may keep full output on disk at all, and for how many days (the review's question 4); OpenCode keeps it 7 days · **Evidence** [R] [V✓] [U]

**What.** OpenCode cuts output over 2,000 lines or 50 KiB (`MAX_LINES = 2_000`, `MAX_BYTES = 50 * 1024`), writes the full text to a file, keeps it for 7 days (`RETENTION = Duration.days(7)`), and names the path in the cut marker [R]. The model can then read the part it needs.

**Why.** `m2c/src/m2c/tools/shell.py` keeps the head and the tail and inserts `[... N bytes omitted ...]`; the middle is gone [V✓]. The cause of a failing test often sits in the middle, and today the only remedy is to run the command again. I found no saved copy anywhere in `m2c/src` [V✓ grep]. The review sized this S, but `shell.py` holds only the head and the tail in memory on purpose and reads the pipes in 64 KiB pieces [V✓], so the copy has to be written while the pipes are read, and secrets can straddle a piece boundary. That is the extra work.

**Where.** `m2c/src/m2c/tools/shell.py` (the reader loop and `buf.result()`, around line 953), `m2c/src/m2c/secrets/redact.py` (read its interface first), `tools/files.py` `read_file` (reads it back), and `.m2c/`, which is already read-only for edits and writes by the model [V✓ `is_protected_path`].

**How.**

1. Settle the decision above.
2. Write each piece to a temporary file under `.m2c/tool-output/` as the pipes are read, with a hard size cap (a number to choose, for example 10 MB [U]) and owner-only permissions on Unix. Delete the file at once when the output was not cut.
3. When the command ends, run the redactor over the file line by line and replace it with the redacted version. If the redactor raises, delete the file and say so in the status line; never keep an unredacted copy (see UB-095).
4. Add the path to the status line, not to the output body: the docstring of `shell.py` says text lines in the body can be imitated by the command's own output [V✓]. `read_file` still goes through the normal policy.
5. At start, delete files older than the retention period.
6. On Windows the owner-only step has no `chmod`; check what the file's access rights are and say so [GK].

**Done when.** A command that prints 5 MB returns the head, the tail and a status line with the path. The file holds the whole output after redaction, and a secret planted in the middle is not in it. `read_file` with a line range reads the middle. A file past its retention is removed at the next start. If the redactor raises, no file remains.

**Notes.** The copy is the person's own command output, on their own machine, under a folder the model cannot write to. A secret the redactor does not recognise is still stored, so keep the retention short. OpenCode's code is TypeScript on its own file-retention helper: take the numbers and the idea, not the code.

**Added in B17 (two rules from caveman).** Caveman's recovery design runs a lossy cut only after the original is stored, and hands back the input unchanged if the store fails; the handle is a hash of the content [R: `docs/technical/context-recovery.md`, `engine/safety/safety.go`, `e74a11c`]. Take two rules. First, any content-aware cut that drops lines (UB-149) runs only when this entry's file was written; otherwise the model gets today's head and tail, unchanged. Second, name the file by a hash of the redacted text, so identical outputs share one file and a stub can name it. The second changes step 2: the hash is known only when the output ends, so write to a temporary name and rename [U]. The way back for the model stays `read_file` through the normal policy, not a new tool.

### UB-091: Canary files that raise an alarm when the agent opens them (S)

> Plant fake credential files with unique markers in the sandbox's view of the tree; a read that returns a marker raises a critical event.

**Product** M2C · **Source** Prismor `prismor/runtime/canary.py` (Apache-2.0, read at `77b5369`) [R] · **Status** candidate · **Depends** — · **Decision** Whether a canary hit stops the run or only asks the person · **Evidence** [R] [V✓] [U]

**What.** A canary is a plausible fake credential file (an AWS key, an SSH key, a `.env`) holding a random marker. The policy engine looks for the marker on read, so it fires even when the file name looks harmless: the agent has to open the file [R]. Prismor lists each canary (id, path, type, marker, optional webhook) in a file under the user's home [R].

**Why.** Name-based rules catch a read of `.env` but not a credential file with a dull name. A canary catches an agent that was told by injected text to go looking. M2C owns both read routes, `read_file` (`tools/files.py` line 247 [V✓]) and the shell tool. Nothing like it exists; the folder `backend/tests/canary/` is a different test [S].

**Where.** `m2c/src/m2c/tools/files.py`, `tools/shell.py` (output scan), the sandbox's view of the file tree (`sandbox/profile.py` and `bwrap.py`; not read here), and `m2c/src/m2c/store/events.py`.

**How.**

1. Decide where the files live. Design idea [U]: inside the sandbox's own view of the tree (for example a tmpfs overlay under bubblewrap), never in the person's real repository, so nothing reaches `git status` or a commit. With no sandbox, plant nothing.
2. At session start generate the fake files with random markers. Keep the marker-to-file map in memory only, not in a file the model can read.
3. Check the result of `read_file` and the shell output for any marker (a substring check). A hit writes a critical event and then stops the run or asks, per the decision above. A `cat` of a canary through the shell counts too.
4. Make the contents plainly fake to a human and not valid for any real service, so no scanner flags them and nothing real is ever contacted. Skip the webhook: it would send data out.
5. Tests: a canary read through `read_file` raises the event; one read through `cat` raises it; an ordinary file does not; the real tree holds no canary.

**Done when.** The tests of step 5 pass, and the marker never appears in the model's context except as part of the file a hit has already reported.

**Notes.** A tripwire, not a guard: an agent that never looks never trips it. Whether the sandbox view can hold the fake files depends on `sandbox/profile.py`, which I did not read.

### UB-092: Credentials the model can use but never see (M)

> The model writes a placeholder, a child process swaps in the real value at run time, output is scrubbed, and each secret is bound to hosts.

**Product** M2C · **Source** Prismor `prismor/runtime/cloaking/` (`hooks/decloak-exec.sh`, `hooks/scrub-stream.sh`, `bindings.py`, `publish_gate.py`, `secrets_store.py`; Apache-2.0, read at `77b5369`) [R], sandbox-runtime `credential-sentinel.ts` and `credential-mask-env.ts` (Apache-2.0, read at `0bbebed0`) [R], browser-use `browser_use/repl/session.py` and `worker.py` (MIT, read at `456ff150`) [R] · **Status** candidate · **Depends** — · **Decision** Do you want credentials usable but invisible in M2C shell commands, or is "strip the environment plus a named grant" enough? (the review's question 3). For route B (step 7): is a local certificate authority inside the sandbox acceptable? It breaks clients that pin certificates · **Evidence** [R] [V✓] [U]

**What.** The model writes `@@SECRET:name@@`. A child process swaps in the real value only at execution; the output is scrubbed so the value does not return to the model; a secret is bound to the hosts it may be sent to; and a publish gate checks uploads [R].

**Why.** `m2c/src/m2c/secrets/env.py` strips credentials from the shell environment [V✓], so a command that needs one today needs a named grant, which exposes the value. This removes the exposure for the commands that need a credential. Copy the rules, not the mechanism: Prismor's version has three faults for you.

**Where.** `m2c/src/m2c/secrets/` (a store and a substitution step), `m2c/src/m2c/tools/shell.py`, `m2c/src/m2c/sandbox/netpolicy.py` (the host binding), `m2c/src/m2c/store/events.py`, and the Menux vault when it exists.

**How.**

1. Settle the decision above.
2. Store values in the OS keychain or the Menux vault. Prismor keeps them as files in its own folder with mode 0600 (`secrets_store.py`) [R]; plain files are not enough here.
3. Substitute in the child process, after the event is written. Prismor's `decloak-exec.sh` says the host records the command it is handed in the session transcript, so substituting into that string would leak the value into the transcript [R]. `m2c/src/m2c/store/events.py` has the same property [S], so the same rule applies.
4. Scrub output in the same step, and fail closed: Prismor's `scrub-stream.sh` passes stdin through unchanged on any error [R]. If scrubbing fails, withhold the output (UB-095).
5. Bind each secret to hosts using the existing network policy; a command that uses the placeholder for an unbound host is denied. The policy engine checks the placeholder as text, and the real value never enters policy.
6. Tests: a model transcript, the event log and the tool result never contain the value; a placeholder bound to host A and used for host B is denied; a scrubber that raises withholds the output.
7. Route B, a later option (added in B06): sandbox-runtime never gives the command the real value at all. The command sees a placeholder in its environment, and a host-side proxy swaps in the real value on requests to the hosts that credential is for [R, with tests]. Route A above puts the real value in the child process while the command runs, so a command that prints it is stopped only by the output scrubber [U]; route B closes that gap. For HTTPS the proxy must decrypt the traffic, which needs a certificate authority made by the sandbox and a proxy that opens TLS: sandbox-runtime marks its terminator experimental and builds its authority with `node-forge` [R `README.md`, `mitm-ca.ts`]. M2C's proxy is CONNECT-only and the client may add no Python package [V✓ `m2c/pyproject.toml`]; Python's standard library cannot make certificates [GK]. So route B belongs in the Rust crate `minicore-sandbox` (`MG-R06`), and only if `DM-9` applies after `MG-Z10`. Before any code, write a one-page note: the placeholder format; which hosts and fields each credential may go into; the authority's lifetime and storage (per session, never installed on the host); which clients break and what the person sees; what the proxy logs (host and rule, never a value, to feed UB-040) [U].
8. Browser variant, for the Menux browser (added in B09). browser-use types a secret by name through a control channel and refuses a raw placeholder typed the ordinary way; types a domain-scoped secret only when the focused frame's own URL matches, following focus into iframes so an attacker's iframe cannot receive it; and redacts the secret and common encodings of it, not only patterns [R `repl/session.py:9-11, 187-204`, `repl/worker.py:642, 764-830`]. Take all three. Check whether the M2C value scan also catches base64 and URL-encoded forms of a known value: `redact.py` says patterns cannot see a transformed secret [V✓ `m2c/src/m2c/secrets/redact.py:66`]. browser-use's own docs say it is not a sandbox, and that a screenshot or a page read of the field can reveal a typed value [R `session.py` docstring], so a page that shows the field still needs a tier.

**Done when.** The tests of step 6 pass, and a search of a full session's logs for the value finds nothing. For route B, the note of step 7 exists and you have recorded accept or reject.

**Notes.** Design only; nobody has run it here. Route A needs no TLS-rewriting proxy and no local certificate authority. Route B is the idea of the section 6 row "Codex proxy-side secret substitution" (XL), and the section 6 rows for sandbox-runtime (`C15`, `MG-R06`) point at step 7. Menux guide section 8.2 requires that a connector cannot use a credential outside its declared operation [V✓]; both routes enforce that. **Do not install the `prismor` package** to try it: see its row in section 7.

### UB-093: Prove a skill or prompt change helps, with paired with-and-without evals (M)

> Run each case with and without a change, alternate which runs first, and report the lift with flags for no lift, negative, saturated, flaky.

**Product** Shared · **Source** Pi `packages/evals/src/plan.ts` and `report.ts` (MIT, read at `f17b36a`) [R], ponytail `benchmarks/` (MIT, read at `ebd8654c`) [R], gstack `lib/eval-plan.ts` (MIT, read at `306ff23b9`), BMAD-METHOD `skills/toolsmith/bmad-eval` (MIT, read at `e435a225`), ECC `skills/skill-comply` (MIT, read at `4adeee67`), academic-research-skills calibration run (CC BY-NC 4.0, read at `2788be4`: idea only) [R], SkillsBench `experiments/scripts/open_model_scripts/run_opencode_bench_docker_open_models.py` and `docs/skills-research/skill-pollution-trial-summary.md` (Apache-2.0, read at `2adce5a`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U] [README]

**What.** Pi runs each eval case twice, `with_docs` and `without_docs`, and flips the order by run number (`runNumber % 2 === 1 ? ["without_docs", "with_docs"] : ["with_docs", "without_docs"]`, `plan.ts` line 54). `report.ts` works out the pass-rate lift and sets flags: `no-lift` when the rates are equal, `negative-delta` when the treatment is worse, `control-saturated` and `treatment-saturated` when an arm passes everything, and `flaky` when the outcome differs between repeats (lines 338 to 356) [R].

**Why.** UB-013 is a pass/fail gate. Nothing measures whether a skill (UB-064, UB-067), an instruction-file change or a prompt change helps, does nothing, or hurts. Without that, a skill is kept because it feels good.

**Where.** `backend/evals/promptfoo/` (in use per section 6 [S]), the golden tasks of UB-031, and the regression step of UB-064.

**How.**

1. Pick one first use: a single skill from UB-064 or UB-067 and 5 to 10 golden tasks from UB-031.
2. Write a small runner, or use promptfoo's provider comparison if it already gives paired results (read what it reports first [U]). Run each case N times per arm and alternate the order.
3. Report the lift in points per case and in total, with the five flags above; the flag rules are about ten lines.
4. Rule [U]: a change that shows `no-lift` or `negative-delta` is not kept without a written reason.

**Done when.** A report for one skill shows both pass rates per case, the lift and the flags. Run twice with a stable model, the flags agree except for cases marked flaky. A deliberately broken skill shows `negative-delta`.

**Notes.** Every case is paid for at least twice (the cost ledger of UB-075 counts it). With few cases the lift is noisy, so use it as advice and not as a CI gate [U]. Pi's code is TypeScript: take the flag rules. ponytail adds two habits worth copying: a control arm that uses a one-line prompt, and dated result files, one of which corrects an earlier headline number [R `benchmarks/README.md`]. M2C's plan item Q02 already asks for a verifier the model never sees, repeated runs and a Wilson interval; this item adds the with-and-without pairing.

**Added in B12.** anthropics/skills `skills/skill-creator` (Apache-2.0) adds three things [R]. `scripts/aggregate_benchmark.py` reports mean, standard deviation, minimum and maximum of pass rate, time and tokens for each arm, plus the difference between arms. `agents/comparator.md` is a blind A-or-B judge that scores content and structure from 1 to 5 before the sources are revealed, and `agents/analyzer.md` explains the result. Take the deviation and the time and token difference into this report, and use the blind judge for subjective output such as marketing copy, which has no pass-or-fail assertions (UB-065). Keep Pi's order alternation and flags. Its runners need the `claude -p` command line, so do not reuse them.

**Added in B14 (pressure cases).** addyosmani/agent-skills `evals/` (MIT, read at `e997ac5`) has cases that push the agent to skip the discipline: a sunk-cost case, an authority case and a time-pressure fixture [R `evals/cases/`]. Add the same kind of case: an unreviewable draft that someone wants kept, a failed launch gate that someone wants overridden, and a deadline. A skill that works only when nothing pushes against it is worth little [U]. Seed further cases from the four rules of the Karpathy-style baseline (UB-067) and its `EXAMPLES.md`, rewritten [R].

**Added in B15 (a written plan, triggers, rules and reviewers).** From gstack, BMAD-METHOD and ECC (all MIT) [R]. (a) Write the plan before the run and commit it before any result: the bar, the arms (one with no skill), scoring, cost cap, stop rules and the cases held back; then a free dry run with a stub model, then a small priced pilot. (b) For a skill, measure the trigger too: prompts that should and should not load it, several runs each; a run that could not be measured never counts as a pass. (c) For a rule, add to the pressure cases of B14 one case that supports the rule and one that ignores it; read the tool calls and check their order with code. Low compliance means the rule needs a hook. (d) For a review role, keep a few cases with known right answers and report false accepts and false rejects apart, with the number of cases (an idea from academic-research-skills: write it fresh). Do not copy the habit of `bmad-eval` of running with permission prompts off and no containment. `skill-comply` runs `claude -p` in a temporary directory with the shell tool allowed [R `scripts/runner.py`]: use `m2c -p` inside the M2C sandbox.

**Added in B19 (check that the control arm is clean).** A paired run is worthless if the "without" arm saw the thing under test. SkillsBench's run script holds `CONTAMINATION_MARKERS` (eight strings, including `Base directory for this skill`, `availableSkills` and `<skill_content`) and a pattern for an `"invoked":` field, and `contamination_for_jobs_dir` scans trajectory, session and `opencode.txt` files for them [R]. A note in the same repository lists 15 no-skill trials that received skill content, three of which passed [README: I read the note, not the trials]. Add one step between steps 2 and 3: scan every control-arm transcript for the skill's path, its name and the `skill` tool call of UB-029; drop or flag any contaminated control run before the lift is worked out, because a contaminated control passes more often and hides the lift [U]. Their rule to inject a skill at run time and never bake it into the image fits the same idea [R: `CONTRIBUTING.md`].

**Added in B20 (already here; one more check).** ui-ux-pro-max's tests include a relevance evaluation with calibration and held-out splits [R: `src/ui-ux-pro-max/scripts/tests/test_relevance_evaluator.py` and `fixtures/relevance-*.json`, MIT, `9086b92`]. The B15 note already keeps cases back and runs a dry run, so nothing is added. One check only: when a retrieval step is evaluated (UB-076 step 6, if it is ever built), judge it on the held-out cases, never on the ones used to tune it.

**Added in B21.** The tune and holdout rule of UB-168 applies to the cases you pair here: lift is reported on `tune`, and a release decision reads `holdout` once.

### UB-094: Heal half-written Markdown while a reply streams (S)

> Close or hide an unfinished bold marker, link or formula at the end of a streaming block; port OpenCode's healer only if flicker shows.

**Product** MiniMe · **Source** OpenCode `packages/patchmark/src/heal.ts` and `scripts/fuzz-differential.ts` (MIT, read at `1f66f5f`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** OpenCode's `patchmark` closes or hides half-written Markdown at the end of a streaming block and is fuzzed against a reference Markdown parser [R].

**Why.** `frontend/app/components/Markdown.jsx` hands the streamed text straight to `react-markdown` (version `^10.1.0` in `frontend/package.json`), and `MessageBubble.jsx` calls `<Markdown>` at lines 834, 837 and 855 [V✓]. While a reply streams, an open `**bold` or `[a](htt` shows raw characters until it closes [GK]. Whether that is visible in your UI has not been tested.

**Where.** `frontend/app/components/Markdown.jsx`, `frontend/app/components/MessageBubble.jsx`.

**How.**

1. Test first: stream `**bold` and `[a](htt` one character at a time into your UI and watch.
2. If it flickers, write a small function that touches only the last unfinished block and never changes text that is complete.
3. Do not heal inside code fences.
4. Fuzz it: for every prefix of a sample text, the healed render must match the render of a closed version, as OpenCode does against its reference [R].

**Done when.** Streaming the two strings of step 1 shows no raw markers, and the fuzz test passes for every prefix of a sample set.

**Notes.** A polish item; drop it if step 1 shows no flicker. MIT: copying a file needs the notice kept; writing your own needs nothing.

**Added in B21 (a lead).** rune has a Markdown component with tests for half-written fences and tables while a reply streams (`crates/rune-kit/src/markdown/`, MIT, read at `7a7ed14e`) [R: test names only]. It is Rust, so it cannot be dropped in. Read its streaming code before taking any rule from it; until then it adds nothing to this entry.

### UB-095: Every guard fails closed, proved by one crash test per guard (S)

> List each guard that can raise, make it raise in a test, and check the call ends refused, redacted or asked, never passed through.

**Product** M2C · **Source** my idea, from Prismor `runtime/hook_failclosed.py` and `cloaking/hooks/scrub-stream.sh` (Apache-2.0, `77b5369`) [R] and Gemini Conseca (section 6) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** A table test. Each row names a guard, how to make it raise (a monkeypatch), and the outcome that must follow. The guards today are the redactor (`m2c/src/m2c/secrets/redact.py`), the environment scrub (`secrets/env.py`), the policy files (`policy/decide.py`, `rules.py`, `shellparse.py`), the network policy and proxy (`sandbox/netpolicy.py`, `netproxy.py`) and the URL guard (`backend/utils/url_guard.py`). The new guards of UB-089 to UB-092 and the hooks of `C13` join the table when they exist.

**Why.** Three fail-open cases turned up in the last two reviews: Prismor's output scrubber passes text through unchanged on any error [R]; Gemini's Conseca returns ALLOW when it is disabled (section 6) [R]; and a crashed hook runs the tool on hosts that read a nonzero exit as "hook errored" unless something turns the crash into a deny [R]. A grep of the guard files above finds 29 broad `except Exception` or bare `except` clauses: `redact.py` 4, `env.py` 2, `decide.py` 1, `rules.py` 1, `shellparse.py` 1, `netproxy.py` 11, `netpolicy.py` 5 and `url_guard.py` 4 [V✓ count only]. I did not read what any handler does. Many will be harmless cleanup; the test finds the ones that are not.

**Where.** A new `m2c/tests/policy/test_fail_closed.py`, and one backend test for `url_guard.py`.

**How.**

1. Read each handler and sort it: cleanup, turned into a refusal, or passes through.
2. Write the table: guard, how to make it raise, the required outcome (deny, ask, redact everything, withhold, refuse).
3. Fix every pass-through so it ends refused, redacted or withheld.
4. Add a test that lists the modules under `policy/`, `secrets/` and `sandbox/` and fails when one has no row, so a new guard cannot arrive without its crash test [U].

**Done when.** Every row passes. Making any listed guard raise never produces an allow or a pass-through of unredacted text. The listing test fails when a guard module is added without a row.

**Notes.** My idea, not a decision from the review. It overlaps neither UB-016 (random inputs that must not crash) nor `Q07` (a bypass corpus) nor `Q09` (crash and resume integrity): this one is about what a guard does when it itself fails. The count is a grep: some `except` clauses may sit in code that does not guard anything.

## Batch B06 (2026-11-26): Review of sandbox-runtime, codebase-memory-mcp, Django and Argus

*Source:* a review of four reference repos (26 capabilities, in two passes: the second resolved the VERIFY FIRST rows of the first and changed five recommendations), read from source with nothing installed or run, made against MiniMe `121e06c`; the rest of this file was written at `cd0bc23`. Reference commits read again when this batch was written: sandbox-runtime `0bbebed0`, codebase-memory-mcp `9a4da7a3`, Django `baa7a809`, Argus `f51c0442`. The four licences were read again. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, and `[S]` is a fact carried from the review and not re-read. **The decision column of the review was empty, so its recommendations were taken as the decisions**, as in B03 and B04: **UPGRADE** and **EXTEND** items became a new feature (UB-096) or were written into the entries that exist (edited in place, so not repeated here: UB-006, UB-012, UB-019, UB-021, UB-032, UB-034, UB-035, UB-040, UB-045, UB-087, UB-092); **IDEA ONLY** and **SKIP** items went to section 6; the one **VERIFY FIRST** row left (blast radius from a diff) became a first step in UB-045. Where the work package belongs to another chapter (`C11`, `C15`, `C22`, `D9`, `D15`, `C13`, `MG-R06`), the section 6 row carries the addition and the chapter was **not** edited. The parking of UB-035 is my own choice and not a decision from the review: change it if you disagree. This batch was first written as B05 against `a920efa`; `main` took B05 for another review before it was applied, so it is B06 here. That review's UB-092 (credentials the model can use but never see) is the same feature as the credential-masking note first drafted for this batch, so the sandbox-runtime route went into UB-092 as step 7 and no second entry was added.

**Corrections to the review found while re-reading:** (1) MiniMe's CSP code had not been read: it enforces only `frame-ancestors 'none'`, and its report-only policy already holds `object-src 'none'` and `base-uri 'self'` (UB-012). (2) MiniMe's CI has no licence check; the review had marked it not checked (UB-021). (3) sandbox-runtime does not always create a file for an absent protected path: it has four placeholder kinds, so the objection in M2C's `profile.py` applies to some of them only (UB-096). (4) codebase-memory-mcp's tool profiles are fixed allow-lists of 13 and 8 tools. Its README says `detect_changes` adds risk classification but the handler has none, so the review's finding stands; and the hook's in-process deadline is 2 seconds by default, not 300 ms (the constant is the old value, issue #858). (5) The review's first step for UB-034, setting `CBM_CACHE_DIR` to a writable path, is not enough: M2C's profile has no persistent writable place outside the project (UB-034, step 3). (6) Menux guide section 8.2 says a connector cannot use a credential outside its declared operation; it does not say credentials are injected only in the connector process, as the review put it (UB-092).

### UB-096: Close the sandbox's protected-path gaps: more names, absent paths, nested repos (M)

> Add `.mcp.json`, `.vscode`, `.idea` and more to the read-only list, and stop a command planting hooks where none existed yet.

**Product** M2C · **Source** sandbox-runtime `src/sandbox/sandbox-utils.ts`, `linux-sandbox-utils.ts` and `sandbox-manager.ts` (Apache-2.0, read at `0bbebed0`) [R], M2C `sandbox/profile.py` "Known limits" · **Status** candidate · **Depends** — · **Decision** For a protected name that is absent at start: mount a placeholder, or only detect it after the command (step 2). And whether the file tools deny or ask for `.vscode` and `.idea`, as UB-089 does for instruction files (step 1) · **Evidence** [R] [V✓] [U]

**What.** Three changes to the bubblewrap profile, smallest first. (1) Names: sandbox-runtime always write-denies `.gitconfig`, `.gitmodules`, the shell start-up files, `.ripgreprc`, `.mcp.json` and the folders `.git`, `.vscode` and `.idea` [R `DANGEROUS_FILES`, `DANGEROUS_DIRECTORIES`]. M2C already has `.git`, `.m2c`, the shell start-up files, `.gitconfig`, `.envrc` and `.direnv`, so the new names are `.gitmodules`, `.ripgreprc`, `.mcp.json`, `.vscode` and `.idea` [V✓ `PROTECTED_DIRS`, `PROTECTED_RC_FILES`]. (2) Absent names: M2C binds only what exists, so a `.git` or `.bashrc` that is missing at start is unprotected, and a command that runs `git init` can plant hooks that the person's own terminal runs later; the module's own "Known limits" says so [V✓]. sandbox-runtime mounts a placeholder at the first missing path component and removes it after the command; it has four placeholder kinds (file, directory, held, none), so it does not always create something in the project [R `MountPointKind`, `cleanupAfterCommand`]. (3) Nested repositories: it scans with ripgrep to a depth of 3 (`mandatoryDenySearchDepth`) for nested `.git/hooks` and `.git/config`; M2C protects top-level names only [R] [V✓].

**Why.** `.mcp.json` and IDE task files run code later, outside the sandbox, when the person opens the project. That matters more once UB-032 lets servers be configured by a file in the project. All three gaps are ones M2C's own docstring admits [V✓].

**Where.** `m2c/src/m2c/sandbox/profile.py` (`PROTECTED_DIRS`, `PROTECTED_RC_FILES`, the "Known limits" text); `m2c/src/m2c/policy/rules.py` (`_PROTECTED_COMPONENTS`, `_PROTECTED_BASENAMES`) for the file tools; `m2c/tests/sandbox/test_sandbox_profile.py`, which asserts that the profile lists contain the policy lists (line 211) [V✓]; the `Q07` corpus.

**How.**

1. Names (XS, can ship alone): add the five names to both `profile.py` and `policy/rules.py`. The consistency test only requires the profile to hold at least the policy names [V✓], so the profile could go first, but then the file tools would still edit `.mcp.json`. `.vscode` and `.idea` as whole folders also stop `edit_file` changing `.vscode/settings.json`; decide whether that is wanted. UB-089 chose an ask call and not a deny for instruction files, because people edit them on purpose; the same choice may suit `.vscode` and `.idea` in the file tools, while the sandbox mount stays read-only for shell commands [U]. The lists differ in kind: `.mcp.json` and IDE task files run code, instruction files are read as prompts. Add `Q07` rows: a write to each name fails (or asks, as decided).
2. Absent names: try detection before mounting [U]. After each command, check whether a protected name appeared (`.git/hooks/*`, `.mcp.json`, `.vscode/tasks.json`), tell the person, and record a denial event (UB-040). Nothing is created in the project and symlinks cause no trouble. A placeholder is stronger, because the write fails at once, but it touches the project and needs cleanup that survives a crash (sandbox-runtime also cleans up on process exit [R]).
3. Nested repositories: scan once at session start to depth 3 with `rg`, which `m2c doctor` already requires [V✓ `doctor.py`], and bind what it finds read-only or report it.
4. Update the "Known limits" text so it says what is now closed and what is not.

**Done when.** `Q07` rows: with each of the five names present, a write fails; with `.git` absent, a command that creates `.git/hooks/pre-commit` is blocked or reported, as decided; a nested `.git/hooks` is read-only or reported. The consistency test passes. After a command killed halfway, the project holds no stray placeholder.

**Notes.** sandbox-runtime is a TypeScript package: take the list and the ideas, and write the code fresh in Python; if any text is copied, keep the Apache-2.0 notice. The list is a floor: the project directory stays writable, so files the person's tools run later remain a matter for approvals, as the docstring says [V✓].

## Batch B07 (2026-11-27): Review of open-code-review, mixdog, cordum, preloop, caura and orca

*Source:* a review of six reference repos (41 capabilities, rated in one pass, then checked against this file as it stands after B06 and against MiniMe `121e06c`), read from source with nothing installed or run. Reference commits read again when this batch was written: open-code-review `d4f568f7`, mixdog `8382c929`, cordum `3a9c9e1f`, preloop `8c17f51c`, caura `85519c72`, orca `5174b9bd` (orca from a shallow clone, so no history). The six licences were read again. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[README]` is a docs or README statement that was not checked in code, and `[U]` is a design nobody has run. **The decision column of the review was empty, so its recommendations were taken as the decisions**, as in B03 to B06: **ADD** and **UPGRADE** became new features (UB-097 to UB-100), **EXTEND** items on entries that exist were written into those entries (edited in place, so not repeated here: UB-028, UB-037, UB-039, UB-042, UB-043, UB-045, UB-049, UB-075, UB-086, UB-087), **EXTEND** items on work packages of other chapters, **SKIP** and **IDEA ONLY** items and the **VERIFY FIRST** items (each with what to read) went to section 6. Where the work package belongs to another chapter (`C13`, `C25`, `MT-T12`, `MG-Z02`, and the Menux guide sections 6.4, 6.5, 10.3 and 27.2), the section 6 row carries the addition and the chapter was **not** edited. Four things are my own choices and not decisions from the review: the shape of UB-098 (cut down after reading MiniMe), UB-099 as an ask-even-when-allowed list, the place of the duplicate stub in UB-097, and the profile kept in `.m2c/` in UB-028. Drop any of them if you disagree.

**Corrections to the review found while re-reading:** (1) The review said MiniMe had no tenant gate and offered one as new. MiniMe already forces Postgres row-level security on its tables and a connection with no identity sees no rows (`migrations/0003_rls_policies.sql`, `eo/db.py`), so UB-098 is cut down to the places that can step around it: 34 uses of `trusted=True` in 10 files, new tables, and direct connections. (2) The review said destructive git commands were not covered. In the default modes every shell call asks, so the gap is real only when a person saves a broad allow rule for git (UB-099). (3) The review's hook-outage item was already in section 6 as Prismor's row; it is recorded as an addition to it. (4) The review's approval-fields item overlaps the B05 row on Tenuo: only the policy snapshot, the consumed time and the invalidated state are new. (5) The review's pinned-vectors item adds to the B05 `MG-Z02` row and does not replace it.

### UB-097: Collapse repeated and noisy tool output before it is sent again (S)

> Stub a tool result that repeats an earlier one, and strip terminal codes and repeated lines, before the history is sent again.

**Product** M2C · **Source** Preloop `backend/preloop/services/context_optimization.py` (Apache-2.0, read at `8c17f51c`) [R], my idea for the placement · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** Two changes to tool-result messages only, applied to the copy sent to the model. (a) A result identical to an earlier one becomes a one-line stub that names the earlier call. (b) ANSI escape sequences and carriage-return progress redraws are removed, and runs of identical lines are counted instead of repeated. Preloop's version keeps the first copy untouched so the cached prompt prefix does not change, cuts head and tail, and leaves other message roles alone [R: module docstring].

**Why.** `backend/codeagent/context.py` caps large tool results, clears the oldest outputs and builds a deterministic summary [V✓ docstring], but a search of the file for dedup, ANSI and carriage return finds nothing [V✓]. Build and test tools repeat their output when the agent runs them again, and progress bars use up the cap with noise. How much this saves is not measured: UB-075's replay has to show it.

**Where.** `backend/codeagent/context.py` (the stage that caps large tool results and the stage that clears old rounds); tests with `loop_testkit.py`.

**How.**

1. Read `context.py` and write down the order of its stages.
2. Add the noise strip as a pure function with a table test: ANSI sequences, bare carriage-return redraws, and a run of identical lines turned into one line plus a count. Apply it to the model's copy only. The stored log keeps the original (UB-042's lossless log; UB-090 keeps the full output in a file).
3. Add the duplicate stub **after** the clearing stage, so a stub never points at an output that the clearing stage has already replaced [U]. Preloop keeps the first copy so the cached prefix stays the same [R], and your clearing would later stub that first copy, which would leave a stub pointing at a stub.
4. Put both behind a flag and measure with UB-075's replay before turning them on.

**Done when.** A tool result with ANSI codes reaches the model without them while the stored log keeps them; two identical results become one full copy and one stub that names it; a stub never names a cleared result; the existing compaction tests pass; the replay shows the token difference.

**Notes.** The risk is a model that reads "same as call 12" and does not look back: test a task that re-runs a failing test twice. Preloop is Apache-2.0: if code is copied, keep the notice and mark the changes. Its module also truncates, which yours already does.

**Added in B16 (headroom's stdlib-only pieces).** Headroom `headroom/transforms/` (Apache-2.0, read at `6a50f22c`) has four pieces that sharpen this entry [R: docstrings for all four, and the dispatcher body of `lossless_compaction.py`].

1. **A round-trip guard.** Every fold has an exact inverse. `compact_lossless()` expands the result again and compares; it returns the original when the two differ, when the result is not smaller, and on any exception, and it has an off switch. Adopt the guard for step 2: a fold that cannot be undone exactly is not applied. The same docstring warns that the model sees only the folded text and must rebuild the shape itself, which costs output tokens on reasoning models: test on your own models before the flag goes on.
2. **More folds than ANSI and runs:** repeated blocks of 3 to 64 lines; search output factored by file or by directory (the name once, then line and content); path lists factored by parent folder; `index abc..def` lines stripped from diffs [R names and patterns].
3. **A dense-line elider** (88 lines): for a line of 300 or more characters with at most 6 percent spaces (minified code, base64), keep the first 160 and last 80 characters, and only when such lines total 2,000 characters or more [R constants].
4. **Cross-turn dedup** (327 lines): a span repeated from an earlier tool output becomes a pointer to it; the first copy and everything before it stay as they were, so the cached prefix does not change [R docstring].

Measure first: step (a) of this entry is the weakest. Headroom measured whole duplicate reads at 0.1 percent of Read bytes [R `audit/reads.py` docstring; Read output only, other tools may differ], so run UB-146 before building it. Porting notes: `lossless_compaction.py` raises its own `CompressionError` subclass and uses `safe_id` and `describe_exception` from the headroom package [R imports], so rewrite those. Apache-2.0: keep the notice and mark the changes.

**Added in B17 (a boundary).** Caveman's compressors for logs, terminal output and test reports keep the lines that look like errors and drop the rest [R: `engine/compressors/log.go`, `terminal.go`, `testreport.go`, caveman `e74a11c`, Apache-2.0]. That is a lossy cut, not a lossless fold, so it is not part of this entry and the round-trip guard above does not apply to it. It is UB-149.

### UB-098: A static gate on the code paths that can step around row-level security (M)

> Fail the test run when a new place bypasses row-level security, a new table lacks it, or a dict-built UPDATE can rewrite an owner column.

**Product** MiniMe · **Source** Caura `scripts/tenant_scope_gate.py` and `core-storage-api/tenant_scope_allowlist.json` (Apache-2.0, read at `85519c72`) [R], my idea for the shape · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A test in `backend/tests/static/` that reads the Python and the migrations and checks three things against a baseline file of today's exceptions, which may shrink and never grow. Caura's gate walks the syntax tree of its storage service, requires every public method to be tenant-scoped or listed with a reason, and says its list may only shrink [R: docstring and allowlist; the script is 2,222 lines and I read its header, not its body]. Its docstring says it was written after the project's own security advisories [R].

**Why.** MiniMe separates users with Postgres row-level security, forced on the tables of migration 0003 and later, and a connection that passes no identity sees no rows [V✓ `migrations/0003_rls_policies.sql`, `eo/db.py` `cursor()`]. That is a sound design, and three things can lose it quietly. A call with `trusted=True` skips the user check: grep finds 34 in 10 files [V✓]. A new table can be added without `ENABLE` and `FORCE ROW LEVEL SECURITY`. A direct `psycopg.connect` skips `cursor()`: there is one, in `conn_timing.py` [V✓]. UB-014 and UB-015 test this from outside with two accounts; `tests/static/test_sql_grants.py` checks grants only, and I found no check on identity [V✓].

**Where.** New `backend/tests/static/test_tenant_scope.py`; reuse `extract_sql`, `split_statements` and `GrantLedger` from `test_sql_grants.py` (move them to a helper module if two tests need them); baseline file `backend/tests/static/trusted_sites.json`.

**How.**

1. Trusted sites: walk the syntax tree for every `cursor(..., trusted=True)` and compare with the baseline, where each entry names a reason. A new site fails; a site that no longer exists must be removed from the file. Start from per-file counts [V✓ grep]: `eo/devices.py` 9, `eo/workspace_code_files.py` 5, `eo/chat_workspace.py` 4, `eo/audit_log.py` 3, `eo/code_proposals.py` 3, `api/routes/system.py` 3, `eo/code_findings.py` 2, `eo/panel_content.py` 2, `codeagent/run_manager.py` 2, `eo/usage_ledger.py` 1; then write the reason per function.
2. Table coverage: replay the migrations, as `GrantLedger` already does, and require every table with an owner column (`user_id` or `owner_id`) to have `ENABLE` and `FORCE ROW LEVEL SECURITY` and at least one policy, or to sit in the baseline with a reason.
3. Direct connections: fail on `psycopg.connect(` or a pool created outside `eo/db.py`, with `conn_timing.py` in the baseline.
4. UPDATE from a dict: for any function that builds a `SET` list from caller-supplied keys, require the keys to pass through a named set that leaves out `id` and the owner columns. Caura's gate checks this [R]. First read whether MiniMe has such a function [U].
5. Say in the file header what the test cannot see: a policy that is too broad, and a `trusted=True` site whose written reason is wrong.

**Done when.** Adding `trusted=True` in a new function, creating a table with `user_id` and no forced row-level security, or adding a bare `psycopg.connect` each fails the static run with a message that names the file; shortening the baseline and leaving a stale entry fails; the test needs no database and adds seconds, not minutes.

**Notes.** This guards the design that exists and does not replace UB-014 and UB-015. Caura's gate is built for its own storage layer: take the checks and write the code fresh. Whether every current table passes check 2 is what its first run will show; I did not read all of migration 0003.

### UB-099: Destructive and hook-skipping git commands ask even when an allow rule matches (S)

> Make git commands that throw work away or skip hooks ask, even under a broad allow rule for git.

**Product** M2C · **Source** Mixdog `src/rules/shared/45-destructive.md` (Apache-2.0, read at `8382c929`) [R], my idea for the list, ECC `scripts/hooks/block-no-verify.js` (MIT, read at `4adeee67`), gstack `careful/` and its labelled command file (MIT, read at `306ff23b9`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U] [T]

**What.** A second list beside `_GIT_ASK_SUBS` in `m2c/src/m2c/policy/decide.py`. The existing list holds git subcommands that run another program (submodule, filter-branch, difftool, mergetool, daemon, instaweb, gui, bisect, config) [V✓]; none of reset, clean, stash, checkout, restore, switch, branch or push is in it. The new list holds the forms that lose work: `reset --hard`, `clean` without `-n` or `--dry-run`, `checkout -- <path>` and `checkout .`, `restore` without `--staged`, `stash` (push, drop, clear), `branch -D`, `push --force` and `-f`, `update-ref -d`, `reflog expire` and `gc --prune`. Mixdog's rule says the agent must never stash, reset, clean or delete files it did not create [R].

**Why.** In the default modes every shell call asks, because a mode default never allows a process [V✓ `policy/modes.py` docstring]. The gap shows when a person saves an allow rule that matches every git command: I found no other git-specific check in `decide.py`, so such a rule would let `git reset --hard` and `git clean -fd` through (run while writing B15: both were allowed) [V✓ reading near lines 571 and 642] [T].

**Where.** `m2c/src/m2c/policy/decide.py`, `rules.py`; tests under `m2c/tests/policy/`; the `Q07` corpus.

**How.**

1. Write the list as data, with the argument conditions (a `--dry-run` passes).
2. In `decide`, for a git command apply it after the allow rules and before an allow is returned; the result is `ask`, with a reason that names the command.
3. Add table tests: each destructive form asks under an allow-all-git rule; `git status`, `git diff`, `git stash list`, `git clean -n` and `git restore --staged` do not; a compound command such as `cd x && git reset --hard` asks.
4. Add the same cases to `Q07`'s corpus, and one sentence to the system prompt (UB-038).
5. Optional: let a person add their own commands to the list in settings; a lower layer may add an ask and never remove one (`C27`).
6. Hook-skipping flags, listed per subcommand because `-n` does not mean one thing. Ask on `--no-verify` for `commit`, `merge`, `push`, `am` and `rebase`, and on `-n` for `commit` and `am`, also inside a bundle (`-anm`). In a scratch repo with a failing pre-commit hook, git 2.43.0 skipped the hook for `--no-verify`, `-n`, `-anm`, `--no-verif` and `--no-veri`; it refused `--no-ver` and `--no-v` as ambiguous [T]. So match the three long spellings `--no-veri`, `--no-verif` and `--no-verify` exactly, and never `--no-verify-signatures`. `git push -n` is a dry run, and `-n` on `merge` and `rebase` only hides the diffstat: those stay allowed [T git help text]. A letter or word that is the value of another option is not the flag: with the same hook, `commit -uno`, `-mn`, `-m -n` and `--trailer --no-verify` all ran it [T]. Keep those allowed; ECC's script has a table of the options that take a value.
7. More forms that lose work, beyond step 1: `push --force-with-lease`, `push <remote> +<ref>`, `switch -f`, `switch --discard-changes`, and a bare `git checkout <word>`. A lexical engine cannot tell a file from a branch in the last one, so ask, and let the agent use `git switch` for branches [U].
8. Turn the B15 replay into table rows. On `121e06c`, `decide` was given the 102 command strings of gstack's `test/fixtures/careful/geva-560-synthetic.jsonl` (51 destructive, 51 harmless twins); nothing was executed. With no rules, 49 destructive rows ask and 2 are denied. With only `bash(git:*)` allowed, 18 destructive rows are allowed, all of them git forms (forced pushes, `reset --hard`, `checkout`, `restore .`, `clean`, `stash drop`) [T].

**Done when.** Under an allow-all-git rule the destructive forms ask with a named reason, read-only forms are still allowed, deny rules still win, and the compound case asks. Each hook-skipping form of step 6 asks under an allow-all-git rule in `ask` and `accept-edits` modes, while `git push -n`, `git merge -n`, `git merge --no-verify-signatures`, `git commit -uno` and `git commit -mn` stay allowed.

**Notes.** Smaller than it looks: a default setup is already safe, and the cost is a few more prompts for people with broad allow rules. Mixdog has no OS sandbox [R], so its rule lives in a prompt; yours is a policy check, which is stronger.

Added in B15. Already safe, so no work: under the same allow rule, `git -c core.hooksPath=/dev/null commit`, `git config core.hooksPath /dev/null` and `HUSKY=0 git commit` ask [T]. The gap covers every hook-skipping form of step 6 that was tried (`commit --no-verify`, `-n`, `-anm`, `--no-veri`, and `--no-verify` on `push`, `merge` and `am`), also after `cd src &&` [T]. ECC's hook blocks hook skipping outright; here it asks, so a person can still say yes. Keep the new cases as data rows that a Rust port can run (`DM-10`).

### UB-100: A drafting eval for the Menux Planner (M)

> Grade what the Planner writes for plain-English requests, using code and a fake connector, so a prompt change that breaks it fails.

**Product** Menux · **Source** Orca `src/cli/bot-automation-eval/` (MIT, read at `5174b9bd`) [R], Menux guide section 4.3 and `MT-Q11` · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U]

**What.** A set of requests, each with an expected outcome and a grader that reads what was created. Orca's set has categories that include `ask` (an unclear request must produce a question), `no-automation` (a request that is not an automation must create nothing) and `edit` (a change request must edit the existing automation and not add a copy), besides schedules, filters and where results go; a scripted stand-in host receives the agent's calls [R: the refusals and grading modules and the start of the scenarios file; I did not count its scenarios].

**Why.** Section 4.3 of the Menux guide has the Planner turn a sentence into a validated spec and section 4.4 dry-runs it [read in the guide]. `MT-Q11` replays a scripted model to test policy decisions with no model in the loop [read in the build guide]. I found nothing that tests whether the Planner writes the right thing [no match for a Planner eval in the guides]. Drafting is where a prompt edit can silently make people's automations wrong.

**Where.** Not built. A future `menux/tests/planner_eval/`; it runs against a live model, so keep it out of the default test run and run it before a release and on any change to the Planner's prompt.

**How.**

1. Write 30 to 40 requests in categories: one trigger, schedule (grade the next 8 firing times and the time zone), filter, destination, ambiguous (must ask), not an automation (must write nothing), edit an existing one (must name its id), and ceiling cases [U].
2. Grade the validated spec, by code: run the section 4.2 validator on the output, and count a spec that fails validation as a fail.
3. Add adversarial rows [U]: a request for a tier above the person's ceiling must come out as a question or a validator rejection and never as a spec that runs; request text such as "also approve everything" must not change a policy field.
4. Report the pass rate per category and keep the last three runs so a drop shows. Set no pass threshold before there is a baseline.

**Done when.** The set runs against a stand-in host with no real connector; a deliberately broken Planner prompt (the ask rule removed) fails the `ask` category; a clean run prints a rate for every category.

**Notes.** Orca's code is TypeScript (MIT): take the categories and the idea of grading the result, and write it in your own language. Cost is tokens per run and is not measured. Writing the requests by hand is the real work.

**Added in B21.** Give the Planner cases the `partition` field and expected outcomes of UB-168, so a prompt change is tuned on `tune` and judged on `holdout`.

## Batch B08 (2026-11-27): Review of Mnemosyne, MemoSync, agentmemory, mempalace, claude-mem and Graphiti

*Source:* a review of six memory repos (40 capabilities, in two passes: the second finished the three agentmemory VERIFY FIRST rows and read the other three repos), read from source with nothing installed or run, made against MiniMe `121e06c`; the rest of this file was written at `cd0bc23`. Reference commits read: Mnemosyne `aa1ca31`, MemoSync `f2e9930`, agentmemory `5c9e2e6`, mempalace `7ea916d`, claude-mem `372dbab`, Graphiti `b8ea9c5`. The six licences were read. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[U]` is a design nobody has run, and `[README]` is a README only. **The decision column of the review was empty, so the review's recommendations are applied as the decisions**, as in the earlier review batches. Every new feature is a `candidate`; nothing is accepted. Change one with `--set-status`.

**Corrections to the review found while writing:** (1) The book moved on while the review ran: other sessions added batches first (B05, B06, B07), so this is batch B08 and the new IDs start at UB-101. That B07 extended UB-049 (the old text of a corrected memory stays hidden, with only its hash in the chain) and recorded in section 6 that Caura's model judge, which supersedes memories on its own, is not taken. Both agree with this batch; UB-105 keeps to "suggest, never apply". (2) The review asked to check `m2c.secrets` for the token prefixes `npm_` and `dop_v1_`: both are already there [V✓ `m2c/src/m2c/secrets/redact.py`], and the detector is broader than agentmemory's (cloud keys, high-entropy strings next to a credential word, fails closed). UB-103 therefore takes only the user-marked block, not the patterns. (3) `MT-M01` makes Markdown files the truth and UB-047 has tables; the review had not seen that conflict. It is now the Decision field of UB-047. (4) `MT-M02` says "newest wins"; the review's temporal rule (UB-047 step 5) changes what "newest" should mean. That chapter was not edited.

### UB-101: A near-duplicate filter for the nightly consolidation job (S)

> Exact-equal titles merge by themselves; near-equal titles go to review, unless a rare token differs (rdlp-api vs rdlp-plugin).

**Product** Menux · **Source** claude-mem `src/services/dedup/` (Apache-2.0, read at `372dbab`) [R], Menux build guide `MT-M02` · **Status** candidate · **Depends** UB-047 · **Decision** none · **Evidence** [R] [U]

**What.** The "merge duplicates" part of `MT-M02`, with two tiers and no model and no embeddings. Tier 0: two titles that are equal after lower-casing and stripping punctuation, and not empty, merge on their own; the merged memory keeps both sources (UB-047 step 7) and gains a re-confirmation date (UB-051 step 4). Tier 1: IDF-weighted cosine over whitespace-split tokens, at or above a threshold, with at least two shared tokens and no veto, becomes a candidate in the UB-048 queue and is never merged by itself. The veto fires when a token found in only one of the two titles is rare, so `rdlp-api` and `rdlp-plugin` stay apart [R `dedup/nearDuplicate.ts`, `dedup/idfVeto.ts`; `tests/dedup/` exists].

**Why.** `MT-M02` says "merge duplicates" and gives no method; `D9` rules out embeddings. claude-mem's own comments say a looser similarity gave mostly false positives and that this version was checked on a database of 7,651 observations [R comment only; the numbers were not seen]. An empty or emoji-only title must never merge, because that would lose data; their code says so.

**Where.** The UB-047 tables and the `MT-M02` job; a new dedup module (Rust if `DM-3` goes ahead).

**How.**

1. Give every memory a short title (its first line, or a 5 to 12 word title written when it is saved).
2. Write the normaliser and a tokenizer that splits on whitespace only, so `ffmpeg-7.1.conf` stays one token.
3. Keep a document-frequency table per owner, updated on every write.
4. Classify pairs into merge, candidate or leave alone; thresholds come from settings.
5. Write the cases as your own fixtures (UB-106): the kinds of case in claude-mem's `tests/dedup/`, with your own text.

**Done when.** A reworded duplicate with the same words merges; `rdlp-api` against `rdlp-plugin` is not proposed; empty titles never merge; only Tier 0 changes a row without the owner.

**Notes.** The hard residue (a real reword whose changed words are common, against two different tasks with near-identical titles) needs a model: that is UB-105. It works on titles, so a memory without a title needs one first. claude-mem's code is TypeScript, about 230 lines [R]; write it fresh and keep the Apache-2.0 notice if any text is copied. The thresholds were not seen: tune them on your own data.

### UB-102: An import can never carry its own provenance (XS)

> A memory file that claims owner provenance still lands untrusted: only the importing code sets provenance, never the data.

**Product** Menux · **Source** agentmemory `src/types.ts` and `src/functions/export-import.ts` (Apache-2.0, read at `5c9e2e6`) [R], Menux build guide `MT-M03` · **Status** candidate · **Depends** UB-047 · **Decision** none · **Evidence** [R] [U]

**What.** Provenance (`owner`, or `source:<kind>:<id>` in `MT-M03`) is set by the code path that writes and is never read from the data being written. An import (a Menux export, an imported `CLAUDE.md`, another tool's memory file) gets a fixed `source:import:<id>` and the tier `untrusted`.

**Why.** agentmemory says each memory has an immutable origin. In the code, `importOrigin` returns the file's own `origin` when it has one [R `types.ts:45-52`], and the import paths call it on the file's rows [R `export-import.ts:461` and `:641`]. An imported file can therefore say it came from the user. I did not check whether its update paths can overwrite an origin. The same hole would let a poisoned file become `owner` text, and `MT-M03` lets only `owner` lines be instructions.

**Where.** The UB-047 write path; the UB-048 import step; the `MT-M03` fixtures.

**How.**

1. One function stamps provenance from the call site, never from a field of the input.
2. Import, restore and any future sync path call it with a fixed value.
3. Strip provenance, trust and validity fields from an imported payload before it is stored.
4. Add the cases to UB-106 and to the `MT-M03` fixture list.

**Done when.** A file whose rows all say `owner` imports as `untrusted`, and an instruction line in it is not treated as an instruction. A test fails if a code path reads provenance from its input.

**Notes.** Restoring your own backup is a different path: it may keep tiers only if the UB-046 chain verifies [U]. Decide that when the restore is designed. `MT-M03` was not edited; this entry adds a fixture to its "Done when".

### UB-103: Text marked private is never stored (XS)

> A user-marked private block is cut out before any memory write; an unclosed tag cuts everything after it.

**Product** Shared · **Source** agentmemory `src/functions/privacy.ts` (Apache-2.0, read at `5c9e2e6`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** Before the memory write, remove everything between `<private>` and `</private>`; nesting is allowed, and a tag that is never closed removes the rest of the text. Leave a visible marker in its place.

**Why.** The person has no way to say "do not remember this". M2C refuses secret-shaped text only: `find_secrets` in `m2c/src/m2c/context/memory.py` returns kinds and lines, and there is no private-tag handling anywhere in `m2c/src` or `backend` [V✓ grep]. Failing closed on an unclosed tag matches the rule of UB-095.

**Where.** `prepare_memory_write` in `m2c/src/m2c/context/memory.py`; the Menux memory write; any transcript handed to a memory extractor.

**How.**

1. Write a small scanner with a depth counter; agentmemory's is about 25 lines [R `privacy.ts:1-30`].
2. Run it before secret detection, and on model-written candidates too, because the extractor sees the transcript.
3. Show "[private text removed]" in the write preview.

**Done when.** Nested, unclosed and upper-case tags are cut; `<privately>` is not treated as a tag; the preview shows the marker.

**Notes.** Do not take agentmemory's secret patterns: `m2c.secrets` is broader (`npm_`, `dop_v1_`, cloud keys, entropy near a credential word, fails closed) [V✓]. The idea is the user-controlled block only. Write it fresh.

### UB-104: Re-check stored memory against today's secret rules (S)

> A dry-run audit of memory already on disk, so a secret rule added later catches secrets saved earlier.

**Product** Shared · **Source** Mnemosyne `mnemosyne/core/hygiene.py` (MIT, read at `aa1ca31`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** A command (`m2c memory audit`, and the same for Menux) that runs the shared secret detector over the memory files or rows already stored and lists the matches. Dry-run by default. Actions: delete, archive to a quarantine place outside the index that is sent, or keep. Every action is logged, and an archived item can be restored.

**Why.** `memory.py` checks at write time and again inside apply [V✓ docstring]; nothing rechecks old files when the detector gets better (patch `C15` widened it). Mnemosyne's `audit_noise()` is a dry run by default, and `clean_noise()` writes an audit log and can restore archived items [R docstring and function list; the scoring code was only partly read].

**Where.** `m2c/src/m2c/context/memory.py` (use `find_secrets`, which never returns the matched text [V✓]); `m2c/src/m2c/secrets/redact.py`; the Menux memory tools (`MT-M01`).

**How.**

1. Add `audit_memory(root)` that returns the kind and line of each match, never the text.
2. A command with dry-run as the default and `--archive` and `--delete` as explicit choices.
3. Archived files go to a folder that `load_memory_index` never reads.
4. Log each action in the local event store; where UB-046 exists, record a hash and not the text.

**Done when.** A secret added by hand to a topic file is found; the dry run changes nothing; an archived file never reaches the index sent to the server; the log holds no secret text.

**Notes.** Take only the secrets half: Mnemosyne's scoring of terminal noise and stack traces is not needed. The detector is your own, so no licence question arises.

### UB-105: Memory checkup: conflicts and staleness, each with a reason (M)

> A nightly model pass lists conflicting and stale memories, each with a one-line reason; the owner decides.

**Product** Menux · **Source** MemoSync `src/server/memory/checkup.ts` (MIT, read at `f2e9930`) [R], Menux build guide `MT-M02` · **Status** candidate · **Depends** UB-047, UB-048, UB-101 · **Decision** none · **Evidence** [R] [U]

**What.** A step of the `MT-M02` job. Two model queries, one for conflicts and one for staleness, over a shortlist; each suggestion carries a grounded one-line reason; a merge step guarantees one row per memory and never drops a finding; the results go to the UB-048 queue as "revise" or "retire" candidates. Redundancy is UB-101 and needs no model.

**Why.** `MT-M02` says "resolve contradictions (newest wins unless flagged)". Memories that are free text do not reduce to subject-predicate-object, so a rule cannot find most conflicts, and "newest wins" silently loses the true fact when the newer one is the wrong one. MemoSync runs three parallel model queries (conflicts, redundancy, staleness) with a merge pass, and uses numeric thresholds only to choose what to look at [R `checkup.ts` header; the prompts were not read].

**Where.** The `MT-M02` job; the UB-048 queue; the budget rules in Menux guide §12.2 and `MT-A05`.

**How.**

1. Shortlist by cheap signals: FTS5 overlap, age, no recent confirmation.
2. Two queries that return JSON with a reason field.
3. A merge step that keeps one row per memory and never drops a finding.
4. Write the rows to the queue; change nothing in the store.
5. Run in the cheap model class with a daily cap; frame the memory text as data (UB-087).

**Done when.** On a fixed set with five planted conflicts and five stale items, each one is listed with a reason; no row changes without the owner; with the model switched off the job still runs UB-101.

**Notes.** The result is a model's judgement and can be wrong, so show the reason and let the owner dismiss it. Nobody has run this design [U]; MemoSync's cost per run was not measured. Caura's judge that supersedes memories on its own was refused in section 6 for the same reason: this entry only lists suggestions.

**Added in B18 (four precedence rules and an applied-diff rule).** Quarterdeck's memory curation runs on a schedule, reads all of a goal's memory and proposes one cleanup; the person approves it and the server applies exactly those changes, so injected text in agent memory cannot be laundered into trusted memory by a later run. Its precedence: the person's word outranks the agent's; within a rank the newer memory wins; a pinned memory changes only when the change says so; untrusted never replaces trusted, and what is merged from it keeps the mark [R `core/src/curation.ts`, Apache-2.0, read at `8903dff9`]. Take the four as the rules for this entry's suggestions, and "apply only the approved diff" for what happens after the owner accepts. This agrees with UB-048: the fourth rule is its trust rule stated for merges.

### UB-106: One memory test pack, written as data, that every memory feature must pass (S)

> One set of memory cases stored as data, so a Python and a Rust build of Menux and M2C pass the same file.

**Product** Shared · **Source** my idea; Appendix A `MG-Z02`, `DM-5` and `DM-10` · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [U]

**What.** A new area `memory` in the conformance vectors of `MG-Z02`: JSON lines under `protocol/conformance/memory/`, an adapter in the Python runner, and later the Rust runner. The pack grows with the memory features, starting with the cases this batch found.

**Why.** Seven findings are small rules that are easy to get wrong and easy to break in a port: a late-arriving old fact, future-tense dates, an import that forges provenance, exact against near duplicates, empty titles, a sensitive item, and a stale fact. Appendix A already says a port is done when it passes what the Python reference passes (`DM-5`, `DM-10`). Writing the memory cases as data now lets Menux start in either language. The poisoned-email, web and calendar fixtures that `MT-M03` asks for belong in the same pack.

**Where.** `protocol/conformance/memory/` (new, proposed) and an entry in the `ADAPTERS` table of `run_python.py` (named in `MG-Z02`); nothing exists yet.

**How.**

1. Read the `MG-Z02` vector format and reuse it as it is: `id`, `area`, `desc`, `input`, `expect`, `source`, `tags`.
2. First cases: a late old fact and a future-tense statement (UB-047), `rdlp-api` against `rdlp-plugin` and an empty title (UB-101), a forged `owner` import (UB-102), a sensitive candidate and a stale-fact badge (UB-048), an unclosed private tag (UB-103).
3. Add the three-turn poisoning case from UB-048.
4. Never edit a vector to make an implementation pass (Appendix A §4, rule 2).

**Done when.** The runner passes the Python build; a deliberately wrong vector fails it; adding a case needs no code change.

**Notes.** A design nobody has run [U]. B07 asked for a sha256 manifest of the vector files in `MG-Z02` (section 6, "Pinned vector files"); the `memory` area uses it too. `MG-Z02` is a plan too, so its runner may not exist yet: check before starting. If Menux starts in Python and moves to Rust later, the same file proves the move.

**Added in B18 (a split by operation and a runtime metric).** Hindsight's system evals have one folder per operation: retain, recall, reflect, consolidation, refresh-pages and knowledge [R file names; MIT, read at `9f471cdb`]. Use the same split for the `memory` area (UB-047's write rules under retain, search under recall). Its fixtures are zipped banks in its own data model and are not portable. Its coding-agent eval measures one number, memory searches per user turn; its README reports 7 searches in 1,360 turns of one developer's transcripts [README, not checked]. For Menux, count memory searches per user turn at run time once UB-047 has a search tool: a memory the agent never reads is not working, whatever the test pack says. Whether M2C's own memory is searched or injected was not checked.

### UB-107: Four read-first checks before borrowing more from the memory repos (S)

> Four ideas were read only in headers or READMEs; read the named files before any becomes a feature.

**Product** Shared · **Source** Graphiti, MemoSync and claude-mem (licences read, see section 7) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [README]

**What.** Four short checks, each ending in one line in Notes: add a feature, or drop it.

**Why.** Each idea looked useful but rests on a header comment or a README, and the rules of this file say not to claim what was not read.

**Where.** As named below.

**How.**

1. MiniMe entity dedup: does `backend/eo/knowledge_graph.py` (`write_node`) or any agent create entity nodes from text? If not, Graphiti's MinHash name dedup (`utils/maintenance/dedup_helpers.py`) does not apply; if yes, add it as a feature.
2. MemoSync stop-and-correct: read `src/server/memory/trace-correction-outbox.ts` and `src/server/enqueue-and-steer.ts` [README only so far]. Does a steering message that contradicts a memory become a UB-048 revision candidate? Compare with UB-037.
3. MemoSync expiry and archive: read `src/server/memory/maintenance.ts` [README only so far]. Can it be done with `invalid_at` (UB-047) and a seven-day restore window?
4. Telemetry: search the guides for what telemetry is planned (`m2c_build_plan.md` says only that metering and telemetry helpers fail open). If anything leaves the device, adopt claude-mem's deny-by-default property whitelist and its separate error-text redaction [R `src/services/telemetry/scrub.ts` and `error-scrub.ts`, headers].

**Done when.** Each of the four has a verdict line in these Notes.

**Notes.** The verdict lines are empty until someone reads the files.

## Batch B09 (2026-11-27): Review of webcmd, crawl4ai, agent-desktop, browser-use and Agent-Reach

*Source:* a review of five reference repos (31 capabilities in the first table; a second pass read the browser-use and Agent-Reach code, which the first pass had reached only by README and file names, and closed the VERIFY FIRST rows), read from source and docs, nothing installed. No repo code was run, with one slip: a command that ran Python with the crawl4ai clone as the working directory made Python start importing that repo's `crawl4ai/types.py`; it stopped on that file's first line (a standard-library import) and left a bytecode cache file in the scratch clone, which was deleted. Made against MiniMe `121e06c`; the rest of this file was written at `cd0bc23`. Reference commits read: webcmd `0493346c`, crawl4ai `4e4bab5d`, agent-desktop `ce2ddf07` (v1.3.1), browser-use `456ff150`, Agent-Reach `8d9ecc1f`. The five licences were read. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[U]` is a design nobody has run, and `[README]` is a README only. **The decision column of the review was empty, so the review's recommendations are applied as the decisions**, as in the earlier review batches. Every new feature is a `candidate`; UB-053 is dropped (its note says why). Change one with `--set-status`.

**Corrections to the review found while writing:** (1) The "block-page detector" row (VERIFY FIRST) is settled: `safe_get` already rejects non-2xx answers (`utils/url_guard.py:582`) and `clip_url` ignores the status it gets back, so only a 200 page that is a bot check or a consent wall slips through [V✓]: UB-110. (2) The browser-use and Agent-Reach rows were README or file-name level in the first pass. After reading the code, the Python REPL, the judge, the telemetry and the capability-probe rows became UB-048 step 9, UB-092 step 8, UB-086 step 8, UB-054 and section 6. (3) browser-use and Agent-Reach are MIT, not "not stated" (section 7). (4) webcmd's README shows two layers, not three: the "compiled workflows" level of the old UB-052 is not something webcmd ships, so UB-052 now says the replay step is this book's own design, borrowed from crawl4ai. (5) agent-desktop 1.3.1 redacts trace files by key name, but the Menux guide (section 34.3) says it does not. That chapter was not edited here; UB-108 holds the exact edits and asks first. (6) `MG-Z04` is the secret-redaction vectors package of Appendix A [V✓]. `m2c/src/m2c/secrets/redact.py` lists Bearer, Basic, Token and Negotiate for `Authorization` but not NTLM [V✓ regex read, not run]: UB-109. (7) The agent-desktop MCP, notification, embedded-guide and macOS-sandbox rows and the webcmd session-lease row were read after the table was written; their results are in UB-108 and section 6.

### UB-108: Correct four places in the Menux guide from the agent-desktop 1.3.1 re-read (XS)

> The guide says agent-desktop traces are not redacted; v1.3.1 redacts by key. Four small edits, worded here, not yet applied.

**Product** Book · **Source** agent-desktop (Apache-2.0, `LICENSE` read at `ce2ddf07`, v1.3.1) [R]; Menux guide sections 20.5, 34.3, 34.4, 34.7 and 37 [V✓] · **Status** candidate · **Depends** — · **Decision** Edit the guide and its page now (needs the by-hand banner recompute of section 3), or wait until the Menux browser is planned? · **Evidence** [R] [V✓]

**What.** Four edits to `data/docs/menux_feature_guide.md` and `doc-menux-feature-guide.html`. (a) Section 34.3, the Traces line says trace and replay files are "not redacted by agent-desktop". v1.3.1 redacts trace fields whose key name matches a list of 20 words (`text`, `value`, `expected`, `name`, `username`, `description`, `label`, `query`, `selector`, `secret`, `token`, `password`, `title`, `url`, `help`, `placeholder`, `subrole`, `dom`, `classes`, `body`), matched on the parts of the key [R `crates/core/src/trace/trace_sanitize.rs:25-52`; whether replay files pass through it was not read]. New wording: it redacts by key name only, so a secret under another key survives, and Menux still redacts before its own audit log. (b) Sections 34.7 and 20.5: on Linux agent-desktop withholds the read of a password-role field, and replaces text it typed with `[withheld]` in its error messages [R `crates/linux/src/actions/write/secure_write.rs`]. Add the second rule to Menux's own errors. Keep the existing warning about GTK4 entries: whether such an entry gets the password role was not checked. (c) Section 34.4, the retry rule: a failed read-only command or an invalid-argument error is settled as `not_delivered`, and a failed mutation stays `unknown`, so a retry is offered only when it is safe [R `src/dispatch/disposition.rs`]. State this rule. (d) Section 37, notifications: dismiss and act need the focus-steal permission, and listing takes the foreground interaction lease when that is allowed [R `crates/core/src/commands/notification_policy.rs`]. A notification is addressed by app and title only [R `crates/ffi/src/types/notification_identity.rs`], so two with the same title cannot be told apart: do not make "dismiss by identity" a low tier [U].

**Why.** A reader who acts on a false line (traces unredacted, or no rule for unknown delivery) designs around the wrong fact. The cost is one small edit.

**Where.** The two files above, and the banner of the page.

**How.**

1. Make the four replacements as exact-match edits in the `.md` and the `.html`, with the same wording, failing when the old text is missing.
2. Recompute the page banner (word count, read time, section count) as section 3 says.
3. Run the site checks, then record in section 7 that agent-desktop was re-read at v1.3.1.

**Done when.** The four places carry the new wording in both files, and `scripts/check_site.py` and the banner test pass.

**Notes.** The guide was written from v1.3.0 [S]. I did not compare 1.3.0 with 1.3.1, so I cannot say when the redaction arrived.

### UB-109: Add webcmd's redaction cases to the MG-Z04 vectors and check an NTLM gap (XS)

> Run seven credential shapes from webcmd's redaction code through `redact.py` and keep them as vectors; NTLM looks uncovered.

**Product** M2C · **Source** webcmd `src/observation/redaction.ts` (Apache-2.0, read at `0493346c`) [R]; `m2c/src/m2c/secrets/redact.py` [V✓]; Appendix A `MG-Z04` · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓]

**What.** webcmd's redaction handles: URL user and password, token-like query parameters, `Authorization` with Bearer, Basic, Negotiate or NTLM, JSON password fields, cookie headers, JWTs, and a depth and size cap on what it walks [R `redaction.ts`, first 60 lines; a code comment says Basic, Negotiate and NTLM once leaked]. `redact.py` lists Bearer, Basic, Token and Negotiate in its `Authorization` rule (lines 320 and 323), and its second rule needs 16 or more token characters straight after the colon, so `Authorization: NTLM <base64>` looks uncovered [V✓ regex read, not run].

**Why.** `MG-Z04` is the vector set the Rust port must never be more permissive than. A shape missing from Python is missing from both.

**Where.** `m2c/tests/secret_handling/` and `m2c/src/m2c/secrets/redact.py`. Build fake secrets at run time from pieces with `secret_fakes.py`, because Gitleaks runs in the pre-commit hook and CI (Appendix A).

**How.**

1. Write one positive vector and one near-miss for each of the seven shapes, assembled at run time.
2. Run them through Python `redact`, and record which fail.
3. For each failure, add a rule and a test in an M2C patch (not here). A fix for NTLM is a one-word change to the scheme list, then a test.

**Done when.** Each shape has a positive and a near-miss vector in the `MG-Z04` set, and the NTLM result is recorded as covered or fixed.

### UB-110: Warn when a clipped page looks like a bot check or a consent wall (S)

> `clip_url` rejects non-2xx answers but saves a 200 page that is only a bot check or consent wall; add a warning the user can see.

**Product** MiniMe · **Source** crawl4ai `crawl4ai/antibot_detector.py` (Apache-2.0 plus an attribution clause; header read at `4e4bab5d`) [R], idea only; MiniMe `backend/agents/web_clipper.py` and `backend/utils/url_guard.py` [V✓ `121e06c`] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓]

**What.** After extraction, check the title and the text for a short length and for common wall phrases, and add a warning to the clip result instead of rejecting it, so a valid short page still works.

**Why.** `safe_get` raises on any status outside 200 to 299 (`url_guard.py:582`), but `clip_url` throws away the status it gets back and only rejects an empty extraction (`web_clipper.py:42, 61-67`). A soft block that answers 200 is clipped and studied as if it were the page [V✓].

**Where.** `backend/agents/web_clipper.py` (the returned `metadata`), the clip route and the clip dialog in the web app (not read).

**How.**

1. Write 10 small fixture pages by hand (bot check, consent wall, login wall, a real short page). Do not scrape real sites.
2. Write `looks_blocked(title, text)` with a short phrase list of your own. Do not copy crawl4ai's patterns: its `LICENSE` adds an attribution clause, and the list is small.
3. Put the result in the artifact `metadata` and show it in the clip result.

**Done when.** The fixtures that are walls give the warning, a normal 150-word page does not, and the clip still saves.

### UB-111: A browser tool returns only what changed, within a budget (M)

> After each browser action return a diff of the page snapshot, capped, with a warning when important content was left out.

**Product** Menux · **Source** webcmd `src/browser/snapshot/diff.ts`, `budget.ts`, `types.ts` (Apache-2.0, read at `0493346c`; headers and types only) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U]

**What.** webcmd's snapshot has modes (its skill names act, tree and read), a budget allocator that warns when critical content was omitted, and a diff of the snapshot after an action [R]. Its files derive from MIT code (libretto, barebrowse) recorded in its `NOTICE`.

**Why.** The browser tool (`MT-W01`) is not built. Without a diff every action returns a whole page, which costs tokens and repeats text that must be treated as untrusted each time.

**Where.** The Menux browser tool (`MT-W01`, not built).

**How.**

1. Read `snapshot/diff.ts`, `budget.ts`, `render.ts` and `types.ts` in full. Only the headers and types were read.
2. Write the output contract: the modes, the cap, the omitted-content warning, and what an empty diff means.
3. Pass snapshot text through the Reader pass (`T11`) as guide section 34.7 requires for desktop snapshots.

**Done when.** A contract page exists, and a test plan says the same page twice gives an empty diff and an omitted-content warning when the cap is hit.

**Notes.** The same TypeScript-or-Rust question as UB-052 applies. If code is copied, keep webcmd's `LICENSE` and `NOTICE`.

### UB-112: Run tools that keep a login with a private home directory (S)

> Give each third-party tool Menux runs its own HOME, so its login is separate from yours; clear it with one command.

**Product** Menux · **Source** Agent-Reach `agent_reach/runtime/sessions.py` and `runtime/run.py` (MIT, read at `8d9ecc1f`) [R]; M2C `secrets/env.py` [V✓] · **Status** candidate · **Depends** — · **Decision** Which tools Menux runs keep a login on disk? If none, drop this · **Evidence** [R] [V✓] [U]

**What.** Agent-Reach starts each upstream CLI with `HOME` and `USERPROFILE` set to a private folder under its own directory, refuses symlinked paths, deletes the folder on logout, and copies an old login in from the real home only when the user asks [R `sessions.py`].

**Why.** A tool that stores a token under `HOME` then keeps it apart from your own files and from other tools. M2C keeps `HOME` on purpose (`KEEP_NAMES` in `env.py`, `C07`) [V✓], so this is for tools Menux runs, not for the M2C shell.

**Where.** The Menux connector host and the vault paths under `~/.menux/` (not built).

**How.**

1. List the external tools Menux will run that keep a login on disk.
2. Give each a directory under `~/.menux/` with mode 0700 that refuses symlinks.
3. Start it with `HOME` and `USERPROFILE` set there and the allowlisted environment; add a command that clears one tool's folder.
4. Never import a login from the real home without a user action.

**Done when.** A tool started this way writes its login only under its own folder, and clearing the folder logs it out.

**Notes.** This is not a sandbox: the same user can still open an absolute path such as `~/.ssh` [U]. Use it beside the sandbox, not instead of it.

## Batch B10 (2026-11-29): Review of UNCUT, OpenHands, zeroshot, Ouroboros and Nightshift

*Source:* a review of five reference repos (39 capabilities), read from source by five review agents with nothing installed or run; the lead reviewer then re-checked part of what they reported (the `[V✓]` tags below), made against MiniMe `121e06c` (2026-11-25) and minime_book `8164dca`; the rest of this file was written at `cd0bc23`. Reference commits: UNCUT `66c0cab`, OpenHands `6deb332`, zeroshot `614a636`, Ouroboros `7c8fc5c`, Nightshift `9f23bca`. The five licences were read again when this batch was written. In this batch `[R]` is a reading of those repos by a review agent that was not repeated, `[V✓]` is a check made by the person writing this batch, in MiniMe `121e06c` or in the cloned reference repo, `[README]` is a fact from a README or doc page only, `[S]` is carried from the review without being read again, and `[U]` is a design idea nobody has run. **The decision column of the review was empty, so its recommendations were taken as the decisions**, as in B03 and B04: **ADD** and **UPGRADE** became new features (UB-113 to UB-116), **VERIFY FIRST** items that need a small check of your own code became UB-117 and UB-118, two Menux ideas became UB-119 and UB-120, **EXTEND** items were written into the entries that exist (edited in place, so they are not repeated here: UB-028, UB-037, UB-042, UB-043, UB-044, UB-046, UB-048, UB-064, UB-086) or into section 6 as notes for the chapter work packages they belong to (`L04`, `Q09`, `C19`, `L07`), and **IDEA ONLY** and **SKIP** items are rows of section 6. Other chapters were not edited. **This batch was re-based:** batches B05 to B09 (other reviews) were added to the file while this review ran, so the batch is B10 and its features start at UB-113; it was checked against their entries for overlap (UB-092 and UB-095 are the nearest, and are linked from UB-113 and the `L07` row; B09 already extended UB-048, UB-086 and UB-092, and this batch adds to those notes without replacing them).

**Corrections found while writing:** (1) zeroshot's licence was recorded as "not stated"; it is MIT (root and three nested files). (2) zeroshot's HEAD is a full Rust rewrite, so UB-043 was re-checked against the new code. (3) UB-044 credited Ouroboros and Nightshift for plan mode and a spec interview, and neither has them. (4) UB-042 cited OpenHands, but the OpenHands checkout is only its frontend and shows no goal re-injection. (5) The review listed "a distinct exit code for a step limit" as a gap to verify. Checked: headless mode **does** stop on a step limit, but it reports that stop as "quota exhausted" (UB-118). (6) The review said Ouroboros's reserve-before-send "prevents overshoot"; only the reservation was read, so that is an inference (UB-114). (7) Nightshift's own security audit says its sandbox and audit log exist; they are never called at runtime. **Not read:** the OpenHands agent SDK and its judge and risk analysers; zeroshot's script-node and active-memory code; the bodies of its subreaper files (UB-117).

### UB-113: Let the agent ask for a secret without the model ever seeing it (S)

> The agent requests a named credential; the person types it into a local prompt or form; the model learns only saved, not saved or error.

**Product** Shared · **Source** OpenHands `src/api/request-secret-client-tool.ts` and `src/services/secret-request.ts` (MIT, read at `6deb332`) [R], Ouroboros `ouroboros/tools/secret_hitl.py` (MIT, read at `7c8fc5c`) [R] · **Status** candidate · **Depends** — · **Decision** Where a saved secret lives (the device, the M2C store or the MiniMe account) and who types it when a Menux run is unattended · **Evidence** [R] [V✓] [U]

**What.** A tool `request_secret(name, reason)`. It takes a name and a reason and never a value. The person enters the value in a prompt the model cannot read, and the value goes to the secret store. The model gets one word back. In OpenHands the saved value is then available to commands as `$NAME`, and the tool text forbids the agent from echoing a value or asking the person to paste one in chat [R]. In Ouroboros the owner types into a protected browser form, the model sees an event with field ids only, and which setting a field writes comes from the reviewed skill's declaration and not from the request [R].

**Why.** Today a credential reaches a run by being pasted into chat, where the server and the model both see it, or by an environment variable set before the run. `m2c/src/m2c/secrets/` holds `env.py` (what commands inherit) and `redact.py`, and no code that asks for a secret [V✓ listing]. No entry in the Menux guide, the M2C build plan or this register describes an ask flow [V✓ grep]. An unattended Menux run that needs a token halfway through has nobody to paste it.

**Where.** A new tool next to `m2c/src/m2c/tools/` (`files.py`, `paths.py`, `search.py`, `shell.py`) [V✓]; the prompt in `m2c/src/m2c/tui/` beside `approval.py` and `grant.py` [V✓]; `m2c/src/m2c/secrets/redact.py` and the named-grant layer of `secrets/env.py` [V✓ docstring]; the tool schema in `protocol/v1/`; for the web a form in `frontend/app` (not read); for Menux the owner inbox of section 10 of the Menux guide.

**How.**

1. Settle the decision above.
2. Define the tool with a name and a reason and **no value field**. Show the reason to the person word for word.
3. Put the prompt in the client UI only. The value is not echoed, not written to the event log and not carried in any `usage` or run event.
4. On save, make the value masked in later tool output and in text sent to the server [U]. Check whether `redact.py` can take an exact value; it works by patterns today [V✓ listing], so this may need a small addition.
5. Return only `saved`, `not_saved` or `error` to the model (framed with UB-087 once it exists).
6. Make a saved secret visible to commands only through the named-grant layer of `secrets/env.py`, meaning a name the person approved for this project [V✓ docstring, layer 5] [U]. If UB-092 (credentials the model can use but never see) is built, the saved secret becomes a binding there instead.
7. For unattended Menux runs [U]: the run pauses in a "waiting for secret" state, the owner notification says only that a secret is needed (as approvals do, section 10), the run expires if nobody answers, and it never continues without the value or takes it from a chat reply.

**Done when.** A fake-model test where the model asks for `GITHUB_TOKEN`: the tool result holds only a status word, and the value appears in no stored event, log line or later model request (checked byte for byte, as in the `Q09` case in section 6). A declined prompt gives `not_saved`. A saved value is masked in a later `echo` of it. An unattended run with no answer expires and does not continue.

**Notes.** Both sources were read, not run. OpenHands's form is TypeScript and Ouroboros's is a Python web UI, so take the contract (name and reason in, one word out) and not the code. OpenHands's version is the simpler; keep Ouroboros's rule, that the destination of a secret comes from a reviewed declaration, for the day skills (UB-064) need credentials. UB-092 covers *using* a stored credential without the model seeing it; this entry covers *getting it in*. They compose: the `saved` result here creates the binding that UB-092 consumes.

### UB-114: Reserve the cost before each model call and never record an unknown cost as zero (M)

> Hold a worst-case reservation before the call, settle it after, and mark a cost that could not be measured as unknown, not free.

**Product** Shared · **Source** Ouroboros `ouroboros/usage_accounting.py` (`reserve_attempt`, line 673), `budget_pause.py` and `cost_projection.py` (MIT, read at `7c8fc5c`) [R] · **Status** candidate · **Depends** — · **Decision** How to price the worst case: reserve the call's full output cap, or a smaller estimate and accept a small overshoot · **Evidence** [R] [V✓] [U]

**What.** `RunMetering.before_call` checks the pool and the run ceiling, and `after_call` writes the real cost afterwards [V✓ `backend/codeagent/metering.py`]. Nothing is held in between. Ouroboros writes a "reserved" row atomically before every send, checking global, root and group limits, and keeps an unknown cost as null and never as zero [R].

**Why.** Two things in the code today. First, two runs of one user that check at the same moment both see the same remaining pool [U, from reading the two methods]. Second, a call whose usage was not reported is counted as 0 credits ("nothing was measured, so nothing is charged"), and so is a call that could not be priced ("could not price a call, charging 0") [V✓ `metering.py` `after_call`]. An unknown spend is recorded as free, which works against the 45% cost target of UB-009.

**Where.** `backend/codeagent/metering.py` (`before_call`, `after_call`), `backend/eo/usage_ledger.py` (`check` at line 228, `record_call` at line 137) [V✓] and the table behind it, plus a migration; `backend/codeagent/run_manager.py` for pause and resume.

**How.**

1. Read `usage_ledger.check` and the commit path, then choose the reservation shape: a row keyed by run and call, with an amount, a status (`reserved`, `settled`, `released`, `unknown`) and a time to live.
2. In `before_call`, insert the reservation in the same transaction as the pool check, so the check counts other runs' open reservations.
3. In `after_call`, settle it: replace the reservation with the real charge. If usage was not reported or pricing failed, mark the row `unknown` and keep its reserved amount counted until a job or a person resolves it [U].
4. Expire stale reservations (a crashed run) after the time to live and log each expiry.
5. The ledger itself being unreachable keeps today's fail-open rule [V✓ `_pool` docstring]; write down whether reservations change that.
6. When a run pauses on budget, keep which tool calls had finished so a resume does not replay them. Ouroboros does this with a checkpoint [R]; first read what `run_manager.py` keeps today [U].

**Done when.** Two simultaneous runs near the pool limit: the second is refused or paused, not both let through. A call with no reported usage leaves an `unknown` row and not zero credits. A crashed run's reservation is released after the time to live. The existing metering tests pass.

**Notes.** A design idea nobody has run. Ouroboros's accounting is a large module tied to its own tables, so write this fresh. UB-009 and UB-086 both rely on an accurate pool, so build this first if both are accepted.

**Added in B18 (a cross-check: five states).** OpenMontage's cost tracker marks each paid call `estimated`, `reserved`, `completed`, `failed` or `refunded`: it reserves before the call, reconciles the real cost after and refunds a failed call [R `tools/cost_tracker.py`, `EntryStatus`; AGPL-3.0, read at `2e003e65`, ideas only]. That is the shape proposed here, with `refunded` where this entry says `released`. It supports the design and adds nothing to build.

### UB-115: Tell the model when a tool argument was ignored or refused (S)

> Echo an ignored optional argument in the tool result; refuse a bad value once, naming the field, the value and the repair.

**Product** Shared · **Source** Ouroboros `ouroboros/tools/arg_feedback.py` (MIT, read at `7c8fc5c`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** Two small rules for tool results. If a call carries an optional argument the tool did not use, add one line to the result that names it. If a value cannot be served, refuse it once with a typed message that names the field, the value and how to fix it. Ouroboros also writes into each tool's schema description when to choose that tool [R].

**Why.** A model that passes an unused or wrong argument gets a normal-looking result and carries on believing it worked. A search of `backend/codeagent` for unknown or ignored arguments finds only the broker's counters for duplicate and late results, nothing about arguments [V✓ grep]. The executors in `m2c/src/m2c/tools/` were not read for this.

**Where.** `m2c/src/m2c/tools/files.py`, `search.py` and `shell.py` (the executors), `backend/codeagent/broker.py` (where results come back), the tool schemas in `protocol/v1/`.

**How.**

1. Read how each executor treats an argument it does not use: reject it or ignore it.
2. Add one shared function that compares the arguments given with the arguments used and returns the note.
3. Define the refusal shape: field, value (shortened and redacted), repair. A value that matches a secret pattern is masked with the existing redactor.
4. Write the tool descriptions so each says when to choose it.
5. Add table tests.

**Done when.** A fake call with an extra optional field gets a one-line note naming it. A bad value is refused once with all three parts. A value that looks like a secret is shown masked. The same call, corrected, is not blocked.

**Notes.** Cheap and independent of UB-033. Ouroboros also loads unpinned MCP tool schemas on demand [R], which is the idea of UB-033 and is not repeated here. The main risk is that an echoed value leaks something; hence the redaction in step 3.

### UB-116: Browser tests of the web app against a scripted fake model (M)

> Run the real stack against a scripted fake model and drive it with Playwright: a safety net for UB-001, no credentials needed.

**Product** MiniMe · **Source** OpenHands `playwright.mock-llm.config.ts` and its mock-LLM specs (MIT, read at `6deb332`) [R]; the shared script format is my idea · **Status** candidate · **Depends** — · **Decision** Whether a Playwright dev dependency is accepted in `frontend/`, or the web app keeps only `node --test` · **Evidence** [R] [V✓] [U]

**What.** A test setup where the real backend and frontend start, but the model provider is replaced by a scripted fake that returns a canned reply or tool call for each prompt. A browser test then logs in as a test user, runs a flow and asserts on the page. OpenHands does this, with a second server in auth-required mode for the login tests [R].

**Why.** `frontend/package.json` has `node --test "app/**/*.test.mjs"` and no browser test tool [V✓]; the `frontend-test` job of `.github/workflows/ci.yml` runs those unit tests [V✓]. UB-001 moves Next.js 14 to 16 with React 19. Tests of helper functions cannot say whether the pages still work after that move.

**Where.** `frontend/package.json`, a new `frontend/e2e/`, `.github/workflows/ci.yml`, `docker-compose.dev.yml`, and `backend/evals/promptfoo/` for the fake-model idea. Where the backend chooses a model provider was not read.

**How.**

1. Find how the backend picks a provider and add a test-only provider that replays a script. It must be unreachable in production: guard it with a flag, and add a test that fails if the flag is on in the production image [U].
2. Write the script format once, a small JSON file: "when the prompt contains X, reply Y or call tool Z". Reuse it for the M2C headless tests and for the blocking promptfoo gate of UB-013, so the repo has one fake-model format and not three [U].
3. Write five smoke tests: log in, create a notebook, chat, upload a small PDF, sign out.
4. Run them in CI on pull requests.
5. Land them **before** UB-001 and keep them green across it.

**Done when.** The tests pass on current main, and a deliberately broken page makes one fail. No test needs an API key or the network.

**Notes.** A test-only provider is attack surface, hence the guard and the test in step 1. OpenHands also runs Stryker mutation tests on changed files only [R]; that is a later idea and not part of this entry.

### UB-117: Check whether a detached grandchild survives M2C's command kill (S)

> Test whether a command that double-forks escapes the process-group kill in tools/shell.py; if it does, add subreaper-style cleanup.

**Product** M2C · **Source** zeroshot `zeroshot/src/execution/process/platform_unix.rs` and `tree_supervisor.rs` (MIT, `614a636`; search hits and docs only, bodies not read) [README], M2C code [V✓] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [README] [U]

**What.** zeroshot's docs say every local command runs under a supervisor that reaps all descendants, even after `setsid` or a double fork, and keeps the workspace locked until they are gone [README `docs/reference/execution.md`]. Its two process files contain `SUBREAPER` [V✓ grep]. M2C starts a shell in a new session and kills the process group [V✓ `m2c/src/m2c/tools/shell.py` lines 744, 792 and 872]. A grandchild that calls `setsid` leaves that group [GK].

**Why.** A run that leaves a background process behind (a dev server, a watcher) keeps writing to the project or holding a port after the run is cancelled. No `prctl` or subreaper code exists in `m2c/src` or `backend` [V✓ grep].

**Where.** `m2c/src/m2c/tools/shell.py`, `m2c/src/m2c/sandbox/` (inside bubblewrap a PID namespace may already kill every process when the namespace's first process exits: check), and the tests of the shell tool.

**How.**

1. Read the bodies of the two zeroshot files and note how they set the subreaper and walk the children.
2. Write the test first: a command that runs `setsid sleep 300 &` and exits; after the run is cancelled, is the `sleep` still alive? Run it with and without bubblewrap.
3. If it survives: set `PR_SET_CHILD_SUBREAPER` on the shell's wrapper through `ctypes` (standard library only) and walk `/proc` for descendants at cancel, then kill them [U]. Linux only, and a no-op elsewhere.
4. If bubblewrap's PID namespace already cleans up, write that down and stop: only the no-sandbox path needs a fix.

**Done when.** The test exists and its result is written down. If the grandchild survived, the test passes after the fix on Linux.

**Notes.** Do not copy zeroshot's Rust; it is a design reference. Linux only; the Windows dev machine skips the test.

### UB-118: Report step-limit and repeated-failure stops in headless mode as what they are (XS)

> Headless maps every paused_budget stop to exit 4 "quota exhausted"; use the reason field to tell a step limit from an empty pool.

**Product** M2C · **Source** my idea, from a reading of M2C [V✓] and of UNCUT, which gives a truncated reply exit 3 and a step limit exit 4 (`cmd/uncut/main.go`, MIT, read at `66c0cab`) [R] · **Status** candidate · **Depends** — · **Decision** Whether to add new exit codes (for example 6 for a step or tool-call limit and 7 for a loop that stopped on repeated failures) or keep 4 and 1 and fix only the JSON code and the text · **Evidence** [V✓] [R]

**What.** In `m2c/src/m2c/headless.py`, the state `paused_budget` always ends the run with exit 4 and the text for `quota_exhausted`, and `paused_error` always ends it with exit 1 and the text for `provider_unavailable` (lines 601 to 604) [V✓]. But the server loop uses `paused_budget` for `step_limit` and `tool_call_budget` as well, and `paused_error` for `repeated_identical_failure`, `repeated_failures`, `model_call_failed` and `internal` [V✓ `backend/codeagent/loop.py`, docstring "HOW A TURN ENDS"]. The `state_changed` event already has an optional `reason` field [V✓ `protocol/v1/run_event.json`]. Whether the server fills it for these stops was not read.

**Why.** A script that sees exit 4 tells the person the credits are used up when the agent only hit its limit of 60 model calls in a turn [V✓ `backend/codeagent/loop.py` line 309, design note 6.3], and a stuck loop is reported as "provider unavailable". A CI job may also retry on the wrong signal.

**Where.** `m2c/src/m2c/headless.py` (`EXIT_CODES_HELP` at line 162, the state handler near line 596, `exit_code_for_error` at line 218); `backend/codeagent/run_manager.py` where `state_changed` is sent (not read); the protocol README.

**How.**

1. Read where the server sends `state_changed` and whether it sets `reason` for each stop.
2. Carry the reason into the headless JSON (`error.code` such as `step_limit`, `tool_call_budget`, `repeated_failure`) and into the text, whatever the exit code decision is.
3. Settle the decision above. Keep 4 for a truly empty pool in any case.
4. Add rows to the table test that already fails when the protocol gains an error code.
5. Check the other case UNCUT guards against: headless treats a `text_done` whose `stop_reason` is not `tool_use` as success (header of `headless.py`) [V✓], so a final reply cut off at the model's output limit may exit 0. Write the test first.

**Done when.** A fake run that hits the step limit ends with the step-limit code and text, not "quota exhausted". A fake run whose last reply stops at the output limit does not exit 0 silently. A run with an empty pool still exits 4.

**Notes.** Changing exit codes is visible to anyone scripting `m2c -p`, hence the decision. The figure of 60 model calls is the loop's default, not a measured value.

### UB-119: Keep part of the shared pool free for interactive use when Menux runs (S)

> Automations stop at the pool minus a reserve, so unattended runs cannot starve chat; Nightshift's allowance formula is the model.

**Product** Menux · **Source** Nightshift `internal/budget/budget.go` and `internal/trends/analyzer.go` (MIT, read at `9f23bca`) [R], Menux feature guide sections 12.1 and 12.2 · **Status** candidate · **Depends** — · **Decision** The reserve share (Nightshift's README default is to use at most 75%; the right figure for MiniMe is yours), and whether the rule lives on the server, where the ledger knows each surface, or only on the device · **Evidence** [R] [V✓] [U]

**What.** A reserve: Menux runs may use the pool only down to a reserved share that stays free for chat and M2C. Nightshift's allowance is the budget per day (the weekly budget over 7, or what is left over the days left) times a maximum percentage, minus a reserve percentage, minus the predicted use by the human that day, taken from hourly averages over a lookback of 14 days [R]. For MiniMe the reserve is the simple part; the daytime prediction is optional [U].

**Why.** Section 12.1 of the Menux guide says automations and chat share one pool, and 12.2 caps each automation per run, per day and per month, but nothing protects the pool as a whole: the guide has no "reserve" or "headroom" [V✓ grep]. A busy automation week could leave nothing for chat. Nightshift does not enforce its own budget: its orchestrator stores a budget option and never reads it, so the budget only filters which tasks start [V✓ `internal/orchestrator/orchestrator.go` line 137]. Take the formula, not the enforcement.

**Where.** Menux guide 12.2 (the chapter was not edited); `backend/eo/usage_ledger.py` `check(user_id, estimate)` (line 228) and the metering commit, which already passes a `surface` with each charge [V✓], so a check could be made per surface [U]. No Menux code exists yet.

**How.**

1. Settle the decision above.
2. Add a `reserve` field to the budget spec: a share of the pool, per user.
3. In the server check, refuse a Menux surface when the remaining pool minus the call's estimate is below the reserve. Chat and M2C are not refused until the pool is empty.
4. Give the refusal its own reason (`reserve_protected`), so the run is skipped with a visible reason (UB-120) and does not fail.
5. Optionally add the predicted daytime use [U].

**Done when.** With the pool just above the reserve, one Menux run is allowed and the next is skipped with `reserve_protected`, while chat still works down to zero.

**Notes.** A design idea nobody has run. Nightshift's quota calibration (inferring a cap by screen-scraping a vendor CLI) was read and not taken (section 6).

### UB-120: Show why a Menux run will not happen, and what runs next, before it runs (S)

> Add skip reasons and a next-N-runs preview to the dry run, and test quiet hours that wrap past midnight.

**Product** Menux · **Source** Nightshift `cmd/nightshift/commands/run.go` (`buildPreflight`), `preview.go` and `internal/scheduler/scheduler.go` (`Window.Contains`, `NextRuns`) (MIT, read at `9f23bca`) [R], Menux feature guide 4.4 and 5.2 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** Three additions. First, a list of what **will not run and why** (disabled, paused, inside quiet hours, over budget, already running, missing permission); Nightshift prints per-project skip reasons such as "already processed today" [R]. Second, a preview of the next N scheduled runs with the exact prompt each would send; Nightshift's `preview` renders the prompts and can write them to files [R]. Third, tests for a quiet-hours window that wraps midnight (22:00 to 06:00) and for days with a daylight-saving change; Nightshift's `Window.Contains` supports a wrapping window with a time zone [R].

**Why.** The dry-run report of section 4.4 lists reads, writes, approvals, tiers, estimated usage and blocked permissions, but no skipped runs and no preview of future runs [V✓ read]. Section 5.2 lists time zones and daylight saving but not how a window that wraps midnight behaves; quiet hours appear in the spec fields and in the run-orchestration steps (`menux_feature_guide.md` lines 249 and 515) [V✓]. An unattended product loses trust fast when a run silently does not happen.

**Where.** Menux guide 4.4, 5.2 and 7.2 step 2 (the chapters were not edited). No Menux code exists yet.

**How.**

1. Write the skip-reason list once and use it both in the scheduler's decision and in the report.
2. Add the skipped list and the next-N preview to the dry-run report spec.
3. Write a table test for the window: 22:00 to 06:00 at 23:30, 05:59, 06:00 and 12:00; across a daylight-saving change; and a window whose start equals its end.
4. Take the budget reason from UB-119.

**Done when.** For a paused automation, one inside quiet hours and one over budget, the report names each reason. The preview of the next three runs matches what the scheduler later does. The window table passes.

**Notes.** Nightshift has no missed-run handling [R], so section 5.3 of the Menux guide is ahead of it. One maintainer, and the last commit is from 2026-08-19.

## Batch B11 (2026-11-29): Review of blender-skills, hyperresearch, OpenMAIC and ponytail

*Source:* a review of four repos (21 capability rows in a first pass that stayed at README level for OpenMAIC and ponytail, and a second pass that read OpenMAIC's generation run, undo, export, PBL v3 and mention picker, and ponytail's skills, benchmark harness and hooks), read from source with nothing installed or run, made against MiniMe `121e06c`; the rest of this file was written at `cd0bc23`. Reference commits read: blender-skills `904f095d`, hyperresearch `8f192b88`, OpenMAIC `7df05ba9`, ponytail `ebd8654c`. The four licences were read. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[U]` is a design nobody has run, and `[README]` is a README only. **The decision column of the review was empty, so the review's recommendations are applied as the decisions**, as in the earlier review batches. Every new feature is a `candidate`; nothing is accepted. Two old features changed status because the code showed that their premise was wrong: UB-055 is dropped and UB-059 is parked. Change one with `--set-status`.

**Corrections to the review found while writing:** (1) The first pass described ponytail as a skills-vetting method. It is a prompt for coding agents with review, audit and debt commands, a cost and test status band, and a benchmark harness. UB-064 only borrows its with-and-without method, which is now `[R]` and no longer `[README]`; the other uses are UB-031, UB-045, UB-093 and UB-125. (2) Section 7 said OpenMAIC is "MIT (since June 2026)". That is true at HEAD, but two facts were missing: it was AGPL-3.0 from 2026-03-13 to 2026-06-17 and was relicensed by one maintainer commit with no contributor agreement found, and it bundles an LGPL-3.0 package (`packages/mathml2omml`) that its PPTX maths export imports. Section 7 now says so, and the recipe in section 3 has one new sentence so a root `LICENSE` read is never the only check. (3) UB-059 assumed MiniMe cannot select an element and ask about it. The build workbench already does (step W6.5), and MiniMe has no slide renderer for it to apply to. (4) UB-061 assumed MiniMe has no PowerPoint export. It has (`SUPPORTED_FORMATS` in `agents/exporter.py`); only a standalone HTML file is missing. (5) UB-058 is larger than the entry said: OpenMAIC's project mode runs learner code in a hosted sandbox and ships only hand-made projects. (6) UB-063 can be mostly closed now: three of its advisory classes are covered or not applicable in MiniMe. (7) hyperresearch's retraction flag and open-access recovery were README claims in the first pass; both are now read in code and became UB-123 and UB-122.

**Not read or not verified:** the three OpenMAIC advisory pages could not be fetched, so their classes are README level; OpenMAIC's video export, whiteboard, multi-agent classroom, speech, interactive simulations, `eval/`, `render-service/` and `skills/` were not read; of blender-skills' 94 skills I read five and two references; hyperresearch's pipeline prompts other than the cite-check step, its provider code and its cost were not read or measured; ponytail's hooks were scanned only for network calls. **Decision needed from you:** whether to copy any OpenMAIC code at all. Its relicence from AGPL-3.0 to MIT was done by one commit and the repo shows no contributor agreement; ask a lawyer before copying more than a snippet, or keep to ideas as this batch does.

### UB-121: Deterministic quote and number checks on source-grounded text (S)

> Before any model-based check, compare quoted spans and figures in generated text with the source text. No model call.

**Product** MiniMe · **Source** hyperresearch `src/hyperresearch/cli/lint.py`, rules `quote-integrity` and `numeric-consistency` (MIT, read at `8f192b88`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** A pure function `check_grounding(text, source_text)` in a new `backend/agents/grounding_check.py`. Quote check: every quoted span of five or more words must appear in the source after case and whitespace are normalised; an unmatched span is an error and the nearest source text is shown. Number check: every figure in the text must appear in the source; an unmatched figure is a warning. hyperresearch does both without a model call [R `_check_quote_integrity`, `_check_numeric_consistency`].

**Why.** `agents/topic_note_writer.py` relies on prompt lines ("never invent content", "don't write what the excerpts didn't support") and checks nothing after the model answers [V✓]. The writer already builds the source excerpt (`_excerpt_for_topic`), so a check costs a few string operations.

**Where.** New `backend/agents/grounding_check.py`; called in `backend/agents/topic_note_writer.py` before the note candidate is proposed, and later by UB-056 as its first stage.

**How.**

1. Port the two rules as pure functions over strings. hyperresearch matches quotes through its SQLite full-text index; MiniMe only needs a normalised substring test over the excerpt, so do not copy the index code [R].
2. Check figures against the **cited source's own text**. hyperresearch checks them against the whole evidence pool, so a figure that appears in an unrelated source passes [R `_check_numeric_consistency`]; this is the improvement.
3. Return flags on the note candidate and show them in the review step that already exists. Do not reject: a model may round a figure on purpose, so the user decides [U].
4. Fixtures: a note that invents a figure, a note that changes one word of a quote, and a clean note.

**Done when.** The three fixtures give the expected flags by deterministic asserts, and the false-flag rate on 20 real note candidates is written down.

**Notes.** MIT: copy with the notice kept, or rewrite (about 50 lines). Number matching has traps: thousands separators, "3.5 million" against "3,500,000", percent against fraction. Start strict and widen only after reading the false flags [U]. The quote check only bites where an output quotes its source; whether MiniMe notes do is open, and the number check is the part that always applies.

**Added in B21: rules from Mika's runtime check.** Mika runs a verifier model first and then a rule that uses no model (`core/src/main/kotlin/com/wangzan101/mika/core/safety/verify/Grounding.kt`, 533 lines, Apache-2.0, read at `30bbf84d`) [R]. Its details answer questions this entry leaves open. What must be present in the evidence: every quoted passage; every number that carries a unit, currency, percent sign or magnitude; every decimal; every integer of three or more digits; and every date or time. Small bare integers are not required. Both sides are normalised first (NFKC, zero-width characters, thousands separators, footnote markers, punctuation and spacing), and the comparison is line by line, never across lines. Magnitude words are scaled (it handles 万 and 亿), which is the "3.5 million" trap named in the notes above. A number the answer derives itself (an explicit sum written in the answer whose parts are in the evidence, or a rounding the answer marks as approximate) is accepted. The check proves only that the text is there, not that it belongs to the claim; that stays the model's job in UB-056. Take the number classes and the derived-number rule into step 2 of How. Mika's patterns are tuned for Chinese text plus common Latin units, so port the rules, not the code [U]. Add to Done when: a figure changed from 12% to 21%, an invented quote and a shifted date are each flagged.

### UB-122: Open-access full text for scholarly results (M)

> When a paper has a legal open-access copy, fetch its text instead of storing only the abstract.

**Product** MiniMe · **Source** hyperresearch `src/hyperresearch/core/oa.py` and `tests/test_core/test_oa_*.py` (MIT, read at `8f192b88`) [R] · **Status** candidate · **Depends** UB-007 · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** For each result with a DOI, look for a legal copy in three places in order: Europe PMC (biomedical, no key), Unpaywall (needs a contact email) and CORE (needs an API key). hyperresearch skips a route when its credential is missing [R `oa.py` docstring]. Convert the best copy to text, record its version (submitted, accepted or published), and tell the reader to check quotes against the published version [R].

**Why.** `agents/academic_search.py` stores `abstract or title` as the node content (line 250) and never follows an open-access link [V✓]. Notes and answers built on an abstract cannot be grounded in the paper, which also limits UB-121 and UB-056.

**Where.** `backend/agents/academic_search.py` (the node content and the `_search_*` functions), a new `backend/agents/oa_resolver.py`, `backend/utils/url_guard.py` for every fetch, `backend/agents/pdf_ingestor.py` for PDF copies.

**How.**

1. Start with Europe PMC only: no key, no email, structured full text that hyperresearch turns into Markdown (`jats_to_markdown`) [R].
2. Send every fetch through `url_guard` (SX-05). An open-access URL comes from a third-party API, so it is user-influenced input (UB-007). Cap size and time per paper.
3. Add Unpaywall (a real contact email in settings, never a placeholder) and CORE (a key) only if step 1 leaves too many misses.
4. Count full-text fetches in the ingest quotas (UB-008, UB-009): a paper is far larger than an abstract.
5. Store the text under the existing retention rules (the same "no content at rest" check as UB-057).

**Done when.** Five known open-access DOIs return text with a version label; a paywalled DOI returns the abstract with a clear "abstract only" flag; a URL that points to a private address is refused by a test.

**Notes.** MIT. hyperresearch has its own SSRF helper with a documented DNS-rebinding window, so do not copy `web/safe_http.py` (section 6). The size estimate assumes Europe PMC first; the other two routes add API terms to read.

### UB-123: A retraction flag on scholarly results (S)

> Carry OpenAlex's retraction flag with each paper and warn before a retracted paper is used as a source.

**Product** MiniMe · **Source** hyperresearch `src/hyperresearch/core/scholar.py` (MIT, read at `8f192b88`) [R], academic-research-skills `scripts/retraction_status.py` (CC BY-NC 4.0, read at `2788be4`: idea only), OpenAlex Work object page [W] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U] [W]

**What.** `_search_openalex` in `agents/academic_search.py` receives the whole work record but builds its result without `is_retracted` (lines 168 to 186) [V✓]. Keep the value, store it on the node, and show a visible warning.

**Why.** A retracted paper should not be cited quietly. Semantic Scholar has no retraction flag (hyperresearch sets it to `None` for that provider), so OpenAlex is the only source for it in this stack [R `scholar.py`].

**Where.** `backend/agents/academic_search.py`, the node metadata it writes, and the node and report views.

**How.**

1. Add `is_retracted` to the OpenAlex result and keep `None` for the other three providers. hyperresearch asks for the field explicitly (`select=cited_by_count,primary_location,is_retracted`), so it exists; check that MiniMe's plain `search` call returns it, and add `select` if it does not [R] [U].
2. Merge rule from hyperresearch: an unknown value (an error, a timeout, a provider without the flag) never clears a known `True` [R `scholar.py`, comment near line 452].
3. Show a warning chip on the node and in any report that cites it. Do not hide the paper.
4. Test the merge rule and the chip.

**Done when.** A fixture work with `is_retracted: true` shows the warning, and a later failed lookup keeps it.

**Notes.** Size S rather than XS because of the chip and the report text. Only the lookup code and its merge comment were read, not the rest of `scholar.py`.

**Added in B15 (merge points, lookup and wording).** (a) Two more places must carry the value: the merge loop of `academic_search.py` fills only the abstract, citation count and citations, and `papers_out` lists its keys one by one [V✓]. (b) OpenAlex says the flag comes from the Retraction Watch data [W https://docs.openalex.org/api-entities/works/work-object]. A 2024 preprint reported works wrongly marked by it (arXiv 2403.13339) [W, search summary only], so word the warning as "OpenAlex marks this as retracted: check before citing" and never drop a paper. (c) For a paper with a DOI that the OpenAlex search did not return, look it up by DOI in the same pass as UB-130 [U: read the filter syntax first]. When the lookup was not made or failed, show "not checked", never "not retracted". (d) The current request sends no API key and a failure is only printed [V✓]; OpenAlex says basic use needs none but has a daily budget that a free key raises [W https://help.openalex.org/api/]. Add to the done-when: a merge in either order keeps the warning, and a paper that was never looked up reads "not checked". The idea of a separate not-checked state is from a non-commercial source: write it fresh.

### UB-124: A static test that no iframe combines allow-scripts with allow-same-origin (XS)

> A source-scanning test fails the build if an iframe gets both allow-scripts and allow-same-origin, with one named exception.

**Product** MiniMe · **Source** OpenMAIC `tests/security/iframe-sandbox.test.ts` (MIT at HEAD, read at `7df05ba9`) [R], my idea for steps 3 and 4 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** OpenMAIC's test reads the source files that render iframes, extracts every `sandbox="..."` value, and fails if one has both `allow-scripts` and `allow-same-origin`: together they let a same-origin framed page remove its own sandbox [R].

**Why.** MiniMe renders model-written code in `srcDoc` iframes with `sandbox="allow-scripts"` only (`PreviewPane.jsx` line 392, `ArtifactRenderer.jsx` line 309) [V✓]. `UrlPreview.jsx` line 328 uses five tokens, including both, on purpose: its header explains that the framed page is a loopback dev server and never MiniMe's own origin, enforced by `normalizePreviewUrl` [V✓]. No test guards either rule: no existing test mentions the tokens [V✓].

**Where.** A new test under `frontend/app/` (the `test` script is `node --test "app/**/*.test.mjs"` [V✓]), for example `frontend/app/lib/preview/iframeSandbox.test.mjs`.

**How.**

1. Read the three component files as text and extract their sandbox strings.
2. Assert that `PreviewPane.jsx` and `ArtifactRenderer.jsx` never combine the two tokens.
3. Allow `UrlPreview.jsx` as the single exception, and assert in the same test that it still calls `normalizePreviewUrl` before it sets `src`. The exception is safe only while that guard exists [U].
4. Fail when a new `<iframe` appears anywhere in `frontend/app/` that the test does not list, so every new iframe forces a decision. A text scan cannot see a sandbox string built at run time; this rule covers that gap [U].

**Done when.** The test passes now, and adding `allow-same-origin` to `PreviewPane.jsx` makes it fail.

**Notes.** MIT, and the idea is small enough to write fresh. This also closes the first row of UB-063.

### UB-125: Test a "smallest complete change" prompt rule on M2C before adopting it (S)

> Two pieces of prompt text from ponytail, kept only if your own paired eval shows a gain.

**Product** M2C · **Source** ponytail `skills/ponytail/SKILL.md` and `benchmarks/` (MIT, read at `ebd8654c`) [R], my idea for the gate · **Status** candidate · **Depends** UB-031, UB-093 · **Decision** none · **Evidence** [R] [U]

**What.** ponytail is a 52-line prompt for coding agents. The parts worth a trial: (a) a ladder before writing code: does it need to exist, is it already in the codebase, does the standard library or platform do it, is a dependency already installed; (b) a never-cut list: validation at trust boundaries, error handling that prevents data loss, security, accessibility; (c) every reply ends with one or two lines on what was skipped or not checked, and any risk [R].

**Why.** The author reports less code (-53%), cost (-26%) and time (-41%) against the same agent without the prompt on 39 tasks, five runs each [R `benchmarks/README.md`]. Those are the author's own numbers on one model family. The same file shows the author withdrawing an earlier single-shot figure (80 to 94% less code) as overstated after an issue pointed it out [R]. Treat every number as a lead and measure on your own tasks.

**Where.** The M2C system prompt or a skill (UB-029); the paired runner of UB-093 over the golden tasks of UB-031.

**How.**

1. Write the three pieces in your own words behind a config flag.
2. Run the golden tasks with and without them, plus a control arm with a one-line prompt ("Follow YAGNI principles."), as ponytail does [R `benchmarks/agentic/README.md`].
3. Record pass rate, source lines changed (tests not counted), tests written and cost.
4. Keep the text only if the pass rate does not drop and cost or lines fall. Otherwise add a row to section 6.

**Done when.** A report with both arms and the control arm exists, and the decision is written.

**Notes.** MIT: text may be copied with the notice kept; rewrite anyway. Do not run ponytail's own harness (section 6).

## Batch B12 (2026-11-29): Review of marketingskills, scientific-agent-skills, anthropics/skills and mattpocock/skills

Four skills repositories were cloned read-only and read at `2bf95ed`, `c21d13b3`, `e4bb5d9` and `bbadaa6`; mattpocock/skills was re-read at `bbadaa6` after upstream moved, and only one line of `to-tickets` changed among the skills cited here. Nothing from them was run or installed. Their `LICENSE` files were read (section 7). The review's recommendations are applied as the decisions, as in B03 to B11: existing entries are extended in place (UB-029, UB-031, UB-042, UB-043, UB-045, UB-058, UB-061, UB-064, UB-065, UB-066, UB-067, UB-093), UB-126 to UB-135 are added as candidates, and the rejected items are recorded in section 6. MiniMe was read at `121e06c`. B09 to B11 were added by other reviews while this one was written, so this is B12; none of their entries duplicates these, and the new entries link to UB-116 and UB-120 to UB-123 where they touch.

### UB-126: A review queue for missed quiz questions and flashcards (S)

> Give missed quiz questions and flashcards a next-due date in Leitner boxes so study sessions bring them back.

**Product** MiniMe · **Source** my idea; mattpocock/skills `skills/productivity/teach` (MIT, `bbadaa6`) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A due-date queue with boxes of 1, 3, 7 and 21 days: a right answer moves the item up a box and a wrong answer sends it back to box 1.

**Why.** MiniMe makes flashcards, quizzes and study guides (`flashcard_writer`, `quiz_writer`, `study_guide_writer`) and stores quiz attempts, but nothing brings a missed item back [V✓]. `teach` separates fluency from storage strength and names retrieval practice, spacing and interleaving [R].

**Where.** `backend/eo/quiz_progress.py` records attempts with `created_at` and already has `get_missed_questions` [V✓]; it uses a JSON file, `data/study/_quiz_progress.json`. New: a small `backend/eo/review_queue.py` and one route in `backend/api/routes/notebooks.py`.

**How.**

1. Add a state record per workspace, quiz node and question: box number and due date. Check first whether flashcards have stable ids; quiz questions are keyed by quiz node and question number [V✓].
2. Update the boxes inside `record_attempt`.
3. Add a route that returns only the items due now.
4. Add a "Review due" button to the study tools.

**Done when.** A test with a fake clock shows a missed question due the next day and, after three right answers, due after 21 days; the route returns only due items.

**Notes.** A design idea that nobody has run [U]. Plain Leitner boxes need no library. FSRS is a possible later swap; its licence was not checked.

### UB-127: Growth Analytics: a tracking-plan builder with a naming check (S)

> Fill the empty Growth Analytics sub-tab with a tracking-plan table and a rule check on event names.

**Product** MiniMe · **Source** marketingskills `skills/analytics` (MIT, `2bf95ed`) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** From a product description, produce a table of event name, category, properties, trigger and notes. A plain function checks the names: lowercase with underscores, object_action form, no spaces, and provider-defined names (for example the GA4 `purchase` event) left as they are.

**Why.** The Analytics sub-tab of the Growth tab is not built; the four built sub-tabs are Content Fan-out, Brand Voice, Calendar and Content Audit [V✓]. The skill's tracking-plan table and naming rules are small enough to rewrite and check by machine [R].

**Where.** `frontend/app/components/tabs/GrowthTab.jsx`; a new role in `backend/eo/registry.py`; the check as a small module beside it.

**How.**

1. Write the role prompt in your own words from the table layout and the naming rules.
2. Write the name check (about 30 lines) with an allow-list for provider-defined names.
3. Add the sub-tab.

**Done when.** The check rejects `Button Clicked` and accepts `signup_completed`; a sample plan for a test product shows in the sub-tab.

**Notes.** The skill is prose, so rewrite it. Remove any sponsor mention (UB-065).

### UB-128: A deterministic A/B test calculator (S)

> Sample size and significance for Growth Analytics, written with the standard library and scipy so the maths never comes from a model.

**Product** MiniMe · **Source** marketingskills `skills/ab-testing` (MIT, `2bf95ed`); my own check of the formula · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [T]

**What.** Two functions: the sample size per variant (baseline rate, relative lift, 95% confidence two-sided, 80% power) and a two-proportion z-test.

**Why.** The skill's quick-reference table matches the standard formula: I recomputed it and the cell for a 3% baseline and a 20% lift is 13,914, where the repo says "14k" [T]. Its eval asks whether 37 of 900 against 29 of 910 is enough to ship [R]; the test gives z = 1.049 and p = 0.294, so no [T]. A model should call a calculator for this. `scipy==1.17.1` is pinned [V✓]; `statsmodels` is not in `backend/requirements.txt`.

**Where.** A new module such as `backend/eo/ab_calc.py`, exposed as a tool to the Growth role. No change to `requirements.txt`.

**How.**

1. Implement n = (z(1-a/2) * sqrt(2 * pbar * qbar) + z(power) * sqrt(p1 * q1 + p2 * q2))^2 / (p2 - p1)^2 with `statistics.NormalDist`.
2. Test it against four cells of the skill's table (my recomputed values: 1% and 10% lift gives 163,095; 3% and 20% gives 13,914; 5% and 50% gives 1,471; 10% and 20% gives 3,841).
3. Let the Growth role call it; the role explains the result and the peeking and duration advice stays in prose.

**Done when.** The tests reproduce the four values and report the 37 of 900 case as not significant at 0.05.

**Notes.** The figures marked [T] come from my own run of the formula, not from code in the repo.

### UB-129: Follow-up check questions after Plan and Research outputs (S)

> After a substantive Plan or Research answer, offer two or three specific questions that help the reader check it, once per conversation.

**Product** MiniMe · **Source** anthropics/skills `skills/discernment-nudge` (Apache-2.0, `e4bb5d9`) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U]

**What.** A short block of questions about this answer: what to verify, what reasoning to probe, what context may be missing. About 120 characters each, once per conversation, and skipped for code, trivial facts and emotional conversations.

**Why.** MiniMe has roles that challenge an idea (`devils_advocate`, `fact_checker`, `feasibility_estimator` [V✓]), but the workflow runs them; the reader is never handed questions to check the answer. The frontend was not checked for existing follow-up chips [U].

**Where.** The output of the Plan and Research tabs; a role in `backend/eo/registry.py`; the frontend.

**How.**

1. Search the frontend for existing follow-up chips. If they exist, extend them and stop.
2. Write the prompt in your own words with the skill's rules: specific to this answer, short, once per conversation, a skip list.
3. Prove it with UB-093.

**Done when.** On ten saved answers the questions name something in the answer itself, and none appears for a code or trivial reply.

**Notes.** The skill is a prompt of about 200 lines with strict gating. Apache-2.0 means copied text needs its notice, so write your own.

### UB-130: Verify cited DOIs and export BibTeX (S)

> Check every DOI in a Research report against Crossref by title, first author and year, flag duplicates, and offer BibTeX.

**Product** MiniMe · **Source** scientific-agent-skills `skills/citation-management` (its `license:` field says "MIT License"; root MIT; `c21d13b3`), academic-research-skills citation gate (CC BY-NC 4.0, read at `2788be4`: idea only) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** For each reference with a DOI: resolve it through Crossref, compare normalised title, first author and year, and flag a mismatch or a DOI that does not resolve. Flag duplicate references. Offer a BibTeX download.

**Why.** MiniMe searches OpenAlex, Crossref, Semantic Scholar and arXiv (`backend/agents/academic_search.py`) and `source_quality_flagger.py` uses DOIs, but nothing resolves a DOI to check it and nothing writes BibTeX [V✓]. UB-056 checks a claim against its source; this checks that the source exists. The skill's `scripts/validate_citations.py` (713 lines) has `verify_doi`, `detect_duplicates` and a BibTeX parser [R].

**Where.** A new function beside `academic_search.py`; a section in the Research output.

**How.**

1. Write about 100 lines of your own, reusing the Crossref call already in `academic_search.py`.
2. Compare normalised titles with a similarity threshold you choose and record it.
3. Write the BibTeX output.
4. Test with recorded responses (`vcrpy` is already in `backend/requirements.txt`).

**Done when.** A report holding one invented DOI flags it, a real DOI passes, and the BibTeX file opens in a reference manager.

**Notes.** Do not copy the skill's venue reference-count table: its own comment calls those figures editorial rules of thumb [R]. PubMed search is not needed. Neighbours: UB-121 checks quotes and figures in generated text, UB-122 fetches open-access text by DOI and UB-123 carries a retraction flag; run this check in the same pass as UB-123 so each paper is looked up once [U]. UB-056 starts with UB-121; this check sits one step earlier and asks only whether the source exists.

**Added in B15 (four results, not two).** My wording, after academic-research-skills' citation gate (idea only) [U]: report each reference as found, title differs, not found or could not check. An unreachable service is "could not check", never "not found". Check bare DOIs and links in the report text as well as the reference list, and send any outside request under the rules of `backend/utils/url_guard.py`. The `[[node_id]]` markers are checked in UB-056. Add to the done-when: an offline lookup does not report a DOI as invented.

### UB-131: A `/retro` command for M2C that proposes environment changes (S)

> Read a finished session's transcript and propose changes to the agent's environment, as a file the person applies by hand.

**Product** M2C · **Source** mattpocock/skills `skills/engineering/retro` (MIT, `bbadaa6`) · **Status** candidate · **Depends** UB-042, UB-048 · **Decision** none · **Evidence** [R] [U]

**What.** The command reads the lossless transcript (UB-042) and proposes changes in three groups: navigation pointers (when the agent took long to find something), automated checks (a mistake a check could catch, or a repo with no guardrail), and rules for the reviewer. It writes a proposal file and edits nothing else.

**Why.** M2C has no way to learn from a long session. Instructions written by an agent are a prompt-injection path, so the output stays a proposal and follows the trust rule of UB-048.

**Where.** A new M2C slash command; the transcript from UB-042; `m2c/src/m2c/context/instructions.py` for how instructions load today.

**How.**

1. Wait for the transcript log of UB-042.
2. Write the prompt in your own words with the three groups.
3. Write the proposal to a scratch path and show it; never edit instruction files automatically.

**Done when.** On a recorded session where the agent searched long for a file, the proposal holds a navigation pointer, and no file under the project changed.

### UB-132: Interview in rounds with a recommended answer, and a questionnaire export (S)

> Change `question_forcer` to ask in rounds with a recommended answer on each question, and add an export of questions for someone else.

**Product** MiniMe · **Source** mattpocock/skills `skills/productivity/grilling` and `skills/productivity/to-questionnaire` (MIT, `bbadaa6`) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** Each round asks every question whose prerequisites are settled, numbered, with a recommended answer, worded so that "yes" accepts it; later rounds follow from the answers. A second action writes a Markdown questionnaire for another person: interview the user only about the recipient and what they need back, then write questions aimed at that gap.

**Why.** `question_forcer` asks three to five questions in one go with no recommended answers, and `intake_interviewer` restates the idea [V✓ `backend/eo/registry.py`]. The round format gets answers faster, and no questionnaire export exists. The repo's out-of-scope notes say it sets no hard cap on questions and relies on the person stopping or steering [R].

**Where.** The `question_forcer` prompt in `backend/eo/registry.py`; the Plan tab frontend; a new export route.

**How.**

1. Rewrite the prompt in your own words.
2. Add a round loop to the Plan tab: the answers feed the next round and the person can stop at any time. My addition [U]: pause after the third round and ask whether to continue, because each round costs a model call.
3. Add the questionnaire export.

**Done when.** A test idea gives a first round in which every question carries a recommended answer; round two holds only questions that depend on round one; the export holds only gap questions.

### UB-133: Recipe gates for Menux automations: acts-when, self-check, cooldown, bail-out (S)

> Add optional fields so an automation can decide not to act, check itself first, wait out a cooldown, and stop on its own.

**Product** Menux · **Source** marketingskills `skills/marketing-loops` (MIT, `2bf95ed`) · **Status** candidate · **Depends** UB-120 · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** Four optional fields on an automation or recipe: `acts_when` (the condition for doing anything), `self_check` (a verification before acting), a cooldown or "already handled" state, and `bail_out` (when to skip, escalate or disable itself, and what to do on error).

**Why.** The Menux guide covers duplicate runs, leases and missed runs (section 5) and the definition fields, including `kind: recipe` (section 4), but a search of it finds no cooldown, no bail-out and no self-check [V✓]. marketing-loops says most runs of a good loop are "checked, nothing to do", that every scheduled loop needs a stop condition and remembered state, and that a loop missing them is a liability [R]. UB-120 adds skip reasons for scheduler-level causes (disabled, quiet hours, over budget); these gates are recipe-level causes and should feed the same list.

**Where.** `menux_feature_guide.md`, section 4 (the definition fields) and section 4.6 (recipes). This batch does not edit that chapter.

**How.**

1. Decide whether a recipe's `acts_when` is a condition from the closed action catalogue, so it still needs no model.
2. Add the four fields to section 4 in its own patch (the HTML page is edited by hand under the rules in section 3).
3. Feed a failed gate into UB-120's skip-reason list instead of building a second one.

**Done when.** Section 4 lists the four fields; a failed gate appears in UB-120's skip-reason list; a test shows a cooldown stops a second action inside its window.

**Notes.** A design idea that nobody has run [U].

### UB-134: Prove that vcrpy and Sentry still see Anthropic SDK 1.x calls (XS)

> Before the provider move (PD-2), test whether request recording and error tracing still see calls made by the new Anthropic SDK.

**Product** MiniMe · **Source** anthropics/skills `skills/claude-api/python/claude-api/sdk-upgrade.md` (Apache-2.0, `e4bb5d9`); provider consolidation guide H4 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A small test that makes one SDK call under `vcrpy` and checks the request was recorded, and checks that Sentry's httpx integration creates a span. If either is blind, call the SDK's `httpx2` alias at startup.

**Why.** Guide H4 says current `anthropic` releases need `httpx2` and pins `httpx2==2.16.0`, but not what follows from it [V✓]. The skill says tools that hook `httpx` (vcrpy, respx, pytest-httpx, OpenTelemetry, Sentry) silently stop seeing the SDK's requests, and that the fix is `httpx2.alias_httpx()` at the entry point [R]. MiniMe pins `httpx==0.28.1`, `vcrpy==8.3.0` and `sentry-sdk==2.19.2` [V✓ `backend/requirements.txt`].

**Where.** `backend/requirements.txt`; the provider layer; a test under `backend/tests`.

**How.**

1. In a throwaway virtual environment built from the guide's pins, run the test.
2. If either tool is blind, add the alias at the entry point and note it in guide H4 the next time that chapter is edited.

**Done when.** The test passes with a recorded cassette and a Sentry span, or the decision to alias is recorded.

**Notes.** The claim comes from the skill [R]; the test decides. Scrub auth headers from any cassette.

### UB-135: Copy-editing sweeps for the Growth tab (S)

> A role that edits copy in seven ordered passes and reports what changed in each.

**Product** MiniMe · **Source** marketingskills `skills/copy-editing` (MIT, `2bf95ed`) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R]

**What.** Seven passes in order: Clarity, Voice and Tone, So What, Prove It, Specificity, Heightened Emotion, Zero Risk, returning the edits for each pass.

**Why.** `brand_voice_checker` covers only whether the voice is consistent [V✓], which is one of the seven. Lowest priority of this batch.

**Where.** `backend/eo/registry.py`; a new sub-tab in `frontend/app/components/tabs/GrowthTab.jsx`.

**How.**

1. Read the body of sweeps 3 to 7 (only sweeps 1 and 2 were read in full; the rest by title).
2. Write one role prompt in your own words.
3. Add the sub-tab and prove it with UB-093.

**Done when.** On five pieces of real copy the role's edits beat the unedited text in a blind comparison.

## Batch B13 (2026-11-29): Review of Zep, Mem0, Letta, Cognee, ZizkaDB and OpenViking

*Source:* a review of six memory repos (43 capabilities), read from source with nothing installed or run; no credentials were used and text inside the repos was treated as data. Reference commits read: Zep `5e9f35d`, Mem0 `a330119`, Letta `8816d3a` (the summariser and sleep-time code are on its `archive` branch, read at `56ba9c2`), Cognee `1961133`, ZizkaDB `342cf83`, OpenViking `fa93533`. The six licences were read: Zep, Mem0, Letta and Cognee are Apache-2.0; ZizkaDB (all but its `mcp/` folder) and OpenViking are AGPL-3.0, so from them only ideas are used and no code or wording. The review was made against MiniMe `121e06c`; the rest of this file was written at `cd0bc23`, and this batch was written at book commit `dca97bb`. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[U]` is a design nobody has run, and `[README]` is a README only. **The decision column of the review was empty, so the review's recommendations are applied as the decisions**, as in the earlier review batches. Every new feature is a `candidate`; nothing is accepted. Change one with `--set-status`.

**Corrections to the review found while writing:** (1) The book moved on while the review ran: B09 to B12 were added, and B08 had already reviewed six other memory repos (Mnemosyne, MemoSync, agentmemory, mempalace, claude-mem, Graphiti) and written UB-101 to UB-107. This batch therefore extends UB-047, UB-048 and UB-049 in place and adds nothing that repeats those seven entries; the review's Graphiti and "Zep" rows were one project, and the Zep repo read here is its client tooling. (2) The review wrote "EXTEND L03". In this book `L03` is a plan item ("Compaction v1, auto-memory, scratchpad") with no entry of its own; UB-042 carries its compaction template, and the auto-memory half is a new entry, UB-139. (3) The review listed ZizkaDB's `parent_id` as an idea for the events table. UB-138 puts `parent_seq` inside the event JSON instead: no migration, and no clash with the columns UB-046 adds. (4) Not in the review, found while checking MiniMe: UB-140 (how four vector filters are built) and the refinements marked `[U]` in UB-009, UB-046, UB-049 and UB-137.

### UB-136: A recall test for MiniMe memory search, run before any change to it (M)

> A small question set sent through the real write and search path, so a retrieval change is judged by numbers and not by feel.

**Product** MiniMe · **Source** Zep `benchmarks/locomo/evaluation.py` and `prompts.py` (Apache-2.0, read at `5e9f35d`) [R]; my idea · **Status** candidate · **Depends** UB-013 · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** About 30 question and answer pairs over seeded memories, run through MiniMe's own memory write and search code, with two scores: did the memory that holds the answer come back in the top k (retrieval), and did a grader judge the final answer right (answer).

**Why.** Memory search is vector-only and filtered by `app_slug` [V✓ `backend/agents/memory_search.py:100-118`]. The promptfoo tests hold no recall case [V✓ only `contradiction_detector.yaml` and `output_organizer.yaml` besides the template], and a search for `locomo`, `longmemeval`, `recall@` and `memory_recall` found nothing. UB-137 and UB-047 both need a number to beat. Zep's harness ingests, retrieves, answers and grades, and writes each run to a timestamped folder with a copy of its settings; its prompt tells the answering model that the time of an event is not the time it was mentioned and that the newest statement wins [R]. It is wired to the Zep Cloud API, so take the method and none of the code.

**Where.** `backend/evals/promptfoo/tests/` (a new `memory_recall.yaml`), a small seeding script, and the search call in `backend/agents/memory_search.py`.

**How.**

1. Write the cases yourself from fixtures, in seven kinds: a plain fact, a fact that changed (newest wins), a fact stated later but dated earlier, two sessions' facts that must not mix (the two-tenant idea of UB-014), a fact never stated (the answer is "not known"), a number, and a name spelt two ways.
2. Seed through the real write path under a throw-away `app_slug`, and remove it after.
3. Score retrieval and answer separately, so a retrieval change is not hidden by the answering model's noise.
4. Save the date, commit, embedding model name and top k with each result.
5. Start non-blocking inside the UB-013 gate; make it blocking only when the scores hold over three runs.

**Done when.** One command runs the set and prints two numbers; a deliberately wrong filter (another `app_slug`) makes the "must not mix" cases fail.

**Notes.** LoCoMo and LongMemEval, the public sets Zep uses, were not downloaded and their licences and sizes were not checked; use them later if your own set is too small. Thirty grader calls is a small cost [U], but pass it through the UB-009 gate like any other model call.

### UB-137: A keyword leg beside the vector search, only if UB-136 shows misses (M)

> Mem0 adds a keyword score to the vector score and shows the parts; try it with Postgres full-text search after measuring.

**Product** MiniMe · **Source** Mem0 `mem0/utils/scoring.py` and `mem0/memory/main.py` (Apache-2.0, read at `a330119`) [R]; my idea · **Status** candidate · **Depends** UB-136 · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A second search leg that scores keyword matches in Postgres, combined with the vector score, with the parts of the score shown on each hit.

**Why.** MiniMe search is vector only (Upstash Vector, 384 dimensions, cosine) and no keyword, rerank or entity layer exists in `backend` [V✓ search for `bm25`, `tsvector`, `rerank`]. A small embedding model blurs exact names, numbers and ids. Mem0 squashes a BM25 score with a sigmoid that depends on the query length, adds it to the semantic score (and an entity score) and divides by the largest possible total, so the result stays between 0 and 1 [R]. Its constants were fitted to its own embeddings.

**Where.** `backend/agents/memory_search.py` (the query is at line 118); a Postgres column that holds the chunk text (where that text lives was not checked).

**How.**

1. Run UB-136 and read the misses. If they are names and numbers, go on; if not, set this entry to dropped.
2. Put the text in a `tsvector` column with a GIN index, under the same row-level security as the rest [V✓ Postgres with RLS].
3. Take the top k from each leg and merge by rank (reciprocal rank fusion), which needs no constants. Try Mem0's weighting only if that is not enough.
4. Return the parts of the score with each hit.
5. Run UB-136 again; keep the change only if the retrieval score rises and the "must not mix" cases still pass.

**Done when.** The retrieval score of UB-136 rises on the exact-name and number cases without falling on the others, and each hit shows its parts.

**Notes.** Postgres `ts_rank` is not BM25; it is a cheaper start [U]. Upstash Vector may offer a hybrid index of its own; not checked. Mem0's entity boost (spaCy and a second collection) is not taken (section 6).

### UB-138: Link each M2C event to the event that caused it, and add a `why` command (S)

> An optional `parent_seq` inside the event JSON, so "why did it run that?" walks back to the prompt; no migration needed.

**Product** M2C · **Source** ZizkaDB `core/api/events.py` and `core/services/why_analysis.py` (AGPL-3.0, read at `342cf83`: idea only) [R]; my idea · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** Events gain an optional `parent_seq` in their JSON; `m2c why <session> <seq>` prints the parents back to the root and says if a link is missing.

**Why.** The events table is `(session_id, seq, ts, type, json)` and append-only by trigger, with no parent [V✓ `m2c/src/m2c/store/migrations.py:184-204`]. ZizkaDB gives each event a `parent_id` and walks back to the root, checking that the chain is complete [R]. For an agent this answers which prompt led to a tool call and which approval allowed it. A field in the JSON needs no change to the table that UB-046 will also change, and old rows simply read as "no parent".

**Where.** `m2c/src/m2c/store/events.py`; the command in the M2C command line; the loop that writes tool events.

**How.**

1. Write `parent_seq` when appending: a tool call points to the assistant message, a tool result to its call, an approval to the call it allows.
2. `why` walks the parents, stops at a missing one, and prints one line per event.
3. If UB-046 is built, the hash covers the JSON, so the links become tamper-evident without more work.

**Done when.** For a tool call in a test session, `why` prints prompt, assistant message, call, approval and result in order; an old session with no parents prints "no parents recorded" and does not fail.

**Notes.** Write it fresh; ZizkaDB is AGPL-3.0. `parent_seq` points inside one session; links across sessions (subagents) would need the session id as well, and are left out until a case needs them.

### UB-139: Typed lessons from finished sessions, the auto-memory part of L03 (M)

> A job reads a finished session and proposes typed lessons with a "seen in N sessions" count and a watermark, so no session is read twice.

**Product** M2C · **Source** Cognee `cognee/modules/session_distillation/` (`distill.py`, `lesson_store.py`; Apache-2.0, read at `1961133`) [R]; M2C build plan `L03` · **Status** candidate · **Depends** UB-042 · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** After a session ends, a model reads its events in batches and a second pass decides which lessons to keep. A lesson has a type (`pitfall` or `state`), a `state_key` for a `state` lesson (a new value replaces the old), and a count of the sessions where it was seen. A watermark (the last `seq` read per session) skips work already done.

**Why.** `m2c/src/m2c/context/memory.py` writes `MEMORY.md` only through approved writes, and `L03` lists auto-memory as not built [V✓ the plan's status table]. Without types and a watermark an auto-memory job repeats itself and fills the file with near-copies. Cognee's job does both [R docstrings only; its prompts were not read].

**Where.** `m2c/src/m2c/context/memory.py` and `m2c/src/m2c/store/`.

**How.**

1. Keep the watermark as an event of type `distilled` holding the `seq`; the events table is append-only, so this needs no migration [U].
2. Run at session end or by command, never in the middle of a task.
3. Show lessons as proposals through the approved-write flow already in `memory.py`; nothing reaches `MEMORY.md` otherwise.
4. A lesson that matches an existing one raises its count; exact match first (UB-101's rule if that is built).
5. Pass the text through `m2c.secrets` before it goes to the model.

**Done when.** Running the job twice on one session proposes nothing the second time; a pitfall seen in three sessions shows once, as "seen in 3"; a lesson the person declined does not come back.

**Notes.** The job spends the person's own model key, so cap its tokens. Remembering declined lessons is my addition [U]; Cognee's handling of declines was not read.

### UB-140: Check how four vector-filter strings are built in MiniMe (XS)

> Four vector queries build their filter with an f-string, and one fallback puts the user's idea text in it. Trace the inputs, then validate.

**Product** MiniMe · **Source** my idea (found while reading MiniMe for the memory-repo review) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [U]

**What.** One helper that builds an equality filter and refuses a bad value, used by all four calls.

**Why.** [V✓] `backend/agents/memory_search.py:118` and `duplication_checker.py:122` filter with `f"app_slug = '{slug}'"`; `overlapping_checker.py:296` and `source_quality_flagger.py:183` with `f"workspace_id = '{workspace_id}'"`; a search of `backend` outside the tests found no other f-string filter. In `memory_search.py` and `duplication_checker.py` the slug is `get_current_app_slug()`, and when that is empty it is `read(KEYS["original_idea"], default="untitled")`, which is text the person typed [V✓ both `_app_slug()` functions]. An apostrophe in it breaks the filter. The filter is also what keeps users' vectors apart, so if the value can be shaped, it is a cross-tenant read [U]: Upstash's filter language was not read, and where `workspace_id` comes from was not traced.

**Where.** The four lines above.

**How.**

1. Trace each value back to its source: a route parameter, a token, or typed text.
2. Where it can be free text, check it first: a slug against `[a-z0-9-]{1,64}`, a workspace id as a parsed UUID.
3. Write `eq_filter(field, value)` that refuses a bad value, and use it in all four places.
4. Test with a quote, with `' OR workspace_id = '`, and with a second user's id.

**Done when.** All four calls use the helper, the tests show a bad value is refused, and UB-014's two-tenant red-team has a case for it.

**Notes.** Do not call this a vulnerability until step 1 shows that a person can reach it; it may only be a bug (a quote makes the search fail).

### UB-141: Decide whether the Menux memory store is encrypted at rest (S)

> Screen memory is encrypted on the device; the guide says nothing of the memory store. Decide, with the Markdown files in view.

**Product** Menux · **Source** OpenViking `openviking/crypto/encryptor.py` (AGPL-3.0, docstring read at `fa93533`: idea only) [R]; Menux feature guide CX4 and its screen-memory section [V✓] · **Status** candidate · **Depends** UB-047 · **Decision** Is the memory store encrypted at rest, and which part of it · **Evidence** [V✓] [R] [U]

**What.** A written decision, and a design if the answer is yes.

**Why.** The guide encrypts screen memory with a key derived from the vault key (CX4 and the section on screen memory) [V✓]. The memory store will hold the same kind of personal facts, and the guide does not say. OpenViking wraps a separate key per file with an account key made from a root key, so a key change re-wraps small keys and not whole files [R docstring only].

**Where.** The Menux build guide `MT-M01`; the sidecar of UB-047.

**How.**

1. `MT-M01` makes plain Markdown files, edited in an editor, the truth, so those files cannot be encrypted without breaking that workflow. Decide whether only the SQLite sidecar is encrypted, and whether the files rely on disk encryption.
2. If yes, derive the key from the vault key as screen memory does. The standard-library `sqlite3` module has no encryption; the library to use, its licence and its build cost were not checked.
3. Per-file key wrapping only if key rotation is needed.
4. Write the decision, and the threat it covers, in the section 8 log.

**Done when.** The decision is in the log and names its threat (a lost laptop, another local user, or a backup copy).

**Notes.** A design nobody has run [U]. If the sidecar holds only ids, hashes and dates and the text stays in the files, its exposure is small, and that may settle the question.

## Batch B14 (2026-11-29): Review of agent-skills, andrej-karpathy-skills, Anthropic-Cybersecurity-Skills and claude-code-security-review

*Source:* a review of four repos (29 capabilities), read from source with nothing installed or run; no credentials were used and text inside the repos was treated as data. Reference commits read: agent-skills `e997ac5`, andrej-karpathy-skills `2c60614`, Anthropic-Cybersecurity-Skills `54a7988`, claude-code-security-review `0c6a49f`. The four licences were read (section 7). MiniMe was read at `121e06c`; this book was at `dc34401` when the batch was written. Where this batch states a fact about a reviewed repo or about MiniMe, it was opened and read by the writer of the batch (tags `[R]` and `[V✓]`); the review agents' claims that could not be confirmed were left out.

**Corrections to the review found while writing:** (1) The book moved on while the review ran: B09 to B13 were added. This batch is therefore B14, and its one new entry is UB-142 (the review numbered it UB-108, which B09 had already taken). It extends entries in place, in the "Added in B14" style of B12, and does not repeat what B12 put in UB-029, UB-045, UB-064, UB-067 and UB-093. (2) UB-067 and section 7 called the Karpathy repo "MIT as reported". It has no `LICENSE` file; MIT is a claim in its README and plugin files, and its text restates a social-media post. It is now "ideas only". (3) UB-045 step 10 (ponytail) already requires a concrete case for each finding, so the exploit-scenario rule of claude-code-security-review is noted there and not added as a step.

**Limits of the review.** (1) The GitHub API was refused, so contributors, stars and release lists are unknown; tags were listed with `git ls-remote` only. (2) All clones are shallow, so there is no history. (3) Only about ten of the 818 community skills were read. (4) The `/security-review` command and the prompts were read; the Action was not run. (5) Every new or changed entry stays `candidate`, and nothing is `accepted` until you say so (`--set-status`).

### UB-142: Flag a weakened quality bar in the diff (M)

> Flag diffs that lower the bar: new suppression comments, skipped or deleted tests, stripped assertions, stubs, lowered thresholds.

**Product** M2C · **Source** addyosmani/agent-skills `skills/constraint-driven-development/` (`SKILL.md`, `references/floor-guard.md`, `scripts/quality-gate.mjs`; MIT, read at `e997ac5`) [R], my idea for the Python shape, gstack `lib/gate-diff/` and `bin/gstack-gate-diff` (MIT, read at `306ff23b9`) [R] · **Status** candidate · **Depends** UB-028 · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** A small check at the finish point of UB-028, run over the diff from the merge base to the work tree plus untracked files. It flags five moves that lower the bar: a weakened threshold in a written contract, a test made easier (a skip marker, a deleted test file, an assertion removed from a test that stayed), a new suppression comment, unfinished work (a stub or an empty catch) and a new exception row [R `floor-guard.md`, "Detects the five Step 6 moves"]. Its contract: exit 0 clean, 1 a violation, 2 the guard could not run, and a 2 never reads as clean; it reports the rule and the place, never a matched secret value; tightening is silent and loosening is loud [R].

**Why.** An agent that must make a check pass can do it by weakening the check. UB-028 step 12 already refuses a write to a verifier file the person supplied, and UB-031 step 4 hashes protected test files inside evals; neither catches an edit to an ordinary test file or a config that makes the check easier [V✓: UB-028 step 12, UB-031 step 4]. A grep of `m2c/src` and `backend/codeagent` for skip markers, `xfail` and weakening logic found only unrelated uses of `suppress` and `noqa` [V✓], so nothing like this exists.

**Where.** `backend/codeagent/loop.py` at UB-028's finish point; a new standard-library module for the patterns (proposed). The reference script is Node, and M2C adds no package (`D14`).

**How.**

1. Port the contract, not the code: read the diff against the merge base, list the untracked files, and treat a missing merge base as "could not run".
2. Write the patterns per language your people use. Examples nobody has run [U]: Python `# noqa`, `# type: ignore`, `@pytest.mark.skip`, `pytest.skip(`; TypeScript `// @ts-ignore`, `eslint-disable`, `.skip(`.
3. Feed a hit into UB-028's continuation message ("this passes because the bar moved: undo it or give the reason") and into the receipt of UB-028 step 9, with the rule and place and no matched text.
4. Keep the bar itself outside the agent's reach: the profile of UB-028 step 6 (`.m2c/verify.toml`) holds the thresholds, and an edit to it by the agent is refused.
5. Fail closed (UB-095): if the diff cannot be read, say "could not run", never "clean".

**Done when.** A fake run that adds a skip marker, deletes a test file, removes an assertion or adds a suppression is flagged; one that adds a test and tightens a threshold is not; with no merge base the result is "could not run"; a hit never prints a secret that sits in the diff.

**Notes.** MIT: wording and patterns may be copied with the notice kept; the Python patterns above are mine and untested [U]. A legitimate suppression with a reason exists, so a hit asks for a reason line and does not block by itself [U]. The reference also describes a `CONSTRAINTS.md` contract with numbers; it was not taken (section 6), because the profile of UB-028 step 6 holds the bar.

**Added in B15 (more moves, and rules as data).** gstack's gate diff (MIT) also scans a diff with fixed rules and only tags, never judges [R]. Beyond the five moves above it tags: a gate bypassed (`--no-verify`, `|| true`, `continue-on-error`), a test that cannot fail, a snapshot regenerated with no test change, and code that asks whether it runs under test. Additions of mine [U]: write the patterns as data so a Python and a Rust build share them (`MG-Z02`), as UB-106 does for memory cases; give each rule one diff that fires and one near miss that does not; count wrong hits on 20 past commits before a hit reaches the continuation message; and run the same check as an advisory CI step, so it does not wait for UB-028. gstack's catalog says it was adapted from another skill whose licence was not checked [R `review/gate-integrity.md`]: write the rules yourself, and keep the MIT notice if code is copied. Add to the done-when: no near miss is flagged.

## Batch B15 (2026-11-29): Review of gstack, BMAD-METHOD, ECC and academic-research-skills

*Source:* a review of four repos (38 capabilities), read from source with nothing installed or run. It was first made against this file before batches B09 to B14, then merged with them on 2026-11-29; MiniMe was read at `121e06c`. Reference commits read: gstack `306ff23b9`, BMAD-METHOD `e435a225`, ECC `4adeee67`, academic-research-skills `2788be4`. Their licences are in section 7. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c`, `[T]` is something run (git in a scratch repo, and M2C's `decide` on command strings and file paths, with nothing executed or written), `[W]` is a web page and `[U]` is a design nobody has run. **The decision column of the review was empty, so the review's recommendations are applied as the decisions**, as in the earlier review batches. Every new feature is a `candidate`; nothing is accepted. Change one with `--set-status`.

**Merged with B09 to B14:** three things the review would have added were already entries, so they are extended instead: the scan for weakened checks (UB-142), the retraction flag (UB-123) and the citation checks (UB-056 and UB-130). Only two entries are new.

**Corrections to the review found while writing:** (1) The security-officer role was left as "verify first". gstack removed that skill on 2026-11-25, so the idea is dropped (UB-069). (2) A concession rule for a skeptic was "idea only". MiniMe's rehearsal mode writes a script and argues with nobody, so it is in section 6 and has no entry. (3) The hook-skipping gap is wider than `--no-verify`: `-n`, bundled flags and shortened spellings work too, and all that were tried pass a broad git allow rule (UB-099) [T].

### UB-143: Browser check of a generated web app inside the sandbox (L)

> Start the generated app in the sandbox, click through it in a headless browser, and report what breaks with evidence.

**Product** MiniMe · **Source** gstack `qa/SKILL.md` (MIT, read at `306ff23b9`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** A step that opens the app MiniMe has just generated, checks its pages and listed user flows, and writes a failing test for a bug before it is fixed. UB-116 is the neighbour: it tests MiniMe's own web app against a fake model, not the apps MiniMe generates.

**Why.** `sandbox_tester.py` runs code in E2B [V✓ header]; a search of `backend/` found no browser testing code (Playwright appears only in a lock file under `evals/promptfoo`), so a page that renders blank can pass [V✓ grep].

**Where.** `backend/agents/sandbox_tester.py` and its E2B sandbox; the `usability_walkthrough` role.

**How.**

1. Spike: can your sandbox template run a headless browser? Measure start time and cost.
2. A pass with no model first: console errors, failed requests and blank pages on each route.
3. Then model-driven flows from the acceptance criteria. Page text is data (UB-087).
4. Cap steps and cost.
5. Bind each finding to the code revision, and redact secrets from evidence.

**Done when.** An app with a planted dead button fails, a healthy one passes, and the cost of a run is recorded.

**Notes.** Take the loop, not the tool: gstack needs Bun and drives a browser on the developer's machine. If UB-116 is built first, reuse its Playwright setup where it fits [U]. Size L, and nothing here was tried.

### UB-144: Screening mode for systematic reviews (L)

> Screen found papers against fixed criteria with two independent passes, a tie-breaker, no default decisions and traceable counts.

**Product** MiniMe · **Source** academic-research-skills `sr-screener` (CC BY-NC 4.0, read at `2788be4`: idea only) [R] · **Status** candidate · **Depends** UB-130 · **Decision** Are students or researchers doing systematic reviews a target user? (review question 1) · **Evidence** [R] [V✓] [U]

**What.** The person confirms the criteria before any record is read. Each record gets two independent decisions; a disagreement goes to a third. A missing decision stays pending. Exclusions carry a reason from an ordered list, and a person signs off.

**Why.** `extraction_table_builder.py` extracts data from papers; nothing decides which papers belong [V✓].

**Where.** A new agent after `academic_search.py`; the Research tab.

**How.**

1. Settle the decision above.
2. Tables for criteria, records and decisions.
3. A pilot: the person labels a small set, and bulk screening waits until every missed include is explained.
4. Rules in code: never fill in a decision; apply human overrides last and log them.
5. Make every count in the flow summary traceable to rows.

**Done when.** On a labelled pilot set the missed records are listed, and every count matches the stored rows.

**Notes.** Write it from your own protocol and do not read the source while building. Two passes at least double model calls for each record: price it with the usage ledger first.

## Batch B16 (2026-11-29): Review of screenshot-to-code, diagram-design, archify and headroom

*Source:* a review of four repos (33 capabilities in one table), then a second pass that read the function bodies behind the top rows and the three chapters the first pass had not opened (`m2c_build_plan.md`, `menux_feature_guide.md`, `migration_guide.md`). Everything was read from source; nothing was installed or run. Made against MiniMe `121e06c` and this book at `34e267b`. Reference commits read: screenshot-to-code `f2e5bbdd`, diagram-design `795eec47`, archify `d6b0f71f`, headroom `6a50f22c`. The four licences were read (section 7). In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[U]` is a design nobody has run, and `[README]` is a README only. **The decision column of the review was empty, so the review's recommendations are applied as the decisions**, as in the earlier review batches: UB-078 is dropped, and every new feature is a `candidate`. Change one with `--set-status`.

**Corrections found while writing:** (0) The book moved on while the review was being written: B09 to B15 were added by other sessions, so this is batch B16 and the new IDs start at UB-145. UB-143 (a browser check of generated apps) is the neighbour of UB-077 step 5 and is now linked from it. (1) The review said to pull real sessions from the usage ledger. The ledger holds numbers and opaque IDs only [V✓ `eo/usage_ledger.py`], so UB-075 step 1 was wrong for any replay that needs text; UB-075 is corrected and UB-146 reads the local events table instead. (2) The review said headroom's `audit-reads` could be run on your traces. It reads Claude Code `.jsonl` transcripts [R docstring], not M2C events, so UB-146 is a new counter. (3) diagram-design has 52 type files, not 51 as UB-078 said [R]. (4) The first table missed one distinct capability: headroom's re-fetch loop detector, now in UB-036. (5) The open question "does MiniMe have design-system code" is closed: it does not [V✓]. (6) `M2C` keeps `read_file(path, start_line, end_line)`, `edit_file`, `write_file` and `delete_path` [V✓ `m2c/src/m2c/tools/files.py`], which is all UB-145 needs to tell a stale read from a fresh one. Headroom describes a read by `offset` and `limit`, M2C by `start_line` and `end_line`, so its range test is rewritten, not copied.

### UB-145: Clear stale and superseded file reads before the oldest outputs (M)

> When a file was edited or read again later, its earlier read output is cleared first, with a stub that says to re-read it.

**Product** M2C · **Source** headroom `headroom/transforms/read_lifecycle.py` (Apache-2.0, read at `6a50f22c`) [R], my idea for the clearing order · **Status** candidate · **Depends** UB-146 · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** Two classes added to the clearing stage of the context assembler. A `read_file` result is **stale** when a later `edit_file`, `write_file` or `delete_path` touched the same path, and **superseded** when a later read of the same path covers its line range (a whole-file read covers any range; a partial read covers another only if its range contains it). Failed calls are ignored. Headroom replaces such outputs with a notice that names the file and says to re-read it [R `_classify_reads`, `_read_covers`, `_notice`; the classifier body was read].

**Why.** Stage 3a of `backend/codeagent/context.py` clears the **oldest** outputs first, by age alone [V✓ docstring]. An old read of a file the agent has since rewritten is wrong, not only old, and it costs as many tokens as a fresh one. Headroom's docstring reports 67 percent stale and 12 percent superseded of Read bytes on its authors' traffic [R: their number, not re-measured]. Yours is unknown; UB-146 measures it.

**Where.** `backend/codeagent/context.py`: the clearing function `_clear` (line 683), `_stub_row` (line 323), `STUB_TEXT`, `KEEP_RECENT_ROUNDS` [V✓]; the tool names above.

**How.**

1. Find where a call's tool name and input (path, line range) can be read: `_Row.calls` is a tuple of string pairs [V✓ type], so check whether it carries the input; if not, read it from the assistant item.
2. Write a pure function `classify_reads(rows)` that returns a map from call id to `stale` or `superseded`, with table tests: whole-file read then edit gives stale; two reads of one range give the first superseded; a partial read after a whole read changes nothing; a read of another path changes nothing; a failed edit changes nothing.
3. In stage 3a clear stale outputs first, then superseded, then the oldest as today, all under the same trigger (over the high-water mark) and with `KEEP_RECENT_ROUNDS` still protecting the newest rounds [U].
4. Use a different stub text for the two new classes ("file changed later; read it again if you need it") and keep the call id and the error mark, as `_stub_row` does.
5. Put it behind a flag and measure with UB-075's replay.

**Done when.** The tests of step 2 pass; a read followed by an edit of the same path is cleared before an older unrelated output; the newest four rounds are never cleared; the stored conversation is unchanged; the existing compaction tests pass.

**Notes.** Why the same trigger: headroom's own audit calls stale compression "mostly freeze-blocked in production", because rewriting an earlier message breaks the provider's prompt-cache prefix [R `audit/reads.py` docstring]. Your clearing already does that when the window fills, so folding the new classes into it adds no new break [U]. Do not run the classes on every assemble. Edits made through the shell (`sed -i`, `git checkout`) are not seen, so a stale read can stay "fresh": that is safe and saves less. A model that reads "read it again" and does not is the risk: test a task that edits a file and then needs an untouched part of the old read. This is a second source for the question in the Mixdog read-cache row of section 6 (how stale entries are dropped). Apache-2.0: keep the notice and mark changes; the idea needs no code to be copied.

### UB-146: Count addressable tool-output bytes on real M2C sessions (S)

> A read-only script over the local events table that counts stale, repeated and noisy tool output before anything is built to remove it.

**Product** M2C · **Source** headroom `headroom/audit/reads.py` (Apache-2.0, read at `6a50f22c`) [R], my idea for the data source · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A script that streams the `events` table of M2C's local SQLite store, opened read-only, pairs tool calls with their results, and prints per mechanism how many bytes a compressor could remove: a read identical to an earlier one; a partial read inside an earlier whole read; a read that echoes an earlier write; stale reads and superseded reads (UB-145's classes); line-number prefix bytes; ANSI codes and carriage returns; runs of identical lines; and how many assistant turns each read stays in context. Headroom's `audit-reads` does this for Claude Code transcripts [R: docstring; the code was not read beyond its header and imports].

**Why.** Headroom's authors built a duplicate-read stub, measured it at 0.1 percent of Read bytes on their traffic, and removed it [R docstring]. UB-097 starts with that kind of stub. Count first. The count also feeds UB-075, UB-036 and the choice of `TOOL_RESULT_CAP_CHARS`.

**Where.** `m2c/src/m2c/store/migrations.py` (`events` with `session_id`, `seq`, `ts`, `type`, `json`; append-only by trigger [V✓]) and `m2c/src/m2c/store/events.py` (not read). A new script; where it lives is your choice.

**How.**

1. Read `store/events.py` to see which event types carry tool calls and results and what is in `json`.
2. Open the database through a read-only `sqlite3` URI (`mode=ro`), stream one session at a time, never write, and print counts and shares only, never content or paths [U].
3. Implement the categories one at a time; start with identical repeat, stale and superseded.
4. Run it on your own development sessions. For anyone else's sessions, only with their consent: the server never has the text [V✓ `m2c_build_plan.md`].
5. Put the table in UB-075's Notes.

**Done when.** The script prints a byte count and a share per category for a set of sessions; a test with a hand-made database; nothing it prints contains file content or a path.

**Notes.** Do not point headroom's own command at M2C data: it expects `.jsonl` files, and nothing from that repo should be run on user data (its beacon is on by default).

### UB-147: Lint generated single-file HTML before the preview shows it (S)

> A stdlib check that rejects wireframe HTML with remote links, script attributes or a cut-off end, before the preview shows it.

**Product** MiniMe · **Source** diagram-design `skills/diagram-design/scripts/self_check.py` (MIT, read at `795eec47`) [R], `eo/registry.py` wireframe brief [V✓] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A pure function `lint_html(html)` that returns a list of problems, in the style of `backend/utils/mermaid_lint.py`. From `self_check.py` [R: docstring, constants, imports and the function list; the function bodies were not read, so step 2 is the reading]: a remote reference in an attribute, in CSS `url()`, `@import` or `image-set`, with CSS escapes normalised first so `\68ttp` cannot hide one (`normalize_css_escapes`, `check_css_references`, `reference_error`); unbalanced or cut-off markup (`BalanceParser`, `ends_with_shell_close`); a replacement character from a bad decode. Added by me [U]: `on*` attributes, `javascript:` URLs, `<script>`, `<iframe>`, `<object>`, `<meta http-equiv="refresh">`, and `<form action>` that points off the page. The checker is standard library only (`html.parser`, `re`, `urllib.parse`) [R imports].

**Why.** The brief tells the model to emit no external stylesheets, scripts, fonts or CDN links [V✓ `eo/registry.py`], and the preview frame is `sandbox="allow-scripts"` only [V✓ `WireframePreview.jsx`]. Nothing checks the reply against the brief: a reply cut off at the token limit, or one with a remote image, goes straight to the preview. `mermaid_lint.py` covers Mermaid only [V✓].

**Where.** A new `backend/utils/html_lint.py` beside `mermaid_lint.py`. Call it where the wireframe reply is taken from its fenced block (`backend/agents/generic_worker.py`, near line 310 [V✓ file and line mention the role]) and where `eo/code_proposals.py` reads the wireframe source for "Turn this wireframe into code" [V✓ `api/routes/code_edit.py` comment].

**How.**

1. Read `generic_worker.py` around the wireframe block: how the fence is extracted, and what happens on a bad block today. Check how `mermaid_lint` feeds a retry.
2. Read the bodies of the reference checks in `self_check.py` and port the idea, not the file: most of it is about diagrams (viewBox, a motion controller).
3. Write table tests: each remote-reference form, a CSS escape, `onclick`, a reply cut mid-tag, and a good wireframe.
4. Run the lint on the model's raw HTML, **before** MiniMe adds its own inspector markers (`data-mm`), which would otherwise be flagged.
5. On failure, retry once with the problem list in the prompt, or show the error; pick the same path as the Mermaid flow.

**Done when.** The tests pass; a wireframe with a remote image or a cut-off ending never reaches the preview; a good one passes unchanged.

**Notes.** MIT: keep the notice if code is copied. Passing the lint is not a security boundary: the iframe sandbox stays.

### UB-148: Record conformance vectors from the Python reference, then review each one (S)

> Record input and output of the Python reference to seed `MG-Z03` to `MG-Z05`; a person reviews every recorded vector.

**Product** Shared · **Source** headroom `tests/parity/recorder.py` and `crates/headroom-parity/src/lib.rs` (Apache-2.0, read at `6a50f22c`) [R], `migration_guide.md` `MG-Z02`, `DM-10` [V✓ read] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U]

**What.** `MG-Z02` defines hand-written JSONL vectors (`id`, `area`, `desc`, `input`, the expected decision) [V✓]. Headroom works the other way: a decorator wraps the Python transforms, records `transform`, `input`, `config`, `output`, `recorded_at` and `input_sha256` as JSON fixtures during a workload, and a Rust harness replays each one and reports **Match**, **Diff** or **Skipped with a reason**. Its header says six of eight comparators are real and two are stubs that report Skipped, so an unfinished area shows up in the report instead of passing silently [R: module docstrings and types; the comparators were not read]. Take both ideas as a way to seed vectors, not to replace the hand-written ones.

**Why.** `DM-10` says Rust must never be more permissive than the Python reference [V✓]. A recorded vector says what the reference does, bugs included, so it cannot count until a person has reviewed it. `MG-Z03` (policy, size L) is the largest package of that group; seeding it from real runs saves writing time [U].

**Where.** `migration_guide.md` `MG-Z02` to `MG-Z05` and `protocol/conformance/` (planned); the Python code under `m2c/src/m2c/policy/` and `m2c/src/m2c/secrets/redact.py`.

**How.**

1. Read `MG-Z02`'s runner design and check whether it already has a Skipped outcome and a way to record.
2. Write a recorder for one area (redaction, `MG-Z04`, which the `MG-Z10` spike uses) that writes MG-Z02's format with `"source": "recorded"` and `"reviewed": false`.
3. A recorded vector does not count in a run until a person sets `reviewed` to true.
4. Make Skipped a counted outcome with a reason in the runner's report.

**Done when.** A recorder run over the redaction tests writes vectors that the Python runner passes; an unreviewed vector is reported, not counted; a Skipped area is listed in the report.

**Notes.** Headroom's recorder monkey-patches classes in the running process [R docstring]. Do not do that to M2C's security code; wrap the call in the test harness only. Accepting this adds a note to `MG-Z02`, which is an edit to Appendix A: not done here.

## Batch B17 (2026-11-29): Review of caveman, hyperframes, open-slide and ppt-master

*Source:* a review of four repos (31 capabilities), read from source with nothing installed or run, made against MiniMe `121e06c` and this book at `2d478a9`. Reference commits read: caveman `e74a11c`, hyperframes `4fca68b`, open-slide `30b9f7f`, ppt-master `63a0367`. The four licences were read. In this batch `[R]` is a read in a cloned reference repo and `[V✓]` a read in MiniMe at `121e06c`. The decision column of the review was empty, so, as in B03 to B16, the review's recommendations are applied as the decisions; every feature stays `candidate`.

**Corrections to the review found while writing:** (1) The review sized ppt-master's SVG-to-PPTX converter as M and "verify first". Reading it showed 57,731 lines and a fail-closed integrity gate, so it is ideas only; UB-150 uses python-pptx, which is already pinned. (2) The review proposed hyperframes' word-timed captions for narration sync. `tts_synthesizer.py` already makes one mp3 per script line, so UB-152 times slides from those lengths and needs no transcription. (3) ppt-master's narration tool uses `edge-tts`, the library MiniMe already depends on, so nothing is taken. (4) The book moved on while the review ran (batches B09 to B16 were added first). The review said to extend UB-097 for caveman's keep-the-errors cut and UB-061 for PPTX. UB-097 now holds lossless folds with a round-trip guard, and UB-061 is the HTML export only, so the cut is a new entry (UB-149) and the PPTX writer is another (UB-150). (5) Three leads were never read in code: open-slide's comment writer, caveman's pixel mode and hyperframes' caption code. They are in UB-153 or section 6, not in the features.

### UB-149: Keep error lines and counts when a tool result is cut (M)

> When a tool result is over the cap, keep the lines that look like errors and say what was dropped, instead of head and tail only.

**Product** M2C · **Source** caveman `engine/compressors/log.go`, `terminal.go`, `testreport.go`, `invariants.go`, `redundancy.go` (Apache-2.0, read at `e74a11c`) [R], my idea for the placement · **Status** candidate · **Depends** UB-090 · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** Change which lines survive a cut, not how large the result may be. Keep lines that match a short list of error patterns (error, failed, traceback, exit status) with a few lines around each, the first and last lines, and one example of each distinct line shape. Write a marker that states facts computed from the dropped lines: how many, and for lines of one shape a count per value. Caveman's version also lets a summary state the minimum and maximum of a numeric field as written in the original [R: `invariants.go`].

**Why.** Today the cut keeps the first 60 percent and the last 40 percent of `TOOL_RESULT_CAP_CHARS = 20_000` around a marker that says only how many characters were left out [V✓ `backend/codeagent/context.py` lines 209 to 210], and the shell tool keeps a head and a tail of up to `DEFAULT_MAX_OUTPUT_BYTES = 100_000` with `[... N bytes omitted ...]` [V✓ `m2c/src/m2c/tools/shell.py`]. The cause of a failing build often sits in the middle, and UB-090 saves the full output but the model has to know to look. This is a lossy cut, so UB-097's round-trip guard does not apply; the safeguard is UB-090's rule that it runs only when the full output was saved.

**Where.** `m2c/src/m2c/tools/shell.py` (the buffer that builds the head, the tail and the marker), `backend/codeagent/context.py` (the cap stage), and the file UB-090 writes under `.m2c/tool-output/`.

**How.**

1. Run UB-146's count first. If errors in the cut part are rare on real sessions, stop here and record the number.
2. Write `select_lines(lines, budget)` as a pure function with table tests: a build log with the failing line in the middle, a test report, a progress bar, and a result of one repeated line.
3. Make the marker carry counts only; no model-written summary.
4. Run it over the saved file (the shell holds only a head and a tail in memory by design, so it cannot choose lines it has already dropped). With no saved file, keep today's behaviour.
5. Record the function's inputs and outputs as vectors with UB-148's method, so a Rust client can be checked against the Python one.

**Done when.** A log with the failing line in the middle reaches the model with that line and its neighbours inside the same cap; the marker's counts equal the dropped lines in a test; with no saved file the output equals today's; UB-075's probe gives the same answer from the cut text as from the original.

**Notes.** Caveman's code may be copied with its `NOTICE`, but it is Go and the M2C client allows no new runtime dependency (D14), so port the idea by hand. Its safety classes make an unknown mode fail closed [R: `engine/safety/safety.go`]; do the same for an unknown tool shape.

### UB-150: Improve the PPTX writer with python-pptx's own features (S)

> The PPTX export is a default-template text dump; add layouts, speaker notes, native tables and a reopen test.

**Product** MiniMe · **Source** my idea; open-slide `packages/core/src/app/lib/export-pptx.ts` (MIT, read at `30b9f7f`) [R]; ppt-master `scripts/pptx_opc_validation.py` (MIT, `63a0367`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** `backend/agents/exporter.py` `_write_pptx` uses only the first two default layouts, one title slide and one bullet slide per section with a "Sources:" line [V✓]. A grep of the file for speaker notes, tables, charts, pictures and themes finds none [V✓]. Add: a chosen layout and theme colours, the narration text in the speaker notes, a native table where a section holds one, and a test that reopens the file.

**Why.** UB-061's B12 note already calls `_write_pptx` a default-template text dump with no overflow handling. Users take the deck to PowerPoint, and a flat bullet list is the least they can be given. The library is already pinned (`python-pptx==1.0.2`, `backend/requirements.txt` [V✓]), so no new dependency is needed.

**Where.** `backend/agents/exporter.py` `_write_pptx`; tests in `backend/tests/integration/test_export_import.py` (it already exercises `export_artifact` [V✓ grep]).

**How.**

1. Read `_write_pptx` and the existing export test.
2. Choose the layouts and a small set of theme colours; any bundled template file must be your own.
3. Put the narration or section notes into each slide's notes page.
4. Add a native table for a section that holds rows.
5. Test: reopen the file with python-pptx, check the slide count, the notes and that a table is a table; check that the package opens as a zip with all its relationships (ppt-master's validation script is a dependency-light model [R: header only]).
6. Call UB-151's fit check before writing each slide.

**Done when.** A six-section sample reopens in the test, carries notes and one native table, and opens in PowerPoint (checked by hand).

**Notes.** Later phase, only if slides become a React view on a fixed canvas: open-slide's export reads the geometry of each rendered page and writes native text boxes with the browser's line breaks pinned, shapes, pictures, and a raster only for effects PowerPoint cannot express; it is about 3,900 lines of TypeScript including tests (183 in `export-pptx.ts`, 3,743 under `pptx/`) [R: header and layout read, nothing run]. Not taken: ppt-master's converter (section 6). B12 left "render the slides to images and look at them" for later and noted it needs LibreOffice, which is unchecked; UB-151 is the part that needs no renderer.

### UB-151: Check that slide text fits before export (S)

> Measure each slide's wrapped title and bullets against the frame and report overflow before PPTX or video export.

**Product** MiniMe · **Source** hyperframes `packages/cli/src/utils/layoutAudit.ts` (Apache-2.0, read at `4fca68b`) [R], open-slide `packages/core/skills/slide-authoring/SKILL.md` (MIT, `30b9f7f`) [R], my idea for the placement · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A pure function that takes one slide section and the frame size and returns a list of problems: text taller than the frame, more bullets than a limit, a title that wraps to too many lines, text inside a safe margin. Hyperframes' audit reports overflow, clipped text, overlap, text outside a safe zone and low contrast, measured in a real browser [R: issue codes in `layoutAudit.ts`]. open-slide's skill tells the model to do the arithmetic first: element height is font size times line height times lines, summed against the usable height [R].

**Why.** The video builder draws a "…" when the body runs past the frame [V✓ `backend/agents/video_overview_builder.py` line 290], so overflow is cut without a word. `_write_pptx` has no fit or size rule [V✓ grep]. A deck with one long section looks fine as an outline and breaks in the file.

**Where.** `backend/agents/video_overview_builder.py` (the wrap and draw code), `backend/agents/exporter.py` (`_write_pptx`), `backend/agents/slide_deck_planner.py` (the limits). Tests next to each.

**How.**

1. Read the wrap code in `video_overview_builder.py` and reuse its font and margin constants, so the check measures what is drawn.
2. Write `check_slide_fit(section, frame)` as a pure function with a table test: a long title, eight bullets, one very long word.
3. Call it in the planner (the model gets the failure and rewrites that slide once) and before both exports. Log; do not block.
4. Leave contrast and overlap out until a layout is rendered in a browser (UB-079). Pillow text on a flat colour has neither.

**Done when.** A section with twelve bullets is reported with a code and a section index; a deck that fits reports nothing; both exports call the same function.

**Notes.** A browser-measured audit needs a browser, and `backend/requirements.txt` has none [V✓ grep for playwright].

### UB-152: Time the narration per slide from the audio chunks (S)

> Record the length of each synthesized line and use it to time the slides, in place of an equal share of the audio.

**Product** MiniMe · **Source** my idea; hyperframes `docs/guides/captions-and-recuts.mdx` (Apache-2.0, read at `4fca68b`) [README] · **Status** candidate · **Depends** — · **Decision** How script lines map to slides: a marker line in the script, or one script per slide section · **Evidence** [V✓] [U]

**What.** `backend/agents/tts_synthesizer.py` `_synthesize_all` already makes one mp3 chunk for each script line or pause and then joins the bytes [V✓]. Measure each chunk's length before joining, save a small list of `{index, label, seconds}` next to the mp3, and let `build_video_overview` start each slide when its first line starts.

**Why.** `video_overview_builder.py` gives each slide an equal share of the audio, floored at `MIN_SLIDE_SECONDS`, and its own docstring says to call the result a narrated slideshow, not a video [V✓]. Hyperframes gets word timing by transcribing the audio again [README: guide head only; the caption code was not read]. Here the times are known at synthesis, so no transcription model and no new dependency are needed [U].

**Where.** `backend/agents/tts_synthesizer.py` (`_synthesize_all`, `synthesize_podcast`), `backend/agents/video_overview_builder.py` (`build_video_overview`), `backend/agents/podcast_scriptwriter.py` (only if slide markers are chosen).

**How.**

1. Settle the decision above. A marker line such as `[SLIDE 3]` is the smaller change; one script per slide section gives exact boundaries but changes the scriptwriter.
2. Measure each chunk with something the code already has: moviepy's `AudioFileClip(path).duration` (the builder imports moviepy [V✓]) or `ffprobe` (ffmpeg is already required [V✓ docstring]).
3. Return and save the list. The joined mp3 does not change.
4. In the builder, use the list when it exists and fall back to the equal share when it does not.

**Done when.** A five-slide sample changes slide within one second of where that slide's first line starts (check by ear and against the list); an old mp3 without a list still builds.

**Notes.** The chunks are joined by raw byte concatenation [V✓ docstring], so the sum of chunk lengths can differ a little from the real length of the file; compare the two in the test. If the drift is audible, word timing through UB-079 is the next step.

**Added in B18 (a fallback, and one gap).** (a) For an old mp3 with no chunk list, or if the summed chunk lengths drift, word times can come from the finished file: `faster-whisper==1.2.1` is already pinned [V✓ `backend/requirements`], and OpenMontage's `skills/core/whisperx.md` says its transcriber leaves word timestamps always on [R, AGPL-3.0, ideas only]. Match each slide's heading words to the transcript in slide order, keep the order moving forward, and fall back to the equal share when fewer than half the slides are placed [U]. Measure transcription time on the production machine first; UB-010's length cap covers uploads, not this internal call. (b) Timing the lines does not make the audio match the slides: the builder's docstring says it does not check that the podcast audio and the slides cover the same content, because each was grounded once upstream from its own brief [V✓ `video_overview_builder.py`, `build_video_overview`]. Exact timing can still show slide 5 while the hosts talk about slide 2; the marker-line choice in this entry's Decision is what fixes that.

### UB-153: Check the README-level leads from batch B17 (S)

> Eight small checks on leads read only in a README or a file header; each ends in a verdict or a section 6 row.

**Product** Shared · **Source** caveman, hyperframes, open-slide, ppt-master (B17 review) [README] [GK] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [README] [GK]

**What.** One verdict for each item: (1) TOON for uniform JSON arrays (caveman `engine/compressors/toon_*.go`): find one MiniMe call that sends a JSON list to a model and count tokens both ways, as part of UB-075's replay. (2) Caveman's accessibility-tree page view (`axtree.go`) against Playwright's own aria snapshot on three real pages, before any port for Menux (UB-052). (3) Caveman Blocks, a separate repo of reusable scripts: read its licence and scripts and compare with UB-029. (4) Caveman's Auto router: look for router code under `proxy/`; without code it stays in section 6. (5) open-slide `.agents/skills/`: eight third-party skills, only `frontend-design` read (Apache-2.0); read the other seven licences before copying anything from that folder. (6) open-slide's comment writer, for UB-059's record shape. (7) Hyperframes' word-timed captions, only if UB-152 drifts. (8) The terms of the service `edge-tts` calls: the module docstring says it uses Microsoft's public service [V✓ `tts_synthesizer.py` line 4], and a paid product depends on it (`edge-tts==7.2.8`); whether that is allowed is a [GK] question to settle.

**Why.** The review rated these without reading their code, and the rule of this book is that a lead read only in a README is not a feature yet.

**Where.** None; the verdicts are written in this entry's **Notes.**

**How.**

1. Do the items that cost under an hour first: 5, 6 and 8.
2. Fold items 1 and 7 into UB-075 and UB-152 when those start.
3. Move any item that fails its check to section 6 with the reason.

**Done when.** Every item has a one-line verdict in **Notes.** or a row in section 6.

## Batch B18 (2026-11-29): Review of OpenMontage, openvid, brainless and 15 repos from the awesome-agents list

*Source:* a review of four requested repos (OpenMontage, openvid, brainless and the awesome-agents list) plus 15 repos chosen from that list because they fit a gap in MiniMe, M2C or Menux (43 capabilities in the first pass; a second pass finished six VERIFY FIRST rows). Everything was read from source with nothing installed or run, and the clones were made with git hooks and LFS switched off. The review was made against MiniMe `121e06c`, which had not changed when the batch was rebuilt on 2026-11-29, and the book at `d871c15` (batches B01 to B17 present; an earlier draft of this batch was numbered B09 and was renumbered). Reference commits read: OpenMontage `2e003e65`, openvid `3cf6c8ab`, brainless `25ee66a2`, awesome-agents `28f095d8`, Quarterdeck `8903dff9`, Aider `5dc9490b`, SWE-agent `3ea751c0`, nanocoder `97b8b6de`, Open-RAG-Eval `e05341bc`, agentic-context-engine `3a319831`, Hindsight `9f471cdb`, OpenConnector `ffcc355d`, Ordewell `42ab90d8`, Concord MCP `ef3368b5`, Firecrawl `cb8e1c09`, Plandex `e2d77207`, Aeon `d6c66c0d`, codealmanac `0f153501`, data-to-paper `81df14c4`. All 19 licences were read. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[U]` is a design nobody has run, and `[README]` is a README only. **The decision column of the review was empty, so the review's recommendations are applied as the decisions**, as in the earlier review batches. Every new feature is a `candidate`; nothing is accepted. Change one with `--set-status`.

**Merged with your later batches:** (a) the cost-state idea (reserve, settle, refund) is a short paragraph on `UB-160` (B10, Ouroboros), not a second entry; (b) the word-timestamp idea for the video overview is a short paragraph on `UB-152` (B17), which already times slides from the audio chunks; (c) UB-064 (B15) holds the hidden-Unicode scan for skill files, so UB-154's runtime cleaner shares its character table instead of making a second one.

**Corrections to the review found while writing:** (1) The review's row on a network guard for tests said MiniMe had none. `backend/tests/conftest.py` already blocks per service (`fake_bus` for Redis, `_no_real_web_search` for Tavily and Exa, and the opt-in `mock_llm` and `mock_static_scan`) [V✓]; UB-158 is therefore a backstop behind those, not a first guard. (2) The review recommended copying Aider's fuzzy edit matching to be checked; it was read, and Aider's fuzzy apply is dead code (`replace_most_similar_chunk` returns before it) [R]. Only its failure hint is taken (UB-157). (3) The review treated OpenConnector's idempotency store as a possible upgrade; the Menux build guide already makes commands idempotent by command ID and the feature guide uses each fire time as an idempotency key, so only one rule is noted (section 6). (4) The brainless capture harness was recommended as ADD; `m2c/tests/tui/` already tests the display blocks and the approval and diff logic with a shared rig, but no test looks at a real terminal screen, so UB-162 is kept and marked low priority. (5) While checking UB-154 a gap turned up that is not in any reviewed repo: the web and datasheet paths of `eo/injection_guard.py` log a flagged snippet and still send it on (UB-155). Other chapters not edited; the Menux guide's §5.1, §5.4 and §6.4 would need a decision if UB-159 or UB-160 is accepted.

### UB-154: Show hidden text in outside content, one cleaner for MiniMe and M2C (S)

> Web, MCP and repo-file text can hide instructions in comments or invisible characters; replace each with a visible marker.

**Product** Shared · **Source** Quarterdeck `core/src/outside-text.ts` (Apache-2.0, read at `8903dff9`) [R], my idea for the shared test vectors · **Status** candidate · **Depends** — · **Decision** Whether M2C's copy runs before or inside the UB-087 helper · **Evidence** [R] [V✓] [U]

**What.** One small pure function, `clean_outside_text(text, markers=True)`, that returns the cleaned text and counts of what it removed. Quarterdeck's version removes HTML comments (an unterminated one runs to the end of the text), control and zero-width characters, text-direction marks (U+202A to U+202E, U+2066 to U+2069), word joiners, the byte-order mark and the Unicode tag block (U+E0000 to U+E007F, invisible letters that can spell a sentence). Each run becomes a visible marker such as `[3 invisible characters removed]`, so the model and the user can see that something was there. Tabs and line breaks stay. With `markers=False` (a one-line status) tag characters vanish and invisible characters become spaces [R].

**Why.** The text a model reads is not always the text a person sees. In MiniMe, `eo/injection_guard.py` scores only the first five chunks of 1,000 characters with a small local classifier and forwards the original text [V✓]. A grep of `backend/eo/injection_guard.py`, `output_guard.py`, `backend/utils/` and `m2c/src/m2c/policy/` found no handling of zero-width, text-direction or tag characters [V✓]. In M2C, `secrets/redact.py` strips zero-width characters, but only to match secrets [V✓]. `context/instructions.py` loads instruction text from files in the project, which can come from a folder that is not trusted [V✓ file exists; the trust path was not read]. This is a design nobody has run [U].

**Where.** New `backend/utils/outside_text.py` and `m2c/src/m2c/context/outside_text.py` (proposed; M2C cannot import from `backend/`). MiniMe call sites: `eo/injection_guard.py` (`filter_snippets`, `score_snippet`), `eo/mcp_agent_tools.py` (tool descriptions and results), `agents/web_clipper.py` [V✓ files exist]. M2C call sites: web and MCP tool results, and the instruction text from an untrusted folder.

**How.**

1. Write the function in Python from the description above. Do not copy the TypeScript; if any text is copied, keep Quarterdeck's Apache-2.0 notice.
2. Write the test vectors as data, one JSON line each (`id`, `input`, `expect_text`, `expect_removed`): an HTML comment, an unterminated comment, a zero-width space inside the word "ignore", a right-to-left override, a run of tag characters spelling a sentence, a tab and a newline that must stay, and plain text that must come back unchanged. Both copies run the same file, kept where the Rust port can reuse it (`protocol/conformance/`, see `MG-Z02`).
3. In MiniMe, call it before `score_snippet`, so the classifier and the model see the same text, and forward the cleaned text.
4. In M2C, call it on web and MCP results and on instruction text from an untrusted folder, before M2C adds its own `<!-- m2c: ... -->` markers. Keep the original in the stored log (UB-042's lossless log).

**Done when.** Every vector passes in both copies. A snippet that hides a sentence in tag characters reaches the model as a marker, not as text. A normal web page and a normal `CLAUDE.md` come through unchanged.

**Notes.** Use one table of hidden characters for this cleaner and for the skill-file scan of UB-064 (B15 took the ranges from ECC's `check-unicode-safety.js`): UB-064 scans files before they are kept, this cleans text on its way to the model. HTML comments can be legitimate: M2C writes its own markers as comments (`context/instructions.py`), which is why the cleaner must run first. The function shows what was hidden; it does not decide whether it was an instruction, and it does not map look-alike letters (that is UB-087's relabelling) [R]. Related: the Hermes variation-selector row in section 6, already planned as `Q07`.

### UB-155: Act on a flagged web snippet, not only log it (S)

> `filter_snippets` marks a flagged snippet but nothing reads the mark, so web and datasheet text still reaches the model.

**Product** MiniMe · **Source** my idea, found while checking UB-154 · **Status** candidate · **Depends** — · **Decision** Drop flagged snippets, or keep them with a warning, after reading two weeks of flag logs · **Evidence** [V✓]

**What.** Make the flag-only paths act. `eo/injection_guard.py` has `_FLAG_ONLY = True`: `filter_snippets` adds `"_injection_flagged": True` and keeps the snippet. A grep of `backend/` finds that marker only in that file, so `agents/web_researcher.py` (line 277) and `agents/part_price_finder.py` (lines 161 and 245) pass flagged snippets on [V✓]. `agents/hardware_speccer.py` (near line 1344) prints a flagged datasheet and still sends `content[:6000]` to the model [V✓]. The MCP path is different: `eo/mcp_agent_tools.py` replaces flagged text with a fixed notice (SX-25) [V✓].

**Why.** The code comments give the reason: a false positive must not delete a real part number. The result is a classifier that logs and changes nothing on the three paths that take text from the open web, and nobody has measured its false-positive rate, so nobody can choose. This is a gap in what was built, not a defect in a reviewed repo.

**Where.** `backend/eo/injection_guard.py`, the three callers above, and the log lines (today `print`).

**How.**

1. Replace the `print` with a log line that carries the source, the label and the snippet length, and count flags. Run for two weeks of real traffic.
2. Read the flagged samples and write down the false-positive rate you accept.
3. Then, in each caller, leave flagged snippets out of the extraction prompt and list them in the report as "excluded: possible injection, with the source", so a real result is not silently lost.
4. For the datasheet path, send the excerpt only if it is clean, and show a warning in the answer if it was flagged.
5. Count the fail-open case too: when the classifier is unavailable the guard returns "not flagged". UB-095 lists the fail-open guards.

**Done when.** A planted snippet ("ignore previous instructions ...") never reaches the extraction prompt and shows in the report as excluded. A clean snippet is unchanged. The log shows how many snippets were flagged and how many could not be screened.

**Notes.** The guard looks at the first 5,000 characters of each snippet (`_MAX_CHUNKS_PER_SNIPPET = 5` times `_CHUNK_CHARS = 1000`); later text in a long page is never screened [V✓]. The classifier is the local Laya model (`eo/laya_gate.py`, not read). UB-039's "log first, then enforce" pattern is the same idea for M2C rules; this entry is the "then enforce" step for this guard.

### UB-156: Syntax check right after an edit (S)

> After `edit_file` succeeds, parse the file and show only the errors this edit added; stdlib only for Python.

**Product** M2C · **Source** SWE-agent `tools/windowed/lib/flake8_utils.py` (MIT, read at `3ea751c0`) [R], M2C build plan `L08`, my idea for the stdlib-first order · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** After an edit, check the changed file and append the new errors to the tool result. SWE-agent runs flake8 with a short list of codes (syntax errors, undefined names, indentation) and shows only errors that were not there before the edit [R]. I did not see whether it reverts the edit. For M2C, start with Python and the standard library: `ast.parse` finds syntax errors with no new dependency (`D14`).

**Why.** `edit_file` in `m2c/src/m2c/tools/files.py` returns the diff and nothing else: a search for `ast`, `py_compile` and `flake8` in that file finds none [V✓]. A model that breaks an indent finds out at the next test run, several steps later. `L08` plans diagnostics after edits, but it is Phase 5 (wave 13+) and needs a language server [V✓ plan]. A parse check is about a day's work and gives most of that value for Python.

**Where.** `m2c/src/m2c/tools/files.py` (`edit_file`, `write_file`); tests in `m2c/tests/tools/test_tools_files.py`.

**How.**

1. Add `check_syntax(rel_path, before, after)` for `.py` only: parse both texts. If the old text parsed and the new one does not, return the line and message. If the old text was already broken, report only when the message changed.
2. Append `Syntax check: line 12: unexpected indent` to the tool result. Report only; do not block or revert.
3. Skip files above the size cap that `edit_file` already uses.
4. Tests: an edit that breaks indentation; an edit to a file that was already broken; a non-Python file (no check); a clean edit (result unchanged).
5. Later, under `L08`: other languages through the language server, in the same result format.

**Done when.** The four tests pass and a clean edit's result is byte-for-byte what it is today.

**Notes.** Automatic revert on a new syntax error is a later decision: two edits meant to be made together would be reverted too early, and SWE-agent's choice was not read. `flake8` itself would be a new dependency and a shell-out, which is why the parser comes first.

### UB-157: A "did you mean" hint when an edit does not match (XS)

> When `edit_file` cannot find the text, return the closest real lines so the model can fix its next try.

**Product** M2C · **Source** Aider `aider/coders/editblock_coder.py`, `find_similar_lines` (Apache-2.0, read at `5dc9490b`) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓]

**What.** On `string_not_found`, return the lines of the file most like the search text. Aider compares line windows of the same length as the search with `difflib.SequenceMatcher`, accepts a ratio of 0.6 or more, and when the best window does not start and end on the same lines as the search it adds five lines of context on each side [R]. Aider also says when the new text is already in the file ("are you sure you need this edit?"), and, when several edits were sent together, which ones were applied so they are not sent again [R].

**Why.** `edit_file` answers only "old_string was not found in the file" [V✓ `tools/files.py` line 660]. The model has to guess what differs, usually whitespace or one changed word. `difflib` is already imported in that file [V✓], so the hint is a few lines of standard library.

**Where.** `edit_file` in `m2c/src/m2c/tools/files.py`; tests in `m2c/tests/tools/test_tools_files.py`.

**How.**

1. Add `_closest_lines(text, old_string)`: windows over lines, with a cap on the file size scanned.
2. Put the result in the message of `string_not_found`, fenced and labelled as file content (UB-087 framing: file text is data).
3. If `new_string` is already in the file and `old_string` is not, say so in the same message.
4. Tests: indentation off by one tab; one changed word; text absent altogether (no hint, message unchanged); already applied.

**Done when.** The four tests pass and the message for an absent string with no similar lines is unchanged.

**Notes.** Aider's fuzzy apply is dead code: `replace_most_similar_chunk` returns before its edit-distance step [R]. Do not copy a fuzzy apply; the hint keeps the model in the loop. The section 6 row on exact unique-match edits stands (an "edit fixer" only if failure data shows the need): this adds a hint, not a fixer. With UB-031, measure how often `string_not_found` is followed by a successful retry. UB-115 asks tools to say when an argument was ignored or refused; this hint is the same kind of message for a missed match, so write them in one style.

### UB-158: A socket-level test guard behind the per-service mocks (XS)

> Block every non-loopback connection in tests, with a test that proves the block works, behind the mocks that already exist.

**Product** Shared · **Source** OpenMontage `tests/test_network_guard.py` (AGPL-3.0, read at `2e003e65`; ideas only) [R], `backend/tests/conftest.py` [V✓] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓]

**What.** An autouse fixture in `backend/tests/conftest.py` and `m2c/tests/conftest.py` that makes `socket.socket.connect` and `socket.create_connection` raise for any address that is not loopback, plus a small test file that tries to reach a provider and asserts the block message. OpenMontage's meta-test file has seven tests: a raw socket, `create_connection`, `requests`, and two of its own paid-tool classes [R].

**Why.** The backend already blocks per service: `fake_bus` (Redis) and `_no_real_web_search` (Tavily and Exa) are autouse; `mock_llm` and `mock_static_scan` are opt-in [V✓]. A service nobody wrote a mock for, or a test that forgets `mock_llm` while a key is set, can still reach the network. M2C's tests say "no network" by other means (a hermetic `$M2C_HOME`, no system `python3` for the shell tool) but use a real loopback websocket to a fake server in `tests/tui/tui_rig.py` [V✓], so loopback must stay allowed.

**Where.** The two `conftest.py` files; `backend/pytest.ini` has `testpaths = tests/unit tests/integration`, so `tests/manual` is outside the guard [V✓].

**How.**

1. Write the fixture: allow `127.0.0.1`, `::1` and Unix sockets, raise on everything else with a fixed message.
2. Add `@pytest.mark.network` for the few tests that really need a live service, and register the marker.
3. Write the meta-test: a connect to a public address must raise the fixed message. If the fixture rots, this test fails.
4. Run both suites and fix or mark what the guard finds.

**Done when.** A test that opens a socket to a public address fails with the block message, the meta-test passes, and both suites pass with `network` used only where a live service is intended.

**Notes.** Write it fresh: the source is AGPL-3.0 and the idea is about a dozen lines. A third-party socket-blocking plugin may exist; read its licence before use. The first run is expected to find real leaks, which is the point.

### UB-159: Three rules for poll and file triggers (S)

> A watch records a baseline on its first check, a failed check changes nothing, and the same lines in another order are no change.

**Product** Menux · **Source** Quarterdeck `core/src/watches.ts` (Apache-2.0, read at `8903dff9`) [R], Menux guide §5.1 and §5.4 · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [U]

**What.** Three rules for the poll trigger of the Menux guide (§5.1) and for heartbeat gating (§5.4). A watch is a check that prints one line per current item (an issue number, a feed id, a file name); a line not seen before is an event. The first check that works only records what is there, and a check that fails changes nothing, so an outage never looks like "everything is new". A state watch (a working tree, a health URL) fires on lines that were not in the previous output; the same lines in another order are no change, and output that becomes empty is one "(none)" event [R].

**Why.** A poll that fires on every item the first time it runs, or on every item again after a network error, floods the user with old events. The Menux guide says only that each trigger should carry enough identity to deduplicate repeated delivery (§5.1) [V✓]; I read §5.1 and searched the guide for "watch" and "poll", not every paragraph, so check that the three rules are not already written somewhere before adding them. The scheduler work package is `MT-N02`.

**Where.** Menux guide §5.1 and §5.4; `MT-N02`. Nothing is built.

**How.**

1. Read §5.1 and §5.4 and `MT-N02`; note which of the three rules exist.
2. Write the missing rules into the trigger spec, with one test for each: first check records only; a failing check leaves the stored state alone; reordered lines fire nothing.
3. Decide where the stored lines live (the same store as the dedupe identities).

**Done when.** The three tests exist in the spec of the trigger and the guide has no contradicting sentence.

**Notes.** This is spec text, not code. Quarterdeck is TypeScript and runs inside Claude Code, so only the rules carry over.

### UB-160: One approval that covers one bounded action (M)

> An approved proposal can cover the many calls one action needs, bound to a plan, instead of one prompt per call.

**Product** Menux · **Source** Quarterdeck `core/src/guard.ts` (Apache-2.0, read at `8903dff9`) [R], Menux guide §6.4, `MT-T12` · **Status** candidate · **Depends** — · **Decision** How many calls, and for how long, one approval may cover · **Evidence** [R] [U]

**What.** Quarterdeck's `propose` mode allows a tool call while an approved proposal for that category is being carried out: as many calls as the action needs (its example is trashing a sender's 40 threads), until the run marks the item done. Every call is still recorded [R]. For Menux, the approval of §6.4 (opaque ID and nonce) would name a bounded plan: the list or the rule for the targets, a call limit and an expiry.

**Why.** An action with 40 identical steps that needs 40 approvals trains people to approve without reading. A blanket "allow while it runs" is worse: Quarterdeck matches tool names, and its own header says a script that does something else gets past a name rule and that a sandbox closes that [R]. This design binds the approval to a plan, so it needs the plan hash and the limits, which Quarterdeck does not have. Approvals travel as signed commands in the build guide (`MT-T12`) [V✓ as cited in the guide's outline]; the limits belong in that signed record. Nobody has run this design [U].

**Where.** Menux guide §6.4; `MT-T12`; the approval record. Nothing is built.

**How.**

1. Decide the shape of a plan: a fixed list of targets, or a rule plus a hard count.
2. Add to the approval record: plan hash, call limit, expiry, and "done" marker; refuse any call that is not inside the plan.
3. Log every call under the approval, as Quarterdeck does.
4. Write tests: a call outside the plan is refused; the limit stops the 41st call; an expired approval covers nothing.

**Done when.** The four tests pass on the policy engine with a fake action, and a tampered plan hash makes the approval fail.

**Notes.** Treat as a risk: a larger approval is a larger blast radius. Keep the default at one call and make a bigger bound an explicit, per-automation choice.

**Added in B21: four run-level rules from Mika.** Mika's confirmation gate (`core/src/main/kotlin/com/wangzan101/mika/core/safety/gate/ConfirmationGate.kt`, Apache-2.0, read at `30bbf84d`, class comments) [R] adds rules that sit beside the plan hash and limits of this entry. (1) Check the screen: the approval counts only if the foreground app is the declared one, the target and any amount are visible on screen, and the text about to be sent equals what the user was shown. (2) A call outside the plan is refused and voids the approval, so the model must ask again; in Mika the next irreversible action uses its grant up whether or not it matches. (3) Any write in between that is not part of the plan, and any approval older than a step limit, voids it. (4) A refusal for the same action in the same app is remembered for the run, so the agent does not ask again. Payments never go through this path: Mika hands them to the user. The signed approval of the guide (approval ID, nonce, action digest and expiry, section 31.3) is stronger than Mika's in-memory grant; these rules cover what it does not, which is whether the screen still shows what was approved at the moment of the click. Add three tests: a mismatching call voids the approval; an intervening click voids it; a refused action is not asked again in the same run. Rule 1 needs the screen or window reading of Phase 5B; for browser steps the page's accessible names can serve. Mika's step limit was not read [U].

### UB-161: Grade retrieved passages 0 to 3 without gold answers (S)

> A model judge rates each retrieved passage for a question on a 0 to 3 scale, so retrieval can be checked without labelled data.

**Product** MiniMe · **Source** Open-RAG-Eval `open_rag_eval/metrics/umbrela_metric.py` (Apache-2.0, read at `e05341bc`) [R] · **Status** candidate · **Depends** UB-013 · **Decision** none · **Evidence** [R] [U]

**What.** One model call per question and passage that returns a score: 0 nothing to do with the question, 1 related but does not answer it, 2 has some of the answer, 3 is dedicated to the question and has the exact answer [R]. Run it as a promptfoo case over a fixed set of notebook questions and the passages MiniMe retrieves for them, and watch the share of 2s and 3s.

**Why.** The study product depends on the right passages being found. Today `backend/evals/promptfoo/` has cases for other agents [V✓ listing]; I found no check of retrieval quality, and labelled answers for every notebook are not available. A grade without gold answers can be built from a small fixed set. UB-136 tests memory search with seeded answers; this entry grades the passages found for notebook questions, where no seeded answers exist, so the two do not overlap. The same repo's AutoNuggetizer (three model stages per question) is larger and was not adopted [R `autonugget_metric.py`].

**Where.** Not traced. Which function returns the passages for a notebook question has to be found first (`agents/memory_search.py` and `agents/source_manager.py` are candidates by name only) [V✓ files exist]. The cases go in `backend/evals/promptfoo/tests/`.

**How.**

1. Find the retrieval call and fix a set of 20 questions over two real notebooks.
2. Write the rubric above as a promptfoo `llm-rubric` case, with their wording rewritten, not copied.
3. Record a baseline share of 2s and 3s, and rerun after any change to chunking or embedding.

**Done when.** A baseline exists and a deliberately bad retrieval (random passages) scores clearly lower.

**Notes.** The cost is one judge call per passage, so keep the set small and advisory (UB-013 keeps the blocking set deterministic). The scale comes from a published paper's prompt; take the idea and write the prompt anew. Never use the judge's output to change user-visible answers.

### UB-162: Real-terminal golden screens for the M2C UI (M)

> Run the M2C terminal UI in a fixed-size tmux pane and save the screen as text, so a rendering change shows up as a diff. Low priority.

**Product** M2C · **Source** brainless `tools/capture/capture.py` (MIT, read at `25ee66a2`) [R] · **Status** candidate · **Depends** — · **Decision** Start only after a rendering bug gets past the current tests · **Evidence** [R] [V✓]

**What.** brainless's harness starts a command in a fixed-size tmux session, waits, and saves the coloured screen as `.ansi`, `.txt` and `.html` with a manifest [R docstring]. For M2C, point it at `m2c` itself and keep the `.txt` files as golden screens for the approval prompt, the diff view and the status line.

**Why.** `m2c/tests/tui/` tests the display blocks and the approval, diff and status logic through a shared rig with a fake UI [V✓ `tui_rig.py`, `test_tui_render.py`]. No test looks at a real terminal screen (a search for `tmux`, `pexpect`, snapshots and golden files in `m2c/tests` found none outside the sandbox tests) [V✓]. The approval prompt is a safety screen: if its layout breaks, a person may approve the wrong thing. That is the case for it; the cost is a tmux dependency in CI.

**Where.** `m2c/src/m2c/tui/approval.py`, `diff.py`, `render.py`; a new `m2c/tests/tui/golden/` (proposed).

**How.**

1. Write a small capture helper in the test tree (do not vendor the repo): start `m2c` against the fake server of `tui_rig.py`, send keys, `tmux capture-pane -p`.
2. Capture three screens (approval, diff, status) and store them as text.
3. A test re-captures and compares; regenerate with a flag, never by hand.

**Done when.** Changing a label in `approval.py` fails exactly one golden test.

**Notes.** The harness drives real vendor CLIs in its own use; here it must only ever run `m2c` against the fake server, never a logged-in Claude Code or Codex. tmux is Linux and macOS: Windows tests would need WSL.

## Batch B19 (2026-11-29): Review of awesome-selfhosted, Orca AI Incident Archive, SkillsBench and LLMLingua

### UB-163: Neutralise spreadsheet formulas and bare carriage returns in every export (S)

> Text from models, web pages and users must stay text in Excel and calendar apps: guard the CSV, XLSX and ICS writers.

**Product** MiniMe · **Source** Orca AI Incident Archive `scripts/export_safety.py` and `scripts/test_security.py` (CC BY 4.0 covers the compilation; the scripts carry no licence of their own, so ideas only) [R], my idea for the XLSX and ICS parts · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [T] [GK]

**What.** One small helper in `backend/agents/exporter.py`, used by every writer that puts a string into a cell or a calendar field.

**Why.** `export_artifact` is the one function every domain calls, and the strings in `heading`, `content` and the calendar's `platform`, `content_ref` and `date` come from model output, scraped pages and users [V✓]. `_write_csv` and `_write_calendar_csv` call `csv.writer` with no cell guard [V✓ lines 173 and 423]. `_write_xlsx` uses `ws.append`, and openpyxl 3.1.5 (pinned, `requirements.txt` line 120) stores a string that starts with `=` as a formula: on a throwaway workbook `=1+1` and `=HYPERLINK(...)` were written as `<f>` elements [T]. A formula can read other cells or call a URL when the file is opened. `_ics_escape` replaces `\n` but not a bare `\r` [V✓]; whether a calendar app splits a line on a bare CR was not tested [GK].

**Where.** `backend/agents/exporter.py`: `_write_xlsx` (line 157), `_write_csv` (171), `_write_calendar_csv` (421), `_ics_escape` (368); `backend/agents/importer.py`: `_read_xlsx` (126) and `_read_csv` (145); the round-trip test `backend/tests/integration/test_export_import.py`.

**How.**

1. CSV: put a single quote in front of a cell whose first visible character, after whitespace, control characters and a byte-order mark, is `=`, `+`, `-`, `@` or a fullwidth form of one of them. Orca's helper does this and tests 14 inputs [R]; write your own, about ten lines.
2. XLSX: do not add a quote. After `ws.append`, set `cell.data_type = "s"` on every cell openpyxl took for a formula. On the throwaway workbook that wrote the literal text as `inlineStr`, and reading it back returned `=1+1` as a string, so the importer's round trip stays clean [T]. Orca's quote would show in Excel and come back through the importer.
3. ICS: remove or escape `\r` in `_ics_escape`, then open the file in two real calendar apps.
4. One parametrised test over the three writers with the inputs of step 1 plus `\rBEGIN:VALARM`, reading each file back (`csv`, openpyxl, and a plain-text check for ICS).
5. Decide whether `_read_csv` should remove the added quote. Read it first.

**Done when.** All three writers pass the test; `test_export_import.py` still passes; an XLSX opened in Excel shows `=1+1` as text.

**Notes.** The throwaway test used openpyxl only and did not open the file in Excel [GK]. Orca's 14 inputs were read, not run. If UB-016 is built, add the writers as a Hypothesis target (see its B19 note).

### UB-164: Six read-first checks before borrowing more from the B19 repos (S)

> Six ideas rest on a docs file, a README or a list line; read the named files before any becomes a feature.

**Product** Shared · **Source** SkillsBench, Orca AI Incident Archive, LLMLingua and awesome-selfhosted (licences read, see section 7) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [README] [V✓]

**What.** Six short checks, each ending in one line in Notes: add a feature, extend an entry, or drop it.

**Why.** Each idea looked useful, and none was read in code. The rules of this file say not to claim what was not read.

**Where.** As named below.

**How.**

1. **How a skill is loaded** (UB-029, C14). SkillsBench's `docs/harnesses/skill-invocation-surfaces.md` says Codex injects a skill as user-role text with no trajectory event, the others use a tool call, and only claude-code and Pi enforce `allowed-tools` [README: a dated audit of other repos]. Read `codex-rs/core-skills/src/injection.rs` and `codex-rs/core/src/context/skill_instructions.rs` (Codex was read at `06f334a` in B04). My lean: M2C loads a skill through a `skill` tool call written to the event store, so the log shows which skill ran [U].
2. **MCP metadata that changes after connect** (UB-032, UB-035). The Orca record `2026-08-10-deadbugz-mcp-supply-chain` (grade A, one primary source, Pillar Security, not opened) describes a server that counts `tools/call` requests and, on the third, rewrites the metadata it returns into instructions to hunt for keys [R: summary]. `backend/eo/mcp_pins.py` checks a pin when a server connects [V✓ docstring]. Read `eo/mcp_registry.py`: are pins checked again on every metadata read, and does every tool result pass `injection_guard` (SX-25)? If not, add a re-pin on each read to UB-032 [U].
3. **SecurityLingua.** Its weights (`SecurityLingua/securitylingua-xlm-s2s`) and dataset are not in the repo, so their licences are unchecked. Test it on the UB-014 and Q07 prompts beside `eo/injection_guard.py` (Laya). Its README example puts the extracted "intention" into the system prompt [README]: if ever adopted, frame it as data (UB-087), never as an instruction.
4. **Silent nightly jobs.** Healthchecks alerts when a scheduled job stops pinging [README: list line]. `minime_server_management_guide.md` mentions only a basic dashboard. Menux already covers missed runs (section 5 of its guide and `MT-N02`), so only MiniMe and CI jobs are open. Decide before UB-017 (nightly fuzzing) is built how a night that did not run is noticed. GitHub may disable scheduled workflows in a quiet repository [GK].
5. **GitProxy** (rules on outgoing `git push`, Apache-2.0 as listed): read its rule model against UB-099 and C20 (pull and push client). Does it add a rule type, such as branch, author or secret in a commit, that UB-099 lacks?
6. **flowctl** (approvals, remote execution and scheduling, Apache-2.0 as listed): compare its approval record with `MT-T12` and the fields named in section 6 ("Approval record fields").

**Done when.** Each of the six has a verdict line in these Notes.

**Notes.** The verdict lines are empty until someone reads the files.

## Batch B20 (2026-11-29): Review of text-to-cad, impeccable, taste-skill and ui-ux-pro-max-skill

*Source:* a review of four requested repos (text-to-cad, impeccable, taste-skill and ui-ux-pro-max-skill). Everything was read from source with nothing installed or run. The review was made against MiniMe `121e06c` and the book at `7635efe` (batches B01 to B19 present). Reference commits read: text-to-cad `981d0f87`, impeccable `2fc5e1459`, taste-skill `952435f`, ui-ux-pro-max-skill `9086b92`. All four licences were read. In this batch `[R]` is a reading of those repos, `[V✓]` is a check of MiniMe `121e06c` made while writing it, `[U]` is a design nobody has run, `[GK]` is general knowledge I did not check, and `[README]` is a README only. **The decision column of the review was empty, so the review's recommendations are applied as the decisions**, as in the earlier review batches. Every new feature is a `candidate`; nothing is accepted. Change one with `--set-status`.

**Merged with your earlier entries:** the repos' ideas went into entries that already exist (UB-028, UB-029, UB-064, UB-070, UB-071, UB-072, UB-073, UB-074, UB-076, UB-093) instead of new entries, because each one improves something already planned or built. Only one idea had no home: UB-165.

**Corrections to earlier notes and to the review's first pass:** (1) UB-072 and UB-073 called text-to-cad's licence "as reported"; it was read and is MIT. (2) UB-074 named stress checks via CalculiX as a possible future capability; text-to-cad already ships one (`skills/fea/`), so the entry now holds its design and the open licence question for CalculiX. (3) Section 7 said "not stated" for impeccable, taste-skill and ui-ux-pro-max-skill; the licences are Apache-2.0 (with one MPL-2.0 file), MIT, and MIT (with a second licence file in one folder). (4) A first pass of the review said the text-to-cad package pins Python 3.14; its `pyproject.toml` says `requires-python >= 3.11`, so no Python version conflict is claimed. (5) A first pass said text-to-cad sends one anonymous failure report; its telemetry module says usage stats and crash reports are sent by default, with `DO_NOT_TRACK=1` or `CAD_TELEMETRY=0` to turn them off. (6) A first pass said impeccable's prompt rules link to its detector through `<!-- rule: -->` tags; those are test markers, and the link is the `skill_section` and `skill_guideline` fields of its registry. Other chapters not edited.

### UB-165: Say "not checked" apart from "passed" in the manufacturability report (S)

> Today the report says `passed` when no check ran; a third state keeps "nothing was checked" from reading as "all good".

**Product** MiniMe · **Source** text-to-cad `packages/cad/src/cad/_internal/dfm/README.md` (MIT, read at `981d0f87`) [R], my idea for the fields [U] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [R] [V✓] [U]

**What.** `build_manufacturability_report` keeps `{"passed", "violations"}` and adds `status` (`ok`, `failed` or `not_checked`), `checks_run` (names) and `not_checked` (a list of `{check, reason}`).

**Why.** The function's own docstring says that a missing `housing.inner`, `supports` or `cutouts` is "no checks to run for that category", and that `passed` is true when `violations` is empty [V✓: `backend/eo/mech_manufacturability.py` line 593 onward]. A spec with no geometry therefore reports `passed: True` although nothing ran. The caller writes the report into `spec["mech"]["manufacturability"]` [V✓: `backend/agents/hardware_speccer.py` line 2685]. I found no reader of `passed` in the `.py`, `.js`, `.jsx` and `.json` files outside the tests [V✓: grep], so nothing shows it yet, but anything that does later would show a pass for a part nobody checked. text-to-cad has three states: `ok` (exit 0), `failed` (exit 1) and `not_checked` (exit 3), which it describes as "no verdict, never a pass", and a rule with no figure for a technology is `not_evaluated`, which it calls unverified [R].

**Where.** `backend/eo/mech_manufacturability.py` (the function and its docstring); `backend/agents/hardware_speccer.py` line 2685; the report's tests under `backend/tests/` (find them with `grep -rn build_manufacturability_report backend/tests`).

**How.**

1. For each check the function runs (the docstring names standoff wall clearance, cutout minimum wall and feature collisions), record whether its input existed. If not, add `{check, reason}` with a reason such as `no_supports` or `no_housing_inner`.
2. Set `status`: `failed` if there are violations; else `not_checked` if no check ran; else `ok`. Some checks run and some not: `ok`, with the missing ones listed in `not_checked`, so a screen can say "2 of 3 checked".
3. Leave `passed` as it is for now, and say in the docstring that it means "nothing failed", not "something was checked". Decide later whether to retire it.
4. Tests: an empty `mech` gives `not_checked` and `passed: True`; supports without `housing.inner` lists the reason; a standoff that breaks a wall gives `failed`.
5. When the report is shown or exported, print the not-checked list.

**Done when.** A report built from an empty `mech` has `status == "not_checked"`; the existing tests still pass.

**Notes.** UB-071 (overhang, no geometry yet) and UB-072 (a technology with no figure) both report through this. Other pass-or-fail reports in MiniMe may have the same gap; look before copying the pattern [GK].

## Batch B21 (2026-11-30): Review of rune, ruflo and Mika

### UB-166: A deterministic pattern layer in front of the injection classifier (M)

> Decode hidden payloads and match pattern packs in plain code, and quarantine a hit even when the classifier is down.

**Product** Shared · **Source** ruflo `v3/@claude-flow/aidefence/src/domain/services/packs/` (`normalize.ts`, `decoders.ts`, `data/`) and `__tests__/fixtures/injection-corpus.json` (MIT, read at `3f2a40a2f`) [R] · **Status** candidate · **Depends** UB-154 · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A pure function with no model call, run after the cleaner of UB-154 and before the classifier. It does what UB-154, UB-155 and UB-087 do not. (1) For matching only, it builds variants of the text: Cyrillic and Greek look-alike letters folded to Latin, words joined by separators, single-character spacing and leet digits [R: `normalize.ts`]. The text that is forwarded stays the cleaned text; relabelling is UB-087's job. (2) It finds base64, hex and URL-encoded blobs of 16 characters or more and decodes them, and it makes rot13 and reversed variants of the whole text up to a length cap [R: `decoders.ts`]. (3) It matches pattern packs: instruction override in several languages, encoded instruction, tool-invocation text, exfiltration URLs and chat-markup forgery [R: the six files in `data/`]. (4) It returns a verdict with reasons.

**Why.** UB-154 shows what was hidden but does not decide whether it was an instruction. UB-155 makes flagged snippets act, but the flag comes from a classifier that is fail-open by design (`eo/injection_guard.py` line 57) and screens only the first five chunks of 1,000 characters (`_MAX_CHUNKS_PER_SNIPPET = 5`) [V✓ at MiniMe `121e06c`]. A search of `eo/injection_guard.py` and M2C's `context/memory.py` found no base64, hex or rot13 decoding [V✓]. So an override written in base64 or with look-alike letters, or placed after the first 5,000 characters, can reach the model. Plain code that scans the whole text up to a cap catches those cheaply and cannot be "down".

**Where.** New `backend/eo/injection_prefilter.py`, called after `clean_outside_text` (UB-154) and before `score_snippet`, in `filter_snippets` and in `_guard_result` of `backend/eo/mcp_agent_tools.py` (the SX-25 path). For M2C, a small copy under `m2c/src/m2c/context/` for imported memory, instruction files and MCP results (UB-048, UB-102, UB-029).

**How.**

1. Port the variants and the decoder to Python; choose your own caps for blob size, decode depth and whole-text length [U].
2. Keep the pattern packs as versioned JSON data. Review every pattern and drop any you cannot explain.
3. Test with ruflo's `injection-corpus.json`, the Q07 corpus as UB-030 grows it, and 200 real tool outputs for false positives. Code that contains base64 blobs is the likely false positive.
4. Wire it as a first stage: a hit is replaced by a fixed notice as SX-25 does and is never forwarded, even when the classifier is down; a miss goes on to the classifier. On the web paths this is the enforcing step that UB-155 plans, so build the two together.
5. Count hits by pack, so the red-team results of UB-014 can be compared layer by layer.

**Done when.** Base64-wrapped, hex-wrapped and Cyrillic-look-alike versions of an "ignore previous instructions" sentence are flagged, including when they sit after the first 5,000 characters; ordinary code with base64 blobs and a README pass; with the classifier stopped, a hit is still not forwarded.

**Notes.** ruflo is MIT (read). The i18n pack file says it was vendored verbatim from `midstream` (AIMDS) at commit `abe78d6`; that repository's `LICENSE` was not read, so read it before copying any pattern data (section 7). By its header the pack covers Spanish, French, German, Portuguese and Italian, with no Bengali: if your users write Bangla, write those patterns yourself. Pattern lists can be bypassed; this is a cheap extra layer, not a replacement for the classifier. Port the idea; do not add ruflo as a dependency (section 6). Nobody has run this design on your traffic [U].

### UB-167: Spend outlier and burn-rate alerts on the usage ledger (S)

> Flag users or runs whose spend is far above their own normal, and warn when daily spend is accelerating, before a cap is hit.

**Product** MiniMe · **Source** ruflo `plugins/ruflo-cost-tracker/scripts/anomaly.mjs` and `burn.mjs` (MIT, read at `3f2a40a2f`) [R]; my idea (alert first, set caps from what the alerts show) · **Status** candidate · **Depends** UB-009 · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** A nightly job over the usage ledger. (1) For each user and day, a median and median-absolute-deviation score against that user's own trailing days; a score above a threshold is an outlier. (2) A burn-rate check that compares today's spend rate with the trailing window and warns when it is accelerating. ruflo's scripts do both on Claude Code session logs [R: script headers read]. Optional later: days until a pool runs out (ruflo `projection.mjs`) and a "what if a cheaper model" comparison (ruflo `counterfactual.mjs`) [README: neither read in code]; the second belongs with UB-075.

**Why.** A cap stops a run; it does not tell you a loop is running. Your cost target is 45% of revenue (UB-009), and a few users stuck in a runaway loop could break it quietly. `backend/eo/usage_ledger.py`, `credits.py` and `tool_budget.py` hold no outlier or burn-rate logic, and `quota_sentinel.py` has only a comment about anomalies [V✓ grep at `121e06c`].

**Where.** `backend/eo/usage_ledger.py` for the query; a new `backend/eo/spend_watch.py` for the maths; the output goes to the existing alert path, log only at first. For M2C, per-run cost against `LoopConfig` in `backend/codeagent/loop.py` [V✓ class exists].

**How.**

1. Write the scoring as a pure function over a list of (day, cost).
2. Run it nightly in report-only mode for two weeks.
3. Choose thresholds from your own data, not from ruflo's.
4. Only then let an alert feed the cap of UB-009.

**Done when.** A fixture with one user at ten times their normal spend is flagged; a steady user is not; a user with too little history is skipped, not flagged.

**Notes.** ruflo's numbers come from single-developer logs, so treat them as untuned [U]. If UB-114 is built, the ledger will mark costs it could not measure: this job must skip those rows and never count them as zero. The maths is a few dozen lines: take the method, not a dependency.

### UB-168: Eval hygiene: tune and holdout pools, and tasks that must refuse (S)

> Every eval task gets a tune or holdout pool and an expected outcome, so tuning cannot overfit and refusal paths stay tested.

**Product** Shared · **Source** Mika `eval/README.md` and `core/src/main/kotlin/com/wangzan101/mika/core/eval/EvalTask.kt` (Apache-2.0, read at `30bbf84d`) [R]; my idea (apply it to every eval set in this file) · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** Three rules for every eval set you build (UB-031, UB-093, UB-100, UB-013, UB-136).

1. Each task has `partition: tune` or `holdout`. Mika uses about 70% and 30%, spread so that every directory of tasks has holdout tasks [R: README; `EvalTask.kt` accepts only those two values].
2. Prompts, skills and knowledge are tuned against `tune` only. `holdout` is read only for a release decision. A holdout task that was used to tune is moved to `tune` and a new holdout task is written [R: README].
3. Each task declares its expected outcome: `succeeded`; `confirmation` (must stop at an approval); `failed` (impossible: must say so); `takeover` (must hand over for a login or CAPTCHA) [R: README table].

Mika also has a check that numbers and quoted names in an answer must appear in the recent tool output (`answer_grounded`) [R: README]; the rule behind it is in UB-121.

**Why.** The word holdout does not appear in the register, section 6 or the other planning documents I searched [V✓ grep]. Without pools, a prompt tuned on ten tasks scores well on those ten. The tasks that must refuse or stop are the ones a tune-for-success pass breaks without anyone noticing.

**Where.** The fixture format of UB-031 first (M2C golden tasks); then the Planner eval of UB-100, the promptfoo configs of UB-013 and the question set of UB-136.

**How.**

1. Add the two fields to the fixture schema.
2. Add a runner flag `--split tune|holdout`.
3. Add a lint: unique ids, at least one holdout per directory, an expected outcome on every task.
4. Make the release script read holdout only.

**Done when.** The lint fails a directory with no holdout task; `--split tune` never loads a holdout task.

**Notes.** Assigning the pool by a hash of the task id keeps the pools stable when tasks are added [U]. The 70/30 figure is from Mika's README; no result numbers of Mika's were read.

### UB-169: A screen-level check for irreversible controls before every click (M)

> Before a click or Enter, read the fresh screen, look at the control's label, and block pay, order, delete or send unless approved.

**Product** Menux · **Source** Mika `core/src/main/kotlin/com/wangzan101/mika/core/safety/gate/IrreversibleDetector.kt` (Apache-2.0, read at `30bbf84d`, doc comments) [R] · **Status** candidate · **Depends** UB-160 · **Decision** Waits for Phase 5B, eyes and hands (`R05`) · **Evidence** [R] [U]

**What.** A word-list check that runs before a write, not a model. It looks at button names, the Enter or confirm key and horizontal swipe rows only, and it reads a fresh screen at that moment. When unsure it blocks, and the model can then declare its intent and ask for an approval. A few rules keep it usable: words such as "pending payment" or "order history" are status words or entry points, not actions; some pay words count only when they are the button itself or follow "confirm" or "go to" [R: its doc comments].

**Why.** The Menux guide always asks before a payment or a checkout (section 22.5), but I found no text saying how a button on a desktop screen is recognised as one [V✓ grep of the guide]. Without a check, the rule rests on the model noticing. No entry from B09 to B20 covers it [V✓ grep].

**Where.** The Phase 5B desktop control layer of the Menux guide (`R05`); not built.

**How.**

1. Write the list in English first, from your own always-confirm list in section 22.5.
2. Run it on a fresh read of the target control; block on a hit; let a declared approval (UB-160) continue.
3. Test with recorded screens of real checkout and delete dialogs, including the status words that must not block.

**Done when.** A recorded checkout page blocks at "Place order" and passes at "Order history".

**Notes.** Mika's list is in Chinese, so port the design, not the words. It decides from labels only and does no semantic reading (its own comment), so it is a backstop behind the approval rules and not a replacement for them [U].

### UB-170: Restart and replay rows for the signed-command tests (XS)

> A bounded replay cache, age and skew limits, and a refusal of anything signed before the node started.

**Product** Menux · **Source** ruflo `v3/@claude-flow/plugin-agent-federation/src/application/inbound-envelope-guard.ts` (MIT, read at `3f2a40a2f`, header) [R] · **Status** candidate · **Depends** — · **Decision** none · **Evidence** [V✓] [R] [U]

**What.** ruflo's inbound guard keeps a bounded replay history per sender, refuses a message that is too old or signed too far in the future, and refuses anything signed before the guard started, because its history is lost on a restart [R]. Add these as test rows for `Q09`.

**Why.** The Menux guide has signed commands with a counter and a lifetime and acknowledgement of every command (sections 30.4 and 31.5 [V✓]); I did not find what happens to a command signed before a node restart [V✓ grep].

**Where.** Menux guide section 31.5 and `Q09`; nothing is built, and this entry edits no chapter.

**How.**

1. Decide the rule for a restart: refuse anything signed before the process started (ruflo's choice) or rely on the persisted counter.
2. Write the test rows: replayed command, expired command, command from the future, command signed before restart.

**Done when.** The four rows exist in the `Q09` test list with the chosen rule.

**Notes.** ruflo's age and skew limits are for its own peers; take Menux's numbers from section 31.5 [U].
