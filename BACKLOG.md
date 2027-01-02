# Backlog — non-content work

Everything here needs **owner sign-off** (per `CEO-CHARTER.md`). The agent finds, verifies,
scopes and proposes. The owner executes or approves.

Ordered by value ÷ effort. Discovered 2026-08-30 unless noted.

### Monthly review — 2027-01-01

**Closed this month:** **#74** (rank tracking resumed on its own on 2026-11-23; nothing to do). The product half of
**#81** is merged into **#86** (one Spinosaurus ask, not two); #81 now covers only the duplicate Hell Heron posts.

**Re-timed, not deleted:** the Christmas-window items (**#17, #22, #29, #30, #34**) missed the 2026 season. They still
matter, but the next deadline is **August 2027**, when Christmas content and listings need to be ready. Don't work
them before July.

**Still the top owner asks, in order:** #86 (Spinosaurus/Giganotosaurus/Carcharodontosaurus print), #72 (Valentine's
products, needs listing by mid-January), #60 (kids' shoe sizes), #25 (shipping policy page), #83, the socks retitle.

**New this month:** #89 (Acrocanthosaurus fact file errors), #90 (the 2027-01-01 scan).

### Monthly review — 2026-12-01

**Closed this month:** **#21**: a `dinosaur-pajamas` collection now exists (created 2026-11-09, 9 ACTIVE with
inventory). The routine can link it from here on, and its Day 5 post can be pointed at it when #62 is fixed.

**Catalog refresh 2026-12-01** (live Shopify, read-only): productsCount re-pulled for 100 collections. 33 grew and none
shrank (dinosaur-christmas 72 → 86, christmas sweaters 13 → 17, adult hoodies 53 → 58, dinosaur-gifts 56 → 61). There
are four new collections: `dinosaur-pajamas` (9), `dinosaur-sweatshirts` (16), `dinosaur-gifts-for-adults` (32, two
at zero stock) and `personalized-dinosaur-shirt` (3, 2 ACTIVE). Nothing new became empty. ACTIVE counts weren't re-paged
for the older collections, so check before linking (noted in `catalog.json`).

**New briefs delivered:** #76 (`content/rescues/2026-12-01-t-rex-facts-consolidation.md`) and #77
(`content/rescues/2026-12-01-internal-linking-url-swaps.md`). Both lead with a small first step.

**If the owner does five things in December, in this order:**
1. **Socks retitle** (`content/rescues/2026-10-02-dinosaur-socks-rewrite.md`): `dinosaur socks` peaks at 1,900 in
   December. The H1/title swap alone takes two minutes.
2. **#65 flying dinosaurs:** the page is now **#21 for `dinosaurs that fly` (27,100/mo, SD 23)**. One 301 redirect
   plus the brief.
3. **#76 T. rex facts:** approve the merge plan (two redirects), so the rewrite is done before the March ramp.
4. **#60:** kids' shoe sizes still can't be bought.
5. **#77 backpacks:** one footer line on 14 listings.

Everything else stands as written below.

---

## 0. ~~Christmas pajama line unpublished~~ ✅ RESOLVED 2026-08-30 — deliberate

Eight Christmas pajama products (4 adult $49.99–$59.99, 4 kids $49.99) sit in DRAFT with
zero inventory. Raised as urgent on 2026-08-30 because `dinosaur pajamas adult` peaks at
720/mo in December and the products were invisible to search.

**Owner's answer: they are in draft on purpose.** Closed — no action.

