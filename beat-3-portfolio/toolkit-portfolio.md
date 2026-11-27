# Toolkit Portfolio

**Student:** Isha Shah

## Featured Tools

I chose issue-scout, repro-check, and plan-check because they cover three different decisions: whether an issue is suitable, whether an investigation supports its conclusion, and whether a proposed change follows from that evidence. Their records also show different kinds of development. The scout changed after failures in real searches; repro-check retained a deliberate evidence threshold after evaluation; and plan-check provides a tested rubric and a concrete application, without a documented before-and-after rubric revision.

### issue-scout

**What it is, and the judgment hole I wrote:** The scout searches GitHub, ranks results using inexpensive metadata, and grades the top five with my rubric. With AI assistance, I configured a Python good-first-issue query and an ordering that excludes assigned issues, prefers fewer comments, then newer updates, then URL order. The rubric separately checks activity, scope, availability, and contribution policies; search labels and ranking signals are not proof that an issue is suitable.

**How it evolved, dated:** On November 27, 2026, I upgraded my earlier issue-select skill and restored my beginner Python/pytest profile. The initial scan reported four accepts and one reject, but a large voice-input/output feature passed because its parts were related, and feature/test requests received unclear clarity grades under bug-oriented wording. I tightened scope and expanded clarity to recognize observable acceptance criteria. A history-only audit then exposed truncated policy retrievals, unsafe keyword filtering, and a misattributed availability source. I added live evidence-completeness rules and ran a targeted correction of all five policy checks and one availability check.

**Evidence:**

The initial scope evidence for Helpbot issue #5 said:

> Single voice feature in the HelpBot widget plus related header, docs, and tests; not a repo-wide redesign or unrelated multi-component change (large size noted).

The revised scope rule now requires:

> a small, independently reviewable deliverable with a clear stopping point.

The evidence-handling rule now states:

> A failed request, truncated output, or keyword-only excerpt does not establish the absence of a restriction.

The correction report dated November 27 stated:

> all six re-checked grades now pass on complete evidence, so no verdict changes.

The correction found inherited policy files in `draarivpatel-ui/.github`, including a PR template with a DCO sign-off condition. It also supplied missing policy evidence for cortai and corrected the source attribution for Helpbot availability. The historical totals remained four accepts and one reject. This demonstrates improved evidence support, not improved selection accuracy: the revised scope and clarity rules have not been rerun.

### repro-check

**What it is, and the judgment hole I wrote:** Repro-check evaluates whether a claim and reproduction package are ready to post. Its six required checks cover an issue-specific claim, relevant environment, followable actions, target behavior evidence, an honest conclusion, and repository conventions. The central judgment is whether the observations demonstrate the reported trigger rather than a nearby problem.

**How it evolved, dated:** My Unit 2 record describes two full evaluations, both scoring 19/20. The final saved run is dated September 28, 2026, at 04:02:21 UTC. I inspected the only disagreement, pkg-09, and deliberately retained the rubric rather than relaxing its trigger-evidence threshold. This is a documented decision not to change the rule, not a claim of iterative score improvement.

**Evidence:**

The saved evaluation reports:

```text
pkg-09  accept  reject  NO  failed: Target behavior evidenced
agreement: 19/20 scored items  (bar: 18/20: PASS)
```

The relevant rubric condition is:

> Confidence without supporting observation fails.

Pkg-09 documented an honest cannot-reproduce investigation but could not establish the decisive argument-size/flush-order precondition. My rubric rejected it while the gold label accepted it.

My actual issue #73 reproduction recorded both the source mismatch and the copied-template result:

```text
24:# Configure environment (add your OPENROUTER_API_KEY to .env)
25:cp .env.example .env
NO OPENROUTER_API_KEY MATCH FOUND
```

The report bounded its conclusion explicitly:

> This report establishes inconsistent setup guidance, not a runtime failure.

Posted reproduction:
https://github.com/codepath/pathreview-ai301-fa26-s1/issues/73#issuecomment-5863602557

### plan-check

**What it is, and the judgment hole I wrote:** Plan-check evaluates whether a proposed fix is grounded in reproduction evidence and is ready to build. Its seven required checks cover diagnosis, cause-directed change, bounded scope, an executable approach, decisive verification, uncertainty/deviations, and repository alignment. For a documentation mismatch, it permits direct inspection and the documented setup operation as decisive verification rather than insisting on unrelated application execution.

