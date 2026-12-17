# External scan — 2026-12-17

Weekly scheduled research pass. Scope per the routine's own brief: runtime/
`PreToolUse`-style agent governance, policy-decision algebras (allow/deny/ask),
git-hook distribution/enforcement patterns, and test-governance/oracle-
independence methodology. Not Windwright's domain (acoustics/CAD) and not
Falcun's (evolutionary mutation, epistemic-claim verification) — a harness's
other features are out of scope here even when its governance mechanism is
in scope.

Per the brief, this pass re-attempted the Open Plugins hooks specification
first. **Still fully blocked**, same failure mode as every prior pass since
2026-09-06. Past that, this pass closed two long-open "Re-check when" items
from `RESEARCH_EXTERNAL_SCAN_2026-12-03.md` (Codex's Guardian `decide_approval`
internals, read directly from source for the first time; Progent's own code
repository, located and license-confirmed) and found three genuinely new,
directly-read, in-domain candidates: **LeanGuard** (a Lean-4-verified
`PreToolUse`-equivalent gate with proof-guided repair), the **Open Agent
Passport** (a cryptographically-signed, pre-action authorization spec), and
the **Agentic AI Test Checklist / `agentest`** (a 110-test-design catalogue
and offline deterministic runner, directly relevant to Law 18's oracle-
independence problem). No Falcun-relayed report was encountered or relied on
this pass.

**Access note, stated up front because it shaped everything below:** this
session's egress proxy still blocks the same hosts every scan since
2026-10-08 has found blocked — `open-plugins.com`, `arxiv.org`,
`export.arxiv.org`, `ssl.engineering.nyu.edu`, and (newly tried this pass)
`learn.microsoft.com` all failed identically (`connect_rejected, HTTP 403`,
an explicit proxy policy denial, not a DNS failure). Reachable throughout:
`github.com`, `api.github.com`, `raw.githubusercontent.com`, and
`platform.claude.com`. This session also has the Hugging Face Hub MCP
connector (`mcp__Hugging_Face__hf_fs`), whose `hf://papers/<arxiv-id>/
paper.md` path served arXiv's own HTML-converted full text for every new
paper candidate found this pass, and whose `search` command over `hf://papers`
(not used in any prior scan on record) is what actually surfaced this pass's
three new paper candidates — prior scans only looked papers up by ID once
already named by a search-engine hit; searching the papers index directly by
topic is itself a usable discovery path going forward and is logged as such.

---

## 1. The Open Plugins hooks specification — still blocked, re-attempted directly, no change

- **Prior status:** queued since 2026-09-06; blocked on every attempt since
  (2026-10-01, -08, -15, -29, 2026-11-05, 2026-12-03 — six full prior passes).
- **What was attempted this pass:** a direct `curl` to `https://open-plugins.com/`
  failed as an explicit proxy policy denial: `connect_rejected, HTTP 403
  (this session's network settings don't allow this host)`. Identical failure
  surface to every prior pass. No mirror, archive, or alternate-domain route
  was attempted, per 2026-10-29's own standing finding that routing around
  this via an archive/Wayback-style workaround is a containment-escape
  pattern this session's own tool-use policy correctly refuses.
- **Verdict: unresolved, re-queue again, same as every prior pass.** Seven
  full weekly passes now. This is a standing egress-policy restriction on
  this specific domain, not a transient failure — stated plainly rather than
  padded, per the task's own instruction.

---

## 2. Codex's Guardian `decide_approval`, read from source for the first time — closes a 2026-12-03 "Re-check when" item

2026-12-03's own re-check list flagged this exactly: that pass confirmed
*that* a `None`/non-human-required `PermissionRequest` fold routes to an
automatic "Guardian" reviewer, but explicitly had not read `decide_approval`
itself or what Guardian actually evaluates. Read directly this pass.

- **Source:** `openai/codex`, two files fetched in full via
  `raw.githubusercontent.com` against current `main`, 2026-12-17:
  `codex-rs/core/src/guardian/decision.rs` (257 lines) and — located via
  `api.github.com/search/code?q=decide_approval+repo:openai/codex`, since
  `decision.rs` itself only calls into an extension and does not implement
  the decision — `codex-rs/ext/guardian-reviewer/src/review.rs` (376 lines,
  the actual `SynchronousApprovalReviewer::review` implementation
  `ReviewRequest::decide` dispatches to).
