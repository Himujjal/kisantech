# KisanTech

> Smart milk collection for Africa's dairy future. Free. Open source.

KisanTech is a free and open-source mobile + web platform that digitizes milk collection at rural dairy centers. Vendors record every farmer's delivery—volume, fat content, quality—on a phone that works offline, in bright sun, or pouring rain. Center managers see the full picture on a web dashboard. Farmers get fair, transparent payments based on real data.

The software is **100% free**. No licensing fees, no per-farmer charges, no hidden costs. Self-host it, customize it, own your data.

---

## Why KisanTech?

Dairy collection in Africa still runs on paper notebooks—pages get lost, fat premiums are miscalculated, and farmers wait weeks for disputes to settle. KisanTech replaces the notebook with a mobile app designed for the conditions of rural Africa:

- **Offline-first.** Record entries in valleys with zero signal. Data syncs automatically when the network returns.
- **5-second entries.** Large touch targets, numeric keypad, quick-volume chips. No typing, no errors.
- **Instant pricing.** Enter volume and fat percentage. The rate card applies automatically.
- **Daily closing.** Lock the shift, confirm totals, sync to the admin dashboard in one tap.
- **Free & open source.** Own your data. Self-host on your own infra. Customize the rate logic. Contribute back. No vendor lock-in, ever.

---

## Screenshots

<!-- TODO: Add app screenshots here -->

---

## Features

### Mobile App (React Native / Expo)

- **Phone + PIN login** with offline authentication
- **Home dashboard** — today's liters, farmer count, total payout, leaderboard, hourly chart
- **Collection entry flow** — select farmer, enter volume (numeric keypad + quick chips), fat/SNF %, quality flag, sample tracking
- **Duplicate detection** — warns if same farmer was entered within 5 minutes
- **Farmer management** — search, browse, add new farmers, view profiles with 30-day trends
- **Today's summary** — entries grouped by shift, per-entry detail, edit and soft-delete
- **Daily closing** — lock a shift with verified totals
- **Sync engine** — exponential backoff, conflict resolution (server-wins), offline queue with retry
- **Receipt sharing** — share entry details via WhatsApp, SMS, or Bluetooth thermal printer

### Admin Dashboard (Web)

- Multi-center overview with KPIs
- Filterable entry list
- Farmer approval workflow
- Reports (daily/weekly/monthly) with CSV/PDF export
- Rate card management per center
- User management (add vendors, reset PINs)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile Framework | React Native (Expo) |
| State Management | Legend-State (reactive, with sync/persist) |
| Local Database | expo-sqlite |
| Sync Engine | Legend-State syncedCrud |
| Backend | Node.js |
| Server Database | PostgreSQL |
| Auth | Phone + PIN |
| Admin Dashboard | Web (React) |

---

## Project Structure

```
kisantech/
├── apps/
│   ├── mobile/          # React Native / Expo app
│   ├── server/          # Node.js API server
│   └── admin/           # Web admin dashboard
├── packages/
│   ├── shared/          # Shared types, constants, validation schemas
│   └── ui/              # Shared UI components
├── assets/
│   ├── docs/            # Detailed design spec
│   └── logo/            # Brand assets
└── public/              # Web assets
```

---

## Getting Started

### Prerequisites

- Node.js >= 18
- pnpm (or npm/yarn)
- Expo CLI
- PostgreSQL (for the server)

**No license key required. No registration. Just clone and run.**

### Setup

```bash
# Clone the repo
git clone https://github.com/yourorg/kisantech.git
cd kisantech

# Install dependencies
pnpm install

# Start the mobile app
cd apps/mobile
pnpm expo start

# Start the server (in another terminal)
cd apps/server
pnpm dev

# Start the admin dashboard
cd apps/admin
pnpm dev
```

### Environment Variables

Copy the example env files:

```bash
cp apps/server/.env.example apps/server/.env
cp apps/mobile/.env.example apps/mobile/.env
```

See each app's `.env.example` for required variables.

---

## Design Philosophy

KisanTech is built for **large thumbs, bright sunlight, and low connectivity**.

- **4px grid** — consistent spacing everywhere
- **56px touch targets** — easy to tap with gloved or wet hands
- **System fonts** — San Francisco on iOS, Roboto on Android (fastest render path)
- **Minimal shadows** — flat design that loads instantly
- **Accessible** — WCAG AA contrast, supports system font scaling

The visual identity combines a stylized milk drop with an upward-trending graph line—the product (milk) shaped by data. Green signals growth and agriculture; cream accents tie back to dairy.

---

## API

The API follows REST conventions with a standard response envelope:

```json
{
  "success": true,
  "data": { },
  "error": null,
  "meta": {
    "server_time": "2026-06-11T08:30:00Z",
    "api_version": "1.0.0"
  }
}
```

Key endpoints:

| Endpoint | Purpose |
|----------|---------|
| `POST /auth/login` | Phone + PIN login |
| `GET /farmers` | List farmers (incremental sync) |
| `POST /entries` | Create collection entry |
| `POST /entries/batch` | Batch create entries |
| `POST /sync/push` | Push pending offline entries |
| `POST /sync/pull` | Pull server changes |
| `POST /summaries` | Submit daily summary |

See [assets/docs/SPEC.md](./assets/docs/SPEC.md#8-api-specification) for the full API spec.

---

## Data Model

The core entities: **centers** → **farmers** → **entries** (collection records).

Each entry captures:
- Farmer, shift (morning/evening), volume in liters
- Fat %, SNF %, quality flag
- Calculated price (volume × rate from rate card)
- GPS coordinates, sample tracking
- Sync status (pending / synced / failed)

Entries are **immutable after submission** and **soft-deleted** with a reason code. The full schema is documented in [assets/docs/SPEC.md](./assets/docs/SPEC.md#3-data-models).

---

## Offline & Sync

| Trigger | Behavior |
|---------|----------|
| Entry submitted | Immediate sync attempt (if online) |
| Network restored | Auto-sync pending items |
| Pull-to-refresh | Manual sync on any list screen |
| Daily close | Force full sync |

**Retry strategy:** Exponential backoff (1s → 2s → 4s → … → 64s max), retrying every 64s for up to 24 hours.

**Conflict resolution:** Server-wins when `updated_at` is newer. Local-only entries are the source of truth until their first sync.

---

## Roadmap

| Phase | Focus | Timeline |
|-------|-------|----------|
| 1 | Milk procurement — collection, summaries, receipts | MVP |
| 2 | Financial inclusion — loan access via delivery history | Months 6–12 |
| 3 | Supply chain — volume prediction, quality sensors | Months 12–18 |
| 4 | Farmer marketplace — feed, vaccines, AI heat detection | Months 18–24 |

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

- **Report bugs** — open a GitHub issue
- **Suggest features** — start a discussion
- **Submit PRs** — fork, branch, commit, push

Code conventions:
- TypeScript everywhere
- Flux architecture with Legend-State
- Feature-based folder structure in each app
- Shared types in `packages/shared`

---

## License

This project is licensed under the MIT License — see [LICENSE](./LICENSE) for details.

---

## Built For

- **Collection center owners** — eliminate paper loss, build farmer trust
- **Vendors (field staff)** — fast, reliable, works in harsh conditions
- **Dairy cooperatives & processors** — traceable quality data, volume forecasts
- **Farmers** — fair pay, verifiable delivery history for credit access