**How it evolved, dated:** The saved evaluation dated September 29, 2026, scored 20/20. My October 4 coursework commit, `2676f77`, records the Unit 3 plan and implementation submission. I have evidence of this rubric, evaluation, and application, but not a demonstrated earlier rubric version or an improvement across multiple scores. I therefore do not claim a revision history that the available record does not establish.

**Evidence:**

The evaluation reports:

```text
categories: clear-accept 7/7  scope-creep 4/4  thread-convention 2/2  unbuildable 3/3  wrong-cause 4/4
agreement: 20/20 scored items  (bar: 18/20: PASS)
```

For issue #73, the plan added `OPENROUTER_API_KEY=` without claiming that `openrouter` was an established `LLM_PROVIDER` selector. The recorded implementation stayed within that boundary:

```text
1 file changed, 4 insertions(+)
```

The implementation record also disclosed missing verification:

> The Settings load check was NOT RUN.

```text
make: .venv/bin/ruff: No such file or directory
```

Because `make check` failed and the commands used `&&`, unit tests did not run. Static inspection and copy checks succeeded according to the record; runtime loading, lint, formatting, type checking, and unit tests were not thereby proven.

Coursework record:
https://github.com/GenieCode/ai301-coursework/commit/2676f77

Sandbox PR:
https://github.com/codepath/pathreview-ai301-fa26-s1/pull/153

## Inventory

- **issue-select:** My Unit 1 selection skill and predecessor to issue-scout. Its rubric and evidence guide were preserved during the November 27 upgrade; it is not counted as a separate featured tool.
- **pr-precheck:** Installed locally, but the inspected coursework folder contained only its upload reminder and the Unit 4 submission was initially an unfilled template. A real sandbox PR exists, but I do not claim a completed precheck evaluation or documented tool evolution from that fact alone.

## The Arc

**Beat 1**
Date: September 2026; final confirming evaluation saved September 28, 2026 UTC.
Friction: Repro-check rejected pkg-09 even though the gold label accepted its honest cannot-reproduce report, because the decisive trigger precondition remained unverified.
Change: I inspected the disagreement and chose to retain the trigger-evidence rule rather than weaken it to match this package.
Result: A second complete evaluation again scored 19/20, with pkg-09 as the only disagreement. The repeated score confirmed the documented behavior on these fixtures, not universal correctness.

**Beat 2**
Date: September 29–October 4, 2026.
Friction: Issue #73's setup mismatch could tempt a broader claim that OpenRouter was a supported provider selector, while the source evidence did not establish that behavior.
Change: The plan bounded the change to the missing template key and comments, excluded runtime dispatch work, and specified observable static/copy checks.
Result: The implementation record reports exactly four added lines and successful static/copy verification. Dependency-based verification remained incomplete because the local environment lacked the required toolchain.

**Beat 3**
Date: November 27, 2026.
Friction: The scout accepted a large related feature and used bug-oriented clarity wording for feature/test requests.
Change: I required a small, independently reviewable deliverable and expanded clarity to include verifiable acceptance criteria.
Result: none

**Beat 4**
Date: November 27, 2026.
Friction: Auditing the initial scan exposed policy passes based on truncated output and filtered excerpts, plus an incorrectly attributed availability fact.
Change: I added evidence-completeness rules and requested targeted policy and availability verification, including applicable inherited community files.
Result: The correction supplied supporting evidence for all six rechecked grades and identified inherited contribution requirements. Historical verdicts stayed unchanged; this was not a full regrade under every revised rule.

## Limitations and What's Next

The toolkit supports decisions but does not guarantee that a selected issue is appropriate, a reproduction reaches every relevant condition, or an implementation passes project checks. Fixture agreement is useful evidence about particular packages, not proof of general accuracy. Repository language and newcomer labels also do not establish the language or size of an individual issue.

My next priorities are to grade course-site candidates with the updated scout, complete the real-world contribution, and record the remaining contribution-stage tool work as it happens. For the sandbox change, the missing dependency-based checks need actual execution or inspected CI evidence before I can report them as passing. I also need stronger dated before-and-after records for tools other than the scout rather than reconstructing changes from memory.

**Tool limits.**

issue-scout: The revised scope and clarity checks have not been rerun, and the ranking can favor fresh, zero-comment issues that fit my experience poorly; policy verification still depends on complete and correctly interpreted retrievals.
repro-check: Its strict trigger-evidence requirement can reject a useful, honest cannot-reproduce report when an internal precondition cannot be independently verified, as pkg-09 demonstrates.
plan-check: A 20/20 fixture score and an accepted-looking plan do not establish implementation correctness; the recorded issue #73 work still lacked local runtime-loading and repository-check results.
