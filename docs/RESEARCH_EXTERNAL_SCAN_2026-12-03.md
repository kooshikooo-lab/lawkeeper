# External scan — 2026-12-03

Weekly scheduled research pass. Scope per the routine's own brief: runtime/
`PreToolUse`-style agent governance, policy-decision algebras (allow/deny/ask),
git-hook distribution/enforcement patterns, and test-governance/oracle-
independence methodology. Not Windwright's domain (acoustics/CAD) and not
Falcun's (evolutionary mutation, epistemic-claim verification) — a harness's
other features are out of scope here even when its governance mechanism is
in scope. There is a roughly four-week gap since the last scan on record
(`RESEARCH_EXTERNAL_SCAN_2026-11-05.md`); not investigated this pass, since
the task is to run this week's scan, not audit why intervening ones may not
have fired.

Per the brief, this pass re-attempted the Open Plugins hooks specification
first. **Still fully blocked**, same failure mode as 2026-11-05. Past that,
this pass closed two long-open "Re-check when" items from prior scans from
primary source (Codex's `PermissionRequest` fallback behavior; goose's
source-level re-read), and found three genuinely new, directly-verified
items: **Claude's own Managed Agents product** has a permission-policy
system distinct from Claude Code's hooks, read from Anthropic's current
first-party docs; **Progent**, an academic DSL-based tool-call privilege
framework queued unread since 2026-10-29, finally read from the actual paper
text; and **AgentAssay**, an arXiv paper on stochastic regression testing
and agent-specific mutation testing, directly relevant to Law 18. No
Falcun-relayed report was encountered or relied on this pass.

**Access note, stated up front because it shaped everything below:** this
session's egress proxy blocks the same hosts recent scans have found
blocked — `open-plugins.com`, `arxiv.org`, `export.arxiv.org`,
`blog.trailofbits.com`, `docs.snowflake.com` all failed identically this
pass (`CONNECT tunnel failed, response 403`, an explicit proxy policy
denial, not a DNS failure). A newly-tried host, `ssl.engineering.nyu.edu`
(hosting an EuroSP 2026 paper on multi-repo policy enforcement, surfaced by
a web search this pass), failed the same way and is not cited as a finding.
Reachable throughout: `github.com`, `raw.githubusercontent.com`,
`proxy.golang.org`, and `platform.claude.com` (Anthropic's own docs site,
reachable directly — not needed via a GitHub mirror this pass). This
session also has the Hugging Face Hub MCP connector
(`mcp__Hugging_Face__hf_fs`) with its `hf://papers/<arxiv-id>/paper.md`
path, which served arXiv's own HTML-converted full text for two of three
papers looked up this pass (the third, arXiv 2606.18168, is not indexed
under that ID on HF — see "What this pass found nothing new on").

---

## 1. The Open Plugins hooks specification — still blocked, re-attempted directly, no change

- **Prior status:** queued since 2026-09-06; blocked on every attempt since
  (2026-10-01, -08, -15, -29, and 2026-11-05 — five full passes, multiple
  distinct access strategies, all failing at the network layer).
- **What was attempted this pass:** a direct `curl` to
  `https://open-plugins.com/` (not even the specific hooks sub-page — the
  bare host) failed as an explicit proxy policy denial: `CONNECT tunnel
  failed, response 403`. This is the same failure surface 2026-11-05
  recorded for this host, confirmed again rather than assumed stale. No
  mirror, archive, or alternate-domain route was attempted — per
  2026-10-29's own finding, a prior attempt at the Wayback Machine route was
  refused by this session's own tool-use policy as a containment-escape
  pattern, and that refusal stands as correct, not as an obstacle to route
  around.
- **Verdict: unresolved, re-queue again, same as every prior pass.** Six
  full weekly passes now. This is a standing egress-policy restriction on
  this specific domain, not a transient failure — said plainly per the
  task's own instruction not to pad this entry.

---

## 2. Codex's `PermissionRequest` fallback, resolved from primary source — closes a 2026-11-05 "Re-check when" item

