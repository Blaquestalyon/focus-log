# Decisions

Each entry records what was decided and WHY, so a future reader can check whether the reason still holds.


## 2026-10-09 — Data model

- **The schema migration is written to be re-runnable** (`create … if not exists`, `create or replace`, drop-then-create for triggers and policies).
  *Why:* it is applied first through the platform's migration tool, and the deploy's pre-deploy command (`supabase db push`, blueprint §10) may apply the same file again if the tool did not record it in Supabase's migration history. Re-running must be harmless. *Still holds while:* migrations are applied by more than one path.
- **The owner's account was created by the seed SQL** (a row in `auth.users` + `auth.identities`, email confirmed, empty password) rather than by `auth.admin.createUser`.
  *Why:* the data-model step runs before the app exists and without the service-role key; the result is the same account the blueprint describes (confirmed, no password, owner sets it through the emailed link). The app's own `npm run seed` script (build phase) uses `auth.admin.createUser` and skips the owner when the email already exists. *Re-check if:* Supabase changes the shape of `auth.users` / `auth.identities`.
- **Names are trimmed by a small database trigger** (`fl_trim_name`) as well as by the API.
  *Why:* §3 says names are "stored trimmed"; the trigger guarantees it whatever writes the row.
- **Grants are narrower than "all four to authenticated" on three tables:** `email_log` is select-only for `authenticated`, and `user_settings` / `timer_state` are select+update.
  *Why:* §3 gives those tables no insert/delete policies for the owner (T-S3 requires `authenticated` cannot write `email_log`); RLS already blocks it, the grants make it explicit.
- **Internal helpers** `fl__lock_state`, `fl__run_closed_seconds` and `fl__iso` sit beside the `fl_timer_*` functions, with the same execute rights.
  *Why:* each timer function needs the same lock-and-check and the same run sum; `fl__iso` gives every timer view one ISO 8601 UTC format with milliseconds.
- **Remove example data deletes every session still marked as an example, including example sessions on a task that has been claimed.** The claimed task and project stay, carrying only the owner's real time.
  *Why:* §3/§6 say removal deletes "the rows that are still examples"; a claim converts the task/project, not the sample sessions under it.
- **Supabase Auth settings are not a database migration.** Sign-ups off, minimum password length 10, OTP expiry 3600s and the Site URL (§10 step 2) are set during wiring against the live URL.
  *Why:* they live in Supabase Auth's project config, not in SQL.
- **A local database test** (`tests/db/`) runs the migration and the seed twice on a throwaway Postgres with a stand-in for Supabase's `auth` schema and roles, then exercises every timer transition, the five-second and 24-hour rules, Undo, example claims and removal, delete-all, and the access rules for a second user and `anon`.
  *Why:* the timer functions are the app's primary objective (§1); they are proven before anything is built on them.
- **The live database was rebuilt once, on 2026-10-09, to exactly the committed migration** (`supabase/oneoff/2026-10-09-rebuild-from-draft.sql`, kept for the record; it is NOT a migration and must never be moved into `supabase/migrations`).
  *Why:* an earlier build session had created the tables from a draft schema that was never committed. The committed migration only creates tables that are missing, so it landed on top of the draft tables and left a hybrid (draft constraints, a second new-user trigger, a stray function). A read-only check confirmed the database held only example rows and the owner's unused account, so the tables were dropped and recreated from the committed migration, keeping the owner's login, then re-seeded. A follow-up check confirmed one new-user trigger, no draft leftovers, the owner's login with its email identity, and the expected example rows. *Lesson:* a "create if missing" migration can't repair a database built by something else. Check what a database already holds before trusting it.
- **The seed also repairs the owner's login record** (empty instead of NULL token fields, an email identity row) whenever it runs.
  *Why:* the owner account was first created by the earlier session in an unknown way, and Supabase's sign-in service fails on NULL token fields and needs an email identity for the set-password link.

## 2026-10-09 — Build

- **Next.js 15 `instrumentation.ts` starts the scheduler; its state lives on `globalThis`.**
  *Why:* §8 puts the loop inside the web process. Route handlers and the boot hook can be bundled separately, so the heartbeat that `/api/health` and System status read must be shared through `globalThis`, not a module variable.
