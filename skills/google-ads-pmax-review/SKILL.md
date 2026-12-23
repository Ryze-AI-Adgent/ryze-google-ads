---
name: google-ads-pmax-review
description: 'Reviews running Google Ads Performance Max campaigns: tracking, profit against break-even, missing or weak assets in each asset group, and what to check about brand searches, channels and landing pages. Use when asked "is my Performance Max working", "review my PMax campaign", "why is my ad strength poor" or "which asset groups should I fix". For normal Search campaigns, use google-ads-search-terms. For the whole account, use google-ads-audit.'
---

# Performance Max review

The user learns whether each Performance Max campaign pays for itself, and which asset groups need work.

An asset group is a set of texts, images and videos that Google combines into ads.

## Before you start

- Ask once: the main goal, the contribution margin or a target ROAS or cost per result, the brand name, and the usual delay between click and conversion.
- Contribution margin is the share of revenue left after product, shipping, payment fees and returns.
- Dates: 30 full days that end before that delay. If it is unknown, end 7 days ago (rule of thumb). State the exact dates.
- This skill reads first. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections`. Several workspaces: call `ryze_list_workspaces`, ask which one, and pass it as `workspace` every time.
2. If Google Ads is not connected, offer a link from `ryze_create_connection_link` (`provider: google_ads`) or files. If a tool says a plan is needed, say so once and offer files.
3. `google_ads_list_accounts`. Several accounts: ask which one. Manager account: call `google_ads_list_manager_clients`, then pass `manager_account_id` with the client's `account_id`.
4. `google_ads_list_campaigns`: keep channel PERFORMANCE_MAX. Note the budget and the bidding strategy.
5. `google_ads_get_performance` with `level: campaign`, `date_from`, `date_to`.
6. `google_ads_list_conversion_actions`.
7. `google_ads_list_asset_groups` for each campaign: status, `primary_status`, `ad_strength`, `final_urls`.
8. `google_ads_list_asset_group_assets` for each enabled group.

If an answer says `incomplete`, or has as many rows as its `limit`, it was cut. Ask again by campaign. Missing rows are not zero.

**From files.** The campaigns table and the asset groups table with cost, conversions, conversion value and ad strength. Optional: search categories, channel report, landing pages, and a screenshot of the campaign settings.

The server does not return spend or conversions per asset group. To compare groups by results, ask for the asset groups table.

## Checks

1. **Tracking first.** Read the counted conversion actions. If a shop counts page views, carts or sign-ups, conversions may not be sales. Two counted purchase actions may mean double counting. If so, skip check 2.
2. **Profit.** ROAS = conversion value ÷ spend. Break-even ROAS = 1 ÷ contribution margin. Contribution = conversion value × margin − spend. Below zero with 10 or more conversions: loss-making. With fewer: review (rule of thumb). For leads, compare the cost per lead with the target. A campaign can meet its own target ROAS and still lose money.
3. **Serving.** In enabled campaigns, list enabled groups whose `primary_status` is not ELIGIBLE. Quote the status and do not guess the reason.
4. **Missing assets.** For each group, count assets by `field_type`. Report types with none: HEADLINE, LONG_HEADLINE, DESCRIPTION, MARKETING_IMAGE, SQUARE_MARKETING_IMAGE, PORTRAIT_MARKETING_IMAGE, LOGO, YOUTUBE_VIDEO. The business name and logo may be set on the campaign instead, so ask first.
5. **Ad strength.** POOR or AVERAGE on an enabled group: improve the assets. It is Google's rating of the assets, not a reason to pause.
6. **Fit.** Read the texts next to `final_urls`. Flag texts that do not match the page, and groups that share the same page and nearly the same texts.
7. **Groups by results (file only).** Expected results = spend ÷ target cost per result. For groups with zero conversions: under 1, say nothing; 1 to under 3, review; 3 or more, pause candidate (rules of thumb). Group spend is part of campaign spend.
8. **Brand, channels, landing pages (file only).** Brand share = conversions of brand categories ÷ all conversions. A high share is a question to test with a brand exclusion, not proof of loss. The channel split is information, not a verdict. If final URL expansion is on without exclusions, look at the pages it used.

## Output

1. Verdict in 2 to 3 sentences: dates, spend, ROAS against break-even, the biggest issue.
2. Asset group table: group, status, ad strength, missing assets, text or page problem, next step.
3. Up to three next steps with amounts where known.
4. Not checked, and which file would settle it.

## Changes

This skill can change two things, both on the campaign:

- on or off with `google_ads_set_campaign_status`. Turning a campaign on starts spending;
- the daily budget with `google_ads_update_campaign_budget`. Raise only a campaign that earns money in check 2, by at most 10% per step (rule of thumb). Shared budgets are refused.

Show the account, the campaign, the old value, the new value and the possible extra spend per day. Wait for a clear yes. Then read it back with `google_ads_list_campaigns`.

Texts, images, asset group status, targets, brand exclusions and URL settings stay with the user in Google Ads. You may draft new texts: 30 characters for a headline, 90 for a long headline or description.

## Limits

- The server does not return Performance Max search categories, channels, products, landing pages, targets or learning status.
- After a change, wait about 2 weeks plus the conversion delay before you judge it (rule of thumb).
