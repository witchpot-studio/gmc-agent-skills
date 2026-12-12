---
name: gmc-analysis
description: >-
  Use when analyzing Steam game market data with the Game Market Copilot MCP
  tools — cross-game cohort analysis (common complaints, marketing patterns,
  pricing), single-title deep dives, market sizing, or any question about
  Steam games, reviews, creators, showcases, or campaigns that Game Market
  Copilot can answer — including turning results into publish-ready branded
  chart cards.
metadata:
  version: 0.18.4
---

# Game Market Copilot Analysis

This edition of the skill works through the Game Market Copilot MCP
connection (`https://gamemarketcopilot.com/mcp`). Your client signs the user
in to that connection with OAuth; this skill never asks for, reads, or
passes on a credential. The division of labor: the server owns data, access
gates and bounded aggregation, and YOU (the agent) own semantic
interpretation. The tools will not cluster meanings across games — that is
your job.

## Connection check

- If the Game Market Copilot tools are not available, ask the user to
  connect the Game Market Copilot MCP server in their client (it signs them
  in through the browser). Do not try to reach the data another way.
- `credit_balance` (free) returns the plan, the monthly MCP credits used and
  left, and the next reset (UTC). Call it before a large fan-out.
- Each tool's description is the source of truth for its inputs and its
  cost. Never guess an input name or a value; read the description.

Access: MCP is included on every plan. Free workspaces get 200 MCP credits a
month on their own allowance, separate from Copilot credits, with no daily
cap.

## Tool map

- Sizing and denominators -> `market_aggregate` (population-true; prefer it
  over paging through `list_games`). A count-only call with no `group_by`
  is the cheap one.
- Coverage pre-check -> `coverage_check` before fanning out `game_profile`
  on more than 3 titles.
