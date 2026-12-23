---
name: google-ads-bidding-check
description: 'Checks whether each Google Ads campaign has a bid strategy that fits its data: enough conversions, the right goal, a target the business can afford, and keyword bids that make sense on manual bidding. Suggests small tests with exact numbers. Use when asked "is my Smart Bidding set up right", "should I switch to target CPA", "what target ROAS should I set" or "are my keyword bids too high". For the whole account, use google-ads-audit.'
---

# Google Ads bidding check

The user gets one verdict per campaign: the bidding fits, test a change, or there is too little data.

With automated strategies Google sets each bid. With manual bidding you set the maximum price per click.

## Before you start

- Ask once: the result that pays, the contribution margin or a target cost per result, the usual delay between click and conversion, and recent changes to targets, budgets or strategies.
- Contribution margin: revenue share left after product, shipping, fees and returns.
- Dates: 30 full days that end before that delay. If it is unknown, end 7 days ago (rule of thumb). State the exact dates.
- This skill reads first. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections`. Several workspaces: call `ryze_list_workspaces`, ask which one, and pass it as `workspace`.
2. If Google Ads is not connected, offer a link from `ryze_create_connection_link` (`provider: google_ads`) or files. If a tool says a plan is needed, say so once and offer files.
3. `google_ads_list_accounts`. Several accounts: ask which one. Manager account: call `google_ads_list_manager_clients`, then pass `manager_account_id` with the client's `account_id`.
4. `google_ads_list_conversion_actions`.
5. `google_ads_list_campaigns`: `bidding_strategy` and `daily_budget`.
6. `google_ads_get_performance` with `level: campaign`, `date_from`, `date_to`.
7. For campaigns with MANUAL_CPC only: `google_ads_list_keywords`, `google_ads_list_ad_groups` and performance with `level: keyword`, each with `campaign_id`.

The server returns the strategy type, but not the target or the status (Learning, Limited by budget). Ask for a screenshot of the campaigns table with both columns. Maximize conversions can have a target too.

If an answer says `incomplete`, or has as many rows as its `limit`, it was cut. Ask again by campaign. Missing rows are not zero.

**From files.** The campaigns table with bid strategy type, target, status, budget, cost, conversions and value.

## Checks

1. **Goal.** If counted conversion actions mix sales with page views, carts or sign-ups, automated bidding may chase the cheap ones. Fix this first.
2. **Enough data.** Conversions in 30 days, all rules of thumb:
   - under 15: too few for a strategy that aims at conversions;
   - 15 to 29: enough without a target, thin with one;
   - 30 or more: enough for a target.
3. **Too early.** Learning, or a strategy, target or launch change in the last 2 weeks: no verdict and no new change (rule of thumb). Status unknown: say so.
4. **Target against break-even.** ROAS = conversion value ÷ spend. Break-even ROAS = 1 ÷ margin. Break-even cost per sale = average order value × margin. A target ROAS below break-even, or a target cost above it, asks Google for sales that lose money.
5. **Strategy fit.** Maximize conversions treats a small order like a large one. If order values differ a lot and there is enough data, test a strategy that aims at conversion value. Manual bidding with 15 or more conversions: test an automated strategy. If the campaign loses money, check keywords and the offer first.
6. **Starting target.** With 30 or more conversions, start from what the campaign achieves: target cost = real cost per conversion × 1.0 to 1.1, or target ROAS = real ROAS ÷ 1.0 to 1.1 (rule of thumb). Never past break-even.
7. **Manual keyword bids.** Only for keywords with 10 or more conversions (rule of thumb). Affordable price per click = target cost per result × conversions ÷ clicks. Real price above it: suggest a lower bid. Well below it: a raise of at most 10% is possible. A `cpc_bid` of 0 means the keyword uses the bid of its ad group. If one keyword id sits in several ad groups, suggest no bid, because results cannot be split.
8. **Budget limit.** The status says so, or spend is 90% or more of daily budget × days (rule of thumb). Raise by at most 10%, and only if the campaign earns money.

## Output

1. Verdict in 2 to 3 sentences: dates, fit, biggest problem.
2. Table: campaign, strategy, conversions, target, real result, break-even, verdict.
3. Up to three tests with exact numbers. One change per campaign at a time, then wait about 2 weeks plus the conversion delay (rule of thumb).
4. Not checked.

## Changes

This skill can change:

- a keyword bid with `google_ads_update_keyword_bid`, only on MANUAL_CPC. The tool does not return the old bid, so note it first;
- a daily budget with `google_ads_update_campaign_budget`, only as in check 8. Shared budgets are refused.

Show the account, the object, the old value, the new value and the possible extra cost. Wait for a clear yes. Then read it back with `google_ads_list_keywords` or `google_ads_list_campaigns`.

The user changes strategies, targets and goals in Google Ads. Name the exact setting.

## Limits

- Conversions are not split by action. Mixed goals need an export.
- Shared (portfolio) strategies learn from all their campaigns. The server does not show them, so ask.
