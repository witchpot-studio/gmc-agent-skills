# Pitfalls and pivots

Known failure modes observed in real field tests, with the correct response.
Entries carry an observation date; behavior may improve in later releases.

## P1. Cross-game evidence may share no theme across games (2026-06)

Theme and topic labels are derived per game and rarely match word for word
between games. A `cohort_evidence` sample where no theme recurs in 2+ games
is an EXPECTED outcome on many cohorts — it does not mean the service is
broken and it does not mean the games share no complaints.
`cohort_review_categories` gives only four coarse sentiment categories; it
does not find or name shared themes.

**Pivot**: per-game `game_profile` with `sections: ["reviews"]`, then
cluster the negative/positive theme labels yourself (recipe R1/R2).

## P2. Research coverage does not guarantee review topics (2026-06)

A game with `coverage: full` can still come back with no review topics; a
`no_matching_review_topics` skip reason is common (observed 10 of 15 on one
researched cohort). Theme-level analysis (`game_profile` reviews section)
has broader coverage than topic data.

**Pivot**: prefer themes over topics for cohort work; report skipped games
as "topics not collected", never as "no complaints found".

## P3. Preview and locked payloads

A title restricted from full analysis returns a shortened preview. Markers:
a `locked` key (lock keys like `success_report.full`,
`reviews.claims.full`, `showcases.full`), `preview: true` fields, truncated
summaries.

**Rule**: present previews as previews, name the lock, and never
extrapolate locked content.

## P4. (Removed in 0.18.2)

It covered the command-line tool's sign-in check. This edition uses the
MCP connection only, which the client signs in to with OAuth. The number is
kept so references to P5-P9 stay valid.

## P5. Zero-review games carry rating 0 in aggregates (2026-06)

Unconditional `avg_rating` / `median_rating` in low-traction segments (cheap
or free price buckets) is crushed by zero-review games aggregating as
rating 0 (observed: a free bucket with avg_rating 11.1). This misreads as
"cheap games are hated" when it actually means "most cheap games have no
reviews". `market_aggregate` flags it with the warning
`rating_includes_zero_review_titles`.

**Pivot**: pair rating metrics with `filter.reviews_min` (e.g. 10). For
"share of well-rated games per bucket", run `metrics: ["count"]` twice over
the same bucket spec — once unconditional, once with `filter.reviews_min:
10` and `filter.rating_min: 80` — and divide.

## P6. Snapshot prices include active discounts (2026-06)

`price` is the current store price, not the launch/list price; a discounted
title lands in a lower price bucket (observed: a $34.99 list price counted
as $23.44 at -33%). Game rows carry a `discount` field.

**Rule**: when price-band conclusions matter, check `discount` on the
exemplar rows and caveat bucket assignments, especially during sale seasons.

## P7. Don't paginate by brute force

`list_games` pages cap at `limit: 100`. For "how many" questions and for
distributions use `market_aggregate` — one call measures every matching
game. Reserve paging loops for when you actually need the rows (recipe R2).

## P8. Wide aggregations can time out (2026-07)

Aggregate calls that request many metrics and/or two `group_by` dimensions
over the full catalog can exceed the server-side query timeout. This
surfaces as an `UPSTREAM_TIMEOUT` tool error (older builds: a generic
`UPSTREAM_ERROR`). A timeout is a load limit, not a data problem — the
cohort itself is fine, and retrying the same call unchanged will usually
time out again.

**Rule**: split the request instead of retrying as-is — fewer metrics per
call, one `group_by` dimension at a time, or a narrower filter (e.g. a
shorter release window) — then combine the results. Splits are safe: each
call returns population-true numbers for its slice, so recombined totals stay
consistent. Note the substitution in your analysis log so reviewers know the
numbers came from split calls.

## P9. Two tag counting bases exist — never mix them (2026-07)

Tag shares can be computed on two different bases, and the numbers diverge
sharply (observed in a field comparison: the same cohort's genre shares
disagreed between two reports because each used a different basis):

- **Single-assignment** — `group_by primary_market_tag` (field
  `primaryMarketTag`, derived from `tagRanks[0]`). Each game is counted at
  most once, under its top-ranked tag. Rows are mutually exclusive and sum
  to the TAGGED subset of the cohort — games without tags are omitted from
  these rows, so compare the row total against the plain cohort count and
  use "of tagged titles" as the denominator when the two differ.
- **Multi-assignment** — `group_by tag`, or separate per-tag filtered
  counts compared or summed across tags (fields `tags` / `tagRanks` /
  `facets.marketTags`). Each game is counted under every tag it carries, so
  one game contributes to many rows and shares sum well past 100%. The
  server marks `group_by tag` with `summary.methods.groupMembership:
  "multi"` and a multi-membership caveat. (A single `tags`-filtered count
  by itself still counts each matching title once — the double-counting
  appears when per-tag numbers are set side by side.)

Neither basis is wrong — they answer different questions:

- "What is the market composed of?" / "which segment is a game in?" /
  portfolio-style shares -> single-assignment (`primary_market_tag`).
- "How many games carry tag X?" / tag reach, co-occurrence, feature
  adoption -> multi-assignment (`tag` grouping or `tags`-filtered counts).

**Rule**: pick one basis per question, name it next to the denominator
("single-assignment by primary_market_tag, N=1,204"), and never compare or
combine numbers across bases — not within a report, and not against an
earlier report computed on the other basis. If a prior number's basis is
unknown, recompute it rather than citing it.
