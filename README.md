# Data Slayers website

One-page site for **https://dataslayers.com**, hosted free on GitHub Pages from the `main` branch of
this repository. No build step.

| File | What it is |
|---|---|
| `index.html` | The whole site |
| `favicon.svg` | Browser-tab icon (the Dragon Eye) |
| `apple-touch-icon.png` | 180 × 180 icon for phones' home screens, and the logo in the search-engine data |
| `og-image.png` | 1200 × 630 picture shown when the site is shared in a text, email or social post |
| `robots.txt`, `sitemap.xml` | Tell search engines they may read the site, and where its one page is |
| `c13ca0ebda1225a0020c7b61bdb24db6.txt` | IndexNow key: proves to Bing and other IndexNow engines that update notices come from this site. Keep it. |
| `CNAME` | Tells GitHub Pages the site's domain. Keep it. |
| `.nojekyll` | Makes GitHub serve the files as they are |

## Updating the site

Edit the files, then from this folder:

```
git add -A
git commit -m "Describe the change"
git push
```

The live site updates a minute or two after the push. After a real content change, also set `<lastmod>` in
`sitemap.xml` to the day's date.

## Domain

dataslayers.com is registered at GoDaddy. Its DNS (GoDaddy > My Products > dataslayers.com > DNS) needs:

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | bennelli25.github.io |

Remove GoDaddy's parked `A` record and any forwarding. Leave `MX` and `TXT` records alone (they are for email
and for search-engine verification).

HTTPS is on (certificate issued 2026-11-16, renewed by GitHub). If a certificate ever stops being issued, remove
the custom domain in repository Settings > Pages and add `dataslayers.com` back: that makes GitHub request a new one.

## Search engines

Registered 2026-12-08, under the same accounts as acemotion.app:

- **Google Search Console**: domain property `dataslayers.com`, verified automatically through GoDaddy's DNS
  (a `TXT` record: keep it). Sitemap submitted; home page sent for re-indexing.
- **Bing Webmaster Tools**: site `https://dataslayers.com/`, verified by the `msvalidate.01` meta tag in
  `index.html` (keep it). Sitemap submitted.
- **IndexNow** (Bing, Yandex and others): after a content change, notify them with

  ```
  curl -X POST https://api.indexnow.org/indexnow -H "Content-Type: application/json" -d "{\"host\":\"dataslayers.com\",\"key\":\"c13ca0ebda1225a0020c7b61bdb24db6\",\"urlList\":[\"https://dataslayers.com/\"]}"
  ```

## What the page shows (Dec 2026)

- **AceMotion** card: description, the 15 sports, prices and features come from https://acemotion.app/llms.txt
  (checked 2026-12-08). Its stick figure is the softball swing at contact from AceMotion's `motion.js` demo,
  labeled as made-up data.
- **New apps on the anvil** (`#apps`): three cards, each with a drawn illustration labeled as made up.
  - **ClayTargetLab**, "Coming soon". Text from the ClayTargetLab home page (`AcesMotion/clay/site/public`).
    No link yet, because claytargetlab.com isn't registered; the card's link goes to the contact section.
  - **BoonieBashing**, "Coming soon to Google Play". Links to https://booniebashing.com/.
  - **Daily Heist**, "In testing". No link, because it isn't published anywhere yet.
- **Bestiary**: six dragons, each linked to the product that slays it.

## Still to do

- [ ] When ClayTargetLab goes live, change its status to live and point its link at claytargetlab.com.
- [ ] When BoonieBashing is on Google Play, change "Coming soon to Google Play" and add the Play link.
- [ ] When Daily Heist is published, add its link and change "In testing".
- [ ] Keep the AceMotion card in step with AceMotion's `llms.txt` when AceMotion changes.
- [ ] ACES stats (1,426 trap teams, 27 states, 29,336 scores) are a snapshot of the ACES rankings data from 2026-11-12. Update them now and then.
- [ ] Check the credit line ("created by the Aitkin County Elite Sharpshooters") describes the ACES / Data Slayers relationship the way you want.
- [ ] Set up the `hello` alias so mail to hello@dataslayers.com reaches kevin@dataslayers.com (GoDaddy Email & Office Dashboard).

## Logo

The Dragon Eye: a gold slit-pupil eye under a heavy red brow. It lives in `index.html` as the `#ds-mark` symbol
(colors come from the `--mark-*` tokens, so it adapts to dark mode). `favicon.svg` is the same eye in its light
colors; `apple-touch-icon.png` and `og-image.png` use its dark colors on the navy chart-plate ground.
