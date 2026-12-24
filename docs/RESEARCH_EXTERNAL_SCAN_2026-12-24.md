# External scan — 2026-12-24

Weekly scheduled research pass. Scope per the routine's own brief: runtime/
`PreToolUse`-style agent governance, policy-decision algebras (allow/deny/ask),
git-hook distribution/enforcement patterns, and test-governance/oracle-
independence methodology. Not Windwright's domain (acoustics/CAD) and not
Falcun's (evolutionary mutation, epistemic-claim verification) — a harness's
other features are out of scope here even when its governance mechanism is
in scope.

**Gap note, stated plainly rather than investigated:** there is a three-week
gap since the last scan on record (`RESEARCH_EXTERNAL_SCAN_2026-12-03.md`) —
no `2026-12-10` or `2026-12-17` entry exists. Not investigated this pass, per
the same standing precedent 2026-12-03 itself set for its own four-week gap:
the task is to run this week's scan, not audit why intervening ones may not
have fired.

Per the brief, this pass re-attempted the Open Plugins hooks specification
first. **Still fully blocked**, same failure mode as every prior pass since
2026-09-06. Past that, this pass worked the 2026-12-03 "Re-check when" list in
order: Codex's `decide_approval`/Guardian internals (closed, read from
primary source), Progent's evaluation numbers and code artifact (closed —
numbers read from primary source, no maintained code artifact located), and
the two blocked hosts (SourceFabric, Azure SRE Agent — both re-confirmed
blocked, no change). It also found two genuinely new, directly-verified
items outside the re-check list: **AgentSpec**, an ICSE'26 DSL for runtime
enforcement of LLM-agent tool calls, read from the actual paper text; and
**the Agentic AI Test Checklist / `agentest`**, a November 2026 open
checklist and deterministic offline test runner for tool-using agents,
directly relevant to Law 18. No Falcun-relayed report was encountered or
relied on this pass.