- **Middleware runs on the Node.js runtime** (`runtime: 'nodejs'`, stable in Next 15.5).
  *Why:* it reads `SUPABASE_URL`/`SUPABASE_ANON_KEY` at request time; the Node runtime reads environment variables at runtime rather than at build time.
- **A read-only view `session_rows` (security_invoker) and a service-role function `fl_email_log_claim`** were added in a second migration.
  *Why:* History's search must match the task name OR the project name in one query, and the exactly-once email insert needs `ON CONFLICT … WHERE is_example = false`, which the REST layer cannot express. The view runs with the caller's RLS.
- **`GET /api/sessions/:id` was added** (not listed in §7).
  *Why:* History's `?session=<id>` deep link (T-H8) must open the Edit dialog for a session that may not be on the first page. It is read-only, signed-in only and RLS-scoped.
- **`POST /api/timer/start` may include `unarchived: true`** in its timer view.
  *Why:* F3 requires the toast "Unarchived Invoice prep." when starting by name revives an archived task; the client needs to know that happened.
- **Password-link retries generate a fresh link.**
  *Why:* §8 retries failed sends after 5 and 30 minutes; the original one-time token cannot be recovered from the log (links are never stored), so a retry asks Supabase for a new one.
- **Rate limits use a sliding window** rather than a token bucket.
  *Why:* §6 states limits as "N per window"; a sliding window gives exactly "the 11th attempt in 15 minutes answers 429" (T-A2, T-S8) and "5 test alerts per hour" (T-P9).
- **`npm run migrate` uses `supabase db push --db-url … --include-all`.**
  *Why:* the live database was first built through the platform's migration tool, so Supabase's migration history is empty; `--include-all` lets the first deploy apply (harmlessly re-apply) both re-runnable migrations and record them.
- **Copy the blueprint does not pin, filled in plainly** (to confirm with the owner at review): the duplicate-task message ("You already have a task called "X" in <project>."), toasts after deleting a project or task ("Deleted X."), "Project updated." / "Task updated." / "Created X." for task creation, the Tasks tab's filtered-empty state ("No tasks match." / "Try a different word or project."), the project delete body when it has no tasks, and a short description line under "Delete all tracked data".
  *Why:* every async outcome needs a visible result (design standards); these follow the voice of the nearest specced copy.
- **Build-time dependencies are in `dependencies`.**
  *Why:* Railway installs with `NODE_ENV=production`, which skips devDependencies; TypeScript, Tailwind and `tsx` (for `npm run seed`) must be present for `npm run build` and the scripts. Test-only tools stay in devDependencies.
- **App icons are generated before every build (`prebuild` runs `scripts/icons.ts`) and are not committed.**
  *Why:* the platform's push path carries text files only, so the PNGs cannot reach the repo; rendering them from the brand mark at build time gives the deploy the same three files. *Re-check if:* binary files can be pushed — then committing them removes a build step.
- **The boot work lives in `src/instrumentation-node.ts`, imported from `instrumentation.ts` only inside the `NEXT_RUNTIME === 'nodejs'` check.**
  *Why:* with an early `return` instead, `next dev` also bundled the scheduler (and web-push) for the edge runtime and failed with "Can't resolve 'http'". Production builds were unaffected, but `npm run dev` must work for whoever maintains the app.
- **The build was clicked through against a local stand-in of Supabase** (embedded Postgres + the official PostgREST and Supabase Auth server binaries behind a small gateway), with the same migrations and seed.
  *Why:* the platform never hands the owner's database keys to the build sandbox, so this is the only way to exercise signed-in screens before deploy. It is evidence about the code, not about the live project — the deployed app is still checked against the real database at deploy.
- **The lockfile is not in the repo; every direct dependency is pinned to an exact version in `package.json` instead.** *(Superseded — see "QA fix round 1": the lockfile is now committed; the exact pins stay.)*
  *Why:* the platform's push path takes file contents as text the agent writes out, and `package-lock.json` is ~200 KB of integrity hashes — a single mistyped character would make every deploy's install fail. Exact pins keep the tested versions of everything the app imports; a clean install + build from the pinned file (no lockfile, production mode) was run and passed on 2026-10-09. Indirect dependencies still resolve fresh within their own ranges. *Re-check if:* the repo can be pushed with git directly — then commit the lockfile and keep the pins.

