# Showcases and Steam neighbours

Part of the gmc-analysis skill. The MCP working rules and the hard rules in
SKILL.md apply here unchanged.

## Showcase workflows (fit + history)

Two complementary tools; use them as a pair for "where should we submit?"
questions:

- **Forward-looking fit**: `showcase_fit` (`appid`) — tag-overlap
  candidates from the public showcase directory, filtered to currently
  recommendable entries.
- **Participation history**: `showcase_history` (`appid`) — which
  showcases/events a title actually appeared in, with a `directory` link
  (series, next edition, submission window) attached when the event name
  resolves to the directory. The chain "similar games -> which showcases did
  they attend -> next edition deadline" is: resolve the cohort, run history
  per title, then read the next-edition field on the linked rows.
- Fields are snake_case (`directory.next_edition.submission_closes`). Look
  for that casing before concluding a field is absent.

Interpretation guardrails (these are honesty rules, not suggestions):

- Read the response's warnings and `locked` key BEFORE interpreting missing
  `directory` fields. A `locked` result (`showcases.full`) is shortened — at
  most three research appearances, each with a shorter directory entry — so
  a missing link there is **indeterminate**, not "unlinked". The same
  applies when a directory-lookup warning is present.
- Absent such warnings, a row without `directory` means the event name is
  **not linked** to the directory (unresolved alias, or a non-showcase
  event such as an award show) — it NEVER means the appearance didn't
  happen. Do not drop unlinked rows from the story; label them as
  unlinked.
- `showcase_history` merges a second source (`steam_event`, Steam-operated
  events like Next Fest). A `meta.warnings` entry saying the steam_event
  source is unavailable means that source was NOT collected — report
  "research-source only", never "zero Steam event participations".
- The next-edition data depends on the directory's edition coverage,
  which is still sparse for submission windows — absence of the
  next-edition field (or of its submission-close date) means "window
  unknown", not "no upcoming edition". When present, check the
  submission-close date against today before recommending a submission.

## Steam "More Like This" neighbours

`more_like_this` (`appid`, optional `country`) returns the games Steam
itself showed in a title's store-page "More Like This" carousel, for one
storefront country. `country` accepts `de`, `fr`, `gb`, `jp`, `kr`, `us` and
defaults to `us`; leave it out unless the question is about a specific
storefront.

Use it as a cohort seed — "who does Steam put next to this game?" — then
feed the candidate appids into `coverage_check` and the cohort workflow in
SKILL.md. It is an observation of Steam's storefront, not a computed
similarity model, so it answers "what does Steam associate?" and not "what
is objectively similar?".

Interpretation guardrails (honesty rules, not suggestions):

- `position` is the order Steam displayed the candidate. It is **not** a
  similarity score and not a relevance ranking. Never sort by it as if it
  measured closeness, and never say "the most similar game is X" because X
  sat at position 1.
- An empty candidate list is ambiguous until you read `availability`.
  `observed_empty` means the store page was collected and the carousel was
  empty; `not_observed` means that game and country pair has not been
  collected yet. Report the second as missing collection — presenting it as
  "this game has no similar games" states a collection gap as a fact about
  the market.
- `stale: true` means the observation is older than `staleAfterDays`. The
  candidates are still returned in full; date the claim ("as observed in
  <month>") instead of dropping it or presenting it as current.
- Candidates with `resolved: false` are part of the observed set but have
  no catalog details (delisted, or not a game-type app). Keep them in the
  count and label them unresolved; do not silently drop them.
