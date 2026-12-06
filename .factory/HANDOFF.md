# Handoff — 2026-12-06 — UPD-5 articles (Homebrain, lpdan)

## Task
Dan's brief lpdan-update-2026-12.md. PRD docs/specs/landing-articles-2026-12.md approved in chat ("1. separate 2. drop what is new 3 ok 4 drop"): separate article pages + teaser, no "What's new", GOAL non-goal amended, no "coming next" line.

## State (branch claude/modest-cori-p6bull)
- public/articles/{homebrain.html,lpdan.html,article.css}; teaser section #articles in index.html after #example (index 65,510 / 65,536 B: no headroom left — the next addition needs a trim or a budget ADR).
- Facts verified read-only vs danfactory main b94564b and branch claude/homebrain-learnings @01940d3 → docs/claims-articles-2026-12.md; numbers pinned in tests/fixtures/danfactory-articles-2026-12-facts.json by check_page article_checks (mutation-tested). smoke.mjs: article block; server now serves .css as text/css.
- Corrections vs brief: no "first project"/"overnight" record → title "one mission on autopilot"; CI quote fix + check_workflows.py are branch-only; mission-report listing not built; lpdan live 14 Nov 2026; docs index fix upstream is 2d00a5d (lpdan 666f7e7/a3495b2 wrongly cite 134063d).
- Checks: check_page 69/0, smoke 78/0, metrics test green, check.sh ok. Reviewer pass done; findings fixed (branch label on key learnings, unmapped copy anchored or softened, Vitest wording, DASH-1 line, main focus outline). Reviewer note on adjacent .alt sections was wrong (#example sits between).

## Next
- Merged to main 2026-12-06 (fast-forward 5646827..8cd84bb, Dan: "ok merge"); deploy-watcher launched in background — check its result / metrics.
- When homebrain-learnings merges to danfactory main, drop the "not yet on main" label and re-anchor.
