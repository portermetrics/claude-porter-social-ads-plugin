# Social Ads by Porter Metrics

Find the creatives and audiences that pay off across social networks. Claude compares Meta, TikTok and LinkedIn in depth, reads Pinterest, Snapchat, Reddit and X ads, and prepares campaigns for approval.

## What you can ask

- "Which network brings cheaper leads?"
- "Which creatives are worn out?"
- "Compare Meta and TikTok for the same product."
- "Audit my social ads."
- "Prepare a TikTok version of my best Facebook campaign."
- "Connect my accounts."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `compare-networks` and `creative-fatigue`.
- **Skills:** facebook ads reporting, facebook ads campaign builder, facebook ads campaign editing, facebook ads troubleshooting, facebook ads account audit, tiktok ads reporting, tiktok ads audit, tiktok ads campaign management, linkedin ads reporting, linkedin ads audit, linkedin ads campaign management and social ads comparison, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `ad-creative-test-plan`, `meta-ad-library-scraper`, `meta-ads-dashboard`, `meta-ads-utm-builder`, `meta-ads-video-script-writer`, `ad-landing-page-outline-builder`, `landing-page-hero-section-writer`, `paid-media-brief-writer`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses Meta's official Marketing API, TikTok's official Marketing API and LinkedIn's official Marketing API with the access you grant when you sign in. Pinterest, Snapchat, Reddit and X ads work through the same server. Through it, Claude can:

- **Read** in Facebook Ads, campaigns, ads, audiences, lead forms and performance; in TikTok Ads, campaigns, ad groups, ads, audiences, comments and performance; in LinkedIn Ads, campaign groups, campaigns, creatives and performance.
- **Create** in Facebook Ads, campaigns, ad sets, ads, audiences and lead forms, always paused; in TikTok Ads, campaigns, ad groups, ads, audiences, catalogs and lead tasks; in LinkedIn Ads, campaign groups, campaigns and creatives.
- **Change** in Facebook Ads, budgets, targeting and status, including activating ads, which **spends money**; in TikTok Ads, budgets, targeting, content and status, including turning ads on, which **spends money**; in LinkedIn Ads, budgets, targeting and status, including turning campaigns on, which **spends money**.
- **Delete** in Facebook Ads, campaigns, ad sets, ads and audiences; in TikTok Ads, audiences; in LinkedIn Ads, campaign groups, campaigns and creatives. Deleting cannot be undone.
- **Read and change** the other platforms of this server with the actions Porter has for them, such as creating, editing and deleting campaigns.
- **Send** to Meta the images, videos and customer lists you ask to upload.
- **Send** to TikTok the images, videos and customer files you ask to upload, and the comment replies you approve.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-social-ads --marketplace portermetrics/claude-porter-social-ads-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the accounts you want to use.

Support: support@portermetrics.com
