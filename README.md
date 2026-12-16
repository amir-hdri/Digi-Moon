# MoonMarket (Digi-Moon) — مون مارکت

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![CI](https://github.com/amir-hdri/Digi-Moon/actions/workflows/ci.yml/badge.svg)](https://github.com/amir-hdri/Digi-Moon/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A modern, Persian-first (RTL) FMCG e-commerce storefront built with **Next.js 15 (App Router)**, **React 19**, **Tailwind CSS v4**, **Framer Motion**, and **Zustand 5**. Features full RTL layout, self-hosted Vazirmatn typography, Slate (light) / Zinc (dark) dual-palette theming, server-validated checkout, and a 5-tier quality verification suite.

> **Live Demo:** [digi-moon.vercel.app](https://digi-moon.vercel.app)

---

## Features

- **Persian-First RTL Storefront:** Native RTL layout, Persian digit/relative-time formatting (`timeAgoFa`), and self-hosted Vazirmatn fonts (Arabic + Latin subsets across 6 weights, preloaded for LCP).
- **Dual-Palette Theming:** Smooth Slate (light) and Zinc (dark) themes with `prefers-reduced-motion` support via `MotionProvider`.
- **End-to-End Shopping Flow:** Category browsing, debounced URL-synced search (`useTransition`), product detail pages, persistent cart, address/auth modals, and server-validated order placement (`POST /api/orders`).
- **Engagement & Support:** Optimistic support messaging (`/messages`) with automatic rollback, automated acknowledgments, and an interactive notification center.
- **Performance Engineering:** Off-screen animation pausing (`usePauseAnimationsOffscreen` via `IntersectionObserver`), font-gated splash early-exit, and `experimental.optimizePackageImports` for minimal hydration long tasks.

---

## Architecture & Project Structure

```text
Digi-Moon/
├── src/
│   ├── app/             # Next.js App Router pages & /api/* Route Handlers
│   │   ├── api/         # branches, messages, newsletter, notifications, orders, threads
│   │   └── vazirmatn.css
│   ├── components/      # Layout, catalog, home sections, navigation, modals, UI primitives
│   ├── stores/          # Persisted Zustand 5 stores (auth, cart, theme, toast, orders, messages)
│   ├── hooks/           # useDealCountdown, useFocusTrap, usePauseAnimationsOffscreen
│   ├── lib/             # Persian utilities, typed API client, engagement DAL, SVG packshots
│   └── data/            # FMCG mock catalog & engagement seeds
├── public/fonts/        # Self-hosted Vazirmatn webfont files
├── tests/               # 5-tier E2E & verification suite (110 tests)
├── design-system/       # Reference design tokens & source assets
├── PROJECT.md           # Architecture, milestones, and interface contracts
├── TEST_INFRA.md        # Test architecture documentation
└── TEST_READY.md        # Latest verification status
```

---

## Quick Start

### Prerequisites

- **Node.js** 20+ (22 LTS recommended)
- **npm** 10+

### Installation & Development

```bash
git clone https://github.com/amir-hdri/Digi-Moon.git
cd Digi-Moon
npm install
npm run dev      # Development server with Turbopack (http://localhost:3000)
```

### Production Build

```bash
npm run build
npm start
```

---

## Quality Gates & Testing

```bash
npm run type-check   # TypeScript strict check
npm run lint         # ESLint check
npm test             # 5-tier test suite (110 tests)
npm run verify       # Full gate: type-check + lint + test + build
```

See [TEST_INFRA.md](TEST_INFRA.md) and [TEST_READY.md](TEST_READY.md) for detailed test architecture and latest results.

---

## Deployment

- Runs cleanly without required production secrets (uses built-in mock data with optional `api.dijimoon.ir` live API fallback).
- Deployed to Vercel (`digi-moon.vercel.app`) via CLI:

```bash
vercel deploy -y --no-wait --scope amir-hdri-projects
vercel promote <preview-url> --scope amir-hdri-projects -y
```

---

## License

This project is licensed under the [MIT License](LICENSE).
