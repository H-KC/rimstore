# Digital Voucher Platform — Mauritania

Mobile-optimized Next.js marketplace selling digital gift cards (Snapchat+, Netflix, Google Play, PUBG UC) with manual receipt-upload payment via Bankily/Sedad.

## Tech Stack
- **Frontend:** Next.js (App Router), React, Tailwind CSS
- **UI:** shadcn/ui + Lucide Icons
- **Backend/DB:** Supabase (PostgreSQL, Auth, Storage)
- **State:** React hooks + Zustand

## Folder Structure
```
smail/
├── docs/           ← Documentation hub
│   ├── README.md
│   ├── project-overview.md
│   ├── tech-stack.md
│   ├── database-schema.md
│   ├── ui-guidelines.md
│   ├── skills-needed.md
│   └── implementation-plan.md
├── public/
├── src/
│   ├── app/        ← Next.js App Router pages
│   ├── components/ ← UI & business components
│   ├── lib/        ← Supabase client, utilities
│   └── styles/     ← Global Tailwind overrides
├── supabase/
│   └── migrations/ ← SQL migration files
├── .env.local
└── package.json
```

## Quick Links
- [Project Overview](project-overview.md)
- [Tech Stack](tech-stack.md)
- [Database Schema](database-schema.md)
- [UI/UX Guidelines](ui-guidelines.md)
- [Skills Needed](skills-needed.md)
- [Implementation Plan](implementation-plan.md)