# Review topics and review-count history

Part of the gmc-analysis skill. The MCP working rules and the hard rules in
SKILL.md apply here unchanged.

## Review topics by review language

`game_language_topics` (`appid`) breaks one game's review topics down by the
language each review was written in — one row per topic cluster x
language. `min_reviews` (10-200) moves the evidence floor (server default
30); `include_insufficient: true` also returns the rows below it, capped by
the server. Those two inputs are the whole parameter surface: there is no
language filter, topic filter, or row limit, so narrow by reading the rows
rather than by inventing an input.

Use it for "which topics land differently depending on the language players
review in?" — a localization and community-priority question, not a
market-sizing one.

Interpretation guardrails (honesty rules, not suggestions):

- **Read `evidenceState` first.** `ready` = at least one topic x
  language row cleared the floor. `insufficient_evidence` = rows exist but
  none cleared it — thin evidence, not absent sentiment. `not_analyzed` =
  no rows exist — no data, not zero mentions. Neither of the last two is
  ever a zero, and neither may be reported as "no complaints in that
  language".
- **The population is the analyzed subset**, about 2,500 titles today,
  selected for review analysis rather than sampled from the catalog. Say so
  every time, and never extrapolate a share of Steam from it.
- **Review language is not geography.** It is the language the text was
  written in — never a country, a region, a market, or a culture. "Reviews
  written in German" is a claim you can make; "German players" is not.
- **Observed and estimated are separate objects.** `counts`/`rates` are
  observed; `estimates` are sample-expanded and carry
  `samplingWeightMethod`. Never combine them in one figure, and always say
  which one a number came from.
- **Name the denominator.** `counts.sourceReviews`, `sampledReviews`,
  `analyzedReviews`, and `distinctReviews` are four different bases;
  `min_reviews` is applied to `distinctReviews`.
- **Date the claim.** `snapshot` carries `periodStart`/`periodEnd`,
  `analysisVersion`, and `generatedAt`. The aggregate is refreshed by the
  reviews pipeline, so report it as a snapshot rather than as current.
- **`coverage` survives the lock.** When the result carries `locked`
  (for example `reviews.topicLanguages.full`) you receive at most 5 rows
  with `estimates` reduced to `samplingWeightMethod`, but `coverage` still
  states how much evidence exists — present the rows as a preview and name
  the lock key.

## Review-count history and the events around it

`game_review_history` (`appid`) returns one game's daily total-review
series plus the collected market context beside it: `events` (release,
early-access, demo lifecycle points and clustered official announcements)
and `discountWindows` (observed major-discount states).

Window it with `range` (`7d`, `1m`, `1y`, `all`, ending today UTC) or
`from`/`to` (YYYY-MM-DD), never both; with neither, the whole series comes
back. A windowed result adds `request` and
`seriesMeta.firstObservationDate` / `latestObservationDate`. State the
window you asked for and the window you got.

The series starts on 2026-03-03. Before that date review counts covered
English-language reviews only, so those points are dropped before any
window is applied, and `interpretation.series_start` says how many were
left out. A jump across that boundary is a change of definition, never
growth: do not join, subtract or compare the two periods. A window that
ends before 2026-03-03 returns an empty series with a note, which is not a
count of zero. The first point is usually after release, so never read it
as the count at launch.

Use it for "how did this title's reviews accumulate, and what was going on
around the jumps?" — a timeline question. It answers what was OBSERVED near
a movement, never what caused it.

Each `series[]` point carries `date` and `totalReviews`, and two OPTIONAL
fields: `ratingPercent` (the positive-review percentage observed on that
row, 0-100, rounded to one decimal) and `positiveReviews` (the
positive-review count observed on that row, 0 to `totalReviews`). Absent
means the row carried no usable value; neither is ever zero-filled, and a
returned `0` is a real observation.

Interpretation guardrails (honesty rules, not suggestions):

- **Scale by date, never by array index.** Collection has real gaps, so two
  adjacent entries are not two adjacent days. A chart or a rate computed on
  index positions is wrong.
- **The series is cleaned, and it can lag.** It is published-run-only and
  contamination-filtered: an observation more than 2% below the highest
  earlier one for the same game is withheld as invalid. Differences taken
  from it are safe to report, but its last point can be OLDER than the
  game's headline review count until that day's run is published. Date the
  claim. An empty series means no published daily observation has covered
  the title yet — not a review count of zero.
- **Empty event arrays are collection states.** An empty `events` or
  `discountWindows` means nothing was COLLECTED for that source. Never
  report it as "no announcements", "no updates", or "never discounted".
- **The announcement list is capped.** Official Steam feeds only, most
  recent 1000 items before clustering, one cluster per UTC day (`count` is
  the cluster size). For a long-lived game the oldest announcements are
  absent, so this is not its complete announcement history.
- **A discount window is a threshold observation, not a sale.** It is an
  observed state at the >=20% collection threshold. `endDate` is the first
  observation back below the threshold and is NOT part of the window, and
  because observations have gaps you cannot infer the actual last discounted
  day from it. `endDate: null` means no end has been observed yet;
  `discountPercent` is the opening observation, not the deepest or final
  depth.
- **State a rate from the count when it is there.** `ratingPercent` is
  rounded to one decimal, so 1,999 positive of 2,000 reads `100.0`. When
  `positiveReviews` is present, compute the rate as
  `positiveReviews / totalReviews`. When it is absent and `ratingPercent` is
  `100.0` on `totalReviews` of 2,000 or more, treat the 100 as possibly
  rounded (anything from 99.95% up): say "about 100% (rounded)", never "no
  negative reviews". Below 2,000 reviews a `100.0` is exact, because one
  negative review already reads 99.9 or less.
- **Temporal comparison only.** "Reviews rose in the week after the update"
  is a claim you can make; "the update caused the rise" is not.
