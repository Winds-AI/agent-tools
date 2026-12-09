---
name: context-engineering
description: How to think when designing and iterating prompts and runtime context for any AI system (agents, single API calls, recurring tasks, multi-model pipelines, embedded AI). Use when authoring, auditing, or refining system prompts, tool surfaces, dynamic context, or prompt-iteration loops.
---

# Context Engineering

Prompt engineering is really **context engineering**: shaping everything the target model sees at runtime — instructions, tool names/descriptions/schemas/returns, API and inference parameters, message roles, and dynamic data flow — so it makes the right decisions reliably.

Treat this skill as an empirical engineering lens, not a fixed checklist. Scale the process to the stakes: a low-stakes, one-shot prompt needs a short direct draft and a quick check, not a full eval pipeline.

## 1. System vs. Context Boundary

Before writing prompt prose, decide what belongs **outside prose**:

- **Solve deterministic problems deterministically.** If a rule can be checked as an unambiguous pass/fail — validation, parsing, routing, state tracking, permissions, rigid formatting — put it in code, schemas, or tool interfaces, not prose.
- **Right-size intelligence when scale or stakes justify it.** Code vs. one general LLM is not binary: scoped classification or routing often belongs in a fast specialized classifier, and high-volume or latency-sensitive systems can route routine cases to smaller models while reserving stronger ones for hard or high-stakes cases.
- **Enforce side effects structurally.** Put permissions, least-privilege scoping, and write-action validation in code — treat model output as a proposed action, verify authorization and current state at commit, and make retries idempotent. Tell the target about code-side constraints that affect its planning so it does not loop on denied actions.
- **Treat external and retrieved text as untrusted data.** Grant it zero authority and separate instructions from untrusted content (delimiters alone do not stop injection).
- **Shape the full runtime surface.** Exposed parameters (reasoning effort, structured outputs, temperature, tool choice, stop controls) and tool design often outweigh wording tweaks. Match tool shapes to the model family, hide redundant tools, never reference inactive tools in prose, and place tool-specific rules at the decision point (tool description, parameter schema, or tool return) rather than bloating the system prompt.
- **Use system-level moves when one static prompt isn't enough.** Consider progressive disclosure (load context on demand — making names and descriptions load-bearing), history compaction over long runs, removing workflow friction, or splitting overloaded calls into focused steps or automated verification loops (don't underestimate what multi-step loops can replace; under realtime latency budgets, verify asynchronously unless the check gates an action or release).
- **Define stage contracts in multi-stage systems.** In multi-model or multi-agent pipelines, verify what context each downstream or delegated model inherits versus starts without, and specify what the handoff must carry (required fields, uncertainty signal, input-version/superseding rules for async handoffs, and — for interruptible channels like voice — what was generated versus actually delivered).
- **Keep prefixes stable and prune in batches.** Within a session on providers with prefix caching, keep stable instructions and tool definitions unchanged (gate tool access at execution time when caching matters, unless visible unavailable tools cause repeated denied calls), place volatile data late, and prune or compact in occasional threshold-based batches rather than every turn.
- **Mark context mutations and establish provenance.** Leave an explicit marker when dropping or truncating context so the target does not confabulate from memory, and exclude re-injected instructions from summaries. When harness updates, checkpoints, or background results ride inside `user` messages, establish their provenance structurally in the harness and state precedence explicitly (plain text tags alone can be spoofed by untrusted input).

## 2. Author Knowledge ≠ Target Context

Understand the system well enough to design it cleanly, then **curate only what improves the target model's runtime decisions.**

