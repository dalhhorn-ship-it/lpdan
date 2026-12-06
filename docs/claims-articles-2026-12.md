# Claims: articles, December 2026 (UPD-5)

> Anchors: danfactory main **b94564b**; branch `claude/homebrain-learnings` at **01940d3** (not on main); lpdan git history. Checked 2026-12-06 (read-only). Numbers pinned in tests/fixtures/danfactory-articles-2026-12-facts.json by check_page `article_checks`.
> Source brief: Dan's lpdan-update-2026-12.md. "What's new" and the "coming next" line were dropped (PRD decisions 2, 4).

## public/articles/homebrain.html
| Claim | Anchor | Where |
|---|---|---|
| Lede: plans slices, acceptance tests, builds, gates, lands without asking | main:docs/policies/mission.md:11,23 | main |
| Mission mode: one brief, caps on budget, wall clock, continuations | danfactory main:.claude/hooks/mission_stop.py:6, main:docs/BACKLOG.md:43 | main |
| Never pushes to main; morning report; Missions tab | main:docs/BACKLOG.md:44-45, main:scripts/obs/tab_missions.py | main |
| Homebrain sent eight lessons back | 01940d3:docs/operating-model/LEARNINGS.md:61 "(8)" | branch |
| Unquoted `: ` broke ci.yml; quoted, `check_workflows.py` in check.sh | 850d97d; 01940d3:scripts/check_workflows.py:23-24 (main:.github/workflows/ci.yml:25 still unquoted) | branch |
| 18 leftover tests, ~20 min; admit or retire before stop | 01940d3:docs/operating-model/LEARNINGS.md:62 | branch |
| Report listing leftovers: specified, not built | 01940d3:docs/specs/homebrain-learnings.md (item C) | branch |
| ~15 of 60 continuations idle; bounded wait loop | 01940d3:LEARNINGS.md:62, 01940d3:docs/policies/mission.md:19-29 | branch |
| Go typed where work starts, never in a handoff | 01940d3:docs/policies/mission.md:19 | branch |
| Vitest/JUnit projects could not admit tests; every Homebrain landing failed (spec:6). Copy does not claim Homebrain itself runs Vitest. | JUnit, retire, failure detail approved, next | 01940d3:docs/specs/homebrain-learnings.md:3 (approved 2026-11-29), 01940d3:docs/BACKLOG.md:50 UPS-2 [~] | branch |

Corrections vs the brief: "first real project" and "built through the night" have no record upstream (dropped; title "one night" → "one mission"). The CI fix is branch-only, not "the template now". The report listing is not built.

## public/articles/lpdan.html
| Claim | Anchor |
|---|---|
| Cloudflare Worker with static assets, git-to-Cloudflare | lpdan wrangler.jsonc:5-7 |
| Live 14 November 2026 | lpdan a3495b2 (2026-11-14); danfactory v0.2.0 tag 7428d46 is 2026-11-15 |
| Public dashboard copy | lpdan 9242277, public/dashboard/ |
| Per-lane numbering gave two answers; global sequence, Next up, done collapsed, PRD badge; found by lpdan in real use | main:docs/specs/dashboard-roadmap-v2.md:6,20,22 |
| Roadmap v2 adopted | danfactory main:docs/BACKLOG.md:74 DASH-1; lpdan 7d73f58 |
| Adoption-report sanitiser; pipe-to-shell deploy guard, with tests | main:.factory/tests/test_adopt_security.py:78, main:.claude/hooks/guard_bash_policy.py:39,131, main:docs/BACKLOG.md:65 UPS-1; lpdan d2ba4f0 |
| 22 of 36 docs orphaned; links 13 → 111 | main:docs/operating-model/LEARNINGS.md:46-47; lpdan b48db6c |
| Git-ignored files in the docs index, fixed upstream | danfactory 2d00a5d (main) |
| Push rebuilds dashboard; link + one-line debt note | main:.claude/hooks/push_dashboard.py:103,108; main:docs/BACKLOG.md:77 PUSH-1 |

Correction: lpdan 666f7e7 and a3495b2 cite danfactory 134063d; that commit is "fix(tests): copy_repo". The index fix is 2d00a5d and v0.2.0 is 7428d46.

## Key learnings (lpdan.html)
| # | Backed by |
|---|---|
| 1 Real project found what tests missed | the gaps above (roadmap v2 spec:6, LEARNINGS.md:46-47) and 01940d3 spec:6 |
| 2 Port one by one, never blind merge | main:docs/specs/dashboard-roadmap-v2.md:67 ("adapt rather than copy blindly"), main:docs/specs/upstream-from-lpdan-2026-11.md |
| 3 Honest signals | CI row (branch) + docs-graph row (main); labelled branch-only on the page |
| 4 Clean up before stopping | 01940d3 LEARNINGS.md:62; labelled branch-only |
| 5 Push rebuilds dashboard + debt line | push_dashboard.py row (main) |

Not covered: light mode. The site and articles are dark-only (color-scheme:dark), so PRD AC5 "light and dark" is met by the dark default only.
