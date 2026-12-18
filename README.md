# LearnHub — Student Learning Dashboard





## Project Structure

```text
learning-dashboard/
├── public/
│   └── screenshots/
├── src/
│   ├── app/
│   │   ├── dashboard/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── Sidebar.tsx
│   │   ├── CourseGrid.tsx
│   │   ├── CourseCard.tsx
│   │   ├── ActivityTile.tsx
│   │   ├── HeroTile.tsx
│   │   └── CourseSkeleton.tsx
│   └── lib/
│       └── supabase.ts
├── .env.example
├── package.json
└── README.md

## Features
- Dark mode Bento Grid layout
-  Staggered entrance animations with spring physics
-  Live course data fetched from Supabase
-  Skeleton loaders via React Suspense
-  Fully responsive (desktop, tablet, mobile bottom nav)
-  Learning streak indicator
-  Animated progress bars per course
-  Activity contribution graph

## Architecture Decisions

### Server vs Client Component Split
- **Server Components** (`CourseGrid.tsx`) — fetches course data directly from Supabase on the server. No API route needed, no data exposed to the client, faster initial load.
- **Client Components** (`Sidebar.tsx`, `CourseCard.tsx`, `ActivityTile.tsx`, `HeroTile.tsx`) — anything using Framer Motion, useState, or browser APIs must be a client component since animations run in the browser.

### Data Fetching
Course data is fetched in `CourseGrid.tsx` using the Supabase JS client inside an async Server Component. React `<Suspense>` wraps it with `CourseSkeleton.tsx` as the fallback, showing pulsing skeleton cards while data loads.















