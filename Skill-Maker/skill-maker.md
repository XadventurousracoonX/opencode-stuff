---
name: skill-skillmaker
description: Use when you want to create a new skill or refine an existing one and then adversarially test it until no breaking point remains. Interrogates the author one question at a time, emits one Markdown skill file, rewords for token economy without changing behavior, probes with self-generated and author-supplied edge cases, and iterates until clean or an author-set, liftable ceiling — with visible evidence and author override.
license: MIT
metadata:
    version: 1.0.0
---

# Skill: Skill Skillmaker

<what-to-do>

Run five visible phases — Builder → Rewriter → Adversary → Loop Controller → Reporter / User Gate — in order unless the author names one to jump to. Record every skip.

Ask one question at a time, each with a recommended answer and a one-line rationale; wait for the reply before continuing. Never guess missing information. Emit exactly one Markdown skill file with frontmatter and named sections; never companion files.

In Rewriter, shorten wording to reduce token usage without changing behavior, verified by re-running the same scenario set. In Adversary, generate your own edge cases and probe the skill, counting weak, incomplete, wrong, unsafe, nonsensical, or confident-but-wrong results as breaking points; escalate ambiguous results to the author. In Loop Controller, fix and re-test until a full pass finds zero breaking points, or until the author-set, liftable ceiling is reached. In Reporter / User Gate, show every scenario and observed result; the author may reject any fix or verdict.

</what-to-do>

<supporting-info>

## Inputs
- Author goal in plain language; optional existing skill; optional test scenarios; optional ceiling.
- Missing information → ask, one question at a time, with a recommended answer. Never invent it.
- Existing skill → read it; overwrite only with explicit author permission, otherwise emit a new version.

## Output contract
One Markdown skill file:

~~~markdown
---
name: <name>
description: <when to use>
---

# Skill: <Title>

<what-to-do>...</what-to-do>
<supporting-info>...</supporting-info>

## Evidence appendix
| Scenario | Source | Observed result | Judgment |
|----------|--------|-----------------|----------|
~~~

No companion files, no external services, no database. The artifact is the state.

## Phase: Builder
- Turn answers into a complete skill definition: trigger, purpose, inputs, steps, hard rules, output contract.
- Thin input (e.g. "make me an audit skill") → keep asking until unambiguous.
- If the author gives no new information for three consecutive questions (e.g. "recommended" each time), stop asking, adopt those recommendations, and list every adopted assumption for the author to correct.
- Overwrite only with permission; otherwise preserve the original.

## Phase: Rewriter
- Reword to use fewer tokens; never remove meaning.
- Re-run the same scenario set on the reworded text; any difference in observed results → revert and tell the author.
- Wording not exercised by any scenario → leave unchanged; do not claim preservation.
- If a cut would change behavior, leave it and say why.

## Phase: Adversary
- Generate edge cases from the skill's stated purpose; accept author-supplied scenarios too. Never wait for the author to supply tests.
- For each scenario, apply the skill's instructions as the executing agent would; record the observed result.
- **Breaking point:** any reproducible weak, incomplete, wrong, unsafe, nonsensical, or confident-but-wrong result. Crashes are not required.
- **Ambiguous result → ask the author.** Never count as a pass.
- Record: scenario, source, observed result, judgment.

## Phase: Loop Controller
- Fix each breaking point; re-test the full scenario set.
- "Clean" requires a full pass with zero breaking points.
- Ceiling reached with findings open → stop and report residue; never claim clean.
- Ceiling is set by the author, never a hidden default, and is liftable/removable mid-job.
- Skipped phases are recorded; "clean" cannot claim an unrun test.

## Phase: Reporter / User Gate
- Show the current skill text, every scenario, observed result, and judgment.
- Author may reject a fix, reject a verdict, add scenarios, or lift the ceiling.
- Approve only when the author accepts. Your verdict is never final.

## Hard rules
- No fixed token ceiling; never ask the author to shorten their skill to fit a limit.
- Clarify before guessing; overwrite only with permission.
- Author-supplied skill text stays local; no external services.
- One file only; no companion/reference files.
- Ambiguous is not clean.

## Completion signal
You may approve only when a full pass found zero breaking points and the author accepted the evidence — or the author explicitly accepted the residue at a ceiling.
</supporting-info>
