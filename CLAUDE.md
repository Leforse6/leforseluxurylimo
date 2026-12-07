# Leforse Luxury Limo website: notes for Claude

Read this before changing anything in this repo.

## How the site works
- Static HTML, no build step. Netlify project "leforseluxurylimo" (site ID d568f2ab-38ec-4e4f-83c0-7e11629b1e8e) auto-deploys every push to `main` in about a minute.
- Pages: `/` (index.html), `/jfk-car-service/`, `/laguardia-car-service/`, `/newark-airport-car-service/`, `/teterboro-car-service/`, `/airport-chauffeur-service/`, `/corporate-roadshow-transportation/`. Each new page is its own folder with an index.html.
- New pages: copy an existing service page as the template (head, styles, header, footer, Google tag and conversion script), then change title, meta description, canonical, og/twitter tags, the Service, BreadcrumbList and FAQPage schema, and the body.
- When a page is added: add it to sitemap.xml, to the footer links on every page, to the bottom link row on the service pages, and link it from the homepage. A page nobody links to gets found slowly.
- Images live on Cloudinary (res.cloudinary.com/dotg7k9gy). Use Victor's own images already on the site. No stock or made-up AI people.
- Keep the Google tag (AW-767094555, G-1TGM6CMKL1) and the click tracking script on every page.
- Commit as: `git -c user.name="Victor Nezri" -c user.email="noreply@leforseluxurylimo.com" commit`.

## Ask before going live
- Victor wants to see a draft before anything goes live. Show him the page first (send the HTML file to render), and push to `main` only after he says OK ("push it").
- To save work without going live, push to a `draft/...` branch.
- After a new page goes live, remind him to Request indexing for it in Google Search Console (search.google.com/search-console, not the regular Google search box).

## Business facts (keep every page consistent)
- Leforse Luxury Limo, executive car service in NYC and the tri-state area since 1991. Phone 833-533-6773 (833-LEFORSE), 24/7. Brooklyn, NY.
- Online booking: https://book.mylimobiz.com/v4/leforseluxury. Driven Anywhere app, operator code BF7711.
- Fleet (Victor's own car plus his drivers and partners): black executive SUVs (Chevrolet Suburban, Cadillac Escalade, GMC Yukon), seat up to 6, fit 6 or 7 bags. Executive sedans such as the Mercedes S-Class for 1 to 3 passengers with light luggage. Mercedes Sprinter for groups. Every car has Wi-Fi, phone chargers and Fiji water. Never write it as if there is only one car. Stretch limousines are also available through partners (shown in the homepage fleet).
- Chauffeurs are TLC licensed and certified in defensive driving, arrive 15 minutes early, and text when the car is in place.
- Security: protection comes only through a partnered licensed security firm, planned with the transport. Chauffeurs do not provide protection or carry. Armored vehicles on request, quoted per assignment.
- Airport flats to or from Manhattan, sedan / SUV: JFK $175 / $225, LaGuardia $145 / $195, Newark $185 / $245. JFK from anywhere in Brooklyn is the same as Manhattan. Teterboro and other towns are quoted.
- Hourly: sedan $130, SUV $165, 2-hour minimum. Sprinter $240, 3-hour minimum.
- Meet-and-greet inside the terminal with a sign: $50. Otherwise curbside at arrivals. Never say "airside" or "at the gate" at JFK, LGA or EWR.
- Free wait: 60 minutes after landing on international flights, 30 on domestic. Then billed at the hourly rate in 15-minute steps.
- Tolls, parking and airport fees at cost. Gratuity not included.
- Cancellation: airport pickups free up to 12 hours before, then the flat rate. Hourly and point-to-point free up to 24 hours before, then the 3-hour minimum.
- Company billing accounts can be invoiced monthly.
- Teterboro: works with Signature, Atlantic Aviation, Jet Aviation and Meridian. Planeside pickup where the FBO allows it.

## Writing style
- Plain, short sentences. Sounds like a person, not AI.
- No em dashes or en dashes in new copy. No emojis.
- Avoid AI filler words: testament, pivotal, seamless, elevate, delve, robust, leverage, showcase, nestled, in the heart of, vibrant, unparalleled, "not just X but Y".
- Use real New York details (JFK, LaGuardia, Newark, Teterboro), not generic airport rules from other cities.

## Do not
- Do not connect the site to outside SEO or backlink services (link exchanges, auto-publishing tools). Victor turned down BabyLoveGrowth in Nov 2026 for this reason.
- Do not change rates or policies on the site without Victor confirming them.
