# PC Express review mirror: file format (pc-mirror, built 2026-12-15)

Published in the public repo tikkamasalla/ca-grocery-reviews (clone: E:/Phone & Android/Mods/morphe-work/pcexpress/gh-reviews/). The ChickAdvisor files (`r/`, `index/chick-index.json.gz`) stay as they are; the PC Express files are new and keyed by the exact PC Express product code, so the app needs no name matching for them.

## Per-product file
`pc/<first 2 characters of the code>/<code>.json.gz` (gzip, UTF-8 JSON, no BOM). The code is used as in the app, with its suffix: `pc/21/21247098_EA.json.gz`, `pc/20/20316804003_EA.json.gz`, `pc/21/21543056_C10.json.gz`. Codes of 2 or more characters always have a 2-character folder (first two characters, case kept: `pc/W0/W0WR055071007_EA.json.gz`).

```
{
  "code":  "21247098_EA",
  "avg":   4.67,                  // merged average, 2 decimals, weighted by each source's own review count
  "count": 5457,                  // merged count: sum of the sources' own counts (not the number of texts stored)
  "dist":  [60, 40, 120, 800, 4437],   // ratings by star, index 0 = 1 star ... index 4 = 5 stars; sums to about count
  "reviews": [                    // newest first, at most 300, deduplicated by normalised body text
    {"src": "pr", "rating": 5, "title": "...", "body": "...", "author": "Lin81891", "date": "2026-12-05", "lang": "en"}
  ]
}
```
Review fields: `src` internal only (the app ignores it): `pr` Loblaw PowerReviews (en and fr), `sh` Shoppers Drug Mart PowerReviews, `ld` London Drugs Bazaarvoice, `cvs` CVS Bazaarvoice, `tgt` Target, `chick` ChickAdvisor. `rating` 1 to 5 (number), `title` and `body` strings (may be empty, never both), `author` nickname string (may be empty), `date` `YYYY-MM-DD` or null, `lang` `en` or `fr`.

Only codes with at least one rating get a file; absent code = no rating anywhere.

How the numbers are made
- Loblaw PowerReviews (merchant 1525206944) by PC code: `en_CA` and `fr_CA` are separate review sets, both added; up to 200 newest texts each. The French texts (title and body) are machine-translated to English and carry `lang` `en`; the average, count and histogram are the source's own. Their histogram is the source's own.
- UPC gap fill, only for codes that have no Loblaw PowerReviews rating: Shoppers PowerReviews, London Drugs and CVS Bazaarvoice, Target; up to 100 newest texts each; the product UPC is tried as stored (when 12 digits) and as 11 digits + computed check digit.
- ChickAdvisor: joined with the app's own matcher rule (RevMatch.subset + RevIndex.find, ported to Python and checked 200 of 200 against the Java probe output); every matched ChickAdvisor entry is added with its count and at most the 100 newest texts.
- `count` and `avg` add up all sources; texts that appear in several sources (syndicated reviews) are stored once.

## Index
`index/pc-index.json.gz`: one JSON object, `{ "<code>": [avg, count], ... }` for every code that has a file (same avg and count as the file).

## Fetch
`https://raw.githubusercontent.com/tikkamasalla/ca-grocery-reviews/main/pc/<aa>/<code>.json.gz`
`https://raw.githubusercontent.com/tikkamasalla/ca-grocery-reviews/main/index/pc-index.json.gz`

## Counts (this build)
18,589 products have a file. Codes with a rating by source (a code can have several): Loblaw PowerReviews 10,248 own, Shoppers 2,305, London Drugs 3,411, CVS 789, Target 307 (UPC match only), ChickAdvisor 6,849. Texts stored: Loblaw 1,250,950, ChickAdvisor 160,733, London Drugs 98,842, Shoppers 40,084, CVS 21,538, Target 10,681 (1,582,828 in total).
The Target UPC pass was stopped at 11,506 of 25,487 UPCs tried, so some national-brand products without a rating may still have one at Target. No product is matched by name; every gap-fill match is by UPC.