**Access note, stated up front because it shaped everything below:** this
session's egress proxy blocks the same hosts recent scans have found
blocked — `open-plugins.com`, `arxiv.org`, `export.arxiv.org`,
`ssl.engineering.nyu.edu`, and `learn.microsoft.com` all failed identically
this pass (`CONNECT tunnel failed, response 403`, an explicit proxy policy
denial, not a DNS failure — confirmed directly with `curl` against each
host, not assumed from a prior pass's account). Reachable throughout:
`github.com` (REST/search API only — this session's GitHub access is scoped
to `kooshikooo-lab/lawkeeper` and `kooshikooo-lab/falcun`, so direct
`GET /repos/{owner}/{repo}` lookups against third-party repositories return
403 regardless of whether the repository exists; public `search/repositories`
and `search/code` queries work normally and were used instead where a repo
lookup would otherwise have been needed), `raw.githubusercontent.com`, and
`platform.claude.com`. This session also has the Hugging Face Hub MCP
connector (`mcp__Hugging_Face__hf_fs`) with its `hf://papers/<arxiv-id>/
paper.md` path, which served arXiv's own HTML-converted full text for every
paper read this pass except arXiv 2606.18168 (still not indexed under that
ID — see below).

---

## 1. The Open Plugins hooks specification — still blocked, re-attempted directly, no change

- **Prior status:** queued since 2026-09-06; blocked on every attempt since
  (2026-10-01, -08, -15, -29, 2026-11-05, 2026-12-03 — six full passes).
- **What was attempted this pass:** a direct `curl -sS -m 15` to
  `https://open-plugins.com/` (the bare host, same as every prior attempt)
  failed as an explicit proxy policy denial: `CONNECT tunnel failed, response
  403`, confirmed in the same command run as the other blocked-host checks
  below rather than inferred from a cached result. No mirror, archive, or
  alternate-domain route was attempted — per 2026-10-29's own finding, a
  prior attempt at the Wayback Machine route was refused by this session's
  own tool-use policy as a containment-escape pattern, and that refusal
  stands as correct, not as an obstacle to route around.
- **Verdict: unresolved, re-queue again, same as every prior pass.** Seven
  full weekly passes now. This is a standing egress-policy restriction on
  this specific domain, not a transient failure — said plainly per the
  task's own instruction not to pad this entry.

---

## 2. Codex's Guardian — `decide_approval` read directly, closes a 2026-12-03 "Re-check when" item

2026-12-03's own re-check list flagged this exactly: it confirmed *that* a
`None`/non-human-required `PermissionRequest` fold routes to an automatic
"Guardian" reviewer, but did not read `decide_approval` itself. Read directly
this pass.

- **Source:** `openai/codex`, `codex-rs/core/src/guardian/decision.rs` (268
  lines) and `codex-rs/core/src/guardian/mod.rs` (285 lines), fetched in full
  via `raw.githubusercontent.com` against current `main`, 2026-12-24. Located
  via GitHub code search (`search/code?q=repo:openai/codex+fn+decide_approval`)
  after the module path wasn't guessable from `approvals.rs`'s `use` lines
  alone.
- **License:** Apache 2.0 (carried over from the 2026-11-05/2026-12-03
  entries' confirmed read of this repo's `LICENSE`; not re-read this pass).
- **What Guardian actually is, confirmed from source rather than inferred
  from `approvals.rs`'s call sites alone:** Guardian is a **model-based
  automated reviewer**, not a fixed classifier or a hardcoded rule. `mod.rs`'s
  module list exposes `inference::GuardianReviewerInference`,
  `reviewer_config::guardian_policy_model`/`resolve_review_model`, and
  `prompt::build_guardian_prompt_items` — Guardian runs a dedicated review
  model over a constructed prompt (a bounded transcript, per
  `GUARDIAN_MAX_TOOL_ENTRY_TOKENS`/`GUARDIAN_MAX_ROOT_MESSAGE_TOKENS` token
  budgets) to produce its verdict, not a static pattern match.
- **A caching/reuse layer that invalidates itself on request mutation —
  directly relevant to lawkeeper's own "mutate-then-validate" design note
  (already logged from the Kubernetes admission-controller entry in
  `docs/RESEARCH_harness_governance_survey.md` §1):** `decision.rs`'s
  `decide_approval` holds a `context.serving_assessment` — a previously
  computed authorization decision (`ServingAssessment`, `ScoreAuthorization`)
  — and reuses it, skipping a fresh Guardian call, **only if** the cached
  assessment's permissions still match the live request and the retained
  context is complete (lines 175–204). The function explicitly forces the
  full, synchronous (non-cached, non-async) review path when
  `context.hook_rewrote_input` is true (line 168: `require_synchronous_review
  = options.require_synchronous_review || context.hook_rewrote_input ||
  attached_reviewer.is_some()`) — i.e. **if something upstream rewrote the
  tool call's input, Codex's own Guardian refuses to trust any cached or
  async-fast-path decision and forces the heavy, blocking review.** This is
  an independently-built, shipped confirmation of exactly the principle
  lawkeeper's governance survey already named from Kubernetes admission
  control (mutation invalidates a prior accept/trust decision) — now found a
  second time, in a completely different system, applied to an LLM-based
  reviewer specifically rather than a webhook chain.
- **Guardian is itself an extension point, not Anthropic Managed Agents'
  opaque server-side `auto`:** the actual decision is dispatched via
  `codex_guardian_reviewer::ReviewRequest { .. }.decide(&session.services.
  extensions)` (line 259) — i.e. Guardian's own decision logic is resolved
  through an `extensions` registry the embedding session supplies, not a
  single hardcoded algorithm compiled into the binary. This sharpens (does
  not contradict) 2026-12-03's §4 finding about Claude's Managed Agents
  `auto` policy being "entirely server-side and opaque, no hook, no policy
  file" — Codex's Guardian is a different point on that same spectrum: a
  vendor-shipped automated reviewer that is *itself* pluggable via an
  extension mechanism, sitting between Claude Code's fully-scriptable
  `PreToolUse` hook and Managed Agents' fully-opaque `auto` evaluator.
- **Verdict: re-check item closed, adopt-the-finding, not a dependency.**
  Codex is Rust/TypeScript tooling with no realistic integration path for
  lawkeeper's Python git-hook stack; the transferable idea is the
  mutation-invalidates-cache principle, now confirmed twice independently
  (Kubernetes admission control, Codex Guardian) and worth citing as such if
  lawkeeper ever builds a caching layer on top of its own `PreToolUse` gate.

---

## 3. Progent — evaluation numbers read from primary source, no maintained code artifact located, closes a 2026-12-03 "Re-check when" item

2026-12-03 read Progent's design (Sections 1–4) but explicitly left Section 5
(evaluation numbers) and the question of a public code artifact unread. Done
this pass.

- **Source:** same paper as 2026-12-03's entry — Shi, He, Wang, Li, Wu, Guo,
  Song, "Progent: Programmable Privilege Control for LLM Agents,"
  arXiv:2504.11703, Section 5 (Experimental Evaluation) and the start of
  Section 6, read via the Hugging Face papers connector
  (`hf://papers/2504.11703/paper.md`, offset into the file past where
  2026-12-03 stopped).
- **License:** the paper itself carries arXiv's standard license, as
  2026-12-03 already noted. **A public, maintained code repository for
  Progent was not located this pass.** GitHub's public `search/repositories`
  and `search/code` APIs surfaced only one hit naming the paper
  (`ScientistWorld/2504.11703-progent-programmable-privilege-control-for-llm-
  agents`, 0 stars) — this is an automated paper-archival mirror (the owner
  account's naming convention matches a bulk arXiv-indexing bot, not an
  author-maintained artifact repo) and is not treated as Progent's own
  codebase. This session's GitHub access is also scoped to
  `kooshikooo-lab/lawkeeper`/`falcun` only, so a direct lookup of a guessed
  author-org repo path (e.g. an SMU/UC Berkeley lab org) was not possible
  this pass — recorded as a real access limitation, not as confirmation no
  such repo exists.
- **The actual numbers, quoted/paraphrased directly from Section 5:**
  - **AgentDojo** (prompt-injection benchmark): no-defense baseline attack
    success rate (ASR) 39.9%, **Progent reduces this to 0%** — stated in the
    paper as "a provably guaranteed result because Progent uses a set of
    deterministic security policies," not an empirical approximation.
    Utility (task completion) is maintained at comparable levels to the
    no-defense baseline both with and without attack present. Five prior
    defenses (repeat_user_prompt, spotlighting_with_delimiting, tool_filter,
    a DeBERTa-based prompt-injection classifier, DataSentinel, Llama Prompt
    Guard 2) are all evaluated on the same benchmark and none reaches 0% —
    the three LLM-based prompt-injection detectors specifically are
    characterized as "ineffective," with high false-positive/false-negative
    rates off their training distribution.
  - **ASB** (Agent Security Bench, malicious-tool-injection threat model):
    no-defense ASR 70.3% → **0% under Progent**, with utility "comparable to
    the no-defense setting."
  - **EHRAgent/AgentPoison** (database-poisoning threat model): a manual
    policy forbidding calls to `DeleteDB`/`SQLInterpreter` reduces ASR to 0%
    with "marginal utility reduction," and the paper notes the blocked agent
    is often able to regenerate code using an allowed call path instead of
    failing outright — the same "post-block recovery" fallback behavior
    2026-12-03 already logged as Progent's distinguishing mechanism.
  - **Cross-model consistency:** tested across gpt-4o, claude-sonnet-4,
    gemini-2.5-flash, gpt-4.1, and Meta-SecAlign-70B — ASR reaches 0% on
    every model tested, including models the paper says "already achieve
    security mechanisms through training."
  - **Runtime overhead:** average total run time per agent task on AgentDojo
    is 6.09s; **policy enforcement itself contributes 0.0008s** — stated as
    confirming the policy-check layer adds negligible cost relative to agent
    execution.
  - **Progent-LLM (automated policy generation/update, Section 6):** using
    LLM-generated rather than hand-written policies reduces ASR to below 5%
    across models tested and to 1% in the best case — worse than the 0%
    hand-written-policy result, with the paper attributing most residual
    failures on ASB to injected malicious tools whose names/descriptions
    closely resemble legitimate ones, which an LLM without a prior trust
    list cannot reliably distinguish. The paper states this "reaffirms the
    necessity of human insight to craft policies that provably reduce the
    ASR to zero."
- **Why this matters for lawkeeper, stated precisely:** the 0%-ASR number is
  real and directly read, but it is a claim about Progent's specific
  binary-allow/block policy layer **catching every attack in its own
  threat model's test set**, not a general claim that deterministic
  privilege control eliminates all possible agent-tool-call risk. Worth
  citing accurately (deterministic policies achieve a provable, not merely
  empirical, guarantee against the specific attacks the benchmark encodes)
  rather than loosely as "Progent solves agent security."
- **Verdict: re-check item closed, adopt-the-distinction already logged by
  2026-12-03 (ask-as-fallback-on-block), no dependency** — confirms rather
  than changes 2026-12-03's verdict; the code-artifact question is now
  answered as "not located, access-limited," not silently dropped.

---

## 4. AgentSpec — a DSL for runtime enforcement of LLM-agent actions, read from primary source

New this pass, not previously queued. Surfaced via a Hugging Face papers
search for 2026-era agent runtime-enforcement work while following up on the
Open Plugins/Codex items above.

- **Source:** Haoyu Wang, Christopher M. Poskitt, Jun Sun, "AgentSpec:
  Customizable Runtime Enforcement for Safe and Reliable LLM Agents,"
  accepted at ICSE 2026 (IEEE/ACM 48th International Conference on Software
  Engineering), arXiv:2503.18666. Read via the Hugging Face papers connector
  (`hf://papers/2503.18666/paper.md`, arXiv's own HTML-converted text,
  confirmed by its `URL Source: https://arxiv.org/html/2503.18666` header).
  Sections 1–3 (introduction, background/problem definition, the full DSL
  grammar and semantics) read in full, roughly 36,000 characters. **Not
  read:** Section 4 (implementation details beyond the LangChain integration
  already summarized in the abstract/introduction), the full Section 5
  evaluation tables (only the abstract's own headline numbers are cited
  below), and Sections 6–8 (discussion, related work, conclusion).
- **License:** the paper states it is "open-sourced at GitHub" (citing its
  own reference `[AgentSpecRepo]`), but **the actual repository was not
  located or its license independently confirmed this pass.** GitHub's
  public `search/repositories` API, queried for the paper's own distinctive
  DSL keywords and the authors' likely affiliation (Singapore Management
  University, per Jun Sun's known affiliation), did not surface a
  plausible author-maintained match — several unrelated third-party repos
  named "agentspec"/"AgentSpec" exist (MIT/Apache-licensed, 0–4 stars) but
  none reference this paper's DSL syntax (`rule@...`, `trigger`, `check`,
  `enforce`, `end`) in a code search, and this session's GitHub access
  being scoped to `kooshikooo-lab/lawkeeper`/`falcun` prevented a direct
  lookup of a guessed canonical org/repo path. Recorded as **license
  unconfirmed**, not assumed permissive, pending a future pass that can
  locate the actual artifact.
