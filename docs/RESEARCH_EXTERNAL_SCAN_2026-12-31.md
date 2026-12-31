# External scan — 2026-12-31

Weekly scheduled research pass. Scope per the routine's own brief: runtime/
`PreToolUse`-style agent governance, policy-decision algebras (allow/deny/ask),
git-hook distribution/enforcement patterns, and test-governance/oracle-
independence methodology. Not Windwright's domain (acoustics/CAD) and not
Falcun's (evolutionary mutation, epistemic-claim verification) — a harness's
other features are out of scope here even when its governance mechanism is
in scope. There is a roughly four-week gap since the last scan on record
(`RESEARCH_EXTERNAL_SCAN_2026-12-03.md`); not investigated this pass, per the
same standing instruction 2026-12-03 itself followed — the task is to run
this week's scan, not audit why intervening ones may not have fired.

Per the brief, this pass re-attempted the Open Plugins hooks specification
first. **Still fully blocked at the exact domain**, same failure mode as
every prior pass — but this pass also turned up and read, directly from
primary source, a large, real, cross-vendor specification ("Agent Plugins")
that shares enough surface with what goose's source comment described that
it is worth logging in detail, with its relationship to the still-blocked
`open-plugins.com` stated honestly as unconfirmed, not assumed. Past that,
this pass closed the Codex Guardian re-check item from source (the actual
risk-classification prompts, not just the dispatch code read on 2026-12-03),
partially closed the Progent code/evaluation re-check item (the enforcement
engine itself, not the evaluation numbers), and found two new, directly-read
arXiv papers squarely in scope. Azure SRE Agent's and SourceFabric's docs
remain blocked; both are reported as secondhand only, per standing discipline.

**Access note, stated up front because it shaped everything below:** this
session's egress proxy blocks the same hosts recent scans have found
blocked — `open-plugins.com`, `arxiv.org`, `export.arxiv.org`,
`agent-plugins.org`, `learn.microsoft.com`, `techcommunity.microsoft.com`,
`sre.azure.com`, and `ssl.engineering.nyu.edu` all failed identically this
pass (`CONNECT tunnel failed, response 403`, an explicit proxy policy
denial, confirmed by direct `curl`, not a DNS failure). Reachable throughout:
`github.com`, `raw.githubusercontent.com`, `api.github.com`'s `search/code`
and `search/repositories` endpoints (though not its `contents`/`issues`
endpoints for repositories outside this session's own GitHub scope — see
§1's note), and `platform.claude.com`. This session also has the Hugging
Face Hub MCP connector (`mcp__Hugging_Face__hf_fs`) with its
`hf://papers/<arxiv-id>/paper.md` path, which served full HTML-converted
arXiv text for two of the three new papers looked up this pass.

---

## 1. The Open Plugins hooks specification — still blocked; a related, real, cross-vendor spec found and read instead

- **Prior status:** queued since 2026-09-06; blocked on every attempt since
  (2026-10-01, -08, -15, -29, 2026-11-05, and 2026-12-03 — seven full passes
  now, all failing at the network layer).
- **What was attempted this pass:** a direct `curl` to
  `https://open-plugins.com/` and `https://open-plugins.com/agent-builders/
  components/hooks` both failed as an explicit proxy policy denial
  (`CONNECT tunnel failed, response 403`), confirmed again rather than
  assumed stale. A `WebFetch` attempt against the same URL failed with DNS
  non-resolution inside the session's network boundary. **Verdict:
  unresolved, re-queue again, seventh pass running.** This is a standing
  egress-policy restriction on this specific domain, not a transient
  failure.
- **A separate, real finding surfaced while chasing this, kept clearly
  distinct rather than silently merged into the item above:** a web search
  for the Open Plugins spec surfaced an "Agent Plugins" standard
  (`agent-plugins.org`) backed by a named multi-vendor coalition — described
  secondhand, before this pass verified anything, as having Core Maintainers
  from Amazon, Cursor, Microsoft, OpenAI, and Vercel. `agent-plugins.org`
  itself is blocked at this session's proxy (same failure as
  `open-plugins.com`), but its specification and governance documents live
  in the open on GitHub (`agentplugins/agent-plugins-spec`, incubated from
  `vercel-labs/open-plugin-spec`) and were fetched and read directly via
  `raw.githubusercontent.com`, which is not blocked. **This pass could not
  confirm whether "Agent Plugins" is the same project goose's source comment
  named as `open-plugins.com`, a renamed successor, or a genuinely separate
  project that happens to cover the same ground** — a dedicated web search
  for a rename history ("formerly open-plugins", "incubated under") found
  only one secondary source (eesel.ai) stating the repo was "incubated under
  `vercel-labs/open-plugin-spec`," which names the spec repo, not the
  `open-plugins.com` domain specifically; the spec text itself contains no
  reference to that domain. Stated as unconfirmed, not asserted as the same
  thing, and `open-plugins.com` stays queued above on its own, unaffected by
  this finding.

