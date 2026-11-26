---
name: local-seo
description: Report how a local business shows up on Google Maps, using the Maps rank grid and Google listing check Ezeo already stored, and give the owner the one fix to make first. Use when someone asks how their business ranks on Google Maps, why a competitor shows up first nearby, or what to change on their Google Business listing.
license: MIT
compatibility: Needs the Ezeo connector (https://ezeo.ai/mcp) signed in to an Ezeo staff account that holds the project.
---

# Local SEO

On Google Maps, a business ranks differently a few streets away. Ezeo checks
this with a rank grid: the same search from 9 points around the listing, with
the business's rank at each one. It also reads the business's Google listing
every month and checks what the listing is missing. This skill reads both and
writes a short report an owner believes, because it is a map of their own town.

## Rules

- Every rank, rating and count comes from `get_local_visibility`. A null
  figure is not measured: say so, never 0.
- A point that `failed` could not be checked. It is not "not ranking". A
  `not_found` point means the business was not in the results read there.
- Moves (`since_previous`) compare the same point with the check before.
  Points that are not comparable are not better or worse.
- The tool only reads. It never runs a grid or a listing check. Running a
  grid costs money and is started in Ezeo by staff.
- `not_readable` means this account may not read it (clients cannot read the
  grid). Say that, rather than "nothing found".

## Steps

1. `list_projects`, and pick the business the user means. Ask if two could
   fit.
2. `get_local_visibility` for that project.
   - If `grids` is empty and `google_listing` is null, nothing is stored yet.
     Say a grid is run from the project's audit page in Ezeo, and stop.
3. Write the report:
   1. **The map.** For each grid (one per search and spacing), draw `ranks` as
      a 3 by 3 table, north at the top, the middle cell being the storefront.
      Under it: the average rank, how many points are #1 and top 3, and the
      competitor that is #1 most often, with its reviews against the
      business's (`review_gap`).
   2. **Since last time.** From `since_previous`: how many points got better,
      worse or held, and the date compared with. A first check has nothing to
      compare with yet.
   3. **The listing.** Rating, reviews and photos from `google_listing`, with
      the change since the snapshot before.
   4. **The one fix.** `one_fix`, then the rest of `missing` in order.
4. If `saved_searches` has one with `checked: false`, say it has not been
   checked yet.

## Done when

The owner can see where they rank around their storefront, who beats them
there, what moved since the last check, and the one thing to change on their
listing first. Nothing was run or spent.