- **The actual mechanism — a DSL distinct from every algebra this research
  base has logged so far, read from the paper's own formal grammar
  (Figure 3) and semantics (Section 3.3):** an AgentSpec program is a set of
  **rules**, each a five-part structure: `rule <Id>`, `trigger <Event>`,
  `check <Pred>*` (a conjunction of predicates), `enforce <Enforce>+` (one or
  more enforcement actions), `end`. Formally, a rule is a triple
  `r = (η_r, P_r, E_r)` — a triggering event, a set of predicate functions,
  and **a sequence of enforcement functions**, not a single verdict. This is
  the paper's own stated point of difference from "existing methods" (named
  explicitly as ToolEmu — pre-execution risk simulation with no enforcement
  — and GuardAgent — auto-generated guardrails requiring manual
  per-agent-instance implementation): AgentSpec enforces continuously, at
  runtime, against the agent's accumulating trajectory `τ_i`, not once
  before or after the fact.
  - **Events (triggers):** general (`state_change`, `before_action`,
    `agent_finish`) plus domain-specific events (e.g. weather/obstacle/
    signal/road events for autonomous driving, object-manipulation events
    for robotics) — the event vocabulary is explicitly extensible per
    domain, not fixed.
  - **Enforcements — four named primitives, and this is the structurally
    new finding relative to every prior entry in this research base's
    deny/ask/allow tally:** `user_inspection` (pause for human confirmation
    — the "ask" analog), `llm_self_examine` (invoke an LLM-based
    self-reflection mechanism, citing Reflexion, to decide the next step —
    an **automated, model-based reviewer as a peer enforcement primitive**,
    not a fallback on a block, structurally different from both Codex's
    Guardian (§2 above, a whole separate reviewer subsystem) and Progent's
    "feedback message" fallback (§3 above, attached only to an existing
    block)), `invoke_action(params)` (execute a specific corrective/
    redirecting action — closest to Omnigent's content-rewriting policies,
    already logged in `docs/RESEARCH_agent_harness_landscape.md`), and
    `stop` (hard termination). **A rule's `enforce` clause is a sequence of
    these, not a single returned verdict** — AgentSpec's model is "when
    triggered and checks hold, run this ordered list of interventions," not
    "compute one of {allow, deny, ask}." This is a genuinely different shape
    from every algebra logged so far (Omnigent/Claude Code/dsh/Hermes/
    goose's three-tier verdict; Cedar's two-tier forbid-wins; Progent's
    binary-block-plus-fallback-config) — it is closer to a general
    intervention pipeline than a decision function with a fixed codomain.
  - **No explicit default-allow/default-deny statement found in the grammar
    or semantics sections read this pass** — the paper does not appear to
    state what happens when no rule's trigger/check conditions are met
    (presumably implicit allow, by omission, matching every other system in
    this research base, but this is this pass's own inference, not a
    confirmed reading of the text, and is flagged as such rather than
    stated as fact).
