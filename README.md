# Future Fit Arc

Education intelligence platform unifying **Learner Compass**, **Teacher Catalyst**, **Parent Portal**, and **School Nexus**.

> Previously named **Future Fit Copilot**. Repository renamed to `DonBagSita/Future-Fit-Arc` with full commit history preserved.
> Internal engineering governance and development lifecycle are managed separately in [`DonBagSita/Arc-DOS`](https://github.com/DonBagSita/Arc-DOS).

## Product Pillars

- **Learner Compass** — Learner profiles, immutable psychometric assessment versions, roadmap milestones, Buddy AI guidance, and privacy controls (`src/screens/`).
- **Teacher Catalyst** — Educator dashboard, consented cohort insights, scoped learner invitations, and Teacher Copilot proposals (`src/screens/teacher/`).
- **School Nexus** — Institutional admin and school verification views (`src/screens/SchoolAdminScreen.tsx`).
- **Parent Portal** — Guardian-linked visibility gated by learner consent (`src/screens/ParentPortalScreen.tsx`).

## Current Technology Stack

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS v4, Lucide icons, Motion
- **Backend:** Express 4 (`server.ts`) run via `tsx` / Node
- **AI Integration:** `@google/genai` (server-side `GEMINI_API_KEY`)
- **Local Persistence (Prototype):** JSON ledger (`.data/futurefit-ledger.json`)

## Local Development

```bash
cp .env.example .env
# Set GEMINI_API_KEY in .env
npm install
npm run dev
```

## Notes & Known Roadmap Items

- Migrate `.data/futurefit-ledger.json` flat-file storage to PostgreSQL with versioned migrations.
- Split monolithic `server.ts` into modular domain routes/services.
- Upgrade password hashing to Argon2id/bcrypt and gate demo auth endpoints strictly to non-production environments.
- Add automated unit/integration test coverage.
- Align AI provider usage with centralized gateway governance tracked in Arc DOS.