## 2026-10-09 — Optimization pass

Same behavior, same look, same checks — fewer ways of saying them. From a clean install (dependencies unchanged throughout), `npm run build`, `npm run lint` (token lint + type check), the 39 unit tests and the database test passed before the pass and before each push, and the app booted; an old-vs-new comparison of the date labels, clipped seconds, Reports and the Monday summary on 12,180 random inputs found no differences.

- **Consolidated (API):** one path-id check (`assertId`) for every `[id]` route; one task-exists check (`assertTaskExists`) for Add time and Edit session; one 24-hour error (`sessionTooLong`) for the range check and both database-check catches; shared field rules for email address, new password, task name and project name (the name rules now use `TASK_NAME_MAX` / `PROJECT_NAME_MAX`); one recent-email count (`recentEmailCount`) for the password-link and test-email limits; `MSG.badRequest` / `MSG.tooManyAttempts` instead of repeated copies of that wording; one in-file copy of each "has logged time, so it can't be deleted" message. Every check, status code, field and message is unchanged.
- **Consolidated (shared):** `elapsedSeconds` and `rowEndMs` in `lib/time` replace 14 inline copies of "whole seconds since start, never negative" across the API, Reports, the Monday summary, Today, History and the timer, and 4 inline copies of "when this row ends" in Reports and the Monday summary (`rowEndMs` moved there from `lib/server/rows`). `formatDateStr` / `formatDayLong` share one builder. `useReducedMotion` is `useMediaQuery` with its query. The scheduler builds the reminder email, the running-session column list and the 10-minute claim time once each.
- **Removed (nothing used them):** `isDefaultFilters`, `resetBuckets`, the `SupabaseClient` re-export in `lib/server/history`, the `addMonths` re-export in `lib/report-core`, `DialogTrigger`, `DialogFooter`, `PopoverClose`; a Stop-at error branch identical to the one after it; a History sort-header ternary whose two branches were the same.
- **No files stubbed.**
- **Seen and left alone:** the set-password link is built in two places (password-link route and scheduler retry) with different failure handling (the route logs, the retry gives up quietly). "Pop-up alerts aren't set up yet." is written in two routes, `push.ts` and `status.ts` (the latter two load outside the request helpers). The scheduler's elapsed time has no zero floor, unlike the shared helper, so it keeps its own. History's filter UUID pattern is looser than the zod `uuid` check, so swapping it would change accepted input. Client forms repeat some server copy (password and name rules) for instant feedback in the browser; sharing it would need a new client/server module. `@radix-ui/react-visually-hidden` is in `package.json` but nothing imports it — left in place (dependency list and lockfile untouched).

## 2026-10-09 — Optimization pass (second)

Same behavior, same look, same checks. Dependencies unchanged (installed from the pinned `package.json`). Before each push: `npm run build`, `npm run lint` (token lint + type check), the 39 unit tests and the database test passed, and the app booted and answered its sign-in page, health check and a signed-out API call as before. An old-vs-new comparison of Reports (800 random week/month cases across six time zones) and the Monday summary (400 cases) found no differences.

