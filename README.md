# Masar

Teacher recruitment platform frontend for schools, teachers, and admins — role-based dashboards, intro-video teacher profiles, and selection workflows.

**Live:** https://masar-tau.vercel.app

**Backend:** [masar-backend](https://github.com/Emshaty68/masar-backend)

## My role

I built this frontend, including the role-based screens and the flows that connect teachers, schools, and admins to the Masar API.

## Stack

- Next.js (App Router) with React 19 and TypeScript
- Tailwind CSS 4 with shadcn-style components (class-variance-authority, clsx, tailwind-merge, Radix Slot)
- Zustand for client state
- Axios for API requests and js-cookie for cookie handling
- Lucide icons and React Hot Toast notifications

## Key features

- Separate experiences for Admin, Teacher, and School roles
- Teacher profiles built around intro videos
- Selection workflows for reviewing and progressing candidates
- Dashboard-style interfaces for managing recruitment activity
- Toast feedback for actions across the platform

## Technical highlights

- Modeling three distinct roles in one Next.js app while keeping navigation and screens consistent.
- Presenting intro-video profiles as a first-class part of candidate review, backed by the API's video upload and streaming.
- Keeping client state small and explicit with Zustand, with Axios handling communication with the backend.
- A reusable component layer built on Tailwind utilities and variant-driven styling.

## Local setup

```bash
git clone https://github.com/Emshaty68/masar.git
cd masar
npm install
```

Create a local `.env.local` file pointing at the Masar API (placeholder only — never commit real values):

```bash
NEXT_PUBLIC_API_BASE_URL=https://your-api.example.com
```

Run the development server, then open http://localhost:3000:

```bash
npm run dev
```

Other scripts from `package.json`:

```bash
npm run build  # production build
npm run start  # start the production server
```
