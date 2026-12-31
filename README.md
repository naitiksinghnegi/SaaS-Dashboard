# Orbit — SaaS Analytics Dashboard

A responsive SaaS admin dashboard built with React, Vite, Recharts and Lucide icons. It includes an overview of revenue and subscription metrics, customer management, billing insights, and recent workspace activity.

## Features

- Dark, responsive dashboard layout with mobile navigation
- Revenue overview chart with monthly sample data
- KPI cards for revenue, customers, subscriptions and churn
- Recent activity feed
- Customer directory with live search/filtering
- Add customers through a modal (stored in the current app session)
- Export customer data to CSV
- Billing and subscription health overview
- Toast feedback for dashboard actions

## Tech stack

- React 18
- Vite 6
- Recharts
- Lucide React
- CSS

## Getting started

```bash
git clone https://github.com/naitiksinghnegi/SaaS-Dashboard.git
cd SaaS-Dashboard
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

## Build

```bash
npm run build
npm run preview
```

## Demo data and limitations

This is a front-end portfolio/demo project. Dashboard metrics and activity are illustrative sample data, not connected to a live billing provider or database. Customers added during a session are held in React state and are not synced to a backend or persisted after a full reload. CSV export is generated locally in the browser.

## License

MIT
