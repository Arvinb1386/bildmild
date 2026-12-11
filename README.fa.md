<div align="center" dir="rtl">

# بیلدمیلد (`BildMild`)

<p align="center">
  <a href="README.md">English</a> | <strong>فارسی</strong>
</p>

**پلتفرم فروشگاه‌ساز چندمستاجره (Multi-Tenant)، کیف پول و احراز هویت فروشندگان و پنل سوپرادمین**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS%20v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

> **معرفی نمونه‌کار** — این مخزن صرفاً جهت معرفی معماری و امکانات پلتفرم **بیلدمیلد** منتشر شده است.  
> سورس‌کد پروژه **خصوصی (Private)** است (`All Rights Reserved`).

</div>

---

<div dir="rtl">

## معرفی کلی

**بیلدمیلد (`BildMild`)** یک پلتفرم فروشگاه‌ساز چندمستاجره (SaaS / Multi-Tenant) است که با معماری لایه‌بندی‌شده استاندارد در بک‌اند (`Controllers → Services → Repositories`) و سیستم طراحی دسترس‌پذیر فارسی (مطابق استاندارد `WCAG AA`) پیاده‌سازی شده است. این پلتفرم به فروشندگان امکان می‌دهد فروشگاه اختصاصی خود را با درگاه پرداخت، قرارداد PDF خودکار، احراز هویت (KYC)، کیف پول و مدیریت سفارش‌ها راه‌اندازی کنند.

---

## امکانات کلیدی

### فروشگاه و تجربه کاربری مشتریان
- **فروشگاه‌های اختصاصی**: شخصی‌سازی ظاهر فروشگاه، رابط کاربری موبایل‌محور با نوار ناوبری پایین، علاقه‌مندی‌ها، سبد خرید و ثبت سفارش و فاکتور رسمی قابل چاپ.
- **سیستم طراحی دسترس‌پذیر (`WCAG AA`)**: پیاده‌سازی‌شده با **Radix UI** و **Tailwind CSS v4**، فونت فارسی **پیدا (Peyda)**، کنتراست استاندارد و پشتیبانی کامل از پیمایش کیبورد.

### پنل مدیریت فروشنده (Merchant Admin)
- **راه‌اندازی و احراز هویت (KYC)**: ویزارد گام‌به‌گام ساخت فروشگاه، ویزارد احراز هویت فروشنده و تولید خودکار **قرارداد PDF فارسی** (`pdf-lib` + `fontkit`).
- **مدیریت عملیات فروشگاه**: مدیریت محصولات و دسته‌بندی‌ها (همراه با پیشنهاد هوشمند دسته‌بندی)، پردازش سفارش‌ها، کدهای تخفیف، شخصی‌سازی ویترین و پشتیبانی.
- **کیف پول و تسویه‌حساب**: کیف پول اختصاصی فروشنده، تاریخچه تراکنش‌ها و فرآیندهای مالی.

### پنل سوپرادمین (مدیریت کل پلتفرم)
- **نظارت متمرکز**: مدیریت پذیرندگان، بررسی و تایید مدارک KYC، مشاهده سفارش‌ها و مشتریان کل پلتفرم، رسیدگی به شکایات و گزارش‌های تحلیلی مالی.
- **امنیت و کنترل دسترسی (RBAC)**: کنترل دسترسی مبتنی بر نقش، اعتبارسنجی ورودی‌ها با `Zod`، محافظت با `Helmet` و `Rate Limit` و تست‌های اختصاصی امنیت و RBAC.

### یکپارچه‌سازی‌ها
- **پرداخت و اعتماد**: اتصال به درگاه پرداخت **زیبال (Zibal)** و پشتیبانی از نماد اعتماد (**اینماد**).
- **اطلاع‌رسانی و هوش مصنوعی**: سرویس پیامک، ربات تلگرام (`TelegramBotService`) و قابلیت‌های هوش مصنوعی **Google Gemini** (`@google/genai`).

---

## معماری سیستم

</div>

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

<div dir="rtl">

## تکنولوژی‌های استفاده‌شده

- **فرانت‌اند**: React 19، TypeScript، Vite، Tailwind CSS v4، Radix UI، Motion، Lucide Icons
- **بک‌اند**: Node.js، Express، TypeScript (`tsx`)، Zod، Helmet، Express Rate Limit
- **دیتابیس**: Prisma ORM
- **تولید سند و هوش مصنوعی**: `pdf-lib` + `@pdf-lib/fontkit`، `@google/genai`
- **سرویس‌ها**: درگاه پرداخت زیبال، سرویس پیامک، ربات تلگرام

---

## کپی‌رایت

**تمامی حقوق محفوظ است © ۲۰۲۶ آروین ([Arvinb1386](https://github.com/Arvinb1386)).**  
این مخزن فقط شامل مستندات معرفی پروژه به عنوان نمونه‌کار است و سورس‌کد آن اختصاصی و خصوصی می‌باشد.

</div>
