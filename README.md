# Hustla

**A location-based web marketplace that connects people who need work done with skilled workers nearby, across Nigeria.**

| | |
|---|---|
| **Sector** | Informal labour and home services (marketplace technology) |
| **Platform** | Mobile-first web app, installable as a PWA |
| **Current stage** | Landing page with waitlist form built; product in planning |
| **Team size** | 20 |

---

## 1. Project overview and objectives

In Nigeria, hiring an electrician, plumber, tailor or mechanic usually depends on word of mouth. Customers struggle to find someone they can trust, and good workers struggle to get steady jobs outside their own circle. Hustla lets a customer find a nearby worker, check who they are, book them, pay and rate the job.

### Objectives

1. Let a customer find and contact a suitable nearby worker in under 5 minutes.
2. Show only workers whose identity has been checked as "Verified".
3. Give every worker a portable record of completed jobs and ratings.
4. Pilot in one area with at least 50 verified workers and 100 completed jobs. The 16-week build ends at pilot launch, and these targets are measured in the 8 weeks after it.

---

## 2. Problems and possible solutions

### Problem 1: People cannot get a skilled worker quickly when something breaks

**Need:** A household with a burst pipe or an electrical fault needs a competent person nearby, today. Asking neighbours is slow and may produce nobody available.

**Product name:** Hustla Find

| Option | Solution |
|---|---|
| A | Location-based search: workers listed by skill, distance and availability |
| B | Job board: customer posts a job and waits for bids |
| C | Call centre or WhatsApp line where an agent matches manually |

### Problem 2: Customers need to know who they are letting into their home or shop

**Need:** A customer is exposed to theft, poor work and disappearing with deposits when the worker is a stranger with no checkable identity or history.

**Product name:** Hustla Verify

| Option | Solution |
|---|---|
| A | Identity check, plus ratings tied to completed bookings |
| B | Guarantor-based vetting with physical visits |
| C | Open reviews that anyone can post |

### Problem 3: Skilled workers need steady jobs and proof of their reliability

**Need:** A worker's income depends on who already knows them. Years of good work leave no record that a new customer can see.

**Product name:** Hustla Profile

| Option | Solution |
|---|---|
| A | Digital work profile built automatically from completed jobs, with photos and ratings |
| B | Paid advertising listings for workers |
| C | Skills certification through partner training centres |

---

## 3. Selected solutions

| Problem | Selected | Why | Why not the others |
|---|---|---|---|
| 1. Finding a worker | **A: Location-based search** | Fastest route to a nearby, available person | Bidding adds waiting. Manual matching does not scale |
| 2. Trust | **A: ID check and booking-linked ratings** | Affordable, works remotely, and ratings are harder to fake | Physical guarantor visits are costly and slow. Open reviews are easy to abuse |
| 3. Steady work | **A: Automatic work profile** | Costs the worker nothing upfront and improves with each job | Ads favour those who can pay. Certification needs partners we do not yet have |

The three selected solutions are parts of one platform: **search → verify → book → rate → profile grows**.

---

## 4. Target users and who pays

| User | Description | Pays? |
|---|---|---|
| **Customers** | Households, students, tenants and small businesses | Pay the worker for the job |
| **Skilled workers** | Artisans and technicians with a phone and a trade | Free to join. A commission is taken from paid jobs |
| **Admin** | Hustla team handling verification and disputes | No |

**Revenue model (proposed, to be tested in the pilot):** a 10% commission on jobs paid through the platform. Optional featured listings may come later.

---

## 5. Core features

| Feature | How it works |
|---|---|
| **Sign up and login** | Phone number with a one-time code (OTP). The user chooses Customer or Worker |
| **Worker onboarding** | Worker adds trade, service area, rate, photos of past work and an ID for verification |
| **Verification** | ID is checked through a licensed verification provider, then an admin approves the badge |
| **Nearby search** | Customer picks a trade and shares a location or types an area. Results are sorted by distance, rating and availability |
| **Booking** | Customer describes the job and proposes a time. Worker accepts, declines or suggests a price |
| **Payment** | Customer pays through Paystack on completion. The commission is split off automatically |
| **Ratings and reviews** | Only the two people in a completed booking can rate each other |
| **Disputes and reports** | Either side can report a problem. Admin reviews and can suspend accounts |

**Booking states:** `requested → accepted → in progress → completed → paid → rated` (or `declined`, `cancelled`, `disputed`)

**Not in version 1:** in-app chat, native mobile apps, live worker tracking, and holding customer money in escrow.

---

## 6. Tech stack and architecture

| Layer | Choice | Reason |
|---|---|---|
| Frontend and backend | Next.js with TypeScript | One codebase for pages and API |
| Styling | Tailwind CSS, neobrutalist design | Fast to build, consistent with the Hustla brand |
| Database | PostgreSQL with PostGIS (via Supabase) | Handles "workers near me" queries |
| Auth and file storage | Supabase | Less infrastructure to maintain |
| Maps | Leaflet with OpenStreetMap | Low cost. Tile usage limits apply |
| SMS / OTP | Termii | Built for Nigerian phone numbers |
| Payments | Paystack | Local cards and transfers, split payments |
| Hosting | Vercel | Simple deployment from GitHub |

---

## 7. Framework diagram and wireframes

### System architecture

