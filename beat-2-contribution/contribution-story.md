# Contribution: Investigation of HHS/simpler-grants-gov #9802, #9806, and #9805 (no fix selected)

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** Isha Shah
**GitHub Username:** GenieCode
**Issue:** None selected. Investigated candidates only (not claimed):
https://github.com/HHS/simpler-grants-gov/issues/9802,
https://github.com/HHS/simpler-grants-gov/issues/9806,
https://github.com/HHS/simpler-grants-gov/issues/9805
**Pull Request:** None. No pull request was opened.

> **Submission status: incomplete contribution story, submitted for partial credit.**
> This file records an *investigation* of three candidate issues. It is not a claimed or
> completed contribution. My issue scout graded all three and rejected all three because
> their fixes were already merged and present on `main`, so none was selected for
> implementation. No claim comment was posted, no reproduction or fix was built, and no pull
> request was opened. Any sandbox or practice PR from coursework is **not** this
> contribution. Sections that depend on a selected issue say "Not completed" and why.

One repository, built across units 5 to 8, telling the whole story of your real
contribution. Fill it as you work, not at the end — the sections below ask for evidence that
is far easier to write down as it happens than to reconstruct in the last weekend.

Contribution Number stays `[1]` unless you make more than one contribution this term; it
just numbers them.

---

## Toolkit

Every story section below, from Why I Chose This Issue through Pull
Request, ends with a Toolkit block: which tool did that phase's work
and how you used it, what it produced, what difficulties or
shortcomings it presented, and what you changed or would change
because of them. Together the blocks are the thread the rubric's
Toolkit points read, and they are the raw material for your unit-9
portfolio, so keep them current as you work rather than
reconstructing them later.

A Toolkit block looks like this (copy it into each story section and
fill it there):

```text
**Toolkit**

- Tool: [which tool did this phase's work, and how you used it]
- What it produced: [described in a sentence or a short excerpt]
- Difficulties: [what fought you or fell short, or "none met"]
- What changed: [the patch, revision, or workaround, what you would
  update, or "nothing"]
```

This section also keeps one short dated entry per week of tool work,
starting below: what you built or changed that week, what broke, and
what you changed because of it. The blocks tell the story where it
happened; these entries are the toolkit's own timeline.

All four entries are graded. Keep every heading below, and fill each
one in the week it belongs to.

**Unit 5: Built an issue scout and repaired evidence handling — 2026-11-27**

With AI assistance, I upgraded my Unit 1 skill into an issue scout, restored my Python/pytest fit profile, and configured a search that excludes assigned issues and ranks by comment count, update time, and URL before grading five candidates. The initial scan reported four accepts and one reject, but its scope rule admitted a large feature, its clarity rule poorly handled feature/test requests, and a later audit exposed unsupported policy passes caused by truncated retrievals and keyword filtering. I tightened scope, expanded clarity to recognize verifiable acceptance criteria, and added evidence-completeness rules requiring full relevant policy reads, accurate source attribution, and unclear grades when necessary evidence remains unavailable. A targeted correction supported the six rechecked grades without changing the historical verdicts; after applying the official Unit 6 scope patch, I graded course-site issues HHS/simpler-grants-gov #9802, #9806, and #9805, and the scout rejected all three because their fixes were already merged and present on main, while also exposing a remaining weakness in how the availability rule treats merged PRs.

**Unit 6: Applied the scope-feasible patch and installed wild scopes (partial) — 2026-11-27**

My scan notes record that at 2026-11-27T14:20:05-08:00 I "Applied the official Unit 6 patch, replacing Newcomer scope with scope-feasible" and "Installed wild scopes for repro-check and plan-check." The patched rubric is what graded #9802, #9806, and #9805; its scope-feasible check failed all three ("No work remains"). The notes also say existing verdicts "have not been rerun under this patch." **Not established by the supplied evidence:** voice-guard installation, a repo-memory file, and an upstream claim. I have no record of any of the three, so I do not claim them.

**Unit 7: Not completed**

Not completed. No issue was selected, so there was no real branch to run the ship-gate against and no gate manifest was written. No ship-gate output exists to report.

**Unit 8: Not completed**

Not completed. No pull request was opened, so there was nothing for the PR-monitor to read, no draft it produced, and no playbook was written.

---

## Why I Chose This Issue

