---
name: zhu-liang-decisions
description: >-
  Use when facing an A-vs-B judgment call or recurring decision with an agent —
  gather context first, articulate and persist a general rule with precedent
  examples, then apply the rule to decide.
---
# Zhu Liang decisions (rules + precedent over ad-hoc picks)

Based on Zhu Liang's pattern for making decisions with agents: stop making one-off A-vs-B picks. Build understanding first, codify a rule for the **class of problems** with concrete precedent, persist it, then apply it.

## Goal

Replace reactive, ad-hoc choices with **durable decision rules backed by precedent**.

Why this works:
- **Mental clarity** — gathering context before choosing builds real understanding instead of shallow rubber-stamping
- **Compounding leverage** — one rule resolves the whole *class* of problems, not just today's instance
- **Precedent prevents drift** — concrete examples anchor edge cases so future agents and humans interpret the rule consistently
- **Self-testing** — applying the rule back to the current case immediately exposes vague or broken principles

## When to use / not use

**Use when:**
- The agent presents an Option A vs Option B judgment call
- A decision belongs to a recurring class of problems (API design, error handling, naming, data modeling, UX behavior, architecture tradeoffs, prioritization)
- You feel tempted to say "just pick A" without full clarity on the tradeoffs
- Similar parts of the codebase keep solving the same kind of question inconsistently

**Do not use when:**
- The choice is genuinely one-off and trivially reversible
- No judgment call exists (purely factual lookup or deterministic bug fix)
- A persisted rule already clearly governs this case (just cite and apply it — only update it if this case adds useful precedent)
- An urgent incident requires immediate mitigation first (stabilize now, codify the rule afterward)

## The loop

### 1. Pause the ad-hoc pick and surface context

Before deciding (or before pushing the user to pick Option A vs Option B):
1. **Name the problem class**, not just the immediate instance (e.g. *"how we handle partial failures in batch imports"*, not *"should `importUsers` skip row 4?"*).
2. **Check for existing rules or implicit precedent** in the repo first — see how similar situations are already handled.
3. **Lay out the decision context** clearly:
   - Constraints, invariants, and who/what is affected
   - Existing codebase patterns or prior decisions nearby
   - Real options (not just a forced binary) and what each optimizes for vs sacrifices (maintenance, complexity, reversibility, second-order effects)
   - Where the core tension actually lives
4. **Hold off on picking.** Ask whether the user has enough context or wants to dig deeper into any angle before formulating a rule.

### 2. Articulate a general rule with precedent

Once context is clear, draft a rule for the **entire class of problems** — not a post-hoc rationalization of one option.

| Part | Purpose | Quality check |
| --- | --- | --- |
| **Problem class** | When the rule applies | Clear trigger — obvious whether a future case is in or out of scope |
| **Rule** | How to decide | Actionable and falsifiable — not a platitude like "keep it clean" |
| **Why** | Tradeoff or failure mode protected | Tells future readers when an exception is warranted |
| **Precedent** | Concrete examples (and contrast/edge cases) | Anchors interpretation so two people/agents reach the same call |

- Include at least **1–2 concrete precedent examples** (including contrast cases where helpful: *"in X we chose A because…; in Y we chose B because…"*).
- **Portability test:** *"If a fresh agent hits a new problem in this class next month, would this rule + precedent let it make the right call without asking?"*

### 3. Persist the rule in the project's natural home

Rules that stay in chat vanish next session. Persist the rule and its precedent where future work will actually find it.

Because every project organizes knowledge differently, **adapt to the repo**:
1. **Inspect existing conventions first** — check where the repo already stores rules or decisions (e.g. `AGENTS.md`, `CLAUDE.md`, `DECISIONS.md`, `docs/decisions/` or ADRs, `.cursor/rules/`, `DESIGN.md`, or a project skill).
2. **Reuse the fitting home** if one already matches the rule's scope (repo-wide agent rules vs architecture ADRs vs domain guidelines).
3. **If no home exists yet**, propose a clean default (such as `DECISIONS.md` or `docs/decisions/`) and confirm with the user before introducing a new file or convention.
4. **Update in place** when refining an existing rule — append new precedent examples rather than scattering overlapping rules across files.

### 4. Apply the rule to the current decision

Now apply the persisted rule back to the original fork:
1. Explicitly trace **how the rule resolves this specific case** (Option A, Option B, or a better Option C revealed by the rule).
2. Add this resolved case to the rule's **Precedent** section if it sharpens the boundary or serves as a canonical example.
3. **Treat friction as signal:** if applying the rule produces an answer that feels wrong, do **not** quietly make an ad-hoc exception — the rule is incomplete or misstated. Tighten the rule or its exception boundary, update the persisted doc, and re-apply.

## Rule template

Adapt formatting to match the target file's existing style:

```markdown
### <Problem class>

**Rule:** <Clear, actionable decision criterion.>
**Why:** <Constraint, value, or failure mode this optimizes for.>
**Exceptions:** <Explicit conditions where deviating is justified, if any.>
**Precedent:**
- **<Case 1>:** <Decision made> — <one-line link back to the rule>.
- **<Case 2 (contrast / edge case)>:** <Decision made> — <why it falls on this side>.
```

## Red-flag cheat list

Stop and step back if you see:
- **Forced binary framing** — asking "A or B?" without surfacing the problem class, tradeoffs, or existing codebase precedent
- **Disguised one-off** — a "rule" so narrow it only describes today's single instance
- **Platitude rule** — "prefer simplicity" or "be consistent" that cannot actually decide a fork
- **Rule without precedent** — an abstract principle with no concrete examples to anchor edge cases
- **Chat-only rule** — agreeing on a principle in conversation and never persisting it
- **Silent override** — ignoring a persisted rule for today's case instead of refining it
- **Over-codifying trivia** — writing permanent policy for trivial, easily reversible choices

## After

Verify the loop closed with one summary sentence:

> **For \<problem class\>, we now decide by \<rule\> (persisted in \<location\>), applied here to choose \<decision\>.**

If the rule cannot justify the decision without hand-waving, sharpen the rule or add a clearer precedent example.

## Out of scope

- One-off, trivially reversible choices
- Factual lookups with no judgment call
- Domain-specific design principles themselves (e.g. module boundaries or visual design — pair with a domain skill when needed)
