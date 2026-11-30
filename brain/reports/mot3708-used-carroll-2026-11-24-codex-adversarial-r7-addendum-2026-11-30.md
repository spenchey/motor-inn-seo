# MOT-3708 used-Carroll round-7 addendum — reviewer-directed link fix — 2026-11-30

**Verdict: PASS (4/4).** Builds on round 6. One defect class found by reviewer jeeves (kanban comment on t_4e3e51a8, 2026-11-24 ~12:15) is corrected.

## Defect and cause

`/under-20k.html` returned final HTTP 200 on `www.motorinnofcarroll.com` (the brand site the round-2/3 link sweeps ran against), but **404 on `www.motorinnautogroup.com` — the group site where every target slug of this batch actually lives** (`/used-inventory`, `/used-suvs`, `/car-dealerships-carroll-iowa` all 200 on group; `/used-suvs` and `/car-dealerships-carroll-iowa` 404 on the brand host). The earlier REVIEW packets' "all links 200" claims were therefore host-dependent and wrong for the publish target.

## Fix applied (option (a) per reviewer: no verified group-side equivalent exists)

- Probed group candidates `/under-20k.html`, `/under-20k`, `/used-under-20k`, `/used-cars-under-20k`: all 404 on `www.motorinnautogroup.com` (curl -Ls, 2026-11-30). `/searchused.aspx?MaxPrice=20000` returns 200 but the filter application could not be confirmed (param echo inconsistent across fetches), so option (b) was rejected on evidence grounds.
- Dropped the "vehicles under $20,000" sentence + link from:
  - `content/drafts/seo/used-inventory-refresh.md` (budget section now starts from the payment calculator),
  - `content/drafts/seo/used-suvs-refresh.md` (same),
  - `content/drafts/seo/used-car-dealer-carroll-iowa.md` (body-style list now ends at used vans).
- Synced the packaged copies: `_pages/*.md` re-copied from the drafts; `bundle/<slug>/02_fragment.html` edited with the identical sentence removals. `.bak-r2` and `_bundle-r1/` preserved as history, unmodified.
- REVIEW packets for the 3 touched pages carry a dated correction note (below) marking the earlier `/under-20k.html` 200 claims as superseded.

## Re-verification (2026-11-30, curl -Ls against www.motorinnautogroup.com only)

- Every relative link occurrence in all four drafts re-extracted and fetched: **23/23 final HTTP 200** (12 unique links in the 3 touched drafts, 11 unique in car-dealerships-carroll-iowa-refresh; includes both named VDP deep links).
- `page_gate.py --brand both` exit 0 on all 3 touched drafts (`no_banned_wording`, `answer_first_40`, `question_heading`, `no_needs_fact`, `phone_number`, `title_superlative` all PASS; used-inventory and used-car-dealer passed identically in the post-edit run).
- Only phone in all customer-facing copy remains 712-792-5000 (grep across drafts + fragments).
- No other draft content changed; title/meta JSONs untouched (link removal does not affect them; lengths unchanged).

## Lesson (recorded)

Link verification for this repo's packages must run against the host whose slugs the package targets — for the Carroll group pages that is `www.motorinnautogroup.com`, not the brand hostname. A 200 on one Motor Inn host does not transfer.

**FINAL VERDICT: PASS — 4 of 4 pages; no dead internal links remain in the batch; drafts and packaged fragments are byte-consistent.**
