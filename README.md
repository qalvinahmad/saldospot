<p align="center"><img src="assets/icon.png" width="96" alt="SaldoSpot icon" /></p>

# SaldoSpot — PayPal Balance & Payment Service

![SaldoSpot promo](assets/promo/saldospot-promo.gif)

SaldoSpot is a web store for buying PayPal balance and for "pay on my behalf" PayPal services in Indonesia. Customers see the exchange rate and fees before they order. The price is locked when the invoice is created, they pay by bank transfer and upload the receipt, and an admin processes the order and keeps the delivery proof on file.

**Live:** https://saldospot.vercel.app  
**Status:** completed · v1.0.0 · source code is private (see [proof below](#source-code))

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Features

- **Four order types from one form**
  1. Buy PayPal balance.
  2. Pay to a PayPal account.
  3. Pay a PayPal invoice link.
  4. Pay an online-shop checkout, with a required cart screenshot.
- **Transparent pricing**
  - USD rate based on the bank's buying e-Rate, rounded to Rp50.
  - Separate margins for balance and services.
  - Rate, unit price, subtotal, coupon discount and a unique transfer code are locked into each invoice.
  - Rate history is stored as snapshots.
- **Invoice and payment**
  - Invoice page with bank details and a payment deadline.
  - Customers upload their transfer receipt; image type is checked against the real file content.
  - PDF invoice download after the invoice code and email match.
  - Unpaid orders expire automatically.
- **Order tracking.** Status flow: awaiting payment → awaiting check → paid → processing → done. Rejections and cancellations need a reason. Customers can check status by invoice code without an account.
- **Coupons.** Percentage or fixed discounts, minimum spend, usage quota and validity period, validated again on the server.
- **Admin panel**
  - Dashboard and orders.
  - Coupons, and rate & margin settings.
  - Homepage content blocks (CMS).
  - Blog editor.
  - SEO defaults, users and store settings.
- **Delivery proof**
  - Kept privately (object storage or disk).
  - Optional share link per order that the admin can turn off.
- **Email notifications** for every important step. Failures are logged and can be resent.
- **Customer accounts (optional)** with email verification and order history.
- **SEO.** Canonical URLs, Open Graph, JSON-LD, sitemap and robots.txt. Private pages are noindex.
- **Security.** CSRF protection, rate limiting on order, login, lookup and upload routes, secure session cookies over HTTPS, and security headers.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | CodeIgniter 4 (PHP 8.2+) |
| Database | PostgreSQL (Neon) in production; MySQL/MariaDB or SQLite also supported |
| File storage | S3-compatible object storage (Neon), with disk fallback |
| PDF | Dompdf |
| Email | SMTP |
| Hosting | Vercel (vercel-php runtime) |
| Tests | PHPUnit |

## Screenshots

These are real screenshots of the app running locally with demo data. The customers are made up, and the exchange rate (Rp16,250 + margin) is a sample value.

| Store | |
|---|---|
| ![](assets/screenshots/d-01-beranda.png) Home | ![](assets/screenshots/d-02-saldo.png) Balance |
| ![](assets/screenshots/d-03-jasa.png) Services | ![](assets/screenshots/d-04-order.png) Order form |
| ![](assets/screenshots/d-05-invoice.png) Invoice | ![](assets/screenshots/d-06-cek-order.png) Check order |
| ![](assets/screenshots/d-08-blog.png) Blog | ![](assets/screenshots/d-09-artikel.png) Article |
| ![](assets/screenshots/d-10-bukti-pengiriman.png) Shared delivery proof | |

| Admin | |
|---|---|
| ![](assets/screenshots/a-00-login.png) Sign in | ![](assets/screenshots/a-01-dasbor.png) Dashboard |
| ![](assets/screenshots/a-02-order.png) Orders | ![](assets/screenshots/a-03-detail-order.png) Order detail |
| ![](assets/screenshots/a-04-order-selesai.png) Completed order | ![](assets/screenshots/a-05-kupon.png) Coupons |
| ![](assets/screenshots/a-06-kurs-profit.png) Rate & margin | ![](assets/screenshots/a-07-cms.png) Homepage CMS |
| ![](assets/screenshots/a-09-blog.png) Blog | ![](assets/screenshots/a-10-seo.png) SEO |
| ![](assets/screenshots/a-11-pengguna.png) Users | ![](assets/screenshots/a-12-pengaturan.png) Settings |

| Phone | | |
|---|---|---|
| ![](assets/screenshots/m-01-beranda.png) | ![](assets/screenshots/m-02-order.png) | ![](assets/screenshots/m-03-invoice.png) |

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a private repository. This screenshot of the private repository on GitHub was taken by the owner:

![Private repository](assets/source/private-repo.png)

## Credits

- Built on [CodeIgniter 4](https://codeigniter.com) (MIT) and [Dompdf](https://github.com/dompdf/dompdf).
- PayPal is a trademark of PayPal, Inc. SaldoSpot is an independent service and is not affiliated with PayPal.

---

© Alvin Ahmad
