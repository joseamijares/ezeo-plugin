---
name: quick-wins
description: Find the keywords a site already ranks 4 to 15 for in Google, with the most Search Console impressions, and turn them into one concrete fix per page, using Ezeo. Use when someone asks for SEO quick wins, low-hanging fruit, keywords close to page one, or what to fix first for more clicks.
license: MIT
compatibility: Needs the Ezeo connector (https://ezeo.ai/mcp) signed in to an Ezeo account that holds the project.
---

# Quick wins

A page that ranks 4 to 15 for a search with real impressions is the cheapest
traffic to win: Google already thinks it is relevant. Ezeo's quick-win queue
lists those keywords from the site's own Search Console and rankings. This
skill groups them by page and gives one change per page most likely to move it
up.

## Rules

- Every position, impression and click figure comes from an Ezeo tool. Never
  estimate traffic or promise a ranking.
- A figure Ezeo did not measure is "not measured", never 0. A keyword with no
  Search Console match is listed as unmeasured, not dropped.
- Writes need a preview and a yes. `stage_product_seo` only suggests a product
  SEO title or description for the Ezeo team to review; call it without a
  `confirmation_code` first, show the preview, and confirm only after the user
  says yes.

## Steps

1. `list_projects`, and pick the project the user means. Ask if two could fit.
2. `get_sync_status`. If Search Console or rankings are stale or erroring, say
   so first: the queue is only as fresh as they are.
3. `get_quick_wins` with `limit: 15`.
   - If it returns nothing, say there are no tracked keywords at 4 to 15 in
     the window, and suggest `set_tracked_keywords` only if the user wants to
     track more (it switches on paid tracking: preview first, then a yes).
4. `get_keyword_rankings` for the recent movement of the same keywords.
5. Group by ranking page. For each page give:
   - the keywords, their position, impressions and the CTR gap in percentage
     points (`ctr_gap_pct`: the expected CTR at that position minus the actual
     CTR; it is a rate, never a count of clicks);
   - whether each keyword is rising, falling or steady;
   - one change most likely to move it into the top 3: the title, the H1, the
     first paragraph, or an internal link from a stronger page. Say which
     keyword the change is for.
   Lead with the page with the most impressions at stake.
6. Optional, Shopify stores: when a page is a product and the fix is its SEO
   title or description, `list_products` to find it, then `stage_product_seo`
   with the new text and why (preview first, then the user's yes). The store
   does not change until the Ezeo team approves it.
7. For the internal-link fixes, the `internal-links` skill writes the exact
   sentences.

## Done when

The user has one fix per page, ordered by impressions at stake, each tied to
the keyword and figures that justify it.
