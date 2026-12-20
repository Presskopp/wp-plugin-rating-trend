# WordPress Plugin Rating Trends

A lightweight Browser extension (for Chrome and Firefox) that adds a **rating trend chart (last 12 months)** to WordPress.org plugin pages.

It visualizes how plugin ratings evolve over time — something WordPress.org itself does not show.

---

## ✨ Features

- 📈 Rating trend chart for the **last 12 months**
- ⭐ Monthly average (1–5 stars)
- 🚫 No gaps: months without reviews are bridged with a dashed line
- 🕒 Stops fetching as soon as a page has no reviews from the last 12 months
- ⚡ Performance-optimized:
  - 🎯 Only the review listing pages are fetched (in parallel)
  - 💾 Local cache (7 days)
- 🌍 i18n support
- 🧠 Smart fallback on localized WordPress sites
- 💬 Short message instead of a chart if there are too few or no recent reviews

---

## 📍 Where it works

- ✅ `wordpress.org/plugins/...`
- ❌ Localized sites (e.g. `de.wordpress.org`)  
  → shows a fallback message with a link to wordpress.org

---

## 🖼 Screenshot

![Rating Trend Screenshot](screenshot.png)

---

## 🔧 Installation (Chrome)

### Install via Chrome Web Store

Install the extension directly from the Chrome Web Store:

👉 https://chromewebstore.google.com/detail/wp-rating-trend/gmkeigdmjfiefaaicjmihodhfnjclifk

### Manual Installation

1. Clone or download this repository
2. Open Chrome and go to `chrome://extensions`
3. Enable **Developer mode**
4. Click **Load unpacked**
5. Select this project folder

## 🔧 Installation (Firefox)

### Install via Firefox Add-ons (AMO)

Install the extension from Mozilla Add-ons:

👉 https://addons.mozilla.org/de/firefox/addon/wordpress-plugin-rating-trends/

### Manual Installation

1. Clone or download this repository
2. Open Firefox and go to `about:debugging`
3. Click **This Firefox**
4. Click **Load Temporary Add-on…**
5. Select the **manifest.json** file from this project folder

Done 🎉  
The chart will appear on WordPress.org plugin pages below the rating stars.

---

## 🛠 How it works (short)

- Scrapes review pages from `wordpress.org/support/plugin/{slug}/reviews/`
- Fetches only the review listing pages (page 1 first, then pages in parallel)
- Builds a monthly average series
- Renders a lightweight SVG chart
- Stops fetching as soon as a page contains no review from the last 12 months

No external APIs. No tracking. No data leaves your browser.

---

## ❓ FAQ

### ❓ Why only 12 months?
Two main reasons:

1. **Performance**  
   WordPress.org does not provide an API for rating history.  
   The extension has to scrape review pages from HTML, which can become **slow** for older plugins with many reviews.

2. **Relevance**  
   Ratings from several years ago often say little about the current state of a plugin.  
   The last 12 months usually provide a **more realistic picture**.

In short: **faster, more relevant, more useful.**

---

### ❓ Why is no chart shown for some plugins?

There are two different reasons why no chart may be displayed:

**1. Too few recent ratings**  
If a plugin has received fewer than 5 ratings in the last 12 months,  
the chart is replaced by a short message (“Not enough ratings to show a trend”).

**2. No recent ratings at all**  
If a plugin has not received *any* ratings in the last 12 months,  
a short message (“No current reviews”) is shown instead of the chart.

Why?  
A “trend” without recent data would be misleading.  
In both cases, a short message is better than a bad chart.

---

### ❓ What are the dashed line sections?
Some months simply have **no reviews** — that's normal.

In those cases:
- the chart bridges the gap between the neighbouring months with a **dashed line**
- no value is calculated for the empty month

Why dashed?
👉 Because the line there is only a visual connection, **not real data**.
Months before the first review in the period are not drawn at all.

This keeps the chart readable without pretending false precision.

---

### ❓ What does “Smart fallback on localized WordPress sites” mean?
On localized sites like:

- `de.wordpress.org`
- `fr.wordpress.org`

the extension **cannot fetch reviews** due to browser security restrictions (CORS).

What happens instead?
- No chart is shown
- A short message appears with a **link to the English page on `wordpress.org`**
- The chart works normally there

---

### ❓ What does “Only the review listing pages are fetched” mean?
The extension does **not** reload the plugin page itself.

Instead, it:
- requests only the **review listing pages** of the plugin
- reads just the star rating and date of each entry
- ignores everything else

(Each listing page is still downloaded as a whole; it is just not evaluated beyond that.)

Result:
- less data transferred
- faster loading
- lower server load

---

### ❓ What does “Stops fetching” mean?
The review list is sorted newest first. As soon as a page contains **no review from the last 12 months**, no further pages are fetched, because everything after it is older.

This avoids unnecessary requests and keeps things fast.

---

### ❓ What does “Not enough ratings to show a trend” mean?

If a plugin has received **fewer than 5 ratings in the last 12 months**,  
there simply isn’t enough data to identify a meaningful trend.

In this case, the chart is replaced with this message instead of showing a misleading or noisy visualization.

---

## ⚠️ Disclaimer

This extension **scrapes publicly available data** from WordPress.org.  
It is intended for **personal use and analysis**.

Not affiliated with or endorsed by WordPress.org.

---

## 📄 License

MIT