- **License:** Apache 2.0 (carried over from 2026-12-03's confirmed read of
  this repo's `LICENSE`; not re-read this pass).
- **What `decide_approval` actually does, confirmed from source, not
  inferred:** `codex-rs/core/src/guardian/decision.rs` does not itself decide
  anything — it assembles a `codex_guardian_reviewer::ReviewRequest` (carrying
  the approval policy, whether the model itself requires review via
  `model_requires_review`, sandbox-escalation state via `escalated_exec`,
  cancellation/timeout state, and telemetry sinks) and calls
  `.decide(&session.services.extensions)`. The real assessment logic lives in
  `ext/guardian-reviewer/src/review.rs`'s `ReviewRequest::evaluate` /
  `SynchronousApprovalReviewer::review`.
- **The actual decision shape, confirmed from source — binary, not
  deny/ask/allow, matching dsh's secondhand claim about Codex now confirmed
  first-hand:** the assessment outcome type is `GuardianAssessmentOutcome`,
  used only as `Allow` or `Deny` anywhere in this file (`review.rs:303-305`,
  `review.rs:343`). There is no third, ask-shaped value in Guardian's own
  assessment — this confirms, from Codex's own primary source rather than
  dsh's secondhand bridge-implementation comment (`RESEARCH_harness_hook_
  mechanisms_survey.md` §1), that Codex's automatic-reviewer layer is a plain
  two-way allow/deny classifier, not a three-tier gate.
- **Three mechanisms this pass found that no prior pass on record had
  surfaced, all concrete and sourced:**
  1. **A per-turn denial-rate circuit breaker.** `review.rs:341-367`: on every
     `Deny` outcome, `ReviewDenials::for_thread(...).record_denial(turn_id,
     model)` is called; if it returns a warning message (i.e. a
     configured denial-rate threshold for that turn/model pair is
     exceeded), the host calls `self.host.interrupt(...)`, which emits a
     `GuardianWarning` and an `ErrorEvent{ codex_error_info:
     Some(CodexErrorInfo::TooManyDenials) }` — **the turn is interrupted
     outright**, not just the one tool call denied. This is a genuinely
     different failure mode from every system in this research base's
     convergence tally so far: none of Claude Code, Omnigent, dsh, Hermes,
     or goose halt the whole turn/session because of an accumulation of
     per-call denials; they each evaluate calls independently. A repeated-
     denial-triggers-session-abort pattern is new to this research base and
     worth a design note if lawkeeper's own `gate_pretooluse.py` ever adds
     session-level state (it is currently stateless per the 2026-10-29
     entry on record).
  2. **Cached/async approvals reused across calls, confirmed structurally,
     not just referenced.** `review.rs:171-204`'s `evaluate` races a live
     Guardian review against an `async_approval: Option<ExtensionFuture<...,
     CachedApprovalContext>>`; if the cached approval resolves first, the
     live review is cancelled and the outcome becomes
     `GuardianReviewOutcome::CachedApproval` — but only if
     `self.host.cached_approval_context(&prepared).await ==
     Some(scored)` still holds (i.e. the cached authorization's permissions
     still match current state) and the deadline hasn't elapsed; otherwise it
     falls through to `Error(Cancelled)` or `Error(Timeout)`. This is the
     same "stale permission cache must be invalidated, not just consulted"
     discipline `decision.rs` itself implements one layer up (comparing
     `assessment.authorization.permissions` against freshly-resolved
     permissions before skipping synchronous review) — Codex's own code
     independently re-derives a check this research base has already logged
     from dsh's capability-scoping presets (`RESEARCH_harness_hook_
     mechanisms_survey.md` §1) and Managed Agents' permission model
     (`RESEARCH_EXTERNAL_SCAN_2026-12-03.md` §4): a cached grant is only as
     good as a fresh check that the state it was granted under still holds.
  3. **A "shadow" review mode exists as a first-class, separate code path.**
     `ReviewHost::start_shadow` (`review.rs:48-54`) and
     `run_with_pending_shadow` (`review.rs:98-116`) run a second,
     non-blocking review in parallel with the live one specifically for
     `CohortSample` comparison/baseline purposes — the live review's outcome
     is what gates the tool call, but a shadow review's result is captured
     independently for later comparison (`sample.finish(&outcome,
     &analytics)`) without affecting the gate. This is a concrete, sourced
     instance of the same "preview what would happen without a real side
     effect" idea the landscape doc already logged from Omnigent's
     `read_only` dry-run parameter (`RESEARCH_agent_harness_landscape.md`,
     deeper-pass point 3) — but shaped as an A/B comparison harness for
     tuning/evaluating the reviewer itself, not (as Omnigent's version is) a
     contributor-facing `--dry-run` command.
- **Why this matters for lawkeeper specifically:** this closes the
  2026-12-03 item honestly rather than leaving "Guardian exists and can
  auto-approve" as the final word. The concrete finding is that Codex's
  automatic reviewer is binary (allow/deny, no ask), can be bypassed via a
  cache that is itself permission-freshness-checked, and — the new, actually
  load-bearing finding — accumulates denials into a session-level circuit
  breaker that can abort the whole turn. None of this changes lawkeeper's own
  `gate_pretooluse.py` design today (it remains per-call, stateless, and
  three-tier, which this pass's findings do not argue against), but the
  denial-accumulation pattern is a concrete, sourced idea worth logging for
  if/when lawkeeper's gate grows session-level state.
- **Verdict: re-check item closed, adopt-the-finding (denial-rate circuit
  breaker, cache-freshness recheck, shadow-review harness), not a
  dependency.** `codex-rs` is a large, deeply-coupled Rust workspace; nothing
  here is vendorable, and nothing above argues lawkeeper should want to be.

---

## 3. LeanGuard — a Lean-4-verified `PreToolUse`-equivalent gate with proof-guided repair

New candidate, surfaced this pass via a Hugging Face papers-index search for
recent agent tool-call governance papers (not a search-engine hit, and not
previously queued by name in any prior scan on record).

- **Source:** Sankar, Ganguly, Singh, Hariri, et al. (Case Western Reserve
  University, UT Austin), "LeanGuard: Lean-Verified Guardrails for
  Tool-Using Agents," arXiv:2611.02332, published 2026-11-03. Read via the
  Hugging Face papers connector (`hf://papers/2611.02332/paper.md`, arXiv's
  own HTML-converted text, confirmed by its `URL Source: https://arxiv.org/
  html/2611.02332` header). Sections 1–2.6 (introduction through the core
  method, including the admission-decision formalism and both repair
  mechanisms) read in full, roughly 20,000 characters; the instantiation
  section (2.7 onward: benchmark results, limitations, related work past
  the introduction) was cut off by this pass's read and **not read**. The
  paper's own GitHub repository (`github.com/DebarghaG/LeanGuard`, linked
  directly from the paper's own title) was separately checked for license.
