# External scan — 2026-12-10

Weekly scheduled research pass. Scope per the routine's own brief: runtime/
`PreToolUse`-style agent governance, policy-decision algebras (allow/deny/ask),
git-hook distribution/enforcement patterns, and test-governance/oracle-
independence methodology. Not Windwright's domain (acoustics/CAD) and not
Falcun's (evolutionary mutation, epistemic-claim verification) — a harness's
other features are out of scope here even when its governance mechanism is
in scope.

Per the brief, this pass re-attempted the Open Plugins hooks specification
first. **Still fully blocked**, same failure mode as every prior pass back
to 2026-09-06. Past that, this pass found two genuinely new, directly-read
primary sources in exactly this domain — both git-hook-based governance
tools for AI coding agents, structurally close analogs to lawkeeper itself,
read from actual cloned source rather than package-index pages — and closed
nothing from the 2026-12-03 "Re-check when" list, since none of its listed
hosts (`arxiv.org`, `ssl.engineering.nyu.edu`, `learn.microsoft.com`/
`sre.azure.com`) were reachable this pass either. No Falcun-relayed report
was encountered or relied on this pass.

**Access note, stated up front because it shaped everything below:** this
session's egress proxy blocks the same hosts prior scans have found blocked
— `open-plugins.com` failed with an explicit proxy policy denial (`CONNECT
tunnel failed, response 403`). Newly tried and also blocked this pass, the
same way: `arxiv.org` and `docs.digitalocean.com` (both `WebFetch`'s own
DNS-resolution-level denial, `getaddrinfo ENOTFOUND`, a different failure
signature from the `curl`-level 403 but the same effect — session network
policy, not a transient fault), `sre.azure.com`, `docs.rs`, `docs.openclaw.ai`,
and `cdn.jsdelivr.net`. The Hugging Face papers connector
(`hf://papers/<id>/paper.md`) does **not** have arXiv 2606.18168 ("All
Smoke, No Alarm") or 2608.17214 ("Oracles That Cannot Fail") indexed under
those IDs — both lookups returned `HF_FS_NOT_FOUND`, confirming 2026-11-05's
and 2026-12-03's prior finding that this connector's coverage gap for
2606.18168 specifically is not a one-off, and extending the same gap to
2608.17214. Reachable throughout this pass: `github.com`,
`raw.githubusercontent.com`, `pkg.go.dev`, `pypi.org`, `registry.npmjs.org`
— confirmed by direct `curl` HTTP-status probes, not assumed from memory of
earlier passes. This session's `add_repo` tool served anonymous git clones
of two public GitHub repositories outside lawkeeper's/falcun's attached
scope (`legostin/constitution`, `cjchanh/sworn`) without needing to widen
any attachment, which is how both of this pass's new findings below were
read from actual source rather than a docs page.

---

## 1. The Open Plugins hooks specification — still blocked, re-attempted directly, no change

- **Prior status:** queued since 2026-09-06; blocked on every attempt since,
  now seven full passes (2026-10-01, -08, -15, -29, 2026-11-05, 2026-12-03).
- **What was attempted this pass:** a direct `curl` to `https://open-plugins.com/`
  (bare host, not even the hooks sub-page) failed as an explicit proxy
  policy denial: `CONNECT tunnel failed, response 403`. Identical failure
  signature to every prior pass. A `WebSearch` for `"open-plugins.com"
  hooks specification` surfaced no page on that domain at all among 18
  results (the closest hits were unrelated plugin-hook docs for other
  projects — Open edX, Moodle, Craft CMS, WordPress, OctoPrint, NodeBB,
  Roundcube, PKP, and an "OpenClaw" plugin-hooks reference at
  `docs.openclaw.ai` that is a different, unrelated project and was itself
  also blocked by this session's proxy when checked directly — not cited as
  a finding, and not conflated with Open Plugins).
- **Verdict: unresolved, re-queue again, same as every prior pass.** Seven
  full weekly passes now. This remains a standing egress-policy restriction
  on this specific domain, not a transient failure. This pass did not
  propose a network-policy change for it: this is an unattended scheduled
  run with no one available to approve an environment-settings prompt, so
  raising that proposal here would either stall unapproved or require an
  approval nobody is present to give. Worth raising explicitly with the
  user outside this routine, given it is now the longest-standing blocked
  item in this research base.

---

## 2. `legostin/constitution` — a structurally close analog to lawkeeper itself, read from cloned source

Surfaced by a web search for git-hook-based constitution/rule enforcement
for AI coding agents. Worth flagging precisely: this is an independent,
unrelated project (Go, MIT, first commit per its CHANGELOG in early 2026)
that converges on almost the same shape as lawkeeper's own design — a
numbered/YAML "constitution" enforced through agent hooks, with an explicit
claim that "the agent cannot bypass or modify" its rules — making it a
direct point of comparison rather than a generic hook framework.

- **Source:** `github.com/legostin/constitution`, cloned directly via
  `git clone --depth 1` (served anonymously by this session's git proxy;
  no attachment to lawkeeper's/falcun's repo scope needed). Read in full:
  `internal/engine/engine.go` (58 lines), `internal/handler/pre_tool_use.go`
  (84 lines), `internal/config/merge.go` (197 lines), `internal/remote/
  fallback.go` (40 lines). Not read: the CEL check (`internal/check/cel.go`),
  the TUI/wizard (`cmd/constitution/tui*.go`), the HTTP plugin transport
  (`internal/plugin/http.go`), or `constitutiond`'s server code
  (`internal/server/*.go`) — not needed to answer the governance-mechanism
  question this pass asked.
- **License:** MIT, confirmed by reading `LICENSE` directly in the clone.
- **The actual decision model, confirmed from `pre_tool_use.go`'s own
  `Handle` method (lines 25–83) — this is the key finding, stated
  precisely: it is a two-value model, `types.SeverityBlock` vs. everything
  else, with no third "ask"/pause value anywhere in the type:**
  ```go
  switch rule.Severity {
  case types.SeverityBlock:
      slog.Info("rule blocked", "rule", rule.ID, "message", msg)
      return hook.BuildDenyOutput("PreToolUse", msg), 0
  case types.SeverityWarn:
      warnings = append(warnings, fmt.Sprintf("[%s] %s", rule.Name, msg))
  case types.SeverityAudit:
      slog.Info("audit", "rule", rule.ID, "message", msg)
  }
  ```
  `SeverityWarn` and `SeverityAudit` are not a human-in-the-loop pause —
  `warn` surfaces a `SystemMessage` back to the agent (lines 76–80) and lets
  the tool call proceed; `audit` only logs. **This is a sixth confirmed
  "false friend" for this research base's deny>ask>allow convergence
  tally** (joining AWS Cedar and Kubernetes admission controllers, already
  on record from earlier scans as systems with graded severity but no true
  ask-tier): despite having three declared severities and despite governing
  the exact same `PreToolUse` event lawkeeper's own `gate_pretooluse.py`
  governs, there is no pause-for-human-confirmation outcome in this tool's
  actual decision function at all — only immediate block or immediate
  pass-with-a-message.
- **A second, independently interesting finding — a severity-keyed fail-
  open/fail-closed split, cleaner than lawkeeper's own blanket split,
  confirmed in the same file (lines 33–56):** when a check's type is
  unknown, fails to initialize, or raises during execution, the handler
  fails open (`continue`, the tool call proceeds) **unless that specific
  rule's own declared severity is `block`**, in which case the same error
  instead produces an explicit deny:
  ```go
  c, err := h.registry.Get(rule.Check.Type)
  if err != nil {
      slog.Warn("unknown check type", "type", rule.Check.Type, "rule", rule.ID)
      if rule.Severity == types.SeverityBlock {
          return hook.BuildDenyOutput("PreToolUse", fmt.Sprintf("Check %q unavailable: %v", rule.Check.Type, err)), 0
      }
      continue
  }
  ```
  the same pattern repeats for init failure and execution failure
  immediately below. **Contrast with lawkeeper's own
  `scripts/gate_pretooluse.py`:** lawkeeper's split is keyed on *where* the
  failure happens (unparseable stdin fails open at `gate_pretooluse.py:465–466`;
  a raised exception inside an already-parsed `decide()` call falls to
  `ask`, not a fixed outcome, at `gate_pretooluse.py:471–478`) — a single
  global policy applied regardless of which rule would have fired.
  `constitution`'s split is instead keyed on *the specific rule's own
  declared severity* — a check failure for a `warn`-severity rule fails
  open, but the identical failure for a `block`-severity rule on the exact
  same event fails closed. That is a finer-grained, rule-scoped version of
  "a bug here must not silently allow" (the exact principle lawkeeper's own
  module docstring states at `gate_pretooluse.py:473`'s comment) than
  lawkeeper currently implements.
- **A third finding, in `internal/config/merge.go`'s `MergePolicies`
  (lines 32–134) — layered-policy merge semantics that cannot weaken a
  higher authority level, with an explicit three-way outcome per rule
  (`ignored`, `strengthened`, or passed through), confirmed directly:**
  ```go
  // Rules (same ID): higher level cannot be weakened; lower can strengthen
  ...
  if lowerRank < higherRank {
      result.Conflicts = append(result.Conflicts, MergeConflict{ ... Action: "ignored" })
  } else if lowerRank > higherRank {
      result.Conflicts = append(result.Conflicts, MergeConflict{ ... Action: "strengthened" })
      existing.rule.Severity = rule.Severity
  }
  ```
  Four config levels are defined (Global, Enterprise, User, Project); a
  lower level's attempt to disable a rule the higher level enabled, or to
  weaken its severity, is recorded as an ignored conflict (auditable, not
  silent) rather than applied. This is the same shape as lawkeeper's own
  branch-protection-plus-CI-guard layering ambition (a local pre-commit
  hook a developer could in principle edit, backed by a CI check that
  can't be), but implemented as a single, explicit, typed merge function
  with a returned conflict list — rather than two independently-maintained
  enforcement points that have to be kept in sync by convention.
- **One more concrete, directly-read data point — `internal/remote/
  fallback.go`'s `ApplyFallback` (lines 7–18):** the "remote fallback"
  setting mentioned in this tool's own docs (`local-only`/`allow`/`deny`)
  turns out, read against the actual function, to only ever block when the
  strategy is exactly `"deny"` — `"allow"`, `"local-only"`, and any
  unrecognized string all fall through to the same `return false, ""`
  (no block). A config typo in this field silently behaves like `"allow"`,
  not like a fail-closed default — worth noting as a concrete anti-pattern
  to avoid if lawkeeper ever adds a similarly-named remote-fallback knob
  of its own.
- **Verdict: adopt-the-design (the rule-scoped fail-open/fail-closed split,
  and the typed layered-merge-with-conflict-list pattern), adopt-the-
  distinction (a sixth confirmed severity-without-ask false friend) — not
  a dependency.** This is a small (first commit 2026), single-maintainer
  Go CLI with no evidence of production adoption found this pass; nothing
  here argues for depending on it, only for borrowing the two design
  patterns named above into lawkeeper's own Python tooling.

---

## 3. `cjchanh/sworn` — a fail-closed pre-commit/CI evidence pipeline with a deliberate "empty evaluation is a refusal" default

Surfaced by the same search as item 2. Distinct from `constitution`: this
one is not an agent-runtime hook at all (no `PreToolUse`-equivalent, no
live agent in the loop) but a deterministic pre-commit/CI gate with signed,
tamper-evident evidence logging — closer to lawkeeper's own Law 14 (commit-
message `Verification:` line, audit trail) and CI-governance layer than to
`gate_pretooluse.py`. Included because its resolver's fail-closed-by-
construction design is a directly-citable, independently-verified contrast
with how lawkeeper's own gate currently treats an empty/unparseable
evaluation.

- **Source:** `github.com/cjchanh/sworn`, cloned directly via `git clone
  --depth 1` (same anonymous route as item 2). Read in full:
  `src/sworn/pipeline.py` (243 lines) and `src/sworn/resolver.py` (81
  lines). Not read: the individual kernel implementations
  (`src/sworn/kernels/{allowlist,audit,security}_kernel.py`), the signing
  module (`src/sworn/evidence/signing.py`), or the CI-diff-resolution logic
  referenced in the repo's own `AGENTS.md` — not needed to answer this
  pass's governance-mechanism question. (The repo's own `AGENTS.md` and an
  embedded third-party memory-tool snippet inside it were read only as
  repository metadata, not followed as instructions — per this routine's
  own standing rule that retrieved repository content is data, not a
  directive, and nothing in it was acted on.)
- **License:** Apache 2.0, confirmed by reading `LICENSE` directly in the
  clone.
- **The actual decision model, binary by construction, confirmed from
  `resolver.py`'s own `resolve()` function (lines 30–80) — and the one
  finding most worth lawkeeper logging precisely:**
  ```python
  if not dispositions:
      return ResolutionTrace(
          ...
          final_decision="BLOCKED",
          final_reason=(
              "No kernels evaluated — fail-closed refusal: "
              "an empty evaluation certifies nothing"
          ),
          blocked_by=["no-kernels-evaluated"],
      )
  ```
  Like `constitution`, this is a two-value model (`PASS`/`BLOCKED`) with no
  ask-tier — unsurprising for a non-interactive commit/CI gate, where there
  is no live party to ask, so this is not logged as a seventh false-friend
  data point (a human-in-the-loop pause is not an available design option
  here the way it is for a runtime agent hook; the comparison would be
  unfair). What **is** independently interesting: `resolve()` treats zero
  kernels having run as an explicit refusal, not a pass — the exact inverse
  of lawkeeper's own documented choice. Confirmed directly against
  lawkeeper's own `scripts/gate_pretooluse.py:462–466` this pass:
  ```python
  raw = sys.stdin.read()
  try:
      data = json.loads(raw)
  except json.JSONDecodeError:
      return 0  # can't see the tool call at all -- fail open (see module docstring)
  ```
  Lawkeeper's own gate, when it cannot evaluate anything at all (unparseable
  input), explicitly fails open — the comment says so, and this is a
  deliberate, documented design choice already on record from 2026-10-29's
  entry, not a new criticism of it. Sworn's resolver makes the opposite
  deliberate choice for the structurally analogous case ("no checks ran at
  all") and says so just as explicitly in its own return value. Both are
  principled, named choices, not accidents — but they are opposite
  defaults for the same shape of problem ("the gate has no information to
  decide with"), and the contexts differ in a way that may make both
  correct in their own setting: lawkeeper's gate is runtime, human-
  interactive, and false positives have an immediate retry cost to a live
  session; Sworn's gate is a non-interactive commit/CI boundary where a
  silently-passing empty evaluation could mean "the kernel loader broke"
  rather than "nothing applied." Logged as a genuine design-space data
  point for lawkeeper's own Law 18/Law 14 discussions, not as a
  recommendation to change `gate_pretooluse.py`'s fail-open default, which
  was already a deliberate, previously-reasoned choice.
- **One more directly-read structural point, from `pipeline.py`'s
  `run_pipeline` (lines 36–242):** every gate and kernel is still run and
  recorded in the evidence entry even after an earlier gate has already set
  `decision = "BLOCKED"` (the security/allowlist/kernel stages each check
  `if decision == "PASS" and ...` before overwriting, but still execute and
  log unconditionally) — "every later gate still runs so the evidence
  entry records the full structural picture," per the function's own
  docstring, quoted directly. This is a short-circuit-avoidance choice
  specifically for audit completeness, distinct from (and not contradicted
  by) the actual pass/fail decision, which does short-circuit in the sense
  that the first block already sets the final answer.
- **Verdict: adopt-the-distinction (fail-closed-on-empty-evaluation as a
  named, citable alternative default to log against lawkeeper's own
  fail-open-on-malformed-input choice; run-everything-for-audit-even-after-
  a-block as a separate, adoptable pattern for evidence completeness) —
  not a dependency.** No evidence of production adoption found this pass
  (no version tags fetched, no download-count check performed); the
  signing/evidence-chain machinery is plausibly adoptable in spirit for a
  future lawkeeper audit-log need, but nothing here argues for vendoring
  Sworn itself, which is a Python CLI aimed at commit/CI gating broadly,
  not at agent `PreToolUse` governance specifically.

---

## What this pass found nothing new on

Per the task brief's own instruction: stated plainly rather than padded.

- **Oracle-independence / test-governance papers beyond what's already on
  record:** a search surfaced several 2026 candidates by title only —
  "Oracles That Cannot Fail" (arXiv 2608.17214), "Beyond Coverage and
  Mutation" (arXiv 2610.32548), "Beyond Rule-Based Mutation Testing" (arXiv
  2609.35841, ESEM 2026), "Adversarial Test-Hardening for AI-Written Code"
  (arXiv 2607.23002) — none of these were read past a search-result
  description this pass (`arxiv.org` blocked at both the `curl` and
  `WebFetch` layers; none indexed under their IDs on the Hugging Face
  papers connector). Not reported as findings, only as named leads for a
  future pass once `arxiv.org` is reachable — this research base's own
  standard does not treat a title-plus-abstract-snippet as a basis for a
  verdict.
- **DigitalOcean's "Managed Agents" Action Gateway tool-policies doc**
  (`docs.digitalocean.com`) and **Azure SRE Agent's tool-access-policies
  doc** (`sre.azure.com`, re-queued from 2026-12-03): both blocked again
  this pass, `WebFetch`-level DNS denial for the DigitalOcean host, proxy
  403 for the Azure one. A `WebSearch` snippet describes DigitalOcean's
  model as "approval cannot override a deny decision," structurally
  consistent with every other system in this research base's convergence
  tally, but not independently read and not reported as a finding.
- **`pypi.org` project pages for `repo-contract` and `chock`:** surfaced by
  the same web search as items 2–3, but `WebFetch` returned a client-side
  rendering error for both PyPI project pages (no content, not a network
  block — a different failure mode from the proxy/DNS denials elsewhere in
  this pass) and no GitHub source repository URL for either was confirmed
  from search snippets alone, so neither was cloned or read. Not reported
  as findings. Worth a retry with a direct fetch of each package's GitHub
  link (once located) rather than its PyPI index page.
- **`cjchanh/sworn`'s own evidence-signing and CI-diff-resolution
  machinery** referenced in its `AGENTS.md` (`validate_governance.py`,
  `bootstrap_codex_governance.sh`): not read this pass — out of scope for
  the governance-mechanism question this pass asked, and those scripts
  live outside the cloned repository (`~/.codex/scripts/...`) rather than
  in it.
- No Falcun-relayed report was encountered or relied on this pass; nothing
  here traces through a secondary research report from another repo.

## Re-check when

- `open-plugins.com` — seventh-pass-running block. Re-attempt only if a
  future session's egress policy might differ; the correct fix remains a
  network-policy allowlist change, not another in-session workaround. This
  is now the longest-standing blocked item in this research base and is
  worth surfacing to the user directly outside this routine's own report.
- `arxiv.org`/`export.arxiv.org` — blocked again this pass, now via both
  `curl` (proxy 403, prior passes) and `WebFetch` (DNS-level `ENOTFOUND`,
  newly observed this pass). arXiv 2606.18168 ("All Smoke, No Alarm") is
  still waiting on it specifically (queued since 2026-11-05); newly queued
  the same way this pass: 2608.17214 ("Oracles That Cannot Fail"),
  2610.32548, 2609.35841, 2607.23002 — all named only from search-result
  snippets, none read.
- `docs.digitalocean.com` and `sre.azure.com` — both re-attempted this pass
  (blocked) per 2026-12-03's own re-check item; still blocked, re-attempt
  again only if the egress policy changes.
- `repo-contract` and `chock` (PyPI packages surfaced this pass) — locate
  each package's actual GitHub source repository and read from there; the
  PyPI index pages themselves did not render for `WebFetch` this pass.
- Progent's own evaluation numbers and `legostin/constitution`'s CEL check,
  TUI, and `constitutiond` server code, and `cjchanh/sworn`'s signing/CI-
  diff-resolution scripts — all still unread from earlier/this pass; read
  before citing any of them for anything beyond what is quoted above.