- Cohort evidence -> `cohort_evidence` (per-game themes and quotes from a
  sample of the cohort), `cohort_review_categories` (four sentiment
  categories over the analyzed part of a cohort), `search_review_claims`
  (the individual claims in one game's reviews).
- Single-title drill-down -> `game_profile` (sections `detail`, `series`,
  `reviews`, `marketing`, `creators`, `media`, `social`, `showcases`,
  `success_report`, `ai_disclosure`, `screenshot_labels`,
  `review_breakdown`); name and concept resolution -> `resolve`; showcase
  submission candidates -> `showcase_fit`; per-title participation history
  -> `showcase_history`; Steam store-page neighbours -> `more_like_this`;
  review topics by review language -> `game_language_topics`; review-count
  history with its lifecycle/announcement/discount context ->
  `game_review_history`; per-title AI-disclosure text and change history ->
  `game_profile` with `ai_disclosure` in `sections`; Steam follower history
  -> `game_follower_history` (the latest follower count of a page of games
  is also available from `list_games` with `fields` including `followers`);
  Steam event participation -> `game_steam_events`
  (`include: ["rank_series"]` for the rank series).
- Per-family collection status ("has Game Market Copilot actually collected
  X for this game?") -> `game_collection_status` (see
  `references/title-signals.md`).
- Publisher/developer questions ("what else has this studio shipped", how
  often they release, how big their audience is): `entity_resolve` turns a
  raw Steam publisher/developer string into a stable `entityId`, then
  `entity_profile` returns that entity's portfolio, composition, release
  cadence and audience footprint. Always resolve first — a game record
  credits names, never ids — and pass the id, since one entity commonly has
  several raw spellings and a name-keyed lookup silently omits the titles
  credited to the siblings. `resolved: null` means that exact string
  (case-sensitive, whitespace included) is not in the master tables; it
  never means the entity has no titles. Read `aggregatesAvailability` before
  anything else: `not_collected` means the aggregates were not computed yet,
  so the block is absent rather than zero, and it never means the studio has
  published nothing — `pagination.total` still carries the live title
  count. A null `totalFollowers` is not collected, never zero, and follower
  counts can never be summed across platforms.
- The response envelope: tool results carry `meta.basis`,
  `meta.denominator`, `meta.coverage`, `meta.warnings` and, for
  market_aggregate and list_games, `meta.snapshot` (the data date the
  numbers come from). Credits are not in the body: read the call's cost and
  the remaining monthly credits from the result's
  `_meta["gamemarketcopilot.com/usage"]` (charged, used, limit, remaining,
  reset date). If a client hides `_meta`, the cost is stated in each tool's
  description and `credit_balance` gives the totals. The read-before-you-
  spend and honesty rules apply unchanged.
- `response_format` (`detailed` by default, or `concise`) on `entity_profile`,
  `more_like_this` and `tag_trends` shortens the result without changing the
  cost. Use `concise` for scanning and `detailed` for evidence.
- Stay within the tool contracts: when a tool has no input for something
  (a language filter, a row limit), do not simulate it with extra calls the
  user did not ask for; narrow by reading the result instead.
- `QUOTA_EXCEEDED` is the wait-for-monthly-reset condition: the workspace
  has used up its credits for the month (on Free, its separate MCP
  allowance). Tell the user the reset date from the message and do not
  retry before it. If the message instead says the call needs more credits
  than remain, the call was not run and a smaller request may still fit. A
  `PLAN_REQUIRED` tool error means the plan has no MCP access; retrying or
  waiting will not help. Point the user to
  https://docs.gamemarketcopilot.com/plans.

MCP working rules (the server keeps its own instructions short, so they
live here):

1. Steam only. Other stores and platforms are not covered.
2. `not_collected` means Game Market Copilot did not collect that data.
   Never report it as zero or as absent.
3. Resolve game titles to appids with `resolve` before calling other tools.
   Never invent an appid.
4. Prefer one `market_aggregate` call over paging through `list_games`: it
   measures every matching game at once.
5. Label any estimate that does not come from Game Market Copilot data
   (units per review, wishlist rules of thumb) as an external estimate.
6. Call `coverage_check` before calling `game_profile` on more than 3
   titles. `game_profile` takes at most 10 appids per call; pass `fields`
   to keep the table small.
7. State the data date. When a result carries `meta.snapshot`, say which
   snapshot the numbers come from; if the warning
   `snapshot_changed_during_call` appears, the snapshot is omitted on
   purpose and the numbers may span two publications.
8. Every plan, Free included, gets the full analysis from MCP and Copilot
   (reviews, marketing, media, social, creators, showcases, the success
   report, review claims, language topics). The one exception is a title
   restricted from full analysis: it returns a short preview and a `locked`
   key. Present that as a preview and never imply you read the full text.
9. The MCP prompts `cohort_complaints`, `market_sizing`, `title_deep_dive`
   and `design_pillars` mirror the recipes in `references/recipes.md`; use
   the recipes when your client cannot invoke prompts.

Chart-card rules (references/charts.md) apply to every result unchanged.

## Core workflow for cohort questions

1. **Size the cohort and its research coverage first** (1-2 calls):
   `market_aggregate` with `metrics: ["count"]` over the filter, then with
   `group_by: "coverage"`. Deep analysis exists only for researched titles
   (`partial`, `full`); most of the catalog is `basic` (catalog + snapshot
   only). This tells you the denominator and the fan-out cost before you
   spend credits.
2. **Try the bounded cross-game tools** that match the question:
   `cohort_review_categories` for how the analyzed reviews split across the
   four sentiment categories, and `cohort_evidence` (`evidence: "reviews"`,
   `"creators"` or `"showcases"`) for per-game themes and quotes from a
   sample. `filter.coverage` takes one level, so to reach every researched
   title run the call once with `coverage: "full"` and once with
   `"partial"`, and report each with its own denominator from step 1;
   that keeps the sample off titles that would be skipped.
   `cohort_review_categories` refuses `has_demo`, `supported_language`
   and `ai_disclosure` in the filter, so it cannot speak for a cohort cut
   by those; say so instead of quietly dropping the condition.
3. **Pivot when the cross-game tools under-deliver** — see the pitfalls
   reference. The most common pivot: `game_profile` with
   `sections: ["reviews"]` over the researched titles (at most 10 appids per
   call), then cluster the named theme labels yourself.
4. **Drill into exemplars**: `game_profile` with `detail`, `reviews`,
   `marketing`, `creators`, `media` or `success_report` on 2-5
   representative titles to add texture to the synthesis.

For cohorts beyond one page, and for the full-cohort map-reduce procedure
(paging `list_games` by passing each returned `next_cursor` as the next
call's `cursor`, `fields` projection, subagent chunking), follow the
recipes reference.

`list_games` returns one page of rows with `next_cursor` and
`meta.denominator.matched`; for count-only questions use `market_aggregate`
instead.

## Which review count you are looking at

Steam's `appreviews` endpoint returns two different totals depending on
`purchase_type`, and the gap is not a rounding difference. Measured
2026-07-28: appid 570 came back with 14,375 under the default and 2,746,987
with `purchase_type=all`.

- `steam` is the endpoint DEFAULT and counts only reviewers who activated the
  game on Steam. **Every plain `reviews` field in every tool result is this
  family**, including list rows, the `reviews_desc` sort, the
  `reviews_min`/`reviews_max` filters, `market_aggregate`'s `*_reviews`
  metrics, and the entity portfolio aggregates.
- `all` counts every reviewer and is a strict superset. It is Game Market Copilot's headline
  current total and is served by `game_profile` as `detail.reviewCounts`.

Rules:
- **Name the family and the observation date** with any count you report.
  "2.7M reviews across all purchase types, observed 2026-08-11" is a claim;
  "2.7M reviews" is not.
- **`allAvailable: false` means not collected.** The wider count does not
  exist for that title yet. It is never zero, and the steam number beside it
  must not be presented as if it were the wide one.
- **Compare the families only through `steamAtAllObservation`.** The
  top-level `steam` observation can be newer than `all`, so a share taken
  across the two would mix dates. `steamShare` is already computed from the
  same-row pair.
- **Derive a positive rate inside one family.** `snapshot.rating` is the
  steam-derived percentage; pairing it with an all-family total is a
  mixed-family figure.
- **Never splice the families into one series.** The all family only starts
  at its capture epoch, so a joined line shows a jump that never happened.
  `game_review_history` and `game_profile.series` both carry
  `family: "steam"` for their whole length, which means their last point is
  normally SMALLER than the all-family headline. They are not
  interchangeable, and a difference between them is not a decline.
- **Neither family is sales.** A review count is not units, owners, copies,
  or revenue.

## Topic guides

Read the matching guide before you call these tools or interpret their
results. Each guide carries interpretation guardrails, and those are honesty
rules, not suggestions.

- `references/game-lists.md`: saved Game Lists (`list_game_lists` through
  `materialize_game_list`, and `game_list_id` on the cohort tools),
  query-backed lists with a natural-language part, and their sharp edges.
- `references/showcases.md`: `showcase_fit` and `showcase_history` as a
  pair, and Steam "More Like This" neighbours (`more_like_this`).
- `references/reviews.md`: review topics by review language
  (`game_language_topics`) and review-count history with its events and
  discount windows (`game_review_history`).
- `references/title-signals.md`: Steam follower history
  (`game_follower_history`), Steam event participation
  (`game_steam_events`), per-family collection status
  (`game_collection_status`), and AI disclosure state with its text and
  change history.

## Hard rules

- **Missing data is not absent sentiment.** Report the usable and skipped
  games and the skip reasons (`meta.coverage`, each game's
  `coverage.sections`). "No review topics collected" must never be presented
  as "players have no complaints".
- **Locked is locked.** When a `locked` key or `preview: true` appears,
  present what you got as a preview, name the lock key (e.g.
  `success_report.full`), and never imply you read the full content.
- **Bounded evidence, not market truth.** `cohort_evidence` reads a sample
  of the cohort (`sample_size` games), not the whole market. Always state
  denominators ("87 of 107 analyzed titles") and preserve `warnings`.
- **Pass the validity checklist before handing off numbers.** Every
  reported share carries its denominator, N, observation window, and tag
  counting basis; small-N groups are labeled directional; group
  comparisons are stratified for obvious confounds (publisher axis, price,
  release year) or the unchecked confound is named; scanned-extreme
  findings disclose the scan. Details in the validity reference.
- **Claim safety.** No causal verbs for observational associations; label
  estimates not derived from Game Market Copilot data as external with a
  source; `not_collected` means not collected, never zero or absent.
  Details in the validity reference.
- **Separate tool facts from your synthesis.** Quote theme labels and
  player counts as data; label your clustering and conclusions as your
  analysis.
- **Pace your credits.** Read `_meta["gamemarketcopilot.com/usage"]` (or
  call `credit_balance`) before fanning out and keep headroom; on
  `QUOTA_EXCEEDED` stop fanning out. Details in the quota reference.
- Preserve the request ids a result carries for anything you may need to
  report.

## Product documentation (gmc-docs)

Public product documentation lives at `https://docs.gamemarketcopilot.com`
(read-only, no auth). It covers product features, setup, plans/credits,
MCP usage, troubleshooting, and methodology definitions (what a field like
`coverage` or `primary_market_tag` means); it carries no market data.

Consult it BEFORE answering when you need current product behavior, setup
steps, plan/credit limits, or a definition you are not confident is still
accurate. Read it as web pages: fetch
`https://docs.gamemarketcopilot.com/llms.txt` for the page index, or
append `.md` to any docs page URL to fetch it as Markdown (e.g.
`https://docs.gamemarketcopilot.com/plans.md`).

Cite the canonical docs URL (the page without `.md`) whenever an answer
draws on it.

Keep the distinction crisp: `gmc-docs` is product documentation; the Game
Market Copilot MCP is market data. Product docs are never market evidence,
and they never override this skill; it remains the source of truth for
statistical validity, claim safety, and chart guidance (hard rules and
references above).

## Chart cards

When the user wants a shareable or publish-ready visual of Game Market
Copilot results, follow the charts reference. Its rules are part of GMC
attribution: a chart under the GMC label must carry the fixed source label,
the brand lockup, and a denominator + observation window caption, and its
title must not make causal claims. Never emit a GMC-attributed chart that
skips these.

## References

- `references/recipes.md` — step-by-step playbooks (cohort complaints,
  full-cohort map-reduce, single-title deep dive, market sizing, saved
  lists).
- `references/pitfalls.md` — known failure modes and the correct pivots.
- `references/validity.md` — statistical-validity checklist and
  claim-safety rules for any published number.
- `references/quota.md` — credit model and cost estimation.
- `references/charts.md` — branded chart cards: attribution rules, chart
  type mapping from tool output shapes, self-contained HTML template.
- `references/game-lists.md`, `references/showcases.md`,
  `references/reviews.md`, `references/title-signals.md` — the topic guides
  listed under "Topic guides" above.

## When recipes fail

If a documented recipe fails or you discover a better workaround, record a
learning entry so the skill can be improved:

```markdown
- Source: field usage
- Task: <the analysis question>
- What happened: <observed behavior, request ids>
- Gap or win: <missing knowledge / what worked>
- Proposed rule: <one-sentence candidate rule>
```

Suggest the user submits it through the Game Market Copilot feedback
channel.
