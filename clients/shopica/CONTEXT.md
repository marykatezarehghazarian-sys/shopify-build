# Shopica

Store: shopica-pty-ltd.myshopify.com

## Brand
- Voice / tone:
- Colors / fonts:

## Catalog
- Product types, vendors, tagging conventions:

## Store setup
- Collections:
- Discounts:
- Shipping:

## Decisions & notes

## Notes
- 2026-11-16: Store shopica-pty-ltd.myshopify.com (www.shopica.com.au, Australia). Furniture incl. a Bedroom collection.
- Requested: Black Friday, 30% off every bed (any bed, no minimum), free delivery on beds for Sydney metro only, running from setup until 1 Dec 11:59 pm Sydney time. Ads to target Sydney metro only (set in the ad platforms, not Shopify).
- Keys in .env (client id 16d39f…). App not installed yet: install via the OAuth link (redirect https://example.com/), then exchange the code.
- 2026-11-16: connected via authorization-code OAuth; SHOPIFY_ADMIN_TOKEN in .env (client credentials refused: "cannot be performed on this shop"). Store "Shopica Pty Ltd", AUD, Australia/Sydney, Shopify plan. Locations: 15 Vineyard Ave Smithfield NSW 2164 (main), C&A Homewares Wetherill Park, Love N Care Revesby, "Warehouse" (US, Alabama?).
- Shipping: General profile, zone Domestic (AU), rates from the Starshipit carrier service only. Free delivery for beds in Sydney metro has to be done in Starshipit (postcode rules) or via a Shopify local-delivery zone; Shopify free-shipping discounts can't target products or postcodes.
- Existing code discounts: HAPPY7, MINUS60, LASTCHANCE (+3 free-shipping codes).
- 2026-11-16 Black Friday: automatic discount "Black Friday: 30% off beds" (DiscountAutomaticNode/1811396133149):
  - Collection `beds` (manual, 25 products, 15 active), from now to 2026-12-01 23:59 Sydney.
  - Doesn't combine with other product/order discounts (so not with HAPPY7/MINUS60/LASTCHANCE); combines with shipping discounts.
  - Verified in a storefront cart: Ella Bed Queen $1,680 → $1,176.
  - Kids Bed and Bedroom Packages are NOT included.
- 2026-11-16 Black Friday display on the LIVE theme 188432941341 "Shopica Cornerstone - 2026| avada06072026" (user said "publish"):
  - Originals in `theme-live-backup/`, edited copies in `bf/`. Uploaded with themeFilesUpsert (the theme CLI wasn't used, so nothing else was touched).
  - New `snippets/bf-beds.liquid`: shows only for products in the `beds` collection, until epoch 1796129999 (1 Dec 23:59 Sydney), then hides itself. Modes:
    - badge: "30% OFF"
    - card: "Black Friday from $X"
    - product: a red box with the 30% price
  - Rendered from: product-badges.liquid (badge), product-item-price.liquid (cards), product-block-header.liquid (product page price; this theme's product page uses the header block for price), product-block-price.liquid (price block, if used).
  - header-group.json: announcement bar enabled (was disabled) with "BLACK FRIDAY: 30% off all beds. Ends 1 December" → /collections/beds. The 2nd block is disabled. Background #111111 (was #444444). Reminder set for 2 Dec 00:05 Sydney to restore it.
  - Checked live: no Liquid errors; Ella Bed page shows the badge plus "from $1,176.00"; the beds grid has badges.
  - The store already has its own orange "Flash Sale, Get 30% off on Homeware & décor" banner from another developer's code (lumen_flash in product-block-header). Not ours, left alone.
- 2026-11-16 Black Friday v2 (user):
  - "Flash Sale" → "Black Friday Sale" everywhere (same deal):
    - templates/index, collection and product .json: orange banner heading and text "Black Friday Sale - Get 30% Off* on Homeware & décor"
    - product-block-header.liquid line "Black Friday Sale: 30% Off!" (Lumen's homeware line)
  - Black top strip: "BLACK FRIDAY SALE: 30% off Bedroom and Homeware & Décor" → /collections/sales.
  - Homeware & Decor's 30% was never a discount: it's compare-at pricing (514/835 variants at exactly 30%). The smart collection `sales` = IS_PRICE_REDUCED.
  - Bedroom (154 products, 185 variants, incl. beds, bedside tables, mattresses, packages) now uses the same method: compareAtPrice = old price, price = 70% rounded to the cent. Script: bf-bedroom-prices.mjs (dry run / --apply / --restore <backup>). Backup: backup-bedroom-prices.2026-11-16T22-33.json (all had no compare-at before).
  - Automatic discount "Black Friday: 30% off beds" deactivated, so there's no double discount. Cart check: Ella Bed $1,176, no extra discount.
  - snippets/bf-beds.liquid emptied; the theme's own crossed-out price and "30% off" badge show instead.
  - Theme backups in theme-live-backup/before-bf-rename/.
  - Pending: free delivery on Bedroom except bedside tables (Starshipit; needs scope: Sydney metro / NSW / all of Australia); whether the bedroom prices go back after 1 Dec.
- 2026-11-16: decisions:
  - Free delivery on Bedroom except bedside tables = Sydney metro only.
  - Bedroom prices revert on 2 Dec.
  - Tag `bf-free-delivery` added to the 119 Bedroom products that are not bedside tables (for the Starshipit rule; the search index showed 94 right after, still catching up).
  - The free-delivery rule itself must be made in Starshipit (we have no access). Sydney metro postcodes used: 2000–2234, 2555–2574, 2740–2786.
  - Reminder trig_01DqAdUcsn3hRtEYfGBYVvjY at 2 Dec 00:05 Sydney (replaces the banner-only one): restore prices from backup, rename banners back to "Flash Sale", disable the announcement bar, remove the free-delivery rule and tag.
- 2026-11-17: Starshipit can't read Shopify product tags at checkout; checkout rules can use Item SKU and Destination Post Code - AU (semicolon list; ranges not documented). Generated starshipit-free-delivery.txt: 302 Sydney metro postcodes + 91 SKUs (76 active Bedroom products excluding bedside tables). How it behaves with mixed carts, and whether conditions are AND/OR, isn't documented, so test it.
- 2026-11-17: Starshipit rule CREATED (logged in with credentials the owner shared in chat; nothing stored, and the browser session file was deleted afterwards. Recommended the owner change that password).
  - Location: Settings → Checkout Rates → Rules tab (classic page app.starshipit.com/members/settings/checkoutrates2.aspx).
  - Rule: Destination Post Code - AU Contains <302 Sydney metro postcodes> AND Item SKU Contains <24 SKUs> → Set Checkout Rates: Allied Express: Free Shipping (Return this item only).
  - The other checkout rules (PO Box carrier rules, weight margins) are untouched.
  - Scope changed by the owner the same day to ONLY Bedroom Packages + Dressers and Mirrors (not beds or other bedroom items). SKU list in starshipit-free-delivery.txt; tag bf-free-delivery moved to those 52 products.
  - Tested on the live checkout (no orders placed):
    - suite / dresser to Sydney = Free Shipping
    - dresser to Wollongong = Road Express $230.64
    - bed to Parramatta = $203.23
    - suite + cushion to Sydney: Free Shipping offered next to paid Parcel/Express, so the whole cart can go free
    - Shopify caches carrier rates for a few minutes (the bed showed free once from cache)
  - Pre-existing issue (not ours): Hampton Black Bedside Table (59 kg) gets "Shipping not available" at every address tested.
  - On 2 Dec the Starshipit rule must be deleted: the owner can do it, or I need a fresh login.
- 2026-11-17 (later): the client reported Lunar Queen Bed to Wallacia 2745 being charged $177.98. The user confirmed scope = Beds + Kids Bed + Bedroom Packages + Dressers & Mirrors (67 SKUs, 46 active products); Starshipit rule SKU list updated (re-login, session deleted after). Tested: Lunar to Wallacia FREE ($805 total), Ella to Blacktown 2148 FREE, Lunar to Wollongong $183.96. Tag bf-free-delivery is on all 84 products in those collections.
- 2026-11-17: postcodes replaced with the owner's metro list: 1000–1935, 2000–2249, 2555–2570, 2740–2777, 2890–2897 (1,248 postcodes; saved in full). Edge tests with Ella Bed: 2777 Springwood FREE, 2570 Camden FREE, 2780 Katoomba $269.36, 2574 Picton 'Shipping not available' (no courier rate for that postcode/item; outside the free zone, not caused by the rule).
- 2026-11-17: Rami (owner) is OK with mixed carts going free, since they deliver themselves. He wants the free Sydney metro delivery KEPT UNTIL AFTER CHRISTMAS, then removed and replaced with a FIXED shipping price for bulky items.
  - Top strip now rotates 2 blocks (every 5s): "BLACK FRIDAY SALE: 30% off Bedroom and Homeware & Décor" → /collections/sales, and "FREE DELIVERY in Sydney metro on beds, bedroom packages & dressers" → /collections/bedroom (block 2 re-enabled; it was "Shop our new collections", disabled). Backup: theme-live-backup/header-group.before-free-delivery-banner.json.
  - Reminders:
    - trig_016rgqJh4VVDveUNnA7JR9pr, 2 Dec 00:05 Sydney: end the 30% (if confirmed), rename back to Flash Sale, disable the BF strip block, keep free delivery.
    - trig_01Rhg1u1HuHMDWtvVSRLFdXT, 27 Dec 10:07 Sydney: end free delivery, set up the fixed bulky rate.
  - Still unanswered: does the 30% Bedroom sale end on 1 Dec?
- 2026-11-17: free delivery is now shown everywhere with clear wording, as the owner asked ('only beds, bedroom packages, dressers & mirrors, Sydney metro only'):
  - Orange sales-banner-inline (index, collection, product templates): tagline '+ FREE delivery on beds, bedroom packages, dressers & mirrors (Sydney metro only)'.
  - Orange scrolling marquees (index x2, collection, product): extra block text_bffree 'FREE Delivery on Beds, Bedroom Packages, Dressers & Mirrors – Sydney Metro Only'.
  - Top strip block 2: 'FREE DELIVERY on beds, bedroom packages, dressers & mirrors · Sydney metro only'.
  - Backups: theme-live-backup/before-free-delivery-orange/. Checked on desktop and mobile; no Liquid errors.
  - After Christmas, remove the tagline, the text_bffree blocks and strip block 2 along with the Starshipit rule.
- 2026-11-17: user re-sent the original Black Friday brief (automatic 30% discount on Bedroom + Homeware, rename Flash Sale, strip text, no free delivery yet). Current state already covers it with sale prices (Bedroom 185/185 variants at 30%, Homeware all 322 active products at 30% except 1 variant at 17%; 0 'Flash Sale' left). Did NOT create an automatic discount (it would stack to 51%). Changed strip block 1 to the exact wording 'BLACK FRIDAY: 30% off Bedroom and Homeware & Décor. Ends 1 December'. Free delivery (Rami-approved today) left live, pending the user's answer.
- 2026-11-17 (evening): someone turned off both announcement-bar blocks in the theme editor (~21:58 UTC). Per the brief, re-enabled block 1 only, with 'BLACK FRIDAY: 30% off Bedroom and Homeware & Décor. Ends 1 December'. The free-delivery strip block stays off. Orange banner taglines and marquee free-delivery blocks plus the Starshipit rule are still live: asked the user whether to remove them (the brief says no free delivery yet; Rami earlier said keep it until after Christmas). Cart check: Ella Bed $1,176, no extra discount.
- 2026-11-28 Free Sydney metro delivery on SOFAS & LOUNGES (user: "do it… I'll tell you when to stop"): SECOND Starshipit rule, separate from the bedroom rule: Destination Post Code - AU Contains <same 1,248 metro postcodes> AND Item SKU Contains <73 SKUs: all active products in lounges-and-sofa-beds + outdoor-lounges/-and-sofas/-settings (50 indoor, 22 outdoor)> → Allied Express: Free Shipping (Return this item only). List in starshipit-free-delivery-sofas.txt. No end date; remove only when the user says (it's the LAST rule in the list; the bedroom rule is the one above it). Logged in with the owner's Starshipit password shared in chat; not stored, session file deleted. Tested live checkout (no order): Barclay 3 seater → Sydney 2000 FREE, Melbourne 3000 Road Express $56.15; Artemis outdoor 2 seater → Parramatta 2150 FREE.
- 2026-12-01 Rami: wants fixed checkout delivery like competitors; first case FLOOR LAMPS, Sydney metro: "Standard delivery to your front door $35" + "Premium delivery and setup $149". Also: Google Merchant Center shows a wrong flat A$9.95 (feed shipping ≠ Starshipit live checkout rates).
  - Finding: Shopify's own shipping zones can't target postcodes (country/state only); Local delivery can (postcode list) but only ONE price per zone → can't show Standard + Premium. So Sydney-metro-only fixed rates belong in Starshipit (rules: postcode + SKU → Set Checkout Rates; options via Carrier Configuration "Add new shipping option"/Table Rate). Merchant Center then needs a manual shipping service (postcode group + shipping label) to match.
  - Real courier costs seen (orders since June + earlier tests): small parcels $8–25; table lamps $18–66; high chair Sydney $43; bed Parramatta $203, Wollongong/Blue Mtns $184–269; sofa Melbourne $56; outdoor dining to north NSW $298.
  - Floor-lamps collection: 11 products, 6 active (6 SKUs). Outside Sydney metro, floor lamps keep live rates.
  - Checkout bot check (Cloudflare) appeared after ~10 parallel test checkouts: keep test checkouts few and sequential.
- 2026-12-01 FLOOR-LAMP FIXED DELIVERY LIVE (user said "go"). Details in starshipit-floor-lamps-sydney.txt.
  - New UI next.starshipit.com → Checkout rates → Configure → Rates → Plain Label / "Flat Rate" table rates: SYDSTD "Standard delivery - to your front door" 999|35 and SYDPREM "Premium delivery & setup" 999|149, AU, postcodes 1000-1935,2000-2249,2555-2570,2740-2777,2890-2897, "1-3 business days". Plain hyphens on purpose: an en dash came back garbled (â€“) in the rate response.
  - Carrier Configuration: "Plain Label" Show on checkout switched ON (it was off, so the rule returned NO rates). Safe because the PO Box rules still limit every other order to Allied/MyPost.
  - Rule (classic Rules tab): Destination Post Code - AU Contains <same metro list as the free-delivery rules> AND Item SKU Contains DSY15123;DGS004;DGS034;DGS001B;DGS053;DGS054 → Set Carriers for Checkout: Plain Label. It must stay ABOVE the two "PO Box & Parcel Locker Orders" carrier rules (order now: lamp rule, PO Box True, PO Box False). New floor-lamp SKUs must be added to this rule.
  - Tested with Starshipit Tools → Test rates (Use JSON, Shopify format, items with sku): lamp to 2000 and DGS054 to Parramatta 2150 give $35 / $149; other SKU to 2000 and lamp to Melbourne 3000 give normal MyPost rates. A cart with a floor lamp plus other items to Sydney metro gets only the lamp options.
  - Logged in with the owner's password from chat; nothing stored, session file deleted.
  - Still to do: Merchant Center manual shipping for floor lamps (needs Rami's access).

- 2026-12-02 FIXED SYDNEY DELIVERY for 29 collections (Rami's WhatsApp list; user confirmed: keep free delivery on free items until after Christmas, bedroom packages $85/$249, competitor wording).
  - Wording at checkout: "Standard delivery" – Fast delivery to your front door; "Premium delivery" – Delivery, assembly, packaging removal & recycling. Also applied to floor lamps.
  - Tiers (collections in starshipit-fixed-delivery-collections.json, SKUs in starshipit-fixed-delivery-skus.json, taken from the public /collections/<handle>/products.json on 2 Dec; a SKU in 2 tiers gets the higher one):
    - A $35/$149 (179 SKUs): floor lamps, bedside tables, mattresses, coffee & side tables, outdoor coffee tables, console & hall tables, indoor dining chairs & stools, high chairs & bouncers.
    - B $85/$149 (183): dining tables, buffets & sideboards, entertainment & TV units, armchairs & ottomans, tallboys, dressers & mirrors, kids beds, cots, changing tables & drawers, baby wardrobes, nursery chairs, outdoor dining tables, outdoor dining chairs, egg chairs, outdoor lounges & sofas.
    - C $85/$249 (127): beds, bedroom packages, lounges & sofa beds, indoor dining settings, outdoor dining settings, outdoor lounge settings.
  - How it's built in Starshipit:
    - A = Plain Label "Flat Rate" table (SYDSTD 999|35, SYDPREM 999|149).
    - B and C = Sendle table rates (SYDSTD 999|85, SYDPREM 999|149); Sendle "Show on checkout" switched ON. Safe because the PO Box rules limit every other order to Allied/MyPost.
    - C also gets the margin rule: Sendle, Add Amount, SYDPREM +100.
    - All rows: AU, postcodes 1000-1935,2000-2249,2555-2570,2740-2777,2890-2897.
  - Rules (classic page), each = Destination Post Code - AU Contains <same metro list as the free rules> AND Item SKU Contains <tier SKUs> AND Item SKU Does not contain <140 free-delivery SKUs>:
    1. B+C SKUs → Set Carriers for Checkout: Sendle
    2. A SKUs → Set Carriers: Plain Label (replaced the old floor-lamp-only rule)
    3. PO Box True / PO Box False rules come after these.
    4. Margin: C SKUs → Set Margin: Sendle Add Amount SYDPREM 100, above the two Order Weight margin rules.
    - First matching rule per action wins, so mixed carts: B or C beats A, and any C item makes Premium $249.
  - The "does not contain free SKUs" condition keeps free-delivery items free, including a cart that mixes a free item with a fixed-price item (that cart gets the free/live rates). After Christmas: delete the free rules and remove that condition (scheduled task trig_01Rhg1u1HuHMDWtvVSRLFdXT, 27 Dec, updated with these steps). Currently free and waiting: beds, bedroom packages, dressers & mirrors (13 of 14), kids beds, lounges & sofa beds, outdoor lounges & sofas, outdoor lounge settings.
  - Tested in Test rates (13 cases) and all correct: bedside 2000 $35/$149; lamp Parramatta $35/$149; dining table $85/$149; cot Penrith $85/$149; dining set $85/$249; outdoor set Parramatta $85/$249; mixed B+C $85/$249; mixed A+B $85/$149; free bed / free lounge / bed+bedside: Free Shipping; dining table to Melbourne and other products: normal MyPost rates.
  - New products in these collections are NOT picked up automatically (rules match SKUs), so re-run the list when Rami adds products. PO Box/parcel-locker addresses in Sydney with these items also get the fixed options.
  - Merchant Center still shows the old A$9.95 flat rate (Rami's 'feed' complaint); it needs shipping labels + postcode-group services in Merchant Center (Rami's access).
  - Logged in with the owner's Starshipit password from chat; not stored, session emptied after.
- 2026-12-04 Rami: product-page sale line changed to "Christmas Sale: 30% Off!" (snippets/product-block-header.liquid on the live theme; done by the user via Claude desktop + Chrome, checked on the live site). Top bar still says "Christmas Sale: 30% off Bedroom and Homeware & Décor. Ends 1 December": waiting for Rami's end date. The 30% Bedroom/Homeware prices are still on (the Christmas sale continues), so the 1 Dec price-restore reminder was not done. Shopify access: new app client id 8803cd… in .env; client credentials refused (store not in the org), custom distribution set up; still needs the OAuth code from the example.com redirect.
