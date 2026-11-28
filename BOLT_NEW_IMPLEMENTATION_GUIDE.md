# PCEP Cricket v2 — Bolt.new implementation guide

## What this update fixes (plain English)

- **Team Captain access:** A captain can open draft lineups, pick the squad, choose captain and vice-captain, save the draft, and publish the lineup. A captain cannot delete the whole lineup or access admin-only deletion tools.
- **Guardian privacy:** A parent/guardian can only read attendance for the junior player linked to their account. The guardian portal only shows future fixtures where that junior player is actually in a published lineup.
- **Consent security:** A parent/guardian signs seasonal consent using a database function. A normal player cannot mark their own account as a guardian or sign consent directly.
- **Automatic awards:** The database awards a half-century, century, 3-wicket haul, or 5-boundary badge when match stats are saved. A unique database index prevents duplicate copies. Existing qualifying stats are checked when the migration runs, and a badge is removed if a corrected score no longer meets its threshold.
- **Weather accuracy:** Weather is labelled as a forecast for the event date, refreshes every 30 minutes, and no longer silently shows PCEP weather for an unrelated venue. An unknown venue or unavailable forecast is shown as unavailable instead of using misleading data.
- **Performance graph:** Hover or focus on a point in the scoring sparkline to see the match number and runs scored.
- **Dark mode:** The custom guardian, WhatsApp, status, and gradient cards now have dark-mode treatments.
- **WhatsApp group:** The Dashboard card has an actual link slot. The real group invite URL must be supplied by the club; the app does not invent one.

## Use it in Bolt.new

1. Open **bolt.new** and import/upload the updated project ZIP.
2. Let Bolt install the packages. Then ask it to run `npm run typecheck`, `npm run lint`, and `npm run build`. Resolve any environment-specific errors it reports before publishing.
3. Connect the project to the same Supabase project used by the existing app.
4. In Supabase, make a backup or use a staging project first. Open **SQL Editor**, paste and run the full contents of:
   `supabase/migrations/20261126160000_permissions_guardians_and_automatic_milestones.sql`
   Run it once. It adds the permissions and automatic-award trigger needed by the updated app.
5. In Bolt project secrets/environment variables, set:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - Optional: `VITE_WHATSAPP_GROUP_URL` (the real `https://chat.whatsapp.com/...` invitation link)
6. In the app's **Admin users** page, set a captain's title to **Team Captain**. Keep the core role as **Player** unless the person is also meant to have coach permissions. Link a junior roster player to each Parent / Guardian account.
7. Test with separate test accounts: one admin, one coach, one player, one team captain, and one guardian. Do not test all roles while signed in as the admin account.

## Copy/paste prompt for Bolt.new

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
