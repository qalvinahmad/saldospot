# SaldoSpot documentation

SaldoSpot is a web store for buying PayPal balance and PayPal payment services in Indonesia. Rates and fees are shown before ordering, the price is locked when the invoice is created, customers pay by bank transfer and upload proof, and the admin processes the order and archives delivery proof privately.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://saldospot.vercel.app) in a browser.
- Watch the [promo video](https://drive.google.com/file/d/1ZBySgRK-p1YVEBISbLCGwCIlNSi-y5Hv/view).
- See the screenshots in the [README](../README.md).

## Features

- Four order types from one form: buy balance, pay to an account, pay an invoice link, pay an e-commerce checkout
- Rates based on the USD buy e-Rate rounded to Rp50, with separate margins for balance and services
- Locked invoice: rate, subtotal, discount and unique transfer code
- Transfer proof upload with real file-type validation
- Invoice PDF download after code and email verification
- Order status check without an account, with automatic expiry
- Percentage or fixed coupons with minimum spend, quota and validity period
- Admin panel: dashboard, orders, coupons, rates & profit, homepage CMS, blog, SEO, users, settings
- Private delivery proof with an optional share link
- Email notification on every status change, with a resend log
- Optional customer accounts with email verification
- Full SEO: canonical, Open Graph, JSON-LD, sitemap
- Security: CSRF, rate limiting, Secure cookies, security headers

## Platforms and technology

| | |
|---|---|
| Version | 1.0.0 |
| Category | Finance |
| Platforms | Web |
| Built with | PHP 8.3, CodeIgniter 4, PostgreSQL (Neon), S3 Object Storage, Dompdf, SMTP Email, Vercel, PHPUnit |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
