# Vaaraahi — vaaraahikitchen.com

A dependency-free static website. No build step, no framework — upload the folder to any host (Netlify, Vercel, GoDaddy, Hostinger, GitHub Pages) and point vaaraahikitchen.com at it.

## Pages
- `index.html` — Home (storefront hero, entrance section, signature dishes)
- `menu.html` — Redirect to the Toast ordering page (see "The menu lives in Toast" below)
- `about.html` — Story + tagline
- `blogs.html` — Blog post listing
- `blog-business-lunch.html` — Business lunch delivery guide for Frisco
- `blog-karthika-masam-community-food.html` — Karthika Masam community food event guide
- `catering.html` — Three packages, how it works, and the full corporate & event catering menu with prices
- `contact.html` — Location / phone / hours

## Catering menu
Catering prices are **not** in Toast — they live in two places that must be kept in step:
- the Catering Menu section of `catering.html`
- `print/catering-menu.html`, the source for the downloadable `assets/vaaraahi-catering-menu.pdf`

After changing `print/catering-menu.html`, regenerate the PDF with the Edge command in the comment at the top of that file.

## The menu lives in Toast
Toast is the only source of dishes and prices. Every "Menu" link opens the Toast ordering page, and `menu.html` redirects there so old links and QR codes keep working. The home page signature dishes show photos and descriptions but no prices. To change a dish or price, edit it in Toast — nothing on this site needs updating.

The old on-site menu page (search, filters, 199 dishes) is in git history before this change if you ever want it back.

## Old spreadsheet menu data
`js/data.js` still feeds the home page signature-dish photos. It was generated directly from `Menu_With_Rates.xlsx`. Every row of every tab appears exactly once:

| Tab | Items | | Tab | Items |
|---|---|---|---|---|
| Veg Appetizer | 31 | | Veg Biryani Pulao | 10 |
| Non Veg Appetizer | 33 | | Chicken Biryani Pulao | 10 |
| Veg Curries | 23 | | Goat Biryani Pulao | 7 |
| Chicken Curries | 17 | | Sea Food Biryani | 3 |
| Goat Curries | 10 | | Fried Rice + Noodles | 8 + 8 |
| Sea Food Curries | 3 | | Kothu Parotta | 5 |
| Breads | 11 | | Dessert | 7 |
| Tandoori Grill | 8 | | Drinks | 5 |

**Total: 199.** Only misspellings were corrected (Vujayawada → Vijayawada, Panner → Paneer, Schzwan → Schezwan, Chesnut → Chestnut, Bendi → Bhindi, Dhabha → Dhaba, Jamoon → Jamun, Rabidi → Rabdi, Andhara → Andhra). No dish was renamed, merged, or dropped. Veg Cutlet had no price in the sheet and is set to $6.99 — change it in `js/data.js` if you'd like.

## Dish images — read this before launch
**54 dishes show real photographs; the other 145 show a styled plate drawn in the brand palette.**

Every photo comes from Unsplash (free for commercial use, no attribution required), each is used for exactly **one** dish, and each was only assigned where I could confirm from the source what it shows. The strongest sections are Breads (10 of 11), Chicken Curries (11 of 17), Goat Curries (7 of 10), and Biryani (14 of 30). Desserts and Drinks have none yet.

**Why not all 199?** Free stock libraries simply don't carry verified photos of most Andhra dishes — Gongura, Ulavacharu, Avakai, Nallakaram, Mirchi Bajji, Karivepaku, Gutti Vankai. I will not put a generic curry photo on Gongura Chicken: gongura is visibly red-and-green from the sorrel, and a plain brown curry there is a mislabel. Those dishes keep their drawn plate, which at least shows the right ingredients. The two honest ways to close the gap:

1. **Your own photography** — the real answer, and the only source for the Andhra dishes.
2. **Paid stock** (Adobe Stock, Getty, Shutterstock) — they do carry specific Indian dishes. I can't purchase or download on your behalf, but if you buy them I'll wire every file in.

To add any photo: save it as `assets/dishes/<slug>.jpg` (all 199 filenames are in `SHOT-LIST.md`) and add the slug to the `PHOTOS` array at the top of `js/images.js`. Local photos always override the stock ones. If any stock URL ever stops loading, that card falls back to its drawn plate automatically — the grid never breaks.

The full map is `PHOTO_URLS` at the top of `js/images.js`, one line per dish with a note of what the source showed, so you can audit every assignment yourself.


## Brand photography
Your signage mockups are cropped into `assets/`: `exterior.jpg` (monument sign + building at dusk, the home hero), `storefront.jpg`, `entrance.jpg` (the frosted glass doors) and `team.jpg` (the polo). Replace any of these with real photos of the same shape and nothing else needs changing.

## Before launch — checklist
1. **Opening hours** — done: Mon–Thu 11 AM–11 PM, Fri–Sun 11 AM–12 AM in the Hours card on `contact.html`, every page footer and the JSON-LD. Keep them matching Toast if they change.
2. **Online ordering** — done. The header button on all five pages, the home hero, the top banner and `contact.html` point to the Toast ordering page:
   `https://order.toasttab.com/online/vaaraahi-biryanis-and-beyond-2550-preston-road`
   `order.html` is a redirect so `vaaraahikitchen.com/order` works for QR codes and print — if the Toast slug ever changes, edit that one file.
3. **Phone** — done: +1 (214) 277-2666 everywhere (tel: links, footers, JSON-LD).
4. **Address** — done: 2550 Preston Road, Frisco, TX 75034 on `contact.html` (with a Google Maps embed and directions link) and in the JSON-LD.
5. **Dish photos** — see above.

## Editing the menu later
Edit dishes and prices in Toast. The site picks them up automatically because it links straight to the Toast page.
