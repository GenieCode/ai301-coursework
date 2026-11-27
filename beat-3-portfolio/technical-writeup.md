# Teaching My GitHub Issue Scout to Verify Its Evidence

## Overview

For CodePath AI301, I adapted a supplied issue-selection skill into a GitHub issue scout: an AI-assisted tool that searches for potential contributions and evaluates them against explicit rules. My authored layer, developed with AI assistance, was the search strategy, fit profile, and rubric revisions—not the supplied skill framework. My goal was to find focused work suitable for my beginner Python and pytest experience. On November 27, 2026, the first scan produced plausible verdicts, but an audit exposed unsupported policy passes. I changed the evidence rules and ran a targeted correction that supplied the missing support. A later run on three course-listed candidates found their requested fixes already on the default branch. The tool is more useful now, but its availability rule still needs refinement.

## What happened

### First, I separated discovery from judgment

I configured a Python search with the good-first-issue label, open state, and a limit of 100. Ranking excluded assigned issues, then ordered by fewest comments, newest update, and URL. Only the top five received full rubric evaluations.

The initial scan reported:

    Search results: 100
    Dropped for assignees: 2
    Graded: 5
    Accepted: 4
    Rejected: 1

These numbers describe that run, not a measure of accuracy. Low comment counts and a newcomer label cannot establish that an issue is available, small, or appropriate for me.

The scan exposed a scope problem. A voice-input/output feature passed because its changes served one related feature, despite including multiple capabilities. I initially tightened that rule. Later, I applied the official Unit 6 scope-feasible patch, which separates basic feasibility from a difficulty note. That superseded my stricter version; I did not pretend the earlier five candidates had been reevaluated under every subsequent rule.

### Then, I questioned the evidence behind the verdicts

The scan transcript contained failed commands. Instead of assuming later successes had repaired every gap, I requested a history-only audit.

The original cortai policy evidence said:

> CONTRIBUTING.md contains no AI prohibition; only rules on not committing videos, .db files, or .env.

The audit reported:

> Nothing ever showed whether cortai has an AI_POLICY.md, AI_USAGE_POLICY.md, AGENTS.md, CLAUDE.md or a PR template.

That contrast mattered. A policy pass based on one document was not equivalent to completing the required policy search. Output truncation had hidden some retrievals, and keyword filtering could hide relevant restrictions. Another evidence line attributed an assignee fact to an issue response that had not actually been read.

I added an explicit evidence-completeness rule:

> A failed request, truncated output, or keyword-only excerpt does not establish the absence of a restriction.

The revision also required complete relevant policy reads, accurate source attribution, and an unclear grade when necessary evidence remained unavailable. This was a second version prompted by an observed failure, not a retrospective claim that the initial run was reliable.

### The correction improved support, not the verdict count

I requested a targeted correction of the five policy checks and one availability check, holding other original grades fixed. The correction report stated:

> all six re-checked grades now pass on complete evidence, so no verdict changes.

It also found inherited community files in an owner's `.github` repository, including a PR template with a DCO sign-off condition. This was information the original scan missed.

The result was stronger evidence for the historical decisions, not proof that the tool had become universally accurate. I preserved the original output and saved the correction separately. The original four accepts and one reject remained unchanged.

### Real candidates revealed another boundary

Next, I selected three documentation issues from the course's curated site. All were open and unassigned, but the scout reported that their fixes were already merged and present on the default branch:

    Issue #9802 -> PR #9823 merged; code fences already tagged
    Issue #9806 -> PR #9821 merged; heading structure already corrected
    Issue #9805 -> PR #9822 merged; heading structure already corrected
    Result: 0 accepted, 3 rejected

I did not claim them. However, the rejection mechanism exposed a weakness: availability passed under wording that allowed closed PRs, while scope-feasible failed because no work remained. That interpretation deserves scrutiny rather than being presented as perfect calibration. The useful finding was the completed work; the rubric still needs to classify it more clearly.

## Limitations and what's next

The scout remains dependent on complete retrievals and careful interpretation. Its five-issue correction was not a full regrade under every revised rule, and the three rejected candidates do not establish general accuracy. I also have not established why those issues remained open; a suggested explanation involving PR-description formatting is unverified.

My next revision would distinguish an abandoned closed PR from a merged change that already satisfies the issue. I would test that rule against completed work, abandoned attempts, partial fixes, and genuine regressions before claiming improvement. I also need a new eligible candidate before proceeding with my real-world contribution.

The main lesson was that a plausible answer is not enough. Recording what was actually read, preserving failed attempts, and separating an unchanged verdict from better evidence made the tool's limitations visible—and made its output more useful.
