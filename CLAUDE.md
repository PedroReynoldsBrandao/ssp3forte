# SSP3-Forte Website — CLAUDE.md

## Project overview

Single-page marketing website for **SSP3-Forte**, a natural prostate-health supplement distributed by Naturalfarma. Hosted at [ssp3forte.com](https://ssp3forte.com) via GitHub Pages (repo: `PedroReynoldsBrandao/ssp3forte`).

**Stack:** Pure HTML + CSS + vanilla JS in a single source file, **`fonte.html`**, which holds all three languages. No framework, no npm. One Python script, `tools/gen_lang_pages.py`, turns it into the three published pages — `index.html`, `br/index.html`, `en/index.html` — each carrying only its own language. **Edit `fonte.html`, never the three generated pages** (see *One URL per language*).

## Start here: the rules that are easy to break

The detail behind each is further down; this is the list to read first.

1. **Edit `fonte.html`, never `index.html`, `br/` or `en/`.** Then
   `python tools/gen_lang_pages.py` and `python tools/check_prices.py`, then push.
   An edit made straight to a generated page — on GitHub's web editor included — is
   lost at the next generation. *One URL per language*.
2. **A push does not touch the Worker.** Any change to `worker/worker.js` is live only
   after `cd worker && npx.cmd wrangler deploy` on Pedro's Windows machine, and only if
   the output lists `env.FUNNEL (ssp3forte-funnel) D1 Database`. Compare the upload
   size with a `--dry-run` from here. *Deploying*.
3. **The repo is public.** No customer data (`satisfaction_dataset/` stays out), no
   secrets (`RESEND_API_KEY` lives only in Cloudflare), no NIF on the page until Pedro
   says so, nothing about the revoked Spanish company.
4. **The live site can differ from the repo.** Cloudflare sits in front of it: its
   managed robots.txt blocked AI crawlers for months while the repo's file allowed
   everything. Check the live URL, not the file. *AI crawlers are allowed*.
5. **Decisions already taken — do not reopen them unasked:** the ingredient
   descriptions stay as written; the unqualified "perto de 9 em cada 10" in the info
   modal is the client's call; the replaced claims stay replaced; MBway stays out;
   AI crawlers stay allowed; no exchange rate written into the code; nothing stored on
   the visitor's device.
6. **The script must parse as ES2017.** One syntax error kills the order form
   silently. Check with acorn. *The script must parse on a 2017 browser*.

## Pending and open items (as of 11 Nov 2026)

Kept here so they survive between sessions. Remove an item when it is done.

**Waiting on Pedro (actions only he can take)**

- **Deploy the Worker with the 2027 prices.** The site went to `main` with them on
  30 Dec 2026. Until the deploy the emails still say €80,86 / R$210 / R$567.
- **A test order since the Worker deploy of 28 Nov 2026** (32.10 KiB, `f79ee44`, the
  last Worker change): one on `/br/` with Pedro's own address as the customer email
  lets the confirmation be read from here through his Gmail — Brazilian wording,
  total `R$… + €9,00`, `SSP3-Forte(BR)` in the number.
- **Confirm the internal order emails reach `leptix@gmail.com`.** Never verified from
  here — the Gmail connector reaches only Pedro's own account. Ways to check: search
  `in:anywhere "Novo pedido 2026110201"` in that mailbox (the test order of 2 Nov), or
  Cloudflare → Email → Email Routing → Activity Log. Then a fresh test order after the
  deploy above.
- **Perplexity** was reported blocked by Cloudflare's network-level bot blocking, not
  by robots.txt. Turning off the managed robots.txt does not change that; Pedro's
  father re-running his check will show whether "Block AI bots" / Bot Fight Mode in
  Cloudflare still needs switching off.
- **`/br/` is not in Google's index** (checked 12 Dec 2026 with `site:ssp3forte.com` from
  Pedro's phone): two results, `/` and `/en/`, both with current text — so "Google is
  not indexing the site", as Pedro's father put it, is not so. The Brazilian page, the
  largest market, is the one missing. Next step is Search Console's URL Inspection on
  `https://ssp3forte.com/br/`: "Duplicate, Google chose different canonical" would mean
  Google folded it into `/` (pt-PT and pt-BR text are close), "Discovered/Crawled –
  not indexed" that it is merely waiting. Search Console is not set up for the site
  yet; this environment cannot reach google.com.
- **The NIF decision** — see *Who sells*.
- **Funnel, read 16 Nov 2026** (30 days): 228 visits → 29 reached the form (87% lost
  before it) → 6 started → 3 sent → 3 recorded; one of the three is Pedro's test of
  2 Nov. Week 8–14 Nov: 64 → 8 → 3 → 0. Most of the loss is before the form, and 23 of
  29 who reached it never typed anything. Pedro's father thinks the form is the
  problem; splitting the funnel by country/language and recording the field where
  people give up were offered, and **Pedro declined** ("não"). Do not re-propose
  unasked.

**Raised, not done — Pedro said "as coisas pequenas deixa tar, mais tarde trato delas"**

- The EN/INT form offers **no payment and no shipping method** ("To be confirmed").
- **Honeypot** field against spam on the order form — spam counts as a sale in the
  funnel. *The order form has no spam protection*.
- `/stats` header should say "data since 13/10 — N days" instead of "last 30 days".
- On `/en/` the site shows `€29,95` with a comma while the email shows `€29.95`.
- A **live exchange rate** for Brazil — a third-party request on a site that makes
  none today; Pedro's trade to make. *Pricing*.
- **Repeat customers**: the old Webnode shop had "cliente já registado", so a returning
  buyer reordered without retyping. For a supplement taken over months that is likely
  where the business is; a light version is worth thinking about one day.
- Request indexing of the English articles in Search Console; review the Brazilian
  orders of 20 Jul–12 Sep 2026, whose emails quoted R$165; moving the blog to
  `ssp3forte.com/artigos/`; the stale branches `cloudflare/*` and `teste-permissao-tmp`
  (cannot be deleted from this environment).

**Reviewed and set aside (Nov 2026).** An AI audit Pedro's father ran proposed, besides
the base64 image and WhatsApp (both done): hreflang (already there since Oct), https for
images (all already https; only the ebook link was http, now fixed), width/height on
images (CLS measured 0.019, green), `aggregateRating` in the schema (**no** — no real
reviews, see *Structured data*), `FAQPage` schema, long-tail FAQ questions, bullet
summaries, a multi-step form, MB Way/Multibanco back, photos or video in testimonials.
Pedro: "de resto não vejo nada que seja relevante". Do not re-propose them unasked.

**The conversation still to have: traffic.** Pedro asked to keep this idea ("guarda
essa ideia dos anúncios"). The old Webnode shop brought **over 1,100 Brazilian
customers with paid ads**, through a form worse than this one — so the form was never
the reason it converted, the traffic was. Paid ads bring people who have decided to
buy; the blog and Facebook bring people reading about the prostate. With ~290 visits
a month no amount of form tuning produces orders. If ads come back, the honeypot
above becomes urgent, since spam volume comes with them.

## Working on another machine

Everything the site needs is in the repo. Three things are **not**, and they are the ones that catch you out.

```bash
git clone https://github.com/PedroReynoldsBrandao/ssp3forte.git
cd ssp3forte
```

**Prerequisites:** git, Python 3 (needed for every site change, since the published pages are generated — no third-party packages), Node (only for `node --check` and `npx wrangler`), curl. Nothing to install, no `npm install`, no build step.

**What is not in the repo, and why**

| Missing | Where it lives | Consequence |
|---|---|---|
| `satisfaction_dataset/` | Pedro's OneDrive only — gitignored | The survey figures cannot be re-derived without it. The numbers that matter are written down under *Survey figures* below, so the site is maintainable without the file. Copy it across manually if you need to re-run the analysis. **Do not commit it: the repo is public and the file holds customer records.** |
| Wrangler credentials | `worker/.wrangler/` on the machine you last deployed from — gitignored | On a new machine the first `npx wrangler deploy` opens a browser to log in to Cloudflare. Expected, not an error. |
| `RESEND_API_KEY` | A Cloudflare secret, server-side | Never on any machine. It survives redeploys; you do not need to re-enter it. |

**Deploying**

- **Site:** `python tools/gen_lang_pages.py`, then `python tools/check_prices.py`, then push to `main`. GitHub Pages rebuilds in roughly 30–90 seconds. Confirm with `curl -s https://ssp3forte.com/ | grep <something you changed>` rather than trusting the push. The cloud environment can reach ssp3forte.com since 30 Dec 2026 (`fonte.html` answers 404 there, as it should). That day a build sat queued for over an hour with no GitHub runner assigned, so the push had gone through and the live site still showed the old prices.
- **Worker:** `cd worker && npx wrangler deploy`. On Windows PowerShell the execution policy blocks the `npx.ps1` shim — use `npx.cmd wrangler deploy`. **The only config is `worker/wrangler.toml`, and `worker/` is the directory you deploy from.** A `wrangler.jsonc` used to sit at the repo root — same worker name, pointing at the same script, but with no bindings and no cron. Deploying from the root picked it up and shipped a Worker with `env.FUNNEL` undefined, reporting a clean "uploaded" with no bindings listed. It cost a debugging round in Oct 2026 and was deleted. **Do not recreate a second config.** After every deploy, read the bindings Wrangler lists back:

```
Your Worker has access to the following bindings:
  env.FUNNEL (ssp3forte-funnel)      D1 Database
```

No such line means no binding, whatever the upload said. `npx wrangler deploy --dry-run` shows the same list without publishing.

**Editing the two modals**

Do not hand-edit the three language blocks in `fonte.html`. Edit the generator, then splice (and regenerate the pages afterwards):

```bash
python tools/apply_modal.py both     # or: info | survey
```

It runs the generator, replaces the block between the right markers, checks the tags balance and deletes the temporary file. It is idempotent — running it with no changes reproduces the file byte for byte, which makes it safe to run just to check.

**Checking prices before publishing**

```bash
python tools/check_prices.py
```

The price is written in places that do not know about each other: the `PRICES`
object, the pricing cards in each language block and the form's `<option>` labels
(all in `fonte.html`), the `PRODUCTS` table and the `shippingLabel` map in
`worker/worker.js`, and the tables in this file. The Worker deliberately prices
from its own table rather than from the submitted payload — otherwise anyone
could forge an order at an invented price — so the two can drift with nothing to
catch it. **They did: from 20 Jul to 12 Sep 2026 the site charged R$210 while
every Brazilian confirmation email said R$165**, because the price rise touched
`index.html` and `CLAUDE.md` and not the Worker.

Since Oct 2026 the price lives in a **fifth** place: the `offers` array of the
JSON-LD in `<head>`. That one is the worst to get wrong — a stale price there is
published on Google's results page, outside the site, and is slow to correct. The
script checks it, and also refuses an `aggregateRating` or `review`: those need real
reviews marked up on the page, the satisfaction survey is not a star rating, and
inventing one is grounds for a Google penalty.

The script treats `PRICES` as the source of truth, reports every disagreement
with a line number, and exits non-zero. Run it whenever you touch prices,
shipping or the contact emails. A `worker.js` mismatch is only really fixed once
you `cd worker && npx wrangler deploy` — a git push does not touch the Worker.

**The script must parse on a 2017 browser**

All the JS is in one `<script>`, so a syntax error the browser does not understand
rejects **the whole block** — before a line of it runs. That is not a cosmetic loss:
`submitOrder` stops existing, the `<form>` has no `action` and no `method`, so
pressing "enviar" reloads the page and throws the order away. No email, no warning,
nothing in the funnel. That visitor shows up only in Cloudflare Web Analytics, which
loads its own separate script.

Until Oct 2026 the file used optional chaining (ES2020) in two places, which put the
floor at **Chrome 80 / Safari 13.1, early 2020** — an iPhone left on iOS 12 could not
order at all. Replaced by `valorEscolhido()`. The floor is now **ES2017**, set by the
`async`/`await` in `submitOrder`; moving below that means rewriting it with promises,
for a far smaller population.

Verified with acorn rather than `node --check`, which runs a modern Node and would
accept anything:

```bash
node -e "const a=require('acorn'),fs=require('fs');
a.parse(fs.readFileSync('_p.js','utf8'),{ecmaVersion:2017})"
```

Before the change that threw and after it passes. **Do not reintroduce ES2018+ syntax
here** (`?.`, `??`, `...` in object literals, `Array.flat`, numeric separators).
`IntersectionObserver` is fine as it is — it is behind an `'IntersectionObserver' in
window` check, and a missing runtime global only breaks where it is used, not the
whole script.

**Checking your work before committing**

```bash
python -c "import io,re; s=io.open('fonte.html',encoding='utf-8').read(); io.open('_p.js','w',encoding='utf-8').write(re.findall(r'<script>(.*?)</script>',s,re.S)[0])" && node --check _p.js && rm _p.js
```

All the CSS and JS is inside `fonte.html`, so a stray quote takes the whole page down with no build step to catch it. To read a language variant locally, open `fonte.html` itself as a file and use the flags — it still carries all three languages and `irParaLingua()` switches in place there; or serve the repo (`npx http-server -s .`) and open `/`, `/br/`, `/en/`. A generated page opened as a `file:` has only its own language and its flags lead nowhere.

## Survey figures (so the site is maintainable without the dataset)

From `Inqueritos (290), Mapa em 02102017.xls`, sheet "Dados Actualizados". Satisfied = "satisfeito" + "muito satisfeito".

| Group | n | Satisfied | 95% CI |
|---|---|---|---|
| All respondents | 289 | **81.3%** | 76.8–85.8 |
| Regular use only | 185 | 81.1% | 75.4–86.7 |
| No medication only | 108 | 85.2% | 78.5–91.9 |
| **Regular use + no medication** | **67** | **88.1%** | 80.3–95.8 |

Within the n=67 group: very satisfied 22 (32.8%), satisfied 37 (55.2%), slightly satisfied 7 (10.4%), not satisfied 1 (1.5%). By length of use: 3 months 81.8% (n=11), 6 months 80.0% (n=15), over a year 92.1% (n=38); the 1-month band held three answers and is omitted. The n=67 group differs from the rest at p=0.106 — not significant. "No medication" means the questionnaire field was left blank, which may mean "none" or "did not answer". No control group, no baseline, so no improvement can be measured from it.

## File map

| File | Purpose |
|---|---|
| `fonte.html` | **The source** — the entire website, HTML, CSS and JS, all three languages. Not published (`_config.yml`) |
| `index.html`, `br/index.html`, `en/index.html` | **Generated** from `fonte.html`, one language each. Do not edit |
| `frasco.jpg` | Product photo used as favicon and hero image |
| `imgs/` | Ingredient photos (`01`–`08`) at full size, flags (`pt`, `br`, `eu`, `world`) |
| `imgs/mini/` | The 252px thumbnails the page actually shows — generated, see *Image weight* |
| `CNAME` | GitHub Pages custom domain (`ssp3forte.com`) |
| `worker/worker.js` | Cloudflare Worker — handles order form submissions, sends emails via Resend |
| `worker/wrangler.toml` | Wrangler config for deploying the Worker |
| `worker/schema.sql` | Table for the order funnel (D1); the file's header carries the setup commands |
| `tools/gen_survey.py`, `tools/gen_info_modal.py` | Generators for the two modals’ three-language markup |
| `tools/apply_modal.py` | Runs a generator and splices the result into `fonte.html` |
| `tools/check_prices.py` | Checks the price in fonte.html, worker.js and this file still agree, and that the generated pages match the source |
| `tools/gen_blog_index.py` | Writes the crawlable all-articles list into `fonte.html` from the pools |
| `tools/gen_lang_pages.py` | Builds `/`, `/br/` and `/en/` from `fonte.html`; **run it last**; `--check` changes nothing |
| `tools/gen_thumbs.py` | Builds `imgs/mini/` from the ingredient photos; `--check` catches a stale one |
| `_config.yml` | Jekyll exclude list — keeps non-site files from being published |
| `robots.txt`, `sitemap.xml` | Tell Google what exists; one URL, since the site is one page |
| `.gitignore` | Keeps customer data and Cloudflare credentials out of a public repo |

## What the site publishes, and what it must not

GitHub Pages serves **every file in the repository**, not just the site. In Oct 2026
that meant `ssp3forte.com/CLAUDE.md` served this document — the client's decision on
the unqualified 88%, the outstanding-claims list, the survey's internal framing —
alongside `worker/wrangler.toml` with the Cloudflare account id, the Worker source
and the generator scripts, all at guessable URLs on the company's own domain.

`_config.yml` now excludes `CLAUDE.md`, `tools/` and `worker/` from the build. They
stay in the repo and keep working; they are simply no longer served. **Add anything
that is not the site to that list.** `CNAME`, `robots.txt` and `sitemap.xml` must
stay published.

This removes them from the domain; **it does not make them private.** The repository
is public, so the content is still readable on GitHub and in git history. Only making
the repository private would change that.

Two `.txt` files (the superseded product text and the trademark notes) were deleted
rather than excluded — one filename carried an accent and spaces, which is exactly
where an exclude list fails silently. `git show 0be0a6c:<name>` brings either back.

**SEO, fixed in the same pass.** `robots.txt` points at `sitemap.xml`; the sitemap
lists the single URL; `fonte.html` carries `<link rel="canonical">`. `hreflang` arrived with the
per-language URLs — see *One URL per language*; until those existed there was
nothing for it to point at. The `<title>`
used to carry Portuguese and English in one line, diluting both; it is now Portuguese
in the HTML, with `setLang()` swapping it from `TITLES` for the visitor.

The meta description still reads "Sem cirurgia, sem efeitos secundários" — both on
the *Global review* list of claims awaiting the client's decision. Left as is.

**AI crawlers are allowed, all of them** (Nov 2026, at Pedro's father's request). The
repo's `robots.txt` always said `Allow: /` to everyone, but Cloudflare's *managed
robots.txt* was on and prepended its own block in front of it, served live at
`ssp3forte.com/robots.txt` and invisible in the repo: `Content-Signal:
search=yes,ai-train=no,use=reference` and `Disallow: /` for some thirty training
crawlers — GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Amazonbot,
meta-externalagent among them. A third-party check also reported PerplexityBot as
blocked, which is not in that list, so that one came from Cloudflare's network-level
bot blocking rather than from the file. Pedro switched the managed robots.txt off in
the Cloudflare dashboard; the live file is now exactly the repo's. The reasoning: this
is a small seller's marketing page, and a model that never read it cannot mention the
product when someone asks. **Do not turn the Cloudflare setting back on**, and when
checking what crawlers see, read the live URL, not the repo file — the two differed
for months without anyone knowing.

## Removed: the two old page versions

`index-v1.html` and `index-v2.html` sat in the repo root as "earlier versions kept
for reference". GitHub Pages serves everything in the root, so both were live at
`ssp3forte.com/index-v1.html` and `/index-v2.html` — reachable by anyone and
crawlable by Google, as duplicate content competing with the real page. Nothing on
the site linked to them. Deleted Oct 2026.

They are not lost: `git show c3aa77e:index-v1.html` and `git show c3aa77e:index-v2.html`
bring either one back. **Do not restore them to the repo root** — anything placed
there is published. A reference copy belongs in git history or outside the repo.

## Image weight

The ingredient photos are ~1250×1250 px files of up to 1 MB, and `.ingredient-img`
draws them in an **84×84 px** square. Until Oct 2026 the page shipped all of them at
full size, eagerly: **3.70 MB a visit, 3.4 MB of it those eight photos.** Measured in
Chromium with the network throttled, the page took **18.8 s** to finish loading on weak
4G. With 252px thumbnails and `loading="lazy"` the same page is **0.67 MB and ~2.4 s**,
scrolled end to end.

**This was never a Google problem, and it is worth being precise about that.** LCP was
1.0 s and CLS 0.019 before the change — both green — because the text paints at 0.8 s.
What it cost was the visitor's mobile data, which in Brazil is the market that matters,
and photos still arriving while they scroll.

Each `<img class="ingredient-img">` therefore carries:

```html
src="imgs/mini/03_selenio.jpg" data-full="imgs/03_selenio.png"
width="84" height="84" loading="lazy" decoding="async"
```

The lightbox reads `data-full`, so the full-size photo is fetched only when someone
clicks to zoom. `gen_lang_pages.py` rewrites `data-full` to an absolute path like it
does `src` — a relative one would break only on zoom under `/br/`, which is exactly
where nobody would notice.

```bash
python tools/gen_thumbs.py            # after changing or adding an ingredient photo
python tools/gen_thumbs.py --check    # fails if one is missing or out of date
```

It needs ImageMagick (`convert`), which a Windows checkout will not have — but the
thumbnails are committed, so it only has to run on a machine that has it, and only
when a photo changes. `imgs/mini/.fontes` holds each source's sha1 so `--check` can
tell a stale thumbnail from a current one; without it, replacing a photo and
forgetting this script shows the old picture with no error anywhere.

**The hero photo was inline base64 until Nov 2026** — a 51 KB `data:image/jpeg` string
inside the HTML, byte-identical to `frasco.jpg`, which the page already loads as the
favicon and in the three hero cards. Every page carried it as text, uncached, and it
was 28% of each page. It is now `src="frasco.jpg"`: pages went from ~185 KB to ~138 KB,
the hero is identical to the pixel. **Do not paste images into the HTML as base64.**

**Two orphans were deleted in the same pass**: `imgs/zinc.png` (a byte-identical copy
of `04_zinc.png`, referenced nowhere) and `imgs/03_beta_sitosterol.png`, left over
from the selenium swap. Together 1.9 MB, served publicly at guessable URLs for no
reason. `git show` brings either back.

## Structured data

`fonte.html` (and so every page) carries one JSON-LD block in `<head>`: an `Organization` (Naturalfarma),
a `WebSite`, and a `Product` with four `Offer` entries — the two EUR and the two BRL
prices. It is what lets Google show price and availability in the result itself.

**No `aggregateRating`, no `review`.** Those require genuine reviews marked up on the
page. The 2017 satisfaction survey is not a star rating, and fabricating one is
grounds for a penalty. `tools/check_prices.py` fails if either appears.

The company block is deliberately thin: name, URL, email, logo. **Naturalfarma's
registered address, phone and tax number are not documented anywhere in this repo**,
and are not on the page either. For a health product Google weighs who stands behind
the site heavily — it is a "your money or your life" category — so filling those in
is the single cheapest credibility gain available. Add them to the `Organization`
block and to the footer together.

## One URL per language

Since Oct 2026 the site is served at three addresses, not one:

| URL | Language | `hreflang` |
|---|---|---|
| `/` | European Portuguese, and the default | `pt-PT`, `x-default` |
| `/br/` | Brazilian Portuguese | `pt-BR` |
| `/en/` | English | `en` |

All three are built by `tools/gen_lang_pages.py` from **`fonte.html`**, which also
rewrites `sitemap.xml`. Each gets its own `<html lang>`, `<title>`, meta description
and canonical, the same full `hreflang` block, image paths made absolute (a relative
`imgs/…` under `/br/` would look for `/br/imgs/`), its `<body class>` already set,
and a `setLang()` call appended to the script — `setLang` also sets BRL pricing
and the order anchor, and duplicating that is how things drift.

**Each page carries only its own language** (Nov 2026). Until then all three pages
held the text of all three languages, hidden by CSS — Google read the Brazilian and
English text on the Portuguese page, and the three competed. The generator now cuts
every `[data-lang]` and `[data-lang-inline]` element that the page's body class would
hide, following the *CONTENT SWITCHING* CSS exactly (`FICA` in the script: `lang-br`
keeps the inline `pt` spans, not the `pt-only` ones), and drops the HTML comments —
internal notes and generator markers — while leaving `<script>` and `<style>`
untouched. 264 KB a page became ~185 KB. **The source stays one file with all three
languages, on purpose**: three hand-edited pages would be three places for the same
change, and the R$165 came from exactly that.

Verified before it shipped by serving the old and the new pages side by side in
Chromium: full-page screenshots at 1280px **identical to the pixel** for `/`, `/br/`,
`/en/`, `/en/?v=int` and `/` with the reais box ticked; visible text and the three
modals identical; no JS errors; the real form submitted in eight cases (PT, BR, EN,
INT, kits, Germany, US, Brazil on EN) sending byte-identical payloads and showing
identical totals; flags navigating `/` → `/br/` → `/en/` → INT in place → `/`.

**Run it last, and never edit its output.** `apply_modal.py` and `gen_blog_index.py`
rewrite `fonte.html`, which leaves the three pages stale — silently, since nothing
about a stale page looks wrong. `check_prices.py` regenerates all three in memory and
fails if any file on disk differs, which catches a stale page **and** a hand edit to
a generated one (that edit would vanish at the next run). It also fails if
`_config.yml` stops excluding `fonte.html`: published, the source would be a fourth
page competing with the other three. Each generated page opens with a comment saying
it is generated. The script itself refuses to write when a page lost the order form,
a modal or the hero, when another language's text survived, or when the `<div>`s no
longer balance.

**A JS lookup into another language's block now returns `null`.** Nothing did that
when this was introduced — `renderBlogCards()` already skipped missing grids, and
every other id the script reads sits outside the language blocks — but new code must
check for `null` the same way. The three-page comparison above is the test to rerun.

**The flags navigate between these URLs** (Oct 2026). They are real `<a href>`
elements — `/`, `/br/`, `/en/` — with `onclick="return irParaLingua(...)"` doing
the work. Two things this buys that the addresses alone did not: the URL now
matches the language on screen, so what a visitor copies, bookmarks or forwards
opens in the language they read (before, it always opened in European Portuguese);
and Googlebot follows the links from the home page to `/br/` and `/en/`, where
until now only `sitemap.xml` announced them — a page announced but linked from
nowhere counts for much less.

`irParaLingua()` switches in place instead of navigating when you are already on
the target page (EN ⇄ INT on `/en/`), and when `location.protocol` is `file:` — a
local copy has no `/br/` to go to (see *Checking your work*). Either way only if
the target language's text is on the page: on a generated page it is not, and
switching in place would leave it blank.

**INT has no URL, deliberately.** It is not a language: it shows the same text as
EN and only changes the payment options (`.lang-world` hides `.pt-payment-options`
and `.brl-toggle`). A second address with the same text claiming `hreflang="en"`
would compete with `/en/`, which is the exact problem per-language URLs were
introduced to solve. The INT flag therefore goes to `/en/?v=int` and applies the
variant there.

**A language switch must not count as a second visitor.** The flag link carries
the funnel session as `?s=…`, and the arriving page adopts it before sending its
`view`. `/stats` counts distinct sessions, so the repeated `view` folds into the
first — without this, a Brazilian landing on the pt-PT default and clicking BR
(the commonest path in the biggest market) would have halved the measured
conversion rate. The arriving page then strips `s` and `v` with
`history.replaceState`, keeping any other parameters (a campaign's `utm_*`), so
nothing of ours ends up in a shared URL or the history. The id is validated
against `/^[a-z0-9]{8,40}$/` before use. **Nothing is stored on the device, which
is what keeps the funnel free of a cookie banner** — do not "improve" this by
putting the session in `sessionStorage`.

The order anchor is remapped on the way (`#order` ⇄ `#encomenda`), so switching
language while reading the form lands on the form and not at the top of the page.


## Multilingual system

`fonte.html` carries three language variants switched via CSS class on `<body>`. **The published pages keep only one each** — the generator cuts the rest (see *One URL per language*) — so everything below describes the source:

| Class | Language | Flag | Button ID |
|---|---|---|---|
| `lang-pt` | European Portuguese | 🇵🇹 | `btn-pt` |
| `lang-br` | Brazilian Portuguese | 🇧🇷 | `btn-br` |
| `lang-en` | English (EU) | 🇬🇧 | `btn-eu` |

Default language on page load is **European Portuguese** (`lang-pt`).

**Block-level content** uses `data-lang="pt"` / `data-lang="br"` / `data-lang="en"` on wrapper `<div>`s — only the active language's blocks are `display: block`. PT and BR are **fully separate block variants** with genuine language differences (spelling, vocabulary, grammar — see below).

**Inline content** uses `data-lang-inline="pt"` / `"en"` — toggled with `display: inline` / `display: none`. BR shares inline text with PT (both show `data-lang-inline="pt"`); `body.lang-br [data-lang-inline="en"]` is hidden.

**PT vs BR language differences** applied throughout all content blocks:

| Feature | PT (European) | BR (Brazilian) |
|---|---|---|
| Spelling | extracto, afecta, eréctil, crónica, acção, contacto, optimizada | extrato, afeta, erétil, crônica, ação, contato, otimizada |
| Vocabulary | ácidos gordos, casa de banho, utilizadores, efeitos secundários, pretendida | ácidos graxos, banheiro, usuários, efeitos colaterais, desejada |
| Grammar | "a sua opção", "entraremos em contacto" | "sua opção", "entre em contato" |
| Tone | formal | direct, uses "você" |

When editing copy: every user-facing string must exist in all three variants (pt, br, en). Never add text to one language without adding the equivalents for the other two.

## Blog links per language

PT/BR point at problemasnaprostata.blogspot.com; EN/INT point at bph-prostate-enlarged.blogspot.com. That covers three places: the hero "Saber mais" / "Learn more" dropdown, the FAQ call-to-action, and the footer (the footer link is split with `data-lang-inline`). Check all three whenever either blog URL changes.

## WhatsApp

Added Nov 2026 at Pedro's request: **+351 969 658 376**. A round green button fixed at
the bottom-right of every page, opening `wa.me/351969658376` with a message already
typed in the page's language ("Olá! Tenho uma pergunta…" / "…uma dúvida…" for Brazil /
"Hello! I have a question…"), plus a plain "WhatsApp" link in the footer. Three
`<a class="whatsapp-btn">` with `data-lang-inline` `pt-only` / `br` / `en`, so the
generator leaves one per page. It is a link, not a widget script: nothing is requested
from WhatsApp until someone taps it, so the site still makes no third-party request and
needs no cookie banner. `z-index: 900`, below the menu (950) and the modals (999), so it
never covers an open window. The icon is the Simple Icons WhatsApp path (CC0).

It is not counted in the funnel: `/event` would need a new step name in the Worker.

## Contact emails

| Context | Email |
|---|---|
| PT/BR orders/contact | `encomendas@ssp3forte.com` |
| EN orders/contact | `orders@ssp3forte.com` |

Both addresses route to `leptix@gmail.com` via email forwarding.

## Order system (Cloudflare Worker)

The order form POSTs JSON to the Cloudflare Worker at `https://ssp3forte-orders.leptix.workers.dev`.

The Worker:
1. Validates the payload and identifies the product
2. Generates a sequential order number from its own counter in D1 — format `YYYYMMDD01`, `02`… resets daily (see *The order number* below)
3. Sends a **confirmation email to the client** (branded, in their language)
4. Sends an **internal notification** to `encomendas@ssp3forte.com` or `orders@ssp3forte.com` with a plain data table and an itemised value — bottles, kit discount, shipping, total

**The two emails are sent independently, and the internal one is the order record.**
Until Oct 2026 both were sequential `await`s inside one `try`, and `sendEmail`
throws on any non-2xx from Resend. So if the *customer's* confirmation failed —
most often because they mistyped their own address — the second send never ran,
`encomendas@` was never told, and the order vanished: the customer got a browser
`alert()` after filling 18 fields and left, and nobody knew it had happened. In
any visits-to-orders ratio that person is indistinguishable from someone who never
cared.

Now: the customer's confirmation is attempted first and its failure is captured,
not fatal. The internal notification is then sent regardless, and when the
confirmation failed it carries a red "é preciso contactá-lo" banner with the
address, the phone number if given, and the Resend error; its subject gains
"— CONTACTAR: confirmacao nao chegou". Success is returned when the **internal**
email succeeded, since that is when the order is safe, and the response carries
`confirmationSent: true|false`. Only a failing internal email returns 500 — that
is the one case where nothing is recorded and the customer should retry.
`#confirmWarn` in the page shows on `confirmationSent: false`, telling the
customer to check their address and that they will be contacted, so they do not
submit again and create a duplicate. **Do not put the two sends back in one
`try`.** Verified by running the Worker in Node against stubbed Resend failures
(none / customer / internal / both).

### Payment methods, and a price that was wrong in the email

**Since 30 Dec 2026 each form has one payment option**, at Pedro's father's request:
Portugal only "CTT envio à cobrança" (`ctt`), Brazil only bank transfer
(`deposito-br`). Bank transfer for Portugal and Pix for Brazil were removed; do not
bring them back unasked. The Worker keeps their labels for cached pages. What follows
about Pix is history.

**Pix was added for Brazil in Oct 2026**, as the first and pre-selected option, with
bank transfer kept below it. Until then the only Brazilian option was a bank deposit.
Pix is how Brazil pays now, and it did not exist when the Webnode store was selling
well there — so "the form used to convert and no longer does" may be less about the
form than about the country. **The customer is still contacted afterwards with the
key; no key is on the site or in the Worker.** Putting it in the confirmation email
would remove a round trip, and needs the key from Pedro.

**`shippingLabel` told Portuguese customers the wrong price.** It read `+€4,99` while
`SHIPPING.PT` and the form both said €5,99 — the R$165 bug again, in the same shape,
in a place `check_prices.py` did not look because it only read `PRODUCTS`. Fixed, and
`conferir_portes_do_worker()` now reads those labels, verified by putting the old
value back and watching it fail.

**An unknown payment or shipping value used to become "A confirmar".** Both label maps
fell back to that string, so adding an option to the site and forgetting the Worker
would have erased it from the order record with no error — the Pix option would have
arrived at `encomendas@` as "A confirmar". The fallback now shows the raw value, which
is ugly and true. **A site change that adds a payment option still needs
`cd worker && npx wrangler deploy`** to read nicely.

### The order number

**It comes from a counter in D1**, one row per day in the `contadores` table, bumped
with a single atomic statement:

```sql
INSERT INTO contadores (dia, n) VALUES (?, 1)
ON CONFLICT(dia) DO UPDATE SET n = n + 1 RETURNING n
```

One statement, so two orders at the same moment can never get the same number. The
table holds the day and a count, nothing about who ordered. Tested against real
SQLite: 1, 2, 3 on one day, back to 1 the next, and `schema.sql` run twice without
error.

**How it got here, because each step was a real failure.** The sequence used to come
from counterapi.dev. On 16 Oct 2026 it started answering 200 with valid JSON and no
`count` field, so the number came out `20261016undefined` — nothing threw, so the
`try/catch` saw nothing. Fixed by validating the value; but counterapi kept answering
without `count`, so from then on **every** order got the fallback, two random digits.
On 18 Oct one came through as `2026101851`, and Pedro's father read it, reasonably,
as the 51st order of the day. A random number that looks like a sequence is worse
than none. The counter moved into D1, which was already bound, and a third party left
the ordering path.

**If D1 fails, the number carries the time instead** — `20261018-1443`, HHMM in UTC —
which nobody will read as a count, and the internal email says so in a line under the
total. An order is never refused because of its number.

**On a fresh checkout or after this change, the table has to exist:**

```
cd worker
npx wrangler d1 execute ssp3forte-funnel --remote --file=schema.sql
```

Safe to run again — everything in it is `IF NOT EXISTS`. Until it has run, every order
gets the time-stamped number, which is the visible sign that it is missing.

### What the order is worth, in both emails

Asked for by Pedro's father in Oct 2026, for his own records. Under the data table:

```
3 × €29,95                €89,85
Desconto do kit (10%)     −€8,99
Subtotal                  €80,86
Portes                    €5,99
TOTAL                     €86,85
```

Brazilian orders end `TOTAL  R$567 + €9,00`, for the reason in *Pricing*, and the
shipping line reads `Frete`. An order with no shipping method — the English form has
none — gets **the figure the site showed it**: €9,00 for an English visitor (the
`isEU` branch of `updateTotal` always shows the rest-of-world rate), and otherwise
the site's own rule, Portugal or the rest by country, marked `(pelo país indicado)`.

**The customer's confirmation carries the same numbers** since Nov 2026, in their
language (`€29.95` in English). Until then it read "Envio: A confirmar / Total: €29,95
+ envio" — straight after the site had shown the customer the real total — and the
kit's "Preço unit." column said €80,86. It came to light in Pedro's test order of
2 Nov. A Brazilian confirmation adds one line explaining that the freight is in euros
and the final amount in reais follows when the order is confirmed; the site's note
under the total says the same thing (it used to promise the reais amount "no email de
confirmação", which the automatic email cannot give).

**The Brazilian confirmation is in Brazilian Portuguese** (Nov 2026). Brazilian
customers get `buildEmailPT`, and until then only the address heading changed — the
rest read "entraremos em contacto", "Com os melhores cumprimentos" and "O seu pedido
n.º". `ehBR(d)` (a `-br` product or a country containing "brasil") now switches the
greeting to "Olá,", the body to "entraremos em contato em breve", the subject to "Seu
pedido nº" and the sign-off to "Atenciosamente". Checked by submitting the real form
on `/`, `/br/`, `/en/` and `/en/?v=int` in Chromium, putting each captured payload
through the Worker and rendering the email: every total matched what the page had
shown.

**No price is written again for this.** `discriminar(d, p, lang)` parses the unit and
kit prices out of `PRODUCTS` and the shipping out of the `shippingLabel` text, which
are exactly the two places `tools/check_prices.py` already guards, and both emails
call it. Verified in Node against the real handler: a Portuguese bottle €35,94, a kit
to Spain €89,86, a Brazilian kit R$567 + €9,00, an English bottle €38.95 — and in the
browser the site shows the same €35,94 and R$210 + €9,00.

**The "o número leva a hora" line under the total** shows only when the number has
the `YYYYMMDD-HHMM` shape. Between 20 Oct and Nov 2026 it was tested with
`indexOf('-') > 0`, which every number passes because of the hyphen in `SSP3-Forte` —
so every internal email claimed the counter had failed. Now `/^\d{8}-\d{4}/`, checked
with D1 working and with D1 throwing.

### MBway was removed (Nov 2026)

At Pedro's father's decision. It was a third Portuguese payment option, "Pague por
MBway e envie o valor SEM portes", and nothing else on the form knew what it meant:
the shipping method stayed on "Correios registado à cobrança (+€5,99)", so an order
read *MBway, no shipping* and *cash on delivery, +€5,99* at once — which is how Pedro's
test order of 2 Nov arrived. The radio, the `updateTotal` branch, the label in
`paymentLabel` and the `€0,00` case in `discriminar` are all gone. A page cached from
before the change that still sends `mbway` arrives with the raw value and the normal
shipping, which is visible and harmless. **Do not bring it back without deciding what
it does to shipping.**

### Who the internal notification comes from

It used to go **from `encomendas@ssp3forte.com` to `encomendas@ssp3forte.com`** — the
same address. It works, and Resend reports "Delivered", but that mail is then
forwarded to a Gmail account, and Gmail treats mail that appears to come from the
mailbox's own owner differently: in Oct 2026 an order was thought lost because of it.
Searching `in:anywhere "Novo pedido"` finds them; the inbox alone may not.

The sender is now `SSP3-Forte <noreply@ssp3forte.com>`, distinct from the recipient.
**It falls back to the old address if Resend refuses the new one** — an unverified
sender would otherwise make the Worker return 500 and lose the order, which is the
exact failure mode this file already learned to avoid. Both attempts are logged, so
`aviso interno: o remetente noreply@ foi recusado` in the Workers logs means the
domain needs that address added in Resend. Verified in Node: new sender accepted (one
attempt), refused (two attempts, delivered by the old one, still 200 and `order_ok`),
and both refused (500 and `order_fail`).

### The order form has no spam protection

The only "order" the funnel recorded in Oct 2026 was **not an order**: a freelance
writer's pitch, with a Calendly link in the notes field, a Philadelphia address and a
product picked at random. It went through the whole funnel — view, form, submit — so
it was a person or a scripted browser, not a bare POST.

Nothing on the form stops this. A hidden honeypot field would turn most of it away
without troubling a real visitor, and it matters more than it looks: **spam inflates
the one number in the funnel that is supposed to mean a sale.** Not done yet; raised
with Pedro Oct 2026.

### Logs (Workers Observability)

Added Oct 2026. Before it there were no retained logs at all: an error showed up in
`wrangler tail` while that was open and was gone afterwards, which is useless when an
order fails and you find out hours later. `worker/wrangler.toml` now carries:

```toml
[observability.logs]
enabled = true
head_sampling_rate = 1
invocation_logs = true
persist = true

[observability.traces]
enabled = false
```

**It goes in the TOML, not in a JSONC file.** Cloudflare's docs show this block as
JSON; translate it. A second config at the repo root is what shipped a Worker with no
bindings in Oct 2026 — see *Deploying*.

Validated with `npx wrangler deploy --dry-run` on wrangler 4.151.1, which accepts
every key here with no warning. That check is worth something: dropping an invented
key into the same block makes it print
`Unexpected fields found in observability field`, so silence means the schema really
does know these.

**What this now retains.** `sendEmail` throws ``Error(`Resend ${status}: ${body}`)``
and both email failure paths `console.error` that message. When Resend rejects an
address it usually echoes the offending field, so **a customer's email address can end
up in the logs**, and with `persist = true` it stays there. The API key does not — it
travels in the `Authorization` header, not in the error body. The funnel was built to
store no personal data at all; this is a separate decision from that one, and it was
taken deliberately.

**Required Worker secret** (set via `wrangler secret put RESEND_API_KEY`):
- `RESEND_API_KEY` — from [resend.com](https://resend.com) dashboard

**To redeploy the Worker:**
```
cd worker
npx wrangler deploy
```

## Order funnel

Cloudflare Web Analytics counts page views and the site is one page, so it cannot
tell a visitor who reached the order form from one who bounced off the hero. The
Worker records the funnel itself instead, into a D1 database.

| Step | Recorded by |
|---|---|
| `view` | page load |
| `order_view` | `IntersectionObserver` on `#orderForm` at 20% |
| `form_start` | first `focusin` or `change` in the form |
| `submit` | submit handler, before the fetch |
| `order_ok` / `order_fail` | **the Worker**, not the page — so an outcome is never missed because the browser closed |

`GET /stats?t=<STATS_TOKEN>` returns an HTML funnel: counts per step, share of
total, drop-off from the previous step, a per-day table and the failure reasons
grouped. `?dias=N` changes the window from the default 30. Every count is
**distinct sessions**, not events, so a double submit counts once.

**The D1 database is provisioned** (`ssp3forte-funnel`, id in `wrangler.toml`).
What remains on a fresh checkout is the table and the token, from `worker/`:

```
npx wrangler d1 execute ssp3forte-funnel --remote --file=schema.sql
npx wrangler secret put STATS_TOKEN          # any long random string
npx wrangler deploy
```

The binding is `FUNNEL`, which is what `worker.js` reads as `env.FUNNEL`. Cloudflare's
own snippet after `d1 create` suggests `ssp3forte_funnel`; with that name the code
would not find the database. Do not rename it to match the snippet.

**Weekly email report.** A Cron Trigger (`[triggers] crons = ["0 8 * * 1"]`) — **Sundays**
08:00 UTC, not Mondays: Cloudflare numbers the weekdays from 1 = Sunday, which the
report of Sun 15 Nov 2026 confirmed — calls `scheduled()`, which emails `encomendas@ssp3forte.com` the funnel for
the last seven full days — Sunday to Saturday, up to yesterday — next to the
seven before it, so each row carries a percentage change rather than a bare number.
It sends nothing at all in a week with no events, and every failure path (no binding,
no API key, Resend down) logs and returns instead of throwing. Cron Triggers work on
the free plan. Verified in Node against a two-week fixture: 40 visits / 4 orders
against 50 / 3, every delta checked by hand.

**Privacy.** Nothing is stored on the visitor's device — no cookies, no
localStorage — and no IP, user-agent or email is written. `FUNNEL_SESSION` is a
random value in a JS variable, gone when the page closes, and exists only to link
the steps of one visit. That is why this needs no cookie banner. **Keep it that
way:** persisting that id, or storing an IP, turns this into something that needs
consent under the ePrivacy Directive.

**Measuring must never break an order.** `registar()` returns early without a D1
binding and swallows every error; `/event` always answers 204; the client's
`funnelEvent()` catches its own failures. Verified by running the Worker in Node
with D1 throwing and with D1 absent: the order still returns 200 with
`success: true`. Do not make any analytics write fatal.

`/stats` is a public URL, hence the token; without `STATS_TOKEN` set it returns
503 rather than serving openly. There is no rate limiting on `/event`, so the
counts are honest-but-forgeable — fine for reading your own funnel, not a metric
to defend.

**Country code in the order number** (`SSP3-Forte(PT)`) — the ISO code from the
`PAISES` table in `worker.js`: about thirty countries, each under its Portuguese and
English names, matched without accents or punctuation, so "Suíça", "U.S.A." and
"Guiné-Bissau" give `CH`, `US` and `GW`. **A country not in the table gives `INT`**;
the country as the customer wrote it is always in the email's data table.

Until Nov 2026 only six Lusophone countries were recognised. Anything else on the
English form became `EU` — an order from the United States arrived as `(EU)` — and on
the Portuguese form the first two letters of whatever was typed (`Suíça` → `SU`). Add
a country to `PAISES` when one turns up as `INT`. Tested against 34 spellings.

**Email routing:**
- PT/BR orders → to `encomendas@ssp3forte.com`
- EN orders → to `orders@ssp3forte.com`
- Both from `SSP3-Forte <noreply@ssp3forte.com>`, falling back to the recipient's own
  address if Resend refuses it — see *Who the internal notification comes from*

## Design tokens (CSS variables)

```css
--green-deep:  #0d3d2b   /* dark backgrounds, headings */
--green-mid:   #1a6645   /* buttons, accents */
--green-light: #2a9460   /* hover states */
--green-pale:  #e8f4ee   /* section backgrounds */
--gold:        #c9a84c   /* primary accent, CTAs */
--gold-light:  #f0e0a8   /* hover on gold */
--cream:       #faf8f3   /* page background */
```

Fonts loaded from Google Fonts: **Lora** (headings, serif) + **Source Sans 3** (body, UI).

## Navigation

**Language bar** — sticky top bar with four flags: PT 🇵🇹, BR 🇧🇷, EU 🇬🇧 and INT 🌐. They are links, not buttons, and they navigate to that language's URL — see *One URL per language*. Clicking BR also activates BRL pricing (equivalent to checking the BRL checkbox); the BRL checkbox itself only toggles currency and never navigates. It also carries an **Aviso Legal / Legal Notice** button that opens `#disclaimer-modal`.

**Top nav menu** (`#top-nav`) — fixed top-left hamburger button (☰) that expands **downwards into a compact vertical list**: Início/Home, Testemunhos/Testimonials, Encomenda/Order, Perguntas frequentes/FAQ, Artigos. Collapsed it is 38×34px — a gold button with green bars; open it is 178px wide on a `--green-deep` panel and grows to fit (`max-height: 280px`), animating `width` and `max-height`. Links are 13px. It sits at `top: 48px`, and at `top: 66px` below 600px, because the language bar wraps to two rows on phones and the button was covering the PT flag. Closes on link click or outside click. The Artigos/Articles entry is shown in every language, since `#artigos` now has an EN block too. Not hidden on mobile.

## Sections (in order)

1. Sticky language switcher bar (3 flags: PT, BR, EU)
2. `#top-nav` — sticky top-left hamburger nav menu
3. `#hero` — Hero: 3 CTA buttons (order → `#precos`, ingredients, Blog)
4. Social-proof bar
5. Symptoms grid
6. `#ingredientes` — Ingredients list (with lightbox) + sticky callout
7. `#testemunhos` — Testimonials
8. Video — "Ver em acção / Ver em ação / Watch in action"
9. `#precos` — Pricing cards (EUR and BRL toggle) — PT/BR have "O que este produto pode fazer" button
10. `#encomenda` / `#order` — Order form (submits via Cloudflare Worker → Resend email)
11. `#faq` — FAQ accordion — includes a blog CTA in every language, pointing at that language’s blog
12. `#artigos` — Blog articles grid, shown in all four languages: 6 of 16 drawn weekly for PT/BR, 6 of 7 for EN/INT (see below)
13. References section (scientific bibliography)
14. Footer

**Blog articles section** (`#artigos`) — a grid of articles rendered by JS, shown in **all four languages**. PT and BR draw from `BLOG_POSTS` (the Portuguese blog, problemasnaprostata.blogspot.com, pool of 16); EN and INT draw from `BLOG_POSTS_EN` (the English blog, **bph-prostate-enlarged.blogspot.com**, pool of 7). The three grids are empty containers `#blog-grid-pt` / `#blog-grid-br` / `#blog-grid-en`, all filled on load by `renderBlogCards()`; CSS shows only the active language’s. EN entries carry `tp`/`ep` only (no PT/BR split). **The pool contains only the seven articles written in September 2026** — none of the 24 legacy posts is featured any more. Six of the seven carry a photograph; the Vitamin D one takes the `sun` drawn cover. The card CTA is "Read article" for EN, "Ler artigo" otherwise.

**Weekly rotation** — `blogWeekSeed()` returns whole Monday-based weeks since the Unix epoch and seeds a mulberry32 PRNG, so the draw is deterministic: every visitor sees the same six articles all week and the set changes each Monday, with no server and no storage. `blogWeeklyPick()` draws `BLOG_WITH_IMG` (4) from the entries that have a photo and fills the remaining 2 from those without, so the grid is never mostly placeholders — the pool is split 8/8. Both section leads say the selection changes weekly ("A selecção muda todas as semanas" / "A seleção muda toda semana").

**The seven English articles (8–9 Sep 2026)** — *What actually happens when the prostate grows*, *PSA total and free PSA*, *Belly fat and prostate health*, *Coffee, caffeine and the prostate*, *Smoking, circulation and prostate health*, *Colour on the plate*, *Vitamin D and the prostate*. They were written for this site and published to the blog, and they **replaced the legacy posts in the site pool entirely**. The reason: none of the 24 legacy English posts passes the curation criterion — every one closes on a product pitch, and several carry claims far stronger than anything on the site ("The best Doctors in EUROPE prescribe this natural miracle to 80% of their prostate patients", "90% improvement in symptoms in 8-12 weeks", "SSP3-Forte can heals Naturally, there absolutely NO side effects"). The seven name no product, make no health claim, and close by pointing the reader at their doctor. **Keep that standard for anything added to the English blog or the EN pool.** Their photographs are Naturalfarma's own, reused from the Portuguese blog.

**English blog admin:** `pedrorbrandao@gmail.com` was promoted to administrator on 9 Sep 2026. The theme was changed from **Simple Pale** (a 2011-era template: narrow column, clipped title, tiny type) to **Contempo Light** — responsive, image-led, readable. No backup of the old theme was taken; Simple Pale is a stock theme and can be reselected from the gallery if ever needed. The 24 legacy posts are still authored by "Nutrition for Good" and are left untouched.

One thing deliberately *not* fixed: `What you must know about prostate problems` contains two `file:///C:/Users/Pedro/...` image references left by a Word paste. They are `height="1"` spacers inside VML conditional comments — invisible in practice, not the broken pictures they first appear to be. Editing a 221 KB Word-pasted body to remove two one-pixel images is not worth the risk of mangling the post.

**Why curated and not a live feed:** the blog's 2026 output (122 posts) is AI-generated SEO content — slug titles (`Toque-retal-exame-prostata`), a rigid "symptom list → target keyword restated → answer" template, batches of 10 posts published within 28 minutes, and several posts whose title field is empty with the title left as the body's first line. Pulling the feed live would surface that content. The 16 pooled articles are all pre-2024 and genuinely authored, chosen for educational value and for making no therapeutic claims about the product — several otherwise good posts were rejected only because they close with a product pitch (`O Gengibre e a saúde da Próstata`, `PRÓSTATA X CHURRASCO`, `Termos sobre a Próstata`, `Função da próstata`, `Próstata está no tamanho certo?`, all ending on "normalizando o PSA, o tamanho da próstata"). Deliberately excluded: `SSP3-Forte tem Antivirais` (immunity-against-viruses claim), `SSP3_Forte, perguntas e respostas` ("prevenir e/ou tratar a hiperplasia"), and `Onde adquirir o SSP3-Forte em Portugal` / `SSP3 Testemunhos (PARTE 2)` (contain third-party names, addresses, phone numbers and an email address).

To add an article to the pool: append one entry to `BLOG_POSTS` — `u` (url), `i` (image url, or `''` for the `.blog-card-ph` inline-SVG placeholder), `d` (date label), `tp`/`tb` (title PT/BR) and `ep`/`eb` (excerpt PT/BR). PT and BR strings must both be filled even when identical. Blogger thumbnails come from the feed (`/feeds/posts/default?alt=json`) at `/s72-c/`; swap that for `/s400/` (or `=s72-c` → `=s400`) for a usable size.

**All-articles list (`.blog-index`)** — under each grid, a plain list of *every*
article in that language's pool, generated by `tools/gen_blog_index.py` between
`<!-- BLOG INDEX xx -->` markers. Run it after adding an article to either pool;
it reads `BLOG_POSTS` / `BLOG_POSTS_EN` straight out of `fonte.html`, so there are
no titles duplicated by hand, and it is idempotent.

It exists for crawlability, not decoration. The grid above it is built by JS into
an empty `<div>`, so the article links do not appear in the HTML Googlebot reads
first — only the five links to the blog *home pages* did. The weekly rotation made
it worse: each article dropped out of the markup for weeks at a time. **In Sep 2026
the seven new English articles sat in "Crawled – currently not indexed" in Search
Console**, one of the seven aside; the dominant cause is that the blog has no
authority after years dormant, but the missing links were the part fixable from
this repo. Keep these links visible and real — hidden link lists are worth less and
read as manipulation.

For the record, the same Search Console report showed 10 pages as "Alternate page
with proper canonical tag" (Blogger's `?m=1` mobile variants) and 2 as "Page with
redirect" (old `http://` URLs). Both are correct behaviour and need no action.

**Card covers** — an entry with `i: ''` renders `.blog-card-cover` instead of a photo: a green gradient ground with a diagonal texture and a gold line icon, chosen by the entry's `k` key from `BLOG_COVERS` (doc, guide, flame, moon, dna, bike, sun, leaf, drop, heart, fish, cup, check, clock; unknown keys fall back to `doc`). `blogCoverGround()` hashes the URL into one of four gradient variants so neighbouring covers differ and a given post always looks the same. This replaced the single grey `.blog-card-ph` placeholder, which made the EN grid look broken because none of its posts has a photo.

**Info modal** (`#info-modal`) — floating overlay in all three languages (pt/br/en), opened from the hero "Saber mais" dropdown and the pricing-section button. Markup is generated by `tools/gen_info_modal.py`; edit that script and re-paste rather than hand-editing three blocks.

**Rewritten Sep 2026 at the client’s request.** The previous copy presented the product as a "remédio"/"tratamento" for a named disease and claimed effects on PSA, prostate size, urinary flow, nocturia, erection and spermatogenesis — none of which is on the authorised list under Regulation (EC) 1924/2006, and the medicinal framing exposed the product to being treated as a medicine by presentation. It also carried a structured comparison against prescription medicines listing their adverse effects, and the phrase "garante total segurança".

The current copy sells on what is verifiable: EU manufacture under GMP, ISO 22000 certification with batch control, the eight named ingredients (listed, never with claimed effects — botanical claims are still "on hold" in the EU), the satisfaction survey, how to take it, and lifestyle advice. **Do not reintroduce claims about PSA, prostate size, urinary symptoms, erection or fertility here.**

**Authorised claims, added Oct 2026.** A section "O que se pode afirmar" / "What may be
stated" now carries the three claims EU law permits for this formula, in their official
wording: zinc and normal blood testosterone, zinc and normal fertility and reproduction,
zinc and vitamin E and protection of cells from oxidative stress. They are the strongest
statements this product can legally make, and they are framed as *the only* ones
authorised — which is itself a credibility signal rather than a hedge.

**Confirmed against the label in Oct 2026**: zinc 10 mg (100% NRV), vitamin E 7 mg (58%),
selenium 34 µg (62%) — all far above the 15% an authorised claim requires. Selenium's claims
were added once the label settled the question: "o selénio contribui para a espermatogénese
normal", and selenium joins zinc and vitamin E on protection of cells from oxidative stress.
See *The label, confirmed Oct 2026* under **Ingredients**. If the formula ever changes so that
a nutrient falls below 15% NRV, its claims become unlawful and must come out.

The modal quotes **"perto de 9 em cada 10" / "close to 9 in 10"** of *users*, unqualified. That figure is the n=67 subgroup (regular use + no medication declared, 88.1%). The number for "users" without qualification is **81.3%** across all 290 respondents, and 81.1% for regular use alone. The unqualified wording was the client’s express decision in Sep 2026, taken after the discrepancy was put to him in writing three times; he stated the responsibility was his. Do not silently "fix" it — and do not extend it to new places without asking him. The full framing remains one click away in `#survey-modal`, which this modal links to. Older source text: `O que o SSP3-Forte pode fazer por Você.txt`.

**Survey modal** (`#survey-modal`) — floating overlay in all four languages (pt/br/en blocks; `lang-world` shows the `en` one), opened by `openSurveyModal()` from the second entry of the "Saber mais" / "Learn more" dropdown. Title: **"Estudo de satisfação a utilizadores"** (no year in the title — 2017 appears only in the small print). It reports the 2017 survey for the group of 67 respondents who declared regular use *and* declared no medication.

It is a **sales page, not a report**: donut at 88%, a 9-in-10 pictogram, the responses table (22 / 37 / 7 / 1 with bars), satisfaction by length of use, and a closing highlight on the 92% among users of more than a year. Constraints agreed with the client, do not undo them:

- The base of 290 questionnaires appears **only** in the small print at the very bottom, never in the body.
- The word "apenas" must not appear anywhere in the modal.
- **No comparison with the full sample in the body** — that analysis is internal.
- Confidence intervals and p-values are allowed, but only in the small `.sv-cap` / `.sv-fine` type.

The caption under the length-of-use table is a **selling line, not a caveat** ("Mais de metade deste grupo já tomava o SSP3-Forte há mais de um ano — e é nesse grupo que a satisfação é mais alta" — 38 of 67); the omitted 1-month band and the width of the intervals moved to the small print, at the client’s request. The `.sv-fine` block at the end carries everything else in 0.68rem grey: the 290 base, the 223 excluded questionnaires, the 81.3% across all respondents, the blank-field caveat behind "no medication", post-hoc selection with p=0.106, survivorship bias, the absence of a control group or baseline, and Regulation (EC) 1924/2006. **Anywhere "88%" or "9 in 10" appears outside `#survey-modal`, the two filters must appear in the same sentence.** The figure for all respondents is 81.3%; for regular use alone, 81.1%.

The markup is generated by `tools/gen_survey.py` (donut, pictogram and tables are computed there); edit that script and re-paste rather than hand-editing three language blocks. Numbers come from `satisfaction_dataset/Inqueritos (290), Mapa em 02102017.xls`, sheet "Dados Actualizados" — **not in the repo** (see *Working on another machine*); the figures are tabulated under *Survey figures*.

**Disclaimer modal** (`#disclaimer-modal`) — "Aviso Legal e Declaração de Responsabilidade" / "Legal Notice and Disclaimer", opened by `openDisclaimerModal()` from the language bar. Three hand-written blocks (pt/br/en) — **not generated**, unlike the other two modals, so the PT/BR spelling table above has to be applied by hand when editing it. It carries the supplement-law boilerplate (not a substitute for a varied diet, do not exceed the dose, keep away from children, not for under-18s or pregnant women, consult a doctor if medicated), the statement that the site's content is educational and does not diagnose or treat, that results vary, that any reference to urinary wellbeing or prostate comfort is to be read within the authorised-claims framework and is not a promise of results, and that testimonials are individual experiences. This is the page's legal backstop for the claims still outstanding under *Global review* — do not weaken it.

**"Saber mais" dropdown order** (`.hero-dropdown-menu`): product info modal → survey modal → Blog → free Ebook. The EN/INT block carries only the two modals.

**Hero CTA buttons** — font size 21px (scoped to `.hero-cta`). The order button links to `#precos` (pricing section), not `#encomenda`. The Blog button uses `.btn-blog` class (gold border, bold) to stand out.

## Who sells, and what the footer says

The operator is **PBRCB — Empresário em Nome Individual** (sole trader, not a company),
at Rua do Grupo I. Popular, n.º 19, 2650-205 Amoreira. That is the shop address, not a
home. `.footer-legal` carries it under the copyright line.

**The NIF is not on the page yet.** 153977574 — checksum valid, and it begins with 1,
so it is a *personal* tax number, not a company NIPC, because a sole trader has no
separate one. Decreto-Lei 7/2004 requires an online seller to publish denomination,
geographic address, contacts **and** tax number, so it is legally owed; it is held back
at Pedro's request while he decides, and goes in `.footer-legal` and the `Organization`
JSON-LD together when he says so.

Naming, for anyone who meets these for the first time: **Naturalfarma** is the trading
name used as distributor (and the domain naturalfarma.com); **VitaForce®** is a PBRCB
trademark registered at INPI in class 5, with "Nutritional Epigenetics" as its
signature. Neither VitaForce nor that signature appears on this site, and they were
deliberately left off rather than guessed into place.

Also noted and unresolved: a Spanish company, Products Reynolds Brand Import Export
S.L. (CIF B63099675), was previously assumed to be the entity behind the brand. **Its
Spanish tax number was revoked on 29 Jul 2020** (BOE-A-2020-8729), so it cannot trade
or hold a trademark. Nothing about it is published on the site and nothing should be.

## Testimonials

4 real testimonials sourced verbatim from the Naturalfarma blog: http://problemasnaprostata.blogspot.com/2013/10/faq-perguntas-e-comentarios-frequentes.html

| Author | Location | Key result |
|---|---|---|
| A. Arruda | SC, Brasil | 7–8h sleep, no nocturia, sexual function restored |
| Roberto A. | SP, Brasil | PSA dropped from 3,080 to 1.61 in 2 months |
| L. Santos | SP, Brasil | Prostate reduced to 30g, 1 bathroom visit/night |
| Herculano | Lisboa, Portugal | PSA stable at 1.4 at age 68 |

**Rules:** quotes must remain verbatim (original Brazilian Portuguese) in both PT and BR blocks. EN block is a faithful translation. Never paraphrase or adapt these quotes — they are real customer statements.

## Pricing

**2027 prices** (30 Dec 2026): the kit discount went from 10% to 7% in both currencies,
and the Brazilian bottle from R$210 to R$230. 7% off R$690 is R$641.70, rounded to R$642
because the site and the emails show reais without cents.
Older figures quoted elsewhere in this file (€80.86, R$210, R$567) are of their time.

### EUR prices
| Product | Price |
|---|---|
| 1 frasco / bottle | €29.95 |
| Kit 3 frascos / 3-bottle kit | €83.56 (saves 7% off €89.85) |

### BRL prices (R$) — shown when BR flag or BRL toggle is active
| Product | Price |
|---|---|
| 1 frasco | R$230 |
| Kit 3 frascos | R$642 (saves 7% off R$690) |

JS `PRICES` object: `{ '1x': 29.95, '3x': 83.56, '1x-br': 230, '3x-br': 642 }`

Shipping (EUR orders): Portugal €5.99, other countries €9.00. JS `SHIPPING` object:
`{ PT: 5.99, BR: 9.00, default: 9.00 }`.

**Brazil's shipping is €9 too, and that is not a slip.** It is quoted and charged in
euros and converted on the day, which is how Pedro's father prices it. So a Brazilian
order has a fixed price in reais and a shipping cost in euros, and there is no single
figure to show without inventing an exchange rate. **Do not put one in the code.** A
hand-written rate goes stale on its own with nobody watching, which is precisely how
the R$165 happened. The box therefore reads:

```
Produto   R$230
Frete     €9,00
Total     R$230 + €9,00
```

with a line under it saying the shipping is converted at the day's rate and the amount
in reais comes in the confirmation email. Until Oct 2026 both the shipping and the
total read **"a confirmar"** — thirteen fields asked of someone who did not know what
they would pay, which is a textbook reason to abandon an order.

A live conversion would give one number, but it means calling a third-party rate API
from the order page, on a site that today makes no third-party request at all and
needs no cookie banner because of it. That is a trade to put to Pedro, not to make
quietly.

## Order form behaviour

- **Nothing is pre-filled, in any language** (30 Dec 2026, Pedro's father: the
  pre-filled form confused customers). No default country, no `placeholder` examples,
  no radio already chosen. The payment and shipping radios are `required` instead, so
  an order cannot arrive without them. **Do not reintroduce defaults or placeholders.**
  A product is only selected if the customer pressed that product's order button.
- **Total box:** shows as soon as a product is chosen; on the Portuguese form it reads
  "€29,95 + envio" until a shipping method is ticked, never guessing from the country.
- **The Portuguese form ships to Portugal only** (31 Dec 2026). Its one payment option is
  CTT cash on delivery, which is not available abroad, so "Resto da Europa" was removed
  and a line under the shipping option sends other countries to the English form. The
  Worker keeps the `europa` label: it prices the English orders, which carry no method.
- **BR flag / BRL checkbox:** activates `brl-pricing` body class, switches pricing display to BRL. Both the flag button and checkbox are kept in sync.
- **Submit:** async fetch to Worker; shows success message on screen on success, alert with support email on failure

**The product list is built, not shown as written** (Oct 2026). The four `<option>`
elements are in the HTML — two in euros, two in reais — and the page used to show all
four to everyone: a Portuguese visitor saw prices in reais, an English one saw two
lines in Portuguese. Four choices where there are two, at the single click that decides
the sale. `aplicarOpcoesDeProduto()` now rebuilds the list for the active currency and
language, and switching currency keeps the choice (one bottle stays one bottle).

It is called from `setLang()`, from `toggleBRL()` — the currency checkbox changes the
currency without changing language, so the list follows `brl-pricing`, not the language
— and once on load, because **`/` never calls `setLang()`** and would otherwise be the
one page left with all four.

`ROTULOS` holds only the names. **The price comes from `PRICES`**; writing it again
there would be a sixth place for it to go stale, and the fifth already cost 54 days of
emails quoting R$165. `check_prices.py` fails if a currency symbol appears in `ROTULOS`.

**Labels are tied to their fields.** Every control has an `id` and its `<label>` a
matching `for`, which until Oct 2026 none of them had: tapping a label on a phone
focused nothing, and screen readers could not pair them. The four optional fields
(date of birth, postal code, state, phone — and the notes box) are marked
`(opcional)` / `(optional)`; marking the four optional rather than the six required
is fewer marks and tells the visitor what they may skip, which is the point.

**Date of birth is optional and nothing on the page says why it is asked.** It was
left in place because no one has said what it is for; if there is no reason, it is a
field to delete.

**Only the visible payment block counts.** The Portuguese and Brazilian blocks are
both in the form and share the group names `paymentMethod` and `shippingMethod`. Each
used to carry its own `checked` in the HTML — and a radio group can only have one, so
the browser kept the *last*: Pix and air mail, both in the hidden Brazilian block. On
18 Oct 2026 a customer in Entroncamento who never touched the payment choice arrived
as **"Payment: Pix"**. (Before Pix existed the same bug sent `deposito-br`, which read
plausibly enough that nobody noticed.)

There are no defaults any more. `sincronizarPagamento()` unchecks and disables every
radio that is not visible — a disabled input is neither submitted nor required. It runs
on load, at the top of every `updateTotal()` (which `setLang()` and `toggleBRL()`
already call) and once more in `submitOrder()`. **Do not put `checked` back on any of
these radios.**

The same pass found that the payment heading label had been wired to the **Notes**
box (`for="f-notes"`): the regex that added the `for` attributes ran, non-greedy but
across lines, from that heading to the notes field. Fixed, and every `label[for]` is
now checked to point at a control in its own `.form-group`.

**Still open in this form:** an EN/EU visitor is offered no payment method and no
shipping method at all — both blocks are Portugal-only or Brazil-only, so the order
reaches `orders@` with neither set.

## Deployment

Push to `main` → GitHub Pages rebuilds automatically. No CI, no build step. The `CNAME` file must remain at repo root. Worker changes need a separate deploy from `worker/`. Commands, the PowerShell gotcha and which wrangler config is live are all under *Working on another machine*.

## Global review, Sep 2026

A pass over all four language variants turned up defects that had been live for some time:

- **The English bibliography was broken.** It had 15 references against 16 in PT/BR: the Chen et al. 2025 zinc reference was missing, and `[8]` read "DOI to verify before publication" — an editorial placeholder that had shipped. Because one entry was missing, **every citation from `[9]` onwards in the English ingredient list pointed at the wrong paper.** Fixed; all three lists are now 16 and aligned.
- The "6ª" in the results callout was a shared element, so English read "6ª week". Now switched per language.
- The footer said © 2024.
- The product `<select>` carried both languages in one label ("1 frasco / 1 bottle — €29,95"). CSS cannot hide an `<option>` reliably across browsers, so `setLang()` relabels the two EUR options instead (`OPT` map).
- The English blog lead did not mention the weekly rotation, which it now does — the EN pool rotates too.
- The results callout quoted **Naturalfarma quoting itself**. It now cites the 2017 survey: "Mais de 8 em cada 10 utilizadores inquiridos declararam-se satisfeitos ou muito satisfeitos" — the unconditional 81.3% figure, attributed to a source rather than asserted by the seller.

**The five outstanding claims were resolved in Oct 2026**, on Pedro's instruction
after more than a month with no decision from the client. All five were therapeutic
or absolute claims with no basis under Regulation (EC) 1924/2006. What replaced them:

| Was | Is |
|---|---|
| H1 "Trate a Próstata, Evite a Cirurgia" / "Treat your prostate, avoid surgery" | "Cuide da Próstata, Naturalmente" / "Care for your prostate, naturally" |
| Proof bar "Sem efeitos adversos" / "No adverse effects" | "Bem tolerado na generalidade dos casos" / "Well tolerated in most cases" |
| Symptom card "— tratável com abordagem natural" | clause removed; the card describes the symptom |
| Callout "70% … SSP3-Forte ajudará." | the 70% stays, the promise goes |
| "Ingredientes com eficácia comprovada" / "proven efficacy" | "Ingredientes com estudos publicados" / "Ingredients with published research" |

The meta description went with them — it carried "Sem cirurgia, sem efeitos
secundários" — and now names what is verifiable: eight ingredients, EU manufacture
under GMP and ISO 22000.

"Estudos publicados" is the honest version of the old heading: there is a 16-entry
bibliography about the *ingredients*, which is not the same as proven efficacy of
the *product*. **Do not walk any of these back** without a written decision from the
client, and note the distinction that heading now draws.

**Untouched, and not part of this:** the "perto de 9 em cada 10" in `#info-modal`.
That is a decision the client took and owns — see the info modal section above.

## Ingredients

8 ingredients, each with a photo (`imgs/0N_*.jpg/png`), botanical name in italics, description, and superscript citation(s). PT, BR, and EN versions must all be kept in sync. Citation numbering follows the bibliography order below.

| # | Name (PT/BR) | Name (EN) | Image | Citations |
|---|---|---|---|---|
| 01 | Saw Palmetto *(Serenoa repens)* | Saw Palmetto *(Serenoa repens)* | `01_sawpalmetto.jpg` | [1,2] |
| 02 | Pygeum africanum | Pygeum africanum | `02_pygeum_africanum.jfif` | [3,4] |
| 03 | Selénio / Selênio | Selenium | `03_selenio.png` | [5] |
| 04 | Zinco | Zinc | `04_zinc.png` | [6,7] |
| 05 | Urtica dioica *(Urtiga)* | Urtica dioica *(Nettle)* | `05_urtica_dioica.png` | [8-10] |
| 06 | Semente de Abóbora *(Cucurbita pepo)* | Pumpkin Seed *(Cucurbita pepo)* | `06_semente_abobora.png` | [11,12] |
| 07 | Licopeno | Lycopene | `07_licopeno.png` | [13] |
| 08 | Vitamina E | Vitamin E | `08_vitamina_e.png` | [14] |

Bibliography has **14** references in PT, BR, and EN. Zinc refs: [6] Costello & Franklin DOI
`10.3390/biomedicines10123206`; [7] Chen et al. 2025 DOI `10.1016/j.jtemb.2025.127605`.
Selenium's [5] is Commission Regulation (EU) 432/2012 itself — for an *authorised* claim the
regulation is the source, and inventing a DOI for a paper nobody checked was the alternative.

### The label, confirmed Oct 2026

Per 2 / 3 capsules: Saw Palmetto 300/450 mg · Pygeum africanum 200/300 mg · Urtiga 200/300 mg ·
Semente de abóbora 20/30 mg · Licopeno 3,4/5,1 mg · Zinco 10/15 mg (100%/150% NRV) ·
Vitamina E 7/10,5 mg (58%/88%) · Selénio 34/51 µg (62%/93%).

**Beta-sitosterol was never a declared ingredient.** It had card 03, its own photo and three
Berges trials, and the label does not list or quantify it — while selenium, which the label
*does* declare at 62% NRV, appeared nowhere on the site. The three trials tested *isolated*
beta-sitosterol at a defined dose; what is in this product is whatever comes along with the
plant extracts, unquantified, so citing them here implied an equivalence that does not exist.
Card 03 is now Selenium, and beta-sitosterol is named where it is true — as a natural
phytosterol in the Saw Palmetto and Pygeum descriptions, with no number and no implied dose.

**The ingredient descriptions still carry therapeutic claims** — six of the eight say the
ingredient improves BPH urinary symptoms, nocturnal frequency or urinary flow. These are the
same category of claim removed from the info modal in Sep 2026, and botanical claims are "on
hold" in the EU, so none of them is usable. **This was put to Pedro in Oct 2026 and he chose
to leave them as they are.** It is his decision and it is recorded here rather than quietly
re-raised; do not rewrite them without asking him. The new Selenium card is the exception and
uses the authorised wording, because selenium is the one ingredient whose effect may legally
be stated.

## Key conventions

- All CSS lives inside a single `<style>` block in `<head>`.
- JS lives in a `<script>` block at the bottom of `<body>`.
- `font-size: 110%` on `html` and `font-size: 18px` on `body` set the baseline; don't shrink these.
- Ingredient images use a click-to-zoom lightbox (`#lightbox`).
- The `currentRegion` JS variable tracks `'pt'`, `'br'`, or `'eu'` — maps to body classes `lang-pt`, `lang-br`, `lang-en`.
- `setLang(region)` sets `body.className` to `lang-pt`, `lang-br`, or `lang-en` and syncs all UI state (BRL toggle, active flag buttons, order link href).
- The `#encomenda` section ID becomes `#order` when EN is active (swapped by `setLang`); the top-nav order link href is updated in sync.
- PT/BR-only features (info modal, "Saber mais" dropdown, blog CTA in FAQ) use `[data-lang="pt"]` / `[data-lang="br"]` blocks — invisible to EN visitors automatically.
- `.btn-blog` — special class on Blog buttons for visual emphasis (gold border, bold, hover fills gold).
- `.hero-cta .btn-primary` and `.hero-cta .btn-ghost` — font-size scoped to 21px; other buttons on the page remain at their own sizes.
