Camarillo Darts - Clean Production Build

This build includes:
- King Seat / finals logic fix
- Hot Dog Shop location
- Step 7 Hot Dog Shop Weekly Series
- Full PDF/Excel exports
- Step 1 player stat edit/clear controls
- Firebase auto-connect via firebase-config.js

Recommended deployment:
1. Upload all files to a GitHub repository.
2. Enable GitHub Pages on the main branch / root folder.
3. In Firebase Console, add your GitHub Pages domain under Authentication -> Settings -> Authorized domains if you later enable Auth.
4. In Firestore Rules, publish the included starter rules, then tighten them later if needed.

For now, the app should auto-connect to your Firebase project on load.


Step 6 payout logic:
- Player Pot = players × buy-in
- Bar matches player pot adds another full Player Pot when selected
- Mystery Out Base = players × Mystery Out per player
- Bar matches Mystery Out adds another full Mystery Out Base when selected
- Tournament Prize Pool = Total Pot − Honey Pot − Total Mystery Out Pot


V11 Clean Rebuild Notes
- Includes hotfix-v11.js already wired into index.html
- Load Weekly Series from Firebase falls back to tournamentByWeek
- Save Tournament to Firebase also saves Weekly Series
- Finalize Tournament uses corrected current function names


V12 True Rebuild Notes
- Weekly-series Firebase recovery is integrated directly into app.js
- Load Weekly Series from Firebase falls back to tournamentByWeek
- Save Tournament to Firebase also saves Weekly Series
- Finalize Tournament uses corrected function names
- Patches applied: save=1, load=1, finalize=1


V14 Team Points Notes
- Team placings keep player arrays in weekly series data.
- Each player in a placing receives the full placing points.
- Season leaderboard returns the original row structure expected by the UI.
- Patches applied: normalize=1, leaderboard=1


V15 Persistent Player Identity Rebuild Notes
- Weekly series now uses persistent player IDs for cumulative tracking.
- Existing legacy tournament player IDs are resolved via tournamentByWeek history.
- Loading weekly series canonicalizes old IDs to persistent IDs.
- Team placings award full points to each player in the placing.
- Save Tournament to Firebase also saves Weekly Series.


V18 Clean Minimal Fix Notes
- insert_getSeriesSelectablePlayers: patched
- replace_populateSeriesPlayerSelectors: patched
- replace_setSeriesPlacementValues: patched
- replace_loadSelectedSeriesWeekIntoForm: patched
- replace_loadWeeklySeriesFromFirebase: patched
- Base version: V15 persistent identity rebuild
- Goal: keep leaderboard working while restoring Step 7 saved week form hydration


V19 Top 4 Placement Remap Notes
- insert_remapSeriesPlayerIds: patched
- replace_setSeriesPlacementValues: patched
- replace_loadSelectedSeriesWeekIntoForm: patched
- replace_loadWeeklySeriesFromFirebase: patched
- Base version: V18 clean minimal fix
- Goal: remap legacy placement IDs to persistent/current IDs so Top 4 dropdowns preselect correctly


V20 Force-Select Saved Top 4 Notes
- insert_ensureSeriesSelectHasOption: patched
- replace_setSeriesPlacementValues: patched
- replace_loadSelectedSeriesWeekIntoForm: patched
- Base version: V19 top-4 remap
- Goal: if a saved Top 4 player is missing from the dropdown options, inject it and preselect it anyway


V21 Real Step 7 ID Fix Notes
- Fixed Step 7 Top 4 select IDs to match index.html.
- HTML uses series-place-*-a / series-place-*-b, not *-1 / *-2.
- template_id_slot_1_to_a: 1
- template_id_slot_2_to_b: 1
- literal_1_1_to_1_a: 0
- literal_1_2_to_1_b: 0
- literal_2_1_to_2_a: 0
- literal_2_2_to_2_b: 0
- literal_3_1_to_3_a: 0
- literal_3_2_to_3_b: 0
- literal_4_1_to_4_a: 0
- literal_4_2_to_4_b: 0
- replace_getSeriesPlayerSelectIds: 1


V21 Clean Rebuild: 3 Requested Changes
- index_player_db_dropdown: patched
- dom_player_db_dropdown: patched
- event_player_db_dropdown: patched
- insert_player_db_helpers: patched
- init_player_db_sync: patched
- rerender_populate_playerdb: patched
- save_playerdb_to_firebase: patched
- anti_rematch_loser_template: patched
- collect_week_current_players_only: patched
- autofill_only_current_players: patched
- Base version: V21 real Step 7 ID fix
- Added Player DB dropdown + Firebase sync for player database / stats
- Updated loser bracket first-round seeding to reduce quick rematches
- Weekly series 'other players' now limited to players actually in that night's tournament


V21 currentTournament Player DB Sync Fix
- replace_normalizer: patched
- replace_sync_function: patched
- refresh_alert: patched
- Player DB refresh now reads appState/currentTournament.playerDatabase first.
- Falls back to appState/playerDatabase only if needed.


V25 Change 2 + Change 3 + nested Firebase fix
- remove_async_async: 0
- nested_firebase_normalize_fix: 1
- sync_function_keeps_currentTournament_first: 1
- change2_anti_rematch_loser_template: 1
- change3_collect_week_current_players_only: 1
- change3_autofill_only_current_players: 0
- Base source: camarillo_darts_v21_currentTournament_playerdb_sync.zip
- Includes nested/double-wrapped currentTournament.playerDatabase normalization.
