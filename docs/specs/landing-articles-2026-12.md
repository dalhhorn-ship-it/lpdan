# PRD: Landing page: articles section (December 2026 update)

> Status: approved · 2026-12-06 · by user in chat ("1. separate 2. drop what is new 3 ok 4 drop"): separate article pages plus teaser, no "What's new", GOAL non-goal amended, no "coming next" line · Owner: product-manager · Backlog: M2 → UPD-5

## Problem
Dan's copy brief (lpdan-update-2026-12.md, ~9 KB) has a "What's new in Danfactory" section, two articles (Homebrain: one night on autopilot; lpdan: the landing page that improved its own factory), key learnings and a "coming next" line. The page cannot take it inline: public/index.html is 64,964 B against a 65,536 B budget (tests/check_page.py:42), about 570 B headroom. GOAL.md non-goals say "No backend, CMS, blog, comments or search" (~line 46). #dashboard, #evals, #autonomy and #safely already cover part of "What's new". The brief's facts run to 2026-11-30, but the homebrain learnings are only on danfactory branch claude/homebrain-learnings and EVAL-3 is open.

## Goal and success measure
Visitors can read the two stories and learnings without the landing page growing past its budget or repeating itself. Success: every claim checkable at a named danfactory commit; all page checks green; index.html stays under 64 KiB.

## Users and user stories
- As a visitor, I want a short pointer to the articles on the landing page so that I can read them if I care.
- As Dan, I want every article claim traced to danfactory so that I can defend it.

## Scope
1. "Articles" teaser section on index.html: two cards (title, one-line summary, link). Trim a few hundred bytes elsewhere if needed.
2. Static pages public/articles/homebrain.html and public/articles/lpdan-gives-back.html, with the key learnings at the end of the lpdan article (no articles index page, no "What's new"). Shared small CSS (file or inline) reusing the page tokens.
3. docs/claims-articles-2026-12.md: facts checked read-only against danfactory main and branch claude/homebrain-learnings, anchored to a commit. Numbers pinned in tests/fixtures/*.json via check_page, as for docs/claims-v0-2-0.md.
4. Lessons found only on the branch are labelled as not yet on danfactory main.

## Non-goals
A blog engine, feed, comments, search, CMS or JS; "What's new" on the landing page; promises about unshipped work (EVAL-3); new external requests; copy beyond the brief and danfactory.

## Acceptance criteria
1. Given the claims doc, when read, then it names the danfactory commit(s) and each sentence of article copy maps to a file or line.
2. Given numbers in the articles (for example 490 tests, ~139 s to ~65 s, 5 USD/day), then each matches danfactory at the anchor and is pinned in a fixture.
3. Given tests/check_page.py, then index.html is under 65,536 B and public/ under 300 KiB.
4. Given JS disabled and no network beyond the host, then teaser and articles render fully.
5. Given 390px and 1440px in light and dark, then no horizontal scroll and contrast passes.
6. Given a branch-only lesson, when it appears, then the page says it is not yet on danfactory main.
7. Given the teaser cards, then each link resolves and none repeats a claim already made in #dashboard, #evals, #autonomy or #safely.
8. Given smoke and a11y runs, then all pass.

## UX / behaviour notes
Article pages link back to the landing page and share its nav and footer look. Teaser placed after #safely (or wherever the budget allows). Pages are plain HTML, no build step.

## Risks and assumptions
Riskiest: the GOAL non-goal. Static pages are arguably not a blog engine, but Dan must say so. Second: claims drift if the homebrain branch is rebased or merged differently, so anchor to commit shas, not branch names. Third: the teaser needs trimming elsewhere on index.html, which may touch other fixtures.

## Effort and sequencing
M. Slices: (1) GOAL decision and claims doc, (2) article pages, (3) teaser and budget trim. Needs a read-only danfactory checkout. Branch and preview, Dan approves the merge.

## Decisions (2026-12-06)
1. Separate article pages plus a teaser on the landing page.
2. "What's new in Danfactory" dropped: it overlaps existing sections.
3. GOAL.md non-goal amended to allow hand-written static article pages.
4. "Coming next: live eval results" dropped until EVAL-3 lands.

## Open questions (resolved above)
1. Placement: separate article pages plus a teaser (recommended), or raise the index budget via ADR and inline everything?
2. "What's new in Danfactory": put it on public/articles/index.html (recommended) or skip it as overlapping existing sections?
3. GOAL.md: amend the non-goal to allow static article pages (recommended), or keep it and drop the pages?
4. "Coming next: live eval results" line: drop until EVAL-3 lands (recommended), or keep?
