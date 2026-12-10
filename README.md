<p align="center"><img src="web/icons/icon-192.png" width="96" alt="TechInfo logo"></p>

# TechInfo (GitHub Pages version)

A **100% static** tech-watch site: no server, no database, no secrets.
A GitHub Actions job reads ~55 RSS feeds every 3 hours, ranks the articles by rules (**no AI**), and publishes the result to GitHub Pages. The visitor's browser does the rest: search, filters, favorites, "read / unread" (kept in **their own** browser, nothing is sent anywhere).

## Get it online (free)

You need a GitHub account (free) and a **public** repository: GitHub Pages and GitHub Actions are free for public repositories.

1. **Create the repository**: github.com → "New repository" → name `techinfo` (or another), visibility **Public**, without README or .gitignore.
2. **Send the code** (from this folder, in a terminal):
   ```bash
   git init -b main
   git add .
   git commit -m "TechInfo"
   git remote add origin https://github.com/YOUR-USERNAME/techinfo.git
   git push -u origin main
   ```
   GitHub no longer accepts passwords over HTTPS: log in first with the GitHub CLI (`gh auth login`) or use an SSH key. Without git, you can also drag and drop the files onto the repository page, **including the hidden `.github` folder** (show hidden files with `Ctrl+H`).
3. **Enable Pages**: repository → *Settings* → *Pages* → *Build and deployment* → *Source*: **GitHub Actions**.
4. **Run the first update**: *Actions* tab → "Mise à jour du site" → *Run workflow*. Allow 2 to 5 minutes. If the `deploy` step fails with an error about Pages, step 3 was not done: do it, then run it again (*Re-run all jobs*).
5. **Site address**: `https://YOUR-USERNAME.github.io/techinfo/` (also shown at the end of the run).

After that everything is automatic: the site updates every 3 hours (GitHub may delay it by a few minutes) and on every `git push` to `main`.

