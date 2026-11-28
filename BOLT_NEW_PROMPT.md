# Bolt.new prompt — PCEP Cricket v2

Paste this into Bolt after importing the project:

Use the project files as the source of truth. Please complete and verify the PCEP Cricket v2 fixes already represented in this codebase. Keep the existing brand, pages, data, and overall layout; do not redesign the app or remove working features.

1. Inspect `src/App.tsx`, `src/lib/weather.ts`, `src/index.css`, and the Supabase migrations. Keep stat entry and stat editing restricted to core `coach` and `admin` roles. Keep admin-only destructive actions admin-only.
2. Confirm the new `can_manage_lineups()` database helper and RLS policies allow core coaches/admins and users titled `team_captain` to read drafts, create/update/publish lineups, and replace player-selection rows. Confirm captains cannot delete the parent `team_lineups` record or get other admin permissions. Preserve captain and vice-captain selections for roster-only players and linked login players.
3. Confirm a guardian can read attendance only for the single roster player linked on their own profile. Confirm the guardian consent button calls `sign_guardian_season_consent()` and that consent columns cannot be updated directly by authenticated clients. Confirm the guardian portal only lists future matches where the linked junior has a row in a published lineup. Do not fall back to club-wide fixtures.
4. Confirm milestone awards are created in Postgres after insert/update of match stats. Keep the thresholds: 50–99 runs = half-century, 100+ = century, 3+ wickets = wicket haul, and 5+ fours/sixes combined = boundary blitz. Keep duplicate badge codes blocked by the unique partial index. Do not re-add frontend-only award creation.
5. Confirm Open-Meteo geocoding and forecast handling are resilient. Weather labels must say forecast, show the event date and venue, refresh from cache after 30 minutes, and never show a hard-coded PCEP forecast for a different/unknown location. Show an unavailable message when the venue cannot be resolved or the event is outside the forecast window.
6. Keep the sparklines accessible with hover/focus values, preserve the boundary-percentage bars, and finish dark-mode contrast for custom cards, gradients, forms, badges, and text.
7. Keep the WhatsApp card. Read the group link from `VITE_WHATSAPP_GROUP_URL`; if it is not set, display a clear message asking the member to request the official invite. Do not invent or hard-code a WhatsApp invite URL.
8. Run `npm run typecheck`, `npm run lint`, and `npm run build`. Fix all genuine code issues you find. Do not claim the Supabase policies work unless the migration has actually been applied to the connected Supabase database. Summarize which checks passed and which still need a manual Supabase test.

Important: never place a Supabase service-role key in browser code or a `VITE_` variable. Only the Supabase project URL and anon/publishable key belong in the frontend environment.
