<h1 align="center">Nike Store: Responsive E-commerce Landing Page</h1>

<p align="center">
  A responsive sneaker store front end built with React, Redux Toolkit and Tailwind CSS, with a slide-out cart that remembers its items between visits.
</p>

<p align="center">
  <a href="https://responsiveecommercewebsite.netlify.app/"><strong>Live demo</strong></a>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" />
  <img alt="Redux Toolkit" src="https://img.shields.io/badge/Redux_Toolkit-1.8-764ABC?logo=redux&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-3-646CFF?logo=vite&logoColor=white" />
</p>

---

## Features

- **Hero section** with video thumbnails that play on hover, and social links
- **Product rows** for popular sales and top rated items, each card with price, rating and add-to-cart
- **Highlight sections** with feature copy and product imagery
- **Stories carousel** built with Splide
- **Cart drawer**
  - Add items, change quantity, remove items or clear the cart
  - Live item count in the navbar and running subtotal
  - Saved to `localStorage`, so the cart survives a page refresh
  - Toast message on every change
- **Sticky navbar** that changes style on scroll
- Fully responsive from small phones to wide desktops

## How the cart works

All cart logic lives in one Redux Toolkit slice, `app/CartSlice.js`.

| Action | What it does |
| --- | --- |
| `setOpenCart`, `setCloseCart` | Show or hide the drawer |
| `setAddItemToCart` | Add a product, or raise its quantity if already in the cart |
| `setIncreaseItemQTY`, `setDecreaseItemQTY` | Change one item's quantity |
| `setRemoveItemFromCart`, `setClearCartItems` | Remove one item or empty the cart |
| `setGetTotals` | Recalculate total quantity and amount |

Every change writes the items to `localStorage` under the `cart` key, and the initial state reads from it.

## Tech stack

| Area | Choice |
| --- | --- |
| UI | React 18, Tailwind CSS 3, Heroicons |
| State | Redux Toolkit and React Redux |
| Carousel | @splidejs/react-splide |
| Notifications | react-hot-toast |
| Build | Vite 3 |

## Project structure

```
.
├── index.html
├── main.jsx            # Store provider and toaster
├── App.jsx             # Page layout
├── app/                # Redux store and cart slice
├── components/         # Navbar, Hero, Sales, FlexContent, Stories, Cart, Footer
│   ├── cart/           # Cart item, count and empty state
│   └── utils/          # Item card, Title, Clips, SocialLink
├── data/data.js        # All page content (products, highlights, stories, footer)
└── assets/             # Images and video
```

All content comes from `data/data.js`, so changing products or copy does not need any component changes.

## Getting started

**Requirements:** Node.js 16 or newer.

```bash
git clone https://github.com/osamaayub/EcommerceWebsiteReact.git
cd EcommerceWebsiteReact
npm install
npm run dev       # http://localhost:5173
npm run build     # production build in dist/
npm run preview   # serve the build
```

## Possible next steps

- Product detail pages and real routing
- A checkout flow with Stripe
- Load products from an API instead of a static data file
- Unit tests for the cart reducers

## Credits

Built by following an open-source Nike store tutorial by Muhammad Ahmed, released under the MIT License (see [`License.md`](License.md)). Product names and images belong to Nike and are used for learning only.

## Author

**Osama Ayub**, Full-Stack Developer. [Portfolio](https://osamaayubdev.vercel.app) · [GitHub](https://github.com/osamaayub)