**Standing instruction for the agent: do not re-flag these.** If Christmas pajama content
gets queued, do not link to these products or assume they will be live. Point Christmas
content at the [`dinosaur-christmas` collection](https://jurassicapparel.com/collections/dinosaur-christmas)
(52 products) and `christmas-dinosaur-stockings` (15) instead.

## 1. Five collections have zero products 🔴 HIGH

| Collection | Products | Cost of leaving it |
|---|---|---|
| `dinosaur-masks` | 0 | **"dino mask" = 9,900/mo, SD 30.** Highest-volume unserved term we found. |
| `dinosaur-beanie` | 0 | "dinosaur beanie" is already a tracked project keyword |
| `hooded-dinosaur-blankets` | 0 | "hooded dinosaur blanket" is a tracked keyword; the standalone product does 31 visits/mo |
| `personalized-dinosaur-shirt` | 0 | "custom dinosaur shirt" $1.78 CPC, "personalized dinosaur gifts" $1.88 CPC — the most commercially valuable terms in the set |
| `dinosaur-dress-socks` | 0 | `dinosaur-socks` (36) and `dinosaur-socks-mens` (34) are stocked — likely just needs merging |

An empty collection page is worse than no page: it gets crawled, adds thin content to the
site profile, and converts nobody. **Either stock them or unpublish them.**

**Ask:** which of these can be stocked from existing suppliers? `dinosaur-masks` first —
9,900/mo is worth a real merchandising conversation.

## 2. Three duplicate collection pairs 🔴 HIGH

- `dinosaur-ornaments` **and** `dinosaur-christmas-ornaments` — both 9 products
- `dinosaur-christmas-pajamas` **and** `dinosaur-christmas-pajamas-1` — both 7 products
- `miscellaneous` **and** `all-misc` — both 13 products
- `dinosaur-throw-pillow` **and** `dinosaur-pillows-cases` — the same 11 products *(added 2026-10-01, see #36)*

These are near-certainly the source of Ubersuggest's **HIGH-impact** `have_title_duplicates`
and `duplicate_meta_descriptions` audit flags. Duplicates split link equity and make Google
pick a canonical for us.

**Proposal:** keep the better-named URL of each pair, 301 the other to it. The Christmas
pair matters most — resolve before the November season.

## 3. ~~One blog post is titled in Indonesian~~ ✅ RESOLVED — verified 2026-10-01

The live page now renders an English `<title>` and body (last edited 2026-02-22, so the
2026-08-30 finding most likely came from stale crawl data). The `-2` URL is the only published
copy; the original and `-1` versions are unpublished drafts, so there is no live duplicate.
What remains is folded into the **flying-dinosaurs rescue** (KEYWORDS.md): the `<title>` is cut
off at "…of the S" and there's no meta description of its own. This page now ranks #13–30 for
eight terms worth 5,400–27,100/mo each, so that rescue is worth doing.

## 4. Thin content flagged site-wide 🟡 MEDIUM

Ubersuggest's audit flags `content_count_words` at **HIGH impact**. This is the same root
cause as the entire rescue queue in `KEYWORDS.md` — 323 `dinosaur-facts` articles ranking
in positions 20–40 because they are too short to compete.

Not a single fix; it is the Play 1 programme in `STRATEGY.md`. Listed here so the audit
flag is traceable to the work that resolves it.

**Ask:** approve a standing arrangement for rewrite briefs, so each one doesn't need a
separate round trip. This is the biggest single lever on the business and it is currently
gated on approval latency.

## 5. Missing meta descriptions + title length issues 🟢 LOW

Audit flags: `meta_description_empty` (medium), `title_long` (medium), `title_short` (medium).

Low individually; worth a single batch pass rather than fixing one at a time. Bundle into
the first rewrite batch once #4 is approved.

## 6. Category question: party supplies 🟢 LOW — needs a decision, not a fix

`dinosaur birthday party supplies` (6,600/mo, SD 34) and `dinosaur party decorations`
(5,400/mo) are unserved. The store has a `dinosaur-birthday-party` blog with exactly
**1 article**, which suggests this was started and dropped.

**Ask:** was party goods deliberately abandoned? If it's still interesting, there's
~12,000/mo of demand adjacent to inventory we already carry (`dinosaur-flags`,
`dinosaur-posters`, `dinosaur-stickers`, `toys`). If not, say so and the terms get
permanently marked ⏭️ Skip so we stop re-surfacing them.

## 7. Daily Routine stalls on permission prompts 🔴 HIGH — infrastructure

**Corrected 2026-08-31.** The earlier version of this item said the Routine had no MCP
connectors because it was created through the API. That was wrong — I asserted it without
reading the trigger back. Reading `trig_012cPKMi3SWxBwrokr5QMJvr` shows Ubersuggest and
Shopify **are both attached** under `mcp_connections`. Klaviyo is not, and does not need
to be for this routine.

The real defect is permissions. The Routine fired 2026-08-31 at 11:44 UTC (7:44am EDT) and
produced **nothing** — no `updates/2026-08-31.md`, no article, no commit. Each firing
spawns a fresh session in the **default permission mode**, which prompts before every Bash
command and MCP call. The first action is `git clone`. That prompt has no one to answer it
at 7am, so the session hangs until the container is reclaimed.

Being listed in the trigger's `allowed_tools` makes a tool *available*, not *pre-approved*.
Those are separate gates, and only the second one matters here.

**Also found:** the trigger's outcome branch is `claude/wizardly-clarke` — an auto-generated
name, not `claude/lehigh-valley-routines-keywords-hvzg9g`. Work could land on the wrong
branch once the routine actually runs.

**Corrected again, same day, after the owner opened the Permissions tab.** It reads:

> ⓘ Claude created this routine, so it runs in Auto mode — connector calls are checked by a
> classifier

There is no mode selector. My previous instruction — "set a permission mode that doesn't block"
— described a control that does not exist here. The mode is locked *because Claude created the
Routine*, so it cannot be fixed by editing the Routine.

Auto mode never prompts a human. MCP calls go to a classifier; a denial tells the agent to stop
and ask the owner. At 7am nobody answers, and the run ends.

**Fix (owner): create the Routine yourself** from claude.ai → Routines → New. A human-created
Routine is not locked to Auto mode. Same schedule (`0 11 * * *`), same two connectors, outcome
branch `claude/lehigh-valley-routines-keywords-hvzg9g`, same prompt. Then delete
`trig_012cPKMi3SWxBwrokr5QMJvr` so they don't double-run.

`.claude/settings.json` (`docs/ROUTINE-PERMISSIONS.md`) is worth adding as defense in depth but
is **not** the fix — settings rules govern prompting, not the Auto-mode classifier.

**Known remaining gap after both fixes:** `articleCreate` runs through
`mcp__Shopify__graphql_mutation`, a tool name that covers every Shopify mutation including
product, collection and theme writes. Permission rules match tool names and cannot be scoped
to one mutation, so it stays in `ask` — the routine will draft and commit unattended but the
live publish will still wait for approval. See item #8 for the fix.

Full write-up: `docs/ROUTINE-PERMISSIONS.md`.

## 8. Publishing needs a narrow path that isn't `graphql_mutation` 🟡 MEDIUM

Same-day publishing is granted by the charter but cannot be automated safely today, because
the only tool that can create an article is also the tool that can rewrite the storefront.

**Fix:** `scripts/publish-article.py`, using a Shopify Admin API token scoped to blog article
write only, allowlisted as `Bash(python3 scripts/publish-article.py *)`. Strictly narrower
than allowlisting `graphql_mutation`, and it restores unattended same-day publishing.

Needs: a custom app in Shopify admin with `write_content` scope, the token in the Routine's
environment variables, and the script. Not built.

## 12. The blog is cannibalising itself on gift guides 🔴 HIGH — added 2026-09-05

Found while verifying today's target against live content. The `blog` blog holds **85
articles**. Twelve of them target the same commercial intent:

**Published, all live, all competing with each other:**

| Article | Published |
|---|---|
| The Ultimate Dinosaur Gift Guide: 25 Prehistoric Presents They Will Actually Love | 2026-01-28 |
| Dinosaur Valentines Day Gifts That Will Make Their Heart Go Rawr | 2026-02-03 |
| The Ultimate Guide to Dinosaur Gifts for Adults Who Never Outgrew Their Dino Phase | 2026-02-19 |
| Dinosaur Gifts for Girlfriend: Unique Ideas She'll Actually Love | 2026-03-07 |
| Dinosaur Christmas Gifts: The Ultimate 2026 Guide for Dino Lovers | 2026-03-07 |
| 25+ Dinosaur Gift Ideas for Every Prehistoric Enthusiast | 2026-03-10 |

**Plus six unpublished drafts on the same intent**, including four near-identical copies of
*"The Ultimate Guide to Dinosaur Gifts: 15 Prehistoric Presents for Every Fan"*.

Six live pages chasing `dinosaur gifts` (1,600/mo, SD 21, $1.10 CPC, 4,400 in December) means
Google picks one and the rest split the link equity. **This is a concrete, page-level instance
of the Day 1 finding that we rank for more and earn less.**

Duplicates are not limited to gift guides. Also live or drafted more than once:
*Flying Dinosaurs* (×3, one published), *Spinosaurus mirabilis / Hell Heron* (×4),
*Foskeia pelendonum* (**×2, both published**), *Doolysaurus* (×2), *Stegosaurus Facts* (×2,
one published), *Triceratops Facts* (×2, one published), *Dinosaurs for Adults* (×2),
*The Dinosaur Aesthetic* (×2), *Scientists Just Found a 2-Pound Dinosaur* (×2),
*Ultimate Dinosaur Birthday Party Guide* (×2), *Dinosaur Hoodie* guides (×2 drafts, plus a
stray `2026-02-22-dinosaur-hoodie-guide`).

There is also an article literally titled **"Test Post - DELETE ME"** sitting in the blog.

**Proposal:** one consolidation pass. For each cluster, pick the canonical URL (the one with
rankings — check `page_overview` before choosing), merge the best material into it, 301 the
rest, and delete the unpublished duplicates and the test post. Gated under the charter, so it
comes as a brief.

**Process change made today, no approval needed:** the queue is now checked against live blog
content before a keyword is written, not only against keyword metrics. The old queue was built
from Ubersuggest alone, which is how `dinosaur gifts` got queued as new content when six live
pages already served it.

**Update 2026-09-24 — the brief is written, and the risk is lower than assumed.**
`content/rescues/2026-09-24-dinosaur-gifts-consolidation.md` carries the full 1,909-word
replacement copy, link-checked, ready to publish on approval. (It exists because a second
session that day wrote the article before running the check above, and the check caught it —
the guard works.)

Ran the `page_overview` check this item asked for. The result removes the hard part:
`page_overview` returns `noData` for both generic guides, and **no gift-guide URL appears
anywhere in the domain's top ~180 ranking keywords by traffic** (`domain_keywords`, locId 2840,
2026-09-24). Six pages, twelve months, no rankings between them.

So there is **no incumbent ranking to protect**, and the canonical can be chosen on URL quality
instead. The brief proposes a clean `/blogs/blog/dinosaur-gifts` (none of the six is
exact-match), 301s from the three generic guides, and keeping girlfriend / Christmas /
Valentine's as separate intents with their own volume. December peak is ~10 weeks out; done in
the next fortnight it settles before the season.

## 13. Collections that are full of DRAFT products read as empty 🟠 HIGH — added 2026-09-05

`data/catalog.json` counts **all** products in a collection, published or not. Two collections
pass the link check while showing a customer almost nothing:

| Collection | Counted | Actually ACTIVE |
|---|---|---|
| `toys` | 30 | **0 — every one of the 30 is DRAFT** |
| `dinosaur-jewelry` | 6 | **1** |

`scripts/check-links.py` would have waved through a link to `/collections/toys`. It is not a
zero-product collection by the catalog's definition, but it is an empty page to a shopper and
to Google — the same defect as BACKLOG #1, hidden behind a number that looks fine.

**Two fixes, and they are separate:**

1. *Agent-side, no approval needed:* the monthly `catalog.json` refresh must record ACTIVE
   product counts, not total counts, and `check-links.py` should fail on an active count of 0.
   ~~Scheduled into the 2026-10-01 monthly routine.~~ **✅ Done 2026-09-24 — see #23.** Figures
   above independently re-confirmed the same day. Remaining: extend `active` counts from the 15
   verified collections to the whole catalog at the 2026-10-01 refresh.
2. *Owner:* decide what happens to the 30 drafted toys. `dinosaur toys` is a real term and
   the `dinosaur-toys` blog exists with 1 article. Either publish them or unpublish the
   collection. **Not urgent and not a re-flag of the Christmas pajamas (#0) — different SKUs,
   no prior decision recorded.**

## 14. Merchandising gap: no adult one-piece garment 🟡 MEDIUM — added 2026-09-05

Today's queued target, `dinosaur onesie adult`, had to be skipped because the catalog contains
no adult onesie. A product search across *onesie*, *jumpsuit*, *kigurumi*, *union suit*,
*romper* and *one-piece* returns nothing for adults.

What that costs, at US volumes verified 2026-09-05:

| Keyword | Avg/mo | October | SD |
|---|---|---|---|
| dinosaur onesie | 3,600 | **12,100** | 26 |
| dinosaur onesie adult | 1,900 | **6,600** | 25 |

Both are inside the winnable band for a DA-17 site, both peak hard in October, and both are
transactional. That is ~18,700 searches in October alone against difficulty we can beat, and
we cannot honestly write a word of it.

**Ask:** is an adult dinosaur onesie or union suit sourceable from any of the nine POD apps
already installed? If yes it is a strong October SKU and the content is ready to write. If not,
say so and both terms get permanently marked ⏭️ Skip so they stop coming back round the queue.

## 15. Two ACTIVE shoe products cannot be bought 🟠 HIGH — added 2026-09-23

*Dinosaur Stomp - Women's High Heels* (`womens-high-heels`) and *Dinosaur Skeleton - Women's
High Heels* (`dinosaur-skeleton-womens-high-heels`) are ACTIVE and sit in
`dinosaur-shoes-dinosaur-sneakers`, `dinosaur-shoes-womens` and `shoes-adult`. Unlike every
other shoe, they **track inventory, have 0 units, and are set to DENY overselling** — so they
show as sold out. Every other made-to-order shoe has inventory tracking switched off.

A shopper browsing the womens shoes collection hits two dead ends at $79.99 each. The listing
also says "Estimated shipping time is 2-4 weeks" — the same made-to-order wording as the
sneakers — which suggests the tracking setting is a mistake rather than a real stock-out.

**Ask (inventory is gated):** if the heels are still producible, switch off inventory
tracking to match the other shoes; if not, unpublish them. The Day 3 article does not mention
heels for this reason.

## 16. Shoe titles misstate their size range 🟡 MEDIUM — added 2026-09-23

Found while writing the shoes guide; all read from the live listings 2026-09-23.

| Product | Title says | Sizes actually offered |
|---|---|---|
| `splatter-dinos-kids-dinosaur-shoes` | "Kid's Dinosaur Shoes" | Women's + Men's only — **no kids' sizes** |
| `pastel-dinosaurs-kids-dinosaur-sneaker` | "Kids Dinosaur Sneaker" | Women's + Men's only — **no kids' sizes** |
| `tiny-dinos-blue-dinosaur-sneakers` | (in kids collection) | Kids' run starts at youth 1, not child 11 |

A parent who clicks "Kid's" and finds only adult sizes bounces. Both products are in
`dinosaur-shoes-for-kids`, so they also pad that collection with two shoes a child can't wear.

Also: *Color Your Own Dinosaur Shoe* still carries "(Currently experiencing delays)" in its
shipping copy twice. If the delay is over, that line is costing conversions; if it isn't, the
other listings are understating lead time.

**Ask (product copy is gated):** retitle or add kids' sizes to the two mislabelled sneakers;
confirm whether the "delays" note is current.

## 17. Live Christmas-gifts post links out to a third-party site 🟠 HIGH — added 2026-09-24

`/blogs/blog/dinosaur-christmas-gifts-the-ultimate-2026-guide-for-dino-lovers` (published
2026-03-07) — the only Christmas post on the blog — sends readers to **thebestchristmas.co**
with four outbound links ("check out The Best Christmas — they've got everything from gift
guides…"). It also recommends things we don't sell (excavation kits, replica skulls, museum
memberships), links only to `/collections/all`, `/collections/kids` and
`/collections/dinosaur-shirts` rather than to the 52-product `dinosaur-christmas` collection,
and repeats its closing footer paragraph twice, inside an unclosed `<ol>`.

Outbound links like these are usually a paid or swapped placement. Either way, the store's one
Christmas article is sending December traffic to someone else's site. It also belongs to the
gift-guide cluster in #12.

**Ask (editing live pages is gated):** do you know why the links are there? If not, remove
them. The Day 4 ornaments guide deliberately does not link to this post.

## 18. ~~Merchandising gap: no dinosaur Christmas sweater~~ ✅ RESOLVED 2026-10-18 (nine sweaters live; Day 35 post) — closed 2026-11-01

`dinosaur christmas sweater` — 720/mo avg, **2,900 Nov / 4,400 Dec**, SD 26, $0.15 CPC
(Ubersuggest, locId 2840, 2026-09-24). Checked as today's target; skipped on inventory. There
is no knit or "ugly" sweater in the catalog. The only Christmas crewnecks are two sweatshirts
(*T-Rex Winter Forest*, *Merry Little Rexmas*). A product titled *Ugly Dinosaur Sweater - Adult
Dinosaur Shirt* exists but is a **t-shirt**, and it's in DRAFT.

**Ask:** can one of the installed POD apps do an all-over-print "ugly sweater" style knit or
sweatshirt? If it can be listed by late October, the article is ready to write for November.

## 19. "Personalized" ornament has no visible personalization field 🟡 MEDIUM — added 2026-09-24

*Watercolor Dino Ornament - Personalized* ($17.99, ACTIVE) has a listing photo showing a name
("JESSICA") printed under the dinosaur, but the only options are **Shape** and **Design**. The
product page HTML contains no text input or `properties[...]` field. If no app injects one with
JavaScript, a customer cannot enter a name and will get the ornament without one.

**Ask (product settings are gated):** open the product page and try to add a name. If it isn't
possible, either add a personalization field or retitle the product and change the photo. The
Day 4 article describes it as a watercolor ceramic ornament and makes no personalization claim.

## 20. Mug priced lower in the larger size 🟢 LOW — added 2026-09-24

*T-Rex Winter Forest - Dinosaur Mug*: 11 oz $19.99, 15 oz $21.99, **20 oz $21.50**. Every other
Christmas mug is $23.99 for 20 oz. Probably a typo. Pricing is gated.

---

# Klaviyo — added 2026-08-30

Full findings in [`audits/2026-08-30-klaviyo.md`](audits/2026-08-30-klaviyo.md).
Klaviyo produced **$1,092.08 and 15 orders in the last 12 months** from 14,316 sends.

## K1. Abandoned Cart flow is damaging sending reputation 🔴 URGENT

12.77% flow bounce rate (790 bounces). One message, `SbKzEd`, bounced **695 of 1,798 sends
— 38.65%**, and drew the account's only spam complaints. Open rate 5.2% against the Welcome
Series' 32.4% on an overlapping audience.

A bounce rate this high risks account throttling and suppresses inbox placement for every
other email, including the Welcome Series that actually works.

**Diagnosis corrected 2026-08-31 by reading the flow config.** The earlier claim — that the
flow triggered on Added to Cart and lacked a purchaser exclusion — was **wrong**. It already
triggers on `Checkout Started` (`RWsZMn`) and already filters `Placed Order` = 0 since flow
start. Trigger and audience logic are fine.

The real problems:
1. **Smart Sending is OFF on all six messages** — no guard against over-mailing. One flag each.
2. **Five emails over eight days.** Emails 2–5 open at 4.6–5.6% and click at 0.0–0.3%;
   email #2 recorded **zero clicks in twelve months**.
3. **Discount ladder 10% → 10% → 15%** across emails 3–5, which trains repeat abandonment.
4. **An A/B test created 2024-09-11 has never run** — both variations show zero sends in
   12 months while the control took all 1,798.
5. **The 38.65% bounce is upstream, in Shopify.** Email #1 bounces at 38.65%, emails #2–5 at
   1.6–2.9% — the signature of a first send hitting invalid addresses that then get
   suppressed. Since the trigger is `Checkout Started`, every one of those was typed into
   the Shopify checkout. **That is bot or junk checkout traffic and no Klaviyo change fixes
   it.** Needs Shopify-side investigation: bot protection at checkout, and whether the bad
   checkouts share IP ranges, disposable email domains, or zero-value carts.

**Action:** pause the flow (owner, Klaviyo → Flows → `RsULBu` → Draft), then investigate #5
on the Shopify side. Rebuild spec: [`klaviyo/abandoned-cart-v2.md`](klaviyo/abandoned-cart-v2.md)
(structure) and [`klaviyo/abandoned-cart-v2-copy.md`](klaviyo/abandoned-cart-v2-copy.md) (copy).

**Built 2026-08-31:** flow **`Vc6TWN`** — *[DRAFT] Abandoned Cart v2 - 3 emails / 3 days* —
created via API in `draft` status (every action also `draft`, so it cannot send).
https://www.klaviyo.com/flow/Vc6TWN/edit

Structure verified: trigger `Checkout Started`, `Placed Order` = 0 since flow start, re-entry
once per 7 days, 4h → +20h → +48h, **Smart Sending on for all three messages**, UTM tracking
on. **All three emails now use the store's own design** — clones of the original templates
(`SCtH98`, `TaRvqm`, `X4dhEn`), attached as `SWKuvf`, `SCet7F`, `Yi28Sb`, all
`SYSTEM_DRAGGABLE` so they stay editable in the visual editor.

A first attempt hand-coded replacements without ever opening the originals. It was wrong:
the Liquid used `item.image_url` / `item.title` / `item.line_price` instead of Klaviyo's
Shopify syntax (`item.product.images.0.src|missing_product_image`, `item.product.title`,
`currency_format`), so the carts would have rendered **empty**; it had no empty-cart guard;
and `CODE` templates cannot be edited in the drag-and-drop editor. The originals also carry
a branded header, category nav, hero image, social links and Outlook compatibility.

Unverified claims written and then removed: *"adult pieces go 2XS to 6XL"* (true of one
product; a sample of twelve adult products runs S–XL or S–2XL, none reach 6XL), *"sizes never
sell out"* (contradicted by zero-inventory products), and *"a real person reads it"*.

Two deliberate placeholders remain, both visually flagged in the emails: the shipping window
in email 2 (the Shopify shipping policy body is **empty**, so nothing was invented) and the
coupon code plus discount percentage in email 3 (a commercial decision).

**Blocked on the owner:** add the email content, replace the placeholder shipping/returns
copy, add the temporary 180-day engagement guard in the UI, pause `RsULBu`, and investigate
the Shopify checkout junk traffic behind the 38.65% bounce.

## K2. No authenticated sending domain 🟠 HIGH

`get_sending_domains` is empty — all mail goes out on Klaviyo's shared infrastructure with
no DKIM/SPF on `jurassicapparel.com`. Reputation is pooled with every other sender on that
shared resource, and Gmail shows a "via klaviyomail.com" line under the sender name.

**Setup:** Klaviyo → Settings → Domains → add a sending subdomain (`email.jurassicapparel.com`).
Klaviyo emits 3–4 CNAMEs; add them wherever the domain's DNS lives (likely Shopify admin →
Settings → Domains). Then add a DMARC TXT record at `_dmarc.jurassicapparel.com`, starting
at `p=none` to monitor before tightening.

**Shopify IS the DNS host — proven 2026-08-31.** A TXT record added in Shopify's DNS panel
resolved publicly within minutes in both Google's and Cloudflare's resolvers. Shopify runs
its DNS service on Google Cloud DNS, which is why the registry shows
`ns-cloud-a1..a4.googledomains.com` — those *are* Shopify's default nameservers.

*Two earlier findings in this file were wrong and have been corrected: DNS is not in a
customer-owned Google Cloud project, and it is not managed at Squarespace. NS records and
SOA hostmasters identify infrastructure, not the control plane. Full detail and the
verification method: [`docs/DNS.md`](docs/DNS.md).*

**Status:** the `klaviyo-site-verification=XJSW3M` TXT at `@` is **done and live**.

**Blocker:** the four NS records delegating `email` to `ns1..ns4.klaviyo.com` cannot be added
— Shopify's DNS editor offers only A, AAAA, CNAME, MX, TXT, SRV. No NS type.

Two ways through:
1. **Ask Klaviyo support whether the CNAME-based sending domain setup is still available.**
   Avoids touching DNS hosting. Try this first — it costs one support ticket.
2. **Move DNS to Cloudflare** — [`docs/DNS-MIGRATION-RUNBOOK.md`](docs/DNS-MIGRATION-RUNBOOK.md).
   The switch is Shopify's own **Change** button under Settings → Domains → Nameservers.
   Registration does not move. ⚠️ Cloudflare proxies new records by default; the apex A,
   apex AAAA and `www` must all be set to **DNS only** or Shopify's SSL breaks.

**The From address does not change.** An email carries two sender identities: the *header
From* the recipient sees, and the *Return-Path / DKIM domain* that SPF and DKIM check. The
sending subdomain only sets the second. Recipients still see
`Jurassic Apparel <john@jurassicapparel.com>`.

This passes DMARC because alignment defaults to **relaxed**, which accepts any subdomain of
the same organizational domain — `email.jurassicapparel.com` aligns with
`jurassicapparel.com`. **Do not set strict alignment** (`adkim=s` / `aspf=s`); that is the
one setting that would break it.

Adding these CNAMEs does not touch the root domain's MX records, so mail to
john@jurassicapparel.com keeps arriving exactly as now, and replies still route via Reply-To.

Use a subdomain rather than the root deliberately: it isolates marketing sender reputation
from business email, so a bad campaign cannot damage supplier and customer correspondence.
Prefer `email.` or `send.` over `mail.`, which is likelier to collide with an existing record.

**Downgraded from URGENT to HIGH on 2026-08-30.** The strict Google/Yahoo SPF+DKIM+DMARC
mandate binds senders at 5,000+ messages/day; at ~1,300 subscribers we are well under it,
so this is an optimization rather than a compliance problem. K1 is the real emergency.

**Sequencing — this matters.** A new sending domain starts with zero reputation, and the
first sends on it set how mailbox providers judge us. Do NOT authenticate and then mail the
full list: that burns a fresh domain on the same dead addresses bouncing today.

Correct order: **fix K1 → clean the list (K3) → authenticate → send to the engaged segment
first**, ramping volume over ~2 weeks. Doing it backwards wastes the exercise.

## K3. No suppression on any campaign 🔴 HIGH

Every campaign has `excluded: []`. Sends have gone to *Preview List* (Klaviyo's internal
default) and *SMS Subscribers* (a phone list). *Old List Upload* appears in 5 campaigns; the
March 2026 send including it bounced at **20.87%**.

**Action:** build an "Engaged 90 day" segment and send only to it until reputation recovers.

## K4. Zero segments exist 🟠 HIGH

The segments API returns an empty array. Every campaign is a full-list blast. Build:
engaged 30/60/90, customers vs never-purchased, VIP, unengaged 180+ (suppress), and category
interest (kids / adult / accessories).

## K5. No campaign sent since 22 March 2026 🟠 HIGH

Five campaigns in twelve months, none in over five months. Best performer of the year was
"T-Rex Diet Facts" (33.9% open, 2.10% click) — our own blog content, beating the promotional
sends. Restart at 2–4/month, content-led.

## K6. Missing flows 🟠 HIGH

Seven flows exist; three are shipping notifications and one is a two-year-old draft.
Missing entirely: **post-purchase** (the expensive gap for a repeat-purchase apparel brand),
back-in-stock, second-purchase/cross-sell, sunset, price drop, birthday/VIP.
The **Customer Winback** flow has been in draft since Sept 2024.

## K7. Back-in-stock subscriptions collected but unserved 🟠 HIGH

`Subscribed to Back in Stock` is live and collecting; no flow exists to notify anyone.
Compounds with the out-of-stock inventory found in the storefront audit (kids' sneakers,
Mamasaurus tees). Customers are asking to be told and nothing tells them.

## K8. Browse Abandonment fired 15 times in a year 🟠 MEDIUM

Opens at 35.7% when it fires, so the message is fine — the trigger isn't. Note `Viewed
Product` comes from the API integration rather than Shopify; verify Klaviyo's onsite
JavaScript is installed and firing on product pages.

## K9. SMS delivering ~14–24% 🟡 MEDIUM

Shipping flows deliver 15–24 messages per ~100–132 recipients. That pattern means A2P 10DLC
registration is incomplete or rejected. No SMS marketing campaign has ever been sent.

## K10. Product catalog not synced 🟡 MEDIUM

`get_catalog_items` is empty. No dynamic product blocks, no recommendations, no reliable
product imagery in cart/browse emails.

## K11. List growth apparatus is one un-optimized popup 🟡 MEDIUM

~1,300 subscribers. The Email Popup has not been edited since 10 Sept 2024 and has no A/B
test. A "Black Friday deals" form has been in **draft since 11 Sept 2024** — two Black
Fridays have passed.

---

# Unit economics — added 2026-08-31

## 9. No cost of goods recorded on any variant 🔴 HIGH — blocks all profit reporting

`inventoryItem.unitCost` is **null on every product variant** — checked 100+ across sneakers,
stickers, mugs, blankets and dog beds. Not one has a cost.

**Consequence:** Shopify's native profit reports are blank, and the question "am I making
money" cannot be answered from the store's own data. It had to be reconstructed by hand
(`audits/2026-08-31-unit-economics.md`), and even then the answer is a range — roughly
break-even to ~$5,400/yr — rather than a number.

Print-on-demand makes this awkward: nine fulfilment apps are installed (Printful, Printify,
Subliminator, Gooten, JetPrint, AOP+, Pillow Profits, teelaunch, DSers), each with its own cost
sheet, and cost varies by size and print placement.

**Fix:** set `unitCost` on the top ~20 sellers first — about an hour, and captures most of the
value since the tail contributes little. Full catalog is an afternoon. After that Shopify
reports gross profit per order natively, forever.

Owner action — the agent cannot do this (product writes are gated by the charter).

## 10. 30 apps installed; subscription cost unknown 🟠 HIGH

`AppSubscription` is scoped to the querying app, so app spend is not readable through the API.
It has to be read from **Settings → Billing**.

At $1,323/month of revenue, every $130/month of app spend is 10% of the top line. Nine POD apps
are installed but the store cannot plausibly be using all nine — each redundant one that
carries a monthly fee is pure loss.

**Fix (owner, ~10 minutes):** open Settings → Billing, total the monthly charges, and cancel
any POD app not actively fulfilling orders. Record the total in
`audits/2026-08-31-unit-economics.md` so the profit range collapses to a number.

## 11. Returns are 8.9% of gross — $1,524.71/yr 🟠 HIGH

Against a published policy of made-to-order, **ALL SALES FINAL**, replacement only for damage
or misprint. On print-on-demand a return is a total loss: supplier paid, item shipped, customer
refunded, product unresellable. Roughly **$840 of goods cost destroyed** on top of the refunded
revenue.

Either the policy is not being enforced, or there is a real quality/sizing problem generating
genuine damage claims. **Read the actual refund reasons on the 12 months of returns** — this is
the largest recoverable leak visible in the data.

---

*Items 21-24 discovered 2026-09-24 while verifying sleepwear inventory for the `dinosaur pajamas`
article. Logged by a second run on the same day as items 17-20; the two sets do not overlap.*

## 21. ~~No `dinosaur-pajamas` collection exists~~ ✅ RESOLVED — collection created 2026-11-09 (9 ACTIVE), verified 2026-12-01 — added 2026-09-24

`dinosaur pajamas` is **1,600/mo, SD 17, $1.57 CPC** (Ubersuggest, locId 2840, 2026-09-24),
peaking at 2,900/mo in December. SD 17 is the joint-lowest difficulty of anything with real
volume in `KEYWORDS.md` — the same difficulty as `dinosaur shirt`, which the rescue queue
calls the best single opportunity in the repo. The $1.57 CPC is the **highest of any keyword
in the entire queue**.

The store already ranks **#14** for it on a single product page
(`/products/realistic-jurassic-adult-dinosaur-pajamas`, 59 est. clicks/mo) at DA 16 — and a
DA-18 competitor sits at #4 on this SERP, so page 1 is reachable.

There is no collection page for it. The three ACTIVE sleepwear SKUs are scattered:

| Product | Price | Sizes | Status |
|---|---|---|---|
| Realistic Jurassic – Adult Dinosaur Pajamas | $49.99–$58.99 | 2XS–6XL | ACTIVE |
| Dino Fossils – Adult Dinosaur Pajamas | $50.00–$58.47 | 2XS–6XL | ACTIVE |
| Frosted Dino Cookie – Women's Pajama Shorts | $31.99–$33.99 | XS–2XL | ACTIVE |

**Fix (owner, ~10 minutes):** create a `dinosaur-pajamas` collection holding those three
products. A commercial collection URL is a far better ranking asset for a transactional term
than a single product page, and today's article is written to link into it the moment it
exists. Collection creation is gated by the charter, so the agent cannot do this.

## 22. Two duplicate `dinosaur-christmas-pajamas` collections, both storefront-empty 🟠 HIGH — added 2026-09-24

Two collections with the **identical title** "Dinosaur Christmas Pajamas":
`dinosaur-christmas-pajamas` and `dinosaur-christmas-pajamas-1`. Each lists 7 products, and
every one of those products is DRAFT with 0 inventory — so **both collections render empty to
customers** while still being crawlable.

This is almost certainly feeding the HIGH-impact duplicate-title and duplicate-meta flags in
the Ubersuggest site audit (see item 2).

Note this is *not* a re-flag of BACKLOG #0. The products being in draft is the owner's
deliberate decision and stands. The problem is that two duplicate, customer-facing, empty
collection pages exist regardless.

**Fix (owner):** delete or merge the `-1` duplicate; leave the primary alone unless the draft
decision changes.

**Agent side — done 2026-09-24:** both handles were moved into
`empty_collections_do_not_link` in `data/catalog.json`, so `scripts/check-links.py` now blocks
any article that tries to link them. Verified failing.

## 23. `check-links.py` counted products without checking publish status 🟠 HIGH — added 2026-09-24

The link checker read product *counts* from `data/catalog.json` and passed any collection with
a count above zero. `dinosaur-christmas-pajamas` has a count of 7 and would have passed — while
rendering as an empty page to every customer who clicked through.

The standing rule "never link a collection with zero products" was therefore enforceable only
against collections that were empty in the catalog snapshot, not against collections that are
*effectively* empty because their members are unpublished or out of stock.

**Fixed 2026-09-24** for the two known cases by blocklisting them. **Still open:** the weekly
`data/catalog.json` refresh should count only ACTIVE products, so this class of bug cannot
recur silently. That is an agent-side fix and is scheduled into the Monday routine.

**Also fixed 2026-09-24, independently and more generally — the "still open" half above is
done.** A concurrent run hit the same bug from the gifting side and implemented the structural
fix rather than blocklisting case by case:

- `data/catalog.json` now carries a `draft_heavy_do_not_link` list **and** verified `active`
  counts per collection.
- `scripts/check-links.py` fails on any blocklisted collection and prints "N live / M" wherever
  an active count is recorded. Regression-tested: `/collections/toys` now fails the check.

ACTIVE counts verified live 2026-09-24 for the 15-collection gifting set: `toys` **0 of 30**,
`dinosaur-jewelry` **1 of 6**, `dinosaur-christmas` 43/52, `dinosaur-ties` 7/9,
`dinosaur-stickers` 29/31, `dinosaur-socks` 35/36; the rest fully active. This independently
confirms #13's figures.

Two runs finding this bug the same day, from opposite ends of the catalog, is the argument for
the structural fix over per-case blocklists. **Remaining:** extend `active` counts from the 15
verified collections to the whole catalog at the 2026-10-01 refresh.


## 24. `Dino Nuggies – Women's Pajama Shorts` is DRAFT while its sibling is ACTIVE 🟡 MEDIUM — added 2026-09-24

`dino-nuggies-womens-pajama-shorts` sits in DRAFT with 59,994 units of inventory available,
while the near-identical `frosted-dino-cookie-womens-pajama-shorts` is ACTIVE and selling.
Same garment, same price band ($31.99).

This is not covered by BACKLOG #0 — it is not a Christmas product — so it looks like an
oversight rather than a decision. Publishing it would double the pajama-shorts range at zero
cost, ahead of the Nov–Dec sleepwear peak.

**Fix (owner, ~2 minutes):** set the product to ACTIVE, or confirm the draft is intentional so
the agent stops surfacing it.
## 25. The shipping policy page is empty 🔴 HIGH — Q4 conversion risk — added 2026-09-24

`shopPolicies` returns `SHIPPING_POLICY` with an **empty body**. The store publishes a shipping
policy page with nothing on it.

The refund policy by contrast is thorough and clear (made-to-order, **all sales final**,
replacement or refund for damage or misprint, request within 30 days, item unused and in
original packaging) — so this is a gap, not a pattern.

It matters most right now. These are made-to-order products, so the customer's real question in
November and December is "production time *plus* shipping time — will it arrive by the 25th?"
Days 3 and 4 both had to derive order-by dates from individual listings' shipping estimates
because the policy page says nothing. Every visitor who goes looking for that answer finds a
blank page and leaves.

**Fix (owner, ~15 minutes):** Settings → Policies → Shipping policy. Even a rough production +
transit range beats an empty page, and it would let the blog cite one source instead of
reverse-engineering dates per product.

## 26. Three different contact addresses across the legal pages 🟢 LOW — added 2026-09-24

The privacy policy gives `john.honochick@gmail.com` (a personal address) alongside the LLC's
registered address; the Contact policy gives `john@jurassicapparel.com`; the terms of service
give `info@jurassicapparel.com`. Three addresses, one personal, on the pages customers read
when deciding whether a store is legitimate.

**Fix:** use the domain address consistently.

## 27. The Routine fires multiple times a day, and the runs collide 🟠 HIGH — infrastructure — added 2026-09-24

**Three scheduled runs fired on 2026-09-24.** Day 4 published the ornaments guide; two further
runs each started on a stale clone, each researched a keyword, each wrote a full article, and
each then discovered on `git push` that the day was already done.

Nothing was lost — both later runs caught it and neither published, so the one-article-a-day
rule held. But the cost is real:

- **Two full articles written for one publishing slot.** One became a gated brief
  (`content/rescues/2026-09-24-dinosaur-gifts-consolidation.md`), one became tomorrow's post.
  Salvageable, but by luck rather than design.
- **Three-way merge conflicts** in `KEYWORDS.md`, `data/keywords.json`, `data/catalog.json`,
  `BACKLOG.md` and `updates/2026-09-24.md`, all resolved by hand.
- **Duplicate backlog numbering** — two runs independently filed a `check-links.py` item as #23,
  and two independently found the draft-collection bug. Merged, but it is a sign of the pattern.
- **Wasted Ubersuggest quota**, three sets of overlapping keyword pulls in one day.

The root cause is not visible from inside a session: it is either several schedules pointing at
the same prompt, or one schedule retrying. `docs/ROUTINE-PERMISSIONS.md` already documents the
permission-prompt stall, and a stalled run that gets retried would produce exactly this.

**Ask (owner, ~5 minutes):** open the Routine settings and confirm how many schedules target
this prompt. If there is more than one, delete the extras. If there is one that retries, the
stall in #7 is the thing to fix.

**Agent-side mitigation, already in effect:** every run now starts with
`git fetch && git pull` before reading the queue, and checks `updates/` for today's date before
writing. That turns a collision into a cheap no-op instead of a wasted article.

## 28. ~~`md-to-shopify.py` needs the `markdown` package~~ ✅ CLOSED 2026-11-01 — merged into #54 (use `python3 -m pip install -r requirements.txt`)

On 2026-09-25 the publish step failed with `ModuleNotFoundError: No module named 'markdown'`
until I ran `pip install markdown` by hand. Every fresh Routine container will fail the same
way. **Fix:** add `pip install markdown` to the Routine environment's setup script, or have the
script fall back to a clear error that names the install command. It costs a minute per run
now, but a run that doesn't know the fix could mark the day blocked.

## 29. All 15 stocking listings promise a "personalized stocking" that can't be personalized 🟡 MEDIUM — product copy — added 2026-09-26

Every listing in `christmas-dinosaur-stockings` says *"we create your personalized stocking
with care"* in its shipping block, but none of them has a name field or any personalization
option (one variant each: `13" × 19.3''`). A shopper who searches "personalized dinosaur
stocking" and lands here will expect a name on the cuff. Same pattern as #19 (the ornament).
**Fix (owner, product copy — gated):** change "personalized" to "custom-printed" in the shipping
block, or add a personalization field. The Day 6 article says plainly that no name option exists.

## 30. Stockings ship in 10–30 business days — the longest window in the Christmas range 🟠 HIGH — Q4 conversion risk — added 2026-09-26

The stocking listings quote **2–5 business days production + 10–30 business days shipping**
(12–35 door to door) against 3–8 for the pajamas and 3–6 for the ornaments. Working back from the
slowest estimate, a stocking for Christmas Eve must be ordered by **November 3**; the search peak
(1,900/mo) is November–December, so much of the demand arrives after the safe window closes.
**Asks (owner):** (a) check whether the print provider offers a faster shipping tier for this
product and whether 30 days is still accurate; (b) consider an order-by line on the collection page
(collection copy is gated). The Day 6 article carries the order-by dates.

Also noted, not a bug: *Merry Christmas* is $33.55 while the other 14 are $34.99. Probably a
leftover price; worth a glance.

## 31. No birthday (non-Christmas) dinosaur wrapping paper — half the keyword's demand is unserved 🟡 MEDIUM — merchandising — added 2026-09-27

`dinosaur wrapping paper` does 1,600/mo on average, and the curve has a year-round floor of
**880–1,600/mo** (Jan–Oct) before the Christmas spike (Nov 2,400, Dec 4,400; Ubersuggest locId
2840, 2026-09-27). That floor is birthday wrap. All six products in
`dinosaur-christmas-wrapping-paper` are Christmas prints, so for ten months of the year the Day 7
article can only tell searchers we don't have what they want.
**Ask (owner, catalog — gated):** list two or three non-seasonal dinosaur wrapping papers
(e.g. a birthday print, a plain T. rex pattern) on the same blank as the Christmas range. The
print provider and product template already exist, so this is design work, not sourcing. Once
listed, the article gets a birthday section and the page earns all year.
Also noted: the Christmas listings' own copy says the paper is "ideal for birthdays", which a
Santa-hat print isn't. Product copy, gated.

## 32. Mug catalog: a mis-typed color-changing mug, inconsistent prices, and no care info 🟡 MEDIUM — catalog / product copy — added 2026-09-28

Found while counting mugs for the Day 8 article (live Shopify, 2026-09-28):

- **Raptor Watching – Disappearing Dinosaur Mug is typed `Mug`, not `Mug - Disappearing`**, so the
  smart collection `disappearing-dinosaur-mug` (rule: product type) holds 2 of the 3 color-changing mugs.
  Fix: set its product type to `Mug - Disappearing`. *(Product edit, gated.)*
- **The color-changing mugs are priced three different ways:** Retro Rex $24.99 / $29.99 (11/15 oz),
  Raptor Watching $24.99 (11 oz), and Possessed Rex $19.99 / $21.99, the same as a plain mug. One of
  these is probably wrong. *(Pricing, gated.)*
- **Two more odd 20 oz prices** beyond #20: *Dinosaurs Never Had Coffee* 20 oz is **$23.54** (every
  other 20 oz is $23.99), and T-Rex Winter Forest is still $21.50. *(Pricing, gated.)*
