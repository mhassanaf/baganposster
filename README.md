# POSSTER Tournament Dashboard

A tournament dashboard for organizing teams, generating knockout brackets, and following match results across sports. [Open the application](https://baganposster.vercel.app).

| Feature | What it does |
| --- | --- |
| Brackets | Generates knockout pairings from seed order and handles byes. |
| Groups | Lets organizers assign teams and record scores. |
| Standings | Calculates basketball standings using FIBA points rules. |
| Export | Exports bracket data to CSV for reporting. |

## Run locally

Use Node.js 20.9 or later and npm.

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The project uses Next.js, TypeScript, and Supabase. Shared state uses the `posster_states` table. Dashboard administration requires a configured server-side `AUTH_SECRET`; use your own Supabase project and access policies when deploying a copy.

## Source map

- [Sports dashboard](src/app/components/SportsDashboard.tsx) handles tournament configuration and results.
- [Bracket visualization](src/app/components/BracketView.tsx) renders the knockout rounds.
- [Standings table](src/app/components/StandingsTable.tsx) presents the group results.
