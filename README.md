# NexaCore Analytics Dashboard
### Customized Mazer Bootstrap 5 Template — Front-End Skill Assessment (Task 3)

> **Submitted by:** [lasyagovindwar](https://github.com/lasyagovindwar)  
> **Base Template:** [Mazer](https://github.com/zuramai/mazer) by zuramai (MIT License)  
> **Assessment:** Front-End Skill Assessment — UI Customization & Data Integration

---

## Live Preview

Open `index.html` directly in your browser — no build step required. All pages are fully standalone HTML files using CDN-hosted dependencies.

---

## What Was Built

This is a **complete, production-grade customization** of the Mazer admin template, transformed into **NexaCore Analytics** — a modern SaaS analytics dashboard. Every visual element, color system, typography, and data layer has been redesigned from scratch on top of Mazer's structural concepts.

### Pages Delivered

| File | Description |
|---|---|
| `index.html` | Main dashboard — stats, revenue chart, products, transactions, team, alerts |
| `analytics.html` | Deep analytics — KPIs, sessions bar chart, device donut, hourly heatmap |
| `products.html` | Product catalog — live-searchable table, add/edit/delete actions |
| `auth-login.html` | Sign-in page — form validation, demo credentials, dark mode |
| `assets/data/data.json` | Central data source — all dashboard data loaded from here |

---

## Key Customizations Made

### 1. Design System Overhaul
- **Replaced Nunito** (Mazer default) with **Sora** (headings) + **DM Sans** (body) + **DM Mono** (numbers)
- Built a complete **CSS custom property system** (design tokens) covering colors, spacing, radius, shadows, transitions
- Introduced a **dark sidebar** (`#0f0e1a`) against a light content area — a deliberate contrast inversion from Mazer's default white sidebar
- Custom **color palette**: Primary `#5b4cff` (indigo-violet), Accent `#00d4aa` (teal), with semantic danger/warning/success tones

### 2. Dark Mode System
- Full **light/dark theme toggle** using `data-theme` attribute on `<html>`
- Persisted via `localStorage` — survives page refresh and navigates between pages
- All colors, chart themes, badge backgrounds, and card surfaces switch correctly
- ApexCharts instances are **destroyed and re-rendered** on theme change to match palette

### 3. Data-Driven Components (from `data.json`)
All dashboard content is loaded dynamically via `fetch('assets/data/data.json')`:

| Component | Data Source Key |
|---|---|
| 4 Stat Cards | `stats` (revenue, users, projects, conversion) |
| Revenue vs Expenses Chart | `revenueChart.labels`, `.revenue`, `.expenses` |
| Traffic Donut Chart + Bars | `trafficSources` |
| Top Products Table | `topProducts` |
| Recent Transactions List | `recentTransactions` |
| Team Members Panel | `teamMembers` |
| Notifications Feed | `notifications` |
| Mini Stats Card | `stats` |

### 4. Sidebar & Navigation
- **Collapsible sidebar** — icon-only mode on desktop (70px), slide-in drawer on mobile
- **Mobile overlay** with click-to-close
- Active state highlighting per-page
- Notification badge counts from data
- User profile footer with initials avatar

### 5. Charts (ApexCharts)
- **Area chart** — Revenue vs Expenses (smooth curves, gradient fill, custom tooltips)
- **Donut chart** — Traffic Sources (custom center label, branded colors)
- **Bar chart** — Weekly Sessions (rounded bars)
- **Donut chart** — Device Breakdown
- **Heatmap** — User activity by hour × day of week
- All charts use **branded color tokens** and respond to dark/light theme

### 6. Interactive Features
- **Live product search** — filters the products table in real time as you type
- **Collapsible sidebar** — persists per session
- **Animated stat cards** — fade-in on load with staggered delays
- **Animated traffic bars** — width transitions on render
- **Animated counters** — smooth opacity/translate on stat values
- **Hover interactions** — cards lift, rows highlight, links animate
- **Responsive layout** — tested at 375px, 768px, 1024px, 1440px

### 7. Responsiveness
- Sidebar converts to **mobile drawer** below 1024px
- Stat cards go **2-column** on mobile (under 576px)
- Search bar hides on very small screens
- Table has horizontal scroll on overflow
- Touch-friendly tap targets

---

## Data Structure — `assets/data/data.json`

```json
{
  "company": { "name": "...", "tagline": "...", "logo": "..." },
  "stats": {
    "totalRevenue": 847250,
    "revenueGrowth": 12.4,
    "totalUsers": 24891,
    "usersGrowth": 8.7,
    "activeProjects": 142,
    "projectsGrowth": 5.2,
    "conversionRate": 3.68,
    "conversionGrowth": -0.3
  },
  "revenueChart": {
    "labels": ["Jan", "Feb", ...],
    "revenue": [52000, 61000, ...],
    "expenses": [38000, 42000, ...]
  },
  "topProducts": [ { "id", "name", "category", "sales", "revenue", "growth", "status" } ],
  "recentTransactions": [ { "id", "client", "avatar", "color", "amount", "date", "status", "type" } ],
  "teamMembers": [ { "id", "name", "role", "avatar", "color", "tasks", "projects", "online" } ],
  "notifications": [ { "type", "icon", "message", "time" } ],
  "trafficSources": [ { "source", "percentage", "color" } ]
}
```

To update the dashboard data, simply edit `assets/data/data.json` — no code changes needed.

---

## Setup & Running

### Option A — Direct Browser (Recommended for Review)

> ⚠️ The data.json fetch requires a local server (browsers block file:// AJAX). Use one of:

```bash
# Python (built-in)
python3 -m http.server 8080
# then open: http://localhost:8080

# Node.js (npx)
npx serve .
# then open: http://localhost:3000

# VS Code
# Install "Live Server" extension → Right-click index.html → "Open with Live Server"
```

### Option B — No Server (Fallback)
All pages include inline fallback data — if `data.json` fails to load, the dashboard still renders with embedded data. You can open HTML files directly in Chrome/Firefox and most content will display.

---

## Tech Stack

| Technology | Version | Usage |
|---|---|---|
| Bootstrap 5 | 5.3.3 | Layout, grid, utilities |
| ApexCharts | 3.49.0 | All charts |
| Bootstrap Icons | 1.11.3 | Icon set |
| Sora (Google Fonts) | — | Heading font |
| DM Sans (Google Fonts) | — | Body font |
| DM Mono (Google Fonts) | — | Numeric/code font |
| Vanilla JS (ES6+) | — | Data loading, rendering, interactions |

No build tools, no npm install, no compilation required.

---

## Project Structure

```
mazer-custom/
├── index.html              # Main dashboard page
├── analytics.html          # Analytics deep-dive page
├── products.html           # Products management page
├── auth-login.html         # Sign-in / authentication page
├── assets/
│   └── data/
│       └── data.json       # Central data source (JSON)
└── README.md               # This file
```

---

## Screenshots / Feature Summary

### Dashboard (`index.html`)
- 4 animated stat cards with trend indicators
- Revenue vs Expenses area chart (12 months)
- Traffic Sources donut chart + animated progress bars
- Top 5 products table with status badges
- Recent transactions with client avatars
- Team members with online indicators
- Live alert notifications feed
- Quick stats card with gradient background

### Analytics (`analytics.html`)
- KPI cards: Session duration, bounce rate, pages/visit, goal completions
- Weekly sessions bar chart
- Device breakdown donut chart
- Activity heatmap (7 days × 24 hours)

### Products (`products.html`)
- Searchable, filterable product table
- Inline edit and delete action buttons
- Category tags, revenue formatting, growth indicators

### Login (`auth-login.html`)
- Clean, centered auth card
- Demo credentials pre-filled
- Direct "Continue to Dashboard" bypass button
- Consistent dark mode support

---

## What This Demonstrates

- **Reading and modifying an existing codebase** — Mazer's HTML structure, class conventions, and layout patterns were studied and extended
- **Bootstrap 5 mastery** — grid system, utilities, responsive breakpoints, component customization
- **ES6+ JavaScript** — async/await, fetch API, template literals, array methods (map, filter)
- **Data binding** — all UI components driven by a central JSON file
- **CSS custom properties** — design token architecture enabling full theme switching
- **Responsive design** — mobile-first, tested across breakpoints
- **Third-party integration** — ApexCharts with dynamic theming and data binding

---

## License

Base template: [Mazer](https://github.com/zuramai/mazer) — MIT License by Ahmad Saugi (zuramai)  
Customization: MIT License — lasyagovindwar
