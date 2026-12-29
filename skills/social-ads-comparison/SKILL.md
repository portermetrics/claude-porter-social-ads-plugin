---
name: social-ads-comparison
description: Compare social ads across Meta, TikTok, LinkedIn, Pinterest, Snapchat, Reddit and X, and find tired creatives. Use for questions about several social ad platforms or a paid social report.
---

# Social Ads: comparison

1. Agree on the networks, the period and the result that counts. One query per network.
2. Check currencies and compute CPM, CTR and cost per result from totals.
3. For creatives, compare each ad with its own first two weeks: frequency up and CTR down is fatigue.
4. A video view is counted differently on each network. Compare cost per result, not cost per view.
5. For Pinterest, Snapchat, Reddit and X, find the field names with `list_fields` and the actions with `list_actions` before using them.

| Figure | Fields |
|---|---|
| Spend | `spend` (Meta, TikTok), `costInLocalCurrency` (LinkedIn) |
| Clicks to the site | `inline_link_clicks` (Meta), `clicks` (TikTok, LinkedIn) |
| Fatigue | `frequency` with `ctr`, by ad and week |

Every `query_data` call names its `connector`. The same account can be listed once per company, with the same data: any connected one works. When one source fails, show the others and say which one is missing.