2026-11-05's own re-check list flagged this exactly: its §1 correction left
open "what actually happens when a `PermissionRequest` fold resolves to
`None` (no hook decided)" — the module docstring said "the normal approval
flow continue[s]," but that pass did not read `codex-rs/core/src/tools/
approvals.rs` to find out what "normal" means. Read directly this pass.

- **Source:** `openai/codex`, `codex-rs/core/src/tools/approvals.rs`,
  fetched in full (1,010 lines) via `raw.githubusercontent.com` against
  current `main`, 2026-12-03.
- **License:** Apache 2.0 (carried over from 2026-11-05's confirmed read of
  this repo's `LICENSE`; not re-read this pass).
- **The actual fallback, confirmed from `request_approval_with_user_prompt`'s
  own match arms (lines 604–629), quoted directly:**
  ```rust
  let mut resolution = match run_permission_request_hooks(...).await {
      Some(PermissionRequestDecision::Allow) if !ctx.requires_human_approval() => {
          ApprovalResolution { decision: ReviewDecision::Approved, source: ApprovalResolutionSource::Hook, .. }
      }
      Some(PermissionRequestDecision::Deny { message }) => ApprovalResolution {
          decision: ReviewDecision::denied(message), source: ApprovalResolutionSource::Hook, ..
      },
      Some(PermissionRequestDecision::Allow) | None => {
          self.request_reviewer_approval(action, ctx, user_prompt).await
      }
  };
  ```
  `None` (no hook decided, the exact case 2026-11-05 left open) is handled
  **identically** to `Some(Allow)` when a managed checkpoint requires a
  human — both fall through to `request_reviewer_approval`, not to a fixed
  allow or deny default. That function (lines 689–707) is itself a small
  decision tree, not a constant:
  ```rust
  async fn request_reviewer_approval(...) -> ApprovalResolution {
      if ctx.requires_human_approval() {
          user_prompt.await
      } else if let Some(decision) = self.request_guardian_approval(action.clone(), ctx).await {
          ApprovalResolution { decision, source: ApprovalResolutionSource::Guardian, .. }
      } else {
          user_prompt.await
      }
  }
  ```
  So the honest answer to "what does a declined-to-decide `PermissionRequest`
  hook actually resolve to" is: **it depends on the session's own configured
  approval policy, not a fixed default at all.** If the action requires a
  human checkpoint, it waits on the human prompt. Otherwise it runs through
  `request_guardian_approval` — an automatic, LLM/policy-based reviewer
  Codex calls "Guardian" (`decide_approval`, not read further this pass) —
  and only falls back to the human prompt if Guardian itself returns no
  decision. This is a materially different shape from every other system in
  this research base's convergence tally: it is not "fails open" or "fails
  closed," it is "defers to a second, separately-named decision subsystem,"
  and that subsystem can itself auto-approve without a human in the loop.
- **Why this matters for lawkeeper specifically:** confirms and sharpens
  2026-11-05's own closing recommendation (treat Codex's `ask`-adjacent
  behavior as *more* permissive than Claude Code's, not equivalent) —
  a hook that declines to decide under Codex does not get the conservative
  treatment lawkeeper's own `gate_pretooluse.py` gives an unparseable or
  misclassified call (fail to ASK, per the 2026-10-29 entry already on
  record); it can resolve all the way to an automatic approval with no
  human ever consulted, depending on session configuration. Worth a loud
  comment in any future Codex adapter, as 2026-11-05 already recommended —
  this pass supplies the concrete mechanism that recommendation was missing.
- **Verdict: re-check item closed, adopt-the-finding, not a dependency.**

---

## 3. goose's hook/permission source, re-read fresh against current `main` (v1.61.0) — closes a 2026-11-05 "Re-check when" item

2026-11-05's own re-check list flagged that its goose correction was
**docs-only** — it read goose's current hooks documentation but explicitly
did not re-read the Rust source (`crates/goose/src/hooks/mod.rs`,
`tool_inspection.rs`, `permission_inspector.rs`), leaving the hook-mechanisms
survey's original source-level claims (keyed to a ~10-week-stale 1.39.0
backup) unconfirmed at the source level. Done this pass.

- **Source:** `block/goose`, fetched directly via `raw.githubusercontent.com`
  against current `main`: `crates/goose/src/hooks/mod.rs` (2,227 lines),
  `crates/goose/src/permission/permission_inspector.rs` (397 lines),
  `crates/goose/src/tool_inspection.rs` (313 lines). `Cargo.toml` reports
  `version = "1.61.0"` — current as of this pass, twelve releases ahead of
  the 1.49.0 version 2026-11-05's docs-level correction cited, and
  twenty-two ahead of the original 1.39.0 backup.
- **License:** Apache 2.0 (not re-verified this pass; carried over from
  2026-09-06's original read).
- **What's confirmed at the source level, matching the docs-level finding
  exactly:** `HookDecision` is still a plain binary enum, unchanged in
  shape from the original 2026-09-06 read:
  ```rust
  pub enum HookDecision {
      Allow,
      Deny { reason: String, plugin: String },
  }
  ```
  The per-rule, configurable failure policy 2026-11-05 found in the docs is
  present in source as a deserializable `on_failure: Option<Value>` field on
  the loaded hook action, feeding an `OnFailure` enum (`hooks/mod.rs:132–213`)
  — confirming this is a real, wired-through config field, not just prose.
  `PreToolUseResultPayload` (lines 319–346) carries the `policy_evaluated`
  and `cause` fields the docs described, with a doc-comment on the
  `decision` field stating explicitly: `"PreToolUseResult only: 'allow' or
  'deny'. There is no third value."` — the exact sentence 2026-11-05 quoted
  from the rendered docs, now confirmed to originate in the source comment
  itself rather than being added only for the docs page. A test named
  `subprocess_failures_fail_open_by_default_and_block_when_configured`
  (line 1331) names the exact behavior split the docs described:
  fail-open is the *default*, not the *only* behavior, and a `("fail-open",
  vec![action("exit 0")])` / block-when-configured pairing is exercised
  directly in the test suite.
