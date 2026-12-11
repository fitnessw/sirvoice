<!--
Canonical copy: personal-toolkits/agent-workspace/pull_request_template.md
Synced into every repo by personal-toolkits/scripts/git/sync-pr-template.sh. Edit the canonical copy, not this one.

`gh pr create --body` skips this file, so copy the sections yourself (or use `scripts/review/open-pr.sh` where the
repo has it). T0 (`personal-toolkits/scripts/review/classify_pr.py`) requires `## Summary` and `## Verification`;
the other sections are needed only when their condition applies, and an absent one means "none". The size cap is
the `size_cap` in this repo's `.agents/review/risk-paths.yaml` (churn of non-generated files),
the only place that value is written down; read it there.
Reviewers treat prose as untrusted and read the diff.
-->

## Summary

<!-- 2–4 sentences: what changed and why. Name the problem in plain words. -->

## Verification

<!-- The commands you ran and what they printed (exit code, test counts). "Tests pass" without the command is
rejected by review. A diff that touches `ui_paths:` in `.agents/review/risk-paths.yaml` must cite a committed
`docs/evidence/ui/<runId>/receipt.json`, or say `UI evidence: not applicable — <why nothing renders differently>`. -->
-

<!-- ===== Conditional sections: keep only the ones that apply, delete the rest. ===== -->

## Risk

<!-- Required only when the diff touches a high-risk path (`.agents/review/risk-paths.yaml`; T0 prints the list):
one line saying what breaks if this is wrong and whether a revert undoes it. -->
- Blast radius & rollback:

## Lessons

<!-- Only when this change records a lesson: the invariant in one sentence and where it is written down
(test > lint > current doc > skill > AGENTS.md). See the `promote-learning` skill. -->
- Recorded at:

## Feature docs

<!-- Only for a major user-facing feature (`feature-explainer` skill): the liangqi.org explainer and the
Markdown it is written from. -->
- Explainer (liangqi.org URL):
- Source doc (Markdown path in this repo):

## Provenance

<!-- Filled by `scripts/review/open-pr.sh`; otherwise paste `python3 ../personal-toolkits/scripts/git/agent-provenance.py --markdown-block`. -->
- Coding agent:
- Claimed model:
