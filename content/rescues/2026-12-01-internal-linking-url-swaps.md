---
title: "Internal-linking brief: stop our own URLs swapping for head terms (BACKLOG #77)"
date: 2026-12-01
type: rescue-brief
status: awaiting-owner-approval
metrics_source: "Ubersuggest project_position_info collections 11-19 and 11-26 (see updates/2026-11-30.md); seo_opportunities 2026-12-01; locId 2840"
---

# Brief: make the collection the clear owner of each head term

Two consecutive rank collections (11-19 and 11-26) show Google rotating between our own URLs for the same head terms.
When it can't tell which page is the answer, it keeps swapping, and none of the pages holds a top spot. The fix is the
same each time: **one owner URL per head term, and every sibling page links up to it with the head term as anchor
text.** These are product-copy and collection-description edits, so they're gated.

## 1. Backpacks: `dinosaur backpacks` (5,400, SD 17)

- **Today:** `/collections/dinosaur-backpack` is #19 for `dinosaur backpacks` (seo_opportunities 2026-12-01), and the
  `dinosaur-backpacks` blog post is #1–2 for the singular. A product page (`colorful-dinos-kids-dinosaur-backpack`)
  held the plural on 11-19.
- **Owner URL:** the collection for the plural (shopping intent); the blog post keeps the singular.
- **Edits:** (a) add one sentence to the collection description that links to the blog guide ("Not sure which size?
  See our dinosaur backpack guide"); (b) the blog post's first product mention links to the collection with the anchor
  "dinosaur backpacks"; (c) each of the 14 backpack product descriptions ends with "See all our
  [dinosaur backpacks](/collections/dinosaur-backpack)." Also note #43 (the "Kids" titles on full-size bags).

## 2. Purses: `dinosaur purse` / `dinosaur purses` (1,000)

- **Today:** the singular fell 1 → 11 and the plural went 26 → 16, each on a different product page.
- **Owner URL:** `/collections/dinosaur-purses` (24 products) for both.
- **Edits:** the same footer line on each of the 24 purse listings ("See all our [dinosaur purses](/collections/dinosaur-purses)"),
  and give the collection 80–120 words of description that uses "dinosaur purse" once. Fix #40's stale "experiencing
  delays" banner at the same time.

## 3. Adult apparel: `dinosaur clothes for adults` / `dinosaur outfits for adults` (3,600, SD 34)

- **Today:** `dinosaur clothes for adults` went 2 → 35 when a product replaced the collection. `/collections/adult-dinosaur-apparel`
  is #14 for `dinosaur outfits for adults` (3,600).
- **Owner URL:** `/collections/adult-dinosaur-apparel` (483 products).
- **Edits:** the collection gets a short intro that uses "dinosaur clothes for adults" and "dinosaur outfits for adults"
  naturally. The `dinosaur-clothes` blog post (Day 33) links its adult section to the collection with that anchor.
  Product pages don't need changing here: there are too many, and the collection link in the navigation already exists.

## 4. Irritator: the tag page outranks the article (`irritator`, 14,800)

- **Today:** `/blogs/dinosaur-facts/tagged/irritator` jumped 37 → 4 (11-26 collection), and the article
  `/blogs/dinosaur-facts/irritator` ranks only for long-tail terms (#26–#40 for 90–140/mo terms).
- **Why it matters:** tag pages are thin listings and Google drops them unpredictably. If the article held that
  position, it would be worth about 14,800/mo of exposure.
- **Edits (theme setting, gated):** add `noindex` to blog tag pages in the theme (`{% if current_tags %}<meta
  name="robots" content="noindex,follow">{% endif %}` in `theme.liquid`), so Google moves the ranking to the article.
  **Risk:** for a few weeks we could lose the tag page's #4 before the article picks it up. The alternative, with no
  theme change, is to link the Irritator article from two or three related posts (spinosaurus, baryonyx) with the anchor
  "Irritator". The agent can do that the next time a new article fits, with no approval needed.

## Order

Backpacks first (largest volume, lowest SD), then adult apparel, then purses. The Irritator theme change is the owner's
call on risk.
