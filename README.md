# YouTube Analytics by Porter Metrics

The analyst for your YouTube channel. Claude studies retention, traffic sources and audience, and gives you topics backed by your own data.

## What you can ask

- "Where do people stop watching my videos?"
- "Which traffic source grew this quarter?"
- "Compare my Shorts with my long videos."
- "Who watches my channel, and from where?"
- "Give me five topics based on what already worked."
- "Connect my YouTube channel."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `retention` and `topic-ideas`.
- **Skills:** youtube analytics reporting and youtube analytics audit, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `youtube-script-writer`, `youtube-transcript-scraper`.
- **Agents:** an analyst. It does not change anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official YouTube APIs with the access you grant when you sign in. Through it, Claude can:

- **Read** the channel, videos, playlists, comments and analytics.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

This plugin is made for analysis and its skills only read your channel. The same server can also upload, edit and delete videos and answer comments if you ask Claude for it.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-youtube-analytics --marketplace portermetrics/claude-porter-youtube-analytics-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the YouTube channel you want to use.

Support: support@portermetrics.com
