# KisanTech — Technical Specification & App Design Document

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Design System](#2-design-system)
3. [Data Models](#3-data-models)
4. [Screen Designs](#4-screen-designs)
5. [Navigation Map](#5-navigation-map)
6. [Offline & Sync Strategy](#6-offline--sync-strategy)
7. [Validation & Error Prevention](#7-validation--error-prevention)
8. [API Specification](#8-api-specification)
9. [MVP Sprint Breakdown](#9-mvp-sprint-breakdown)
10. [Security & Session](#10-security--session)

---

## 1. Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     MOBILE APP (React Native / Expo)         │
│  ┌──────────┐  ┌───────────┐  ┌────────────┐  ┌──────────┐ │
│  │ Auth     │  │ Collection│  │ Summary    │  │ Farmers  │ │
│  │ Screens  │  │ Screens   │  │ Screens    │  │ Screens  │ │
│  └────┬─────┘  └─────┬─────┘  └─────┬──────┘  └────┬─────┘ │
│       │              │              │              │        │
│  ┌────┴──────────────┴──────────────┴──────────────┴────┐   │
│  │              FLUX STATE LAYER (Legend-State)          │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐ │   │
│  │  │authStore │ │farmersSt │ │entriesSt │ │syncStore│ │   │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬────┘ │   │
│  └───────┼────────────┼────────────┼────────────┼──────┘   │
│          │            │            │            │          │
│  ┌───────┴────────────┴────────────┴────────────┴──────┐   │
│  │              PERSISTENCE LAYER                        │   │
│  │  ┌──────────────────┐  ┌──────────────────────────┐  │   │
│  │  │  SQLite (expo)   │  │  Legend-State Observable  │  │   │
│  │  │  Raw queries     │  │  Persist (KV + Tables)    │  │   │
│  │  └──────────────────┘  └──────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                   │
│  ┌───────────────────────┴───────────────────────────────┐  │
│  │              SYNC ENGINE (syncedCrud)                   │  │
│  │  Offline queue → Retry backoff → Conflict resolution   │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   BACKEND API (Node.js / Postgres)           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐  │
│  │ Auth     │ │ Farmers  │ │ Entries  │ │ Rates / Config│  │
│  │ Service  │ │ Service  │ │ Service  │ │ Service       │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                 ADMIN DASHBOARD (Web)                 │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Mobile Framework | React Native (Expo) | Cross-platform, large ecosystem, Hermes for fast cold start |
| State Management | Legend-State (Flux) | Fine-grained reactivity, built-in sync/persist, already in boilerplate |
| Local Database | expo-sqlite + ObservablePersistFlux | SQL for complex queries, KV for simple key-value, offline-first |
| Sync | Legend-State syncedCrud | Built-in retry, backoff, conflict resolution |
| Backend | Node.js (samanya boilerplate) | Shared types, monorepo-ready |
| Server Database | PostgreSQL | Relational data, strong consistency for financial records |
| Auth | Phone + PIN | Simple, SMS OTP optional (skip for MVP) |

### 1.3 Monorepo Structure (samanya boilerplate)

```
apps/
  mobile/          # React Native / Expo app
  server/          # Node.js API server
  admin/           # Web admin dashboard
packages/
  shared/          # Shared types, constants, validation schemas
  ui/              # Shared UI components (if admin uses React)
```

---

## 2. Design System

### 2.1 Brand Identity

**Mood:** Trustworthy. Modern. African. Simple. Tech-forward but warm. "The Stripe of African dairy."

**Visual DNA:** A stylized milk drop with an embedded upward-trending graph line — the milk drop is the product, the graph is the data/digitization signal.

### 2.2 Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--brand-50` | `#f0fdf4` | Card backgrounds, subtle highlights |
| `--brand-100` | `#dcfce7` | Selected states, badges |
| `--brand-200` | `#bbf7d0` | Progress bars, active indicators |
| `--brand-600` | `#16a34a` | **Primary actions**, headings, brand accents |
| `--brand-700` | `#15803d` | Pressed states, dark mode primary |
| `--brand-800` | `#166534` | Text on light brand backgrounds |
| `--brand-900` | `#14532d` | Very dark green (rare) |
| `--cream` | `#fef9ef` | Warm accent backgrounds (receipts, cards) |
| `--white` | `#ffffff` | Primary background |
| `--gray-50` | `#f9fafb` | Secondary background |
| `--gray-100` | `#f3f4f6` | Card borders, dividers |
| `--gray-200` | `#e5e7eb` | Input borders |
| `--gray-400` | `#9ca3af` | Placeholder text |
| `--gray-500` | `#6b7280` | Secondary text |
| `--gray-700` | `#374151` | Body text |
| `--gray-900` | `#111827` | Headings, primary text |
| `--error` | `#dc2626` | Validation errors, delete actions |
| `--error-bg` | `#fef2f2` | Error card backgrounds |
| `--warning` | `#d97706` | Warnings, pending states |
| `--warning-bg` | `#fffbeb` | Warning card backgrounds |
| `--sync` | `#2563eb` | Sync indicators, cloud icons |

### 2.3 Typography

- **Font Family:** System default (San Francisco on iOS, Roboto on Android) — maximizes rendering speed and native feel
- **Scale:**

| Level | Size | Weight | Usage |
|-------|------|--------|-------|
| `h1` | 28px | 800 | Screen titles |
| `h2` | 22px | 700 | Section headers |
| `h3` | 18px | 600 | Card titles |
| `body` | 16px | 400 | Primary content, input text |
| `body-sm` | 14px | 400 | Secondary info, labels |
| `caption` | 12px | 500 | Timestamps, meta, badges |
| `metric` | 36px | 800 | Dashboard numbers (liters, count) |
| `metric-sm` | 24px | 700 | Card-level numbers |
| `price` | 20px | 700 | Price displays, amounts |

### 2.4 Spacing & Layout

- **Base unit:** 4px grid
- **Screen padding:** 16px horizontal, 16px vertical
- **Card padding:** 16px all sides
- **Card gap:** 12px
- **Section gap:** 24px
- **Input height:** 56px (large touch target for gloved/wet hands)
- **Button height:** 56px primary, 48px secondary
- **Icon button:** 48×48px minimum touch area

### 2.5 Border Radius

| Element | Radius |
|---------|--------|
| Cards, modals | 16px |
| Buttons | 12px |
| Inputs | 12px |
| Badges, chips | 20px (fully rounded) |
| Avatars | 48px (circle) |

### 2.6 Shadows & Elevation

- **Minimal, flat design** — no heavy shadows
- Cards: `0 1px 3px rgba(0,0,0,0.08)` — subtle lift
- Modals: `0 4px 24px rgba(0,0,0,0.12)` — clear separation
- FAB (Floating Action Button): `0 2px 8px rgba(0,0,0,0.16)` — emphasis

### 2.7 Component Patterns

#### Buttons

```
Primary:   bg=brand-600, text=white, radius=12px, height=56px
Secondary: bg=brand-50, text=brand-700, border=brand-200, radius=12px, height=56px
Danger:    bg=error, text=white, radius=12px, height=56px
Ghost:     bg=transparent, text=brand-600, height=48px
Icon:      bg=brand-50, text=brand-600, 48x48px circle
```

#### Input Fields

```
Container: bg=white, border=gray-200, radius=12px, height=56px
Focused:   border=brand-600, borderWidth=2px
Error:     border=error, bg=error-bg
Label:     body-sm, gray-700, mb=4px
Hint:      caption, gray-400, mt=4px
ErrorText: caption, error, mt=4px
```

#### Cards

```
Container: bg=white, radius=16px, p=16px, border=gray-100
  shadow: 0 1px 3px rgba(0,0,0,0.08)
Accent:   bg=brand-50, border=brand-100
Warning:  bg=warning-bg, border=warning
Error:    bg=error-bg, border=error
```

#### List Items (Farmer, Entry)

```
Height: 64px minimum
Layout: [Avatar/Icon (48px)] — [Text content (flex)] — [Chevron/Action (24px)]
Divider: gray-100, 1px, full width at bottom
Pressed: bg=gray-50
```

#### Badges & Chips

```
Shift badge: bg=brand-100, text=brand-700, radius=20px, px=12px, py=4px
Status:      bg=warning-bg, text=warning (pending)
Status:      bg=brand-100, text=brand-700 (synced)
Status:      bg=error-bg, text=error (failed)
```

#### Numeric Keypad (Collection Entry)

```
Container: bg=white, radius=16px top
Keys: 72×56px, bg=gray-50, radius=8px, active=brand-100
Key text: 24px, 600, gray-900
Backspace: bg=gray-100
Submit: bg=brand-600, text=white, full-width, 56px
```

### 2.8 Iconography

- Use Lucide icons (consistent, clean, open-source)
- Icon size: 24px standard, 20px inline, 32px for empty states
- Color: gray-500 default, brand-600 for active/selected, gray-400 for disabled

### 2.9 Accessibility

- **Minimum touch target:** 48×48px (all interactive elements)
- **Contrast ratio:** 4.5:1 minimum for text (WCAG AA)
- **Haptic feedback:** On successful entry submission, sync complete, errors
- **Sound:** Optional short chime on entry submission (configurable)
- **Font scaling:** Respect system font size settings
- **High-contrast mode:** Support system accessibility settings

---

## 3. Data Models

### 3.1 SQLite Tables (Local / Mobile)

```sql
-- ============================================================
-- AUTH & USER
-- ============================================================

CREATE TABLE users (
  id          TEXT PRIMARY KEY,            -- UUID from server
  phone       TEXT NOT NULL UNIQUE,
  name        TEXT NOT NULL,
  role        TEXT NOT NULL CHECK(role IN ('vendor', 'center_manager')),
  center_id   TEXT NOT NULL,
  pin_hash    TEXT NOT NULL,               -- bcrypt hash of 4-6 digit PIN
  created_at  TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at  TEXT NOT NULL DEFAULT (datetime('now'))
);

-- ============================================================
-- FARMERS (synced from server, stored locally for offline access)
-- ============================================================

CREATE TABLE farmers (
  id              TEXT PRIMARY KEY,          -- UUID from server
  farmer_id       TEXT NOT NULL UNIQUE,      -- Human-readable ID (e.g., "F-001")
  name            TEXT NOT NULL,
  phone           TEXT,                      -- Optional
  rfid_tag        TEXT,                      -- RFID card number (future)
  default_fat     REAL,                      -- Default fat % if not measured
  default_snf     REAL,                      -- Default SNF % (optional)
  usual_volume_lo REAL,                      -- Typical low range (liters)
  usual_volume_hi REAL,                      -- Typical high range (liters)
  status          TEXT NOT NULL DEFAULT 'active' CHECK(status IN ('active','inactive','blocklisted')),
  center_id       TEXT NOT NULL,
  synced_at       TEXT NOT NULL DEFAULT (datetime('now')),
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

-- ============================================================
-- COLLECTION ENTRIES (core data, created offline, synced up)
-- ============================================================

CREATE TABLE entries (
  id              TEXT PRIMARY KEY,          -- UUID generated locally
  farmer_id       TEXT NOT NULL REFERENCES farmers(id),
  center_id       TEXT NOT NULL,
  vendor_id       TEXT NOT NULL,             -- user who recorded
  shift           TEXT NOT NULL CHECK(shift IN ('morning', 'evening')),
  volume_liters   REAL NOT NULL,             -- Milk volume in liters
  fat_pct         REAL,                      -- Fat percentage (2.0-8.0)
  snf_pct         REAL,                      -- SNF percentage (optional)
  price_per_liter REAL,                      -- Calculated price per liter
  total_price     REAL,                      -- volume * price_per_liter
  quality_flag    TEXT DEFAULT 'normal' CHECK(quality_flag IN ('normal','clotting','watery','sour','other')),
  sample_taken    INTEGER NOT NULL DEFAULT 0,-- Boolean 0/1
  notes           TEXT,                      -- Free-text notes
  gps_lat         REAL,                      -- GPS coordinates
  gps_lng         REAL,
  sync_status     TEXT NOT NULL DEFAULT 'pending' CHECK(sync_status IN ('pending','syncing','synced','failed','conflict')),
  sync_attempts   INTEGER NOT NULL DEFAULT 0,
  server_id       TEXT,                      -- ID assigned by server after sync
  recorded_at     TEXT NOT NULL,             -- Actual collection timestamp
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_entries_farmer ON entries(farmer_id);
CREATE INDEX idx_entries_shift ON entries(shift);
CREATE INDEX idx_entries_sync ON entries(sync_status);
CREATE INDEX idx_entries_date ON entries(recorded_at);
CREATE INDEX idx_entries_farmer_shift_time ON entries(farmer_id, shift, recorded_at); -- For duplicate detection

-- ============================================================
-- PRICE / RATE CONFIG (synced from server)
-- ============================================================

CREATE TABLE rate_config (
  id            TEXT PRIMARY KEY DEFAULT 'current',
  config_json   TEXT NOT NULL,             -- Full rate card as JSON
  version       INTEGER NOT NULL DEFAULT 1,
  synced_at     TEXT NOT NULL DEFAULT (datetime('now')),
  effective_from TEXT NOT NULL
);

-- ============================================================
-- SYNC QUEUE (tracks pending operations)
-- ============================================================

CREATE TABLE sync_queue (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  operation     TEXT NOT NULL CHECK(operation IN ('create','update','delete')),
  entity_type   TEXT NOT NULL,             -- 'entry', 'farmer'
  entity_id     TEXT NOT NULL,
  payload       TEXT NOT NULL,             -- JSON blob of the full record
  created_at    TEXT NOT NULL DEFAULT (datetime('now')),
  retry_count   INTEGER NOT NULL DEFAULT 0,
  last_error    TEXT
);

-- ============================================================
-- DAILY SUMMARY (computed locally, synced on closing)
-- ============================================================

CREATE TABLE daily_summaries (
  id              TEXT PRIMARY KEY,
  center_id       TEXT NOT NULL,
  date            TEXT NOT NULL,             -- YYYY-MM-DD
  shift           TEXT NOT NULL,
  total_farmers   INTEGER NOT NULL,
  total_liters    REAL NOT NULL,
  avg_fat         REAL,
  total_amount    REAL NOT NULL,
  is_closed       INTEGER NOT NULL DEFAULT 0,
  closed_by       TEXT,
  closed_at       TEXT,
  sync_status     TEXT NOT NULL DEFAULT 'pending',
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  UNIQUE(center_id, date, shift)
);

-- ============================================================
-- APP METADATA (KV store via Legend-State persist)
-- ============================================================

-- Stored as key-value pairs in ObservablePersistFlux
-- Keys:
--   'auth'             -> { tokens, user }
--   'last_sync'        -> ISO timestamp
--   'app_version'      -> string
--   'settings'         -> { auto_logout_minutes, sound_enabled, haptic_enabled, ... }
```

### 3.2 PostgreSQL Tables (Server)

```sql
-- Mirror of mobile tables plus admin-specific additions

CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE centers (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name        TEXT NOT NULL,
  location    TEXT,
  gps_lat     DOUBLE PRECISION,
  gps_lng     DOUBLE PRECISION,
  status      TEXT NOT NULL DEFAULT 'active',
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE users (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  phone       TEXT NOT NULL UNIQUE,
  name        TEXT NOT NULL,
  role        TEXT NOT NULL CHECK(role IN ('vendor', 'center_manager', 'admin')),
  center_id   UUID REFERENCES centers(id),
  pin_hash    TEXT NOT NULL,
  status      TEXT NOT NULL DEFAULT 'active',
  last_login  TIMESTAMPTZ,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE farmers (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  farmer_id       TEXT NOT NULL UNIQUE,
  name            TEXT NOT NULL,
  phone           TEXT,
  rfid_tag        TEXT UNIQUE,
  default_fat     DOUBLE PRECISION,
  default_snf     DOUBLE PRECISION,
  usual_volume_lo DOUBLE PRECISION,
  usual_volume_hi DOUBLE PRECISION,
  status          TEXT NOT NULL DEFAULT 'active' CHECK(status IN ('active','inactive','blocklisted')),
  center_id       UUID NOT NULL REFERENCES centers(id),
  approval_status TEXT NOT NULL DEFAULT 'approved' CHECK(approval_status IN ('pending','approved','rejected')),
  created_by      UUID REFERENCES users(id),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE entries (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  client_id       UUID NOT NULL,             -- Original client-generated UUID
  farmer_id       UUID NOT NULL REFERENCES farmers(id),
  center_id       UUID NOT NULL REFERENCES centers(id),
  vendor_id       UUID NOT NULL REFERENCES users(id),
  shift           TEXT NOT NULL CHECK(shift IN ('morning', 'evening')),
  volume_liters   DOUBLE PRECISION NOT NULL,
  fat_pct         DOUBLE PRECISION,
  snf_pct         DOUBLE PRECISION,
  price_per_liter DOUBLE PRECISION,
  total_price     DOUBLE PRECISION,
  quality_flag    TEXT DEFAULT 'normal',
  sample_taken    BOOLEAN NOT NULL DEFAULT FALSE,
  notes           TEXT,
  gps_lat         DOUBLE PRECISION,
  gps_lng         DOUBLE PRECISION,
  is_deleted      BOOLEAN NOT NULL DEFAULT FALSE,
  delete_reason   TEXT,
  deleted_by      UUID REFERENCES users(id),
  recorded_at     TIMESTAMPTZ NOT NULL,
  synced_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(client_id)                        -- De-duplicate by client ID
);

CREATE TABLE rate_configs (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  center_id       UUID REFERENCES centers(id), -- NULL = global default
  config_json     JSONB NOT NULL,
  version         INTEGER NOT NULL,
  effective_from  TIMESTAMPTZ NOT NULL,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE daily_summaries (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  center_id       UUID NOT NULL REFERENCES centers(id),
  date            DATE NOT NULL,
  shift           TEXT NOT NULL,
  total_farmers   INTEGER NOT NULL,
  total_liters    DOUBLE PRECISION NOT NULL,
  avg_fat         DOUBLE PRECISION,
  total_amount    DOUBLE PRECISION NOT NULL,
  is_closed       BOOLEAN NOT NULL DEFAULT FALSE,
  closed_by       UUID REFERENCES users(id),
  closed_at       TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(center_id, date, shift)
);

-- Audit trail for deleted entries
CREATE TABLE audit_log (
  id            UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  action        TEXT NOT NULL,
  entity_type   TEXT NOT NULL,
  entity_id     UUID NOT NULL,
  user_id       UUID NOT NULL REFERENCES users(id),
  reason        TEXT,
  old_data      JSONB,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes for common queries
CREATE INDEX idx_entries_center_date ON entries(center_id, recorded_at);
CREATE INDEX idx_entries_farmer_date ON entries(farmer_id, recorded_at);
CREATE INDEX idx_entries_shift_date ON entries(center_id, shift, recorded_at);
CREATE INDEX idx_entries_synced ON entries(synced_at);
CREATE INDEX idx_farmers_center ON farmers(center_id);
CREATE INDEX idx_daily_summaries_date ON daily_summaries(center_id, date);
```

### 3.3 Rate Card Structure (JSON)

```json
{
  "version": 1,
  "effective_from": "2026-06-01T00:00:00Z",
  "base_rate": 45.00,
  "fat_slabs": [
    { "min": 0.0, "max": 2.9, "premium": 0.0, "label": "Below Standard" },
    { "min": 3.0, "max": 3.4, "premium": 2.0, "label": "Standard" },
    { "min": 3.5, "max": 3.9, "premium": 4.0, "label": "Good" },
    { "min": 4.0, "max": 4.9, "premium": 6.0, "label": "Premium" },
    { "min": 5.0, "max": 8.0, "premium": 8.0, "label": "Super Premium" }
  ],
  "snf_slabs": [
    { "min": 0.0, "max": 7.9, "premium": 0.0 },
    { "min": 8.0, "max": 8.4, "premium": 1.0 },
    { "min": 8.5, "max": 9.0, "premium": 2.0 }
  ],
  "currency": "KES",
  "unit": "liter"
}
```

### 3.4 Price Calculation Logic

```
price_per_liter = base_rate + fat_premium + snf_premium
total_price     = volume_liters × price_per_liter

Where:
  fat_premium = lookup fat_slabs by fat_pct → return matching slab.premium
  snf_premium = lookup snf_slabs by snf_pct → return matching slab.premium
  If fat_pct is NULL → use farmer.default_fat
  If snf_pct is NULL → snf_premium = 0
```

---

## 4. Screen Designs

### Overview Map

```
App Launch
  │
  ├─► [4.1] Login Screen
  │       │
  │       ▼
  ├─► [4.2] Home / Dashboard Screen
  │       │
  │       ├─► [4.3] Collection Entry Screen (Main Flow)
  │       │       │
  │       │       ├─► [4.3a] Farmer Selection (Bottom Sheet / Search)
  │       │       ├─► [4.3b] Numeric Keypad (Volume Entry)
  │       │       ├─► [4.3c] Fat % / SNF % Entry
  │       │       ├─► [4.3d] Quality Flag Selection
  │       │       └─► [4.3e] Entry Confirmation / Receipt Preview
  │       │
  │       ├─► [4.4] Today's Summary Screen
  │       │       │
  │       │       ├─► [4.4a] Entry Detail / Edit Screen
  │       │       └─► [4.4b] Daily Closing Screen
  │       │
  │       ├─► [4.5] Farmer List Screen
  │       │       │
  │       │       ├─► [4.5a] Farmer Profile Screen
  │       │       └─► [4.5b] Add New Farmer Screen
  │       │
  │       ├─► [4.6] Sync Status Screen
  │       │
  │       └─► [4.7] Settings Screen
```

---

### 4.1 Login Screen

**Purpose:** Authenticate vendor/manager to their center.

**Layout:**
```
┌────────────────────────────────────┐
│                                    │
│         [KisanTech Logo]           │
│          (milk drop icon)          │
│                                    │
│    Smart Milk Collection           │
│    for Africa's Dairy Future       │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  📱 Phone Number             │  │
│  │  +254 712 345 678            │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  🔒 PIN                      │  │
│  │  • • • •                     │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │       Sign In                │  │
│  └──────────────────────────────┘  │
│                                    │
│      Forgot PIN? Contact admin     │
│                                    │
└────────────────────────────────────┘
```

**States:**
| State | Behavior |
|-------|----------|
| **Initial** | Phone pre-filled if remembered, PIN empty |
| **Loading** | Button shows spinner, fields disabled |
| **Error — Invalid** | Red banner "Invalid phone or PIN", shake animation |
| **Error — Network** | "Cannot reach server. Check connection." with retry button |
| **Error — Account disabled** | "Your account has been deactivated. Contact your center manager." |
| **Offline login** | Verify against local PIN hash + cached user data. Banner: "Offline mode — data will sync when connected." |
| **Biometric** | If device supports, show fingerprint/face icon as alternative after first successful login |

**Business Rules:**
- Phone number format: `+254XXXXXXXXX` (Kenya), auto-format as user types
- PIN: 4–6 digits, masked input
- Auto-logout after configurable idle time (default 15 min)
- Remember phone number locally (not PIN)
- Max 5 failed attempts → lock for 5 minutes (local enforcement)

**Edge Cases:**
- App reinstalled: user must re-login, all local data lost (warn before reinstall in docs)
- First login on new device: server sends full farmer list + rate config
- Multiple centers per user (center manager): prompt center selection after login

---

### 4.2 Home / Dashboard Screen

**Purpose:** At-a-glance view of today's collection status. Launch pad to core tasks.

**Layout:**
```
┌────────────────────────────────────┐
│  ☰ Menu           🟢 Online   📶  │  ← Status bar
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Morning Shift  ▸  45 farmers │  │  ← Shift selector
│  │  342.5 L  ·  3.8% avg fat    │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌─────────┐ ┌─────────┐ ┌──────┐ │
│  │ 342.5 L │ │ 45      │ │ KES  │ │  ← KPI cards
│  │ Today   │ │ Farmers │ │15,412│ │
│  └─────────┘ └─────────┘ └──────┘ │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  🏆 Today's Top Farmers      │  │
│  │  #1 Mwangi J. — 42.5 L      │  │  ← Leaderboard (top 5)
│  │  #2 Wanjiku K. — 38.2 L     │  │
│  │  #3 Otieno P. — 35.0 L      │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  📊 Hourly Collection        │  │
│  │  [bar chart: hours vs liters]│  │  ← Simple bar chart
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  ⚠️ 3 entries pending sync  │  │  ← Sync status (conditional)
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Last synced: 5 min ago      │  │
│  └──────────────────────────────┘  │
│                                    │
│           ┌──────────┐             │
│           │  + New   │             │  ← FAB: Start collection entry
│           │  Entry   │             │
│           └──────────┘             │
│                                    │
│  ┌────────┬────────┬────────┬────┐ │
│  │ Home   │Entries │Farmers │More│ │  ← Bottom tab bar
│  └────────┴────────┴────────┴────┘ │
└────────────────────────────────────┘
```

**Tab Bar Structure:**
| Tab | Icon | Label | Destination |
|-----|------|-------|-------------|
| Home | `Home` | Home | Dashboard |
| Entries | `ClipboardList` | Entries | Today's Summary (4.4) |
| Farmers | `Users` | Farmers | Farmer List (4.5) |
| More | `Menu` | More | Sync, Settings, Logout |

**States:**
| State | Behavior |
|-------|----------|
| **No entries yet today** | KPIs show 0, leaderboard shows "No entries yet. Tap + to start." |
| **Shift = Evening** | KPI card shows evening data, shift toggle reflects evening |
| **Offline** | Status bar shows 🔴 Offline, pending sync banner visible |
| **Sync in progress** | Sync banner shows "Syncing... 2 of 3" with progress |
| **Daily closed** | Banner "Today's collection is closed. View only." — FAB hidden |
| **Center Manager** | Shows "All Centers" selector at top instead of single center |

**KPI Cards — Detailed:**
- Each card is tappable → navigates to filtered summary
- "Today" card → today's summary screen
- "Farmers" card → farmer list, filtered to those with entries today
- "Amount" card → summary with price breakdown

**Leaderboard:**
- Updates in real-time as entries are submitted
- Shows farmer name, total liters, number of entries
- Tap a farmer → farmer profile (4.5a)
- Trophy icon on #1

**Hourly Chart:**
- X-axis: hours (6 AM to 8 PM for morning, or relevant range)
- Y-axis: liters collected in that hour
- Bars colored brand-600, height proportional to volume
- If no data: "Not enough data yet" placeholder

---

### 4.3 Collection Entry Screen (Core Flow)

This is the most important screen — must be fast (<3s to complete one entry), minimal taps, large targets.

**Design Philosophy:** Progressive disclosure — show only what's needed at each step, guide the vendor through a linear flow with clear back/forward navigation.

#### Flow Sequence:

```
Step 1: Select Farmer ──► Step 2: Enter Volume ──► Step 3: Quality (optional)
                                                       │
                                                       ▼
                                                  Step 4: Confirm
```

**States per step are defined below.**

#### Before Entry Begins — Pre-checks:
- If shift hasn't been selected yet, prompt: "Morning or Evening?" (default based on time: before 12 PM = Morning, after = Evening)
- If offline: "Recording offline — will sync when connected" banner at top

---

#### Step 1: Farmer Selection

**Layout:**
```
┌────────────────────────────────────┐
│  ← Cancel    New Entry    Step 1/4 │  ← Progress indicator
│                                    │
│  ┌──────────────────────────────┐  │
│  │  🔍 Search farmers...        │  │  ← Search bar (autofocus)
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  ⭐ Frequent Farmers          │  │  ← Horizontal scroll of avatars
│  │  [Mwangi] [Wanjiku] [Otieno] │  │     (top 5 by frequency)
│  │  [Kibet]  [Auma]    [+More]  │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Mwangi J.        F-001     │  │
│  │  Avg fat: 3.8% · 32 L today │  │  ← Farmer list item
│  │  ─────────────────────────  │  │
│  │  Wanjiku K.       F-002     │  │
│  │  Avg fat: 4.1% · 28 L today │  │
│  │  ─────────────────────────  │  │
│  │  ...                        │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  + Add New Farmer            │  │  ← Quick-add (navigates to 4.5b)
│  └──────────────────────────────┘  │
│                                    │
│  Morning shift · Center: Kiambu    │  ← Context footer
└────────────────────────────────────┘
```

**States:**
| State | Behavior |
|-------|----------|
| **Search active** | Filter list as user types (name, farmer ID, RFID tag) |
| **No results** | "No farmers found. Try a different search or add a new farmer." |
| **Farmer selected** | Highlight row, auto-advance to Step 2 after 300ms |
| **Farmer blocklisted** | Row shows ⚠️ icon, tapping shows "This farmer is currently inactive" dialog |
| **Farmer already entered today (same shift, <5 min)** | Warning chip "Entered 3 min ago — duplicate?" |
| **Frequent farmers empty** | Hide the horizontal scroll section entirely |

**Business Rules:**
- Recent farmers sorted by last entry time (most recent first)
- Search matches: farmer name (partial), farmer ID (exact), RFID tag (exact)
- Selecting a farmer pre-fills: default fat %, default SNF % (if configured)
- "Frequent" defined as top 10 farmers by entry count in last 30 days

---

#### Step 2: Volume Entry

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back      New Entry    Step 2/4 │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  👤 Mwangi J.                │  │  ← Selected farmer chip (tappable to change)
│  │  Avg fat: 3.8% · Shift: AM  │  │
│  └──────────────────────────────┘  │
│                                    │
│         ┌──────────────┐           │
│         │              │           │
│         │    32.5      │           │  ← Large volume display
│         │              │           │     (animated as digits change)
│         │    Liters    │           │
│         └──────────────┘           │
│                                    │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐  │
│  │  1  │ │  2  │ │  3  │ │  ⌫  │  │
│  └─────┘ └─────┘ └─────┘ └─────┘  │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐  │
│  │  4  │ │  5  │ │  6  │ │  .  │  │  ← Numeric keypad
│  └─────┘ └─────┘ └─────┘ └─────┘  │     (decimal key)
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐  │
│  │  7  │ │  8  │ │  9  │ │  0  │  │
│  └─────┘ └─────┘ └─────┘ └─────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  ⚡ Quick: 32.0 L (usual)   │  │  ← One-tap quick volumes
│  │  [30] [32] [35] [38] [40]  │  │     (from farmer's usual range)
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │         Next: Quality  →     │  │  ← Disabled until volume > 0
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
```

**States:**
| State | Behavior |
|-------|----------|
| **Volume = 0** | "Next" button disabled, greyed out |
| **Volume > 50 L** | Confirmation dialog: "Unusually high volume (52 L). Is this correct?" [Yes, continue] [Edit] |
| **Volume > 100 L** | Red warning dialog: "Volume exceeds 100 L. Please verify the measurement." Requires double-confirm |
| **Quick tap** | Tapping a quick volume chip sets the value immediately |
| **Decimal entry** | Only one decimal point allowed. Max 1 decimal place (e.g., 32.5, not 32.55) |
| **Backspace** | Remove last digit. If empty, stay on 0 |
| **Farmer has usual_volume_lo/hi** | Quick chips show range between lo and hi, step 2 L |
| **Bluetooth scale connected** | Show "Reading from scale..." instead of keypad, auto-fill |

**Business Rules:**
- Volume must be > 0 to proceed
- Decimal places: exactly 1 (tenths of a liter)
- Quick volumes derived from farmer's `usual_volume_lo` and `usual_volume_hi`
- If no usual volume set, show generic quick chips: [5] [10] [15] [20] [25]

---

#### Step 3: Quality & Fat/SNF Entry

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back      New Entry    Step 3/4 │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  👤 Mwangi J. · 32.5 L · AM │  │  ← Context chip
│  └──────────────────────────────┘  │
│                                    │
│  ── FAT PERCENTAGE ─────────────── │
│  ┌──────────────────────────────┐  │
│  │         [ 3.8 ] %            │  │  ← Pre-filled from farmer default
│  └──────────────────────────────┘  │  ← Numeric keypad for fat (0.0-8.0)
│  [3.0] [3.5] [3.8] [4.0] [4.5]   │  ← Quick fat chips
│  Farmer's avg: 3.8%               │
│                                    │
│  ── SNF PERCENTAGE (Optional) ──── │
│  ┌──────────────────────────────┐  │
│  │         [ — ]                │  │  ← Empty unless entered
│  └──────────────────────────────┘  │
│  [8.0] [8.5] [9.0]               │  ← Quick SNF chips
│  ┌──────────────────────────────┐  │
│  │  ☐ Skip fat measurement     │  │  ← Checkbox: "Use farmer default (3.8%)"
│  └──────────────────────────────┘  │
│                                    │
│  ── QUALITY ────────────────────── │
│  ┌──────┐ ┌──────┐ ┌──────┐      │
│  │ ✓    │ │      │ │      │      │  ← Quality flag selector
│  │Normal│ │Clott.│ │Watery│      │     (single-select, radio behavior)
│  └──────┘ └──────┘ └──────┘      │
│  ┌──────┐ ┌──────┐               │
│  │      │ │      │               │
│  │ Sour │ │Other │               │
│  └──────┘ └──────┘               │
│                                    │
│  ── LAB SAMPLE ─────────────────── │
│  ┌──────┐ ┌──────┐               │
│  │  No  │ │ Yes  │               │  ← Sample taken toggle
│  └──────┘ └──────┘               │
│                                    │
│  ┌──────────────────────────────┐  │
│  │       Confirm Entry  →       │  │
│  └──────────────────────────────┘  │
│                                    │
│          Price: KES 45.50/L        │  ← Live price preview
│          Total: KES 1,478.75       │
└────────────────────────────────────┘
```

**States:**
| State | Behavior |
|-------|----------|
| **Fat pre-filled from farmer default** | Value shown, checkbox "Use default" checked by default |
| **User manually enters fat** | "Use default" checkbox unchecks automatically |
| **Fat out of range** | Red border on input, error "Fat must be between 2.0% and 8.0%" |
| **No fat entered + unchecked** | Warning chip "No fat % recorded — default will be used for pricing" |
| **Quality = Normal** | Pre-selected as default |
| **Quality changed from Normal** | Flag chip glows warning color |
| **Sample taken = Yes** | Sample icon indicator on confirmation |
| **Price preview** | Updates in real-time as fat changes |

**Business Rules:**
- Fat % range: 2.0% – 8.0% (sanity bounds)
- SNF % range: 7.0% – 9.5%
- Quality default: "Normal"
- If fat is skipped (checkbox checked), use `farmer.default_fat` for price calculation
- Price is calculated client-side using the locally stored rate card
- "Use default" checkbox visible only if farmer has `default_fat` set

---

#### Step 4: Confirmation & Receipt Preview

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back         Confirm    Step 4/4│
│                                    │
│     ✅ Entry Summary               │
│                                    │
│  ┌──────────────────────────────┐  │
│  │                              │  │
│  │     Farmer: Mwangi J.        │  │
│  │     ID: F-001                │  │
│  │     ─────────────────────    │  │
│  │     Shift: Morning           │  │
│  │     Volume: 32.5 Liters      │  │
│  │     Fat: 3.8%                │  │
│  │     SNF: —                   │  │
│  │     Quality: Normal          │  │
│  │     Sample: Yes              │  │
│  │     ─────────────────────    │  │
│  │     Rate: KES 45.50/L       │  │
│  │     ══════════════════════  │  │
│  │     Total: KES 1,478.75     │  │  ← Prominent
│  │                              │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │     ✓ Submit Entry           │  │  ← Primary action
│  └──────────────────────────────┘  │
│                                    │
│       ← Edit    ·    Cancel        │
└────────────────────────────────────┘
```

**Post-Submission States:**

| State | Behavior |
|-------|----------|
| **Success** | Green checkmark animation, haptic buzz, short success sound (if enabled). Auto-navigate back to Step 1 (farmer selection) after 1.5s with snackbar: "Entry saved ✓" |
| **Success — offline** | Same as above but snackbar says: "Saved offline — 4 pending sync" |
| **Duplicate detected** | Warning dialog: "Mwangi J. already submitted 32.0 L for Morning shift 3 minutes ago. Submit anyway?" [Yes, submit] [Cancel] |
| **Error — save failed** | Red snackbar "Failed to save. Please try again." with retry button |

**Business Rules:**
- Once submitted, entry is immutable from this flow (edits go through Summary screen 4.4a)
- Haptic: success = light impact, error = heavy notification
- After submission, if NFC/RFID is available and configured, offer "Scan next farmer" option

---

### 4.3a Farmer Selection — Bottom Sheet Variant (for quick repeat flow)

When user taps "Quick Repeat" or "Same farmer again," a bottom sheet slides up:

```
┌────────────────────────────────────┐
│  (dimmed background)               │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  ──── Quick Entry ────  ✕   │  │
│  │                              │  │
│  │  Last: Mwangi J. 32.5 L     │  │
│  │  Fat: 3.8% · Morning shift  │  │
│  │                              │  │
│  │  ┌────────────────────────┐  │  │
│  │  │  🔁 Same farmer,       │  │  │
│  │  │     new reading        │  │  │
│  │  └────────────────────────┘  │  │
│  │                              │  │
│  │  ┌────────────────────────┐  │  │
│  │  │  ✏️ Same farmer,       │  │  │
│  │  │     edit details       │  │  │
│  │  └────────────────────────┘  │  │
│  │                              │  │
│  │  ┌────────────────────────┐  │  │
│  │  │  👤 New farmer         │  │  │
│  │  └────────────────────────┘  │  │
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
```

---

### 4.4 Today's Summary Screen

**Purpose:** List all entries for today, grouped by shift. Allow edits, view totals, and close the day.

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back    Today's Summary    📤    │  ← Sync button top-right
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Morning  ▾  · 45 farmers    │  │  ← Shift filter dropdown
│  │  342.5 L  ·  3.8% avg fat   │  │
│  │  KES 15,412                  │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Mwangi J.         32.5 L   │  │
│  │  3.8% fat · Normal · 8:15 AM│  │  ← Entry row
│  │  KES 1,478.75          ✓    │  │     (tap for detail/edit)
│  │  ─────────────────────────  │  │
│  │                              │  │
│  │  Wanjiku K.        28.2 L   │  │
│  │  4.1% fat · Normal · 8:22 AM│  │
│  │  KES 1,326.42          ✓    │  │
│  │  ─────────────────────────  │  │
│  │                              │  │
│  │  ...                        │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │     📋 Close Morning Shift   │  │  ← Daily closing button
│  └──────────────────────────────┘  │
│                                    │
│  ⚠️ 2 entries pending sync         │
│  Last synced: 3 min ago            │
└────────────────────────────────────┘
```

**States:**
| State | Behavior |
|-------|----------|
| **No entries** | Empty state: illustration of milk drop + "No entries recorded yet. Tap + to start collecting." |
| **Shift = Morning** | Filter set to Morning, shows morning entries only |
| **Shift = Evening** | Same layout, evening data |
| **Shift = All** | Shows both shifts, grouped by shift header |
| **Entries pending sync** | Row shows ⏳ icon instead of ✓ |
| **Entry synced** | Shows ✓ (green) |
| **Entry sync failed** | Shows ⚠️ (red), tap to retry |

**Entry Row (detailed):**
- Farmer name (bold)
- Volume (right-aligned, prominent)
- Fat %, quality flag chip, timestamp
- Price (KES)
- Sync status icon (rightmost)

**Tap an entry →** Entry Detail Screen (4.4a)

**Pull-to-refresh:** Triggers manual sync

**Daily Closing Button:**
- Visible only if shift has entries and is not yet closed
- Tapping opens confirmation dialog → 4.4b

---

### 4.4a Entry Detail / Edit Screen

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back      Entry Detail          │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Synced ✓ · 8:15 AM Today   │  │
│  │                              │  │
│  │  Farmer: Mwangi J. (F-001)  │  │
│  │  Shift: Morning              │  │
│  │  Volume: 32.5 Liters         │  │
│  │  Fat: 3.8%                   │  │
│  │  SNF: —                      │  │
│  │  Quality: Normal             │  │
│  │  Sample: Yes                 │  │
│  │  Rate: KES 45.50/L          │  │
│  │  Total: KES 1,478.75        │  │
│  │                              │  │
│  │  Recorded by: John (Vendor) │  │
│  │  GPS: -1.2921, 36.8219      │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │     ✏️ Edit This Entry       │  │  ← Visible only if shift open
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │     🗑 Delete Entry          │  │  ← Red button
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  🖨️ Share Receipt           │  │  ← WhatsApp / SMS / Print
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
```

**Edit Flow:**
- Tapping "Edit" opens same form as collection entry (Steps 2-4), pre-filled with current values
- On save: if synced, marks old entry as `is_deleted` + creates new entry (audit trail)
- On save: if pending sync, updates in-place

**Delete Flow:**
- Requires reason code selection:
  - "Wrong entry (typo)"
  - "Duplicate entry"
  - "Wrong farmer"
  - "Wrong measurement"
  - "Other"
- Reason recorded in `delete_reason` field
- Soft delete: sets `is_deleted = TRUE`, records in `audit_log`
- If already synced to server: sends delete request with reason
- If pending sync: removes from local queue

**Share Receipt:**
- Formats a receipt card as text + optional image
- Share sheet: WhatsApp, SMS, Bluetooth print (if printer paired)
- Receipt content: Farmer name, date, shift, volume, fat%, rate, total price, center name

---

### 4.4b Daily Closing Screen

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back      Close Day             │
│                                    │
│     📋 Close Morning Shift         │
│     June 11, 2026                  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  ┌─────────┐  ┌────────────┐ │  │
│  │  │ 342.5 L │  │ 45 farmers │ │  │
│  │  │  Total  │  │   Served   │ │  │
│  │  └─────────┘  └────────────┘ │  │
│  │  ┌─────────┐  ┌────────────┐ │  │
│  │  │  3.8%   │  │KES 15,412  │ │  │
│  │  │ Avg Fat │  │   Total    │ │  │
│  │  └─────────┘  └────────────┘ │  │
│  └──────────────────────────────┘  │
│                                    │
│  ⚠️ After closing:                │
│  • No more entries can be added    │
│    for this shift                  │
│  • Edits require manager approval  │
│  • Data will sync to admin         │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  I confirm these totals      │  │
│  │  are correct                 │  │
│  │         ☐                     │  │  ← Checkbox
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │     ✓ Confirm & Close        │  │  ← Disabled until checkbox
│  └──────────────────────────────┘  │
│                                    │
│       ← Go Back                   │
└────────────────────────────────────┘
```

**Post-Close:**
- Triggers final sync (upload all pending entries + daily_summary)
- Shows success: "Morning shift closed. Data synced to admin."
- Navigates back to Home, shift card shows "Closed ✓"
- If offline: "Shift closed locally. Will sync when connected."

---

### 4.5 Farmer List Screen

**Purpose:** Browse, search, and manage farmers assigned to the center.

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back    Farmers          + Add  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  🔍 Search by name or ID...  │  │
│  └──────────────────────────────┘  │
│                                    │
│  All (156) · Active (150) · ...   │  ← Filter chips
│                                    │
│  ┌──────────────────────────────┐  │
│  │  🟢 Mwangi J.      F-001    │  │
│  │  Avg fat: 3.8% · 342 L/mo  │  │  ← Farmer row
│  │  ─────────────────────────  │  │
│  │                              │  │
│  │  🟢 Wanjiku K.     F-002    │  │
│  │  Avg fat: 4.1% · 280 L/mo  │  │
│  │  ─────────────────────────  │  │
│  │                              │  │
│  │  ⚪ Otieno P.      F-003    │  │  ← Inactive
│  │  Inactive since May 15      │  │
│  │  ─────────────────────────  │  │
│  │                              │  │
│  │  🟢 Auma C.        F-004    │  │
│  │  Avg fat: 3.5% · 195 L/mo  │  │
│  │  ─────────────────────────  │  │
│  └──────────────────────────────┘  │
│                                    │
│  Showing 156 farmers               │  ← Footer
└────────────────────────────────────┘
```

**States:**
| State | Behavior |
|-------|----------|
| **List loaded** | Shows all farmers sorted alphabetically |
| **Search** | Filters as user types |
| **Filter: Active** | Shows only `status = 'active'` farmers |
| **Filter: Inactive** | Shows only `status = 'inactive'` |
| **Filter: Blocklisted** | Shows only `status = 'blocklisted'` |
| **No results** | "No farmers match your search." |
| **Offline** | Shows cached list, "Offline — last updated June 10" |

**Farmer Row Info:**
- Status dot (green = active, grey = inactive, red = blocklisted)
- Name + Farmer ID
- Average fat % (last 30 days) + monthly volume
- Tap → Farmer Profile (4.5a)

---

### 4.5a Farmer Profile Screen

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back    Farmer Profile    ✏️    │  ← Edit button top-right
│                                    │
│  ┌──────────────────────────────┐  │
│  │  👤                           │  │
│  │  Mwangi J.                    │  │
│  │  Farmer ID: F-001            │  │
│  │  Phone: +254 723 456 789     │  │
│  │  RFID: RF-00421              │  │
│  │  Status: 🟢 Active           │  │
│  └──────────────────────────────┘  │
│                                    │
│  ── DEFAULTS ───────────────────── │
│  ┌─────────┐ ┌─────────┐         │
│  │  3.8%   │ │  32 L   │         │
│  │ Def Fat │ │ Usual   │         │
│  └─────────┘ └─────────┘         │
│                                    │
│  ── TODAY'S ENTRIES ────────────── │
│  ┌──────────────────────────────┐  │
│  │  Morning · 32.5 L · 3.8%    │  │
│  │  KES 1,478.75 · 8:15 AM     │  │
│  └──────────────────────────────┘  │
│                                    │
│  ── THIS MONTH ─────────────────── │
│  ┌─────────┐ ┌─────────┐         │
│  │ 342.5 L │ │KES 15.4K│         │
│  │  Total  │ │  Total  │         │
│  └─────────┘ └─────────┘         │
│                                    │
│  ── 30-DAY TREND ───────────────── │
│  [sparkline: daily volume]         │
│  Avg: 10.8 L/day · Fat: 3.8%     │
│                                    │
│  ┌──────────────────────────────┐  │
│  │     View Full History  →     │  │
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
```

**States:**
| State | Behavior |
|-------|----------|
| **No entries today** | "No entries recorded today" |
| **No entries this month** | "No entries this month" |
| **Farmer is blocklisted** | Red banner "This farmer is currently inactive" |
| **Farmer is inactive** | Grey banner "This farmer has been inactive since [date]" |

---

### 4.5b Add New Farmer Screen

**Layout:**
```
┌────────────────────────────────────┐
│  ← Cancel     Add Farmer     Save  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Full Name *                 │  │
│  │  John Mwangi                 │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Phone Number                │  │
│  │  +254 ___ ___ ___            │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Default Fat %               │  │
│  │  3.8                          │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  Usual Volume Range          │  │
│  │  From: 28 L  To: 38 L       │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  RFID Tag (if available)     │  │
│  │  [    Scan Tag    ]          │  │
│  └──────────────────────────────┘  │
│                                    │
│  ⓘ New farmers require admin      │
│    approval before appearing in    │
│    reports. You can still record   │
│    entries immediately.            │
│                                    │
│  ┌──────────────────────────────┐  │
│  │       Save Farmer            │  │  ← Disabled until Name filled
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
```

**Business Rules:**
- Name: required, minimum 2 characters
- Phone: optional, auto-formatted to +254 format
- Farmer ID: auto-generated (F-XXX), server-confirmed on sync
- Default fat %: optional, defaults to center average if not set
- Usual volume range: optional, helps with quick chips
- RFID tag: optional, can be scanned if reader available
- Approval: new farmer marked `approval_status = 'pending'`, visible locally immediately
- On save: stores locally → syncs to server → admin approves/rejects

---

### 4.6 Sync Status Screen

**Purpose:** Show sync queue, trigger manual sync, troubleshoot issues.

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back      Sync Status           │
│                                    │
│  ┌──────────────────────────────┐  │
│  │  🟢 All synced               │  │  ← Status banner
│  │  Last sync: 2 min ago        │  │
│  └──────────────────────────────┘  │
│                                    │
│  ── PENDING UPLOADS ────────────── │
│                                    │
│  No pending uploads ✓              │  ← Or list of pending items
│                                    │
│  ── FARMER DATA ────────────────── │
│  ┌──────────────────────────────┐  │
│  │  Farmers: 156                │  │
│  │  Last updated: Jun 10, 2026 │  │
│  │  ┌────────────────────────┐  │  │
│  │  │   Refresh Farmer List  │  │  │
│  │  └────────────────────────┘  │  │
│  └──────────────────────────────┘  │
│                                    │
│  ── RATE CARD ──────────────────── │
│  ┌──────────────────────────────┐  │
│  │  Version: 3                  │  │
│  │  Effective: Jun 1, 2026     │  │
│  │  ┌────────────────────────┐  │  │
│  │  │   Refresh Rate Card    │  │  │
│  │  └────────────────────────┘  │  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │     🔄 Sync All Now          │  │
│  └──────────────────────────────┘  │
│                                    │
│  ── FAILED ITEMS ───────────────── │
│  (visible only if failures exist)  │
│  ┌──────────────────────────────┐  │
│  │  ⚠️ Entry F-001, 8:15 AM   │  │
│  │  Error: Network timeout      │  │
│  │  [Retry]  [Dismiss]          │  │
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
```

**Status Banner States:**
| Status | Banner |
|--------|--------|
| All synced | 🟢 "All synced" with timestamp |
| Syncing | 🔵 "Syncing... 3 of 5 entries" with progress bar |
| Pending | 🟡 "5 entries pending sync" |
| Failed | 🔴 "2 entries failed to sync" with retry button |
| Offline | ⚪ "No connection — will sync when online" |

---

### 4.7 Settings Screen

**Layout:**
```
┌────────────────────────────────────┐
│  ← Back       Settings             │
│                                    │
│  ── ACCOUNT ────────────────────── │
│  ┌──────────────────────────────┐  │
│  │  👤 John (Vendor)            │  │
│  │  Center: Kiambu Main         │  │
│  │  Phone: +254 712 345 678     │  │
│  └──────────────────────────────┘  │
│                                    │
│  ── PREFERENCES ────────────────── │
│  ┌──────────────────────────────┐  │
│  │  Auto-logout         15 min ▸│  │  ← Tappable to change
│  │  Sound on entry       ☑ ON  │  │  ← Toggle
│  │  Haptic feedback      ☑ ON  │  │  ← Toggle
│  │  Default shift     Morning ▸│  │  ← Picker
│  └──────────────────────────────┘  │
│                                    │
│  ── DATA ───────────────────────── │
│  ┌──────────────────────────────┐  │
│  │  Clear local data      ▸     │  │  ← Confirm dialog
│  │  App version: 1.0.0          │  │
│  │  Database size: 2.4 MB       │  │
│  └──────────────────────────────┘  │
│                                    │
│  ── HARDWARE (Future) ──────────── │
│  ┌──────────────────────────────┐  │
│  │  Bluetooth scale   Not set  ▸│  │
│  │  RFID reader       Not set  ▸│  │
│  │  Thermal printer   Not set  ▸│  │
│  └──────────────────────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │        Logout                │  │  ← Red text
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
```

---

### 4.8 Error & Empty States (Global)

#### Empty States

| Screen | Illustration | Message | Action |
|--------|-------------|---------|--------|
| No farmers | Milk drop with search icon | "No farmers registered yet" | "Add First Farmer" button |
| No entries today | Clipboard icon | "No milk collected today" | "Start Collection" FAB |
| Search no results | Search icon with X | "No results for '[query]'" | "Clear Search" button |
| No recent entries | Clock icon | "No entries in the last 7 days" | — |

#### Error States

| Error | Display | Recovery |
|-------|---------|----------|
| Network timeout | Full-screen: "Connection lost. Check your network." | Retry button |
| Sync conflict | Card: "Entry updated by another device. Using server version." | Dismiss |
| Database error | Full-screen: "Something went wrong. Please restart the app." | Restart button |
| Invalid login | Inline error: "Incorrect phone or PIN" | Try again |

#### Loading States

| Context | Display |
|---------|---------|
| App launch | Splash screen with logo + "Loading..." |
| Syncing farmers | Skeleton cards (grey shimmer) in farmer list |
| Submitting entry | Button spinner + "Saving..." |
| Syncing data | Status bar spinner + count: "Syncing 3 of 10" |

---

## 5. Navigation Map

### 5.1 Tab Navigator (Bottom Tabs)

```
┌──────────────────────────────────────────┐
│  Home  │  Entries  │  Farmers  │  More   │
└──────────────────────────────────────────┘
```

### 5.2 Stack Navigators (within each tab)

```
Home Tab:
  HomeScreen
    │
    ├─► CollectionEntryScreen (modal, full-screen)
    │     ├─► FarmerSearchSheet (bottom sheet)
    │     └─► AddFarmerScreen (modal)
    │
    └─► DailyClosingScreen (modal)

Entries Tab:
  TodaySummaryScreen
    │
    ├─► EntryDetailScreen
    │     ├─► EditEntryScreen (modal)
    │     └─► ReceiptPreviewScreen (modal)
    │
    └─► DailyClosingScreen

Farmers Tab:
  FarmerListScreen
    │
    ├─► FarmerProfileScreen
    │     └─► FarmerHistoryScreen
    │
    └─► AddFarmerScreen (modal)

More Tab:
  MoreScreen
    │
    ├─► SyncStatusScreen
    └─► SettingsScreen
```

### 5.3 Auth Navigator (pre-login)

```
AuthStack:
  LoginScreen
```

### 5.4 Root Navigator

```
RootNavigator:
  AuthStack (when not authenticated)
  AppTabs   (when authenticated)
```

### 5.5 Deep Link & Notification Routes

| Pattern | Destination | Trigger |
|---------|------------|---------|
| `kisantech://entry/{id}` | EntryDetailScreen | Push notification tap |
| `kisantech://farmer/{id}` | FarmerProfileScreen | Push notification tap |
| `kisantech://sync` | SyncStatusScreen | Sync failure notification |
| `kisantech://close-shift` | DailyClosingScreen | Admin reminder notification |

---

## 6. Offline & Sync Strategy

### 6.1 Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                       Sync Engine                             │
│                                                               │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐      │
│  │  Write to    │──►│  Queue for   │──►│  Upload to    │      │
│  │  SQLite      │   │  sync        │   │  Server (API) │      │
│  └──────────────┘   └──────────────┘   └──────┬───────┘      │
│                                                │              │
│                                        ┌───────▼───────┐      │
│                                        │  Conflict     │      │
│                                        │  Resolution   │      │
│                                        └───────┬───────┘      │
│                                                │              │
│  ┌──────────────┐   ┌──────────────┐   ┌───────▼───────┐      │
│  │  Update UI  │◄──│  Update      │◄──│  Mark as      │      │
│  │  (reactive) │   │  Local DB    │   │  Synced       │      │
│  └──────────────┘   └──────────────┘   └──────────────┘      │
└──────────────────────────────────────────────────────────────┘
```

### 6.2 Sync Triggers

| Trigger | Behavior |
|---------|----------|
| **App foreground** | Check connection, sync pending items |
| **Entry submitted** | Immediate sync attempt (if online) |
| **Pull-to-refresh** | On Summary, Farmer List screens |
| **Manual "Sync Now"** | From Sync Status screen |
| **Timer** | Every 5 minutes if pending items exist and online |
| **Network change** | When connectivity restored (offline → online) |
| **Daily close** | Force full sync of all pending entries + summary |

### 6.3 Retry Strategy

```
Attempt 1: Immediate (on submit)
Attempt 2: 2 seconds
Attempt 3: 4 seconds
Attempt 4: 8 seconds
Attempt 5: 16 seconds
Attempt 6: 32 seconds
Attempt 7: 64 seconds (max delay)
...repeat every 64 seconds until success or 24 hours elapsed
```

After 24 hours of failed retries: mark as "failed" with prominent UI notification.

### 6.4 Conflict Resolution

- **Strategy:** "Server wins" — if server has a newer `updated_at` timestamp, overwrite local
- **Notification:** "Entry X was updated on another device. Local copy updated."
- **Exception:** If local entry has never been synced (`sync_status = 'pending'`), local version is source of truth
- **Deleted entries:** Server-side soft-deletes propagate to local on next farmer/entry list sync

### 6.5 Data Flow Directions

| Data | Direction | Frequency | Size Estimate |
|------|-----------|-----------|---------------|
| Collection entries | Mobile → Server | Per entry + periodic | ~500 bytes/entry |
| Farmer list | Server → Mobile | Daily or on-demand | ~5 KB (150 farmers) |
| Rate card | Server → Mobile | On version change | ~1 KB |
| User profile | Server → Mobile | On login + periodic | ~500 bytes |
| Daily summaries | Mobile → Server | On daily close | ~200 bytes |
| Deleted entry notices | Bidirectional | On action | ~200 bytes |
| Admin alerts | Server → Mobile | Push notification | <100 bytes |

### 6.6 Offline Storage Limits

| Resource | Limit | Eviction Policy |
|----------|-------|-----------------|
| Entries (unsynced) | Unlimited (warn at 500) | Never evict — critical data |
| Entries (synced, >90 days) | Auto-clean | Delete local copy, server retains |
| Farmer list | Unlimited (synced) | Never evict |
| Farmer images | 50 MB total | LRU cache |
| App metadata | 5 MB | Never evict |

### 6.7 Sync Status UI Indicators

```
Status bar (Home screen):
  🟢 Online, synced     — "Last sync: 2 min ago"
  🔵 Syncing            — Spinner + "Syncing 3 of 10..."
  🟡 Online, pending    — "5 entries pending sync"
  🔴 Offline, pending   — "Offline — 5 pending"
  ⚪ Offline, clean     — "Offline"

Entry row (Summary):
  ✓ Green check  — Synced to server
  ⏳ Clock       — Pending sync
  ⚠️ Red warning — Sync failed
```

---

## 7. Validation & Error Prevention

### 7.1 Input Validation Rules

| Field | Rule | Error Message |
|-------|------|---------------|
| Phone number | Starts with `+254`, 12 digits total | "Enter a valid Kenyan phone number" |
| PIN | 4–6 digits | "PIN must be 4-6 digits" |
| Volume | > 0, ≤ 200 L | "Volume must be between 0.1 and 200 liters" |
| Volume > 50 L | Confirmation dialog | "Unusually high volume. Is 52 L correct?" |
| Volume > 100 L | Double confirmation | "Volume exceeds 100 L. Please verify." |
| Fat % | 2.0 – 8.0 | "Fat % must be between 2.0 and 8.0" |
| SNF % | 7.0 – 9.5 | "SNF % must be between 7.0 and 9.5" |
| Farmer name | ≥ 2 characters | "Name must be at least 2 characters" |
| Farmer ID | Auto-generated | N/A |
| Duplicate entry | Same farmer + shift + < 5 min | "This farmer was already entered 3 min ago" |

### 7.2 Business Rule Validations

| Rule | Enforcement |
|------|-------------|
| Can't submit 0 volume | "Next" button disabled until volume > 0 |
| Can't close already-closed shift | Button hidden |
| Can't edit closed shift entry | Edit button hidden, replaced with "Request Edit (Manager)" |
| Must provide delete reason | Dropdown required before delete confirmed |
| Max 5 login attempts | Local counter, 5-min lockout after 5th failure |
| New farmer requires name | Save button disabled until name filled |
| Rate card must exist | App won't launch collection without rate card sync |

### 7.3 Progressive Disclosure & Guardrails

- Default quality = "Normal" (most common case)
- Default fat = farmer's historical average (if set)
- Shift pre-selected based on time of day
- Quick volume chips eliminate typing errors
- Confirmation screen before final submission
- Undo snackbar: "Entry saved. Undo?" (5 second window) — locally deletes the entry

---

## 8. API Specification

### 8.1 Base URL

```
Production: https://api.kisantech.com/v1
Development: http://localhost:3000/v1 (samanya boilerplate)
```

### 8.2 Authentication

All endpoints (except login) require:
```
Authorization: Bearer <access_token>
```

### 8.3 Endpoints

#### Auth

| Method | Path | Description | Body | Response |
|--------|------|-------------|------|----------|
| `POST` | `/auth/login` | Login with phone + PIN | `{ phone, pin }` | `{ access_token, refresh_token, user, expires_in }` |
| `POST` | `/auth/refresh` | Refresh access token | `{ refresh_token }` | `{ access_token, expires_in }` |
| `POST` | `/auth/logout` | Invalidate refresh token | — | `204` |

#### Farmers

| Method | Path | Description | Body | Response |
|--------|------|-------------|------|----------|
| `GET` | `/farmers?center_id={id}&since={timestamp}` | List farmers (incremental sync) | — | `{ farmers: [...], last_sync }` |
| `GET` | `/farmers/{id}` | Get farmer details | — | `{ farmer }` |
| `POST` | `/farmers` | Create farmer (vendor) | `{ name, phone, default_fat, ... }` | `{ farmer }` — marked `pending_approval` |
| `PUT` | `/farmers/{id}` | Update farmer | `{ ...fields }` | `{ farmer }` |
| `DELETE` | `/farmers/{id}` | Deactivate farmer | — | `204` |

#### Entries (Collection)

| Method | Path | Description | Body | Response |
|--------|------|-------------|------|----------|
| `POST` | `/entries` | Create single entry | `{ client_id, farmer_id, shift, volume_liters, fat_pct, ... }` | `{ entry }` |
| `POST` | `/entries/batch` | Create multiple entries | `{ entries: [...] }` | `{ entries: [...], errors: [...] }` |
| `GET` | `/entries?center_id={id}&date={date}&shift={shift}` | List entries | — | `{ entries: [...] }` |
| `GET` | `/entries/{id}` | Get entry detail | — | `{ entry }` |
| `PUT` | `/entries/{id}` | Update entry | `{ ...fields }` | `{ entry }` |
| `DELETE` | `/entries/{id}` | Soft-delete entry | `{ reason }` | `204` |

#### Daily Summaries

| Method | Path | Description | Body | Response |
|--------|------|-------------|------|----------|
| `POST` | `/summaries` | Submit daily summary | `{ center_id, date, shift, totals }` | `{ summary }` |
| `GET` | `/summaries?center_id={id}&from={date}&to={date}` | List summaries | — | `{ summaries: [...] }` |

#### Rate Card

| Method | Path | Description | Body | Response |
|--------|------|-------------|------|----------|
| `GET` | `/rates?center_id={id}` | Get current rate card | — | `{ rate_card }` |
| `GET` | `/rates/version?center_id={id}&version={n}` | Check if new version exists | — | `{ version, has_update }` |

#### Sync

| Method | Path | Description | Body | Response |
|--------|------|-------------|------|----------|
| `POST` | `/sync/push` | Push pending entries | `{ entries: [...], last_sync }` | `{ synced: [...], conflicts: [...], server_time }` |
| `POST` | `/sync/pull` | Pull server changes since timestamp | `{ last_sync, entity_types: [...] }` | `{ farmers: [...], rates: {...}, entries: [...], server_time }` |

#### Admin (Web Dashboard only)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/centers/{id}/dashboard` | Dashboard KPIs |
| `GET` | `/admin/centers/{id}/reports?from&to` | Report data |
| `PUT` | `/admin/farmers/{id}/approve` | Approve pending farmer |
| `PUT` | `/admin/farmers/{id}/reject` | Reject pending farmer |

### 8.4 Standard Response Envelope

```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "meta": {
    "server_time": "2026-06-11T08:30:00Z",
    "api_version": "1.0.0"
  }
}
```

### 8.5 Error Codes

| Status | Code | Description |
|--------|------|-------------|
| 400 | `VALIDATION_ERROR` | Invalid input data |
| 401 | `UNAUTHORIZED` | Missing or expired token |
| 403 | `FORBIDDEN` | Insufficient permissions |
| 404 | `NOT_FOUND` | Resource not found |
| 409 | `CONFLICT` | Duplicate or stale data |
| 422 | `BUSINESS_RULE_VIOLATION` | e.g., editing closed shift |
| 429 | `RATE_LIMITED` | Too many requests |
| 500 | `SERVER_ERROR` | Internal server error |

---

## 9. MVP Sprint Breakdown

### Sprint 1: Foundation (Week 1–2)

**Goal:** App shell, auth, navigation, and offline-first architecture.

| Task | Priority | Description |
|------|----------|-------------|
| Project setup | P0 | Initialize samanya monorepo, configure Expo, shared types package |
| Design system | P0 | Implement color tokens, typography, spacing, button/input/card components |
| SQLite schema | P0 | Create all local tables, migration infrastructure |
| Auth store | P0 | Login with phone+PIN, offline auth, auto-logout, biometric hint |
| Login screen | P0 | Phone + PIN inputs, loading/error states, offline login |
| Navigation shell | P0 | Tab navigator, stack navigators, auth flow routing |
| Sync engine base | P0 | Queue system, retry logic, network detection, status indicators |

**Deliverable:** App launches, login works online & offline, empty dashboard renders.

### Sprint 2: Core Collection Flow (Week 3–4)

**Goal:** The primary value proposition — record milk entries.

| Task | Priority | Description |
|------|----------|-------------|
| Farmer list screen | P0 | Search, filter chips, infinite scroll, offline cache |
| Farmer profile screen | P0 | Stats, recent entries, defaults display |
| Add farmer screen | P1 | Quick-add with minimal fields, pending approval badge |
| Collection entry — farmer select | P0 | Search as you type, recent farmers, duplicate warning |
| Collection entry — volume keypad | P0 | Numeric keypad, quick chips, volume sanity checks |
| Collection entry — quality | P0 | Fat%, SNF%, quality flags, sample toggle |
| Collection entry — confirm | P0 | Summary card, price preview, submit with haptic + sound |
| Entry persistence | P0 | Save to SQLite, queue for sync, reactive UI update |
| Farmer sync (pull) | P0 | Pull farmer list from server, store locally, incremental |

**Deliverable:** Complete collection flow works offline. Entries save locally.

### Sprint 3: Summary & Sync (Week 5–6)

**Goal:** Daily visibility, data integrity, and server synchronization.

| Task | Priority | Description |
|------|----------|-------------|
| Today's summary screen | P0 | Grouped by shift, entry list, KPIs, pull-to-refresh |
| Entry detail screen | P0 | Full entry view, edit button, delete with reason |
| Edit entry flow | P1 | Pre-filled form, audit trail, shift-open check |
| Delete entry flow | P1 | Reason code, soft delete, sync delete to server |
| Daily closing screen | P1 | Totals display, confirmation checkbox, force sync trigger |
| Entry sync (push) | P0 | Push pending entries to server, conflict handling |
| Sync status screen | P0 | Pending count, failed items, manual sync, farmer/rate refresh |
| Rate card sync | P0 | Pull rate config, version check, local price calculation |
| Duplicate detection | P0 | Same farmer + shift + < 5 min warning |
| Undo snackbar | P1 | 5-second undo window after submission |

**Deliverable:** End-to-end sync works. Daily summary shows accurate data.

### Sprint 4: Dashboard & Polish (Week 7–8)

**Goal:** Home dashboard, error handling, and MVP polish.

| Task | Priority | Description |
|------|----------|-------------|
| Home dashboard KPIs | P0 | Today's liters, farmers, amount, shift selector |
| Leaderboard | P0 | Top 5 farmers by volume, real-time update |
| Hourly chart | P1 | Simple bar chart of collection by hour |
| Settings screen | P1 | Auto-logout, sound/haptic toggles, app info |
| Empty states | P0 | Illustrations + CTAs for all empty screens |
| Error states | P0 | Network errors, sync failures, validation errors |
| Loading skeletons | P1 | Shimmer placeholders for list screens |
| App icon + splash | P0 | KisanTech branded icon and splash screen |
| Cold start optimization | P0 | < 3s launch time, lazy imports, Hermes config |

**Deliverable:** Feature-complete MVP ready for pilot centers.

### Sprint 5: Admin Dashboard (Week 9–10)

**Goal:** Web dashboard for center managers and admins.

| Task | Priority | Description |
|------|----------|-------------|
| Admin login | P0 | Web-based login for managers/admins |
| Center overview | P0 | Multi-center view, KPIs per center |
| Entry list | P0 | Filterable, searchable table of all entries |
| Farmer management | P0 | Approve/reject pending farmers, edit profiles |
| Reports | P1 | Daily/weekly/monthly collection reports, export to CSV/PDF |
| Rate card management | P1 | Create/edit rate cards per center |
| User management | P1 | Add/remove vendors, reset PINs |

**Deliverable:** Admin can view data, manage farmers, and configure rates.

---

## 10. Security & Session

### 10.1 Authentication Flow

```
1. User enters phone + PIN
2. Client hashes PIN with bcrypt (local compare for offline)
3. Client sends { phone, pin_hash } to server
4. Server validates, returns { access_token (JWT, 1h), refresh_token (opaque, 30d) }
5. Client stores tokens in secure storage (expo-secure-store)
6. Access token attached to all API requests
7. On 401, client uses refresh_token to get new access_token
8. If refresh fails, user is logged out
```

### 10.2 Offline Authentication

```
If no network:
  1. Compare entered PIN against local pin_hash (stored in SQLite)
  2. If match, load cached user data
  3. Allow full offline functionality
  4. Queue all operations
  5. On next online, attempt login to verify credentials still valid
```

### 10.3 Session Management

- **Auto-logout:** After configurable idle time (default 15 min)
- **Idle detection:** Touch events, screen transitions reset the timer
- **On logout:** Clear secure tokens, clear sensitive cached data
- **PIN change:** Re-authenticate with current PIN before changing

### 10.4 Data Security

- **PIN storage:** bcrypt hash only (never plaintext)
- **Local database:** SQLite file encrypted at rest (expo-sqlite with encryption)
- **Network:** HTTPS only, certificate pinning for production
- **Tokens:** Stored in OS keychain (iOS) / Keystore (Android) via expo-secure-store
- **No sensitive data in logs:** Redact PIN, tokens, phone numbers from logs

---

## Appendix A: Farmer ID Format

```
F-XXX where XXX is a sequential 3-digit number, zero-padded
Example: F-001, F-042, F-156

Generated server-side on first sync.
Locally, use a temporary ID: TEMP-{timestamp}-{random4}
Server replaces with permanent ID on sync response.
```

## Appendix B: GPS Capture

- Capture on entry submission (if permission granted)
- Accuracy: coarse (~50m) sufficient
- Stored as `gps_lat`, `gps_lng` in entries table
- Used for: verifying vendor was at center, logistics optimization (future)
- Privacy: farmer never sees GPS data, vendor can disable in settings

## Appendix C: Glossary

| Term | Definition |
|------|-----------|
| **Center** | A milk collection center where farmers bring milk |
| **Vendor** | Staff member at the center who records milk entries |
| **Center Manager** | Supervises one or more centers, manages vendors |
| **Farmer** | Individual who delivers milk to the center |
| **Shift** | Morning or Evening collection period |
| **Fat %** | Butterfat percentage in milk (determines price premium) |
| **SNF %** | Solids-Not-Fat percentage (protein, lactose, minerals) |
| **Rate Card** | Price table mapping fat/SNF ranges to per-liter premiums |
| **Daily Close** | Vendor confirms end-of-shift totals, locks entries |
| **Sync** | Bidirectional data transfer between mobile app and server |

## Appendix D: Bluetooth Integration Spec (Future — Sprint 2+)

### Scale Integration
- Protocol: Bluetooth Serial (SPP) or BLE
- Data format: Weight in kg (convert to liters via density factor ~1.032 kg/L for cow milk)
- Flow: Tap "Read Scale" → app scans for paired device → reads weight → auto-fills volume
- Fallback: Manual entry always available

### RFID Reader Integration
- Protocol: BLE or USB-OTG
- Data: RFID tag UUID string
- Flow: Scan tag → look up farmer by `rfid_tag` → auto-select farmer → jump to volume entry
- Fallback: Manual farmer search always available

### Thermal Printer Integration
- Protocol: Bluetooth SPP
- Receipt format: 58mm thermal roll
- Content: Farmer name, date, shift, volume, fat%, rate, total, center stamp
- Trigger: After entry confirmation, "Print Receipt" button appears

---

*Document Version: 1.0 · Last Updated: June 11, 2026*

