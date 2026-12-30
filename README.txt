# Vyapara Bhavan — Standalone Booking Website

This is a separate booking website. It does not replace or modify the existing informational website.

## Run locally in Termux
1. Extract this ZIP into Downloads.
2. In Termux:
   `cd /storage/emulated/0/Download/vyapara-bhavan-booking-website`
   `python -m http.server 8080`
3. Open `http://127.0.0.1:8080` in Chrome.

## Add the actual venue photographs
The folders `assets/rooms` and `assets/halls` contain the image locations expected by the website. Copy the real photos into these exact filenames:

Rooms:
- ac-suite.jpg
- ac-double-deluxe.jpg
- ac-double.jpg
- nonac-4-bedded.jpg
- nonac-double-sitout.jpg
- nonac-deluxe.jpg
- nonac-mini-double.jpg
- nonac-double.jpg

Halls:
- main-hall.jpg
- top-hall.jpg
- lords-hall.jpg
- commons-hall.jpg

If a photo is missing, the page displays a clear placeholder instead of a broken image.

## Important status
- This is a responsive front-end booking enquiry prototype.
- It shows the supplied room and hall tariffs.
- Room estimates use the published 24-hour tariff. The 12-hour and 6-hour short-session options intentionally show "quote required" because no short-session rates were supplied.
- The date fields collect requested dates; they do NOT query a shared live availability database.
- Enquiries are prepared as copyable/downloadable text. No booking is sent automatically.
- No payment gateway, customer database, admin dashboard, live inventory, or automatic confirmation is connected yet.
- Before public launch, connect a shared backend for availability and double-booking prevention, configure venue contact details, confirm all room descriptions/photos, and connect an approved payment provider.

## Published tariffs currently entered
Rooms:
- A/C Suite — ₹3,600 / 24 hours
- A/C Double Deluxe — ₹1,875 / 24 hours
- A/C Double Room — ₹1,550 / 24 hours
- Non-A/C 4-Bedded Room — ₹1,800 / 24 hours
- Non-A/C Double with Sit-out — ₹1,475 / 24 hours
- Non-A/C Deluxe Room — ₹1,450 / 24 hours
- Non-A/C Mini Double — ₹750 / 24 hours
- Non-A/C Double Room — ₹1,200 / 24 hours

Halls:
- Main Hall — ₹24,500; sound extra ₹5,000
- Top Hall — ₹12,500; kitchen and generator backup; sound rate to confirm
- Lords Hall — ₹4,500; fully AC; sound extra ₹750
- Common's Hall — ₹2,500; non-AC; sound extra ₹750

Venue address: Temple Road, Ettumanoor, Kottayam, Kerala 686631.
