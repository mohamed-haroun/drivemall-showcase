# Drivemall — a 3D multivendor marketplace

**Case study.** Drivemall is a multi-store marketplace I built end to end: a storefront where
shoppers browse a 3D city of stores, and two dashboards behind it — one for merchants, one for the
platform. Arabic and English, both fully RTL.

**The source is private.** This repository documents what the product does, how the money rules
work, and the parts that were hard to get right. Code is available on request.

> **Status:** built and tested locally; not deployed to production yet, and the payment integration
> (Paymob) is still in test mode. The screenshots below are from the working build.

## Screenshots

<!-- Filled in with real screenshots of the running app. -->

_Coming next: the 3D city, a store page, checkout, and the merchant dashboard._

## What it does

**Storefront**
- A 3D city you browse instead of a list: each store is a building, with a light look for daytime
  and a night look. Built on open game models (Kenney), with a clear error and retry path when the
  scene fails to load.
- Store directory with pagination, search, and store pages with logo and cover.
- Products, cart, checkout, orders and saved addresses.
- Arabic and English with full RTL, and a dark mode.

**Merchant dashboard**
- Store profile, products, orders, coupons and ads.
- Order handling down to the line item, with the platform's commission shown per order.

**Admin dashboard**
- Commission rates, ad prices, driving rules and page content are all configurable, not hard-coded.
- Store logo and cover review, so a merchant cannot publish an unreviewed storefront.
- Ads, coupons and orders across the whole platform.

## The money rules (the part most marketplaces get wrong)

These were decided deliberately, and the code enforces each one:

- **Ads:** the admin approves the ad first, then the merchant pays, and the ad's duration starts
  only when both have happened. No paying for an ad that never runs.
- **Coupons:** platform coupons are borne by the platform; store coupons by the merchant. Each
  coupon knows who pays for it.
- **Commission** is calculated on the product price **before** discount, so a merchant cannot
  discount their way out of the platform's cut.
- **Return shipping** is refunded to the customer only when the merchant is at fault.
- **Refunds** are idempotent: a failed refund is never recorded as a success, and retrying one
  cannot pay twice.
- **Payments** are matched to orders, and a late payment confirmation updates the order it belongs
  to instead of creating a second one.

## Stack

| Layer | What |
|---|---|
| Backend | Laravel (PHP), MySQL |
| Frontend | TypeScript, built with Vite; Blade-rendered pages |
| 3D | A browsable city scene with day and night looks, open game models |
| Payments | Paymob (test mode), callback verification |
| CI | GitHub Actions |
| Tests | Backend, frontend and browser suites; at the last full run: 290 backend, 61 frontend, 46 browser tests |

## What was hard

- **Bilingual RTL through a 3D interface.** Everything that lays out in two directions also has to
  work inside a canvas-driven store browser, in both light and night looks.
- **Money that has to be right.** Commission before discount, two kinds of coupons with different
  payers, ad booking with a two-sided condition, refunds that must be idempotent, and a
  payment-to-order match that survives a late callback. A single audit pass found real bugs here
  (a failed refund recorded as success, coupon return math, a merchant order page that showed the
  wrong totals) and each was fixed with a test.
- **Three audiences, one design system.** The storefront, the merchant dashboard and the admin
  dashboard share one flat, modern visual language, in two languages and a dark mode.
- **A 3D surface that fails gracefully.** Loading a city of models is the most fragile part of the
  page; the fallback and retry path had to be as considered as the happy path.

## Built by

Mohamed Haroun — Laravel backend developer.
[mohamedharoun.site](https://mohamedharoun.site) · [github.com/mohamed-haroun](https://github.com/mohamed-haroun) · mohamedharoun230@gmail.com
