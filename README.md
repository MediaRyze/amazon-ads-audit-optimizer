# Amazon Ads Audit & Optimizer

Check your Amazon advertising and get a short list of what to work on first. Your AI assistant reads your reports, finds spend without orders, sorts search terms, works out a target ACOS from your costs, suggests bid changes in small steps, plans campaigns and checks whether a product page is ready for paid clicks. Every answer names the dates, shows the calculation and says what was not checked.

ACOS is ad spend divided by the sales credited to ads. The skills explain it, and ask for your own target instead of using a market average.

This plugin is independent of Amazon. Amazon does not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Choose where the data comes from:
   - **Live data:** in the settings of your AI app, add an MCP connector that can read Amazon Ads. If it also reads your listings, stock and Business Reports, the listing check gets more complete.
   - **Files:** export the reports from the Amazon Ads console (Measurement and Reporting, Reporting) and Seller Central and add them to the chat. No connector is needed.
3. Ask one of the questions below. If something is missing, the skill says what to connect or export.

New to this? Begin with the target ACOS. The checkup and the bid review say more when they know it.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Audit my Amazon ads and show what to fix first."
- "Which search terms should I move to exact, and which should I exclude?"
- "My product sells for 30, costs 7 and Amazon takes 9.50. What should my target ACOS be?"
- "Which bids should I lower this month?"
- "How should I structure campaigns for my new product with 30 a day?"
- "Is this listing ready for ads?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `amazon-ads-account-checkup` | "Check my Amazon PPC account" | Problems in order, with the spend behind each one |
| `amazon-ads-search-term-harvest` | "Harvest my search terms" | Terms to add as exact and terms to exclude |
| `amazon-ads-target-acos` | "Calculate my break-even ACOS" | Break-even, target and the calculation |
| `amazon-ads-bid-review` | "Review my bids" | Old and new bids with a reason, and what to leave alone |
| `amazon-ads-campaign-structure` | "Set up campaigns for this product" | A plan with names, jobs, targets, bids and budgets |
| `amazon-ads-listing-check` | "Check my product page" | Ready or fix first, with what to change |

## What data each skill uses

| Data | Used for |
|---|---|
| Amazon Ads reports: campaigns, placements, targets, search terms, products | `amazon-ads-account-checkup`, `amazon-ads-search-term-harvest` and `amazon-ads-bid-review` |
| Current bids, keywords and negatives | `amazon-ads-search-term-harvest` and `amazon-ads-bid-review` |
| Price, costs and fees that you give | `amazon-ads-target-acos` |
| Products, budget and expected searches that you give | `amazon-ads-campaign-structure` |
| Product page, stock, reviews and Business Reports | `amazon-ads-listing-check` |

Before you add a file, remove customer names, addresses and other contact data. No skill needs them.

## Stay in control

The plugin contains only text instructions. It has no connector, scripts or hooks of its own. What the assistant can read or change depends on the connector you add.

The skills tell the assistant to read first. Three of them can change something, and only if your connector supports it: `amazon-ads-search-term-harvest` adds keywords and negatives, `amazon-ads-bid-review` changes bids, and `amazon-ads-campaign-structure` creates campaigns. Pausing, renaming or changing a placement adjustment is asked separately. They show old and new values, wait for your yes, save one item at a time and read it back. That is an instruction, not a technical lock, so check the permissions of your connector.

## What it cannot do

- It does not run by itself, watch your account or change bids overnight.
- It does not forecast sales, savings or ad positions.
- It does not edit product pages. You get text to paste.
- It does not cover Amazon DSP campaigns.

## If something does not work

- **The assistant says there is no data:** check that your connector is signed in and can see the right account and country, or add an export.
- **Recent days look bad:** Amazon can credit an order to an ad days after the click. The skills leave out the newest days for this reason.
- **Many rows say "too little data":** that is a normal result for a small account. Use longer dates or wait.
- **A change cannot be saved:** your connector may only read. Enter the values by hand in the ads console.

## Privacy and support

The plugin collects nothing and stores nothing. See [PRIVACY.md](PRIVACY.md). For questions and problems, open an issue in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
