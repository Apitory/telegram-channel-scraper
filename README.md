# How to scrape Telegram channel history without a login

You need posts from public Telegram channels — for media monitoring, research, or a content dataset — including the channel's history, not just the latest screenful. And you do not want to hand a tool your Telegram account or session strings to get them. This guide shows the routes, where they grind, and the no-login route.

## The usual routes, and their friction

- **Telegram's own API (MTProto / Telethon-style tools)** reads everything, but it works through a personal account: your phone number, your session, your account's rate limits and ban risk — for what is often public data.
- **Many scrapers return a blank dataset with no explanation** when a channel cannot be served — it is the most common complaint about Telegram scrapers. You cannot tell whether the channel was empty, private, misspelled, or simply not readable, and you may still have paid for the run.

## The Actor way

The [Telegram Channel Scraper](https://apify.com/apitory/telegram-channel-scraper) on Apify works through Telegram's **no-login web preview** — no account, no session strings, no proxy setup. It paginates each channel **backwards through its full history**: from the newest post to post 1, or to your cap or date window. The cap is applied *after* counting, and the run summary reports **posts available vs posts returned** for every channel — no silent truncation.

If a channel cannot be served — web preview disabled, private, or the name does not resolve — the dataset contains an explicit status item saying which and why, and **status items are never charged**. You pay only for posts actually delivered.

Quickstart input (Console or Apify API, same JSON):

```json
{
  "channels": ["telegram"],
  "maxPostsPerChannel": 100
}
```

That pulls the 100 newest posts from the official Telegram channel. Set `maxPostsPerChannel` to `0` for a channel's full history, and use `sinceDate` / `untilDate` for a date window. Per post you get the channel username, title, and subscriber count, plus post ID, URL, ISO date, plain and HTML text, views as displayed at pull time, and media type (photo / video / document / poll / none — type only, media files are not downloaded; for polls, the text holds the question).

## Sample output

Real records from live runs — both are in [`sample-output.json`](sample-output.json). A delivered post (text trimmed, as in the listing):

```json
{
  "itemType": "post",
  "channelUsername": "tproger",
  "postId": 15047,
  "postUrl": "https://t.me/tproger/15047",
  "dateISO": "2026-11-25T10:09:10+00:00",
  "mediaType": "photo",
  "views": 3390
}
```

And an unservable channel, returned as a named status item instead of an empty dataset:

```json
{
  "itemType": "channel_status",
  "channelUsername": "BotFather",
  "status": "not_found",
  "detail": "No public channel preview exists for this name (not found, a user/bot, or private)."
}
```

Before publishing, the Actor was tested on Apify's own infrastructure against 5 public channels of very different sizes: 500 posts delivered, 0 failed requests, 0 unexpected empty pages. A full-history run on the official Telegram channel returned exactly 430 posts (post IDs 1–460), with the walk verified to post 1.

## What people use it for

- **Channel research and media monitoring** — what public channels in your niche are posting, and how their posts perform, without a Telegram account.
- **Content and trend datasets** — a dated archive of posts (text, views, media type) for analysis, reporting, or ML training data.
- **Competitor and community tracking** — scheduled runs, diffed, to see new posts and view counts over time.
- **Backfill before you subscribe** — a channel's full history first, then small capped runs to keep up.

## Pricing

Pay per event: **$0.00005 per run start + $0.0015 per delivered post** ($1.50 per 1,000 posts). Channel status items are free, and there is no charge for posts that were counted but cut by your cap or date window.

## Run it

**[Telegram Channel Scraper — Apify Store](https://apify.com/apitory/telegram-channel-scraper)**

Known limits, stated honestly in the listing: public, preview-enabled channels only — a channel that has disabled its web preview cannot be read without a Telegram account, and that is a Telegram platform limit that applies to every no-login scraper (such channels come back as `status: "preview_disabled"`, free of charge). Deleted posts are unrecoverable, and post IDs have gaps where posts were deleted — a gap is not a missed post. Forward counts are not displayed by the web preview, so `forwards` is reported as `null`, never invented. Support: support@apitory.com.

---

## More from Apitory

Same family, different cut:

- [Telegram News Monitor](https://github.com/Apitory/telegram-news-monitor) — run it on Apify: https://apify.com/apitory/telegram-news-monitor

- [Telegram Crypto Channel Scraper](https://github.com/Apitory/telegram-crypto-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-crypto-channel-scraper

- [Bluesky Scraper — Profiles, Posts, Followers & Search](https://github.com/Apitory/bluesky-data-api) — run it on Apify: https://apify.com/apitory/bluesky-data-api
- [Bluesky Lists Export — Members & Starter Packs](https://github.com/Apitory/bluesky-lists-export) — run it on Apify: https://apify.com/apitory/bluesky-lists-export
- [Bluesky Engagement Export — Likes & Reposts](https://github.com/Apitory/bluesky-engagement-export) — run it on Apify: https://apify.com/apitory/bluesky-engagement-export

- [Substack Posts Scraper — Export Any Publication's Posts](https://github.com/Apitory/substack-posts-scraper) — run it on Apify: https://apify.com/apitory/substack-posts-scraper

- [Substack Leaderboard Export — Top Publications by Category](https://github.com/Apitory/substack-leaderboard-export) — run it on Apify: https://apify.com/apitory/substack-leaderboard-export

- [Telegram Tech Channel Scraper — Tech & AI News](https://github.com/Apitory/telegram-tech-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-tech-channel-scraper

- [Telegram Finance Channel Scraper — Markets & Investing News](https://github.com/Apitory/telegram-finance-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-finance-channel-scraper

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