I did not choose any of these issues; this section records why. I took three candidates
from the CodePath AI301 Issue Selection site and graded them directly with my issue scout
(no search or ranking stage). The scout read them live through read-only `gh` on
2026-11-27 under the Unit 6 patched rubric. The result was **"0 accepted, 3 rejected."** In
the report's words: "All three issues are still open, but each one was already fixed by a
PR merged to `main` in April 2026. No work is left to start." The fixing PRs were #9823
("Fixes #9802"), #9821 ("Fixes #9806"), and #9822 ("Fixes #9805"), all merged on
2026-04-27. The issues remained open despite the reported merged fixes.
I have not established why GitHub did not close them. The repository otherwise looked healthy: maintainers
were active on 2026-11-27, and CONTRIBUTING.md allows AI tools ("While it's fine to use AI
tools to work on issues"). But a bounded docs fix fits my profile only if work remains, and
none did. I agreed with the scout's reject verdicts and did not go against them. These are
**investigated candidates, not a claimed contribution.**

On the tool itself: the scout held up on the key question. It checked current `main`
against each acceptance criterion instead of trusting the open issue state. It also found a
weakness. Issue availability passed all three only "(literal)", because its wording says "a
closed pull request does not fail this check", and a merged PR counts as closed. The reject
came from scope-feasible instead. The report's suggested patch is to "distinguish merged
from unmerged closed PRs, and fail when a merged linked PR or the current default branch
already satisfies the acceptance criteria." That patch is recorded but not yet applied.

**Claim comment:** None. No claim was posted, because no issue was selected. The report
notes that the right action on these issues would be "a note asking a maintainer to close
them as completed, not a new claim. Nothing was posted during this run."

**Toolkit**

- Tool: issue-scout (my search strategy, fit profile, and rubric with the official Unit 6
  scope-feasible patch), run in live direct mode on three course-site issue URLs with
  read-only `gh`.
- What it produced: A graded report in `scan-output.md` ("Direct grading: HHS/simpler-grants-gov
  #9802, #9806, #9805"). All three failed scope-feasible with "No work remains", so the
  verdict was reject ×3.
- Difficulties: Issue availability passed all three by literal wording even though the linked
  PRs were merged fixes. Only scope-feasible's reading of `main` caught them.
- What changed: The suggested availability patch (separate merged from unmerged closed PRs)
  is recorded in the report but not yet applied. No new candidate was searched or selected
  in this submission.

---

## Understanding the Issue

**Problem Description**

These are the three investigated candidates, as their titles and acceptance criteria
describe them in the grading report:
- #9802: "`testing.md` has three code blocks missing their language tag."
- #9806: "`api-versioning.md` uses three H1 headings."
- #9805: "`feature-flags.md` uses four H1 headings."

All three are small documentation formatting fixes. Because none was selected, I did not
analyze them further than the grading did.

**Expected Behavior**

From the acceptance criteria the report summarizes: every opening code fence in
`testing.md` has a language tag. `api-versioning.md` has a single H1 (`# API Versioning`)
with the other sections demoted. `feature-flags.md` has a single H1 (`# API Feature Flags`)
with its sections demoted to `##`, while `# many=True` stays inside its `py` code fence.

**Current Behavior**

According to the grading report, current `main` already shows the expected behavior for all
three. For example, "every opening fence in the current `main` `testing.md` has a language
tag", and `api-versioning.md` "matches every acceptance criterion. No later commit touches
the file." The broken behavior described in the issues no longer exists on `main`. I did not
verify this myself outside the scout's report.

**Affected Components**

The investigated files in HHS/simpler-grants-gov were:

- `documentation/frontend/testing.md` — issue #9802.
- `documentation/api/api-versioning.md` — issue #9806.
- `documentation/api/feature-flags.md` — issue #9805.

These paths were present in the candidate issue titles. The requested changes concerned
documentation formatting, not application code.

**Toolkit**

- Tool: issue-scout's grading report (the same run as above). No separate analysis tool was
  used.
- What it produced: Per-issue check tables with short evidence from current `main`, for
  example: "Current `main` has `# API Feature Flags` as its only H1 outside code fences."
- Difficulties: Not completed beyond the grading. No issue was selected, so I did no deeper
  analysis.
- What changed: nothing.

---

## Reproduction Process

**Environment Setup**

Not completed. No issue was selected for implementation, so I did not clone or set up
HHS/simpler-grants-gov and did not record any environment details.

**Steps to Reproduce**

1. Not completed. No issue was selected, so no reproduction was attempted.
2. Not completed.
3. Not completed. The only evidence about current behavior is the scout's read-only
   grading, which found the fixes already present on `main`.

**Reproduction Evidence**

- **Commit showing reproduction:** None. No fork or reproduction commit exists.
- **Screenshots/logs:** None.
- **My findings:** I did not reproduce anything. The grading report says each problem is
  already fixed on `main` by a merged PR (#9823, #9821, #9822, merged 2026-04-27), so
  there was nothing left to reproduce. That finding is why none was selected.

**Toolkit**

- Tool: None used. The repro-check wild scope is installed (per my Unit 6 notes), but it was
  not run because there was no reproduction package.
- What it produced: Not completed.
- Difficulties: Not completed. There was no selected issue to reproduce.
- What changed: nothing.

---

## Solution Approach

**Analysis**

Not completed as a fix investigation because no issue was selected for implementation.
The scout reported that the requested documentation changes were already present on
`main`. That supported declining duplicate work, but it did not establish why the issues
remained open. The suggestion that literal backslash-n sequences in PR descriptions
caused the missing closure links is unverified and is not a finding of this submission.

**Proposed Solution**

Not completed. No fix was proposed. The report notes that the appropriate upstream action
would be asking a maintainer to close the issues as completed. I did not take that action.

**Implementation Plan**

1. Not completed. No issue was selected.
2. Not completed.
3. Not completed.

No deviations to record, since no plan was made.

**Toolkit**

- Tool: None used. The plan-check wild scope is installed (per my Unit 6 notes), but it was
  not run because no plan was written.
- What it produced: Not completed.
- Difficulties: Not completed.
- What changed: nothing.

---

## Testing Strategy

Not completed. No change was built, so no reproduction was re-run before or after a fix and
no repository tests or checks were run. I am not reporting any test results.

**Toolkit**

- Tool: None used.
- What it produced: Not completed.
- Difficulties: Not completed.
- What changed: nothing.

---

## Implementation Notes

No implementation was done. The entries below record only the investigation and tool work,
dated from my scan notes and scan output.

**2026-11-27 (14:20 -08:00)**

Applied the official Unit 6 patch to the scout's rubric, replacing Newcomer scope with
scope-feasible, and installed wild scopes for repro-check and plan-check. Earlier verdicts
were not rerun under the patch.

**2026-11-27 (14:31 -08:00)**

Ran a direct, live, read-only grading of HHS/simpler-grants-gov #9802, #9806, and #9805.
Result: "0 accepted, 3 rejected" (scope-feasible fail: fixes already merged on `main`). None
was selected. Nothing was posted upstream.

**Toolkit**

- Tool: issue-scout (grading only). No implementation tool was used.
- What it produced: The dated grading report and scan-notes entries quoted above.
- Difficulties: Implementation not completed, because no candidate survived grading.
- What changed: nothing.

---

## Pull Request

**PR Link:** None. No pull request was opened.

**PR Description:** None. No pull request was opened. A sandbox or practice PR is not this
contribution and is not described here.

**Maintainer Feedback:**

- None: no claim, comment, or PR was posted, so there was no maintainer interaction.
- None: there was no feedback to address.

**Status:** Not opened. This contribution is incomplete.

**Toolkit**

- Tool: None used. The pr-precheck and PR-monitor were not run on a real PR because none
  exists.
- What it produced: Not completed.
- Difficulties: Not completed.
- What changed: nothing.

---

## Learnings and Reflections

**Technical Skills Gained**

Limited to the documented tool work. I configured a rubric-driven issue scout, patched it
with evidence-completeness rules and the Unit 6 scope-feasible rule, and used it in a live,
read-only direct grading that compared open issues against the current state of `main`
rather than the issue's open/closed status.

**Challenges Overcome**

The documented challenges were in the tooling, not in a fix. These include truncated policy
evidence and an unsafe keyword filter (corrected in Unit 5), and the merged-PR gap in Issue
availability that the HHS grading exposed. The second one is recorded but not yet patched.

**What I'd Do Differently Next Time**

Based on what this run showed: check whether a linked PR has already merged a fix before
investing in a candidate, and apply the recorded availability patch so the scout catches
this case directly. The work that remains is selecting a viable issue and completing the
claim, reproduction, implementation, testing, and PR phases. None of that is done in this
submission.

---

## Resources Used

- My issue-scout's saved evidence: `scan-output.md` (direct grading of #9802, #9806, #9805)
  and `scan-notes.md` (dated rubric changes, including the Unit 6 patch).
- HHS/simpler-grants-gov CONTRIBUTING.md, read in full by the scout for policy fit (AI-tool
  permission and contribution conditions).
- The investigated issues: https://github.com/HHS/simpler-grants-gov/issues/9802,
  https://github.com/HHS/simpler-grants-gov/issues/9806,
  https://github.com/HHS/simpler-grants-gov/issues/9805
