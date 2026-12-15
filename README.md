Mirror of public product ratings and reviews used by a personal app mod. Data from chickadvisor.com and public retailer review feeds.

r/<first two characters of the slug>/<slug>.json.gz : one product (name, average, count, all reviews the site lists, newest first; items with more than 990 reviews are read through up to four sort views, so a few thousand-review items may be a little short of their count), gzip JSON
index/chick-index.json.gz : one row per product (brand, name, slug, average, count, category), gzip JSON
pc/<first two characters of the product code>/<product code>.json.gz : one grocery product by its exact retailer product code (merged average, count, star distribution and up to 300 newest reviews from several sources, deduplicated), gzip JSON
index/pc-index.json.gz : product code to [average, count] for every file under pc/, gzip JSON