## Using the site
- **Navigation** (bottom bar on a phone, top on a computer): **Briefing** (the day's selection), **For me**, **Explore**, **Saved**, **Learn**, **Settings**.
- **Today's stories**: at the top of *Briefing* and *For me*, up to 10 news items in full screen (2 per source at most), which advance on their own (pause, arrows, left and right zones). They end with "You're up to date!". The colored ring disappears once the story has been seen; a story seen is not counted as an article read.
- **Logos and images**: each source has its logo (or, if it cannot be found, its first letter). Articles whose feed provides an image show it as a thumbnail (setting *Show article images*).
- **Learn**: **word of the day**, **daily quiz** (5 questions, the first score counts), a searchable **glossary**, a **day streak** (read an article, finish the stories or take the quiz) and a **weekly recap** (reminded on Monday in *Briefing*).
- **On the rise**: in *Briefing* and *Explore*, topics mentioned more than usual over 24 h, in at least 2 sources.
- **Following a topic**: search for a word, then tap "☆ Follow"; its articles are added to *For me*, with the number of new ones. The list is also managed in *Settings → Followed topics*.
- **Reading level**: *Adult, comfortable with IT* (see everything, by default), *Adult, new to all this* (hides the most technical) or *Child* (simple topics; no security, no finance, no sensitive topics). The last two add a **Plain words** explanation and the words to know to each card. Everything is done by rules, without AI: the source's summary is never rewritten, and this filter **is not parental control** (it may let an unsuitable article through).
- **Move to another device**: *Settings → Move to another device* exports settings, categories, topics, favorites, reads and streak (file or code to paste). On import, the settings are replaced and the data is added to.
- **My favorite categories**: tick them in *Settings → My favorite categories*. **For me** only shows those categories (with their filter chips); *Explore* shows everything, with your categories first. No category chosen = everything is shown.
- **Saved**: the star keeps an article; three tabs (*Saved*, *Archived* for articles that are no longer published, *History*).
- **Search and filters**: search field (accents ignored) and *Filters* button: minimum importance, sort (newest or relevance), hide read articles.
- **Infinite scroll**: the rest loads on its own as you near the end ("skeleton" cards while loading). Articles are grouped by day (*Today*, *Yesterday*, then the date).
- **Compact list**: titles only, one line per article; tap a title to unfold the summary and the buttons (setting *Layout*, also in *Filters*).
- **Swipes (phone)**: right = favorite, left = mark as read by default; each direction is set in *Settings → Gestures and links* (favorite, read, share or nothing). The buttons remain available.
- **Share**: the ↗ button opens the phone's share sheet, or copies the original article's link if the browser has no sharing; "Copy link" is also in an article's detail.
- **Shareable address and back button**: each view has its own address (`#/explore/ai?q=rust`). The back button returns to the previous view **at the same position**, and the place is also found again after a reload. For "Read the source" to open the article in the same tab (and for back to bring you back to your place), choose *Open articles → In this tab*.
- **New articles**: when the site is updated while you are reading, a banner "↑ 12 new articles" appears (checked every 5 minutes and when you return to the page); the list does not move as long as you do not touch the banner.
- **Guided first launch**: language, theme and favorite categories, so that "For me" is never empty (you can also skip). Can be started again from *Settings → Home*.
- **Summaries**: sentences taken from the feed (280 characters maximum), never generated. Articles whose feed does not provide one show only the title.

## Settings (kept in your browser)
Interface and translation language · language of the articles shown (all / French / English) · automatic translation · favorite categories · hidden sources · theme (automatic, light, dark) · text size · density · layout (cards or compact list) · day headings · summaries (hidden, 2, 3, 5 lines, full) · swipe gestures (right and left) · article opening (new tab or same tab) · home page (Briefing, For me, Explore) · default sort · minimum importance · hide read articles · reading level · article images · followed topics · app installation · export and import · reset settings · erase favorites, reads, streak and history.

## French / English and translation
- **Default language**: the one of the browser or the phone (French if it is French, English otherwise), changeable in *Settings*.
- **Translation**: an article in a language other than yours has a **Translate** button (FR→EN if you read in English, EN→FR if you read in French) and "Show original". The "Automatically translate visible articles" option translates **only the articles visible on screen**, one by one, and stops as soon as you change page. "Read the source" always opens the original; source names are never translated.
- **How, without a server or a key, for free**: everything happens in the browser.
  1. If it exists, the **browser's built-in translator** (Chrome/Edge on a computer, over HTTPS) works on the device.
  2. Otherwise, a **small translation model** (Marian "opus-mt", via transformers.js) is downloaded **once**, after you agree (≈ 110 MB), and runs in a **Web Worker**: the interface does not freeze. Only one load at a time, never two models in memory.
  On a phone (where the built-in translator does not exist), the model uses a lot of memory: the application says so before downloading it, and automatic translation is off by default. Translations already made are remembered (600 maximum).
- **Privacy**: no text is sent to a translation service. If the model is used, the browser downloads the code from **jsDelivr** and the model from **Hugging Face** (they see the visitor's IP address); the user is warned before that.
- Automatic translation is approximate; it applies to titles and summaries. The interface texts are written by hand.

## Install as an application
The site is a **PWA**: it can be added to the home screen or the desktop, and it then opens full screen with its icon, without an address bar. HTTPS is required, which is the case on GitHub Pages.
- **Android (Chrome)** and **computer (Chrome, Edge)**: **Install the app** button in *More* (or in *Language and translation*); otherwise through the browser menu, or the install icon in the address bar.
- **iPhone / iPad (Safari)**: Share button, then "Add to Home Screen" (the app explains it itself).
- **Offline**: the last version of the page and the last loaded data remain readable; updating the articles needs a connection. The service worker does not touch the translation model downloads (handled by the browser).
- The files involved: `web/manifest.webmanifest`, `web/sw.js`, `web/icons/`. The logo provided serves as the application icon (192 and 512 px, "maskable" version for Android, iOS 180 px version), the favicon (`favicon.ico`, 16 and 32 px) and the header image. To change it, replace the files in `web/icons/` and `web/favicon.ico`, keeping the same names and sizes. After a code change, the service worker takes the latest version as soon as you are online; if the display looks wrong, reload once.

## How it works
- `scripts/build-site.ts` takes the previous state (branch `data`, a single commit overwritten every time), reads the feeds, deduplicates (same URL or very close title), ranks, keeps **7 days** (and always at least the 8 most recent articles of each category, up to 45 days, so that a quiet category is never empty), then generates `site/` (page + `data/articles.json`).
- If **no** source answers (network failure), the update is cancelled: the site already published stays intact.
- The `data/articles.json` file is the only "backend": the browser reads and filters it itself (`web/api.js`).
- **Categories**: each source has its category in `config/sources.json`. Articles from general-interest sources (`general`, "Actu tech") are sorted according to their title, using the keywords in `config/categories.json` (the "Industrie" category is gone: its sources were in fact general-interest). Old categories are converted automatically, including visitors' favorites.
- **Logos**: downloaded only once during the build, from each source's site, then kept in the `data` branch (`logos/`). A known logo is never downloaded again; a failure is only retried after 7 days; SVG is refused. In the browser, the service worker serves them from its cache. To force a logo to be replaced, remove its entry from `logos/index.json` in the `data` branch.
- **Glossary**: `web/glossary.js`, written by hand (FR/EN, adult and child versions). It feeds the word of the day, the quiz and "Plain words". The calculations (reading level, trends, streak, recap) are in `web/insights.js`.
- **Favorites**: copied into the browser with title and link; when the article is more than 7 days old, it moves to "Archived favorites" and remains readable.

## Is it allowed? What does the site publish?
The site republishes **titles, links, sources, dates, the computed ranking, a short excerpt, the source's logo and the article's image address** (280 characters at most, taken from the RSS feed), with a link to the original article. Summaries are **enabled** (`config/public.json`, `"includeSummary": true`); set them to `false` to republish only titles and links. RSS feeds are meant to be picked up by readers, but the terms of use vary from site to site and I am not a lawyer: before sharing the address widely,
- check the terms of the sources that worry you and remove them from `config/sources.json` if needed (or if a publisher asks);
- limit the length of the excerpts (`summaryMaxChars`) or disable them if a publisher asks;
- never republish the full content of the articles (the site does not do that).
Logos and images remain the property of their publishers: remove a source if its publisher asks. The site uses no cookie, no statistics and no third-party service; GitHub may however log visits on the hosting side. **Exception to know about**: article images are not copied, they are loaded from each source's site (without a referrer), which therefore sees the visitor's IP address. The *Show article images* setting turns them off.

## Secrets: there are none
The repository contains no key, no token, no password. The workflow uses the **temporary** token provided automatically by GitHub (`github.token`), limited to this repository. Never add a secret to this public repository.

## Customize
- **Sources**: `config/sources.json` (one block per feed: name, URL, site, language, category, reliability 1–5, official or not; optional `include` and `exclude`, title expressions for a feed that talks too much, `maxPerRun`, number of articles added per update, and `fallback_url`, a backup address). `npm run verify-sources` tests each feed.
- **Ranking**: `config/ranking.json` (weights, thresholds, keywords). **Duplicates / retention**: `config/dedupe.json`.
- **Preview at home**: `npm install && npm run build:site`, then `cd site && python3 -m http.server 8080` and open `http://localhost:8080`.
- **License**: none is provided. Without a license, nobody has the right to reuse your code; add one (e.g. MIT) if you want to allow it.

## Troubleshooting
- **A category is empty or has nothing new**: open *Settings → Sources*: each source shows its last read, its possible error (`⚠ HTTP 403`…) and its number of articles; an empty category also explains by itself which sources feed it. On GitHub, *Actions* tab → last run → "Run npm run build:site" step: the lines `! Nom : erreur` give the details. `npm run verify-sources` tests all the sources at home. A source that fails 5 times in a row is paused for 6 hours before a new try.
- **The site no longer updates**: GitHub disables the scheduled tasks of a public repository with no activity for 60 days. *Actions* tab → re-enable the workflow, or make a commit on `main`.
- **"Permission denied" error on the `data` branch**: *Settings* → *Actions* → *General* → *Workflow permissions* → "Read and write permissions".
- **Blank page**: check that *Pages* is indeed using the "GitHub Actions" source and that the run is green.
- **The GitHub action versions** (`checkout`, `setup-node`, `upload-pages-artifact`, `deploy-pages`) may change; if GitHub reports an obsolete version, replace the number in `.github/workflows/update.yml`.

## Actual status
**Tested** (`npm test`, strict `tsc`): logos (cache, real type, SVG refusal, retry), feed images, categories and their migration, reading level, glossary, word of the day, quiz, streak, recap, trends, followed topics, stories, export and import (including a tampered file); collection, duplicates, state restoration between two runs, public file without summary, browser API (search, filters, language, favorites, archiving, briefing), manifest, icons (real dimensions) and service worker (network first, offline, old caches deleted), install button, shareable addresses, back button and scroll position, infinite scroll and skeleton cards, day headings, compact list, swipes (thresholds, configurable directions, vertical scroll preserved), sharing and link copying, new-articles banner, guided first launch, logo and icons, navigation and favorite categories, settings (theme, size, density, summaries, hidden sources, minimum importance, reset), cancelling translations when changing page, the progress bar disappearing on failure, the translation worker (protocol, only one preparation at a time, stop/memory release), FR/EN texts (same keys and variables in both languages), translation logic (engine choice, consent before download, queue, cache), and the full interface simulated in a test browser (language change, Translate FR→EN and EN→FR buttons, automatic translation, errors); full site generation with simulated feeds.
**Not tested**: the workflow on GitHub itself (Actions, Pages, `data` branch); the real RSS feeds (URLs not verified: run `npm run verify-sources`); the display on a real phone; **the real installation** (Android, iPhone, computer: I could not click "Install" in a real browser); **real translation**: Chrome's built-in translator and the model download (`Xenova/opus-mt-fr-en` exists; `opus-mt-en-fr` is expected on the same model but has not been verified). The tests use fake engines. Try both directions on the published site before sharing it.
**Not implemented**: notifications, full offline mode for translations and the model, push notifications, Markdown/JSON export of an article, languages other than French and English.
