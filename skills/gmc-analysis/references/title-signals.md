# Followers, Steam events, collection status and AI disclosure

Part of the gmc-analysis skill. The MCP working rules and the hard rules in
SKILL.md apply here unchanged.

## Steam follower history

`game_follower_history` (`appid`, and `range` of `7d`, `1m`, `1y` or `all`,
or `from`/`to` as YYYY-MM-DD) returns one game's Steam Community group
member count on every OBSERVED day: `series[]` of `date` and
`followerCount`, plus `availability` and `seriesMeta`. `range` defaults to
`all`, ending today (UTC); `from` and `to` are inclusive. `range` cannot be
combined with `from`/`to`: the tool refuses that as invalid input, so the
failure is not transient.

Interpretation guardrails:

- **Observed days only.** Days without an observation are absent and never
  filled or interpolated. Scale by date, never by array index.
- **Followers are not wishlists.** They are Steam Community game-group
  members, a public proxy for audience interest. Never report them as a
  wishlist count and never as sales.
- **`not_collected` is a collection state.** `availability: not_collected`
  means followers were never collected, never zero followers.
- **Truncation drops the oldest points.** When `seriesMeta.truncated` is
  true the series still ends at the newest observation; say the early
  history is cut.

## Steam event participation

`game_steam_events` (`appid`, optional `include: ["rank_series"]`) returns
the Steam-run events the game took part in (Next Fest and others), newest
first: each with its observed best rank, shelf exposure, demo review
series, store follower series and social account deltas.
`include: ["rank_series"]` adds `rankSeries[]` of
`{ snapshotUtc, rank, sourceKey }` per event, bounded per event and per
response (`rankSeriesTruncated` marks an event a cap cut).

Interpretation guardrails:

- **Observed state, not an official ranking.** Ranks and shelf values are
  event-page state captured by the collector. Report them as observed
  positions, never as Steam's own ranking.
- **Absence is a collection state.** An absent block means that signal was
  not collected for the event. An empty `events` means no observed
  participation, not proof the game never took part.
- **The rank series is raw.** `rankSeries` holds the observations themselves
  (about every 30 minutes during a festival), never resampled; a gap is a
  real collection gap.
- **Temporal comparison only.** A follower or review change during an event
  is something you observed beside it, never something the event caused.

## Per-family collection status

`game_collection_status` (`appid`) returns per-signal-family collection
status for one appid: `families[]` always carries all six — `metadata`,
`reviews`, `research`, `followers`, `social`, `ccu` — each with a `state` of
`not_collected`, `enrolled`, `current`, `stale`, `unsupported`, or
`unknown`. Use it for "has Game Market Copilot actually collected X for this
game yet?" questions before treating a thin or empty result from another
tool as a real finding about the title.

Interpretation guardrails (honesty rules, not suggestions):

- **`unknown` is not `not_collected`.** They differ in KIND, not degree.
  `not_collected` is a positive finding — nothing has been collected for that
  family. `unknown` means the status itself could not be determined (the read
  model was unreachable, or a preceding catalogue read failed) and is
  evidence of neither collection nor non-collection. Never restate an
  `unknown` family as uncollected.
- **`available: false` and the `collection_status_unavailable` warning are
  coupled.** When the whole status could not be determined, every family
  reports `unknown` and the bare token `collection_status_unavailable`
  appears in `warnings` if and only if `available` is `false` — branch on
  either alone.
- **`requestable` is narrow.** It says only whether the product's
  detailed-analysis request routes demand to that family TODAY — only
  `research` is `true`. It is never a statement about any other family's own
  collection schedule, and requesting analysis never starts collecting a
  family whose `requestable` is `false`.
- **Read-only.** Calling this tool never enqueues, enrolls, or prioritizes
  collection work, no matter how many times it is called — it is a status
  read, not a collection request.
- An unknown appid returns `NOT_FOUND`, with the fixed weight-1 credit
  already charged — resolve the appid with `resolve`/`list_games` first
  rather than probing.

## AI disclosure state

Every title carries a tri-state AI-disclosure read from its Steam store page:
`disclosed`, `absent`, or `unconfirmed`. Filter a cohort with
`filter.ai_disclosure` on `list_games` and `market_aggregate`; group with
`group_by: "ai_disclosure"` (it cross-tabs with `release_month` through
`group_by_2`); read one title's state from `detail.aiDisclosure` (`state`,
`observedAt`, `rawCategoryValue`). The text and history behind that flag are
a separate surface — see the subsection below.

Interpretation guardrails (honesty rules, not suggestions):

- **`absent` is an observation, not a verdict.** It means a read of the store
  page found no disclosure block. Steam requires disclosure only in defined
  cases and disclosure text can be edited away, so `absent` must never be
  reported as "this title uses no generative AI".
- **`unconfirmed` is not a finding.** It means not yet successfully observed,
  and it includes titles nobody has checked. Report it as its own bucket with
  its count; never fold it into `absent` and never drop it from a share, or
  the remaining two states become a claim about the whole cohort.
- **The date matters.** `observedAt` is when the read happened, not the
  release date, and the state is the latest observed one. A title can disclose
  today and not have when it shipped.
- **`aiDisclosure: null` on a detail read** means only that the read model
  could not be reached; the response also carries `ai_disclosure_unavailable`.
  Never report it as "not disclosed".
- `cohort_review_categories` and `compare_as_of` refuse this filter outright
  (the underlying rollups have no disclosure predicate). Size disclosure
  cohorts with `market_aggregate` instead.

### Disclosure text and change history

`game_profile` with `ai_disclosure` in `sections` returns what sits behind
that flag: the developer's disclosure text, the store page it was read from,
the first and latest observation dates, and the observed change history. The
section is opt-in, so a call that does not name it performs no extra read,
and it stays in the raw-read weight class: asking for it beside `detail`
leaves the per-appid cost at 1.

Interpretation guardrails (honesty rules, not suggestions):

- **The text is the developer's, never ours.** `disclosureText` is their own
  wording as read from the store page, normalized only for whitespace. Game
  Market Copilot never classifies it, scores it, or infers from it how much AI
  was used. Quote it and attribute it to the developer; never paraphrase it
  into a verdict of your own. It is `null` whenever `state` is not
  `disclosed`.
- **Each event is an observed change, so date it as a window.** The store page
  is read periodically, not continuously, so a change happened SOMEWHERE
  between `previousObservedAt` and `observedAt`. Say "between those two
  reads"; never say it happened on either date.
- **An empty `events` array is not "nothing ever changed".** A title's FIRST
  observation is a baseline and never appears as an event, so an empty array
  means only that no change has been observed between two reads. `events` can
  also be non-empty while `state` is `unconfirmed` — history outlives a later
  read that failed.
- **`unconfirmed` still includes never checked.** This surface has no
  existence check, so an appid never observed comes back `unconfirmed` with no
  events rather than an error. That is a statement about what has been
  observed, never about the title.
- **A `null` section is unavailability.** It carries
  `ai_disclosure_detail_unavailable` and means the read could not be reached.
  Never report it as "not disclosed", and never as not collected.