- **No mug listing says whether it's dishwasher or microwave safe.** It's the most common question
  about a printed mug, and the article has to say "the listings don't say". Asking the print provider
  and adding one care line to the shared description template would answer it for all 84. *(Product copy, gated.)*

## 33. ~~`catalog.json` active counts were capped at one page (50)~~ ✅ RESOLVED 2026-10-01

Monthly refresh re-counted every collection from a full paged list of the 109 DRAFT and 1
UNLISTED products. `phone-cases` is **62/62** ACTIVE (not 50), `dinosaur-mugs` **85/85**, and
`dinosaur-socks` 35 ACTIVE + 1 UNLISTED. All 100 live collections now carry an `active` count.

## 34. Christmas products missing from the `dinosaur-christmas` collection, and an odd toddler-dress price 🟡 MEDIUM — catalog — added 2026-09-29

Found while counting the collection for the Day 9 hub (live Shopify, 2026-09-29; paged count
**45 ACTIVE / 52**, the other 7 being the deliberate pajama drafts, #0):

- **Two ACTIVE Christmas products are not in `dinosaur-christmas`:** the *Merry Little Rexmas*
  sweatshirt and the *Christmas Arms Rex* mug. The hub links both directly, but anyone browsing the
  collection page (the hub's closing link) won't see them. The *Christmas Arms Rex* tee and the
  *T-Rex Winter Forest* mug are members, so it's a missed tag rather than a policy.
  **Fix (owner, collection membership — gated):** add both products to the collection.
- **The *Dino Christmas Party* toddler dress is $59.37.** The *Christmas Cookies* dress is the same
  blank (same description and size guide) at **$34.99**. $59.37 looks like a leftover
  cost-plus calculation. The hub links only the $34.99 dress. *(Pricing, gated.)*
- Both toddler dresses are sleeveless summer sundresses listed as Christmas wear. The hub
  suggests layering. If the print provider has a long-sleeve dress blank, it would suit December
  better. *(Merchandising, low.)*

## 35. Toddler range gaps: no toddler-size shoes or backpack, a wrong size guide, and one birthday shirt 🟡 MEDIUM — merchandising / product copy — added 2026-09-30

Found while checking inventory for the Day 10 `dinosaur gifts for 3 year olds` guide (live Shopify,
2026-09-30):

- **Kids' shoes start at 11 Child (EU 28).** Every one of the 27 ACTIVE kids' shoes has 11C as its
  smallest size, which is bigger than many three-year-olds wear. `dinosaur gifts for 3 year olds`
  (320/mo, $1.14 CPC) and `for 2 year olds` (90/mo) can't be sold a shoe. The article tells readers
  to check their child's size first and points shoes at four- and five-year-olds.
  **Fix (merchandising):** if the print provider offers toddler sizes (7T–10T), add them.
- **Backpacks are full-size.** 13 of 14 are 16⅞″ × 12¼″ with a 15″ laptop sleeve; only *Neon Rex*
  has a "Child (Ages 4 to 7)" size. A preschool-size backpack would serve the 3-year-old gift term
  and the back-to-school `dinosaur backpack` curve (Jul 22,200/mo). *(Merchandising.)*
- **Wrong size guide on *Cute Baby Dinosaurs – Girl Toddler Dinosaur Shirt*.** Its variants are
  2T–7, but its description shows the big-kid 8–20 size chart. A parent sizing a 3T from that
  chart gets the wrong numbers. The sibling *POW Dinosaur Shirt* has the correct 2T–7 chart.
  **Fix (owner, product copy — gated):** paste the 2T–7 chart.
- **Only one birthday product.** `dinosaur birthday shirt` is 390/mo, SD 28, flat all year
  (260–480), but *Happy Birthday – T-Rex* is the only ACTIVE product with "birthday" in its title.
  An "I'm 3 / Three-Rex"-style age-number range would serve this term, the by-age gift terms, and
  the `dinosaur-birthday-party` blog. *(Merchandising.)*
  **Update 2026-11-07: mostly resolved.** Shopify now shows four ACTIVE birthday garments: *One-A-Saurus* (baby
  first-birthday bodysuit), *Two Rex* and *Three Rex* toddler tees, and *Birthday Rex*, a personalized toddler tee
  (name up to 10 letters, Two–Five Rex, 2T–5T). Remaining gaps: **nothing for ages 6+**, and **no birthday
  collection** to send `dinosaur birthday shirt` (390/mo, SD 28, Transactional) traffic to. A
  `dinosaur-birthday-shirts` collection holding these four would be the natural landing page; creating it is
  owner-gated. *(Merchandising, owner.)* The Day 49 article will serve the term in the meantime.
  **Update 2026-11-08:** *Four Rex* toddler tee went ACTIVE on 2026-11-07 (2T–5T), so the number set is now One, Two,
  Three, Four, and Birthday Rex covers five. The 6+ gap is partly covered by *Name-Saurus* (personalized youth tee,
  S–XL), which isn't birthday-specific but its listing pitches it as a birthday party shirt. Still no standalone Five
  Rex and no birthday collection. The Day 49 article (`dinosaur-birthday-shirt`) links all six garments.

## 36. Pillow range: two identical collections, blank alt text, and square listings missing size and shipping info 🟡 MEDIUM — catalog / product copy — added 2026-10-01

Found while checking inventory for the Day 11 `dinosaur pillow` article (live Shopify, 2026-10-01):

- **`dinosaur-throw-pillow` and `dinosaur-pillows-cases` hold the same 11 products.** That's a
  fourth duplicate pair to add to #2. The articles link `dinosaur-throw-pillow` only.
  **Fix (owner, gated):** keep **`dinosaur-pillows-cases`**, which ranks **#14 for "dinosaur
  pillows" (1,300/mo)**, #5 for "dinosaur throw pillow" and #9 for "dinosaur accent pillow".
  Then 301 `dinosaur-throw-pillow` to it.
- **My miss, 2026-10-01: today's article links the duplicate, not the collection that ranks.**
  The pre-write cannibalisation check ran `page_keywords` on `/collections/dinosaur-throw-pillow`.
  It came back empty, but that URL is the duplicate that doesn't rank. The domain-level pull an
  hour later showed `/collections/dinosaur-pillows-cases` at #14. The new post and that
  collection now both target the term. A guide and a collection page usually serve different
  intents and can both rank, but the post should pass authority to the page that ranks, not to
  its duplicate. **Fix (owner, about 1 minute, gated because the post is live):** in
  `/blogs/blog/dinosaur-pillows`, change the 3 links from `/collections/dinosaur-throw-pillow` to
  `/collections/dinosaur-pillows-cases`. The repo copy will be updated to match once approved.
  Process fix (agent-side, done today): `docs/RESEARCH-PLAYBOOK.md` now requires a domain-level
  check (`domain_keywords` + tracked positions) for the exact term, not one guessed URL.
- **8 of 9 ACTIVE pillows have blank image alt text** (Jurassic Fuji is the exception, with a
  generic "Dinosaur Throw Pillow"). Image search is a real channel for a visual product like this,
  and blank alt text is also an accessibility gap. **Fix (owner, product copy, gated):** one line
  per image naming the dinosaur and shape, e.g. "Triceratops-shaped dinosaur pillow, 16 inch".
- **The three square pillows share one generic description** with no production or shipping time,
  where the shaped pillows give 2–5 + 4–13 business days. *American Pride T-Rex* is a single
  "Default Title" variant with no size stated anywhere. The article gives no delivery date for
  the square pillows and no size for American Pride, because neither is on the listing.
  **Fix (owner, product copy, gated):** add the size and the shipping block.
- **`catalog.json` had the split wrong:** it said 5 shaped and 4 square. The live count is 6
  shaped and 3 square. Corrected in the 2026-10-01 refresh.
- **A 7th shaped pillow is in DRAFT:** *Neon Dinos – Dinosaur Pillow* (`neon-dinos-dinosaur-pillow`),
  in no collection. If it's sellable, publishing it and adding it to the pillow collection costs
  nothing. *(Owner decision.)*

## 37. Monthly catalog refresh, 2026-10-01: drafts hiding behind demand 🟡 MEDIUM — merchandising — added 2026-10-01

From the full DRAFT/UNLISTED pass (109 DRAFT, 1 UNLISTED, 910 ACTIVE):

- **`dinosaur beanie` is 390/mo, SD 23 and tracked; `dinosaur-beanie` is empty (#1).** A beanie
  product exists, *Pastel Dinos – Dinosaur Beanie*, but it's DRAFT and in no collection.
  Publishing it into `dinosaur-beanie` would turn an empty collection (a liability) into a
  winter page. *(Owner decision.)*
- **Four more collections are storefront-empty because every product in them is DRAFT:**
  `on-sale` (4: dropship toys/socks), `personalized` (2 pillows), `dinosaur-earrings` (2), and
  `dinosaur-christmas-pajamas-1` (7, deliberate per #0). All four are now in
  `draft_heavy_do_not_link`, and the articles don't link them. Unpublishing the first three
  would stop them rendering as empty pages. *(Owner, gated.)*
- **22 live collections were missing from `catalog.json`.** They're now mapped under
  `unmapped_2026_10_01` with ACTIVE counts. Worth knowing: `dinosaur-leggings-plus-size` (15/15),
  `dinosaur-nuggie-clothing` (21/23), `america-dinosaurs` (16/17), `womens-dinosaur-sweatshirts` (6/6).
- **No total changed among the 73 mapped collections since 2026-08-30**, and the five empty
  collections in #1 are still empty. The catalog hasn't moved in a month, so the merchandising
  items in this file (#1, #14, #18, #21, #31, #35) are the bottleneck, not content.

---

## 38. Sock range: a stale 2020 sock post, two stray duplicate listings, a one-size "sized" sock, and missing shipping/size info 🟡 MEDIUM — catalog / product copy — added 2026-10-02

Found while reading all 36 `dinosaur-socks` listings for the Day 12 article.

- **`xray-sock` and `mashup-sock` look like stray duplicates.** Lowercase titles ("XRAY sock",
  "mashup sock"), $18.63 instead of $19.99, both ACTIVE and in the collection next to the real
  *X-Ray Dinosaur Dress Socks* and *Dinosaur Dress Socks - Mashup Dinosaurs*. Owner: confirm and
  DRAFT them, or retitle and reprice.
- **Space Dino's (`space-dinos-dinosaur-socks`) is listed in size M only**, though its copy says
  "3 different sizes". It is the sock page that ranks (#33 for "dinosaur socks"), so shoppers
  outside M land on it and bounce. Add S and L, or fix the copy.
- **Sized S/M/L listings give no shipping time** (Multi-Color Dinos, Space Dino's, Pink and
  Yellow Brontosaurus). The one-size listings do (4–5 + 2–5 or 2–5 + 3–6 business days).
  Multi-Color Dinos also has no size chart; only Pink and Yellow Brontosaurus has one.
- **Typo:** "Orange Stegasaurus Socks" (Stegosaurus).
- No kids' socks exist (smallest fit women's 5); `dinosaur socks for kids` shows 0 volume in
  Ubersuggest, so this is a note, not a merchandising ask.
- **The 2020 blog post `/blogs/blog/dinosaur-socks` is stale and holds the handle.** *The Best
  Dinosaur Socks Money Can Buy* ranks for nothing, says "we have dinosaur socks for kids… for
  toddlers" (we don't), and its kids section links `kids-dinosaur-socks-5-pack`, which no longer
  exists. Replacement copy is ready: `content/rescues/2026-10-02-dinosaur-socks-rewrite.md`.
  Owner: approve the in-place rewrite (or say yes and the next run does it via `articleUpdate`).

## 39. Sticker range: no wall decals for 2,900/mo of wall demand, a size guide offering a size that isn't sold, and generic handles 🟡 MEDIUM — merchandising / product copy — added 2026-10-03

Found while reading all 31 `dinosaur-stickers` listings for the Day 13 article.

- **Wall stickers are the biggest unserved sticker demand.** `dinosaur stickers wall` 1,600/mo,
  SD 27 and `dinosaur stickers for wall` 1,300/mo, SD 16 (Ubersuggest, locId 2840, 2026-10-03).
  Our largest sticker is 6″ square (or the 15″ × 3.75″ strip). The article says so plainly. If a
  print partner offers wall decals, this is a cheap category to add: Owner decision.
- **Dryptosaurus's size guide lists 15″ × 3.75″, but the listing only sells 3″/4″/5.5″.** Only
  Nipponosaurus River, Neon Bambiraptor and Synthwave Dinosaur actually offer the strip. The
  opaque-art range shares one description, so the other 7 single-size-set listings likely carry the
  same mismatch (verified on Dryptosaurus only). Either add the variant or trim the size guide.
- **Two descriptions, one headline.** Both ranges open "Vinyl Dinosaur Stickers", but only the
  original range claims waterproof. If the opaque range is waterproof too, saying so would help.
- **Typo:** "T-Rex Mendala - Sticker" (Mandala).
- **Generic handles:** Rex's First Snowman is `/products/square-stickers`, Target Rex is
  `/products/kiss-cut-stickers`, T-Rex Sunset is `/products/brown-dinosaur-sticker`, Raptor
  Watching is `/products/raptor-watching-1`. Renaming needs 301s, so low priority.
- **Two DRAFTs in the collection:** 80's Rex (looks finished, same variants as the live range) and
  a "Dinosaur Sticker Pack" with an imported marketplace-style handle. Publish 80's Rex if it was
  left in draft by accident.

## 40. Purse range: a stale "experiencing delays" banner, a size chart hosted off-site, and a kids' tag on adult bags 🟡 MEDIUM — product copy — added 2026-10-04

Found while reading all 24 `dinosaur-purses` listings for the Day 14 article.

- **The three canvas saddle bags** (Blue & Gold Dinos, Chalkboard Rex, Watercolor Plesiosaur) say
  "(Currently experiencing delays)" with 10–15 business days shipping, *and* "Estimated shipping
  time is 2–4 weeks" in the same description. If the delay is over, the banner is costing
  Christmas sales; if it isn't, the two estimates should agree. Blue & Gold Dinos is the page that
  ranks **#8 for `dinosaur purse`** (1,000/mo), so it's the one shoppers actually land on.
- **Their size chart is images only**, and one of the four is hot-linked from `i.postimg.cc`, a
  free third-party image host. If that host drops it, the chart disappears. Re-upload it to
  Shopify Files, and put the measurements in text so search engines (and the blog) can use them.
- **Tags:** 10 of the 19 faux leather crossbodies are tagged `Girls`, and Flower Power is titled
  "Cute Kids Dinosaur Purse", but it's the same 11″ × 8″ adult bag with a 14″ minimum strap drop.
  Fine as a teen bag; misleading for a young child. The article says so.
- **Brand demand we can't serve:** `dinosaur purse coach` 3,600/mo and `coach dinosaur purse`
  2,400/mo (locId 2840, 2026-10-04) are searches for another company's product. Logged so nobody
  writes for them.

## 41. Blanket range: a woven blanket with a typo, no size and no lead time; a hot-linked image on a hooded blanket 🟢 LOW — product copy — added 2026-10-05

Found while reading all 10 `dinosaur-blankets` listings for the Day 15 article.

- **Jurassic Painting woven blanket** ($75): the title says "Blaket" and the handle is
  `jurassic-painting-woven-dinosaur-blaket`. The listing gives **no dimensions and no make/ship
  time**, so the article can't give a Christmas order-by date for it and tells shoppers to check
  first. Fix the title (keep the handle, or add a 301 if it changes), and add size + lead time.
- **Hover Board hooded blanket:** the description's only size image is hot-linked from
  `i.postimg.cc` (same free host as the purse chart in #40). Its sizes (Youth 60″×45″, Adult
  80″×60″) and lead time ("3–7 days to tracking, 7–10 days shipping", business or calendar not
  stated) also differ from Dino Friends (80″×55″ / 60″×41″, 2–7 + 4 business days). Both are
  correct per their listings; the article states each separately. Worth putting the Hover Board
  text in the same format as the others, and saying "US only" if it is.
- **Inventory tracking:** both of these listings have tracking off (inventory 0, still
  purchasable). Not a problem, just noted so nobody reads "0" as sold out.
- The `hooded-dinosaur-blankets` collection is still empty (see #1). The two hooded products live
  in `dinosaur-blankets`; adding them there would give `hooded dinosaur blanket` (320/mo, Dec 720,
  SD 25) a real landing page.

## 42. Sweatshirt range: an unpublished duplicate sweatshirt post, a youth sweatshirt in no sweatshirt collection, a broken size-chart header, and Rexmas still outside Christmas 🟡 MEDIUM — blog / catalog — added 2026-10-06

Found while writing the Day 16 `dinosaur-sweatshirts` article.

- **Unpublished duplicate draft.** The `blog` blog holds *Dinosaur Sweatshirt: Your Complete Guide
  to Cozy Prehistoric Style* (`gid://shopify/Article/578687860886`, handle
  `dinosaur-sweatshirt-your-complete-guide-to-cozy-prehistoric-style`), created 2026-03-19, **never
  published**. Because it was never live, it ranks for nothing and didn't block today's post. But
  if anyone publishes it now, it splits `dinosaur sweatshirt` across two pages. It also claims
  things the store doesn't sell: embroidered and "minimalist" designs, scientifically accurate
  feathered dinosaurs, kids' sweatshirts in general, "consistent sizing" (the premium blank runs
  small). It has two duplicate footer paragraphs as well. **Recommend deleting it, or at least
  leaving it unpublished.** Owner's call; I haven't touched it.
- **The youth sweatshirt is in neither sweatshirt collection.** *9 Halloween Dinos - Youth Dinosaur
  Sweatshirt* (`youth-crewneck-sweatshirt`) is ACTIVE and only sits in the kids/boys/girls apparel
  collections. Shoppers browsing sweatshirts never see it. Its handle is also the generic
  `youth-crewneck-sweatshirt` (like `unisex-premium-sweatshirt` for Skeleton & Pumpkins).
- **The youth size chart is misaligned.** The headers read Length / Chest / Sleeve Length, but each
  row has four cells (size, then three numbers), so the size column has no header and every
  measurement sits under the wrong label. The article points shoppers to the chart without quoting
  it. Fix: add a "Size" header cell.
- **Men's and women's sweatshirt collections are identical** (same six unisex products). Fine for
  browsing, but both compete for `dinosaur sweatshirt`; neither is tracked. A single
  `dinosaur-sweatshirts` collection would be the natural landing page.
- **#34 still open:** Merry Little Rexmas is still not in `dinosaur-christmas` (checked 2026-10-06);
  T-Rex Winter Forest is. Two Christmas sweatshirts, and the Christmas collection shows one.
- `Dino Jungle - Dinosaur Sweatshirt` is DRAFT (not linked). If it's meant to sell, it's a 7th adult
  design waiting.

## 43. Backpack range: "Kids" titles on full-size bags, one listing with no shipping info, and missing image alt text 🟢 LOW — product copy — added 2026-10-07

Found while reading all 14 `dinosaur-backpack` listings for the Day 17 `dinosaur-backpacks` article
(live Shopify, 2026-10-07).

- **"Kids" in the name, adult-size bag.** Nine titles say "Kids Dinosaur Backpack" (one says
  "Girls"), but 13 of the 14 bags are the same 16⅞″ × 12¼″ × 3⅞″ full-size blank with a 15″ laptop
  sleeve. A parent of a five-year-old reads "Kids" as "child-sized". The article says plainly that
  only the Neon Rex comes in a child size. **Fix (owner, product copy — gated):** drop "Kids" from
  the titles or add a "full size, best for ages 8+" line to each description.
- **Typo:** *Jungle T-Rex - Kids DInosaur Backpack* (capital I).
- **Dinosaur Skeletons has no shipping block.** Its description is the raw print-provider copy
  (ends "Blank product components sourced from China") with no "Sold Exclusively" header and no
  lead time, unlike the other 13. The article tells readers to allow the longer window.
- **Neon Rex** says "Jurassi Backpacks" (typo) and gives no dimensions, fabric or laptop-sleeve
  detail for any of its three sizes. Worth adding the measurements per size.
- **Image alt text:** Colorful Fossils, Playful Dinosaur Doodles, Mixed Dinos and Dinosaur
  Skeletons have empty featured-image alt text; Construction Dinos' is "Product mockup". Small
  SEO/accessibility fix.
- **Rank note, not a fault:** `/collections/dinosaur-backpack` jumped 16 → #2 for `dinosaur
  backpacks` on the 10-07 pull, but sits #24 for the singular. If the owner ever edits the
  collection description, using the singular in its first line would be the cheapest rank gain
  available here (gated, collection copy).

## 44. Tote range: "every sticker" in the tote shipping text, no care or closure info, and an unexplained color option 🟢 LOW — product copy — added 2026-10-08

Found while reading all 48 `dinosaur-tote-bag` listings for the Day 18 `dinosaur-tote-bags` article
(live Shopify, 2026-10-08).

- **"We custom print every sticker."** The shipping block shared by the older polyester totes and the
  sized poly-cotton totes was copied from the sticker listings (seen on all six of those checked in
  full: Up Close, Last of the Dinosaurs, Tiny Dino, Realistic Raptor, Freedom Forever, Pink Retro
  T-Rex). The six newer totes say "every order". **Fix (owner, product copy — gated):** replace "sticker" with "order".
- **What does Black / Red / Yellow change?** 33 totes offer a Color option of Black, Red or Yellow,
  but no description says whether it's the handle, the trim or the bag. The article tells readers
  to check the photos. One line in the description would settle it.
- **No care instructions, closure or pocket info** on any tote. The FAQ answers "the listings don't
  say". A care line (and "open top, no inner pocket" if true) would remove the most common doubt.
- **Neon Rex tote** gives no size, unlike the four other poly-cotton totes; it also has no "Shipping
  Info" block, just the "2–4 days + 2–4 weeks" sentence.
- **Sized totes, same price at every size.** 13″, 16″ and 18″ are all $24.99. Possibly deliberate,
  but the 18″ is underpriced against the 13″ if blank costs differ. Owner's call.
- **Typo:** "Realistic Triceratops - DinosaurTote bag" (missing space; handle
  `realistic-triceratops-dinosaurtote-bag`). Three realistic titles use lower-case "bag".

## 45. Tie range: a `<style>` block that restyles the whole product page, no tie length, no image alt text 🟢 LOW — product copy / technical — added 2026-10-09

Found while reading all nine `dinosaur-ties` listings for the Day 19 `dinosaur-ties` article
(live Shopify, 2026-10-09).

- **Each of the 7 ACTIVE tie descriptions embeds a full HTML `<meta>` + `<style>` block** whose rules
  target `body`, `h2`–`h5`, `p` and `ul` (Arial font, white background, centered headings, 20px side
  margins). Inline in a product description, those rules apply to the *whole product page*, not just
  the description, so the tie pages can render in a different font and layout from the rest of the
  theme. **Fix (owner, product copy — gated):** delete the `<meta>` and `<style>` lines from the
  seven descriptions; the text and lists underneath don't need them. Worth checking other print-on-
  demand imports from the same period (Oct 2024 image timestamps) for the same block.
- **No length or width** on any tie. The article has to say "one size; the listing doesn't give a
  length". Ties are one of the few items where buyers ask (tall wearers, skinny-tie preference). One
  line per listing settles it.
- **No care instructions.** The article recommends spot-clean and hang dry as the cautious default.
- **Generic description copy:** all seven say "Whether it's a playful T-Rex, a sleek Velociraptor, or a
  dazzling fossil pattern", including Dino Nuggies, which is none of those. A one-line design
  description per tie would help both buyers and search.
- **Featured images have empty alt text** on all seven ties (same pattern as #43).
- **Two older ties are DRAFT** in the collection (Forest Dino Tie, Beige Dinosaur Tie, both $19.99 with
  the old "Est. 10 Business Days" shipping block), plus a DRAFT "Neck Ties" product outside it. Not
  linked. Owner's call whether to revive or delete; no action needed if deliberate.

## 46. Shirt cluster: tag-filter views rank instead of the real collections; no slippers for a 4,400/mo December term; a kids' header on the women's tanks 🟡 MEDIUM — SEO / merchandising / product copy — added 2026-10-10

Found while verifying the Day 20 target (`ladies dinosaur shirt`) and its fallbacks (live Shopify and
Ubersuggest, locId 2840, 2026-10-10).

- **The URLs Google ranks for our shirt terms are tag-filter views of `adult-dinosaur-shirt`, not the
  dedicated collections.** `/collections/adult-dinosaur-shirt/women's` is #11 for `ladies dinosaur shirt`
  (390/mo); `/collections/adult-dinosaur-shirt/men's` is #10 for `button up dinosaur shirt` (320/mo) and
  #8 for `funny dinosaur shirts` (170/mo). The dedicated `womens-shirts` collection (41 live) doesn't
  appear in the top 14 for its own head term. Tag views have no copy of their own, so they can't be
  rescued directly. **Proposal (owner, theme/collection — gated):** decide whether tag views should
  canonicalize to the matching dedicated collection (`/women's` → `womens-shirts`,
  `/men's` → `mens-dinosaur-t-shirts`) so the authority they've earned lands on a page we can write
  copy for. Until then, every shirt term in the queue hits the "our page already ranks" rule.
- **`dinosaur slippers` is 1,900/mo (Oct 2,900, Nov 3,600, Dec 4,400), SD 23, and we sell none.**
  Largest unserved Christmas term found this month. Merchandising note only; too late for this
  December unless a print-on-demand slipper can be listed within days.
- **`womens-shirts` includes items that aren't women's shirts:** *Dinosaur Nuggies – Men's T-shirt*,
  *Oviraptor* and other unisex adult shirts, and *Mamasaurus – Girl / Boy*. The unisex ones are
  reasonable; the "Men's" title in a women's collection isn't.
- **All women's tank top listings say "Dino-Mite Kids T-Shirt – Shipping Information"** above their
  shipping block (checked on Pastel Dinos). Copy-paste header; product copy fix (gated).
- **Women's relaxed tee listings have no size chart** (the unisex tees and the tanks do), and carry the
  same page-wide `<style>` block as the ties (#45).

## 47. Nuggie line: the two plain "Dino Nuggies" tees are DRAFT, the nugget pillow hides behind a generic handle, kids' nuggie tees have no size chart 🟡 MEDIUM — catalog / product SEO — added 2026-10-11

Found while writing Day 21 (`dino nuggets shirt`, 260/mo, SD 12). Live Shopify, 2026-10-11.

- **`Dino Nuggies T-Shirt` and `Dino Nuggies Stack T-Shirt` are DRAFT**, inside `dinosaur-nuggie-clothing`.
  These are the two products most literally matching the search "dino nuggets shirt", and they
  are cheaper than the live all-over tee ($19.95+/$24.99+ vs $34.99). If the drafts are
  intentional, ignore; if not, publishing them strengthens the Day 21 post. **Owner, ~2 min.**
  (The pins set is also DRAFT; the women's pajama shorts are #24.)
- **`dino nugget pillow` is 1,900/mo (SD 28; `dino nugget pillows` another 2,400, SD 28)** and our
  product sits at `/products/custom-shaped-pillow`, titled *Dino Nuggie – Dinosaur Pillow*. The
  handle carries no keyword and the title says "nuggie", not "nugget". **Proposal (gated, product
  copy/URL):** retitle to *Dino Nugget Pillow* and change the handle to `dino-nugget-pillow` with
  Shopify's automatic redirect. Biggest single-product term found this month.
  **✅ Done by the owner (seen 2026-10-28):** the product is now `/products/dino-nugget-pillow`, titled
  *Dino Nuggie – Dino Nugget Pillow*, with an SEO title and description and a 301 from
  `/products/custom-shaped-pillow`. It ranks **#30** for `dino nugget pillow` (SERP 2026-10-28). Day 38's post
  (`dino-nugget-pillow`) links it directly. The Day 11 pillows post and the Day 21 nuggets post still link the
  old handle and ride the redirect; harmless, and they're live pages, so not edited (gated).
- **The kid's (8–20) and toddler (2T–7) nuggie tees list no measurement chart**, unlike the men's
  all-over tee. The Day 21 post tells parents to size up when unsure.
- `dinosaur-nuggie-clothing` count moved 23 → 26 (22 ACTIVE). `data/catalog.json` updated.

## 48. All five organic baby bodysuits are ACTIVE but cannot be bought; baby listings carry typos and a duplicate 🟠 HIGH — catalog — added 2026-10-12

Found while writing Day 22 (`infant dinosaur clothes`, 720/mo, SD 19). Live Shopify, 2026-10-12.

- **Five organic bodysuits show on the storefront but every variant is `availableForSale: false`**
  (inventory tracked, policy DENY, quantity 0): *T-Rex or Treat – Organic*, *Freshly Hatched, Ready to
  Roar – Organic*, *Tiny, but Mighty-Saurus – Organic*, *Newborn-a-saurus – Organic*, *Queen of the
  Jurassic – Organic* ($29.99 each). They sit in `dinosaur-baby-outfit`, `baby-dinosaur-bodysuits` and
  `baby-girl-dinosaur-clothes`, so a shopper picks one and hits "sold out". The cotton versions are
  untracked/available. **Owner:** either turn off inventory tracking (if print-on-demand like the rest)
  or set them to DRAFT. Same pattern as #15. The Day 22 post does not link them.
- **Typos in titles:** *Cute Dino Friends – Baby Dinosaur Bodysuirt* and *Dinosaur Baby Bodysuit – Pink
  Pterodactly*. The "Bodysuirt" listing also looks like a duplicate of *Cute Dino Friends – Baby Dinosaur
  Bodysuit* (same colors, sizes, price). Product copy (gated).
- **Only one piece comes in a newborn size** (*Best Friends*, NB). Standard bodysuits start at 3–6m
  (12–16 lbs). `newborn dinosaur clothes` is 480/mo, SD 19, and `dinosaur-baby-outfit` already ranks #19
  for it. Merchandising note: an NB variant on the standard bodysuit blank would serve that demand.
- `catalog.json` updated: `dinosaur-baby-outfit` 37 (35 ACTIVE), `baby-dinosaur-bodysuits` 20 (18 ACTIVE).

## 49. Shirt drafts and a dead link: an unpublished retro-shirt post, five more unpublished shirt drafts, a live post linking a collection that doesn't exist, an unbuyable phone case 🟡 MEDIUM — blog / catalog — added 2026-10-13

Found while writing Day 23 (`retro dinosaur shirt`, 210/mo, SD 21). Live Shopify, 2026-10-13.

- **Live post links a 404.** *Best Dinosaur Shirts for Adults in 2026: T-Rex, Raptor & More*
  (`gid://shopify/Article/578537062550`, published 2026-02-28) links `/collections/dinosaur-hoodies`
  twice (the "Shop" line under Dinosaur Hoodies and the hoodie card in its CTA grid).
  `collectionByHandle("dinosaur-hoodies")` returns null; the real handles are `dinosaur-hoodie` (55
  live) and `adult-dinosaur-hoodie` (48). **Owner (live page edit, gated):** change both links to
  `/collections/adult-dinosaur-hoodie`, or add a URL redirect `/collections/dinosaur-hoodies` →
  `/collections/dinosaur-hoodie`, which fixes it with no copy edit. The same post also has its closing
  footer paragraphs inside an unclosed `<ol>`. Five-minute fix.
- **Unpublished retro draft.** *Retro Dinosaur T-Shirt: The Ultimate Guide to Vintage Dino Style*
  (`gid://shopify/Article/578560688278`, created 2026-03-07, never published). It talks up
  "distressed textures"; I found no product described as distressed. Today's `retro-dinosaur-shirts`
  post covers the topic from the live listings. **Recommend deleting it, or leaving it unpublished.**
  Publishing it now would split `retro dinosaur shirt` across two pages.
- **Five more unpublished shirt drafts in `blog`:** *10 Best Dinosaur Shirts for Adults*, *Dinosaur
  T-Shirt Guide: From Vintage Classics to Modern Designs (2026)*, *Dinosaur T-Shirt: The Complete
  Guide...*, *Dinosaur Shirt for Kids: The Complete Guide...*, and *Dinosaur Jr T-Shirt Guide: The
  Ultimate Band Merch for Alt-Rock Fans*. We don't sell Dinosaur Jr band merch, so that one should
  never go live. Same advice as #42: delete or leave unpublished. Owner's call; I haven't touched any.
- **Unbuyable live product:** *Crazy 90's – Dinosaur Samsung Case* is ACTIVE, but the variants returned
  (Galaxy S10, S10e, S10 Plus) all show `availableForSale: false`, while the matching iPhone case is
  available. Same pattern as #15 and #48: turn off tracking or draft the dead variants.

## 50. Jewelry and long sleeves: 2,100+/mo of easy demand with nothing live to sell 🟠 HIGH — merchandising — added 2026-10-13

Ubersuggest, locId 2840, 2026-10-13, pulled while choosing the Day 24 target.

| Keyword | Vol/mo | Peak | SD | CPC | What we have live |
|---|---|---|---|---|---|
| dinosaur earrings | **1,300** | Jul/Dec 1,600 | **16** | $0.84 | `dinosaur-earrings`: 0 ACTIVE of 2 |
| dinosaur necklace | 720 | Dec 1,300 | 30 | $0.99 | `dinosaur-jewelry`: 1 ACTIVE of 6 (a jewelry box) |
| long sleeve dinosaur shirt | 110 | Aug 260, Oct–Nov 170 | 18 | $0.81 | no long-sleeve tee |

`dinosaur earrings` is the easiest high-volume term I've pulled this month (lower SD than anything
we've published), and it peaks in December. **Proposal (owner, merchandising):** if the print
provider offers earrings or pendant necklaces, a small run of existing designs (Retro Rex, the 90's
Dinos print) live by mid-November would let a post catch the December peak. Same for a long-sleeve
tee blank in the adult and kids lines. Until then all three stay ⏭️ in `KEYWORDS.md`.
Cheapest first step: the two earrings already exist as **DRAFT** (`catalog.json`, verified
2026-10-01). If they can still be fulfilled, setting them ACTIVE is a one-click test.

## 51. T-Rex shirts: two duplicate T-Rex listings, a "girl's wardrobe" line on the boys'/kids' tees 🟢 LOW — catalog / product copy — added 2026-10-14

Found while counting T-Rex tees for the Day 24 `t-rex-shirts` post (Shopify, 2026-10-14).

- **Duplicate listings.** Two products are both titled *T-Rex - Adult Dinosaur Shirt*
  (`t-rex-adult-dinosaur-shirt`, 9 colors, and `t-rex-adult-dinosaur-shirt-1`, size only, no color
  option), and two are both *T-Rex - Kids Dinosaur Shirt* (`t-rex-kids-dinosaur-shirt` and `-1`). All
  four are ACTIVE, $24.99 and buyable. Same-titled pages split whatever search signal "t rex shirt"
  sends to product pages. **Proposal:** retitle the `-1` listings to describe their actual design, or
  draft them if they duplicate the originals. The post links only the non-`-1` versions.
- **Copy.** The kids' T-Rex and T-Rex Fracture tees (unisex, sold in the kids/boys range) open with
  "bound to become a favorite in any girl's wardrobe", copied from the girls' template. One-word fix
  ("any kid's").
- **Not a bug, for the record:** nine ACTIVE T-Rex tees report `totalInventory: 0`. The ones I
  checked are buyable anyway (`availableForSale: true`: Retro Rex, Rex's First Pullup, Chillin Rex,
  Christmas Arms Rex on 2026-10-14; Neon T-Rex on 2026-10-13), so this looks like inventory tracking
  being off on print-on-demand listings. Don't read the zero as out of
  stock.

## 52. Tumblers: no tumbler collection, three listings titled "Tumblr", a 40 oz option the description doesn't cover 🟡 MEDIUM — catalog / product copy — added 2026-10-15

Found while mapping inventory for the Day 25 `dinosaur-tumblers` post (Shopify, 2026-10-15).

- **No collection.** Seven ACTIVE tumblers (product type `Tumbler`) sit only in `new-arrivals` and
  `best-sellers` (plus `mamasaurus`, `miscellaneous`/`all-misc`, `america-dinosaurs` for one each).
  There is nowhere to browse them together and no URL that can rank for "dinosaur tumbler" (170/mo,
  Dec 260, SD 25) other than the blog post. **Proposal:** a smart collection `dinosaur-tumblers` on
  product type = Tumbler. About 2 minutes; the post would then link it.
- **"Tumblr" in three titles.** *Dinosaur Tumblr – African Dinosaur Safari / Pink Retro T-Rex /
  American T-Rex* (handles `dinosaur-tumblr-*`). The misspelling is in the titles, the H2 and the copy
  ("stainless steel tumblr"), so these pages don't match the word people search. One image alt reads
  "alcoholic dinosaur tumblr". **Proposal:** retitle to "Tumbler" (leave the handles alone, or add
  redirects if they change).
- **40 oz option.** *Dinosaurs Never Had Coffee – Dinosaur Tumbler* sells 25 oz ($29.99) and 40 oz
  ($30.99), but the description lists 25 oz specs only. Add the 40 oz height/details, or remove the
  option if it's not the same blank. The post tells readers to check the option before ordering.
- **For the record:** the 25 oz travel tumblers say hand-wash only and don't claim insulation; the
  20 oz ones say vacuum insulated and dishwasher safe. The post keeps to exactly that.

## 53. Notebooks: no stationery collection, a duplicate Minimalist Dino listing, a 2019 notebook with no size or ship time; no "ask me about my dinosaur" shirt 🟢 LOW — catalog / product copy / merchandising — added 2026-10-16

Found while mapping inventory for the Day 26 `dinosaur-notebooks` post (Shopify, 2026-10-16).

- **No collection.** Six ACTIVE notebooks (product types `Notebook` and `Spiral Notebook`), plus a mouse
  pad, a magnet and a jewelry box, sit only in `new-arrivals`/`best-sellers` (one notebook also in
  `miscellaneous`/`all-misc`). "Dinosaur notebook" is 140/mo (Jul–Aug 260) at SD 24, and
  shopdinosaur.com ranks #5 with a `notebooks-stationery` collection page at DA 19. **Proposal:** a
  smart collection `dinosaur-notebooks` on product type = Notebook OR Spiral Notebook. About 2 minutes;
  the post would then link it.
- **Duplicate listing.** *Minimalist Dino – Dinosaur Notebook* exists twice: `minimalist-dino-dinosaur-notebook`
  (type Notebook, published 2024-08-09) and `minimalist-dino-dinosaur-notebook-1` (type Spiral Notebook,
  published 2025-01-29), same title, same copy. The post links the first. **Proposal:** archive `-1` and
  redirect it to the original.
- **Jurassic Fuji notebook (2019).** The listing describes 120 ruled pages but gives no page size and no
  production/shipping estimate, unlike the four newer notebooks. Its inventory isn't tracked. Confirm it
  still prints from the same supplier, then add size and ship time, or archive it.
- **Merchandising note.** `ask me about my dinosaur shirt` is **590/mo at SD 30** (plus `ask about my
  dinosaur shirt` 50). That's the flip-up T-Rex arms shirt. We don't sell one. Worth a look if the
  print supplier offers a flip-print blank.

## 54. Small gifts and rugs: no stocking-stuffer collection, one magnet, one rug against 1,600/mo; the publish script needs `markdown` 🟢 LOW — catalog / merchandising / tooling — added 2026-10-17

Found while mapping inventory for the Day 27 `dinosaur-stocking-stuffers` post (Shopify, 2026-10-17).

- **No small-gifts collection.** Everything under $25 is scattered across stickers, socks, ornaments and
  `new-arrivals`. "Dinosaur stocking stuffers" is 260 in November and 390 in December. **Proposal:** a
  smart collection `dinosaur-stocking-stuffers` (price < $25, excluding gift cards and digital downloads),
  live by early November. The post would then link it. About 5 minutes.
- **One magnet.** *Winosaur* is the only ACTIVE product of type `Magnets`. It's $7.99–$9.99 and among the
  cheapest things we sell. More magnet designs from the existing sticker art would make a cheap
  stocking-stuffer line.
- **Two sock specs.** The older socks (e.g. Santa Hat, T-Rex Skeleton) list 75% polyester, 4–5 + 2–5
  business days. Dino Nuggies lists a different blend (73% polyester, cushioned crew) and a different
  shipping block. Worth checking the shipping estimates match the supplier before December.
- **Merchandising: rugs.** `dinosaur rug` is **1,600/mo, flat all year, SD 22, $1.30 CPC**. We have one
  ACTIVE area rug (Dino Jungle, $59.99). If the print supplier offers more rug sizes or designs, this is
  the largest evergreen term found this month that we could serve.
- **Tooling.** `scripts/md-to-shopify.py` imports `markdown`, which isn't installed in a fresh session
  container; `pip install markdown` fixes it. A `requirements.txt` (or a session-start hook) would stop
  this costing time each run.

- **Update 2026-10-30:** still missing in a fresh container (hit again on Day 40). Added `requirements.txt`
  (`markdown`) so `pip install -r requirements.txt` is one step. A SessionStart hook that runs it would close this.
- **Update 2026-10-31 (root cause):** in this container `pip` belongs to Python 3.11 at `/usr/lib/python3`, but
  `python3` is `/usr/local/bin/python3`, so `pip install markdown` reports "already satisfied" (for a different
  interpreter) and the import still fails. **`python3 -m pip install -r requirements.txt`** is the command that works.
  Use that in any SessionStart hook.

- **2026-11-03 update:** `pip install markdown` reports "already satisfied" but `python3` can't import it (pip and
  python3 point at different site-packages). `python3 -m pip install -r requirements.txt` works. Also: the converter
  merges consecutive `>` blockquote lines into one paragraph, so verse needs a trailing double space per line, and
  runs of underscores (`______`) must be escaped or they turn into italics. Fixed by hand in the poems article; a
  converter option (`nl2br` inside blockquotes) would stop it recurring.

## 55. Rug page lists a size we don't sell; no bathroom range beyond one mat; posters doubled quietly 🟢 LOW — product copy / merchandising — added 2026-10-18

Found while checking inventory for `dinosaur rug` and writing the Day 28 `dinosaur-bathroom-decor` post (Shopify, 2026-10-18).

- **Dino Jungle rug: the copy lists a 48″×72″ size with no variant.** The description says "3 sizes: 24″×36″″;
  36″×60″; 48″×72″" (with a stray double ″). Only 24″×36″ ($59.99) and 36″×60″ ($99.99) exist. Either add
  the 4′×6′ variant or correct the bullet. A full product-page brief for `dinosaur rug` (1,600/mo, SD 22)
  is in `content/rescues/2026-10-18-dinosaur-rug-product-page.md`. Gated: product copy.
- **Bathroom range.** `dinosaur bathroom decor` is 480/mo (Jan 720, Jul 880). We have one bath mat design, and
  no shower curtain, hand towel or soap dispenser. A Museum Dinosaurs or Dino Jungle shower curtain from the
  same print supplier would complete the room, and the post says plainly that we don't sell one yet.
- **The towel is listed as a beach towel only.** The Dino Jungle beach towel (30″×60″ / 36″×72″) is bath-sheet
  size. Tagging it `bath` or adding it to a home collection would let it show for bathroom searches.
- **Posters went from 8 to 15** since the 2026-10-01 catalog snapshot (catalog.json updated). Shipping blocks
  differ by design: the newer posters list 2–5 + 3–4 business days, the vintage plates 2–5 + 3–9, and
  *Freedom Forever* 3–7 + 10. Worth reconciling before Christmas ordering.
- **White Ceramic Dinosaur Flower Pot** says it "can take over a month to deliver" (outside vendor). Left out
  of the post on purpose. If that's still true, it shouldn't be live in December without a clear date.
- **Tooling (#54 repeat).** `python3 scripts/md-to-shopify.py` failed again on a fresh container: `markdown`
  wasn't importable by `/usr/local/bin/python3` until `python3 -m pip install markdown`. Use that form, not
  bare `pip`, which installed into a different interpreter.

## 56. Poster range: a "Stegasaurus" title typo, "every sticker" in four poster listings, a 10-business-day ship block, and the rank-tracking tool is failing 🟡 MEDIUM — product copy / tooling — added 2026-10-19

Found while reading every poster listing for the Day 29 `dinosaur-wall-art` post (Shopify, 2026-10-19).

- **Title typo.** `stegasaurus-triceratops-dinosaur-poster` is titled *Stegasaurus & Triceratops*. It should be
  *Stegosaurus*. Fixing the title (keep the handle, or 301 it) helps it match real searches. Gated: product copy.
- **"We custom print every sticker"** appears in the shipping text of all four original-range posters (Freedom
  Forever, African Dinosaur Safari, T-Rex Sunset, Volcano T-Rex). Copy-paste from the sticker template.
- **Those four also have the slowest ship block in the range:** 3–7 production + ~10 shipping business days, vs
  2–5 + 3–4 on the newer posters. That makes their Christmas order-by **Mon Nov 30**, which the post says. If the
  supplier is actually faster now, updating the block would move the date to ~Dec 10.
- **Seven listings start with a `body { font-family … }` CSS block** in the description (Stegasaurus & Triceratops,
  Triceratops in the Ferns, Velociraptor, T-Rex Portrait, Diplodocus, Trilobite, Pteranodon). Same issue as #45
  (ties): an inline `<style>` can restyle the whole product page, and it leaks into search snippets.
- **T-Rex Sunset is tagged `African`** (copied from African Dinosaur Safari). Harmless, but it puts it in any
  "African" tag view.
- **Diplodocus pricing is odd:** $22.04 / $24.04 / $25.54 / $30.04 / $31.04, and A2 costs the same as 20″×30″.
  Looks like a margin formula that wasn't rounded. Consider $X.99 prices.
- **No canvas, decals or framed options beyond Fossil Hunter.** The SERP for `dinosaur wall art` (590/mo) is
  canvas and framed-print shops (elephantstock, posterlounge). A framed variant of the four best posters would
  serve buyers who want ready-to-hang. Merchandising.
- **New DRAFT in the posters collection:** *Dino Scene — Personalized Photo Dinosaur Poster* (tag
  `dino-scene-pilot`). Left alone and not linked. If it goes live, the wall-art post can add a line for it.
- **Printables post price mismatch.** The live 2026-10-16 printables post (not from this routine) lists the
  coloring 3-pack at $7.99 in its table but $3.99 under its image. The listing is $7.99. Gated: existing live page.
- **Tooling: `project_position_info` fails** with `Structured content does not match the tool's output schema`
  (twice on 2026-10-19, with and without the locId/language/device filters). The weekly rank pull could not run.
  This is on the Ubersuggest connector side. Retry next Monday; if it persists, the connector needs updating.

## 57. The wall-art post says "no canvas" but a canvas is live; new bedding, rug and canvas sit outside any home collection; `dinosaur-beanie` is no longer empty 🟡 MEDIUM — blog correction / catalog — added 2026-10-20

Found while mapping inventory for the Day 30 `dinosaur-room-decor` post (Shopify, 2026-10-20).

- **Correction needed on a live post we wrote.** `/blogs/blog/dinosaur-wall-art` (Day 29) says "we don't make
  canvas prints". The *Museum Dinosaurs - Dinosaur Canvas Wall Art* (`museum-dinosaurs-dinosaur-canvas-wall-art`,
  12″×12″ $44.99 / 16″×16″ $59.99, ACTIVE since 2026-10-16) was missed because it isn't in `dinosaur-posters`.
  Suggested replacement for that sentence: *"We make one canvas, the Museum Dinosaurs canvas (12″ or 16″ square,
  hand-stretched on wood with brackets included). We don't make wall decals or murals, and frames are only
  included on Fossil Hunter."* Editing a live page is gated, so it's here for the owner. About 2 minutes.
- **The canvas and the Dino Jungle rug are in no product collection** (only `new-arrivals`, `best-sellers`,
  `unique-dinosaur-gifts`). Shoppers browsing `dinosaur-posters` never see the canvas. Add the canvas to
  `dinosaur-posters` (or a `dinosaur-wall-art` collection), and the rug to `dinosaur-bedding` or a home collection.
- **New `dinosaur-bedding` collection (8 duvet covers, created 2026-10-19)** has been added to `catalog.json`.
  It's the natural ranker for `dinosaur bedding` (3,600/mo, SD 25). Tomorrow's run drafts a collection-description
  brief for it. No pillowcases, sheets or shams exist to complete a set; the duvet listings say so plainly.
  Matching pillowcases from the same supplier would turn eight covers into eight bedding sets.
- **`dinosaur-beanie` now has 3 ACTIVE products** (Dino Nuggies embroidered, Fossil Hunter embroidered, Museum
  Dinosaurs). It was on the empty list since August; moved off in `catalog.json`. Linkable again.
- **The Dino Nursery baby fleece blanket ships from Latvia** (Printful EU) with "4–6 days" shipping, not business
  days, unlike everything else in `dinosaur-blankets`. Worth a clearer US delivery estimate before December.
- **#55 still open:** the rug copy still lists a 48″×72″ size with no variant (checked 2026-10-20).

## 58. `dinosaur-bedding` collection: copy is done, but no collection image, no link to the new guide, and still no pillowcases 🟢 LOW — collection / merchandising — added 2026-10-21

Found while building the Day 31 `dinosaur-bedding` post (Shopify, 2026-10-21).

- **No collection-description brief needed.** The collection already carries a full description (sizes,
  duvet-vs-comforter, care FAQ) and an SEO title and meta description. It's good; leave it. This replaces the brief
  planned in #57.
- **The collection has no image** (`image: null`). Collection cards and social shares render blank. Use the
  Dino Dreams or Colorful Dinosaurs lifestyle shot.
- **One optional line** for the collection description, linking to the new guide: *"Not sure which size fits your
  mattress? See our [dinosaur bedding buyer's guide](/blogs/blog/dinosaur-bedding)."* Collection copy is gated.
- **A stray accordion header** in the description HTML: `<dt><a href="#"><small class="right">.</small> </a></dt>`
  renders an empty clickable row with a lone period. Worth a look in the theme editor.
- **Merchandising (repeats #57):** no pillowcases, shams or sheets exist. `dinosaur bed set` is 880/mo (Nov–Dec
  1,600) but SD 44; matching pillowcases would let the covers compete as sets.

## 59. Nursery: no nursery collection to land on; nursery pieces scattered across four collections; no crib sheet 🟡 MEDIUM — catalog / merchandising — added 2026-10-22

Found while building the Day 32 `dinosaur-nursery-decor` post (Shopify + Ubersuggest, 2026-10-22).

- **No nursery collection.** `dinosaur nursery` (880/mo, SD 27) and `dinosaur nursery decor` (880/mo, SD 28) have no
  collection to rank. The nursery-suitable pieces sit in four places: Pastel Baby Dinos and ABC Dinos printables
  (`dinosaur-printables`), Dinosaur ABC and Triceratops in the Ferns posters (`dinosaur-posters`), the Dino Nursery
  baby fleece (`dinosaur-blankets`), and the Baby Dino / Cute Hatched Dino pillows (`dinosaur-throw-pillow`). The Dino
  Jungle rug is in no collection at all (#57). A `dinosaur-nursery` collection of those ~8 items would give the new
  post a single shop link and the term a landing page. Creating collections is gated.
- **Merchandising:** no crib sheet. `dinosaur nursery bedding` is 110/mo (SD 25); a fitted crib sheet in the Dino
  Nursery print is the one bedding item that is safe in a crib. Same print could do a changing-pad cover.
- **#55 still open:** the rug listing still says "3 sizes … 48″×72″" with only two variants (checked 2026-10-22).
- **Baby collections grew** since the 2026-10-12 count: `dinosaur-baby-outfit` 37 → 49, `baby-dinosaur-bodysuits`
  20 → 27, `baby-girl-dinosaur-clothes` 30 → 39 (productsCount, includes drafts). catalog.json not yet re-counted for
  ACTIVE; do it at the Nov 1 refresh. Worth checking whether #48's unbuyable organic bodysuits are among them.

## 60. Kids' dinosaur shoes can't be bought in any kid size 🔴 HIGH — inventory setting — added 2026-10-23

Found while building the Day 33 `dinosaur-clothes` post (Shopify Admin API, 2026-10-23). **Every kid-size variant
(11 CHILD to 3 YOUTH, EU 28–34) on every ACTIVE kids' sneaker and slip-on is unbuyable:** inventory tracked, 0 units,
`inventoryPolicy: DENY`. 100 of 100 kid-size variants checked across two pages of results returned
`availableForSale: false`, on at least 15 products, including Cool T-Rex, Space Dinosaurs, Brontosaurus Vibes,
Cute Flower Dino's, Dinosauria, Halloween Fossils, Happy Dragons, Mixed Up Dino's, Pink Watercolor, Jurassic Stencil,
Loving Dinos, Tropical Flowers, Jurassic Expansion, Playful Dinos, Jurassic Island and Roaring Dino, plus the Playful
Dinos and Loving Dino slip-ons. The **women's and men's sizes on the same listings are still buyable.** The only
kid-size variants that can be bought belong to `dino-kid-sneakers`, which is DRAFT.

This looks new. On 2026-09-23 (#15) only the two heels had tracking on, and "every other made-to-order shoe has
inventory tracking switched off". Something has since switched it on for the kid sizes, possibly a POD app sync or
a bulk edit. The shopper sees a "Kid's Dinosaur Shoes" page where every kid size is sold out, six weeks before
Christmas. The Day 3 shoes guide, the Day 10 gifts-for-3-year-olds post and `dinosaur-shoes-for-kids` (29 products)
all send parents there.

**Fix (owner, inventory setting, gated):** on the kid-size variants, switch off "Track quantity" (or turn on
"Continue selling when out of stock"), to match the adult sizes. If the supplier really has dropped kid sizes, say
so: the kids' shoes collection and the kids' sections of the Day 3 post then need rewording (a rescue brief). The
Day 33 post leaves kids' shoes out until this is settled. Owner notified by push on 2026-10-23.

## 61. Free coloring page as a lead magnet 🟢 LOW — merchandising — added 2026-10-23

`dinosaur coloring pages printable` is 5,400/mo (Aug 8,100) at SD 21, and we can't rank for it: 7 of the top 10
titles are free libraries. We sell 3 coloring pages at $3.99 and a 3-pack at $7.99 (`dinosaur-printables`). One free
page (an email-gated or plain download) on a "free dinosaur coloring pages" post would let us compete for the term
and introduce the paid pages. Needs a free product or a file hosted on the store, so it's the owner's call. Not urgent.

Also noted 2026-10-23: a new live collection, `matching-family-dinosaur-christmas-pajamas` (7 ACTIVE, buyable), is
now in catalog.json. `kids-dinosaur-apparel` grew 185 → 208 (198 ACTIVE), `toddler-apparel` 37 → 45, `mamasaurus`
17 → 21, `dadasaurus-collection` 9 → 12.

## 62. ~~Nine new Christmas sweaters aren't in the Christmas collection~~ (done 2026-10-24); the Day 5 pajamas post now says something untrue 🟡 MEDIUM — catalog / blog correction — added 2026-10-24

- **#18 is solved on the product side.** Nine adult dinosaur Christmas sweaters went ACTIVE on 2026-10-18, all
  $79.99+ and buyable (Santa Rex, Tree Rex Ugly, Merry & Bright Stegosaurus, Sleighceratops, Fa La La La Roar, Wrap Rex,
  Pterodactyl Sleigh Ride, Santa Hat Dinos, Let It Snow Brachiosaurus). But they sit only in `dinosaur-apparel`,
  `adult-dinosaur-apparel`, `new-arrivals` and `best-sellers`. They are **not in `dinosaur-christmas`** and there is no
  sweater collection, so a shopper browsing Christmas won't find them. **Ask (owner, collections, gated):** add them to
  `dinosaur-christmas`, and consider a `dinosaur-christmas-sweaters` collection for the 4,400/mo December term. The
  Day 35 post will link products directly until then. The Cozy Christmas Dinos women's pajama pants and the Tree Rex
  sweatshirt are also missing from `dinosaur-christmas`.
- **The Day 5 `dinosaur-pajamas-for-adults` post is now wrong.** Its "Matching the family, honestly" section says
  "we do not make a matching adult-and-child pajama set". Since 2026-10-23 the Cozy Christmas Dinos collection does
  (adult pants, women's set, kids'/youth leggings, baby bodysuit; the kids' pieces are not sleepwear). It also cites
  185 kids' pieces (now 208). Editing a live post is gated: the fix is two sentences pointing to the new
  `dinosaur-christmas-pajamas` post. Worth doing before the November peak; the Day 34 post links to Day 5, so readers
  will cross between the two.
- **#60 still open:** Cool T-Rex kids' shoe, all seven kid sizes (11C–3Y) `availableForSale: false`, adult sizes
  buyable (checked 2026-10-24).
- **Update 2026-10-25 — collection half done, thank you.** A `dinosaur-christmas-sweaters` collection now exists
  (*Dinosaur Ugly Christmas Sweaters*, updated 2026-10-24): all nine knit sweaters + three printed Christmas
  sweatshirts live (storefront shows 12), and the sweaters are now in `dinosaur-christmas` too. The Day 35 post links it.
  One stray: the **Jingle Bell Roar youth sweatshirt is DRAFT** inside the collection; harmless (customers don't see it)
  but if it's meant to launch, it's the only kids' item in the range. **Still open:** the Day 5
  `dinosaur-pajamas-for-adults` post still says "we do not make a matching adult-and-child pajama set" (re-checked live
  2026-10-25). Two-sentence fix, gated.

## 63. Ubersuggest's 100-reports/day quota was used up before the 11:06 UTC routine ran; `dinosaur-hats` fell out of the top 100 🟠 HIGH — tooling / SEO — added 2026-10-26

- **Quota.** On Monday 2026-10-26 the first `project_position_info` call succeeded, then `domain_overview` and
  `keyword_overview` both returned **HTTP 403 "You have reached the daily reports limit: 100"** at about 11:09 UTC.
  This routine had made one report call. Something else on the account spent the day's 100 reports first (another
  routine, a manual session, or a quota window that doesn't reset at midnight UTC). Effect: the day's article could
  not be verified, so it was committed as a draft, not published (CLAUDE.md: never write against a stale number).
  **Ask (owner):** check what else uses this Ubersuggest login and when the quota resets; either move other jobs
  after 12:00 UTC or upgrade the plan (https://ubersuggest.com/en/pricing). Agent side: the routine needs about
  5–15 report calls a day; weekly/monthly runs need more.
- **`dinosaur-hats` collection lost #3 for `dinosaur hat` (1,600/mo, Oct 2,400, SD 20).** Rank tracking: #3 on
  2026-09-30, gone from the top 100 by 2026-10-21; Google now shows the Colorful Dino's bucket hat product page at
  #29 instead. The collection was edited 2026-10-25 (updatedAt), after the drop, so that edit isn't the cause. Its
  description is a generic accordion block that promises "sun hats", which we don't sell, and it still holds two
  DRAFT hats (Diplodocus dad hat, DILF Fossils). The Day 36 `dinosaur-hats` post links the collection twice to
  help it recover. **Ask (owner, gated):** replace the "sun hats" line and consider a collection-copy brief; the agent
  can draft one on request.
- **Update 2026-10-27:** quota was available at 11:08 UTC today (about 20 report calls made, no 403s). One bad day so
  far, not a pattern. Keep open one more week; close if no repeat by the 2026-11-02 Monday run.
  `dinosaur-hats` post went live 2026-10-27; watch the collection's rank in the 2026-11-02 pull.

## 64. Piggyback Dino Dad tee lists a 5XL size guide but sells only S–3XL; catalog snapshot undercounts men's tees 🟢 LOW — product copy / data — added 2026-10-27

- **Listing mismatch.** `piggyback-dino-dad-mens-dinosaur-t-shirt` (ACTIVE) prints a size guide running XS–5XL, but
  its variants are S–3XL only. A customer who reads the chart and wants 4XL or 5XL can't buy it. **Ask (owner,
  gated):** either add XS/4XL/5XL variants if the blank supports them (the sibling Cool Dadasaurus Rex tee sells
  XS–5XL), or trim the chart to S–3XL. The Day 37 men's shirt post states S–3XL, per the variants.
- **Catalog drift.** `data/catalog.json` (2026-10-01 snapshot) has `mens-dinosaur-t-shirts` at 55 products; Shopify
  says 62 today (including 3 DRAFT and 1 ARCHIVED among the first 60). Refresh on the 2026-11-01 monthly run.

## 65. Flying-dinosaur pages compete with each other; the Christmas hub misses its November spike; five slides sit in DRAFT 🟡 MEDIUM — blog consolidation / SEO / catalog — added 2026-10-29

- **Two live pages and two drafts on one intent.** `/blogs/blog/flying-dinosaurs-the-complete-guide-to-prehistoric-creatures-of-the-sky-2`
  ranks **#9 for `flying dinosaurs names` (5,400/mo)**. `/blogs/dinosaur-facts/names-of-dinosaurs-that-fly-exploring-the-myth-of-flying-dinosaurs`
  (Feb 2025) targets the same phrase and ranks for nothing in the US. Two unpublished drafts share the winner's title
  (`…-of-the-sky`, `…-of-the-sky-1`). The live winner's excerpt is a stray fragment (*"Yes—but they looked nothing like
  pterosaurs."*), it has no meta description, and its body repeats the H1. It also has three factual errors
  (Dracorex called a theropod; "flight evolved four times"; unsupported speed figures). **Ask (owner, gated):**
  approve `content/rescues/2026-10-29-flying-dinosaurs-rescue.md`: replace the body, set the meta description and
  excerpt, 301 the 2025 page to the winner, delete the two drafts.
- **`dinosaur christmas decorations` does 3,600 in November** (590/mo avg, Dec 1,900, SD 25), and the Day 9
  `dinosaur-christmas` hub, which is about theming the whole house, is the page that should own it. The hub ranks
  for nothing yet. **Ask (owner, gated, optional):** a light edit to the live hub before mid-November, e.g. SEO title
  *"Dinosaur Christmas Decorations & Gifts: Theme the Whole House"* and an H2 that reads "Dinosaur Christmas
  decorations, room by room". No new page: that would split the intent.
- **Five dinosaur slides in DRAFT** since 2026-10-24 (Bright Dinos, Blush Bloom Dinos, Emerald Jewel Dinos women's;
  Dino Nuggies, Fossil Botanica men's; $49.99). FYI only: if they're meant to launch, `dinosaur slides` is 880/mo
  (SD 19), but its SERP is playground slides and slideshow templates, so it's a weak blog target either way.

## 66. Monthly catalog refresh, 2026-11-01: gifts restocked, a Black Friday collection, stale blocklist entries 🟡 MEDIUM — catalog / merchandising — added 2026-11-01

Found in the monthly recount of all 106 collections (live Shopify, read-only, 2026-11-01). Full counts are in `data/catalog.json`.

- **Gift collections are now stocked.** `unique-dinosaur-gifts` went from 3 to 46 ACTIVE, and there's a new
  `dinosaur-gifts` collection (56/56). The #12 consolidation brief was written when neither existed. **Ask:** if
  the brief is approved, it should link `dinosaur-gifts` as its main collection. I can revise the brief before
  that, which needs no approval.
- **New `black-friday` collection (217/217).** It's FYI only. No blog post links it, and none will without the
  owner's word on dates and discounts, which the charter keeps gated.
- **Two blocklisted collections now have live products.** `personalized-dinosaur-shirt` (on the empty list) has 3
  products, 2 ACTIVE. `personalized` (on the draft-heavy list) has 4 ACTIVE of 9. Both stay blocklisted in
  `catalog.json` until they're deep enough to link: two or four products don't support a "personalized" article.
  `unique-dinosaur-gifts` was on the draft-heavy list at 3/3 and now has 46, so it can come off once checked.
- **Big October growth:** dinosaur-christmas 45 → 65 ACTIVE, men's and women's sweatshirts 6 → 20 and 6 → 21,
  dinosaur-baby-outfit 35 → 47, toddler-shirts 16 → 22. The Day 16 sweatshirt post and the Day 22 infant post
  list ranges that are now smaller than what the store sells. Owner, optional: refresh those posts after the
  holidays (gated, because they're live pages).
- Still empty, unchanged: `dinosaur-masks` (`dino mask` 8,100/mo in this month's scan), `hooded-dinosaur-blankets`,
  `dinosaur-dress-socks` (#1).


## 67. Weekly rank check, 2026-11-02: `dinosaur shirts` fell to #62; an ACTIVE product titled "Coming Soon" ranks #2; `dinosaur coloring pages` is 49,500/mo at SD 28 🟡 MEDIUM — SEO / product copy / merchandising — added 2026-11-02

From `project_position_info` (locId 2840, collections 10-07 to 10-28) and Shopify (read-only), 2026-11-02.

- **`dinosaur shirts` (2,900/mo): #16 last week → #62.** Google now picks `mens-dinosaur-t-shirts` for the term
  instead of a general shirts page. `dinosaur outfits for adults` (6,600) went from #6 last week to #33 on the dresses
  collection. Both look like Google swapping which of our pages it shows, not a penalty. No action yet; watch on
  09 Nov. If they don't recover, the fix is a shirts-hub brief that points all "dinosaur shirts" intent at one URL.
- **An ACTIVE product is titled "Coming Soon - Women's Dinosaur Shirt"** (in `mamasaurus`) and it ranks **#2 for
  `womens dinosaur shirt` (320/mo)**. A searcher lands on a "Coming Soon" title. **Fix (owner, product copy, gated):**
  give it its real design name, or draft it if it really isn't ready. Keep the handle so the ranking survives.
- **`dinosaur coloring pages`: 49,500/mo, SD 28, flat all year** (Dec 33,100). It's the largest term under SD 30 the
  routine has found. No live post owns it. We can't write it as text alone: it needs free printable pages
  (PDF/PNG line art) on the page. That's #61's lead-magnet idea at a far bigger scale. **Owner decision:** supply or
  approve 10–20 simple line-art pages, and I'll write the hub around them and link `dinosaur-printables` (11).
  *2026-11-04:* the same line art would also unlock `dinosaur drawing easy` (9,900/mo, SD 31, Jan–May 12,100), a
  step-by-step drawing guide. The Day 45 crafts page links the paid printables and can link the hub when it exists.
- **#60 re-checked today: still broken.** Every kid-size variant on the first five ACTIVE kids' sneakers is
  `availableForSale: false` (`DENY`, 0 stock); adult sizes on the same listings are buyable.

## 68. Birthday-tee listings disagree on shipping time and spec; Four Rex has no time estimate 🟢 LOW — product copy — added 2026-11-08

Found while writing the Day 49 `dinosaur birthday shirt` guide (live Shopify, 2026-11-08). The five toddler
birthday garments are one range but their listings were written at different times:

- **Shipping estimates differ.** One-A-Saurus, Two Rex, Birthday Rex (and Name-Saurus) say production 2–5 +
  shipping 3–4 business days. *Three Rex* says 2–4 + **3–8**. *Four Rex* (new 2026-11-07) gives **no estimate at
  all**, just "printed to order… tracking details are provided once your order ships." A parent ordering for a
  party date can't plan from that. The article quotes the 2–5 + 3–4 majority, notes Three Rex is longer, and advises
  ordering three weeks ahead.
- **Three Rex is missing the size guide and the heather fabric line** that Two Rex, Four Rex and Birthday Rex carry
  (2T 15½"×12" to 5T 18½"×15"; heather 52/48 cotton-poly). Its description also starts with a block of raw CSS
  (`body { font-family: Arial…`), which shows up as text in the plain-text description and possibly in search
  snippets.

**Fix (owner, product copy — gated):** copy the Two Rex shipping block and size guide into Three Rex and Four Rex,
and strip the CSS from Three Rex.

**Update 2026-11-09:** the Two Rex listing says it "matches our Three Rex shirt for siblings or next year", but Three
Rex is the full-color design; the one that matches Two Rex's line art is Four Rex. Change that line to Four Rex when
the copy is touched.

## 69. Five party-guide pages for one keyword: two live, three drafts; `dinosaur birthday party ideas` has no clear owner 🟡 MEDIUM — blog consolidation / SEO — added 2026-11-11

Found while picking the Day 53 target (live Shopify, 2026-11-11). `dinosaur birthday party ideas` is 480/mo, SD 29,
with a January high of 880 (Ubersuggest, locId 2840, 2026-11-11), and the store has five pages on that topic:

- **Live:** `blog/the-ultimate-happy-birthday-t-rex-party-for-kids` (2020-04-26) and
  `dinosaur-birthday-party/the-ultimate-guide-to-throwing-an-unforgettable-dinosaur-birthday-party` (2024-09-26).
- **Unpublished drafts:** `6-steps-for-the-best-kids-dinosaur-party-ever`,
  `ultimate-dinosaur-birthday-party-guide-15-ideas-to-make-it-dino-mite` and its duplicate `…-dino-mite-1`.

The routine can't add a sixth page without making the split worse, and it can't merge live pages (charter). The new
age-specific posts (first birthday, Two Rex, Three Rex, party games) give a natural hub structure.

**Fix (owner, gated):** pick one live guide as the hub (the 2024 one is newer), 301 the 2020 post into it, delete the
three drafts, and let the routine draft the hub's rewrite brief in `content/rescues/` with links to the four age posts.
Say the word and it goes in the queue.


## 70. Party favors: we sell only single stickers, a party printable sits in DRAFT, and there's no favor landing page 🟢 LOW — merchandising — added 2026-11-12

Found while writing the Day 53 `dinosaur party favors` post (1,300/mo, SD 32, Jan 1,300; Ubersuggest, locId 2840,
2026-11-12). Checked in Shopify 2026-11-12:

- **Single stickers only.** Every ACTIVE item in `dinosaur-stickers` is one sticker ($3.29–$8.25). A parent filling
  ten favor bags has to add ten stickers to the cart one by one. A **sticker sheet or 10-pack** at a per-sticker
  discount is the natural favor product; the only pack in the collection ("Dinosaur Sticker Pack", marketplace handle)
  is DRAFT and unavailable (see #39).
- **"Dino Party Food - Printable Kids Dinosaur Party Recipe Pack (PDF)", $9.99, is DRAFT** inside
  `dinosaur-printables`. If it's finished, it fits the party posts (five now live) and could be linked from them.
  If it's parked on purpose, ignore this line.
- **No favor/party collection.** The SERP's #3 result is a DA 27 shop's party-supplies collection. A small
  "Dinosaur Party Favors" collection (stickers + coloring printables + the birthday tees) would give the new post and
  the four age-series posts one commercial page to point at. Gated: creating collections needs the owner.

**Fix (owner):** decide on a sticker pack and the recipe pack; say yes to a favors collection and the routine will
draft its copy.

## 71. Bags: the duffle, fanny pack and drawstring bag sit in no bag collection; no "all bags" landing page; Neon Rex backpack stock reads −2 🟢 LOW — catalog / merchandising — added 2026-11-13

Found while writing the Day 54 `dinosaur bag` hub (720/mo, SD 17; `dino bag` 720/mo, SD 11; Ubersuggest, locId 2840,
2026-11-13). Checked in Shopify 2026-11-13:

- **Three bags have no bag home.** Colorful Dinos duffle ($99.99), Colorful Dinos fanny pack ($39.99) and Blue and
  White Raptors drawstring bag ($27.99) are ACTIVE but only in `new-arrivals`, `best-sellers` and
  `unique-dinosaur-gifts` (the drawstring also in `kids-dinosaur-apparel`). Someone browsing bags never sees them. The
  hub post links them as products.
- **No parent "Dinosaur Bags" collection.** We have four separate bag collections (backpack 14, purses 24, tote 50,
  laptop-bags 2). Walmart ranks #2 for `dinosaur bag` with one combined "dino bags and backpacks" page. A combined
  `dinosaur-bags` collection (all 93 bags) is the commercial page this keyword wants, and the new post would point to it.
- **Neon Rex backpack inventory is odd.** The Adult variant shows `inventoryQuantity: -2` with policy DENY; Youth and
  Child show 0. Shopify still reports all three `availableForSale: true` (likely the fulfilment app manages stock).
  If the −2 means two orders were oversold, check that they were fulfilled. Its Christmas order-by date is Nov 18.

**Fix (owner, gated):** add the three bags to a bag collection, or say yes to a combined `dinosaur-bags` collection and
the routine will draft its copy; glance at the Neon Rex orders.

## 72. Demand we can't sell into: lunch boxes, water bottles, keychains, Valentine's products 🟢 LOW — merchandising — added 2026-11-14

Found in the Day 55 discovery pass (Ubersuggest `keyword_suggestions`, locId 2840, 2026-11-14). Each term is winnable at
DA 17, but we stock nothing to link (charter principle 2), so none of them can be written:

| Term | Volume | SD | CPC | What we stock |
|---|---|---|---|---|
| `dinosaur lunch box` | 1,300/mo | 21 | $0.81 | nothing |
| `dinosaur water bottle` | 880/mo | 19 | $0.42 | 1 (Dino Nuggies water bottle) |
| `dinosaur keychain` | 880/mo | 24 | $0.82 | nothing |
| `dinosaur valentines box` / `dinosaur valentines card` | 1,300 / 720 | 27 / 30 | ~$0 | no Valentine product; 11 printables, none Valentine's |

The cheapest test is a **printable dinosaur Valentine card pack** in `dinosaur-printables`. It's a digital download like
the coloring pages already there, and it would give the queued `dinosaur valentines box` post (late December) something
to sell. Lunch boxes and bottles would need a POD partner that makes them. **Ask (owner, gated):** say whether any of
these are worth adding before February.

*2026-12-17:* the `dinosaur valentines box` post is live-bound (Day 88). It sells stickers, coloring printables and the
three "love" kids/baby shirts, which works, but a **printable dinosaur Valentine card pack** would now have a page
pointing straight at it (and `dinosaur valentines card` is 720/mo SD 30). It would need to be listed by mid-January to
catch the Feb 12,100 peak. Still gated (new product).

## 73. The Day 36 `dinosaur-hats` post is unpublished — taken down 2026-10-30, three days after it went live 🟡 MEDIUM — blog / SEO — added 2026-11-14

Found 2026-11-14 while checking for existing posts. `gid://shopify/Article/635087224982`
(`/blogs/blog/dinosaur-hats`, *Dinosaur Hats: Bucket Hats, Dad Hats, Beanies and How to Pick One*) now reads
`isPublished: false`, `publishedAt: null`, `updatedAt: 2026-10-30T14:00:15Z`. It went live 2026-10-27 11:10 UTC. No routine
run touched it (every run's article calls are `articleCreate` on its own new post). So the post has been off the site
through the `dinosaur hat` peak (1,600/mo, Oct 2,400, SD 20), while `/collections/dinosaur-hats` is still recovering
from the drop logged above (it fell out of the top 100 by 2026-10-21).

I checked all 53 posts this routine has published, by ID: **the other 52 are live.** Only this one is down.

**Ask (owner):** if you unpublished it on purpose, say why and I'll mark the keyword. If not, republish it in Shopify
admin (Online Store → Blog posts → *Dinosaur Hats* → Visible). I haven't republished it: it's an existing page, so
under the charter it's yours to decide.

## 74. ~~Ubersuggest rank tracking skipped its 2026-11-11 collection; the 11-16 weekly pull has no new data~~ ✅ CLOSED 2027-01-01 (resolved itself 2026-11-23) — added 2026-11-16

`project_position_info` (locId 2840, 2026-10-17..2026-11-16) returned `done: true` with `next_update: 2026-11-11`, but
the latest collection is still **2026-11-04** (82 of 91 keywords; 5 have no date). Last week's report promised 11-11.
So the 11-16 snapshot in `data/metrics.json` repeats 11-09's positions, and `domain_overview` still has no November
traffic estimate (Oct 1,117). Nothing to fix on our side yet. **Next Monday (11-23):** if the latest collection is
still 11-04, check the project's tracking settings in the Ubersuggest UI (credits, paused tracking), since a three-week
gap would leave the 90-day target (2026-11-28) with no measurement.

**Update 2026-11-23: resolved on its own.** The 11-23 pull has a **2026-11-19** collection for 67 of 91 keywords
(16 still dated 11-04, 3 dated 10-28, 5 undated); `next_update` 2026-11-26. No settings check needed. Close at the Dec 1 prune.

## 75. No dinosaur bingo cards to sell: `dinosaur bingo` is 480/mo (Dec 720) and the SERP wants the cards 🟢 LOW — merchandising — added 2026-11-17

`dinosaur bingo` pulled 2026-11-17 (locId 2840): 480/mo, **Dec 720 peak**, Jun 590, SD 22, $0.23 CPC. The SERP is
transactional: an Etsy bingo listing (DA 92) #1, a small shop's boxed bingo game (DA 10) #2, a bingobaker card generator
#3, then video and popular products. Someone searching wants cards to print or a game to buy, so an article alone
can't rank, and we have nothing to sell into it. A **printable dinosaur bingo set** (say 10–20 unique cards plus a
caller sheet, PDF) would fit next to the $3.99–$7.99 coloring pages in `dinosaur-printables`. The #2 result is a DA 10
product page, which says a product page of our own could rank. If it's made, I'll write the article around it. Missing
the December peak this year is fine; the June 590 bump is the realistic first target.

**Ask (owner):** decide whether a printable bingo set is worth making. No action needed otherwise.

## 76. Four live "T-Rex facts" posts and two drafts compete for `t rex facts` (5,400/mo) 🟡 MEDIUM — blog consolidation / SEO — added 2026-11-18

`t rex facts` pulled 2026-11-18 (locId 2840): **5,400/mo, Mar–May 8,100–9,900**, SD 29, **$2.85 CPC**. That makes it
winnable and valuable. But the `blog` blog already has four live posts on it: *T-Rex Facts: 25 Mind-Blowing Discoveries…*,
*Top 10 T. Rex Facts That Will Blow Your Mind (2026 Edition)*, *T-Rex Facts: Everything You Need to Know…*, and
*T-Rex Diet Facts*. `dinosaur-facts` has *Tyrannosaurus Rex: The Mighty Dinosaur*, and two more sit as drafts (*T Rex
Information Facts*, *T. Rex Skeleton Facts*). I haven't checked whether any of them rank yet. This is the same pattern
as the gifts cluster (#12): several pages splitting one intent. A new post would make it worse, so I'm not writing one.

**Next step (agent, at the 2026-12-01 monthly scan):** run `page_overview` on each live URL, pick the canonical, and
write a consolidation brief ahead of the March ramp. **Ask (owner):** none yet. The brief will need approval because it
touches live pages.

## 77. Google keeps swapping which of our own URLs ranks for a head term (product vs collection vs blog) 🟡 MEDIUM — SEO / internal linking — added 2026-11-23

The 2026-11-23 weekly pull (`project_position_info`, locId 2840, collections 10-28 → 11-19) shows paired moves where
one URL rises as another falls for nearly the same query:
- `dinosaur backpacks` (5,400) 2 → 26, now on a single product (`colorful-dinos-kids-dinosaur-backpack`), while
  `dinosaur backpack` (5,400) 35 → 2 on the blog post `dinosaur-backpacks`.
- `dinosaur purses` (1,000) 1 → 26 on `neon-dinos-dinosaur-purse`, while `dinosaur purse` 19 → 1 on another purse product.
- `dinosaur phone cases` (880) 1 → 39 on a product; `dinosaur hoodie` (1,600) 1 → 18 on a product; `dinosaur socks`
  (880) 7 → 34 on a product.

When Google can't tell which page is the answer, it rotates between them and none holds. The usual fix is to make the
collection the clear owner: product pages link up to the collection with the head-term anchor, the blog post links to
the collection, and the collection gets the copy. That touches product copy and collection descriptions, so it's gated.
Not urgent enough to act on one week of data: some of this is the 11-19 collection catching URLs mid-swap.

**Next step (agent, Dec 1 scan):** compare two collections (11-19 and the next one) for these five terms; if the swaps
persist, write a short internal-linking brief per collection. **Ask (owner):** none yet.

**Update 2026-11-30 (weekly pull, 11-19 → 11-26 collection):** the swaps persist and are still moving. `dinosaur purse`
1 → 11 while `dinosaur purses` 26 → 16; `dinosaur backpacks` 26 → 19 (still a product) while `dinosaur backpack` 2 → 1
(blog post); `dinosaur clothes for adults` 2 → 35 (a product page replaced the collection); `dinosaur hoodie` 18 → 4. New
instance: `irritator` (14,800/mo) jumped 37 → 4, but the URL is the **tag page** `/blogs/dinosaur-facts/tagged/irritator`,
not the Irritator article. Tag pages are thin and unstable; the article should hold that rank. Two collections now show
the pattern, so the Dec 1 scan writes the internal-linking briefs (purses, backpacks, adult apparel) and checks why the
Irritator article lost out to its own tag page.

**Update 2026-12-07 (weekly pull, 12-03 collection, 89 of 91 keywords):** mostly resolving in our favor. The
collections took the head terms back: `dinosaur hoodie` 3, `dinosaur hat` 4, `dinosaur swimsuits` 2, `dinosaur leggings`
2, `dinosaur clothes for adults` 2, `dinosaur backpacks` 14, `dinosaur phone cases` 14 (all on the collection URL now).
Top 3 went 11 → 26 and average position 12.90 → 9.96. Still swapping: `dinosaur backpack` 2 → 26 (the blog post lost
it to `tiny-dinos-kids-dinosaur-backpack`), `dinosaur purse` 1 → 13 and `dinosaur purses` 26 → 10 on two different
purse products, `dinosaur posters` 4 → 27 and `dinosaur blanket` 10 → 27 (both now on the collection, lower). `irritator`
moved off the tag page back to the article, but at 46. **Next step (agent):** the internal-linking briefs narrow to
**purses, backpacks, posters, blankets**; the others no longer need one.

**Update 2026-12-28 (weekly pull, 12-17 → 12-24 collection):** two new swaps, both away from the collection.
`dinosaur socks` (880) **6 → 28**, now on the `4th-of-july-stripes-dinosaur-socks` product, and `dinosaur shirts` (2,900)
**9 → 19**, now on the `t-reps` product. `dinosaur purse` 12 → 33 is still a product page. `dino kidswear` recovered 6 → 4
on the collection. Average position 8.26 → 11.55. One collection isn't enough to act on, but socks lost the
collection URL in the same month the socks rewrite brief (`content/rescues/2026-10-02-dinosaur-socks-rewrite.md`) has
been waiting. **Next step (agent, Jan 1 scan):** if socks and shirts are still on product URLs in the 12-31 collection,
add **socks and shirts** to the internal-linking briefs.

## 78. Two live `dinosaur-facts` posts are labeled with the wrong period 🟢 LOW — blog accuracy — added 2026-11-27

Found during the Day 68 Shopify title search for Cretaceous posts:
- **"Amygdalodon: The Graceful Giant of the Late Cretaceous"** (`amygdalodon-the-graceful-giant-of-the-late-cretaceous`,
  live). *Amygdalodon* is an Early–Middle Jurassic sauropod from Argentina, not Cretaceous. The title is wrong; the body
  hasn't been checked.
- **"Amargasaurus: The Remarkable Sauropod of the Early Cretaceous"** has the handle
  `amargasaurus-the-remarkable-sauropod-of-the-late-jurassic`, live. The title is right; the handle is the old wrong
  one. Changing a live handle needs a redirect, so leave the handle alone unless the owner wants it tidied.

The 300+ species posts were bulk-written; there are probably more like this. They matter more now that the
`cretaceous-period` hub (and tomorrow's `jurassic-period`) points readers at them. Editing live posts is gated.

**Two more found 2026-11-28** (Day 69 `jurassic period` title search), both live, neither linked:
- **"Atlascopcosaurus: The Gentle Giant of the Late Jurassic"**: *Atlascopcosaurus* is a small Early Cretaceous
  ornithopod from Victoria, Australia (about 115 million years old). Both "giant" and "Late Jurassic" are wrong.
- **"Aragosaurus: The Gentle Giant of the Late Jurassic"**: *Aragosaurus* is an Early Cretaceous sauropod from Spain.
  The "giant" part is fair; the period is wrong.

**Next step (agent):** spot-check the period in the titles of the species posts the period hubs link to before
linking them (done for the Day 68 13 and the Day 69 17). **Ask (owner):** correct the Amygdalodon title and check its body; optional
handle fix with a redirect for Amargasaurus.

## 79. Monthly opportunity scan, 2026-12-01: 672 duplicate meta descriptions, a 27,100/mo term at #21, and costume demand we can't sell 🟡 MEDIUM — SEO / merchandising — added 2026-12-01

From `seo_opportunities` (project 0e26…5e39, 2026-12-01). It has 1,766 keyword rows (551 new-content, 1,215
existing-content, 0 quick wins) and 5 site-audit items:
- **Site audit:** **672 pages with duplicate meta descriptions**, 199 long titles, 8 duplicate titles, 4 thin pages and
  2 short titles. The 672 are almost certainly product pages using the theme's default description. A Shopify SEO-app
  bulk template ("{product title}: dinosaur {product type} from Jurassic Apparel…") would fix most of them at once.
  **Ask (owner):** decide whether to bulk-template product meta descriptions. This is a theme/product-copy change, so
  it's gated.
- **Striking distance (existing pages, positions 8–40, ≥1,900/mo, SD ≤ 35):** `dinosaurs that fly` 27,100 #21
  (flying-dinosaurs post, #65), `alamosaurus dinosaur` 9,900 #15, `size of velociraptor` 8,100 #20, `dinosaur
  ornithomimus` 6,600 #22, `dinosaur carnivore` 6,600 #15, the T. rex facts set (#76), `how to spell dinosaur` 4,400
  #20, `dinosaur pentaceratops` 4,400 #29 (SD 17), `dinosaur outfits for adults` 3,600 #14, `dinosaur blanket` 3,600
  #15, `valentine dinosaurs` 2,400 #27 (needs to be done by mid-January). The agent will turn the top species ones into
  short briefs one at a time, between daily articles.
- **Archaeopteryx check (from Day 69):** the `archaeopteryx-the-bridge-between-dinosaurs-and-birds` post ranks only for
  long-tail terms (#21–#46, all ≤210/mo). It doesn't rank for `archaeopteryx` itself (60,500, SD 30). That makes it a
  rescue candidate for a full rewrite. It's queued behind #65 and #76.
- **Unserved demand (new_content, SD ≤ 30):** `dino mask` 8,100, `dinosaur blow up` 6,600, `inflatable dinosaur`
  5,400, `t rex costume` 5,400, `childrens inflatable dinosaur costume` 4,400, `party supplies dinosaur` 4,400 (SD 15),
  `dinosaur costume adult` 3,600, `dinosaur onesie` 3,600, `dinosaur cookie cutters` 1,900 (SD 15). We stock none of
  these. Costumes and inflatables peak in October. **Ask (owner):** decide by June 2027 whether to add any costume or
  inflatable product; it extends #14 and #6.


## 80. Two live "Stegosaurus Facts" posts in `blog` compete with each other and with the `dinosaur-facts` file 🟢 LOW — blog consolidation / SEO — added 2026-12-02

Found while checking for an existing owner of `stegosaurus vs allosaurus` (Shopify `articles`, 2026-12-02). Three live
posts cover the same species:
- `/blogs/blog/stegosaurus-facts-everything-you-need-to-know-about-the-plated-dinosaur`
- `/blogs/blog/stegosaurus-facts-the-complete-guide-to-the-plated-dinosaur`
- `/blogs/dinosaur-facts/stegosaurus`

This is the same pattern as #76 (T. rex facts) and Triceratops, which has the same two-title pair in `blog`, one live and
one draft. **Two-minute version:** unpublish or 301 the newer `blog` duplicate into the older one. The full fix belongs
in the species-post sweep in `STRATEGY.md`. Today's article links only the `dinosaur-facts` file.

## 81. Spinosaurus: no ACTIVE products, and two near-duplicate live "Hell Heron" posts in `blog` 🟢 LOW — merchandising / blog consolidation — added 2026-12-03

Found while vetting tomorrow's target (Shopify `products` and `articles`, 2026-12-03).
- *(2027-01-01: this ask is merged into #86.)* **No sellable Spinosaurus product.** `products(query: "title:*spinosaurus* AND status:active")` returns nothing, yet
  `t rex vs spinosaurus` is 5,400/mo (SD 34; Mar 12,100) and Spinosaurus is a top-five kid favorite. A matchup page can
  only sell the T. rex side. **Ask:** is one Spinosaurus print (adult tee + kids tee) worth adding to the POD line?
- **Duplicate posts.** Four Spinosaurus posts are live in `blog`, and two of them are the same story:
  `spinosaurus-mirabilis-the-hell-heron-discovery-thats-rewriting-dinosaur-history` and
  `spinosaurus-mirabilis-the-hell-heron-dinosaur-discovered-in-the-sahara`. Four more sit in DRAFT. This is the same
  pattern as #76 and #80. **Two-minute version:** 301 the newer Hell Heron post into the older one.

## 82. A live Spinosaurus post links off-domain to `jurassicapparel.shop` 🟢 LOW — blog accuracy / internal linking — added 2026-12-04

Found while reading `blog/spinosaurus-the-river-monster-that-keeps-changing` (live, `gid://shopify/Article/578375221398`)
to keep today's `t-rex-vs-spinosaurus` consistent with it. Its closing line links "dinosaur apparel" to
`https://jurassicapparel.shop/collections/all`, not `jurassicapparel.com`. From this container that URL returned
**502** (2026-12-04); that may be the sandbox proxy rather than the domain, so it's unconfirmed. Either way an
off-domain link passes no internal link equity, and if the `.shop` domain isn't ours or doesn't redirect, it's a dead
link on a page we now link to. **Ask (gated: edits a live page):** change it to `/collections/dinosaur-apparel`. Worth a
quick search for other posts written in the same batch (Jan 2026) that carry the same link.

## 83. `mosasaurus vs megalodon` is 6,600/mo at SD 27, and we have nothing to sell into it 🟡 MEDIUM — merchandising — added 2026-12-11

Found while choosing the next matchup (`keyword_overview`, locId 2840, 2026-12-11): **6,600/mo, SD 27, Mar 9,900
peak** — more than ten times today's target and well inside the winnable band. But `products(query: "title:*mosasaurus*
OR *megalodon* OR *plesiosaur* OR *shark*")` returns **zero ACTIVE products**, no live post covers either animal, and
neither is a dinosaur, so a page now would be traffic with no product to land on. **Ask:** is a sea-monster print
(Mosasaurus and/or Megalodon; adult tee, kids tee, mug) worth adding to the POD line? If it's live by late January, the
article ships 6–8 weeks ahead of the March peak. Without it, I'll hold the keyword rather than write a page that sells
only generic dinosaur shirts.

## 84. Live product pages showing sold out: Brontosaurus Vibes girls' shoes and the Dino Adventure coloring book 🟢 LOW — merchandising — added 2026-12-14

Found while picking products for the Apatosaurus vs Brontosaurus article (products query, 2026-12-14):

| Product | Status | Inventory | Policy | Buyable? |
|---|---|---|---|---|
| `brontosaurus-vibes` (Brontosaurus Vibes – Girls Dinosaur Shoes) | ACTIVE | 0, tracked | DENY | **No** (first 3 variants `availableForSale: false`) |
| `dino-adventure-kids-dinosaur-coloring-book` | ACTIVE | 0, tracked | DENY | **No** |
| `purple-dinos-girls-dinosaur-sneaker` (Purple Brontosaurus – Girls Dinosaur Sneaker) | ACTIVE | 0, tracked | DENY | Yes, oddly (first 3 variants `availableForSale: true`) |

The first two are live, indexed pages a shopper can land on and not buy. If they're print-on-demand, the fix is
probably the same as the rest of the catalog's POD lines (inventory not tracked, or stock set like the 9,999-per-variant
items). If they're discontinued, draft them. The third looks fine to shoppers but its inventory record disagrees with
itself, so it's worth a look at the same time. **Owner action** (product edits are gated). Not linked from any article.

## 85. Hidden `dinosaur-eggs` draft in the `blog` blog, not tracked in this repo 🟢 LOW — content — added 2026-12-25

Found during Day 96's duplicate check (`articles(query: "title:*egg*")`, 2026-12-25): **Dinosaur Eggs: What Fossil Eggs
Tell Us About How Dinosaurs Started Life** (`gid://shopify/Article/635995160726`, handle `dinosaur-eggs`, author Jurassic
Apparel, created 2026-12-14, `isPublished: false`). Nothing in `content/articles/` or `git log` matches it, so it didn't
come from this routine. Its summary covers fossil eggs (the 1923 Gobi find, egg size, shell color, Maiasaura nesting)
and ends with "easy dinosaur egg activities for kids." Day 96's `dinosaur-easter-eggs` page is Easter decorating and egg
hunts, so the overlap is small and the handles differ. **Owner question:** is this a draft you're holding on purpose, or
should it go live (it would be a natural internal link from the Easter eggs page)? I haven't touched it. Publishing or
editing an existing article is outside standing approval.

## 86. No Spinosaurus product in the catalog 🟡 MEDIUM — merchandising — added 2026-12-26

Product search `title:*spinosaurus* OR title:*baryonyx*` (2026-12-26) returned only the Baryonyx adult shirt and hoodie;
no product of any status has "Spinosaurus" in the title. Day 96 flagged a possible search-syntax miss; this broader
query rules that out. The blog now has **five live Spinosaurus matchup pages** (t-rex-vs-spinosaurus,
spinosaurus-vs-giganotosaurus, spinosaurus-vs-indominus-rex, baryonyx-vs-spinosaurus, plus the river-monster story)
covering well over 2,000 searches/mo between them (Ubersuggest locId 2840), and each one has to sell a different
species. **Owner question:** add a Spinosaurus design to the adult shirt/hoodie line (same template as the Baryonyx and
Allosaurus pieces)? Creating products is outside standing approval.

## 87. The live Carnotaurus fact file has two factual errors, and `carnotaurus size` is 2,400/mo at SD 25 🟢 LOW — blog accuracy / rescue candidate — added 2026-12-27

`/blogs/dinosaur-facts/carnotaurus` (read via Admin API 2026-12-27) says Carnotaurus appeared in **"The Good Dinosaur"**.
It didn't: the film is Disney's *Dinosaur* (2000). It also calls its habitat "semi-arid… open plains", but the La Colonia
Formation it comes from is usually read as a coastal or estuarine setting. Its sources are bare homepage links (amnh.org,
science.org, imdb.com). Meanwhile `carnotaurus size` is **2,400/mo, SD 25, $0.16 CPC** (Ubersuggest `keyword_overview`,
locId 2840, 2026-12-27; 1,900–2,900 all year). That profile is the natural owner for the term. **Rescue candidate for
the Jan 1 scan:** fix the two errors, add a sourced size section. Editing a live page is gated, so this needs a brief in
`content/rescues/` and owner approval. No Carnotaurus product exists either (`title:*carnotaurus*` returned none).

## 88. The live Carcharodontosaurus fact file has factual errors, and there's no Carcharodontosaurus product 🟢 LOW — blog accuracy / merchandising — added 2026-12-29

`/blogs/dinosaur-facts/carcharodonto-saurus` (read via Admin API 2026-12-29; live since 2024-07-27, AI-written) says the
fossils "reveal a long neck", credits it with a "lightweight body structure", and says it may have hunted "in packs".
None of that is supported: carcharodontosaurid necks were short and heavily muscled, the animal weighed 6–8 tonnes, and
there's no pack-hunting evidence for this genus. Its sources are bare homepage links (amnh.org, britannica.com). The
handle (`carcharodonto-saurus`) and H1 ("Carcharodonto-saurus") are also hyphenated oddly. `carcharodontosaurus size` is
590/mo SD 36 (Ubersuggest locId 2840, 2026-12-29). **Rescue candidate for the Jan 1 scan** (gated: brief in
`content/rescues/`). Separately, `title:*carcharo*` returns no product, while the Carcharodontosaurus matchups now
total ~2,200/mo (vs T. rex 880, vs Spinosaurus 880, vs Giganotosaurus 480). Same owner question as #86.

## 89. The live Acrocanthosaurus fact file has factual errors 🟢 LOW — blog accuracy — added 2027-01-01

`/blogs/dinosaur-facts/acrocanthosaurus-the-high-spined-predator-of-the-cretaceous` (read via Admin API 2027-01-01) says
Acrocanthosaurus is "closely related to the all-time famous Tyrannosaurus Rex" (it isn't: it's an allosauroid,
usually placed with the carcharodontosaurids), that it was "described in 1950 by paleontologist Everett C. Olson" (it
was named by J. Willis Stovall and Wann Langston Jr.), and that its fossils come "primarily from the eastern United
States" (the main finds are from Oklahoma and Texas). It also claims possible group hunting on "Science Daily" with no
link, and the body ends with a stray "```" that shows on the page. The H1 in the body ("The Spiky Predator") doesn't
match the title ("The High-Spined Predator"). Today's `acrocanthosaurus-vs-t-rex` post links to it and says plainly
that the two aren't close relatives, so the two pages now disagree. **Two-minute version (owner):** delete the stray
backticks and change "closely related to" to "a distant relative of". A fuller fix is a rescue brief, queued behind
#87 and #88.

## 90. Monthly opportunity scan, 2027-01-01: November traffic up to 1,523, DA down to 14, the same 671 duplicate meta descriptions 🟡 MEDIUM — SEO / measurement — added 2027-01-01

From `seo_opportunities` (project 0e26…5e39) and `domain_overview` (locId 2840), both 2027-01-01.
- **Traffic:** Ubersuggest's November 2026 estimate is **1,523** (October 1,117; November 2025 1,445). That's the first
  month above last year since the routine started. DA is **14** (15 on 12-01, 17 at the start). Referring domains show
  2,228 against 1,341 a month ago; a jump that size with DA falling usually means low-quality links, so I'm not
  reading it as a win. Organic keywords 4,602. Top-tier (top 3) keywords in Ubersuggest's count fell to 18 (29 in
  October), which matches #77.
- **Site audit:** unchanged from December. 671 duplicate meta descriptions (was 672), 195 long titles, 8 duplicate
  titles, 2 short titles. The #79 ask (bulk-template product meta descriptions) still stands.
- **Striking distance:** same top list as December, no movement: `dinosaurs that fly` 27,100 #21 (#65), `alamosaurus
  dinosaur` 9,900 #15, `size of velociraptor` 8,100 #20, `dinosaur carnivore` 6,600 #15, `dinosaur ornithomimus` 6,600
  #22, the T. rex facts set #18–#35 (#76), `dinosaur pentaceratops` 4,400 #29 (SD 17). **New on the list:** `dinosaur
  shirt` 2,400 SD 15 at #20 on `/collections/adult-dinosaur-apparel`, and `what did t rex eat` 2,400 SD 31–35 at #11 on
  the T. rex diet post. Both are rescue candidates; neither needs a new page.
- **Unserved demand:** the same costume/inflatable/mask list as #79 (`inflatable dinosaur outfit` 22,200 SD 32 is new
  at the top). Decision needed by June 2027.
- **Queue restock (new pages we can sell into):** `tarbosaurus vs t rex` 1,000 SD 32, `albertosaurus vs t rex` 210
  SD 30, `mosasaurus vs t rex` 260 SD 32 (Mar 480), `allosaurus vs spinosaurus` 260 SD 32, `dinosaur swimsuit` 260 SD
  27 (Mar–Jun ramp; ship early February). Logged in KEYWORDS.md.
- **Not done this month:** the #87 and #88 fact-file briefs, and a re-check of #77. Both carry to the next quiet day.

## 91. The live Tarbosaurus fact file overstates its size and contradicts itself on teeth 🟢 LOW — blog accuracy — added 2027-01-02

`/blogs/dinosaur-facts/tarbosaurus` (read via Admin API 2027-01-02) gives the length as "12-13 meters (39-43 feet)".
Most estimates put big adults around 10 m, with the largest maybe near 12 m; 13 m would make it longer than the
biggest *T. rex*. It also calls the teeth "blade-like" and says they "could crush bone" in the same sentence (they were
thick, bone-crushing teeth like *T. rex*'s, not blades), says its legs show it was "a fast runner" (not established for
an adult), and gives the discovery only as "the 1940s" with no mention that it was first named *Tyrannosaurus bataar*
(Maleev 1955). The weight (4-5 tons) is fine. The body also carries stray `<meta>` and `<title>` tags pasted inside the
article HTML. Today's `tarbosaurus-vs-t-rex` post links to it and gives ~10 m, so the two pages disagree.
**Two-minute version (owner):** change the length line to "Approximately 10-12 meters (33-39 feet)" and "blade-like
teeth that could crush bone" to "thick teeth that could crush bone". Fourth fact file with errors this week (#87, #88,
#89); these AI-written profiles look worth a batch audit.
