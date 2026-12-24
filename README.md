# Google Ads by Ryze AI

Find out where your Google Ads money goes and what to fix first. Your AI assistant reads your campaigns, keywords, searches and budgets, checks the conversion setup first, and gives you a short list of problems with the spend behind each one. If you approve a change, such as a negative keyword or a new daily budget, the assistant can make it for you and read the new value back.

Ryze AI is independent of Google. Google does not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my Google Ads and show the three biggest problems."
- "Which searches waste money, and which negative keywords should I add?"
- "Am I on track with my monthly budget of 5,000 USD?"
- "Is my Performance Max campaign making money, and which asset groups need work?"
- "Should this campaign use target CPA, and what target should I start with?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `google-ads-audit` | "Audit my Google Ads" | Problems ranked by spend, from tracking to Google recommendations |
| `google-ads-search-terms` | "Clean up my search terms" | Negative keywords to add, conflicts and new keyword ideas |
| `google-ads-budget-pacing` | "Will I overspend this month?" | Spend against plan, the daily spend you need, and budget suggestions |
| `google-ads-pmax-review` | "Review my Performance Max" | Profit against break-even, missing assets and weak asset groups |
| `google-ads-bidding-check` | "Is my bidding set up right?" | One verdict per campaign and small tests with exact numbers |

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and a Google Ads account connected in Ryze AI.
- **For files:** exports from Google Ads, such as the campaigns, keywords, search terms or asset groups table. No Ryze AI account is needed.

Some numbers are not available live: Quality Score, impression share, bid targets, learning status and results per asset group. For those, the assistant asks for an export or a screenshot.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
