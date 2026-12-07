# Recipes

Placeholders use `<...>`. Tool inputs and costs are authoritative in each
tool's description; these recipes encode strategy, not syntax.

## R1. Cohort complaints / praises ("what do players dislike about <cohort>?")

1. **Denominators** (2 calls): `market_aggregate` with
   `filter: <filters>` and `metrics: ["count"]`, then the same filter with
   `group_by: "coverage"` to see how many titles are researched
   (`partial`, `full`).
2. **Bounded cross-game attempt**: `cohort_review_categories` over the
   filter for the four sentiment categories (it refuses `has_demo`,
   `supported_language` and `ai_disclosure`; name the dropped condition
   if the cohort needs one), and `cohort_evidence` with
   `evidence: "reviews"` for per-game themes and quotes from a sample.
   `filter.coverage` takes one level: run `cohort_evidence` once with
   `"full"` and once with `"partial"` to cover every researched title,
   and report each sample against its own coverage count from step 1.

Read which themes recur across the sampled games. If none recurs in 2+
games (common — see pitfalls P1), pivot to per-game themes:

3. **Per-game named themes**: `game_profile` with `sections: ["reviews"]`
   on the researched titles, at most 10 appids per call (5 credits per
   title). Extract the negative and positive theme labels with their
   frequency and player count.

Cluster the theme labels yourself (semantic grouping is your job), then
report: cluster -> games count / usable games, with 2-3 quoted example
labels per cluster and the skipped/missing counts.

## R2. Full-cohort map-reduce (cohort larger than one page)

Cost: about (pages + 5 per title) credits. Check the credits left first
(see quota.md).

1. **Collect the cohort**: page `list_games` with the filter,
   `sort: "reviews_desc"`, `limit: 100` and
   `fields: ["appid", "title", "reviews"]`, passing each returned
   `next_cursor` as the next call's `cursor` until none comes back. Keep
   the filter and sort unchanged while paging. `filter.coverage` takes one
   level, so collect `"full"` and `"partial"` as two paged runs and
   merge the appids. Take the denominators from `market_aggregate` with
   `group_by: "coverage"`, not from counting rows.
2. **Fan out** `game_profile` with `sections: ["reviews"]`, 10 appids per
   call. Tolerate individual `not_found` or not-collected entries and count
   them.
3. **Project before reading**: extract only what you need (theme label,
   frequency, player count) into one compact list. A 100+ game cohort fits
   in a few tens of KB after projection.
4. **Cluster semantically** over the projected labels. Crude keyword
   bucketing is acceptable as a first pass, but review the "other" bucket
   and misclassifications yourself before reporting.
5. **Report with denominators**: cohort size, games with analysis, games
   skipped (by reason), cluster -> game counts, examples, and the caveat
   that this is researched-cohort evidence, not full-market measurement.

When the cohort exceeds ~100 games or projected evidence would overflow your
context, chunk the appid list across subagents (e.g. 20 games each), have
each return its projected themes, then merge and cluster in the lead agent.

## R3. Single-title deep dive ("why did <game> work?")

1. `resolve` with `titles: ["<title>"]` if the appid is unknown.
2. `game_profile` with `sections: ["detail", "reviews", "marketing",
   "creators", "media"]`.
3. `game_profile` with `sections: ["success_report"]` for the long-form
   narrative.
4. Timelines when they matter: `game_review_history`,
   `game_follower_history`, `game_steam_events`, `showcase_history`.

Use `fields` on `detail` to keep output small. Respect preview/locked rules
(pitfalls P3) on every response.

## R4. Market sizing and distribution

- `market_aggregate` with `metrics: ["count"]` over the filter.
- `market_aggregate` with `metrics: ["count", "median_reviews"]` and
  `group_by: "release_year"`.
- `market_aggregate` with `metrics: ["count"]` and `group_by: "coverage"`.

`meta.basis = server_aggregate` means market-wide for the filter set (within
Game Market Copilot source coverage) — unlike `cohort_evidence`, these are
not sample-bounded.

**Price/distribution questions belong here, not in a sample.** Run the
aggregate with explicit buckets first (`group_by: "price_bucket"` with
`buckets: {"field": "price", "edges": [0, 5, 10, 15, 20, 25, 30, 40, 60]}`);
evidence from a handful of titles is texture only and must be labeled as
sample-bounded.

Per-bucket "hit rate" pattern (one call per condition): pair the same
bucket spec with shared filters — `filter.reviews_min: 500` with
`metrics: ["count"]` gives reach per price band; `filter.reviews_min: 10`
and `filter.rating_min: 80` with `metrics: ["count"]` gives the well-rated
share. Divide by the unconditional bucket counts. Never read unconditional
rating aggregates in low-traction buckets (pitfall P5).

## R5. Repeatable cohort via a saved Game List

When a cohort filter will be reused across a session or a recurring
digest, persist it once instead of re-sending the inline filter on every
call.

1. `create_game_list` once with a filter-kind definition (for example
   `{"tags":["<tag>"],"reviewsMin":<n>}`); keep the returned `id`.
2. Pass that `id` as `game_list_id` to `list_games` / `market_aggregate` /
   `cohort_review_categories` / `cohort_evidence` on every follow-up call.

Check `game_list.definition_hash` on each response — a changed hash means
the stored DEFINITION was edited; re-state the cohort definition before
comparing numbers. A stable hash does not freeze the population: filter
lists re-evaluate live, so denominators can still move between calls.
Composite (union) lists only work with `list_games`/`cohort_evidence`
(this recipe's map-reduce sibling, R2); manual lists are not a
`game_list_id` input — read their membership with `get_game_list`.

## Output contract for every analysis

Always include in your final answer: the cohort definition and size, how many
games carried the evidence (usable vs skipped, with reasons), which plan/
lock context applied, notable `warnings`, and a clear line between data and
your synthesis.
