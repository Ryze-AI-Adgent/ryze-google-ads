---
name: google-ads-search-terms
description: 'Reviews what people typed before they clicked your Google Search ads. Finds searches that will never buy, protects the ones that convert, spots negatives that block good searches, and lists new keyword ideas. Can add the approved negative keywords. Use when asked "which search terms waste money", "find negative keywords", "clean up my search terms" or "what new keywords should I add". For Performance Max, use google-ads-pmax-review.'
---

# Google Ads search terms

The user gets a short list of negative keywords to add and a list of searches worth keeping.

A search term is what a person typed. A negative keyword stops ads for a search.

## Before you start

- Ask once: what the business sells and does not sell, brand names, competitor names used on purpose, the goal and the target cost per result.
- Dates: 30 full days that end before the usual delay between click and conversion. If the delay is unknown, end 7 days ago (rule of thumb). State the exact dates.
- This skill reads first. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections`. Several workspaces: call `ryze_list_workspaces`, ask which one, and pass it as `workspace` every time.
2. If Google Ads is not connected, offer a link from `ryze_create_connection_link` (`provider: google_ads`) or files. If a tool says a plan is needed, say so once and offer files.
3. `google_ads_list_accounts`. Several accounts: ask which one. Manager account: call `google_ads_list_manager_clients`, then pass `manager_account_id` with the client's `account_id`.
4. `google_ads_list_conversion_actions`, then `google_ads_list_campaigns`: keep channel SEARCH.
5. `google_ads_get_performance` with `level: campaign`, `date_from`, `date_to`.
6. For each enabled Search campaign that spent, with its `campaign_id`: `google_ads_get_search_terms` (same dates, `limit: 1000`), `google_ads_list_keywords` (`limit: 1000`) and `google_ads_list_negative_keywords`.

If an answer says `incomplete`, or has as many rows as its `limit`, it was cut. Use shorter date ranges and add them up. Missing rows are not zero.

**From files.** The search terms report with term, campaign, ad group, clicks, cost and conversions. Add the keywords and negatives tables to check conflicts.

## Checks

First add up each term per campaign, because one term can run in several ad groups. If no counted conversion action matches the goal, zero conversions prove nothing. Then judge by intent only and skip checks 6 and 7.

1. **Coverage.** Spend on visible terms ÷ spend of the same campaigns. Google hides rare searches, so the rest stays unknown.
2. **Protect.** Never suggest a negative for a term that has any conversion in the campaign, contains the brand, names something the business sells, or equals an enabled keyword in the campaign.
3. **Conflicts.** Compare existing negatives with keywords and converting terms. Report every negative that blocks one of them at the top. How negatives match:
   - EXACT blocks only that search;
   - PHRASE blocks any search with those words together, in that order;
   - BROAD blocks searches with all the words in any order;
   - none of them covers close variants, so "job" does not block "jobs".
4. **Negative candidates.** The intent is clearly outside what the business sells, it has spend and zero conversions, and no existing negative covers it. Suggest EXACT. Mark it high priority if spend is at least half the target cost per result (rule of thumb). Words like "free", "jobs" or "near me" are junk only if the business does not offer that.
5. **Themes.** Group junk terms by the word they share. A PHRASE negative on that word is a separate decision. Show every visible term and keyword it would also block.
6. **Relevant terms without conversions.** Expected conversions = spend ÷ target cost per result. No target: use spend ÷ conversions of campaigns with the same goal. Under 1: say nothing. 1 to under 3: review. 3 or more: check the keyword, ad and landing page (rules of thumb). This is never a reason for a negative.
7. **Keyword ideas.** Terms with 2 or more conversions at or below the target cost that are not keywords yet (rule of thumb). With 1 conversion: watch.

## Output

1. Verdict in 2 to 3 sentences: dates, coverage, number of negatives, their past spend, any conflict.
2. Negatives table: campaign, term, match type, spend, clicks, reason, priority.
3. Second table: conflicts, terms to review and keyword ideas.
4. Up to three next steps.

Past spend is not a promised saving. The budget may move to other searches.

## Changes

This skill can add negatives with `google_ads_add_negative_keywords` (`campaign_id`, and `keywords` with `text` and `match_type`).

- A negative added here covers the **whole campaign**, not one ad group. Repeat check 2 for the full campaign before offering it.
- Show the account, campaign, each term, its match type, and what else it could block. Adding a negative costs nothing, but it can stop good traffic.
- Go one campaign at a time. Wait for a clear yes to that exact list.
- Then call `google_ads_list_negative_keywords` for the campaign and confirm each term is there.

New keywords and the removal of old negatives stay with the user in Google Ads.

## Limits

- The server lists campaign negatives only. It does not return negatives on ad groups, shared lists or the account. Ask for an export or write "not checked".
- Search terms can contain personal details. Leave those out of the report.