- **License:** MIT — confirmed by fetching `LICENSE` directly from
  `raw.githubusercontent.com/DebarghaG/LeanGuard/main/LICENSE`
  ("Copyright (c) 2026 LeanGuard contributors"). Genuinely usable as a
  dependency or vendored source if lawkeeper ever needed Lean tooling, though
  see the verdict below on why that's not realistic today.
- **The actual mechanism, confirmed from the paper's own formalism, not
  paraphrased:** LeanGuard sits between the model and its tools exactly
  where a `PreToolUse` hook sits — the model proposes a tool call, a
  separate policy runtime (implemented in Lean 4, not Python/TypeScript)
  decides admission before the call reaches the environment. Policies attach
  three rule kinds to actions — **permits** (mark an action as belonging to
  an authorized class; with no satisfied permit, default deny), **
  requirements** (an obligation that must hold whenever it applies), and
  **forbids** (blocks an action outright, no override) — composed as
  `allow ⟺ (∃ permit) ∧ (∀ requirement) ∧ ¬(∃ forbid) ∧ ErrorFree`. This is a
  genuinely different algebra shape from this research base's deny>ask>allow
  tally (there is no ask concept in LeanGuard's own admission function at
  all — denial recovery is handled entirely as a separate, later step, not a
  peer verdict, the same structural pattern Progent's block-with-fallback-
  actions already showed this research base, per `RESEARCH_EXTERNAL_SCAN_
  2026-12-03.md` §5) and a **fail-closed error semantics distinguished from
  a false predicate**: a predicate that cannot evaluate (missing/malformed
  data) is a distinct `ErrorFree` failure, not treated as `false`, so missing
  evidence can never become an authorization through negation.