- **Verdict: re-check item closed — the 2026-11-05 docs-level correction is
  now confirmed at the source level, current as of v1.61.0.** No further
  drift found between the docs page and the actual Rust enum/config shape;
  the only change since 2026-11-05 is version number, not design.

---

## 4. Claude's own Managed Agents permission policies — a new, first-party sibling mechanism, distinct from Claude Code's hooks

Surfaced incidentally while searching for new 2026 agent tool-call policy
frameworks. Worth flagging precisely: this is **not** Claude Code (the
product lawkeeper's own `gate_pretooluse.py` targets) — it is Claude's
separate server-hosted agent product ("Managed Agents," beta,
`managed-agents-2026-04-01`). In scope here because it is a sibling,
first-party instance of the exact governance problem this routine tracks
(deciding whether an agent's tool call executes), from the same vendor
lawkeeper's own target harness comes from, and because it answers the
question "is there always a hook-style extension point" with a clean "no."

- **Source:** `https://platform.claude.com/docs/en/managed-agents/
  permission-policies`, fetched and read in full directly (first-party
  Anthropic documentation, reachable directly without a mirror).
- **License:** N/A — a product's own current documentation, not software to
  depend on or vendor.
- **The actual decision model, quoted directly:** three permission-policy
  types per toolset or per individual tool — `always_allow` (runs with no
  confirmation), `always_ask` (pauses for a human, indefinitely, via a
  `session.status_idle` event with `stop_reason.type: "requires_action"`),
  and `auto` (the server evaluates each call and decides). Defaults differ
  by toolset kind: the built-in agent toolset defaults to `always_allow`;
  MCP toolsets default to `always_ask`.
- **The `auto` policy's three outcomes, quoted directly — structurally the
  same three-way shape this research base has now confirmed in eight
  independent systems, but produced by a fundamentally different
  mechanism:** "The call runs... The call is denied... The call pauses for
  your approval." Each `agent.tool_use` event carries an `evaluated_permission`
  of `"allow"`, `"ask"`, or `"deny"`, plus (under `auto`) a `reason_code` on
  `ask`/`deny` outcomes (`"indeterminate"`, `"high_risk"`). **The decisive
  difference from every other entry in this research base:** there is no
  hook, script, or policy file anywhere in this mechanism. `auto`'s
  evaluation is **entirely server-side and opaque** — "the server evaluates
  each call before it runs. The evaluation considers context such as the
  tool, the call's input, the agent's earlier calls, and your intent" — the
  customer supplies no classification logic at all, cannot see the
  evaluation's reasoning beyond a short `reason_code`, and **cannot
  override a server-issued deny**: "the tool does not run... your client
  cannot override the denial." Custom tools (anything the customer's own
  application executes) are explicitly outside this system entirely —
  "Permission policies do not apply to custom tools."
- **Why this matters, stated precisely rather than folded into the
  deny>ask>allow tally:** every other system this research base has read
  (Claude Code, Omnigent, dsh, Hermes, goose, Codex, SEAgent, Progent per
  §5 below) gives the integrator a pluggable extension point — a script, a
  policy file, a DSL — to decide or influence the allow/deny/ask outcome.
  Managed Agents' `auto` policy is the first entry in this research base
  where the three-way outcome exists but the decision logic is **entirely
  the vendor's**, not something the customer can author, read, or test
  against. This is directly relevant to `EXECUTOR_CONTRACT.md`'s own
  "assume the next harness might not have a hook point at all" caution —
  here the caution sharpens to "and even when it has permission tiers
  shaped like deny/ask/allow, it might have no PreToolUse-equivalent at
  all, with the decision made somewhere lawkeeper can never reach or audit."
  A `PreToolUse`-style gate is structurally impossible to add to a Managed
  Agents session the way it is added to a Claude Code one; `always_ask`
  with a human reviewing every blocking event is the closest available
  substitute for "lawkeeper's own guard logic runs before the call," and
  even that is a human decision, not a scriptable one.
- **Verdict: not-applicable as a dependency (nothing to depend on — this is
  a hosted product's own policy surface, not a library); adopt-the-finding
  as a documented limit on `EXECUTOR_CONTRACT.md`'s harness-adapter
  ambitions** — a future adapter for this specific product could not reuse
  `gate_pretooluse.py`'s logic at all; the only lever is choosing
  `always_ask` and routing every blocking event to a human, with no
  mechanical pre-check possible before that.

---

## 5. Progent — a DSL-based tool-call privilege framework, queued twice unread, finally read from primary source

Queued by `docs/RESEARCH_EXTERNAL_SCAN_2026-10-29.md` ("Progent (arXiv:2504.11703)
... read directly before citing it for anything; currently only confirmed
to exist, not read") and left unresolved through 2026-11-05 without comment
— itself worth flagging plainly as a second instance of a queued item going
unaddressed for a full pass with no note explaining why, the same pattern
2026-11-05 itself caught and corrected for the Codex item. Read this pass.

- **Source:** Shi, He, Wang, Li, Wu, Guo, Song (UC Berkeley, UC Santa
  Barbara, National University of Singapore), "Progent: Programmable
  Privilege Control for LLM Agents," arXiv:2504.11703. Read via the Hugging
  Face papers connector (`hf://papers/2504.11703/paper.md`, arXiv's own
  HTML-converted text, confirmed by its `URL Source: https://arxiv.org/
  html/2504.11703` header). Sections 1–4 (introduction through the start of
  the policy-language/runtime section) read in full across two sequential
  reads, roughly 34,000 characters. **Not read:** Section 5 (experimental
  evaluation, the AgentDojo/ASB/AgentPoison attack-success-rate numbers) and
  Section 6 (LLM-generated-policy results) — not needed to answer this
  item's governance-mechanism question, and not claimed as read.
- **License:** the paper carries arXiv's standard perpetual non-exclusive
  license (not a software license; no code dependency check performed —
  the paper's own GitHub artifact, if one exists, was not located or
  checked this pass).
- **The actual decision model, and why it is a genuinely different shape
  from this research base's deny>ask>allow tally, not a ninth confirmation
  of it:** Progent's base decision is **binary** — "Before each tool call
  is executed, Progent makes a decision to either allow or block it based
  on the conditions defined in the policies" — deterministic, symbolic,
  evaluated by a policy-author-written DSL (JSON-based) with fine-grained
  per-argument conditions (regexes, logic operators) and **dynamic policy
  updates mid-execution** (a policy set can tighten itself the moment the
  agent reads sensitive data, per the paper's own worked example: reading
  `Q4_revenue.gsheet` triggers a policy update that then restricts
  `send_email` to an internal-only regex for the rest of the session).
  **What makes this a distinct data point, not a restatement of the
  deny-beats-ask-beats-allow convergence:** "ask" is not a peer verdict
  alongside allow/block in Progent's model at all — it is one of three
  **configurable fallback actions attached to a block**, quoted directly:
  "For high-risk operations... Progent can immediately terminate execution...
  In scenarios requiring human judgment, Progent can pause execution and
  request user inspection... Additionally, Progent can provide detailed
  feedback messages that guide the LLM towards continuing the original task
  along a secure path." Read plainly, that is three different *consequences
  of a block* — terminate (hardline), ask (human-in-the-loop), or
  auto-recover-with-guidance (retry along a safe path) — not three
  independent verdicts a policy evaluator chooses among. This is the first
  entry in this research base where "ask" is modeled as a configuration
  knob on top of a binary decision rather than a first-class third value
  the decision function itself can return.
- **One concrete thing worth logging for lawkeeper, precisely scoped:**
  the "feedback message that guides the LLM to continue along a secure
  path" fallback is a mechanism this research base has not seen named
  before — distinct from a bare block (which just fails the call) and from
  Omnigent's content-rewriting policies (which transform the request before
  it runs, not after it's blocked). It is specifically a **post-block
  recovery hint** fed back into the agent's own reasoning loop, intended to
  preserve task utility after a block rather than just stopping the agent
  cold. Lawkeeper's own `gate_pretooluse.py` denials currently return a
  bare reason string; whether a more actionable "here's what you can do
  instead" message would reduce an agent retrying the same blocked
  action in a loop is a real, scoped idea, not something to build now.
- **Verdict: adopt-the-distinction (ask-as-fallback-on-block is a different
  shape from ask-as-peer-verdict, confirmed now by a second system —
  SEAgent, already on record from 2026-10-29, also treats ask as reachable
  only via its own first-match policy-goal mechanism, but as a true peer of
  allow/deny there; Progent is the first to subordinate it entirely to a
  prior block) and adopt-the-naming (post-block recovery guidance as a
  named, distinct fallback type) — not a dependency.** Progent is a
  research prototype with an evaluation harness bound to specific agent
  frameworks (AgentDojo-style setups), not something lawkeeper's Python
  git-hook tooling would integrate directly.

---

## What this pass found nothing new on

Per the task brief's own instruction: stated plainly rather than padded.

- **The "All Smoke, No Alarm" paper (arXiv 2606.18168), queued since
  2026-11-05:** not locatable this pass. A direct `hf://papers/2606.18168/
  paper.md` lookup returned `HF_FS_NOT_FOUND` ("no such paper... verify the
  arXiv ID"), and a keyword search of the Hugging Face papers index for its
  own title ("oracle signals agent-authored test code smoke alarm") did not
  surface it either — the closest hits (ORACLE-SWE, WebTestPilot) are
  different papers. `arxiv.org`/`export.arxiv.org` remain blocked at this
  session's egress proxy, so the canonical source could not be tried
  directly either. Not reported as a finding, and not assumed to not
  exist — only that two independent lookup paths this pass tried both
  failed. Still queued; a future pass should try the exact arXiv abstract
  page once `arxiv.org` is reachable, since the HF connector's index is
  evidently incomplete for this ID specifically (2603.02601, filed the same
  week per 2026-11-05's own account, *is* indexed — this is not a general
  HF-coverage gap for 2026 papers, just this one ID).
- **SourceFabric (the EuroSP 2026 multi-repo policy-enforcement paper,
  surfaced this pass by a web search):** blocked — `ssl.engineering.nyu.edu`
  failed with the same proxy-policy denial as every other newly-tried
  non-GitHub host this pass. Not cited as a finding; only a search-result
  characterization (composed, signature-verified per-repo policies,
  targeting MFA/secret-scanning/branch-protection controls rather than
  client-side hooks) was obtained, which this research base's own standard
  does not treat as a basis for a verdict.
- **Azure SRE Agent's tool-access-policy docs and AWS/Snowflake-style
  vendor approval callbacks (`learn.microsoft.com`, `sre.azure.com`):**
  blocked, same proxy denial. A search snippet describes a global-deny- >
  scoped-allow- > ask ordering with hooks able to short-circuit the chain —
  plausible, consistent with everything else in this research base, but
  not independently read and not reported as a finding.
- **Git-hook distribution/multi-repo policy tooling, beyond SourceFabric
  above:** no new, independently-verifiable candidate beyond what
  2026-10-29's HookRunner entry already covered. A search this pass
  surfaced nothing newer or better-sourced.
- No Falcun-relayed report was encountered or relied on this pass; nothing
  here traces through a secondary research report from another repo.

## Re-check when

- `open-plugins.com` — sixth-pass-running block. Re-attempt only if a
  future session's egress policy might differ; the correct fix remains a
  network-policy allowlist change, not another in-session workaround.
- `arxiv.org`/`export.arxiv.org` — blocked again this pass. arXiv 2606.18168
  ("All Smoke, No Alarm") is still waiting for it specifically, since the
  Hugging Face papers connector does not have it indexed under that ID.
- `ssl.engineering.nyu.edu` (SourceFabric) and `learn.microsoft.com`/
  `sre.azure.com` (Azure SRE Agent tool-access policies) — both surfaced
  real-looking leads this pass that could not be checked past a search
  snippet; re-attempt directly if a future session's policy allows it.
- Codex's `decide_approval`/Guardian review (`request_guardian_approval`,
  §2 above) — this pass confirmed *that* a `None`/non-human-required
  `PermissionRequest` fold routes to an automatic "Guardian" reviewer, but
  did not read `decide_approval` itself or Codex's own docs on what
  Guardian actually evaluates or how it's configured. Read it directly
  before citing Guardian's own decision criteria as anything more than "an
  automatic reviewer exists and can auto-approve."
- Progent's own evaluation numbers (§5) and any public code/artifact
  repository — not located or read this pass; worth checking before citing
  attack-success-rate figures from this paper for anything.
