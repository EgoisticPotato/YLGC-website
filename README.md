# YLGC MUN 2025 Website

The official interactive single-page website for the **Young Leaders Global Conference (YLGC) Model United Nations 2025**, featuring an interactive Three.js 3D globe, committee showcases, smooth scroll-linked animations, pricing tiers, and delegate registration.

---

## Features

- **Hero & Scroll Progress**: Welcoming landing section with animated `ScrollProgressBar` and registration CTAs.
- **Interactive 3D Globe** (`Globe.jsx`): Built with `three`, `@react-three/fiber`, and `@react-three/drei`.
- **Conference Stats**: Animated on-screen counters driven by `useOnScreen` and `useScrollProgress` hooks.
- **Committees Showcase**: Covers conference committees including **AIPPM**, **DISEC**, **ECOSOC**, **IAEA**, **IP**, **Lok Sabha**, **NATO**, **UNCOPUOS**, **UNHRC**, **UNSC**, and **WHA** (with custom committee emblems in `public/`).
- **About, Pricing & Registration**: Patron/secretariat/advisor information, pricing tiers (`Pricing.jsx`), and delegate registration (`Register.jsx`).
- **Contact & Responsive Layout**: Fully responsive mobile-first design with custom typography (`@fontsource/inter`, `@fontsource/playfair-display`).

---

## Tech Stack

| Layer | Libraries |
|---|---|
| Framework | React 19, Vite 7 |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| 3D Graphics | Three.js `0.160.1`, React Three Fiber `9.4`, Drei `10.7` |
| Animation | `motion` (`12.23`) |
| Linting | ESLint 9 |
| Deployment / CI | Docker (`dockerfile`), Jenkins (`JenkinsFile`), Vercel (`vercel.json`), GitHub Actions (`.github/`) |

---

## Project Structure

```
YLGC-website/
├── public/              # Committee emblems & conference logos
├── src/                 # React components (Hero, Globe, Committees, Stats, About, Pricing, Register, Contact, Navbar, Footer)
├── index.html           # Main Vite entry
├── app.html
├── tailwind.config.js
├── vite.config.js
├── dockerfile           # Container build config
├── JenkinsFile          # CI pipeline definition
└── vercel.json          # Vercel deployment config
```

---

## Running Locally

```bash
git clone https://github.com/EgoisticPotato/YLGC-website.git
cd YLGC-website
npm install
npm run dev
```

Available scripts:
- `npm run dev` — start Vite development server
- `npm run build` — build production bundle
- `npm run preview` — preview the production build locally
- `npm run lint` — run ESLint checks
