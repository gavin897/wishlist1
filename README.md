WISHLIST PRODUCT LOOKUP

Files:
- wishlist_website_updated.html = your Wishlist website with one-click product lookup wired in.
- product-lookup-worker.js = the backend that fetches a product page and extracts title, price, image, store, currency, and availability.

SETUP:
1. Create a free Cloudflare account.
2. Create a Worker.
3. Replace the Worker code with product-lookup-worker.js and deploy it.
4. Copy the Worker URL, e.g. https://your-name.your-subdomain.workers.dev
5. In Wishlist -> Settings -> Automatic website tools, put:
   https://your-name.your-subdomain.workers.dev/lookup
   into Product lookup endpoint.
6. Save Settings.
7. Add an item, paste its product link, and click "Look up product".

The Worker uses normal page metadata and JSON-LD product data. Many stores expose price/image/title this way, but stores that block automated requests, require login, or render all product data only in JavaScript may not return complete data.

Security note: this Worker does not contain an API key. If you later add a paid API, store its secret as a Cloudflare Worker secret instead of putting it in the HTML.
