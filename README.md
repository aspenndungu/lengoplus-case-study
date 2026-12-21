# Lengoplus: a checked property marketplace for Kenya

**A property marketplace where every listing is checked by staff before it goes live, and buyers enquire on WhatsApp without creating an account.**

Built for a Kenyan property company and delivered in November 2026 by [Leon Ndungu](https://github.com/aspenndungu) ([Rainlight AI](https://www.rainlightai.com)).

![Lengoplus home page](screenshots/01-home.jpg)

## Try the demo

Both demos run on sample listings and sample people. Sign-in is simulated: "Continue with Google" opens a page where you pick the **staff dashboard** or the **partner workspace**. Nothing you do is saved, and WhatsApp buttons don't send anything.

| Design | Link |
|---|---|
| **Refined** (final, minimal) | [lengoplus-demo.vercel.app](https://lengoplus-demo.vercel.app) |
| **Classic** (earlier, bold and dark) | [lengoplus-classic.vercel.app](https://lengoplus-classic.vercel.app) |

---

| | |
|---|---|
| **Role** | Product design, architecture, build and QA |
| **Stack** | Next.js 15 · React 19 · Tailwind CSS 4 · Supabase (Postgres, Auth, Storage) · Docker · Nginx |
| **Size** | 68 pages · 60 API routes · 134 database migrations · 84 test scripts |
| **Users** | Buyers and renters, agents, agencies, owners and developers, staff reviewers, admins |
| **Status** | Delivered Nov 2026. The production site is offline; the demos below run on sample data. Source code is private. |

---

## The problem

Kenyan property sites are full of fake, duplicate and long-gone listings, and buyers are often asked for "viewing fees" before they see anything. The client wanted the opposite: a marketplace people can trust because **nothing goes public until a person has checked it**, and listings that go quiet are taken down automatically.

## What we built

### 1. A public site buyers can use without an account

Browse by buy, rent, land and commercial, filter by area, type, bedrooms and budget, and save favourites without signing up. Every listing page leads to one action: **Enquire on WhatsApp**. Exact addresses never appear in public; the map only shows a rough location.

![Search results](screenshots/02-search.jpg)

![Listing page](screenshots/03-listing.jpg)

### 2. A workspace for agents, agencies and owners

Partners apply, get approved, then list property in a five-step wizard: basics and price, location, photos and documents, public display, review and submit. A live preview shows how the card will look. Enquiries come in as leads, and **the buyer's phone number stays hidden until the partner accepts the lead**.

![Choose your account type](screenshots/04-signup.jpg)

![Partner workspace](screenshots/05-partner-today.jpg)

![Listing wizard](screenshots/06-listing-wizard.jpg)

### 3. A staff back office built around one review queue

Staff start each day on **Today**: what's waiting, what's overdue, and which listings need confirming. The **review queue** puts every new agent, owner, listing and profile change in one list. Each item has a checklist (phone checked, call made, ID reviewed, EARB registration checked) that must be complete before **Approve** unlocks.

![Admin Today](screenshots/07-admin-today.jpg)

![Review queue](screenshots/08-review-queue.jpg)

Every table shares the same pattern: summary numbers, tabs, search, filters, a record panel and export. Light and dark themes are both supported.

![All properties, dark theme](screenshots/09-all-properties-dark.jpg)

### 4. Everything works on a phone

Each feature on desktop is available on tablet and phone too, including staff review. Layouts were checked at 390, 768, 1366, 1920 and 2560 px.

<p>
  <img src="screenshots/phone-1-browse.jpg" width="250" alt="Browsing on a phone">
  <img src="screenshots/phone-2-listing.jpg" width="250" alt="Listing on a phone">
  <img src="screenshots/phone-3-lead.jpg" width="250" alt="A new lead on a phone">
</p>

---

## Trust and safety

- **Every listing reviewed by a person**, with a checklist that must be complete before approval.
- **Listings expire unless confirmed every 14 days**, so stale stock disappears on its own.
- **Contact privacy:** buyers' numbers are shown to partners only after they accept the lead. Exact addresses are kept for staff and never published.
- **Roles:** owner, admin, reviewer and technical staff, each with only the access it needs. Staff join by invitation, and the owner accounts are protected.
- **Two-step sign-in is required for admin access**, with Google sign-in or email and password for partners.
- **Row-level security on every table** in Postgres, with private storage buckets and signed photo links.
- **Audit trails that can't be rewritten:** approvals, review decisions, consent, terms acceptance and admin actions are append-only, enforced by database triggers.
- **Legal flows:** privacy policy, terms, cookie consent, data requests and re-acceptance when the terms change.

## Engineering notes

- **Database-first.** Business rules live in Postgres functions and policies, not just the UI. The 134 versioned migrations each have a backup and rollback note.
- **Safe deploys.** One command builds a new Docker image, switches traffic, and rolls back automatically if the home page fails its health check.
- **Backups that were actually tested.** The nightly backup was restored into a fresh database and matched production row for row.
- **A spacing system with its own audit.** A design spec defines the spacing scale, and an automated check measures padding on every page at five screen widths, so no page ships cramped.
- **Motion that stays out of the way.** Pages and cards ease in, workspace pages show loading skeletons, and all animation switches off when the user prefers reduced motion.
- **Test data kept apart.** Test accounts can never message real people, and the demo uses clearly labelled sample listings.

## How it was built

A small AI-assisted team led by one engineer: design and review gates (A to D) with written specs, an implementation agent working against those specs, a separate testing agent, and every database migration approved by a person before it ran.

---

*The listings, people and photos in these screenshots are sample data. The client's business name and contact details are left out.*
