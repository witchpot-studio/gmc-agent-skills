# Saved Game Lists

Part of the gmc-analysis skill. The MCP working rules and the hard rules in
SKILL.md apply here unchanged.

## Saved Game Lists (reusable cohort definitions)

A Game List is a workspace-scoped, reusable cohort input — persist a filter
(or an explicit appid set) once instead of re-sending a large inline filter
on every call.

- Manage lists with the MCP tools `list_game_lists` / `get_game_list` /
  `create_game_list` / `update_game_list` / `add_game_list_items` /
  `remove_game_list_item` / `delete_game_list` / `resolve_game_list` /
  `materialize_game_list`. All are scoped to the caller's own workspace. The
  first seven are 0-credit; `resolve_game_list` and `materialize_game_list`
  cost 2 each (see "Query-backed lists" below).
- Two kinds: `manual` (explicit appid membership) and `filter` (a stored
  `GameFilter`, re-evaluated live against current data on every read). The
  `game_list_id` input accepts `filter`-kind lists only; read a manual
  list's membership with `get_game_list`.
- Pass a filter-kind list's `id` as `game_list_id` to `list_games`,
  `market_aggregate`, `cohort_review_categories`, or `cohort_evidence`
  instead of re-sending the inline filter — mutually exclusive with
  `filter` (`INVALID_INPUT` if both or neither are given).
- The response's `game_list.definition_hash` (a SHA-256 over `{kind,
  filter, sort}`) tells you whether the stored definition changed between
  calls — diff hashes across calls instead of re-diffing the filter
  yourself.

### Query-backed lists (structured plus natural language)

A `filter` list's definition may also be the version 2 query envelope:

```json
{"version":2,"mode":"query",
 "structured":{"tags":["cozy"],"reviewsMin":500},
 "semanticQuery":"games about running a shop",
 "semanticMode":"rank"}
```

Read it exactly this way, and say it this way to the user:

- **`structured` decides membership.** Under the default `semanticMode:"rank"`
  the natural-language part only ORDERS results inside that universe; it never
  adds a game the structured conditions exclude. Under `"narrow"` it also
  narrows membership.
- **The total may not be a catalog count.** `meta.resolution.total_kind` says
  which: `exact`, `approximate`, `at_least` (a floor), `lexical_only` (the total
  counts the lexical population while the page is wider), or `clipped`. Anything
  other than `exact` must be reported as approximate. Never restate it as an
  exact number.
- **A `semanticQuery` list needs a resolution before its games can be read.**
  `list_games` / `get_game_list` answer `RESOLUTION_REQUIRED` until
  `resolve_game_list` has run. Resolve costs 2 credits every call, including
  when an existing resolution is reused, and it never changes membership.
- **Do not pass `sort` or `as_of` when reading a `semanticQuery` list or a
  frozen one.** Both are refused with `INVALID_INPUT`: such a list is served in
  its resolved ranking order or its stored order, so a sort you supplied could
  only be ignored. Omit them.
- **If a resolve comes back `CONFLICT`, someone edited the list while it ran.**
  Re-read the list and resolve again; `details.reason` is
  `definition_revision_mismatch`. `NOT_FOUND` or `SNAPSHOT_IS_FROZEN` from a
  resolve means the list was deleted or frozen mid-flight.
- **`materialize_game_list` is not the same operation.** It FREEZES the current
  members, so the list stops following its definition, and the only way back is
  to discard the frozen rows. It costs 2 credits, requires `confirm: true`, and
  must never be called speculatively — if the user only wants the list
  evaluated now, `resolve_game_list` is the non-destructive option.

Sharp edges:

- **A `semanticQuery` list cannot be aggregated.** `market_aggregate` and
  `cohort_review_categories` (and `cohort_evidence`) reject it with
  `SEMANTIC_LIST_UNSUPPORTED_FOR_TOOL`, in `rank` mode as well as `narrow`.
  They could only aggregate the structured half, which is a different population
  from the one the list contains — a wrong number, not a degraded one. Use
  `list_games` with the `game_list_id` to read its games. A **structured-only**
  v2 envelope has no such limit and behaves exactly like a flat filter.
- **Composite (union) lists** work only with `list_games`/`cohort_evidence`;
  `market_aggregate`/`cohort_review_categories` reject them with
  `COMPOSITE_LIST_UNSUPPORTED_FOR_TOOL` (those two are single aggregate
  calls that cannot be bound to an explicit appid population).
- **Manual lists cannot be used as `game_list_id`** — a `kind:"manual"`
  list fails `GAME_LIST_KIND_UNSUPPORTED` there. Read its membership
  directly with `get_game_list`.
- `delete_game_list` is destructive and uses a confirm-by-exact-name
  two-call contract: a call without `confirm` fails `CONFIRMATION_REQUIRED`,
  naming the list; only pass `confirm` set to that exact name after the user
  has explicitly asked to delete it — never guess or pre-fill it
  speculatively.
- `list_game_lists` reports `membership` per row and `get_game_list` adds
  `definition_revision` and `last_resolved_at`. A `membership:"snapshot"` list
  is frozen: it serves stored rows, ignores its definition, and answers
  `SNAPSHOT_IS_FROZEN` if you try to resolve it.
