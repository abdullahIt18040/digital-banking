## project structure 
```
digital-banking-frontend/
├── public/                      # Static assets (images, icons, logos)
│   ├── logos/
│   ├── icons/
│   └── banners/
├── src/
│   ├── app/                    # App Router pages (Next.js 13+)
│   │   ├── layout.tsx          # Root layout
│   │   ├── page.tsx            # Landing page (public)
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── register/
│   │   │   └── page.tsx
│   │   ├── dashboard/          # Authenticated area
│   │   │   ├── layout.tsx
│   │   │   └── page.tsx
│   │   ├── accounts/
│   │   │   └── page.tsx
│   │   ├── transactions/
│   │   │   └── page.tsx
│   │   ├── payments/
│   │   │   └── page.tsx
│   │   ├── loans/
│   │   │   └── page.tsx
│   │   ├── profile/
│   │   │   └── page.tsx
│   │   └── api/                # (Optional: Next.js API routes)
│   │       └── auth/
│   │           └── route.ts
│   │
│   ├── components/            # Reusable UI components
│   │   ├── navbar/
│   │   ├── sidebar/
│   │   ├── card/
│   │   ├── button/
│   │   └── modal/
│   │
│   ├── features/              # Feature-based components and logic
│   │   ├── auth/
│   │   │   ├── hooks/
│   │   │   ├── services.ts
│   │   │   ├── types.ts
│   │   │   └── utils.ts
│   │   ├── accounts/
│   │   ├── payments/
│   │   ├── transactions/
│   │   └── loans/
│   │
│   ├── hooks/                 # Global custom hooks
│   ├── lib/                   # Helper files (axios instance, constants)
│   │   ├── axios.ts
│   │   ├── constants.ts
│   │   └── utils.ts
│   │
│   ├── store/                 # State management (Redux, Zustand, Recoil)
│   │   └── authSlice.ts
│   │
│   ├── styles/                # Global styles (globals.css, tailwind.css)
│   ├── types/                 # Global TypeScript types
│   └── config/                # App-level config (env config, routes)
│       └── routes.ts
│
├── .env.local                 # Environment variables
├── next.config.js             # Next.js configuration
├── tailwind.config.js         # Tailwind setup
├── tsconfig.json              # TypeScript config
└── package.json
```