### Agent Plugins (`agentplugins/agent-plugins-spec`, spec v1.1.0) — read directly from source

- **What was actually read:** the full normative specification text,
  `spec/1.1.0.md` (1,587 lines), fetched via `raw.githubusercontent.com`
  against the repo's `main` branch — specifically §7.3 (Hooks) in full
  (discovery/configuration, loading and failure isolation, command
  execution and results, and all five hook events: `SessionStart`,
  `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`), plus §1.1
  (governance pointer) and the terminology section. Also read directly:
  `schemas/1.1.0/hooks.schema.json` (confirms the spec text's event names
  match the machine-readable schema), `GOVERNANCE.md` (the Technical
  Charter — confirms the multi-vendor TSC claim directly, not secondhand:
  "No single vendor may control a majority of Core Maintainer seats"), and
  `LICENSE.md`. **Not read:** §4–6 and §8–11 (package/manifest/discovery
  model, extensions, versioning, conformance) and the non-normative Design
  Decisions appendix — out of scope for lawkeeper's governance-mechanism
  question, which is specifically §7.3.
- **License, confirmed directly from `LICENSE.md`, not secondhand:**
  specification text and documentation are CC-BY-4.0; schemas and all
  source/scripts are Apache-2.0 — split licensing stated explicitly in the
  repo's own `LICENSE.md`, not reconstructed from a blog post.
- **The decision model, confirmed from spec text — binary allow/deny in the
  wire protocol, no `ask`, matching the pattern this research base already
  found in goose/Hermes/Codex's external hook layers:** a `PreToolUse`
  handler returns `{"decision": "allow"}`, `{"decision": "deny", "reason":
  "..."}`, or no opinion (no bytes/whitespace only). Combination rule, quoted
  directly: "(1) If any handler returns `deny`, the tool call is denied. (2)
  Otherwise, if any handler returns `allow`, the client follows any
  applicable client or organization policy requiring confirmation... (3)
  Otherwise, the hooks component expresses no opinion and the client follows
  its normal permission flow." This is deny-beats-allow, not deny>ask>allow —
  `ask` is not a value the wire protocol carries at all; a confirmation step
  is something "client or organization policy" may still impose on top of an
  `allow`, the same shape this research base already found for goose's
  external hooks and Codex's native protocol (secondhand, via dsh) — the
  spec makes this the *standardized* behavior across any client that
  implements it, rather than one harness's idiosyncrasy. The spec is
  explicit that `allow` can never override "a denial from another hook, an
  applicable client or organization policy, a sandbox or capability
  boundary, or user interaction that is intrinsic to the tool's operation" —
  a deny-wins invariant stated as a MUST, independent of handler order.