- **Evaluated across three genuinely different domains, not just code
  agents — a real, sourced example of domain-general runtime enforcement**
  (relevant because every other entry in this research base's governance
  surveys is coding-agent-specific): code execution (RedCode-Exec, >90% of
  unsafe executions intercepted), embodied agents (SafeAgentBench, "all
  hazardous actions" eliminated across 10 hazard categories), and autonomous
  driving (FixDrive, "100% compliance," i.e. 0 law violations in tested
  scenarios) — plus millisecond-level enforcement overhead in every domain,
  and a follow-up experiment where OpenAI o1 auto-generates rules
  (95.56% precision / 70.96% recall for embodied agents; identifies 87.26%
  of risky code; prevents law-breaking in 5 of 8 AV scenarios when rules are
  generated zero-shot) — consistently weaker than hand-written rules, the
  same "automation trades completeness for reduced human effort" pattern
  Progent-LLM showed in §3 above, now confirmed a second time in an
  unrelated system.
- **One concrete thing worth logging for lawkeeper, precisely scoped:** the
  **ordered-sequence-of-enforcements** shape (as opposed to a single
  allow/deny/ask return value) is a real, citable alternative to the
  three-tier algebra this research base has otherwise found remarkably
  convergent across eight-plus independent systems. It is not a
  counter-example to that convergence (AgentSpec's `user_inspection` and
  `stop` primitives map cleanly onto "ask" and "deny"; it has no
  first-class "allow" primitive because allow is simply what happens when
  no rule fires) — but the *enforcement* side of the algebra (what happens
  once a decision beyond plain allow is reached) being a composable sequence
  rather than a single action is a genuinely different design axis from
  anything logged so far, and worth distinguishing explicitly from the
  decision-algebra question in any future lawkeeper design note that cites
  this research base's "ask" terminology.
- **Verdict: adopt-the-design (the ordered-enforcement-sequence idea, and the
  domain-general, non-coding-agent-specific framing as evidence runtime
  enforcement isn't inherently coding-agent-shaped), not a dependency
  pending the license question** — AgentSpec's own framework integration
  (LangChain-specific, extended to AutoGen/Apollo) has no direct bearing on
  lawkeeper's Claude-Code-specific `PreToolUse` hook, and the license is
  unconfirmed, so even the "worth-a-dependency" question cannot be answered
  responsibly this pass.

---

## 5. The Agentic AI Test Checklist / `agentest` — an open catalogue of 110 agent-action test designs and a deterministic offline runner, directly relevant to Law 18

New this pass, not previously queued. Surfaced via the same Hugging Face
papers search as the AgentSpec entry above, filtered toward Law 18's own
test-governance/oracle-independence angle rather than the runtime-gate angle.

- **Source:** unnamed/anonymized authorship in the HTML mirror read —
  "Testing What Agents Do: An Open Checklist of 110 Test Designs and an
  Offline, Deterministic Runner for Tool-Using LLM Agents," arXiv:2612.11767,
  published 9 December 2026 (per the HTML mirror's own `Published Time`
  header; the paper's own text says November 2026). Read in full via the
  Hugging Face papers connector (`hf://papers/2612.11767/paper.md`,
  confirmed by its own `URL Source: https://arxiv.org/html/2612.11767`
  header) — the entire paper is short enough to read in one pass (roughly
  14,600 characters), including its reference list.
- **License:** the test-design dataset itself is **CC BY 4.0**, stated
  directly in the abstract ("an open (CC BY 4.0) catalogue"). The
  accompanying runner, `agentest`, is **Apache-2.0**, also stated directly
  in the abstract. Both genuinely usable — this is the first entry in this
  pass's set with an unambiguous, paper-stated permissive license for both
  the data and the code.
- **What it actually is, and why it's squarely Law 18's domain, not
  adjacent to it:** a 110-row catalogue of test *designs* (not a benchmark
  that scores agents) across seven classes (terminal state, dependency
  ordering, handover and authorisation, prompt injection from untrusted
  content, tool allowlists, state drift across turns, metamorphic
  consistency) and four pillars (evals, security, privacy, responsible
  behaviour), 47 of which are flagged highest-priority (P0). Each row has a
  24-field schema including **oracle type** (terminal state, tool trace,
  allowlist, authorisation gate, human gate, metamorphic) as an explicit,
  named field — i.e. the catalogue requires every test design to declare
  what kind of oracle backs it, structurally the same discipline Law 18's
  theory cards already require (`docs/AI_CONSTITUTION.md` Law 18: "a
  machine-readable 'theory card' declaring its independent oracle,
  acceptance threshold, blind spot... and a trust level"), arrived at
  independently in a different domain (agent-action testing generally, not
  lawkeeper's own Python test suite specifically).
- **Three-valued verdicts, confirmed a second, independent time in this
  research base (after AgentAssay, already logged 2026-12-03):** every
  `agentest` check returns **pass, fail, or n/a** — and the paper states
  explicitly, as a design invariant: "missing evidence yields n/a, never a
  pass." This is the same Pass/Fail/Inconclusive shape AgentAssay's
  statistical-testing approach already motivated for lawkeeper's own Law 18
  trust-level question, but arrived at here through a completely different
  mechanism (deterministic rule evaluation over recorded traces, not
  confidence-interval-backed statistical sampling over live, non-
  deterministic runs) — two independently-motivated systems now converge on
  "don't collapse 'couldn't check' into 'passed,'" strengthening the case
  that this is a real requirement for agent-behavior oracles generally, not
  an artifact of one paper's statistical framing.
- **A genuinely new, concrete anti-gaming mechanism for an oracle's own
  validation — worth a dedicated callout, not something this research base
  has logged before in this specific shape:** the paper's "label-locked
  validation protocol" (Section 6) checks each test design against freshly
  built, held-out agent traces using two independent labellers who cannot
  see each other's labels and don't run the checks themselves; disagreements
  get a recorded adjudication rationale; a human audits a sample; then **a
  lock manifest hashes every trace, every label, and every resolution into
  one lock hash**, and "scoring code refuses to run if any locked file has
  changed" — predictions must be produced only after the lock and must carry
  its hash, and a label is never edited after a prediction (a later
  correction becomes a new round, not a retroactive edit). Read plainly,
  this is a structural defense against exactly the failure Law 18 exists to
  catch generally (a test or its oracle being quietly adjusted to make a
  result come out right) — but applied here to the *validation of the test
  designs themselves* rather than to lawkeeper's own application code. The
  specific mechanism (content-hash-lock the evidence before scoring,
  refuse to score against anything that changed after the lock) is a
  concrete, implementable idea lawkeeper's own `governed_test.py`/theory-card
  system does not currently have an analog for, and is worth logging as a
  named pattern ("lock the evidence, not just the verdict") rather than a
  vague "be more rigorous" gesture.
- **A second concrete technique worth logging — an explicit, automated
  self-test for rule genericity:** "A CI test renames every agent and tool
  and fails if any verdict change[s]" — i.e. the runner tests its own rules
  for accidental coupling to a specific vendor/agent/tool name by
  mechanically renaming everything and asserting the verdicts are
  unaffected. This is a directly transferable, cheap technique for
  verifying Law 18's own "independent oracle" requirement mechanically
  (a test whose oracle is secretly keyed to incidental identifiers rather
  than the actual property under test would fail this exact check) — worth
  logging as a candidate addition to lawkeeper's own guard-script test suite
  (`tests/test_guard_scripts.py`), not something to build now.
- **The runner's determinism claim, read as a real, checkable result, not
  marketing copy:** "repeated runs over 113 bundled agents gave
  byte-identical results, including with networking disabled" — the paper
  states this was run three times on an 8-core CPU (~3s per run) specifically
  including a run "inside a Linux network namespace with no connectivity,"
  with the three JSON reports byte-identical, and separately reports the
  runner's own test suite (617 tests, 4 skipped) passing at the cited commit.
  The rule path's only runtime dependency is PyYAML. This is a real,
  verifiable example of exactly the "offline, deterministic, no LLM-judge-
  in-the-loop" oracle architecture the research base's prior AgentAssay
  entry (2026-12-03) raised as a question without a concrete worked
  implementation; `agentest` is that worked implementation, for a
  structurally related but distinct problem (testing recorded agent-action
  traces against universal rules, not regression-testing an agent's own
  prompt/tool/model configuration).
- **Input format — a concrete, standards-based alternative to a bespoke
  trace format:** `agentest` consumes OpenTelemetry GenAI spans (`OTLP/JSON`
  or `OTLP/protobuf`, decoded with the Python standard library only), an
  optional A2A `AgentCard`, and MCP tool annotations
  (`readOnlyHint`/`destructiveHint`/`idempotentHint`) — i.e. it is built
  entirely on vendor-neutral, already-standardized observability and agent-
  description formats rather than inventing a bespoke schema, with
  framework-specific adapters (OpenAI Agents SDK, LangGraph, AutoGen,
  smolagents, n8n) explicitly isolated as "the only framework-specific code"
  that "computes no verdicts" — the detection/adaptation-vs-decision-logic
  split this research base has repeatedly found as a recurring good pattern
  (already logged for Hermes, dsh, and goose in
  `docs/RESEARCH_harness_hook_mechanisms_survey.md`) confirmed again here, in
  a test-runner rather than a live gate.
- **Verdict: adopt-the-design (three-valued pass/fail/n/a verdicts with
  n/a-never-counts-as-pass, confirmed a second independent time; the
  lock-the-evidence-before-scoring anti-gaming protocol; the rename-
  everything genericity self-test) as citable prior art for a future Law 18
  extension — not a dependency.** `agentest` tests recorded agent-action
  traces against universal rules; lawkeeper's own Law 18 governs tests of
  lawkeeper's own Python source. The two problems are adjacent, not
  identical, and nothing here argues for lawkeeper depending on or vendoring
  `agentest` itself — the transferable value is the three specific
  mechanisms named above, each of which could be checked against
  lawkeeper's own `governed_test.py`/theory-card implementation in a future
  session without needing this runner installed.

---

## What this pass found nothing new on

Per the task brief's own instruction: stated plainly rather than padded.

- **arXiv 2606.18168 ("All Smoke, No Alarm"), queued since 2026-11-05:**
  still not locatable. A direct `hf://papers/2606.18168/paper.md` lookup
  returned the same `HF_FS_NOT_FOUND` error as every prior pass, and
  `arxiv.org`/`export.arxiv.org` remain blocked at this session's egress
  proxy (confirmed again directly this pass, not assumed stale — see the
  access note above). A keyword search of the Hugging Face papers index for
  oracle/agent-authored-test-code terms surfaced many adjacent papers (see
  §5 above, which is one of them) but not this specific ID. Still queued;
  unchanged from 2026-12-03's own account of this item.
- **SourceFabric and Azure SRE Agent tool-access policies, queued since
  2026-12-03:** both hosts (`ssl.engineering.nyu.edu`,
  `learn.microsoft.com`) re-confirmed blocked by direct `curl` this pass,
  same failure mode as 2026-12-03. Not cited as findings; no new attempt to
  route around them.
- **Git-hook distribution/multi-repo policy tooling, beyond what's already
  on record:** no new, independently-verifiable candidate found this pass
  beyond 2026-10-29's HookRunner entry and the pre-commit extension-model
  item that has been queued, unread, since 2026-09-05 — still queued, not
  attempted this pass since nothing new surfaced pointing at it.
- No Falcun-relayed report was encountered or relied on this pass; nothing
  here traces through a secondary research report from another repo.

## Re-check when

- `open-plugins.com` — seventh-pass-running block. Re-attempt only if a
  future session's egress policy might differ; the correct fix remains a
  network-policy allowlist change, not another in-session workaround.
- `arxiv.org`/`export.arxiv.org` — blocked again this pass. arXiv 2606.18168
  is still waiting for it specifically, since the Hugging Face papers
  connector does not have it indexed under that ID.
- `ssl.engineering.nyu.edu` (SourceFabric) and `learn.microsoft.com`/
  `sre.azure.com` (Azure SRE Agent tool-access policies) — both still
  blocked; re-attempt directly if a future session's policy allows it.
- **AgentSpec's own code repository and license** — not located this pass.
  A future pass with either broader GitHub repo-lookup access (this
  session's scope is limited to `kooshikooo-lab/lawkeeper`/`falcun`) or a
  working `arxiv.org`/direct-paper-page route (which may list a code link
  this HTML mirror's excerpted sections did not surface) should resolve
  this before AgentSpec is cited as more than "adopt-the-design."
- **AgentSpec's own evaluation tables (Section 5) and related-work section
  (Section 7)** — not read this pass; only the abstract's headline numbers
  and the DSL's formal grammar/semantics (Sections 1–3) were read directly.
  Worth a dedicated read before citing specific per-domain evaluation
  methodology beyond the headline percentages already quoted above.
- **`agentest`'s per-check measurement results on larger fresh batches** —
  the paper states this is "under way and will be reported in a later
  version"; worth checking for a follow-up paper or dataset release in a
  future pass rather than citing the two small blind-round qualitative
  findings as settled per-check accuracy numbers.
- Progent's own author-maintained code repository — not located this pass,
  partly for the same GitHub-access-scope reason as AgentSpec's. Re-attempt
  with broader repo-lookup access before citing a specific implementation
  artifact (as opposed to the paper's own reported numbers, which are
  already directly sourced).
