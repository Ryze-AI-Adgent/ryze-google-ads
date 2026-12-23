---
name: google-ads-audit
description: 'Audits a whole Google Ads account from live data or exports. Checks conversion tracking first, then spend without results, profit, bidding, ads and Google recommendations, and ranks the problems by the money they touch. Use when asked "audit my Google Ads", "where am I wasting money in Google Ads", "why did my cost per conversion go up" or "should I apply these Google recommendations". For one topic in depth, use google-ads-search-terms, google-ads-budget-pacing, google-ads-pmax-review or google-ads-bidding-check.'
---

# Google Ads audit

The user gets a ranked list of problems, the spend behind each one, and up to three next steps.

## Before you start

- Ask once for the result that pays (purchase, lead, call), a target cost per result or the contribution margin, and the usual delay between click and conversion.
- Contribution margin is the share of revenue left after product, shipping, payment fees and returns.
- Dates: 30 full days that end before the conversion delay. If the delay is unknown, end 7 days ago (rule of thumb). State the exact dates.
- This skill reads first. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections`. Several workspaces: call `ryze_list_workspaces`, ask which one, and pass it as `workspace`.
2. If Google Ads is not connected, offer a link from `ryze_create_connection_link` (`provider: google_ads`) or files. If a tool says a plan is needed, say so once and offer files.
3. `google_ads_list_accounts`: id, currency, time zone. Several accounts: ask which one. Manager account: call `google_ads_list_manager_clients`, then pass `manager_account_id` with the client's `account_id`.
4. `google_ads_list_conversion_actions` and `google_ads_list_campaigns`.
5. `google_ads_get_performance` with `level: campaign`, `date_from`, `date_to`. Repeat for the 30 days before.
6. For each Search campaign among the top spenders, with its `campaign_id`: performance with `level: keyword` and `level: ad_group`, then `google_ads_list_keywords`, `google_ads_list_ad_groups` and `google_ads_list_ads`.
7. `google_ads_list_recommendations`.

A list was cut if it says `incomplete` or `truncated`, or is as long as its `limit` (default 200, maximum 1000). Ask again by campaign. Missing rows are not zero.

**From files.** The campaigns table with type, status, bid strategy, budget, cost, clicks, conversions and conversion value. Keywords and conversions by action help.

## Checks

1. **Tracking first.**
   - No enabled action for the result that pays counts toward bidding: give no verdicts on results, only on spend.
   - Two counted actions look like the same event: possible double counting.
   - Page views or carts are counted: cheap conversions may not be sales.
2. **Spend without results.** Target cost per result = the user's target. If there is none, use average order value × contribution margin. If that is unknown, use total spend ÷ conversions of campaigns with the same goal, and call it a yardstick. Expected results = spend ÷ target cost. For rows with zero conversions (rules of thumb):
   - under 1 expected: say nothing;
   - 1 to under 3: review;
   - 3 or more: pause candidate. Chance alone gives zero about 5% of the time here.

   Check campaigns first, then keywords inside them. Match keyword rows to `google_ads_list_keywords` by id. If one id sits in several ad groups, say that the numbers cannot be split.
3. **Profit.** Needs conversion value and margin. ROAS = conversion value ÷ spend. Break-even ROAS = 1 ÷ margin. Contribution = conversion value × margin − spend. Below zero with 10 or more conversions: loss-making. With fewer: review (rule of thumb). Judge lead campaigns by cost per lead, not ROAS.
4. **What changed.** Cost per conversion = cost per click ÷ conversion rate. Say which of the two moved between the periods. Call causes possible.
5. **Bidding.** A strategy that aims at conversions with fewer than 15 conversions in 30 days has little to learn from (rule of thumb).
6. **Ads.** List enabled Search ad groups that spend but have no enabled ad of type RESPONSIVE_SEARCH_AD.
7. **Recommendations.** Agree or disagree with each type and give a reason from checks 1 to 5. Disagree with more budget or broader matching on loss-making campaigns.

## Output

1. Verdict in 2 to 3 sentences: dates, spend, whether tracking can be trusted, the biggest problem.
2. Table sorted by spend: where, problem, spend, evidence, verdict.
3. Up to three next steps with amounts.
4. Not checked, and what would settle it.

Keyword spend is part of campaign spend. Never add them. Past spend is not a promised saving.

## Changes

Offer only what the checks support, one at a time. Read the ads and landing page before you suggest a pause.

- pause a campaign, ad group, ad or keyword: `google_ads_set_campaign_status`, `google_ads_set_ad_group_status`, `google_ads_set_ad_status`, `google_ads_set_keyword_status`. Turning one on again starts spending;
- change a daily budget: `google_ads_update_campaign_budget`. Raise only profitable campaigns, by at most 10% (rule of thumb);
- `google_ads_apply_recommendations` can overwrite budgets, bids and ads. If the list does not show the new values, have the user read them in Google Ads first;
- `google_ads_dismiss_recommendations` cannot be undone.

Before each change show the account, the object, the old value, the new value and the possible cost. Wait for a clear yes. Then read it back with the matching list tool.

## Limits

- The server does not return Quality Score, impression share, ad strength of search ads, bid targets, learning status, change history, or conversions split by action. Ask for an export or write "not checked".
- This data cannot prove tracking works. Compare with real orders or leads.
