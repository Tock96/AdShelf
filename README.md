<p align="center">
  <img src="docs/adshelf.png" width="96" height="96" alt="AdShelf">
</p>

# AdShelf

**Build a personal collection of ads on your Mac.** Search the Meta Ad Library, save ads and advertisers, and keep creative references alongside your notes.

**1.10** · macOS 14 or later · Apple Silicon · English and Russian · Freeware

[Download for Mac](https://github.com/Tock96/AdShelf/releases/latest) · [По-русски](README.ru.md) · [License](LICENSE)

## Install

1. In [Releases](https://github.com/Tock96/AdShelf/releases), download **AdShelf-1.10-macOS-arm64.zip** under **Assets**. GitHub’s automatic source archives contain documentation only.
2. Unzip the download. Move **AdShelf.app** to Applications. To update, quit the previous version before replacing the app.
3. Open AdShelf. It uses Russian if Russian is your first preferred language in macOS. Otherwise it uses English. Restart the app after changing your preference. Ads, notes and saved queries keep their original text.

Version 1.10 is signed locally and has not been notarized by Apple. macOS may block launch. Only use a download you trust. The app requires no Docker installation, server or API key. Google Chrome is optional for previews that require Facebook sign-in.

## Your first search

1. Open **Ad search**, choose a country and enter a keyword, advertiser or Facebook Page ID. Click **Search Meta** and scroll for more results.
2. Open a card to see the copy, destination, start date and any available placement or impression data. Click **▶** to download and play the selected video. Until then, AdShelf requests an available thumbnail.
3. Bookmark ads under **Favorites** and star pages under **Advertisers**. Use the **Note** tab to record what caught your attention.
4. Find the ad later under **All ads** by searching your notes, text, a domain or an ad ID. Export a filtered selection as CSV.

## What to know

- **Preview** shows sample layouts for Feed, Stories and Reels. A mockup does not establish where an ad ran. Result positions are relative to the loaded results and do not measure views.
- **Saved searches** can refresh manually or every 1, 3, 6, 12 or 24 hours. Scheduled checks load one batch per query while the app is open and the Mac is awake.
- **Settings → Clear downloads** removes videos only or all downloaded ad media outside Favorites. Ad records and notes stay in the archive. To protect a creative, bookmark the ad itself. Starring its advertiser alone is insufficient. Cleanup includes current and previous media folders and bypasses the Trash. Expired or removed ads may no longer be downloadable.

## Privacy and access

AdShelf stores its archive on your Mac. Searches and downloads contact Meta and relevant media services. Results depend on the website, account access and service limits. **Settings → Sign in to Facebook** opens a separate Chrome profile for previews that require verification. Turning off automatic updates leaves this profile on disk.

Keep the data directory at ~/Library/Application Support/AdShelf/ private. CSV exports can include your notes, queries and destination URLs. For bug reports, share only the relevant app and macOS versions, steps and a public ad ID when useful.

AdShelf is independent of Meta. Use automated collection only with the required permission. See [Meta’s guidance](https://about.fb.com/news/2021/04/how-we-combat-scraping/). Creatives and trademarks belong to their respective owners.

## Sharing

AdShelf is free to use for personal and internal professional work. Share the official link or the complete, unmodified release archive for free. Modification, resale and paid distribution require written permission. The source code is private.

[License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.txt) · Inspired by [Meta Ads Competitor Tracker](https://github.com/kalilfagundes/meta-ads-competitor-tracker)
