# OffBook — website &amp; app config

This repo is two things at once:

1. **The OffBook website**, served from GitHub Pages at
   `https://atbappsdev-al.github.io/OffBook/`.
2. **Live config the apps read at runtime** — `announcements.json`
   and `endpoints.json`, each documented in its own guide.

> **This repo is public.** Everything in it is world-readable.

---

## ⚠️ The privacy policy has moved

`index.html` used to *be* the privacy policy. It is now the site's home page, and the
policy lives at:

```
https://atbappsdev-al.github.io/OffBook/privacy.html
```

**The privacy policy URL on both store listings needs updating to that address**
(App Store Connect → App Privacy → Privacy Policy URL; Play Console → Store settings
→ Privacy policy). The bare `/OffBook/` URL now serves the home page, which is not a
privacy policy and will not satisfy either store's review.

---

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home — hero, feature overview, confidence pitch, download CTA |
| `features.html` | Every feature in detail: import, rehearse, track, organise |
| `pro.html` | What the one-off Pro unlock adds, plus buying FAQs |
| `download.html` | Store badges and what you get |
| `support.html` | Contact details and the FAQ |
| `privacy.html` | The privacy policy (text unchanged from the old `index.html`) |
| `404.html` | Styled not-found page, served by GitHub Pages for any missing path |

Shared across all of them:

| File | Purpose |
| --- | --- |
| `assets/site.css` | The whole design system — colours, layout, components, animation |
| `assets/site.js` | Nav, scroll reveals, the phone demo, chart/bar animation, price + offer banner, campaign link tagging |
| `assets/offbook-logo.png` | Official word-logo (dark-theme variant, from the app) |
| `assets/offbook-icon.png` | Official app icon, as shipped on the stores |
| `assets/favicon.png` | Favicon |

There is no build step. It's plain HTML, one stylesheet and one script — edit a file,
commit, and GitHub Pages publishes it.

---

## Editing the site

**Colour scheme.** Every colour comes from the custom properties at the top of
`assets/site.css` (`--bg`, `--surface`, `--purple`, and so on). They match the app.
Change them there and the whole site follows; don't hard-code hex values in a page.

**Navigation.** The nav and footer are copied into each page (no templating without a
build step). If you add a page, add it to the `.nav-links` list and the footer in every
file — and to `sitemap.xml`.

The active nav link is set at runtime by `site.js` from the current filename, so you
don't need to hand-edit an `active` class anywhere.

**Animation.** Anything with `class="reveal"` fades up when it scrolls into view; add
`d1`–`d4` to stagger it. Everything respects `prefers-reduced-motion`, and with JS
disabled the pages render fully and simply sit still.

**Store badges.** Both live in `download.html`. To mark a store as not-yet-available,
add `coming-soon` to that badge's `<a>` — it greys out and stops being clickable.

**Campaign tagging.** Link an ad at `download.html?src=fb&cmp=fb_ad_1` and `site.js`
rewrites the store badges so the install is attributed to that campaign: Play gets a
`referrer` carrying `utm_source`/`utm_medium=cpc`/`utm_campaign`, and the App Store link
gets `pt`/`ct`/`mt=8`. `cmp` is optional and falls back to `src`.

Two things to know before you spend money on it:

- **The Apple half needs `APPLE_PT_TOKEN` at the top of `site.js`** — the provider token
  from App Store Connect → Analytics → campaign link generator, currently `129146736`.
  It's the token Apple puts in every campaign link it generates for this account, so it's
  public by design rather than a credential; if the account's token ever changes, this is
  the one line to update. Play needs no token at all.
- **Only `src` turns any of this on**, and only a value of letters, digits, hyphen and
  underscore up to 40 characters. No `src`, or anything else in it, and the links stay
  byte-for-byte as the markup has them — which is what every organic visitor gets.

---

## Prices on `pro.html`

There is no sale banner and no remote price file. Both apps show the store's own
price, in the user's own currency, and discounts run only through promo codes
([PROMOCODES.md](PROMOCODES.md) for Android; App Store offer codes on iOS).

The Pro card quotes the **UK** price, `£4.99`, as plain text — the one figure on the
site. It's the price you set yourself (the base storefront on the App Store), so it
only changes when you change it. If you do, update the card in `pro.html` too.

---

## App config files

Don't edit these casually — the apps read them live, with no release needed.

- `announcements.json` — the in-app announcement banner. Guide: [ANNOUNCEMENTS.md](ANNOUNCEMENTS.md)
- `endpoints.json` — Gemini model list used for script import
- `announcements.example.json` — reference sample, not served to anything

---

## Checking a change before you push

Serve the folder locally — opening the files directly with `file://` blocks the
pages' JSON fetches:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Worth a look each time: the mobile nav at a narrow width, the phone demo on the home
page cycling through its lines, and the pages with JS disabled.
