# ShoRenMar

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=111111)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?style=for-the-badge&logo=supabase&logoColor=111111)
![Stripe](https://img.shields.io/badge/Stripe-Connect-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-AI_Ops-412991?style=for-the-badge&logo=openai&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Ready-000000?style=for-the-badge&logo=vercel&logoColor=white)

ShoRenMar is a full-stack marketplace for short-term rental and sale of products and services in Italy.
The build replaces fragmented offline rental workflows with a platform that handles discovery, booking, payments, verification, support, moderation, and admin operations from a single codebase.

**Client / Sector:** Dhevyl Group, rental marketplace and e-commerce  
**Live URL configured:** [www.shorenmar.com](https://www.shorenmar.com)  
**Status:** Production-ready MVP foundation with AI, payments, trust, and admin workflows implemented

## Product Preview

<p align="center">
  <img src="./public/logo.svg" alt="ShoRenMar marketplace brand mark" width="180" />
</p>

The repository currently ships brand assets but no exported portfolio screenshots. The right screenshot set for this project is: homepage search, product catalog, product booking, Stripe payment, seller dashboard, and admin AI operations.

## Tech Stack

| Area | Tools |
| --- | --- |
| Web app | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=111111) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| UI system | ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white) ![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=flat-square&logo=radixui&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white) |
| Data and auth | ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=111111) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| Payments | ![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white) Stripe Connect, Payment Intents, refunds, payout records, PDF invoices |
| AI and automation | ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![Inngest](https://img.shields.io/badge/Inngest-111111?style=flat-square) Listing review, semantic search, concierge, KYC, dispute analysis |
| Quality and ops | ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white) |

## Core Features

- Product and service marketplace with categories, search suggestions, product detail pages, direct booking, wishlists, shared wishlist links, and verified reviews.
- Seller onboarding with Supabase-backed profiles, role capabilities, phone/KYC/IBAN verification, Stripe Connect preparation, and seller dashboards.
- Transaction lifecycle built around Stripe: Payment Intents, webhook reconciliation, refunds, payout scheduling, payment status tracking, and invoice generation.
- AI operations layer for listing review, listing copilot, trust and risk scoring, semantic product search, document verification, dispute analysis, and support concierge.
- Admin and operations tooling for analytics, KYC review, safety workflows, maintenance mode, notifications, support tickets, GDPR requests, and AI monitoring.

## Architecture

ShoRenMar is structured as a modular Next.js application rather than a split frontend/backend stack. Public pages, dashboards, and API routes live in the App Router, while reusable business logic is isolated in service modules under `lib/`.

```text
app/          Next.js pages, layouts, route handlers, public views, dashboards
components/   Reusable UI, forms, product cards, onboarding, admin widgets
lib/          Auth, Supabase clients, payments, AI services, email, security, domain logic
features/     Domain-facing type contracts for users, listings, bookings, reviews
supabase/     Database migrations and RLS-oriented schema changes
database/     Core SQL schema and additional migration scripts
inngest/      Background jobs for emails, payouts, notifications, and scheduled work
tests/        Vitest unit tests and Playwright end-to-end coverage
docs/         Implementation notes for AI, Stripe, GDPR, notifications, safety, and deployment
```

The main design choice was to keep marketplace workflows close to the product surface while extracting high-risk domains such as payments, AI decisions, verification, and notifications into explicit service files. That makes the codebase easier to audit without introducing distributed-system overhead too early.

## Local Development

```bash
npm install
cp .env.example .env.local
npm run dev
```

Useful checks:

```bash
npm run type-check
npm run test
npm run test:e2e
npm run build
```

The app expects Supabase, Stripe, email, OpenAI, and optional Redis/Sentry credentials in `.env.local`. The `.env.example` file documents the integration surface without committing secrets.

## Results and Impact

- Delivered a marketplace MVP foundation covering the full rental flow: browse, list, verify, book, pay, notify, review, refund, and administer.
- Reduced operational bottlenecks with AI-assisted listing review, document checks, support triage, semantic search, and dispute analysis.
- Added production-oriented safeguards: Supabase RLS patterns, CSRF/rate-limit helpers, Stripe webhook verification, audit logging, GDPR export/delete routes, Sentry configuration, and maintenance controls.
- Created a portfolio-ready technical base with clear domain documentation across AI, payments, fulfillment, notifications, trust and safety, and deployment.

## Contact

- Live site: [www.shorenmar.com](https://www.shorenmar.com)
- Portfolio / build partner: [joe-ecommerce.com](https://joe-ecommerce.com)
- Company: [Dhevyl Group](https://www.dhevylgroup.com/)
- Support: [support@shorenmar.com](mailto:support@shorenmar.com)