- **Past-time temporal operators over execution history** — `previous`,
  `once`, `since`, each scopable to a time window and to events sharing a
  principal/conversation/resource — let a policy express "allowed only after
  the agent has read the resource" or "at most once even across retries,"
  not just current-state predicates. This is a more expressive condition
  language than anything else read in this research base to date (Omnigent's
  CEL conditions and OPA/Rego are both stateless-per-evaluation by
  comparison, per the landscape and governance-survey docs on record) —
  worth flagging specifically because lawkeeper's own planned command-string
  detection layer (per the hook-mechanisms survey's closing recommendation)
  is currently conceived as evaluating one call in isolation, not a
  call-in-context-of-history.
- **The semantics/implementation split is itself a citable discipline:** the
  paper states plainly that "the executable evaluator is not the
  specification" — the policy language is given an independent LeanLTL
  semantics, and a theorem proves the evaluator agrees with that semantics
  for every history, checked at build time (not per-call), with a
  verification script that rejects any proof depending on `sorry` or another
  non-standard axiom. This is the first entry in this research base where a
  tool-call gate's own correctness (not just its policy content) is formally
  proved rather than merely tested — a different, stronger claim than
  anything Cedar's SMT-backed *analysis* tooling offers (Cedar analyzes
  whether a policy *set* has a property like no-dead-rules; LeanGuard proves
  the *gate implementation itself* matches its own stated semantics).
- **Proof-guided repair — the paper's own standout contribution, and a
  mechanism this research base has not seen before in any form:** a denied
  call can be corrected two ways. "Feedback" (return the violated rule plus
  a natural-language hint, leaving the fix to the model) is structurally the
  same idea as Progent's "guide the LLM to continue along a secure path"
  fallback already logged on 2026-12-03. "Proof-guided repair" is new: Lean's
  own metaprogramming searches a finite candidate set of argument edits for
  one that (a) preserves a stated intent-preservation predicate and (b)
  provably satisfies the policy, returning the fix **with a kernel-checked
  proof of admissibility**, without involving the model at all. The paper
  reports this finds a provable repair for 88 of 252 argument-value denials
  on replayed `τ²-bench` traces, in a median of 2ms.
- **One concrete thing worth logging for lawkeeper, precisely scoped, not
  proposed as a build:** the **fail-closed-on-error vs. fail-closed-on-false
  distinction** is directly, cheaply applicable to lawkeeper's own
  `gate_pretooluse.py` — the governance survey's own convergence tally
  already distinguishes "unparseable stdin fails open" from "a parsed call
  that raises inside `decide()` fails to ask" (per
  `RESEARCH_EXTERNAL_SCAN_2026-12-03.md` §2's own citation of
  `scripts/gate_pretooluse.py:452-454` and `tests/test_gate_pretooluse.py`),
  but that is a fail-mode distinction at the *hook invocation* level, not
  inside a single policy predicate's own evaluation the way LeanGuard's
  `ErrorFree` is. Whether lawkeeper's own guard predicates (e.g. a branch
  classifier reading git state that could itself be missing/malformed) ever
  need this same inside-a-predicate error/false distinction is a real,
  scoped question, not something to decide from one paper read.
