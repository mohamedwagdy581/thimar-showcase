# Thimar · ثمار

![Thimar](feature-graphic.png)

**A multi-tenant marketplace for fruit and vegetable stores.** Customers pick their district, browse the stores
that deliver there, and order. Each store runs its orders, products and offers from its own dashboard. Built
with Flutter and Supabase by [Mohamed Wagdy](https://mohamedwagdy581.github.io).

> The source code is private. This page shows what the product does and how it is built. The code is available
> on request for hiring or partnership: **thimar.application@gmail.com**.

Status: in closed testing on Google Play (Android), in Egypt and Saudi Arabia. The live demo has 6 stores in Jeddah
and 840 products.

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

## Screenshots (dark theme)

The customer app follows the phone's theme, or the customer picks light or dark from their account.

| | | | | |
|---|---|---|---|---|
| ![Home](dark/home-en.jpg) | ![Store](dark/store-en.jpg) | ![Order tracking](dark/track-en.jpg) | ![Driver: orders on offer](dark/offers-en.jpg) | ![Driver: hand-over](dark/delivery-en.jpg) |
| ![Home](dark/home-ar.jpg) | ![Store](dark/store-ar.jpg) | ![Order tracking](dark/track-ar.jpg) | ![Driver: orders on offer](dark/offers-ar.jpg) | ![Driver: hand-over](dark/delivery-ar.jpg) |

## Screenshots (store dashboard)

| | |
|---|---|
| ![Orders](dashboard/orders-en.jpg) | ![Order details](dashboard/order-en.jpg) |
| ![Reports](dashboard/reports-en.jpg) | ![Store settings](dashboard/settings-en.jpg) |

Arabic versions are in [`dashboard/`](dashboard/).

## Screenshots (drivers)

A store's drivers work inside the customer app. They take orders on offer, hand them over with the customer's
code and a photo, and the store sees who holds which order and how much cash.

| | | | |
|---|---|---|---|
| ![Orders on offer](drivers/offers-en.jpg) | ![Handing over an order](drivers/delivery-en.jpg) | ![Today and cash held](drivers/today-en.jpg) | ![The customer's delivery code](drivers/customer-code-en.jpg) |

| | |
|---|---|
| ![Drivers in the dashboard](dashboard/drivers-en.jpg) | ![An order with its driver](dashboard/order-driver-en.jpg) |

Arabic versions are in [`drivers/`](drivers/) and [`dashboard/`](dashboard/).

## Screenshots (platform admin)

The platform admin sees every store with platform-wide numbers, approves stores for the marketplace, invites
their owners, suspends or reopens them, and manages the cities and districts the platform serves.

| | | |
|---|---|---|
| ![Platform](admin/platform-en.jpg) | ![A store](admin/store-en.jpg) | ![Cities and districts](admin/areas-en.jpg) |

Arabic versions are in [`admin/`](admin/).

## Case study and brochure

- **Case study:** how Thimar is built, the hard parts and how they were solved:
  [English (PDF)](case-study/thimar-case-study-en.pdf) · [Arabic (PDF)](case-study/thimar-case-study-ar.pdf).
- **Brochure:** a 6-page overview of the app and the dashboard, for stores and anyone curious:
  [English (PDF)](brochure/thimar-brochure-en.pdf) · [Arabic (PDF)](brochure/thimar-brochure-ar.pdf).

## What is in it

| Part | For | Platforms |
|---|---|---|
| Customer app | Shoppers: browse, search, filter, cart, checkout, live order status, push notifications | Android, iOS, Web, Windows, macOS |
| Store dashboard | Owners and staff: live orders with a chime, products and offers, reports, invoices, staff invites | Web (live on Firebase Hosting), desktop, mobile |
| Drivers | A store's drivers: orders on offer, pickup, hand-over with a code and a photo, cash held | Inside the customer app |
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
- A delivery code to give the driver at the door.

**Store dashboard**
- Live order list with status actions, call or WhatsApp the customer, printable invoices (A4 or 80 mm roll, VAT).
- A category tree, products with units, quantity steps and several images, timed offers.
- Sales reports, opening hours, delivery areas and fees, staff roles (staff never see owner screens: the
  routes redirect and the database refuses the calls).
- Drivers: invite by email, see who is available and what each one holds, assign or move an order, and mark
  the cash received.

**Drivers**
- An order being prepared is offered to the store's available drivers; the first to take it gets it. The
  database locks the row, so two drivers can never hold the same order.
- A driver carries a few orders at once, all in one district.
- Delivered only with a camera photo, the place and time it was taken, and the customer's 4-digit code (five
  tries). Without the code, the driver writes why, and the dashboard shows it.
- The driver sees the customer's phone and address only while he holds the order.

## How it is built

```mermaid
flowchart LR
  C[Customer & driver app<br/>Flutter] -->|supabase-dart| A[Auth]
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

- **الحالة:** في الاختبار المغلق على Google Play، في مصر والسعودية.
- **تطبيق العميل:** عربي أولاً ومعاه إنجليزي، وبيشتغل على الموبايل والتابلت والكمبيوتر. فيه بحث وفلاتر، وعروض
  بعدّاد، وسلة، ودفع عند الاستلام، ومتابعة الطلب لحظة بلحظة، وإشعارات، ودخول بجوجل.
- **لوحة المتجر:** فيها الطلبات الجديدة بصوت تنبيه، والمنتجات، والعروض، والتقارير، والفواتير، والموظفين.
- **المناديب:** جوه تطبيق العميل. الطلب اللي بيتجهز بيتعرض على مناديب المتجر المتاحين، وأول واحد ياخده بيبقى بتاعه.
  ومبيتقفلش "تم التوصيل" غير بصورة من الكاميرا ومكانها ووقتها، وكود من 4 أرقام بيدّيه العميل للمندوب.
- **أدمن المنصة:** بيشوف كل المتاجر وأرقام المنصة، ويعتمد المتجر في السوق، ويدعو صاحبه، ويوقفه أو يرجّعه، ويدير المدن والأحياء.
- **الثيم الداكن:** تطبيق العميل بيمشي مع ثيم الموبايل، أو العميل يختار فاتح أو داكن من حسابه.
- **الأمان:** بيانات كل متجر معزولة جوه قاعدة البيانات نفسها (RLS)، والأسعار بتتحسب على السيرفر.

**دراسة الحالة:** إزاي ثمار اتبنى، وأصعب المشاكل وحلها: [بالعربي (PDF)](case-study/thimar-case-study-ar.pdf) · [بالإنجليزي (PDF)](case-study/thimar-case-study-en.pdf).

**الكتيّب:** 6 صفحات بتعرّف بالتطبيق ولوحة التحكم: [بالعربي (PDF)](brochure/thimar-brochure-ar.pdf) · [بالإنجليزي (PDF)](brochure/thimar-brochure-en.pdf).
وصور لوحة التحكم والمناديب والأدمن بالعربي في [`dashboard/`](dashboard/) و[`drivers/`](drivers/) و[`admin/`](admin/)، والثيم الداكن في [`dark/`](dark/).

الكود نفسه خاص. للاطلاع عليه لغرض توظيف أو شراكة: **thimar.application@gmail.com**

---

© 2026 Mohamed Wagdy. All rights reserved. Product photos in the screenshots are demo content.