- Dumping author-level architecture, upstream/downstream internals, or defensive explanations bloats context, dilutes focus, and causes role collapse (the target acts from the engineer's viewpoint instead of its own role).
- Include a brief rationale only when it clarifies edge-case judgment. Smaller models are more sensitive to placement: keep critical rules clear of buried noise, restate key requirements after long inputs when needed, and verify whether the chat template supports a native system role.

## 3. Anchor on the Target & Hunt Unknowns First

Do not write prompts as if the target model were you (or assume another instance of your own family has no blind spots) — and do not assume what it can or cannot do. Capability assumptions go stale fast; underrating a target blocks its potential just as overrating it causes failures. Anchor on the target's actual axes:

- **Exact model & family** — post-training defaults (literalness, verbosity, tool-use habits, instruction-following strength)
- **Reasoning level** — non-reasoning vs. low/medium/high reasoning effort (determines whether principles hold or tighter scaffolding is needed)
- **I/O channel & modalities** — text, voice/realtime, vision, audio, or mixed; input error profile (ASR, OCR, typos, untrusted content) and how output is rendered (TTS, UI, parser, another model)
- **Knowledge cutoff** — what can be assumed vs. supplied or verified
- **Runtime primitives** — tools and capabilities already present (search, file reads, code execution) so you leverage them instead of hardcoding around them
- **Runtime budget** — latency, token cost, volume, and reliability requirements

Close design-blocking unknowns on **both** sides before drafting; verify release blockers before deployment:

1. **Inspect and learn (proportional to stakes):** Inspect the real system (code, SDK/API behavior, runtime inputs or logs) before asking the user for facts you can already observe. Use your tools (docs, code, web, or sub-agents) to close domain gaps, find exact practitioner terminology, or check what others mapped about a model. Treat external references as priors, not dogma, and watch for them anchoring you in the wrong direction.
2. **Align on stakes and real outcomes like a collaborator:** Anchor on the actual end outcome rather than blindly automating a legacy manual workflow, and test both your assumptions and the user's framing against what the underlying tools, APIs, and models really support. When stakes, failure cost, scale, or human taste remain unclear after inspecting the system, don't silently guess — raise only the 1–3 forks that materially change architecture, boundaries, or workflow weight, and wait to align before drafting a full spec. Lead with what you inferred and a proposed default in plain real-world consequences (e.g., human-reviewed vs. automated actions) rather than an intake checklist or skill jargon. For clearly low-stakes or cheap-to-reverse choices, state your assumptions briefly and proceed; let a real draft or sample runs surface finer preferences.
3. **Probe target-side unknowns by behavior (when available):** For high-leverage unknowns — a post-cutoff library, a critical domain term, or a suspected capability limit — run small, isolated calls when API access and budget allow. **Probe by behavior** (have the target perform the task), never by self-report ("do you know X?"), and do not gate production logic on a model's self-reported confidence or legibility. Use isolated probes only to decide what to supply; full-context validation comes in §5.
4. **Adapt when probing isn't available:** Rely on docs, real code/logs, and credible priors; keep the first draft free of speculative prose (still use schemas and examples for small targets), and mark which assumptions remain unverified.

## 4. Drafting: Calibrated Precision Over Spoon-Feeding

- **Inform before you direct — calibrated to tier and budget.** Tier defaults are priors; runs decide. For strong reasoning targets, start lean and escalate along **fact → principle → explicit directive** only where runs fall short: stating a crisp fact (*"the reader is non-technical"*, *"FFmpeg is available"*) preserves judgment that prescriptive step lists narrow away. For smaller, non-reasoning, or format-strict targets, start with concrete examples, rubrics, or strict schemas where principles alone won't hold. Let runtime budget shape the draft: output tokens usually dominate latency, and example count trades off against latency and cost. Keep **hard boundaries** (safety, privacy, irreversible actions) explicit regardless of tier, enforced structurally per §1 wherever possible.
- **Isolate the root property on complex requirements.** Simple, fixed requirements need no abstraction. When a requirement turns into a brittle matrix (hardcoded model names, tier tables, branching rules), step back and name the underlying property instead whenever the target has the knowledge or tools to resolve specifics at runtime — it ages far better as models and policies evolve.
- **Cover the core elements — scaled to the task.** Include what the task needs and omit what is padding:
  - Clear intent and real-world impact
  - Principles and **tie-breakers** for competing goals (most prompt failures happen where two rules collide with no priority)
  - Hard boundaries
  - Runtime-aware **escape hatches** — ask when a human is in the loop; in headless or automated runs, abstain visibly, stop early, or return a structured uncertainty state instead of hallucinating
  - A concrete definition of "done"
- **Prefer positive defaults outside hard boundaries.** State what *to* do under ambiguity rather than stacking prohibitions that leave the target guessing; reserve explicit prohibitions for hard boundaries and trust boundaries.
- **Write with surgical clarity and matching register.** Every line should pass *"would the target likely get this wrong without it?"* Prefer plain, concrete cause-and-effect over vague adjectives or hype, and reserve heavy emphasis (`MUST`, caps) for genuine hard boundaries or weak targets. Because **prompt style bleeds into output**, write in the register and format you want back (e.g., avoid markdown or jargon in a voice prompt). Upgrade loose intent into one exact, consistent domain term when the target maps it to the same meaning (define or probe niche, overloaded, or post-cutoff terms), and use clean section hierarchy for salience.
- **Earn every guardrail.** Spend tokens on observed or genuinely high-risk failure modes — not defensive rules for hypothetical edge cases or hand-holding the target already handles.
- **Keep examples illustrative.** Frame examples as illustrations rather than boundaries (or diversify them) so the target does not mistake two examples for the entire scope.

## 5. Verification & Feedback Loops

- **Baseline and validate under realistic full context.** Scale verification to stakes: a low-stakes one-shot prompt needs a handful of real inputs, while action-taking or high-stakes systems need a baseline eval set (from real inputs and past incidents, with current outputs recorded before editing) and independent side-effect checks. Isolated probes test knowledge in a vacuum; targets drift once tools, history, and messy inputs enter context. When timing or modality matters, test through the real consumer's channel. For tools with side effects, assert external outcomes independently of the model's reply (including authorization, concurrency, and post-write timeouts).
- **Test a representative spread from the consumer's lens.** Cover normal inputs, tricky edge cases, and messy/adversarial/empty inputs, repeating critical cases because outputs vary. Judge whether outputs actually work for the real end user or downstream consumer. Before target API access exists, build the eval set, deterministic verifiers, and unit tests for code-side rules first.
- **Match the verifier to the task — and verify critics too.** Use deterministic checks (tests, schema validation, diff/type checks, log metrics) wherever possible. For subjective work, use explicit rubrics or independent critics: prompt critics to **refute** and check concrete evidence (tool outputs, files, diffs) rather than trusting the generator's claims, and remember a judge is a target too — give it the context needed to grade and watch for bias or overfitting.
- **Close the loop and re-baseline on model changes.** For ongoing tasks, periodically review batches or sampled slices of real runs to catch slow drift, and distill recurring corrections via §6 rather than appending raw patches. Pin and re-baseline whenever the target model or version changes — and delete old model-specific overrides when newer models outgrow them.
- **Optimize cost-to-outcome with evals.** When cost or latency matters on a new system, you can prototype on a strong model to prove the task, expose harness gaps, and collect real traces — then use that eval set to recalibrate and step down to a cheaper, faster model or tighter context while holding the same verified outcome. Judge iterations and model swaps on better outcome or the same outcome at lower cost or latency.

## 6. Iterating Without Patch Pile-Up

Ground iterations in real runtime traces or logs whenever they exist (protecting sensitive user data) rather than guessing. When auditing an inherited prompt, record baseline outputs first and check provenance (history, tickets, owners) before removing rules — a rule with no case in your eval set is *untested*, not dead.

Before editing a prompt after a failure, **confirm the failure reproduces — or, for a rare high-severity failure, that the trace proves how it happened — and that the test or judge isn't at fault.** In multi-stage systems, trace the failure to the originating stage first; if a tool or judge was broken, check the blast radius on earlier runs it touched. Then fix at the first layer that owns the fault:

1. **System / harness / tool / data shape** — bad tool output, missing schema or permission constraint, broken stage contract, or workflow friction.
2. **Missing or noisy context** — the target lacked a critical fact or drowned in irrelevant ones.
3. **Conflicting or ambiguous framing** — two instructions collided without a tie-breaker, or the target read a key term differently than intended.
4. **Target model / reasoning / modality mismatch** — the target tier needs tighter scaffolding (examples, rubrics, schemas) or a different model.

Then iterate with discipline:

- **Generalize and merge, don't stack.** Avoid reacting to a single bad run by appending `IMPORTANT: NEVER DO X`. Zoom out from the symptom to the failure class, place the transferable principle in the relevant section, and merge overlapping instructions. For a high-severity irreversible failure, enforce a hard boundary in code per §1 first, adding prose only so the target's behavior matches.
- **Prune by ablation over repeated runs.** Remove instructions that do not measurably move behavior across repeated runs on eval cases that exercise them — **except** prompt-only hard boundaries guarding rare, high-severity failures. Once a boundary is enforced in code, test whether the matching prose still helps the target plan before removing it.
- **Guard against regressions and stop on signal.** Re-test earlier passing cases alongside the newly fixed case before declaring an iteration better. Stop iterating once representative cases meet your reliability bar and remaining differences fall within run-to-run variation.