- **Consolidated (server):** the two new-password checks (account and set-password link) now share one "password is the email address" check and the shared `MSG.passwordTooShort` / `MSG.passwordIsEmail` copy. "Keep task names under 80 characters." is one constant (`TASK_NAME_TOO_LONG`) used by the task-name rule, by-name task lookup and Start. Add time / Edit session's missing-task message now reads the same §6 timer copy (`TIMER_ERRORS.FL_TASK_NOT_FOUND`). The duplicate-project message (`duplicateProjectError`) and "That project no longer exists." (`projectGone`) are written once each beside their route helpers. The reminder-threshold message in Settings is written once. "Pop-up alerts aren't set up yet." is one constant in `lib/server/push` (two routes, the alert sender, System status). "Email isn't set up yet." is one constant in the Postmark module. The push list's own "strip the [code] prefix" copy now uses the email module's `humanError`. `storePushError` builds on `storeError`. `ilikeContains` builds on `ilikeExact`. The signed-in route wrapper decides "is this a change request" once. In History's list, one paging tail serves both sort orders (the pinned running row still takes no paging slot).
- **Consolidated (shared):** `rowSeconds` in `lib/time` replaces three copies of "stored duration, or time since start while running" (data summary, project list, task list). `clipRowSeconds` replaces five copies of "this row's seconds inside a period" (Today, Reports ×3, Monday summary days). Reports and the Monday summary use the existing `dayRange` and `exactShare` instead of re-deriving them. A no-op `addDays(…, 0)` and a redundant branch in `isValidTimeZone` removed.
- **Consolidated (client):** one sign-in redirect for a signed-out answer (`signInRequired`) in the request helper (normal calls and downloads). The timer's "Under 5 seconds — nothing logged." toast and its fallback network error are each written once.
- **No files stubbed.**
- **Seen and left alone:** a few small repeats sit in large screen files (Settings, Your data, the task and session dialogs): the browser-side password-length check and "The two passwords don't match." (Settings and the set-password form), the "A, B and C" name list (Your data card and the remove-examples dialog), and two `ApiError ? message : messageOf` expressions that equal `messageOf` alone. They are left for a change that edits those files anyway, because the platform's push path rewrites a whole file from text and a 600–700-line file for a two-line tidy-up is the bigger risk. The local-storage key for the alert-prompt dismissal is written in both the Timer and Settings. Duplicates noted in the first pass still stand (set-password link built in two places with different failure handling; scheduler elapsed time has no zero floor; History's looser UUID filter; client forms echo server copy). `@radix-ui/react-visually-hidden` is still unused but stays in `package.json` (dependencies and lockfile not touched).

## 2026-10-09 — QA fix round 1

- **The lockfile is now committed** (this replaces the build-phase entry "The lockfile is not in the repo").
  *Why:* §10's build command is `npm ci && npm run build`, and `npm ci` refuses to run without a lockfile (QA, deploy-build-npm-ci-lockfile). Without one, every install also re-resolves indirect dependencies, which is how mismatched copies of a module end up side by side. The old reason (the text-only push path makes a ~200 KB file of hashes risky to carry) still holds for npm's full file, so the committed `package-lock.json` is npm's own lockfile with the per-package `resolved`, `integrity`, `license`, `funding`, `engines` and `deprecated` fields removed, written one package per line (~65 KB of names and versions). Proven before pushing: `npm ci` from it installs exactly the same tree as from the full lockfile (every package placement compared), and a clean `NODE_ENV=production npm ci && npm run build` passes. npm still checks each downloaded package against the registry's published checksum. *Re-check if:* the repo can be pushed with git directly — then commit the full file npm writes.
- **Two devices pressing Start at the same moment get the "may have changed on another device" message, not a server error.**
  *Why:* the waiting call closes the winner's brand-new session at its own (earlier) transaction time, which the database rejects (`sessions_end_after_start`). The data was always safe; only the message was wrong. The API now treats that rejection, raised inside a timer function, like the other race signals (§5 F19). No database change was needed.
- **Dialogs: the Close (X) button is last in the tab order** (still drawn top-right), and a dialog with nothing to fill in focuses itself.
  *Why:* Radix focuses the first focusable element on open; when that was Close, its tooltip opened on focus and took the first Esc (§4: Esc closes the topmost layer). **A dialog opened from a ⋯ menu returns focus to that ⋯ button** when it closes, because the menu item that had focus no longer exists by then.
- **Popovers and selects opened inside a dialog sit one layer above the dialog** (`--z-dialog` + 1); everywhere else they keep `--z-dropdown`.
  *Why:* the §2 z-index list has no "popover in a dialog" layer, and at `--z-dropdown` they opened beneath the dialog's backdrop and could not be clicked (T-D4, F10).
- **Hit areas:** switches keep their 24px track inside a 40px (44px on phones) target; segmented-control segments are 40px (44px on phones); the sidebar mini-timer is at least 40px (44px in the phone drawer) and the phone top-bar pill is 44px.
  *Why:* T-X5 / §4 minimum target sizes.