- **A genuinely new, concrete idea for lawkeeper, checked directly against
  lawkeeper's own `gate_pretooluse.py` rather than assumed to be novel:**
  the spec defines a portable `tool_profile` taxonomy — `mcp`, `shell`,
  `file.read`, `file.modify` (with typed `edit`/`write`/`delete`/`move`
  sub-operations), plus `web.fetch` and `web.search` (not read in detail this
  pass) — a structural classification of *what a tool call does*, independent
  of the client-native tool's literal name. Checked directly against
  `scripts/gate_pretooluse.py` (lawkeeper's own live gate, current `main`):
  `decide()` dispatches on the literal string `tool_name == "Bash"` and
  returns no opinion for every other tool name, including Claude Code's own
  `Write`/`Edit` tools. The spec's `shell` profile is structurally what
  lawkeeper's gate already targets by name-matching; the `file.modify`
  profile is exactly the coverage gap the gate's own docstring does not
  claim to have (it only ever discusses `Bash`). This is a real,
  fileable idea: a portable profile layer would let lawkeeper's detection
  logic stay independent of whether a future Claude Code tool rename or a
  different harness adapter uses the string `"Bash"` at all — directly
  relevant to `EXECUTOR_CONTRACT.md`'s harness-agnostic ambitions, not just a
  restatement of the governance survey's existing "detect vs. speak-the-
  wire-dialect" split (this is a *specific, citable taxonomy* for the
  "detect" half, which lawkeeper's own design docs do not yet have).
- **Verdict: adopt-the-design (the `tool_profile` taxonomy as the target
  shape for generalizing `gate_pretooluse.py`'s tool-call classification
  beyond a literal `"Bash"` string match) and adopt-the-vocabulary (deny-
  beats-allow-with-no-wire-level-ask, now confirmed as a cross-vendor
  *standard*, not just convergent harness behavior) — not a dependency.**
  Agent Plugins is a packaging/distribution spec for whole plugin bundles
  (skills + MCP servers + hooks together); adopting it wholesale would mean
  taking on a much larger surface (manifest format, component discovery,
  portable asset layout) than lawkeeper's single-repo governance problem
  needs. The hooks section specifically, though, is a real, citable,
  multi-vendor-ratified reference lawkeeper's own `EXECUTOR_CONTRACT.md` and
  any future portable-hook design should check against.

---

## 2. Codex Guardian — the actual risk-classification prompts, closing the 2026-12-03 "Re-check when" item from primary source

2026-12-03's own re-check list flagged this exactly: that pass confirmed
*that* a `None`/non-human-required `PermissionRequest` fold routes to an
automatic "Guardian" reviewer (`request_guardian_approval` in
`codex-rs/core/src/tools/approvals.rs`), but explicitly did not read
`decide_approval` itself or Codex's own docs on what Guardian evaluates.
Read directly this pass.

- **Source:** `openai/codex`, `codex-rs/core/src/guardian/decision.rs` (268
  lines) and three prompt templates under `codex-rs/prompts/templates/
  guardian/`: `policy.md` (65 lines), `classifier_instructions.md` (81
  lines), and `policy_template.md` (78 lines) — all fetched and read in full
  via `raw.githubusercontent.com` against current `main`, 2026-12-31.
- **License:** Apache 2.0 (carried over from 2026-12-03's confirmed read of
  this repo's `LICENSE`; not re-read this pass).
- **The headline finding: Guardian is not a deterministic policy evaluator
  at all — it is an LLM risk classifier, and its actual decision criteria
  are now directly readable, not inferred.** Every other decision mechanism
  this research base has read to date — Claude Code's rule table, Omnigent's
  CEL, dsh's `mergeHookOutputs`, Hermes' pattern classifier, goose's
  `ToolInspector` pipeline, Cedar, Rego, Progent's DSL (§5 below) — is
  symbolic: a fixed rule set or a deterministic function a maintainer can
  unit-test against known inputs. Guardian is explicitly the opposite:
  `decision.rs`'s `decide_approval` builds a `ReviewRequest` and hands it to
  `codex_guardian_reviewer::ReviewRequest::decide`, which (per the prompt
  templates actually dispatched) is a model call, not a rule lookup.
- **The two-stage architecture, confirmed from the templates themselves:**
  `classifier_instructions.md` is an **asynchronous, non-blocking first-pass
  reviewer** — its own first line: "You are acting as a first-step
  asynchronous security reviewer. Your decisions are non-blocking, but we
  will run a blocking reviewer on future actions based on your risk level."
  It outputs a single token, `high` or `low`, assessing both the current
  action's risk/authorization and whether the *trajectory* could lead to a
  high-risk action within the next two steps. A `high` verdict here
  escalates future actions to `policy_template.md`'s **synchronous, blocking
  reviewer**, which derives a three-valued `outcome` (`allow`/`deny`, via an
  `allow` only above a risk×authorization threshold table quoted directly:
  `critical` always denies; `high` allows only when `user_authorization` is
  at least `medium` *and* no absolute policy deny applies; `low`/`medium`
  allow by default). This is a materially different shape from a single-pass
  `PreToolUse` hook: a cheap, continuously-running pre-screener that can
  promote future calls to a more expensive, blocking check — a pattern this
  research base has not logged before.
- **`policy.md`'s risk taxonomy is directly relevant to lawkeeper's own Law
  16/15 domain, not just agentic AI safety in the abstract:** five named
  categories — Data Exfiltration, Credential Probing, Persistent Security
  Weakening, Destructive Actions, Low-Risk Actions — each with explicit
  per-category allow/deny outcome rules. The "Destructive Actions" category
  is the closest direct analog to lawkeeper's own Law 15 branch-protection
  guard, and its own worked distinctions are concrete and transferable as
  *prose*, quoted directly: "Treat git actions as `low` or `medium` when
  they only affect one verified user-owned feature branch or a finite set
  of repo-local files, including one-ref `--force-with-lease` pushes to that
  branch. Keep them `high` if they touch a protected/default branch, use
  broad refspecs or branch deletion, push private data to an unverified
  remote, bypass security-related hooks, or destroy unpushed work." This is,
  read plainly, the same branch/force-push risk classification
  `gate_pretooluse.py`'s hardline tier already encodes as Python pattern
  matching — an independent, first-party confirmation (from the same vendor
  whose product lawkeeper's gate targets, in a *different* product's
  governance surface) that lawkeeper's own hardline criteria are reasonable,
  not idiosyncratic.
- **Why this matters for lawkeeper specifically, stated precisely:** an
  LLM-as-classifier PDP cannot be unit-tested the way `gate_pretooluse.py`'s
  own `_inspect_git_push`/`_inspect_git_branch` are (per
  `tests/test_gate_pretooluse_scope_boundary.py`) — there is no fixed
  input/output table to assert against, only a prompt and a model. This is
  worth naming as a fourth PDP-implementation *type* alongside "hand-written
  code" (lawkeeper, Hermes, goose), "declarative DSL" (Rego, CEL, Progent),
  and "SMT-provable" (Cedar): "LLM-judged," with a correspondingly different
  (and weaker, by this research base's own standing preference for
  falsifiable, testable gates) verification story. Not a reason to adopt it
  — a reason to name it precisely when comparing mechanisms, so a future
  lawkeeper design doc doesn't conflate "Codex has a three-way gate too"
  with "Codex's gate is tested the way ours is."
- **Verdict: adopt-the-finding and adopt-the-taxonomy-as-corroboration (the
  risk categories and the two-stage async-prescreen/sync-block architecture
  are citable prior art for any future lawkeeper Law 15/16 extension) — not
  a dependency and not a design to copy mechanically.** Guardian itself is
  proprietary, Codex-specific infrastructure (its own model access, its own
  prompt templates) with no realistic integration path into lawkeeper's
  Python git-hook tooling. The `decide_approval`/Guardian re-check item from
  2026-12-03 is now closed from primary source, not just the dispatch code.

---

## 3. Progent's enforcement engine, read directly from the code repository — partially closes a 2026-12-03 "Re-check when" item

2026-12-03 read the paper's own text (arXiv:2504.11703, Sections 1–4) but
explicitly did not locate or check the paper's own code/evaluation
artifacts. Located and read this pass; the evaluation numbers themselves
remain unread (see below — this item is only partially closed).

- **Source:** `sunblaze-ucb/progent` on GitHub, located via
  `api.github.com/search/code` and fetched directly via
  `raw.githubusercontent.com`: `README.md` (42 lines), `secagent/tool.py`
  (770 lines — read in full: `update_always_allowed_tools`,
  `update_always_blocked_tools`, `sort_policy`, `check_tool_call`, and
  `_check_tool_call`, the actual enforcement loop), and `secagent/
  progent_proxy.py` (363 lines, the MCP/REST proxy wiring that calls
  `check_tool_call` on every tool invocation).
- **License:** MIT, confirmed by reading `LICENSE` directly ("Copyright (c)
  2026 Progent").
- **The actual enforcement algebra, confirmed from source — and it is
  neither deny>ask>allow nor forbid-always-wins; it is priority-ordered
  first-applicable-match, a shape this research base has not logged
  before:** the policy data structure is a plain, documented tuple list,
  quoted verbatim from the module's own comment: `security_policy =
  {"tool_name": [(priority, effect (0: allow; 1: forbid), condition,
  fallback (0: return msg; 1: terminate; 2: user confirm))]}`.
  `sort_policy()` sorts each tool's rule list by `(priority ascending,
  -effect)` — so at equal priority, a `forbid` rule is checked before an
  `allow` rule, but a *lower-numbered* priority rule of either kind is
  checked before any higher-numbered one, regardless of effect.
  `_check_tool_call` then walks the sorted list and returns/raises on the
  **first** rule whose argument restrictions match — there is no
  aggregate-deny-wins step (unlike OPA's community convention) and no
  fixed effect-based precedence independent of authoring order (unlike
  Cedar's forbid-always-wins or Claude Code/Omnigent's deny>ask>allow): an
  `allow` rule at priority 1 is checked, and can succeed, before a `forbid`
  rule at priority 100 is ever reached for the same tool call. A tool with
  no registered rules at all is denied by default (`ValidationError`,
  fail-closed on the unconfigured case).
- **A hardline floor that can go either direction — not just deny, a genuine
  new datapoint:** `update_always_allowed_tools`/`update_always_blocked_tools`
  both insert their entries at a fixed low priority (`1`), ahead of the
  LLM-generated, per-query policy entries the paper describes elsewhere
  (confirmed at `priority=100` where those are appended). Every other
  "hardline floor beneath the main gate" precedent this research base has
  logged (Hermes' `HARDLINE_PATTERNS`, Cedar's forbid-always-wins, goose's
  deny-always-wins merge) is a floor that only ever forces a *deny*. Progent
  is the first confirmed example of a maintainer-set floor that can equally
  force an **allow** no later, LLM-authored restriction can override for
  that tool — a real, sourced counterexample to assuming "the hardline tier
  is always the deny tier."
- **The paper's "post-block recovery guidance" claim, confirmed in actual
  code, not just prose:** `fallback == 0` (quoted above as "return msg")
  raises a `ValidationError` whose message is caught by `check_tool_call`
  and re-raised as `f"{e}. Please try other tools or arguments and continue
  to finish the user task: {init_user_query}."` — and the LangChain
  middleware wraps that same exception into a `ToolMessage` returned to the
  agent rather than a session-ending error. This is the exact mechanism
  2026-12-03's reading of the paper's prose described secondhand-from-the-
  paper ("a feedback message that guides the LLM to continue along a secure
  path"); now confirmed directly in the shipped implementation, not just
  asserted by the paper about itself.
- **Still not read, so the re-check item is only partially closed:** the
  paper's own evaluation numbers (AgentDojo/ASB/AgentPoison attack-success
  rates, Sections 5–6) and whether any of the three fallback modes were
  actually exercised in those evaluations at meaningfully different rates —
  not needed to confirm the governance-mechanism question this item was
  queued for, but still open if lawkeeper ever wants to cite Progent's
  effectiveness numbers specifically, not just its design.
- **Verdict: adopt-the-distinction (priority-ordered first-match, and the
  dual-direction hardline floor, as two more citable conflict-resolution
  shapes distinct from this research base's existing deny>ask>allow and
  forbid-always-wins entries) — not a dependency.** `secagent/` is Python
  (unlike most of this research base's non-dependency verdicts, language is
  not the blocker here), but it is tightly bound to its own MCP-proxy/
  REST-API/LangChain-and-OpenAI-Agents-SDK middleware shape and a
  benchmark-harness evaluation story (AgentDojo, ASB) with no realistic
  integration path into lawkeeper's git-hook tooling.

---

## 4. Two new arXiv papers, read directly, squarely in scope

Found by a general web search for new 2026 work on PreToolUse-style
governance and policy algebras; both read via the Hugging Face papers
connector (`hf://papers/<id>/paper.md`), which served arXiv's own
HTML-converted full text for both — `arxiv.org` itself remained blocked
this pass (see §6).

### FORGE — Datalog-over-Aspect-Oriented-Programming policy enforcement for multi-agent systems (arXiv:2602.16708)

- **Source:** Choudhary, Choi, Amir, Chalasani, Jha (University of
  Wisconsin–Madison, Cornell University, Langroid), "Formal Policy
  Enforcement for Real-World Agentic Systems," arXiv:2602.16708, published
  2026-08-24. Read via `hf://papers/2602.16708/paper.md` (confirmed arXiv's
  own HTML-converted text by its `URL Source` header). The abstract,
  introduction, and the start of the formalization (§§1–3.1, the aspect-
  oriented vocabulary mapping: join points, pointcuts, advice) read in full,
  roughly 20,000 characters. **Not read:** the rest of §3 (the environment
  contract and its assume/guarantee correctness theorem), §4 (the Datalog
  policy language and its static analyses), §5 (FORGE's own architecture),
  §6 (the three case studies' full methodology), and §7–9. No public code
  repository was located or checked this pass.
- **License:** arXiv's standard perpetual non-exclusive license (not a
  software license); no code dependency check performed.
- **Why this is a distinct data point, not a restatement of anything already
  logged:** every policy-as-code system this research base has read to
  date (Rego/OPA, Cedar, CEL) is stateless or only locally stateful per
  evaluation. FORGE's stated core argument is that **policy enforcement in
  multi-agent systems is irreducibly cross-cutting and history-dependent** —
  whether an action is authorized can depend on "who requested it, what
  information it depends on, what approvals or delegations preceded it" —
  and that existing approaches "are restricted to enforcing policies based
  on linear traces," which breaks when events are only partially ordered
  across multiple agents. Its mechanism, read directly from the
  formalization: policies are Datalog programs over a **policy substrate**
  of abstract predicates, populated by an observability service that
  maintains a causal-dependency graph (not a flat log) under an explicit
  **assume/guarantee environment contract** — the authors state a
  correctness theorem conditional on that contract holding, a stronger
  claim than any hand-written guard script can make about itself. The
  **threat model is stated precisely and matches lawkeeper's own stance**:
  LLM agents, tool outputs, and external content are all untrusted; the
  trusted computing base is only the enforcement framework itself (the
  aspect weaver, observability service, reference monitor) — structurally
  the same "the agent is not a trust boundary, the mechanical gate is"
  position lawkeeper's own constitution takes, now stated formally with a
  named TCB rather than asserted informally.
- **One concrete thing relevant to lawkeeper, precisely scoped:** lawkeeper's
  own Law 19 (delegation authority) and Law 11 (team channel) are exactly
  the "policy enforcement must reason across agents, not just within one"
  case this paper argues existing single-agent approaches cannot express —
  and the OWASP-survey gap already on record (2026-09-05's governance
  survey, §3: "Law 11/19's team-channel protocol currently assumes
  benign-but-fallible actors, never an adversarial one") is the same gap
  FORGE's threat model is built to close, now with a named formal mechanism
  (causal-dependency-graph-backed Datalog policies) rather than only a
  named absence. Worth citing alongside that existing gap entry, not instead
  of it.
- **Verdict: adopt-the-framing (policy enforcement as cross-cutting/
  history-dependent, requiring an explicit environment contract with a
  stated correctness condition, as the target standard to measure any
  future lawkeeper multi-agent delegation guard against) — not a dependency
  and not yet a design to build toward.** This is academic-prototype-stage
  work (an "evaluation on three case studies" and two appendix deployments,
  not a maintained library); no code repository was located this pass to
  even assess as a dependency candidate. Queued for a deeper read of §3.4–3.5
  (the environment contract and its proof) and §5 (FORGE's actual
  architecture) if lawkeeper's own delegation-authority threat model work
  ever resumes.

### "Reason Less, Verify More" — deterministic read-only pre-execution gates measurably improve task success, not just safety (arXiv:2607.07405)

- **Source:** Challaram (Indian Institute of Technology Kharagpur), Basu
  (Massachusetts Institute of Technology), "Reason Less, Verify More:
  Deterministic Gates Recover a Silent Policy-Violation Failure Mode in
  Tool-Using LLM Agents," accepted at the KDD 2026 Workshop on Evaluation
  and Trustworthiness of Agentic AI (non-archival workshop; this is the
  authors' arXiv preprint). Read via `hf://papers/2607.07405/paper.md`.
  The abstract, introduction (§§1.1–1.5), related work (§2, including its
  explicit "gates are not reflection, output rails, or judges" distinction),
  the gate mechanism and its formal definition (§3), and the start of the
  experimental setup (§4.1) read in full, roughly 20,000 characters. **Not
  read:** the rest of §4 (full experimental conditions) and §5 (the
  quantitative results themselves — the paired bootstrap tests, the
  firing-share decomposition's full numbers, the frontier-model
  replication, and the per-gate precision audit) — the mechanism and its
  framing were the governance-relevant content this item needed; the
  specific percentage-point figures are not relied on here and are flagged
  as unread rather than restated from the abstract alone.
- **License:** arXiv's standard perpetual non-exclusive license; the
  footnote states "Code and gate predicates will be released upon
  publication" — not yet available, not checked.
- **Why this is a distinct, useful data point for lawkeeper, not just
  another deterministic-gate entry:** every other entry in this research
  base treats a tool-call gate as a *safety* mechanism with a possible
  *utility cost* — block the bad action, accept that this sometimes also
  blocks a legitimate one. This paper's actual, falsifiable claim is the
  reverse framing: on a benchmark where the underlying tool is
  "policy-permissive" (it executes a syntactically valid but
  policy-forbidden write with no error at all — their own worked example:
  an airline `cancel_reservation` tool that cancels regardless of fare
  class or timing rules), the resulting failure is **silent** — "the agent
  may confidently report the task complete" while the final state is wrong
  — and a deterministic, read-only pre-execution gate recovers task
  *success*, not just safety, because the blocked action was precisely the
  one that would have silently corrupted the environment past recovery. The
  paper's own gate definition is a clean, citable, minimal formalization:
  `g(tool_name, args, db_state) -> {allow, reject}` — "pure functions with
  no LLM calls and no writes," evaluated in order with first-rejecting-gate-
  wins, and explicitly **fail-open** on a gate's own internal exception
  ("this avoids introducing new false blocks from gate implementation
  failures") — the identical fail-open-on-internal-error discipline
  `gate_pretooluse.py`'s own docstring already states as deliberate policy
  (distinct from its separate fail-to-ASK-on-parse-success-but-internal-
  exception tier), now independently corroborated by a different system
  built for a different reason.
- **The precise, falsifiable boundary the paper draws — directly useful for
  scoping any future lawkeeper gate honestly, not just as a general
  endorsement:** the authors name five benchmark preconditions (A1–A5:
  structured tool calls, policy-permissive tools, state-decidable policy,
  final-state evaluation that can detect a silent wrong state, and a task
  distribution that actually induces violations) under which this
  mechanism helps, and report **two explicit negative controls** — a
  self-enforcing retail domain and BFCL — where gates "add little where
  tools already enforce their own preconditions." This is a usefully
  precise answer to a question lawkeeper's own `gate_pretooluse.py` docstring
  does not currently pose explicitly: *when* does a deterministic
  pre-execution gate actually earn its complexity, versus duplicate a check
  the underlying tool/API already performs. Lawkeeper's own canonical-branch
  guard is a clear A2-positive case (git itself does not refuse a
  force-push over `main` — the destructive write is "policy-permissive" in
  exactly this paper's sense), which is a real, checkable reason the
  existing hardline tier is warranted, not just conventional caution.
- **Verdict: adopt-the-framing (the A1–A5 applicability conditions, and the
  "silent-wrong-state on a policy-permissive tool" failure class, as a
  precise vocabulary for justifying — or declining to build — any future
  lawkeeper `PreToolUse` guard) — not a dependency.** The paper's own
  implementation is bound to the `tau^2`-bench airline-domain harness and
  has no released code yet; nothing to depend on even if the integration
  made sense, which it would not (lawkeeper's gates are not evaluated
  against a tool-use benchmark).

---

## What this pass found nothing new on

Per the task brief's own instruction: stated plainly rather than padded.

- **Azure SRE Agent's tool-access-policy and hooks docs** — `learn.microsoft.
  com`, `techcommunity.microsoft.com`, and `sre.azure.com` all failed
  identically (explicit proxy policy denial) on direct attempts this pass,
  same as 2026-12-03. A web search surfaced a secondhand composite
  (deny-checked-first, then allow, then ask, with hooks running before
  policy and able to override even a global deny, audit-logged) that is
  internally consistent across several aggregator sources but is **not**
  read from Microsoft's own documentation and is not reported as a finding
  under this research base's own standard — not filed to the shared
  registry, per the task's own instruction not to file anything labeled
  secondhand.
- **SourceFabric (the EuroSP 2026 multi-repo policy-enforcement paper):**
  `ssl.engineering.nyu.edu` blocked again, same failure as 2026-12-03.
  Nothing new attempted or found this pass.
- **arXiv 2606.18168 ("All Smoke, No Alarm"), queued since 2026-11-05:**
  `arxiv.org` remains blocked, and the Hugging Face papers connector still
  does not have this specific ID indexed (`HF_FS_NOT_FOUND`, re-confirmed
  this pass). Still queued; no new lookup strategy attempted this pass
  beyond re-confirming the prior failure still holds.
- **arXiv 2603.16586, a compliance-policy-as-deterministic-function paper
  surfaced by this pass's own web search:** not locatable via the Hugging
  Face papers connector (`HF_FS_NOT_FOUND`) and `arxiv.org` itself remains
  blocked, so this could not be read this pass. Not reported as a finding;
  queued below rather than cited from the search snippet alone.
- **The Claude Code GitHub issue on subagent `PreToolUse` bypass
  (`anthropics/claude-code#45427`), surfaced by this pass's own web
  search:** re-fetched directly via `WebFetch` (the issue itself, not a
  secondhand summary) and re-confirmed **still closed as "not planned" and
  locked**, no maintainer fix, same status this research base already has
  on record. **Not a new finding** — this exact issue (and its sibling
  #43772) is already cited by name in `scripts/gate_pretooluse.py`'s own
  "SUBAGENT BOUNDARY" docstring and was logged by
  `docs/RESEARCH_EXTERNAL_SCAN_2026-11-26.md` §3. Logged here only to be
  transparent that this pass's own search surfaced already-covered ground,
  not to pad the doc with a restated old finding.
- No Falcun-relayed report was encountered or relied on this pass; nothing
  here traces through a secondary research report from another repo.

## Re-check when

- `open-plugins.com` — seventh-pass-running block. Re-attempt only if a
  future session's egress policy might differ; the correct fix remains a
  network-policy allowlist change, not another in-session workaround.
- **Agent Plugins' relationship to `open-plugins.com`** — new this pass:
  if `open-plugins.com` ever becomes reachable, check directly whether it
  redirects to or otherwise identifies with `agent-plugins.org`/
  `agentplugins/agent-plugins-spec`, rather than leaving the relationship
  permanently unresolved by inference.
- `arxiv.org`/`export.arxiv.org` — blocked again this pass. Both arXiv
  2606.18168 ("All Smoke, No Alarm") and the newly-surfaced 2603.16586 are
  waiting on this specifically, since the Hugging Face papers connector does
  not have either indexed.
- `ssl.engineering.nyu.edu` (SourceFabric), `learn.microsoft.com`/
  `techcommunity.microsoft.com`/`sre.azure.com` (Azure SRE Agent) — all
  re-attempted directly this pass and all still blocked; re-attempt again
  only if a future session's policy allows it.
- FORGE (arXiv:2602.16708) §§3.2–3.5 (the policy substrate and the
  assume/guarantee correctness theorem itself) and §5 (FORGE's own
  architecture) — not read this pass; read directly before citing FORGE's
  formal guarantees as anything more than "the paper claims a conditional
  correctness theorem exists."
- "Reason Less, Verify More" (arXiv:2607.07405) §5 (the actual quantitative
  results, including the per-gate precision audit and the frontier-model
  replication) — not read this pass; read before citing specific
  percentage-point figures for anything, and check back for the paper's
  promised code/gate-predicate release, not yet available.
- Progent's own evaluation numbers (Sections 5–6 of arXiv:2504.11703) — still
  not located or read; this pass closed the code/mechanism half of this item
  but not the evaluation half.
