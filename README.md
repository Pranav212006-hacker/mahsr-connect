# MAHSR Connect

**One journey. One app.** A passenger super-app for the Mumbai–Ahmedabad High-Speed Rail (bullet train).

Prototype for **NavUtkarsh × Leo Hackathon 2026, Problem Statement 01 (Transport and Mobility)**.

**Live demo:** https://pranav212006-hacker.github.io/mahsr-connect/

## Demo login

| Field | Value |
|---|---|
| Email | demo@mahsrconnect.in |
| Password | Demo@123 |
| Mobile (OTP login) | 9876543210 |
| OTP | 123456 |

Or tap **Autofill demo account** on the login screen.

## Full passenger flow

Login → Search → Select train → Seat map → Passenger and payment → QR ticket → Station navigation → Platform and boarding → Journey mode → Destination alert

## Features

- Journey planner across all 12 MAHSR stations, with Rapid, Semi-fast and All-stop services
- Interactive seat map (3+2 Standard, 2+2 Business) with auto-pick seats together
- QR ticket that works offline, plus change train, cancel with refund to wallet, and share
- Guided station navigation (Entry → Security → Platform → Coach → Seat), with a step-free route and wheelchair assistance
- Platform and boarding screen showing the coach position on the platform and platform-change alerts
- Journey mode with live position, speed, next stop, ETA and delay updates
- Smart notifications in English, Hindi, Marathi and Gujarati, which can be read aloud
- Services hub: PNR status, live trains, food to seat, help and complaints, SOS, wallet, lost and found
- Predicted on-time chance, crowd level, fastest-train tag and an estimate of CO₂ saved
- Sahayak travel assistant (chat)
- Login, registration with OTP, saved passengers, large-text mode

## Inspired by the best rail apps

| App | Idea we adapted |
|---|---|
| IRCTC (India) | Saved passenger list, refund slabs, food to seat |
| RailOne (India) | All rail services in one app |
| Shinkansen apps (Japan) | Ticketless QR boarding, free train change, lost and found |
| DB Navigator (Germany) | Coach position on platform, seat self check-in |

## Tech

- Prototype: a single-page HTML/CSS/JavaScript web app (no build step), hosted on GitHub Pages
- **Firebase Authentication** (email and password, password reset) for real accounts
- **Firebase Realtime Database** stores each user's profile, trips, wallet, saved passengers and complaints, and syncs them live across devices
- Without a Firebase config the site runs in demo mode, saving data in the browser
- Planned production stack: Flutter (Android/iOS) + Firebase (Auth, Firestore, Cloud Messaging), Google Maps indoor navigation, and an ML model for delay prediction

## Firebase setup

1. Create a Firebase project and enable **Authentication → Email/Password**.
2. Create a **Realtime Database** and paste the rules from `database.rules.json`.
3. Add `pranav212006-hacker.github.io` under **Authentication → Settings → Authorized domains**.
4. Put your web app config in `firebase-config.js`.

Database structure:

```
users/{uid}/profile   name, email, mobile, created
users/{uid}/wallet    number
users/{uid}/trips     bookings (PNR, train, coach, seats, status)
users/{uid}/txns      wallet transactions
users/{uid}/saved     saved passengers
users/{uid}/cmps      complaints
```

## Run locally

Download `index.html` and open it in any browser. That's all.

## Note

Schedules, fares, seats, platforms and train positions are simulated, as the hackathon brief allows. With Firebase configured, accounts and trips are stored in Firebase. Without it they are stored in the browser (localStorage).
