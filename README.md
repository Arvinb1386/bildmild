<div align="center">

# BildMild (`بیلدمیلد`)

<p align="center">
  <strong>English</strong> | <a href="README.fa.md">فارسی</a>
</p>

**Multi-Tenant E-Commerce Store Builder, Merchant Wallet & KYC Suite, and Platform Admin System**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS%20v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

> **Portfolio Showcase** — This repository presents the architecture and feature overview of **BildMild**.  
> The source code is kept **private** (`All Rights Reserved`).

</div>

---

## Overview

**BildMild** is a multi-tenant e-commerce store builder and SaaS commerce platform engineered with a clean layered backend (`Controllers → Services → Repositories`) and an accessible, Persian-first RTL design system (`WCAG AA` compliant). It enables independent merchants to launch customized online storefronts with integrated payments, automated PDF contracts, KYC onboarding, wallet management, and platform-wide super-admin oversight.

---

## Key Features

### Multi-Tenant Storefront & Customer Experience
- **Customizable Storefronts**: Store-specific branding, responsive mobile-first UI with bottom navigation, favorites, cart & checkout flow, and official printable invoices.
- **Accessible Design System**: Built on **Radix UI** and **Tailwind CSS v4** with strict **WCAG AA** contrast, keyboard focus rings, and RTL Persian typography (`Peyda`).

### Merchant Admin Panel
- **Onboarding & KYC**: Step-by-step Store Setup Wizard, Merchant KYC Wizard, and automated **PDF Contract** generation (`pdf-lib` + `fontkit`).
- **Store Operations**: Product & category management (with smart category suggestions), order processing, discount campaigns, store customization, and support tickets.
- **Wallet & Payouts**: Built-in merchant wallet tracking, transaction history, and settlement workflows.

### Super Admin (Platform Governance)
- **Platform Oversight**: Merchant directory, KYC review & approval queue, platform-wide orders, customers, complaints, and financial analytics.
- **Security & RBAC**: Role-based access control, Zod request validation, Helmet, rate limiting, and dedicated RBAC/security test suites.

### Integrations
- **Payments & Trust**: **Zibal** payment gateway integration and **Enamad** trust badge support.
- **Notifications & AI**: **SMS** service, **Telegram Bot** notifications (`TelegramBotService`), and **Google Gemini** (`@google/genai`) capabilities.

---

## Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│              Frontend (React 19 + Vite + Tailwind v4)        │
│    Landing • Storefront • Merchant Admin • Super Admin       │
└──────────────────────────────┬───────────────────────────────┘
                               │ REST API (Zod Validated)
┌──────────────────────────────▼───────────────────────────────┐
│              Backend (Node.js + Express + TypeScript)        │
│   Routes → Middleware → Controllers → Services → Repositories│
│    Auth • KYC & PDF Contracts • Wallet • Zibal • Telegram    │
└──────────────────────────────┬───────────────────────────────┘
                               │ Prisma ORM
┌──────────────────────────────▼───────────────────────────────┐
│                      Relational Database                     │
└──────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Radix UI, Motion, Lucide Icons
- **Backend**: Node.js, Express, TypeScript (`tsx`), Zod, Helmet, Express Rate Limit
- **Database**: Prisma ORM
- **Document & AI**: `pdf-lib` + `@pdf-lib/fontkit`, `@google/genai`
- **Services**: Zibal Gateway, SMS Service, Telegram Bot Service

---

## Copyright

**Copyright © 2026 Arvin ([Arvinb1386](https://github.com/Arvinb1386)). All Rights Reserved.**  
This repository contains only project documentation as a portfolio showcase; source code is proprietary and private.