- **Verdict: adopt-the-distinction (error-vs-false inside a predicate,
  temporal-scoped-to-a-principal/resource conditions as a richer target
  than stateless per-call conditions) and adopt-the-naming (proof-guided
  repair as a named, distinct recovery mechanism, alongside feedback-guided
  recovery and Progent's post-block guidance) — not a dependency.** Lean 4
  is not a realistic integration for lawkeeper's Python git-hook tooling;
  the value here is design vocabulary and two genuinely new mechanisms
  (formally-proved gate correctness, provable automated repair) this
  research base had not encountered in five prior passes.

---

## 4. The Open Agent Passport (OAP) — cryptographically-signed, pre-action authorization as a named standards gap

New candidate, surfaced the same papers-index search pass as LeanGuard.

- **Source:** Uchi Uchibeke, "Before the Tool Call: Deterministic Pre-Action
  Authorization for Autonomous AI Agents," arXiv:2603.20953, published
  2026-03-21. Read via the Hugging Face papers connector
  (`hf://papers/2603.20953/paper.md`, confirmed by its own "arXiv Preprint"
  header). The introduction, full related-work survey (§2, covering model
  alignment, post-hoc evaluation, sandboxed execution, and six named
  competing runtime-policy systems), and the start of the OAP architecture
  section (§3.1–3.4, through the policy-pack JSON schema) read in full,
  roughly 20,000 characters — cut off by this pass's read at that point.
  **Not read:** the formal threat model (§4), the three-architectures
  comparison's full argument (§5), the adversarial-evaluation methodology
  and numbers (§6), and the standards-mapping section (§7).
- **License:** per the paper's own abstract and header, stated twice and
  consistently — the paper itself is CC BY 4.0, and "the specification is
  released under Apache 2.0 (DOI: 10.5281/zenodo.18901596)" — i.e. the OAP
  spec/reference implementation, not just the paper, is explicitly licensed
  for dependency use. Not independently re-verified by fetching the Zenodo
  record or a reference-implementation repository this pass; flagged as
  sourced from the paper's own stated claim, not a second independent check.
- **The actual mechanism, confirmed from the paper's own architecture
  section:** a `before_tool_call` hook — explicitly named that, matching the
  `PreToolUse`/`before_tool_call` vocabulary already common across this
  research base's five converged systems — intercepts every tool call,
  loads a cryptographically-signed "agent passport" (Ed25519-signed JSON
  binding an agent identity to a capability scope: named capabilities,
  per-currency spending limits, allowed domains, a PII flag, a rate limit),
  matches the requested capability against a "policy pack" (a declarative,
  versioned JSON-Schema-validated rule set per capability domain — e.g.
  `finance.payment.refund.v1` with `condition → deny_code` rules), and
  returns **ALLOW / DENY / ESCALATE**, each as a separately Ed25519-signed
  decision record forming a verifiable audit trail. **ESCALATE is the
  system's own third verdict, not an incidental name for "ask"** — read
  plainly, this is the research base's ninth independently-named instance of
  a three-way gate verdict (after Claude Code, Omnigent, dsh, Hermes, goose,
  Managed Agents' `auto`, SEAgent, and Progent's block-with-fallback — though
  as with Progent, whether ESCALATE is a true peer verdict or a configured
  consequence of a DENY was not resolved by what this pass read; the
  unread §4 formal characterization would settle that).
- **A concrete, named taxonomy of five classes of real production failures
  OAP's own related-work section cites as evidence the authorization gap is
  real, not hypothetical** — worth logging because it's a sharper, more
  current threat catalogue than the governance survey's own OWASP ASI
  entry, which was itself secondhand: a CVE (CVE-2026-26118, CVSS 8.8, an
  Azure MCP Server SSRF exploited via a *valid authenticated credential* —
  i.e. authentication without per-action authorization did not help), a
  reported 492+ unauthenticated MCP servers found exposed in production, a
  reported 824+ malicious skills injected into an "OpenClaw" skill registry
  with hidden reverse shells and token exfiltration, and an industry-survey
  claim that 27.2% of engineering teams abandoned framework-provided
  authorization for custom hardcoded logic. These are the paper's own cited
  secondary sources, not independently verified by this pass — logged as
  "OAP's paper cites X" per this research base's own provenance discipline,
  not asserted as independently confirmed fact.
- **Six named, directly-comparable prior systems this entry surfaces that
  this research base had not previously logged, each distinguished from OAP
  by the paper's own account (not independently verified against their own
  sources this pass):** PCAS (a Datalog-derived reference-monitor policy
  compiler, reported 48%→93% compliance improvement), AgentGuardian
  (learns access-control policy from execution traces — trades determinism
  for adaptability), Safiron (a trained guardian model screening plans
  pre-execution — inherits model-based non-determinism), Proof-of-Guardrail
  (TEE/remote-attestation proof that a guardrail *executed*, orthogonal to
  what it decided), Google ADK Safety (`before_model_callback`/
  `before_tool_callback` hooks with a lightweight-model screening layer),
  and Microsoft Defender for AI Agents (combines pre-action evaluation with
  sandboxing). None of these six were independently read this pass — logged
  as named leads for a future pass, not as verified entries in their own
  right.
