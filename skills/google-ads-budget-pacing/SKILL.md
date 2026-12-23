---
name: google-ads-budget-pacing
description: 'Google Ads budget pacing with Ryze AI: compare month-to-date ad spend with your monthly budget, spot overspend or underspend, and get the daily budget you need for the rest of the month. Shows which campaigns are held back by their budget and can change daily budgets after approval. Use when asked "am I on track with my Google Ads budget", "will I overspend this month", "how much should I spend per day" or "set my daily budgets to hit the monthly target". For profit and tracking problems, use google-ads-audit.'
---

# Google Ads budget pacing

The user learns if spend is on track, over or under, and which daily spend brings it back to plan.

## Before you start

- Ask for the monthly spend target and the campaigns it covers. Do not guess.
- For advice on where to add or cut, ask for the target cost per result or target ROAS.
- Dates: from the 1st of the month to yesterday, in the time zone of the account. Leave today out. State the exact dates.
- On the 1st there is no full day yet. Say so and stop.
- This skill reads first. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections`. Several workspaces: call `ryze_list_workspaces`, ask which one, and pass it as `workspace` every time.
2. If Google Ads is not connected, offer a link from `ryze_create_connection_link` (`provider: google_ads`) or files. If a tool says a plan is needed, say so once and offer files.
3. `google_ads_list_accounts`: id, currency, time zone. Several accounts: ask which one. Manager account: call `google_ads_list_manager_clients`, then pass `manager_account_id` with the client's `account_id`.
4. `google_ads_list_campaigns`: status, `daily_budget`, `budget_shared`. For check 7 also `google_ads_list_conversion_actions`.
5. `google_ads_get_performance` with `level: campaign`, three times:
   - month to date;
   - the last 7 full days;
   - only for advice on where to add or cut: 30 full days that end 7 days ago, so late conversions are counted (rule of thumb).

The tool returns one total per date range, not daily rows.

If an answer says `incomplete`, or has as many rows as its `limit`, it was cut. Raise `limit` (up to 1000). Include paused and removed campaigns that spent this month if the target covers them.

**From files.** A campaign export by day with date, campaign, cost and currency, plus current daily budgets. If a date or campaign is missing, ask. Do not count it as zero.

## Checks

1. **Even pace.** Target × full days passed ÷ days in the month. Gap = spend − even pace.
2. **Needed per day.** (Target − spend) ÷ days left, today included. If the target is already spent, the answer is zero.
3. **Recent pace.** Spend of the last 7 days ÷ 7. Early in the month these days reach into last month. Say so.
4. **Projection.** Spend so far + recent pace × days left. It assumes the last 7 days repeat. Within 5% of the target: on track. Above: over. Below: under (rule of thumb).
5. **Budgets against need.** Add up the daily budgets of enabled campaigns in scope and compare with the needed amount. If `budget_shared` is true, several campaigns can show the same budget. Ask which ones share it and count it once.
6. **Held back by budget.** Budget use = spend of the last 7 days ÷ (daily budget × 7). 90% or more: the budget may be the limit. Under 80%: a higher budget alone is unlikely to add spend (rules of thumb). Skip this if the budget changed in those days. Ask.
7. **Where to act.** Skip this if no counted conversion action matches the user's goal.
   - Over: first cut campaigns that miss the target cost or ROAS.
   - Under: raise only campaigns that meet the target and use 90% or more of their budget.
   - With fewer than 10 conversions, say the result is too thin to rank (rule of thumb).
   - Never raise a losing campaign to use up the budget.

Google can spend up to twice the daily budget on one day. Over a month the ceiling is the daily budget × 30.4. One high day is not an error.

## Output

1. Answer in 2 to 3 sentences: on track, over or under, by how much, and the needed daily spend.
2. Table: target, spend, even pace, gap, recent pace, needed per day, projection.
3. Campaign table: spend, daily budget, budget use, cost per conversion, suggested budget.
4. Up to three next steps with amounts.

## Changes

- `google_ads_update_campaign_budget` sets a new daily budget in the account currency. It refuses shared budgets. The user changes those in Google Ads.
- Raise by at most 10% per step (rule of thumb). If the plan needs more, show the steps.
- `google_ads_set_campaign_status` with PAUSED stops a campaign when the target is already spent. Turning it on again starts spending.

Before each change show the account, the campaign, the old budget, the new budget and the possible extra spend: (new − old) × days left. Wait for a clear yes. Then read it back with `google_ads_list_campaigns`.

## Limits

- Even pace ignores weekends, sales and seasons. Use the user's own plan if they have one.
- The projection is arithmetic, not a forecast.
- The server does not return budget change history, impression share lost to budget, or the "Limited by budget" status. Ask for a screenshot.
