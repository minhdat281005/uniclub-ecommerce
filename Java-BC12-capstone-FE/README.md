# UniClub Frontend

![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite) ![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap) ![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript)

The UniClub frontend is a multi-page storefront built with HTML5, CSS3 and vanilla JavaScript. It uses Vite for local development and production builds, Bootstrap for responsive UI primitives, jQuery for page interactions, Swiper for carousels and Iconify for icons.

## Requirements

- Node.js 18 or newer (Node.js 20 LTS recommended)
- npm (included with Node.js)
- The backend API running locally for data-backed pages

## Setup

From this directory:

```bash
npm install
```

Create `.env` from `env.example` and set the backend base URL:

```dotenv
VITE_API_URL=http://localhost:8080
```

`src/js/config.js` reads `VITE_API_URL` and page scripts use it as the API base URL. Vite only exposes variables prefixed with `VITE_` to browser code. Restart the dev server after changing `.env`.

## Development

```bash
npm run dev
```

The checked-in `vite.config.js` uses port `3979` and binds to `0.0.0.0`. Open the URL printed by Vite, typically `http://localhost:3979`. To run at port `5173` as an alternative:

```bash
npm run dev -- --port 5173
```

Build and preview the static bundle with:

```bash
npm run build
npm run preview
```

## UI Structure

```text
.
├── *.html                 # Multi-page storefront and account views
├── unused_pages/          # Inactive/archived page templates
├── src/
│   ├── assets/images/     # Product, banner and member images
│   ├── css/               # Application and vendor styles
│   ├── icomoon/           # Local icon font assets
│   └── js/                # Page scripts, API config and shared setup
├── public/vendor/         # Vendored browser libraries and styles
├── env.example            # API URL template
├── package.json
└── vite.config.js         # Discovers root HTML files as build entries
```

Root HTML files are the Vite multi-page entry points. Page-specific JavaScript lives in `src/js`; reusable images and styling live under `src/assets` and `src/css`.

## Main Pages

`index.html` is the home page. Other root pages include `shop.html`, `single-product.html`, `cart.html`, `checkout.html`, `account.html`, `order-history.html`, `add-product.html`, `about.html` and `faqs.html`.

## License

See the repository root for project licensing information.