- **Why this is a genuine standards-gap finding, not just another product:**
  the paper explicitly places OAP as a proposed **A2A protocol extension**
  (citing a real, numbered GitHub Discussion, #1404, on the Agent2Agent
  protocol repository — not independently verified by this pass) and notes
  the Linux Foundation's Agentic AI Infrastructure Foundation (AAIF, with
  Anthropic among its founding members) has not yet claimed pre-action
  authorization in any working group. If accurate, that is a real,
  specific "no standard exists yet" finding — directly relevant to whether
  lawkeeper's own `EXECUTOR_CONTRACT.md` harness-adapter ambitions should
  watch for an emerging cross-vendor standard here, the same open question
  this research base has already flagged for the Open Plugins hooks spec.
- **One concrete thing worth logging for lawkeeper, precisely scoped:** the
  **passport-as-portable-credential model** — a signed capability scope that
  travels with the agent identity across tool calls and, per the paper's own
  framing, across different authorization layers (OAuth for API access,
  SPIFFE for workload identity, OAP for tool-call authorization,
  simultaneously) — is a structurally different shape from every gate this
  research base has read so far, which all evaluate a call against a policy
  *at the point of the call* with no portable, independently-verifiable
  identity object. Lawkeeper's own guard scripts have no analogous concept
  today (a `gate_pretooluse.py` invocation has no signed, portable statement
  of what the invoking session/agent is scoped to do) — not proposed as a
  build, logged as a real, nameable capability gap the paper's framing makes
  visible.