```mermaid
flowchart TD
    C[Customer browser] --> W[Next.js web app]
    S[Worker browser] --> W
    A[Admin browser] --> W
    W --> API[Next.js API routes]
    API --> AUTH[Supabase Auth]
    API --> DB[(PostgreSQL + PostGIS)]
    API --> FILES[Supabase Storage]
    API --> PAY[Paystack]
    API --> SMS[Termii SMS]
    API --> ID[ID verification provider]
    W --> MAP[OpenStreetMap tiles]
    PAY -- webhook --> API
```

### User flow

```mermaid
flowchart LR
    A[Search by trade and area] --> B[View worker profile]
    B --> C[Send booking request]
    C --> D{Worker accepts?}
    D -- No --> A
    D -- Yes --> E[Job done]
    E --> F[Pay]
    F --> G[Both rate]
    G --> H[Worker profile updated]
```

### Main screens

**Home / Search**
```
+----------------------------------+
| HUSTLA                   [Login] |
|----------------------------------|
|  Who do you need?                |
|  [ Trade ...................  ]  |
|  [ Your area ......] [Use GPS]   |
|  [        FIND WORKERS        ]  |
|----------------------------------|
| Plumber  Electrician  Tailor ... |
+----------------------------------+
```

**Search results**
```
+----------------------------------+
| < Plumbers near you     [Map]    |
|----------------------------------|
| [photo] Name      Verified       |
|         4.8 (23 jobs)  1.2 km    |
|         From N5,000     [View]   |
|----------------------------------|
| [photo] Name      Verified       |
|         4.6 (11 jobs)  2.0 km    |
|         From N4,000     [View]   |
+----------------------------------+
```

**Worker profile**
```
+----------------------------------+
| < Back                           |
| [photo]  Name, Trade   Verified  |
| Rating | Jobs done | Area        |
| About ...........................|
| Past work: [img] [img] [img]     |
| Reviews .........................|
| [          BOOK NOW            ] |
+----------------------------------+
```

**Booking**
```
+----------------------------------+
| Book: Name                       |
| Describe the job [.............] |
| Address          [.............] |
| Date [......]  Time [......]     |
| [        SEND REQUEST          ] |
+----------------------------------+
```

**Worker dashboard**
```
+----------------------------------+
| My jobs        Available [ON]    |
|----------------------------------|
| New request: Leaking tap, 2 km   |
|        [Accept]   [Decline]      |
|----------------------------------|
| This month: jobs | earnings      |
+----------------------------------+
```

---

## 8. Development phases and timeline

16 weeks, starting 4 January 2027.

| Phase | Weeks | Dates | Work | Milestone |
|---|---|---|---|---|
| 1. Research and design | 1–2 | 4–17 Jan | Interview 20 workers and 20 customers, finalise screens and database design | **M1:** Designs approved |
| 2. Accounts and profiles | 3–5 | 18 Jan – 7 Feb | Auth, worker onboarding, admin approval | **M2:** A worker can register and be verified |
| 3. Search and booking | 6–9 | 8 Feb – 7 Mar | Location search, profiles, booking states, SMS alerts | **M3:** Full booking without payment |
| 4. Payments and ratings | 10–12 | 8–28 Mar | Paystack, reviews, disputes | **M4:** Paid and rated job in test mode |
| 5. Testing and security | 13–14 | 29 Mar – 11 Apr | Usability, bug fixing, access rules, privacy notice | **M5:** No critical bugs open |
| 6. Pilot launch | 15–16 | 12–25 Apr | Onboard workers in one area, go live | **M6:** Pilot live |

### Progress tracker

- [] Landing page with waitlist form
- [ ] M1: Designs approved
- [ ] M2: Worker registration and verification
- [ ] M3: Booking flow
- [ ] M4: Payments and ratings
- [ ] M5: Testing complete
- [ ] M6: Pilot live

---



---

## 9. Risks, limitations and data privacy

### Risks

| Risk | Mitigation |
|---|---|
| Too few workers or customers at launch | Start with one area and a few high-demand trades |
| Fake profiles or unsafe workers | ID checks, admin approval, reports and suspension |
| Users pay outside the platform to avoid commission | Keep commission low. Only on-platform jobs build ratings and get dispute support |
| Poor work or disputes | Clear job description, agreed price before work, dispute process |
| Weak network or low-end phones | Light pages, compressed images, SMS alerts |
| Payment or webhook failure | Verify every transaction on the server and log it |
| Third-party costs (SMS, ID checks) | Set usage limits and monitor monthly |

### Limitations

- Verification confirms identity. It does not guarantee skill or behaviour.
- Version 1 is web only and needs an internet connection.
- Search accuracy depends on users giving a correct location.
- The pilot covers one area, so results may not apply nationwide.

### Data privacy

Hustla is designed to comply with the **Nigeria Data Protection Act (NDPA) 2023** and the Commission's **General Application and Implementation Directive (GAID) 2025**.

- **Consent and notice:** users see a plain-language privacy policy before signing up.
- **Data minimisation:** collect only what a booking or verification needs. We store the verification result, not the raw ID number.
- **Location:** used only for search and bookings, never tracked in the background. Exact addresses are shared only after a worker accepts.
- **Security:** HTTPS, encrypted storage, row-level access rules, and admin access limited to those who need it.
- **Payments:** card details are handled by Paystack and never stored by Hustla.
- **User rights:** users can view, correct or delete their data.
- **Retention:** ID documents are deleted once verification is complete.
- **Breaches:** incidents are recorded and reported as the law requires.
- **Before launch:** confirm whether Hustla must register with the Nigeria Data Protection Commission and appoint a Data Protection Officer.
