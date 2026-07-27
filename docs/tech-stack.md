# Tech Stack — Handheld Haven

## Core Framework
| Technology | Version | Purpose |
|------------|---------|---------|
| Next.js | 14+ (App Router) | Full-stack React framework with server components |
| React | 18+ | Component-based UI with hooks & concurrent features |
| TypeScript | 5+ | Static typing across frontend and API routes |

## Styling & UI
| Technology | Purpose |
|------------|---------|
| Tailwind CSS 3.4+ | Utility-first styling with custom design tokens |
| shadcn/ui | Pre-built accessible components on Radix primitives |
| Lucide Icons | Consistent icon system |
| class-variance-authority | Variant-based component styling |

## Backend & Database
| Technology | Purpose |
|------------|---------|
| Supabase PostgreSQL | Relational database with RLS policies |
| Supabase Auth | Admin dashboard authentication (email/password) |
| Supabase Storage | Receipt image uploads (private bucket with signed URLs) |
| Supabase Realtime | Optional live order updates |

## State Management
| Technology | Purpose |
|------------|---------|
| Zustand | Lightweight global state (cart, user session) |
| React Hooks | Local component state (forms, UI toggles) |

## External APIs
| Service | Purpose |
|---------|---------|
| ExchangeRate-API | Live USD→MRU conversion for margin calculations |

## Development Tools
| Tool | Purpose |
|------|---------|
| ESLint + Prettier | Code quality & formatting |
| Husky + lint-staged | Pre-commit hooks |
| Vercel | Deployment & preview environments |
| GitHub Actions | CI/CD pipeline |

## Minimalist Premium Design Tokens
```json
{
  "colors": {
    "primary": "oklch(0.25 0 0)",        // Near-black
    "muted": "oklch(0.95 0 0)",          // Off-white
    "accent": "oklch(0.65 0.15 160)",    // Sage green
    "border": "oklch(0.9 0 0)"
  },
  "spacing": { "unit": "0.25rem" },
  "typography": {
    "sans": "'Inter', system-ui, sans-serif",
    "scale": "1.2"  // Minor third ratio
  },
  "radius": "0.5rem",
  "transition": "150ms ease"
}
```

## Version Constraints
- Node.js ≥ 20 LTS
- npm ≥ 10
- Supabase CLI ≥ 1.150