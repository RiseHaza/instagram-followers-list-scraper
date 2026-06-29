[Instagram Followers List Scraper](https://apify.com/coderx/instagram-followers-list-scraper?fpr=data)

# Instagram Followers Scraper

> 🚀 **NEW RELEASE:** We now support a **No-Cookie version** (easier + faster setup) 👉 [Try it here](https://apify.com/coderx/instagram-followers-following-scraper-no-cookies-login)

## 📌 Overview

The Instagram Followers Scraper is a powerful tool designed to extract follower data from any public Instagram account. Simply provide a username, set the desired follower limit, and provide your session cookies for authenticated scraping.

## 🚀 Features

- Scrapes follower data from public Instagram profiles.
- Supports limiting the number of followers to scrape.
- Handles pagination to scrape large follower bases.
- Extracts detailed follower information such as username, full name, profile pic, and verification status.
- Optimized for performance and reliable scraping.

## 🔧 How It Works

1. Provide the target Instagram username whose followers you want to scrape.
2. Set the maximum number of followers to scrape (`max_limit`).
3. Add your Instagram session cookies for authentication.
4. The scraper fetches follower data including usernames, profile pictures, full names, and more.
5. The results are returned as structured data for easy use.

## 📥 Input Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `cookies` | JSON | Instagram session cookies (see guide below) |
| `username` | String | Instagram username whose followers you want to scrape |
| `max_limit` | Integer | Maximum number of followers to scrape |

## 📤 Output Data

The scraper returns structured JSON data containing:

- `id` – Follower's unique ID
- `username` – Instagram handle of the follower
- `full_name` – Full name of the follower
- `profile_pic_url` – URL of the follower's profile picture
- `is_private` – Boolean indicating if the profile is private
- `is_verified` – Boolean indicating if the profile is verified
- `followed_by_viewer` – Boolean indicating if the viewer follows this user
- `requested_by_viewer` – Boolean indicating if the viewer has requested to follow this user

Each extracted entry includes:

- **id** – Follower's unique user ID
- **username** – Follower's Instagram handle
- **full_name** – Follower's full name
- **profile_pic_url** – URL to the follower's profile picture
- **is_private** – Whether the account is private or not
- **is_verified** – Whether the account is verified
- **followed_by_viewer** – Whether the scraper's session follows this user
- **requested_by_viewer** – Whether the user has a follow request sent by the scraper's session

## 🔑 How to Get Instagram Cookies

To run the scraper, you need to extract your Instagram session cookies. Follow these simple steps:

1. Install the **[Export Cookie JSON file for Puppeteer](https://chrome.google.com/webstore/detail/export-cookies-json-file/fngmhnnpilhplaeedifhccceomclgfbg)** extension in your browser.
2. Log in to your Instagram account.
3. Click on the extension icon and export your cookies as a JSON file.
4. Copy the contents of the file and provide them as input to the scraper.

## 📌 SEO Optimized Keywords

- Instagram Followers Scraper
- Extract Instagram Follower Data
- Instagram Data Scraping
- Public Profile Follower Extraction
- Instagram Scraper API
- Instagram Follower Extraction Tool
- Social Media Scraping

🚀 **Start scraping Instagram followers today!**

---

### ⚠️ Disclaimer

Use this tool responsibly. Instagram has rate limits, and scraping too frequently or aggressively may result in account bans or temporary blocks. If your account is banned or restricted, I am not responsible for any consequences. Please scrape wisely and avoid overloading Instagram servers.