- **Muted text inside the help dialog, the shortcuts dialog and the palette is secondary text instead**, and the help dialog's link is always underlined.
  *Why:* §2 allows muted text only on surfaces no lighter than `--color-surface-raised`; these sit on the overlay surface, where muted measures 4.2:1.
- **History's Task column shares the leftover width 2 : 1 with Project** (Project capped at its old 176px).
  *Why:* at tablet width (768–1023px) the fixed columns left the task name about 40px; the table itself must stay a table from 768px (§4).
- **Turning off sign-ups is the owner's step in the Supabase dashboard** (T-A7).
  *Why:* it is a Supabase Auth project setting, not SQL, and none of the build tools can change it. The owner was asked to do it during this fix round; until confirmed, it stays on the wiring checklist.

## 2026-10-09 — Deploy (reconciled before going live)

**Adopted into the blueprint** (each already worked as built; the plan now says what ships):
- `TimerView.unarchived`, `GET /api/sessions/:id`, sliding-window rate limits, the Close (X) button and focus return, secondary text on overlay surfaces, the popover-in-dialog layer, and the copy listed under "Build" that the plan did not pin (project/task delete and save toasts, duplicate-task message, Tasks "No tasks match." state, the danger-zone description line). Edited in §2, §4, §6, §7 and §10.
- **`APP_URL` falls back to Railway's `RAILWAY_PUBLIC_DOMAIN`** (`https://` + domain) when unset.
  *Why:* the public address is generated during provisioning, after the variables are chosen, and the app refuses to start without an address (same-origin check, email links). Using Railway's own variable removes a hand-copied value that could drift. `APP_URL` still wins when set (for example after a move to a custom domain, which also needs the Supabase Site URL and every browser's alert sign-up redone, §8).
- **Railway settings are in `railway.json`** (Railpack build: `npm ci` from the lockfile, then `npm run build`; start `npm run start`; pre-deploy `npm run migrate`; health check `/api/health`, 300s; restart on failure; one replica; no sleeping).
  *Why:* §10's pre-deploy migration and "app sleeping off" are service settings the provisioning tool does not take; config as code applies them on every deploy.
- **The first pre-deploy `npm run migrate` re-applies both migrations once.**
  *Why:* the live database was built through the platform's migration tool, so it has no Supabase migration-history table (checked 2026-10-09: the view, the claim function and every column are present; no history). Both migrations are re-runnable; locally, `supabase db push --include-all` against a copy with the history removed applied both, kept all rows and recorded them, and a second run reported "up to date".
- **`GET /health` was added** (public, answers `{"ok":true}` while the process is up).
  *Why:* the platform's deploy step refuses to provision an app without a `/health` route. It reveals nothing; the full check (database and background checks) stays at `/api/health`, which Railway's deploy health check uses (§10).
