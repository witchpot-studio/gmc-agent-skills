# Credit etiquette

MCP calls spend the workspace's monthly credit allowance. As of 2026-07:
Starter 2,500 credits/month, Pro 7,000; the counter resets at 00:00 UTC on
the first of each month. The Free plan has its own MCP allowance of 200
credits a month, counted separately from Copilot credits, with no daily cap.
Each tool's description states its cost, and each result's
`_meta["gamemarketcopilot.com/usage"]` gives the call's cost and the credits
left. `credit_balance` (free) gives the plan, the monthly limit, the credits
used and left, and the next reset. Credits are charged when a call is
accepted, so a call that later finds an unknown appid still costs — validate
appids with `resolve` before batch fan-outs. Input that fails validation is
refused before any charge. Treat these numbers as indicative; the response
metadata is the source of truth. Current published plan limits live on the
pricing page at https://gamemarketcopilot.com/plans, and
https://docs.gamemarketcopilot.com/plans explains how credits work.

## Rules

1. **Read before you spend.** Check the credits left (`credit_balance`, or
   `_meta["gamemarketcopilot.com/usage"]` on the last result) at the start
   of a session and after each fan-out.
2. **Estimate fan-out cost first.** Typical costs: `market_aggregate` 10 per
   call (2 for count only with no `group_by`), `list_games` 1 per page,
   `coverage_check` 1, `game_profile` 1 per title (5 with an analysis
   section or `success_report`), `cohort_evidence` 2 + 5 per sampled game,
   `cohort_review_categories` 10. A 114-game sweep with the reviews section
   costs about 570 credits plus the pages. Compare against the credits left
   and keep at least ~20% headroom for drill-downs and retries.
3. **Shrink the cohort before shrinking the question.** Filter to
   researched titles (`coverage`) and tighten filters so credits are not
   spent on titles that would be skipped anyway.
4. **On `QUOTA_EXCEEDED`**: stop fanning out, tell the user the reset date
   from the message, and say how much of the analysis completed. If the
   message says the call needs more credits than remain, the call was not
   run and a smaller request may still fit.
5. **Prefer server aggregates** (`market_aggregate`) over row paging — they
   answer sizing questions in one call.
