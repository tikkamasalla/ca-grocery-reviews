Mirror of public product ratings and reviews used by a personal app mod. Data from chickadvisor.com.

r/<first two characters of the slug>/<slug>.json.gz : one product (name, average, count, all reviews the site lists, newest first; items with more than 990 reviews are read through up to four sort views, so a few thousand-review items may be a little short of their count), gzip JSON
index/chick-index.json.gz : one row per product (brand, name, slug, average, count, category), gzip JSON
