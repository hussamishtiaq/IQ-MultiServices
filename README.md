# 🏙️ IQ MultiServices

A Dubai real estate portal with a public property site and an admin CMS, built with Next.js and Supabase.

## 🚀 Project Status

The portal, admin CMS and lead workflow are built. Bulk email and WhatsApp messaging is implemented but not live yet: it stays in dry-run mode, with no scheduler, until the providers are set up.

## 🧱 Architecture Overview

```text
Visitor / Admin
   ↓
Next.js 14 App Router (pages + middleware guarding /admin)
   ↓
Route handlers (/api)
   ↓
Domain logic (lib/sales · lib/messaging · lib/purchase-costs)
   ↓
Supabase Postgres with Row Level Security
   ↓
Cloudinary (images) · Resend (email) · WhatsApp Cloud API
```

## 🔹 Features

**Public site**
- Property search for sale, rent and off-plan, with infinite scroll
- Area guides, developer and project pages
- Purchase-cost calculator, Golden Visa indicator, RERA permit details
- Reviews, lead forms, viewing booking and property alerts

**Admin CMS**
- Listings (including a bulk editor), areas, developers, projects and services
- Lead follow-up with round-robin agent assignment and viewings
- Review moderation, analytics dashboard, feature switches
- Messaging campaigns, inbox and contacts

## 📁 Project Structure

```text
├── supabase/
│   ├── schema.sql        # Base tables and policies
│   └── migrations/       # Numbered SQL migrations
└── src/
    ├── app/              # Public pages, /admin and /api
    ├── components/       # UI components
    ├── lib/              # Sales, messaging, costs, Supabase clients
    ├── types/            # Shared types
    └── middleware.ts     # Admin route protection
```

## ⚙️ Getting Started

```bash
git clone https://github.com/hussamishtiaq/IQ-MultiServices.git
cd IQ-MultiServices
npm install
cp .env.local.example .env.local   # fill in Supabase and Cloudinary
npm run dev                        # http://localhost:3000
```

In the Supabase SQL editor run `supabase/schema.sql`, then the files in `supabase/migrations/` in order. `0008_demo_seed.sql` is optional demo data.

## 🧪 Testing

```bash
npm test      # Vitest: purchase costs, messaging rules, sales logic, listing UI
```

## 🔮 Planned Features

- Map view for area pages
- ROI and rental yield calculator
- Buyer guide pages
- Arabic language support

## 🛠️ Tech Stack

Next.js 14 · React 18 · TypeScript · Supabase (Postgres, Auth, Storage) · Tailwind CSS · TanStack Query · Recharts · RevoGrid · Cloudinary · Resend · Vitest

## 📌 Notes

- Marketing messages require recorded consent, respect a Dubai sending window and honour opt-outs.
- The Supabase service role key is server-only.
- [CONTEXT.md](CONTEXT.md) documents the schema and domain rules.

## 👨‍💻 Author

**Hussam Ishtiaq** · [GitHub](https://github.com/hussamishtiaq)

## ⭐ Goal

A property platform a brokerage can run day to day, from listing to lead to viewing.