- **`npm run migrate` skips (exit 0, with a log line) when `SUPABASE_DB_URL` is unset.**
  *Why:* the platform cannot supply `SUPABASE_DB_URL` (provisioning refused it: not among the owner's connected keys), and the pre-deploy step would otherwise fail every deploy. The live database is already complete (checked 2026-10-09), and schema changes are applied through the platform's migration tool, which verifies row-level security. With the URL set, the step behaves exactly as §10 describes (proven locally: up to date → 0; wrong password → 1). *Re-check if:* the owner adds the session-pooler connection string — then every deploy applies its own migrations.

**Known issues shipping now**
- **Deploys do not run migrations by themselves** until `SUPABASE_DB_URL` is set on the host (see above). Any future schema change must be applied through the platform's migration tool before the code that needs it is pushed.
- **Sign-ups are still allowed on the Supabase project (T-A7)** until the owner turns off "Allow new users to sign up" in the Supabase dashboard. It is a Supabase Auth project setting that none of the build tools can change. The owner was asked twice during the fix round with no answer yet; it is first on the wiring checklist, together with minimum password length 10, OTP expiry 3600s and the Site URL. Until then, anyone who knew the project's address could create a login; the app's data stays private to each login (row-level security), but a stranger's account could use the app and its scheduler emails.
- **Fix-round changes not yet re-tested by QA:** the fifteen QA fixes (pushes 3d437a6 → fe09dcb) passed the testers' own scripts against the local stand-in, but no QA round ran on that snapshot before deploy.
- **Hydration warning #418** seen once in the first production click-through (see PROGRESS "Watch in QA"); not reproduced since.

## 2026-10-09 — Wiring (review round 1)

- **The clock shrinks to fit its row instead of being cut off** (owner's choice, asked with two options: "Shrink the clock to fit" vs "Move the labels under the clock").
  *Why:* the owner's first live look showed the last digit clipped. Measured: at every width from 768px the §2 clock size plus the two flanks (160 + 176 + gaps) is wider than the stage, so the clock's box shrank and the gold fill stopped short of the text (1440px: 590 of 605px; 1024px: 254 of 474px), and a run past 10 hours adds a digit. The font size is now `min(§2 size, row width ÷ text width)`, using a container query on the stage (`--size-clock-flanks` 400px; `--clock-ems-short` 4.3 for H:MM:SS, `--clock-ems-long` 4.9 for HH:MM:SS), plus a 0.05em end pad so the last digit's ink sits inside the fill. Verified locally at 360, 800, 1024, 1092, 1280 and 1440px: the clock's box equals its text width everywhere. Consequence of that choice: on tablet-width windows the clock is smaller than the §2 minimum of 64px (about 48px at 800px, 59px at 1024px).
- **Your part delivered** (Supabase sign-ups off, minimum password 10, OTP 3600s, Site URL; Postmark sender check; set password). The owner then signed in and started a timer on the live app, which proves the set-password email and sign-in work.
- **Sign-ups are off** (T-A7 resolved): the owner confirmed "Allow new users to sign up" shows off in the Supabase dashboard. The other Auth settings in that checklist (minimum password 10, OTP 3600s, Site URL) were in the same steps but not separately confirmed.
- **Pop-up alerts: verified on the live app in Edge** (Allow alerts, then Send a test alert appeared). In the owner's Chrome "Work" profile, the browser's own push registration fails ("This browser couldn't turn on pop-ups"), while the app's side checked out (alert keys configured, the owner's account can save a browser; database grants and policies confirmed). The cause is outside the app (profile policy, network or VPN blocking Chrome's push service); no code change. The reminder email covers that browser.
- **Review question:** the owner looked around and reported nothing missing ("everything looks and works good").

## 2026-10-23 — Next.js 15.5.28 for published security advisories

- **`next` 15.5.27 → 15.5.28**, still pinned exactly.
  *Why:* 15.5.27 is covered by GHSA-p3m5-59mp-jv5r (high, 2026-10-22: denial of service in App Router apps that use Server Actions — this app has none) and GHSA-2464-fhr4-w9xw (critical, 2026-10-22: image optimisation through a `sharp` below 0.35.5 — this app's `sharp` is already 0.35.5); 15.5.28 has no published advisory. Checked: `npm ci` with npm 10.9.9, `npm run typecheck`, `npm test`, `npm run build` (its `prebuild` icon step runs `sharp`). `npm run lint` reports three raw pixel values at `src/components/ui/form.tsx:93`, a file this change does not touch.

## 2026-10-24 — postcss, zod and vitest for published security advisories

- **Next.js's bundled `postcss` replaced by the app's own, through `overrides`; the app's `postcss` 8.5.29 → 8.5.31, still pinned exactly.**
  - *Why:* `next` 15.5.28 bundles postcss 8.4.31 at `node_modules/next/node_modules/postcss`. That copy is covered by four advisories: GHSA-6g55-p6wh-862q and GHSA-r28c-9q8g-f849 (high), and GHSA-qx2v-qp2m-jg93 and GHSA-fxqj-rqcc-2cmp (moderate).
  - npm's only offered fix is Next 16. The override (`"postcss": "8.5.31"`, which npm requires to equal the direct spec) removes the nested copy instead.
  - The app's own copy goes to 8.5.31 because vitest 5's `vite` requires `^8.5.30`.
- **`zod` 4.6.5 → 4.6.7** (GHSA-mrhx-c7xc-m3w5, high, `< 4.6.6`).
- **`vitest` 3.2.7 → 5.0.5** (dev). vitest 3 brings `tinypool` with GHSA-5gmw-xhrv-c9v3 and GHSA-85c8-ppgw-ccpr (critical), and `@vitest/mocker` with two moderate advisories. vitest 5 drops tinypool. `vitest.config.ts` needed no change.
- *Checked:*
  - `npm ci` with npm 10.9.9;
  - `npm audit` reports 0 with and without dev;
  - `npm run typecheck`, and `npm test` (39 tests, as before);
  - `npm run build`, with the compiled CSS byte-identical to `main`;
  - `npm run lint` reports the same three raw pixel values at `src/components/ui/form.tsx:93` as on `main`.

## 2026-11-04 — The violet-and-gold restyle and the welcome screen

- **The look moves from "broadcast booth after hours" to the owner's Focus Log feature image** (owner's direction: *"i need the style and aesthetic to be more like this feature image … dull and boring is out. let's make this more lively and dynamic."*).
  - *What changed:* indigo-violet neutrals; every card is a frosted glass panel with a violet under-glow; the Timer stage, Reports total card, sign-in card and welcome art carry a gold edge and halo; primary buttons glow gold; the running clock is moonlit lavender-silver over a violet-and-gold pool; the on-air dot and info icon move from cyan to violet; radii go 4/8px → 8/16px; the screen sits in a lit, slowly drifting room; panels rise in, sparkles twinkle. Settings card titles and the Reports "By day" title take the gold lettering, and "Today" becomes a gold eyebrow. §2 and §4 rewritten to match; every new colour a component uses is a token in `src/styles/tokens.css` (the room, sweep and light-pool gradients sit inline in `src/styles/globals.css`).
  - *Why the old NEVER list changed:* it banned purple gradients, frosted glass, radii above 8px and glow — exactly what the owner asked for.
- **Sign-in becomes a welcome screen:** the owner's feature image (`public/brand/welcome.webp`) sits beside the sign-in card from 1024px and above it on smaller screens. The card's heading is now "Welcome back" / "Sign in to your personal workspace." (was "Focus Log" / "Sign in to your timer."), because the art already carries the name. `/brand/` is added to the public paths so the image loads before sign-in.
- **Not changed:** the two emails keep their navy-to-blue header band; no screen layout, label (other than the sign-in heading), behaviour or data changed.
- *Checked:* the token lint adds no raw values (it still reports only the existing `form.tsx:93`), `tsc` and `npm test` (39) pass, `npm run build` passes; contrast re-measured for every text colour on every surface (all AA); the welcome screen at 375, 800 and 1440px; Timer, Reports, History and Settings at 1440px and Timer at 375px, on local sample data.

## 2026-12-27 — Next.js 15.5.31 for published security advisories

- **`next` 15.5.28 → 15.5.31**, still pinned exactly.
  *Why:* 15.5.28 is in range of the advisories Next.js published on 2026-12-15, five of them high, fixed in 15.5.31 (https://github.com/vercel/next.js/security/advisories). Which of them reach this app was not assessed. Checked: `npm run typecheck`, `npm test`, `npm run build`. `npm run lint` still reports only the three raw pixel values at `src/components/ui/form.tsx:93`.

## 2026-12-28 — Next.js 16.5.3

- **`next` 15.5.31 → 16.5.3**, still pinned exactly (Jay: "Yes, start").
  *Why:* Next.js publishes security releases for version 15 only through 2027-01-31 (https://nextjs.org/support-policy).
- **`src/middleware.ts` is now `src/proxy.ts`, and its function is `proxy`.** The rules in it are unchanged.
  *Why:* version 16 renamed the file and deprecates the old name. `proxy` always runs on Node.js, so `runtime: 'nodejs'` is gone; setting it there is an error.
- **`tsconfig.json`:** `jsx` is `react-jsx` and `.next/dev/types` is included. *Why:* version 16 requires the first, adds the second, and rewrites the file itself when they are missing.
- **Older browsers:** version 16's default support starts at Safari 16.4 and Chrome 111 (it was Safari 12 and Chrome 64).