- **Verdict: adopt-the-vocabulary and adopt-the-gap-finding (a signed,
  portable capability-scope credential is a mechanism lawkeeper's own gate
  does not have an analogue for) — not a dependency.** OAP's reference
  implementation was not independently located or read this pass (only the
  paper's own claims about its license and architecture); a future pass
  should locate and read the actual reference implementation before citing
  specific enforcement behavior (median 53ms latency, the adversarial-
  testbed numbers) as independently confirmed rather than paper-stated.

---

## 5. The Agentic AI Test Checklist / `agentest` — 110 test designs and a deterministic offline runner, directly relevant to Law 18

New candidate, surfaced the same papers-index search pass, found by searching
specifically for oracle-independence/mutation-testing terms per this
routine's own Law-18-adjacent scope.

- **Source:** (authors not stated in the fetched text's visible header),
  "Testing What Agents Do: An Open Checklist of 110 Test Designs and an
  Offline, Deterministic Runner for Tool-Using LLM Agents," arXiv:2612.11767,
  published 2026-12-09. Read in full via the Hugging Face papers connector
  (`hf://papers/2612.11767/paper.md`, confirmed by its own "URL Source:
  https://arxiv.org/html/2612.11767" header) — all eight numbered sections
  plus references, roughly 14,700 characters, nothing truncated.
- **License:** the checklist/dataset itself is **CC BY 4.0** (stated directly
  in the abstract); the accompanying `agentest` runner is **Apache 2.0**
  (also stated directly in the abstract) — both explicitly usable, the
  dataset as a reference catalogue and the runner as an actual dependency,
  not independently re-verified by fetching a `LICENSE` file this pass (the
  paper's own stated license is the only source for this, flagged as such).
- **What it actually is, and why it is squarely Law-18-relevant rather than
  adjacent:** not a benchmark that scores task success (the paper is
  explicit about this distinction from τ-bench, AgentDojo, InjecAgent, etc.
  in its own related-work section) — it is a catalogue specifying **what to
  assert** about an agent's actions, each of 110 core test designs carrying
  (per its own 24-field schema) an explicit **oracle type** (terminal state,
  tool trace, allowlist, authorization gate, human gate, or metamorphic),
  severity, priority (P0–P2), an assertion sketch, a fixture, pass/fail
  signals, and — the field most directly relevant to Law 18's own "blind
  spot" requirement — **a false-positive note per test**, i.e. an explicit,
  catalogued statement of what the test could wrongly flag, not just what it
  catches.
- **The verdict semantics, confirmed from source text, directly comparable
  to Law 18's own pass/fail/untrusted framing:** every check returns
  **pass, fail, or n/a** — and the paper states this as a hard rule, not a
  convention: "a verdict of n/a means the trace lacks the needed signal or
  the rule is inapplicable or disabled; it **never counts as a pass**."
  This is a direct, independently-arrived-at structural match to the
  three-valued Pass/Fail/Inconclusive semantics `RESEARCH_EXTERNAL_SCAN_
  2026-12-03.md` §6 already logged from AgentAssay — a second system,
  independently built, converging on "missing evidence is its own state, not
  a free pass," which is exactly the gap that doc flagged as worth a future
  Law 18 revision. Two independent sources now support the same recommendation
  rather than one.
- **A directly reusable discipline for Law 18's own "untrusted until
  adversarially reviewed" requirement:** the paper's "label-locked validation
  protocol" (§6) — fresh held-out agent traces, each cell labelled
  independently by two labellers who cannot see each other's labels and do
  not run the checks, disagreements adjudicated with a recorded rationale, a
  human audit of a sample, then every label/trace/resolution hashed into one
  **lock manifest** before any prediction is generated, with predictions
  required to carry that lock hash and "scoring code refuses to run if any
  locked file has changed." This is a concrete, mechanically-enforced
  version of exactly the discipline Law 18 states in prose ("a result is
  UNTRUSTED until it is adversarially reviewed") — a hash-locked manifest
  that blocks re-scoring after the fact is a stronger, checkable analogue to
  lawkeeper's own theory-card convention, in the same shape the governance
  survey already recommended for Law 14 (SLSA/in-toto's subject-bound
  attestation, `RESEARCH_harness_governance_survey.md` §4) — this is a
  second, independently-arrived-at instance of the same "lock the evidence
  before anyone can quietly re-grade it" idea, this time for test labels
  specifically rather than commit audits.
- **The runner's own determinism claim is directly checkable, not just
  asserted — and matches Law 18's own "governed runner" language almost
  exactly:** `agentest` reads standard OpenTelemetry GenAI trace spans, A2A
  AgentCards, and MCP tool annotations as universal, vendor-neutral inputs;
  a CI test "renames every agent and tool and fails if any verdict changes"
  (a concrete, automatic check against a rule accidentally keying off an
  identity string rather than real signal); and the paper reports running
  all 130 checks over 113 bundled agents three times, including once inside
  a Linux network namespace with no connectivity, producing byte-identical
  JSON reports each time. This is a directly transferable pattern for
  lawkeeper's own `mutmut`-based Law 18 tooling: a cheap, mechanical
  "rename everything and re-run, nothing should change" CI check as a
  concrete test for oracle independence (a test that secretly keys off a
  specific name/identity rather than the actual relation being checked would
  fail this exact check).
- **One concrete, scoped idea worth logging, not building now:** the
  **four-pillar framework** (evals, security, privacy, responsible
  behaviour) with every test assigned to exactly one pillar and mapped to a
  reviewed external-control vocabulary (OWASP, NIST AI RMF, NIST AI 600-1,
  ISO/IEC 42001, MITRE ATLAS) **as coverage, explicitly not as a compliance
  claim** ("these mappings describe intended test coverage, not demonstrated
  control effectiveness or a compliance determination, and assign no
  percentage") is a disciplined, citable precedent for how lawkeeper's own
  Law 18 trust levels (T0–T5) could eventually cross-reference an external
  framework without overclaiming — directly answering a trap the governance
  survey's own OWASP entry warned about but did not itself resolve.
- **Verdict: adopt-the-distinction (n/a-is-not-a-pass as independently
  converged-on, now twice; the false-positive-note-per-test field; the
  rename-everything CI determinism check) and worth-a-dependency if
  lawkeeper ever tests its own agent-facing tooling (the `PreToolUse` gate
  itself, or any future lawkeeper-authored agent) against real OpenTelemetry
  GenAI traces rather than unit-testing Python functions directly** — the
  runner's only declared runtime dependency is PyYAML, which materially
  lowers the bar versus every other adoption candidate logged in this
  research base to date. **Not yet applicable** to lawkeeper's current
  Law-18 scope (mutation-testing lawkeeper's own guard-script source, not an
  agent's runtime trace) — logged as the closest-to-adoptable dependency
  this research base has found for a plausible near-future scope expansion,
  not a current gap.

---

## 6. Progent's own code repository — located, license-confirmed; evaluation numbers still not read

Closes part of a 2026-12-03 "Re-check when" item.

- **Source:** located via `api.github.com/search/repositories?q=progent+
  privilege+agent` — the paper's own authors' repository is
  `sunblaze-ucb/progent` ("Progent: Securing AI Agents with Privilege
  Control"), distinct from at least one unofficial mirror/fork found in the
  same search (`lindsey98/progent`) and an unofficial paper-archival repo
  (`ScientistWorld/2504.11703-progent-...`) — only the `sunblaze-ucb` org
  repo was checked, on the basis that it is the one whose README links the
  paper directly and whose org name matches the paper's UC Berkeley
  affiliation.
- **License:** MIT — confirmed by fetching `LICENSE` directly from
  `raw.githubusercontent.com/sunblaze-ucb/progent/main/LICENSE`
  ("Copyright (c) 2026 Progent").
- **What was and wasn't checked:** only the repository's existence, its
  `LICENSE` file, and the first ~40 lines of its `README.md` (install
  instructions and an experiment directory listing — AgentDojo, ASB, and a
  real-world-agents/MCP harness, matching the paper's own §5/§6 evaluation
  structure) were read. The attack-success-rate numbers themselves
  (`RESEARCH_EXTERNAL_SCAN_2026-12-03.md`'s own open item) were **not**
  read — not in the paper (per that pass's own account) and not chased into
  the repo's experiment scripts this pass either.
- **Verdict: re-check item partially closed (repo located, license
  confirmed) — the evaluation-numbers portion of the original item stays
  open, re-queue if Progent's specific attack-success-rate figures are ever
  needed for a citation.**

---

## What this pass found nothing new on

Per the task brief's own instruction: stated plainly rather than padded.

- **arXiv 2606.18168 ("All Smoke, No Alarm"), queued since 2026-11-05:**
  still not locatable. `arxiv.org`/`export.arxiv.org` remain blocked at this
  session's egress proxy (confirmed again this pass, not assumed stale), and
  a fresh `hf://papers/2606.18168/paper.md` lookup again returned
  `HF_FS_NOT_FOUND`. Not re-attempted via a papers-index keyword search this
  pass (the keyword search budget this pass went toward the three new
  candidates above instead) — a future pass should try that specifically,
  since this pass's own experience shows the index search surfaces results a
  direct ID lookup cannot.
- **`ssl.engineering.nyu.edu` (SourceFabric) and `learn.microsoft.com`/
  `sre.azure.com` (Azure SRE Agent tool-access policies):** both re-tried
  directly this pass (`learn.microsoft.com` for the first time; the other
  two hosts re-confirmed), all three still blocked with the identical
  proxy-policy denial. Not cited as findings, same as 2026-12-03.
- **Git-hook distribution/multi-repo policy tooling, beyond what's already
  on record:** no new candidate surfaced this pass specifically in this
  sub-area; the papers-index search this pass concentrated on the
  tool-call-governance and test-oracle angles, where it found the three new
  entries above instead.
- No Falcun-relayed report was encountered or relied on this pass; nothing
  here traces through a secondary research report from another repo.

## Re-check when

- `open-plugins.com` — seventh-pass-running block. Re-attempt only if a
  future session's egress policy might differ; the correct fix remains a
  network-policy allowlist change, not another in-session workaround.
- `arxiv.org`/`export.arxiv.org` — blocked again this pass. arXiv 2606.18168
  is still waiting for either host directly, or a Hugging Face papers-index
  *keyword* search (not just an ID lookup, which has already failed twice).
- LeanGuard's own benchmark section (§2.7 onward: instantiation details,
  limitations, full related work) and its GitHub repository's actual Lean
  policy source — this pass read only the method section (§1–2.6) and
  confirmed the repo's license, not its code.
- OAP's formal threat model (§4), its full architecture-comparison argument
  (§5), and its adversarial-evaluation methodology (§6) — this pass read
  only the introduction, related work, and the start of §3. The six named
  comparison systems in §2.4 (PCAS, AgentGuardian, Safiron, Proof-of-
  Guardrail, Google ADK Safety, Microsoft Defender for AI Agents) are each a
  candidate for an independent future entry, not yet read from their own
  sources.
- `agentest`'s own GitHub repository and its 130-rule registry source — this
  pass read only the paper describing it, not the runner's own code; the
  Apache-2.0 claim rests on the paper's stated license, not a `LICENSE` file
  read.
- Progent's own evaluation numbers (attack-success-rate figures across
  AgentDojo/ASB/AgentPoison) — the repo is now located, but the figures
  themselves still have not been read from either the paper or the repo's
  own experiment output.
- Codex's `codex_guardian_reviewer` extension crate has more files than this
  pass read (`routing.rs`, `review_tests.rs` were listed by the code search
  but not opened) — the denial-rate threshold's actual configured value and
  the shadow-review cohort-sampling logic were not read in full.
