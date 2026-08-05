===========================================================
  PE_ORIGINALS — Brand New Fashion Boutique
  Complete E-Commerce Website · VS Code Ready
===========================================================

Welcome! This is a complete, multi-page e-commerce website for
PE_ORIGINALS, a women's clothing boutique. Everything is
ready to open in VS Code and run locally with the Live Server
extension.

-----------------------------------------------------------
1. FOLDER STRUCTURE
-----------------------------------------------------------
pe-originals/
├── index.html          Home page (hero, featured, categories,
│                       testimonials, Instagram, newsletter)
├── shop.html           All products + filters (category, size,
│                       brand, price, search, sort)
├── product.html        Single product page (gallery, sizes,
│                       add to bag, related products)
├── about.html          About the store + values
├── contact.html        Contact form, FAQ, map
├── css/
│   ├── style.css       All styling (pink & white design system)
│   └── animations.css  Keyframes + animation utilities
├── js/
│   ├── products.js     ★ PRODUCT DATA — edit this to add items
│   ├── main.js         Cart, filters, navigation, product page
│   └── animations.js   Anime.js scroll & entrance animations
├── images/
│   ├── logo.png        ★ YOUR LOGO GOES HERE (replace this file)
│   ├── products/       Product photos p1.jpg … p16.jpg
│   └── sections/       Home page photos (hero, categories, etc.)
└── README.txt          This file

-----------------------------------------------------------
2. HOW TO OPEN IN VS CODE
-----------------------------------------------------------
1. Unzip this file anywhere on your computer.
2. Open the folder in VS Code:  File → Open Folder → pe-originals
3. Install the "Live Server" extension by Ritwick Dey
   (Extensions panel → search "Live Server" → Install).
4. Right-click index.html → "Open with Live Server".
   The site opens at http://127.0.0.1:5500/index.html

IMPORTANT: Always open through Live Server (or any local
server). Opening the HTML files directly by double-clicking
(file://) will break the product pages and cart because of
browser security rules.

-----------------------------------------------------------
3. HOW TO ADD A NEW PRODUCT  (js/products.js)
-----------------------------------------------------------
Open js/products.js and add a new object to the PRODUCTS array.
Each product needs these fields:

  {
    id: 17,                                   // unique number
    name: "Blush Silk Midi Dress",
    brand: "Self-Portrait",                   // original brand
    price: 129,                               // your selling price
    originalPrice: 320,                       // original retail
    category: "dresses",                      // dresses | tops | bags | outerwear | heels
    size: "S",                                // S | M | L | XL | OS
    image: "images/products/p17.jpg",         // photo file
    badge: "New Arrival",                     // optional: "" for none
    description: "A few sentences about the piece, its condition, and why it's special.",
    rating: 4.8
  }

Example — paste this after the last product (before the closing
bracket ]):

  {
    id: 17,
    name: "Blush Silk Midi Dress",
    brand: "Self-Portrait",
    price: 129,
    originalPrice: 320,
    category: "dresses",
    size: "S",
    image: "images/products/p17.jpg",
    badge: "New Arrival",
    description: "Elegant blush silk midi dress in excellent brand new condition. Flattering bias cut, delicate straps, and a soft romantic drape. A timeless piece for special occasions.",
    rating: 4.8
  }

Then:
  a) Save your product photo as images/products/p17.jpg
     (continue the numbering: p18, p19 …)
  b) Refresh the browser. The item appears automatically on
     the shop page and (if category = "dresses") in the home
     featured section. No other code changes needed.

CATEGORY VALUES: "dresses" | "tops" | "bags" | "outerwear" | "heels"
SIZE VALUES:     "XS" | "S" | "M" | "L" | "XL" | "OS"

-----------------------------------------------------------
4. WHERE TO PLACE YOUR LOGO
-----------------------------------------------------------
Replace the file  images/logo.png  with your own logo image.
Keep the SAME filename (logo.png) so no code changes are needed.
Recommended: a square/transparent PNG, roughly 400×400px or larger.

-----------------------------------------------------------
5. REPLACING PLACEHOLDER PRODUCT PHOTOS
-----------------------------------------------------------
All product photos live in images/products/ (p1.jpg … p16.jpg)
and section photos in images/sections/.
To use your real product photos:
  1. Save each photo with the matching filename
     (e.g. your photo for product p1 → p1.jpg).
  2. Keep the .jpg extension (or .png/.webp — same filename).
  3. Refresh the page. Nothing else to change.

Tip: photos of clothes on a plain white or blush background
look best with this theme.

-----------------------------------------------------------
6. CUSTOMIZATION QUICK REFERENCE
-----------------------------------------------------------
- Colors:        edit the CSS variables at the top of css/style.css
                 (--pink, --pink-soft, --cream, --ink, etc.)
- Store name:    search for "PE_ORIGINALS" in the HTML files
- Email/phone:   edit the <a href="mailto:…"> and tel: links in
                 the footer and contact page
- Instagram:     the home page social links + @pe.originals tags
- Contact form:  currently a demo — wire it to Formspree/EmailJS
                 or your backend (see contact.html comments)

-----------------------------------------------------------
7. TECH NOTES
-----------------------------------------------------------
- Vanilla HTML/CSS/JS — no build step, no frameworks.
- Anime.js loaded via CDN (works offline only with internet).
- Cart saves to localStorage so it survives page reloads.
- Fully responsive: mobile, tablet, desktop.
- Google Fonts: Playfair Display, Cormorant Garamond,
  Dancing Script, Great Vibes, Quicksand, Montserrat.

Enjoy! — PE_ORIGINALS
===========================================================
