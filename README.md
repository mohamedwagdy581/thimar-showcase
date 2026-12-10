# Thimar · ثمار

![Thimar](feature-graphic.png)

**A multi-tenant marketplace for fruit and vegetable stores.** Customers pick their district, browse the stores
that deliver there, and order. Each store runs its orders, products and offers from its own dashboard. Built
with Flutter and Supabase by [Mohamed Wagdy](https://mohamedwagdy581.github.io).

> The source code is private. This page shows what the product does and how it is built. The code is available
> on request for hiring or partnership: **thimar.application@gmail.com**.

Status: getting ready for Google Play (Android). The live demo has 6 stores in Jeddah and 840 products.

## Screenshots (customer app)

**Arabic**

| | | | |
|---|---|---|---|
| ![Home](screenshots/phone-ar-1.jpg) | ![Categories and offers](screenshots/phone-ar-2.jpg) | ![Stores](screenshots/phone-ar-3.jpg) | ![Store](screenshots/phone-ar-4.jpg) |
| ![Filters](screenshots/phone-ar-5.jpg) | ![Product](screenshots/phone-ar-6.jpg) | ![Checkout](screenshots/phone-ar-7.jpg) | ![Order tracking](screenshots/phone-ar-8.jpg) |

**English**

| | | | |
|---|---|---|---|
| ![Home](screenshots/phone-en-1.jpg) | ![Categories and offers](screenshots/phone-en-2.jpg) | ![Stores](screenshots/phone-en-3.jpg) | ![Store](screenshots/phone-en-4.jpg) |
| ![Filters](screenshots/phone-en-5.jpg) | ![Product](screenshots/phone-en-6.jpg) | ![Checkout](screenshots/phone-en-7.jpg) | ![Order tracking](screenshots/phone-en-8.jpg) |

## Screenshots (store dashboard)

| | |
|---|---|
| ![Orders](dashboard/orders-en.jpg) | ![Order details](dashboard/order-en.jpg) |
| ![Reports](dashboard/reports-en.jpg) | ![Store settings](dashboard/settings-en.jpg) |

Arabic versions are in [`dashboard/`](dashboard/).

## Brochure

A 6-page overview of the app and the dashboard, for stores and anyone curious:
[Arabic (PDF)](brochure/thimar-brochure-ar.pdf) · [English (PDF)](brochure/thimar-brochure-en.pdf).

## What is in it

| Part | For | Platforms |
|---|---|---|
| Customer app | Shoppers: browse, search, filter, cart, checkout, live order status, push notifications | Android, iOS, Web, Windows, macOS |
| Store dashboard | Owners and staff: live orders with a chime, products and offers, reports, invoices, staff invites | Web (live on Firebase Hosting), desktop, mobile |
| Platform admin | The operator: stores, approvals, cities and districts, platform numbers | Inside the dashboard |
| Backend | Postgres with Row Level Security, Edge Functions, Realtime, Storage | Supabase |

**Customer app**
- Arabic first (right-to-left), with English. One code base for phones, tablets and desktop.
- Area, then stores, then store. A single-store build of the same app opens straight on one store.
- Categories, an Arabic-aware search, filters by country of origin and unit, offers with a countdown.
- A cart per store. At checkout the server re-prices everything and checks opening hours, delivery area and
  minimum order, so the app can never set a price.
- Sign in with email or Google (the native account sheet on Android, with a nonce check).
- Live order status, cancel while pending, rate the store, re-order.
- Push notifications when the store moves an order (Firebase Cloud Messaging).

**Store dashboard**
- Live order list with status actions, call or WhatsApp the customer, printable invoices (A4 or 80 mm roll, VAT).
- A category tree, products with units, quantity steps and several images, timed offers.
- Sales reports, opening hours, delivery areas and fees, staff roles (staff never see owner screens: the
  routes redirect and the database refuses the calls).

## How it is built

```mermaid
flowchart LR
  C[Customer app<br/>Flutter] -->|supabase-dart| A[Auth]
  D[Store dashboard<br/>Flutter web] -->|supabase-dart| A
  C --> P[(Postgres + RLS)]
  D --> P
  P -->|Realtime| C
  P -->|Realtime| D
  P -->|order status trigger<br/>pg_net| F[Edge Function<br/>notify-order]
  F -->|FCM v1| C
  D --> S[Storage<br/>product images]
```

- **Tenancy in the database.** Every store's rows are isolated by Row Level Security policies, tested with
  pgTAP. Orders are placed through a database function that prices them on the server.
- **Push without a server to run.** A trigger on order status calls an Edge Function, which sends FCM messages
  and removes dead device tokens. Device tokens move with the account through a `security definer` function.
- **Clean, small files.** Features are split into data, domain and presentation; one cubit per screen; files
  around 100 lines; shared models, repositories, theme and translations in one package used by both apps.
- **Tested at every layer.** Unit and widget tests in every package, integration tests against a local
  Supabase stack, pgTAP tests for the policies and functions. CI runs them all on every pull request, plus a
  Windows build.

**Stack:** Flutter, Dart, flutter_bloc, go_router, get_it, Supabase (Postgres, Auth, Realtime, Storage, Edge
Functions in TypeScript/Deno), Firebase Cloud Messaging, Firebase Hosting, google_sign_in, GitHub Actions.

---

## بالعربي

**ثمار** سوق إلكتروني لمحلات الفواكه والخضار، وفيه أكتر من متجر. العميل يختار حيّه، ويشوف المتاجر اللي بتوصّل
له، ويطلب. وكل متجر يدير طلباته ومنتجاته وعروضه من لوحة تحكم خاصة بيه. التطبيق مبني بـ Flutter وSupabase.

- **تطبيق العميل:** عربي أولاً ومعاه إنجليزي، وبيشتغل على الموبايل والتابلت والكمبيوتر. فيه بحث وفلاتر، وعروض
  بعدّاد، وسلة، ودفع عند الاستلام، ومتابعة الطلب لحظة بلحظة، وإشعارات، ودخول بجوجل.
- **لوحة المتجر:** فيها الطلبات الجديدة بصوت تنبيه، والمنتجات، والعروض، والتقارير، والفواتير، والموظفين.
- **الأمان:** بيانات كل متجر معزولة جوه قاعدة البيانات نفسها (RLS)، والأسعار بتتحسب على السيرفر.

**الكتيّب:** 6 صفحات بتعرّف بالتطبيق ولوحة التحكم: [بالعربي (PDF)](brochure/thimar-brochure-ar.pdf) · [بالإنجليزي (PDF)](brochure/thimar-brochure-en.pdf).
وصور لوحة التحكم بالعربي في [`dashboard/`](dashboard/).

الكود نفسه خاص. للاطلاع عليه لغرض توظيف أو شراكة: **thimar.application@gmail.com**

---

© 2026 Mohamed Wagdy. All rights reserved. Product photos in the screenshots are demo content.
