# PropertyPK 🏠

A bilingual (Urdu/English) real estate marketplace app built specifically for the Pakistani property market — including smaller cities that mainstream property apps often overlook.

> ⚠️ This is a **showcase repository**. It contains selected screenshots and non-sensitive code samples only. Full source code is private due to proprietary business logic and active commercial development.

---

## 📱 About

PropertyPK covers all Pakistani property types — residential, commercial, industrial, and plots/land — with listings supporting three purposes: **For Rent**, **For Contract**, and **For Permanent Sale**. The app defaults to Urdu with full English support throughout.

Built as a solo/founder project under Youngdev Interns, targeting a gap in the market: existing property platforms in Pakistan are English-first and city-centric, while PropertyPK is designed bilingual-first with smaller cities in mind from day one.

---

## ✨ Key Features

- **Trust Score System** — Helps buyers identify reliable sellers based on verified activity and history
- **Mohalla / Area Community Chat** — Local community discussion rooms tied to specific neighborhoods
- **Visit Confirmation System** — Confirms property visits between buyer and seller to reduce no-shows and disputes
- **Deal Witness & Fraud Prevention** — A trust layer designed to reduce property fraud, a significant pain point in the Pakistani market
- **Area Price Meter** — Localized pricing insight so buyers and sellers can gauge fair value by area
- **AI Price Suggestion** — Suggests a price range to sellers based on comparable local listings
- **Tenant-Landlord Smart Reminders** — Automated rent and agreement reminders for both parties
- **Moving Help Marketplace** — Connects users with local movers, electricians, plumbers, and other service providers after a deal closes
- **Property Health Check** — A condition transparency score so buyers know what to expect before visiting
- **Guest Browsing Mode** — Full property browsing without requiring signup
- **Bilingual Throughout** — Every screen, label, and interaction fully localized in Urdu and English

---

## 🛠️ Tech Stack

- **Framework:** Flutter
- **State Management:** flutter_bloc, equatable
- **Routing:** GoRouter
- **Backend:** Firebase (Auth, Firestore, Storage, Cloud Messaging, Crashlytics, Analytics)
- **Localization:** Easy Localization (custom en/ur JSON pipeline)

---

## 📸 Screenshots

<p float="left">
  <img src="screenshots/01-splash-screen-1.png" width="200" />
  <img src="screenshots/02-splash-screen-2.png" width="200" />
  <img src="screenshots/03-appdrawer-urdu.png" width="200" />
  <img src="screenshots/04-home-screen.png" width="200" />
</p>

<p float="left">
  <img src="screenshots/05-community-chat.png" width="200" />
  <img src="screenshots/06-community-room.png" width="200" />
  <img src="screenshots/07-trust-score-badge.png" width="200" />
  <img src="screenshots/08-services.png" width="200" />
</p>

<p float="left">
  <img src="screenshots/09-profile.png" width="200" />
  <img src="screenshots/10-videos.png" width="200" />
</p>

---

## 🧩 Architecture Highlights

- **BLoC pattern** used throughout for predictable state management across auth, property listings, video feed, and boosted ads
- **Guest browsing** implemented as a distinct `AuthGuest` BLoC state, allowing full app exploration pre-signup while gating write actions (posting, chat, contact reveal) behind login
- **Two-step listing flow** separating property details from purpose-specific fields (rent/contract/sale), reducing form fatigue for sellers
- **Custom localization pipeline** generating complete `en-US.json` / `ur-PK.json` resource files, with runtime language toggle across the entire app

---

## 📂 What's in this repo

```
pak-properties-showcase/
├── README.md
├── screenshots/        → app UI screens
└── code-samples/
    ├── theme/           → app theming
    └── l10n/            → bilingual localization files
```

Business logic for scoring systems, pricing algorithms, and fraud-detection features is intentionally excluded from this public repo.

---

## 👤 Developer

Built and maintained by **Buraque** — Founder, CEO @ Youngdev Interns.  
Full profile: [github.com/Buraquescode](https://github.com/Buraquescode)
