# Changelog

All notable changes to this starter are documented here. Format: [Keep a Changelog](https://keepachangelog.com/), versioning: SemVer.

## [Unreleased]

## [1.28.2] - 2026-12-05

Dependency updates only, no code changes.

### Changed
- `postgres` 3.4.9 → 4.1.1 (major; no code change needed, CI integration tests pass).
- `next` / `eslint-config-next` 16.4.6, `better-auth` / `@better-auth/passkey` 1.7.28, `next-intl` 4.16.2, `@polar-sh/sdk` 1.3.3, `@aws-sdk/*` 3.1178, Playwright 1.65.1, Vitest 5.1.2, Tailwind 4.3.5 and other minor/patch updates.
- GitHub Actions: `actions/cache` v6, `actions/upload-artifact` v7.

## [1.28.1] - 2026-10-27

### Fixed
- Welcome email names the plan of the owner's first paid grant (was the alphabetically first plan).
- `setup:check --production` parses `EMAIL_FROM` like `launch:check` and reports a value without an address.

## [1.28.0] - 2026-10-27

V2 P1: what a paid SaaS needs before it charges customers.

### Added
- **Billing lifecycle emails** (email module on, `billingConfig.emails`, default true): VNPay receipt, welcome on the first paid plan, renewal reminders 7/3/1 days before a VNPay period ends, "access ended". Periodic task `billing.notices`; a paid IPN queues a run right away. Each email is queued once (`billing_notices`, claimed in the same transaction as the `email.send` job). Only events of the last 2 days are mailed: upgrading never mails old payments.
- `EntitlementsModule.endingGrants()` and `newPaidOwners()`.
- **Error tracking**: `SENTRY_DSN` sends every `logger.error` entry (request errors, dead jobs, dead webhooks) to Sentry, redacted like the logs, no SDK (`providers/errors/sentry.ts`, `createLogger({ onError })`, `appLogger(env)`).
- `.github/workflows/jobs-tick.yml`: calls `/api/jobs/run` hourly on Vercel Hobby, off until the repository variable `JOBS_TICK=on`.
- `pnpm launch:check` checks the `EMAIL_FROM` domain's DNS (Resend DKIM, SPF, DMARC) and fails on `resend.dev`; fails on legal pages still showing the template notice.
- `pnpm setup:check --production` (or `VERCEL_ENV=production`): fails on no Upstash, `EMAIL_FROM` unset or on `resend.dev`, template legal text.

### Changed
- `content/legal.ts` exports `legalIsTemplate` (true): the template notice on `/terms` and `/privacy` shows only while it is true and is marked `data-demo`.

## [1.27.0] - 2026-10-22

Upstreamed from a production project (Bắc Việt Travel), after two external security reviews.

### Added
- **Staff password sign-in** (`methods.password`, off by default). Staff only: no sign-up, set from an emailed one-time link (`/login/reset`; admin invitation 24 h via `auth.sendPasswordSetup`, "forgot password" 4 h), 12–128 characters, checked against known breaches (Have I Been Pwned, fails closed), 10 attempts per 15 min per client and per address, one answer for any wrong email or password. Customer accounts never sign in with one. A staff account without a second factor cannot use its password (answer `email_link`): the first factor is set up after an email-link sign-in. Setting, changing or resetting it signs out other devices and spends older links. Not on a demo site. Needs the email module (startup check).
- `ContentTypeDefinition.canEdit(user)`: which editors may see drafts of a type and work on it (queue, preview, workflow); `ContentModule.list({ types })`.
- `ProductContext.media.imageSrc(ids, width)`: CDN URLs of library images, for photos staff pick in content.
- Optional `product/layout.tsx` exports `productOverviewFor(user)` (staff besides admins who see the project's overview at `/admin`) and `productSiteFigures = false` (hide the starter's site figures).
- `components/forms/turnstile.tsx`: Turnstile rendered per form and reset after each answer (a token works once).
- `media.maxUploadsPerHour` (default 100 per account).
- `ContainerOverrides.passwordSignIn` (tests).

### Changed
- `audited(actor, entry, action)`: `action` receives `tx`; writes through it commit together with the audit entry (one transaction). Actions that ignore it behave as before.
- `PaymentQueryResult` has `status: "processing"` (VNPay 01/05): not final, the money may still arrive.
- Periodic jobs stop at twice the tick's budget and take turns going first (a slow task never starves the others).

### Security
- The `/admin` overview runs the second-factor gate (it showed figures before it); non-admin staff land on their first page instead of a 404.
- The two-factor HTTP endpoints are closed: codes are checked only through the auth service with its per-account limit.
- Staff accounts cannot delete themselves (a session before its second factor could); admins remove staff.
- Draft preview, the content queue and workflow actions follow `canEdit`.

### Added — blog (from Bắc Việt Travel)
- Database posts (blog source "content"): table of contents from `##` headings (heading ids for #links), FAQPage data from a "Câu hỏi thường gặp" / "FAQ" section, related posts (shared tag), writer's box and Person/Organization author in structured data (`blog.authors`), display names of tags (`blog.tagLabels`), breadcrumb JSON-LD (`breadcrumbJsonLd` in core/seo).
- Quick facts at the top of a post, configured in `config/blog.ts` `facts` (key + label per locale; default none).
- Post pages are static (ISR, revalidated by the "blog" tag) instead of per request; Draft Mode still renders per request.
- Markdown images get CDN sizes (`srcSet`) for Cloudinary and Unsplash; covers may be Cloudinary or Unsplash images (allowed in CSP), with a photographer credit (`coverCredit`).
- Embeds in staff Markdown: `<Name slug="…" />` handed to the project (`ProductPostEmbed`), never executed.
- Post editor saves in place (`SaveInPlaceForm`, `savePostInPlace`): text, cursor and scroll stay; a conflict or an error keeps what was typed. A live post whose words change gets today's `updated` date (`withUpdated`).
- New posts: the URL follows the title until edited (`components/forms/slug-from-title.tsx`, `slugify`).
- Project hooks in `product/layout.tsx`: `ProductPostList` (index and tag pages, `PostListProps`), `loadProductPostEditor` (returns the `Cover`, `Body`, `Aside` parts of the editor, `PostEditorParts` in components/content/post-editor-parts.ts; loaded by the editor page only, each part given the starter's `plain` field to fall back on), `ProductPostFooter`.
- Saving a post keeps stored quick facts whose key the config no longer lists; a unit test checks that configured fact keys can be stored.
- Demo page: optional steps (`demo.tryAdmin.steps`) and the contact link; the notice's first link is a button.

## [1.26.2] - 2026-10-14

### Fixed
- Demo sign-in (`/demo`) posts to a route handler, `POST /api/demo/sign-in`, which answers with a real 303 to Better Auth's verify URL. The server action's redirect to that same-origin URL became a client navigation that never reached the handler, so visitors stayed signed out. Same-origin check and the 20 / 10 min limit as before.
- Removed `NEXT_DIST_DIR` (v1.26.1): Turbopack cannot resolve Google fonts outside `.next`. A demo E2E builds again with `DEMO_MODE` instead (Bắc Việt: `scripts/e2e-demo.mjs`).

## [1.26.1] - 2026-10-14

### Fixed
- `DEMO_MODE` is read when static pages are built: set it before the build (on Vercel, redeploy after changing it). Documented in `.env.example`.
- `next.config.ts`: optional `NEXT_DIST_DIR` (E2E only) for a second build next to the first, e.g. a demo build tested beside the regular one; `.next-*/` ignored.

## [1.26.0] - 2026-10-14

### Added — demo mode (public demo site)
- `DEMO_MODE=true`: a notice above every page (site, account, admin), `noindex` meta and a `robots.txt` that disallows everything, and emails kept in a **demo mailbox** instead of sent (`demo_emails` table, starter migration 0006; Admin → Hộp thư demo for staff; entries older than 7 days purged by the jobs tick). Without a database, emails are dropped. `EMAIL_API_KEY` is not required in demo mode.
- `DEMO_CONTACT_URL` (optional): link in the notice ("Muốn có website như thế này?").
- **Try the admin** (`/demo`): product/manifest.ts may export `demoAccounts: DemoAccount[]` (email, label, description, home). On a demo site each one signs in with one click (a magic link issued and followed server-side, no email needed) and skips the second factor. Only existing accounts with role `editor` (never admin, never disabled) and only with `DEMO_MODE`; the project's demo data creates them. Rate limited 20 per 10 minutes per client. The notice links to `/demo` when accounts exist.
- Content: `demo.notice`, `demo.contact`, `demo.mailbox.*`, `demo.tryAdmin.*` (projects overriding `content/` must add them).

## [1.25.0] - 2026-10-14

### Added — model roles for agents
- `.claude/agents/haiku-search.md` (Haiku, read-only tools): finds locations and returns `path:line`, never conclusions.
- `.claude/agents/sonnet-implementer.md` (Sonnet): one self-contained R0–R2 change, verified with `pnpm check` and the named tests; stops on money, payments, locks, auth, permissions, schema; never commits.
- `CLAUDE.md`: the main session (Opus) decides, does R3–R4 itself, may use the two agents without asking, re-runs the checks after them; review by risk (R0–R1 CI, R2 Sonnet, R3 Opus, R4 Opus + owner).

## [1.24.0] - 2026-10-14

### Added — agent skills from upstream (pinned copies)
- `.claude/skills/supabase-postgres-best-practices`: Supabase's Postgres rules (indexes, foreign keys, locking, `SKIP LOCKED` queues, pagination, connections), MIT, commit `c9be0e9`.
- `.claude/skills/web-design-guidelines`: Vercel's Web Interface Guidelines review (accessibility, forms, focus, loading states), MIT; the rules are a pinned `guidelines.md` instead of a fetch on every run.
- Each has a `SOURCE.md` (repository, commit, license); project rules win on conflict.

### Tests
- The magic-link HTTP endpoint stays closed for path variants (trailing or doubled slash, case, encoded dash).

## [1.23.0] - 2026-10-14

### Changed — admin for non-technical owners
- Admin menu in sections: business pages first (Tổng quan, Thanh toán, the project's pages), then **Nội dung**, **Cài đặt**, and **Hệ thống (kỹ thuật)** last (accounts, automatic tasks, audit log, "Trang tài khoản"). `AppNavItem.group` (section title) and `groupNav()` in `components/app-shell/app-sidebar.tsx`.
- `ProductNavItem.group?: "main" | "content" | "settings"` puts a project admin page in a section (default "main").
- Labels: "Job nền" → "Tác vụ tự động", "Người dùng" → "Tài khoản người dùng", "Nhật ký" → "Nhật ký thao tác", "Về dashboard" → "Trang tài khoản" (en: Automatic tasks, User accounts, My account).
- `/admin` with a project overview (`ProductAdminOverview`): the starter's site figures (accounts, page views, storage) fold into "Số liệu website" below it, and the "30 ngày qua" subtitle is left to the project.

### Fixed
- App-profile blog E2E checks the SEO tags on a full page load. After in-place navigation the previous page's hreflang links can stay in `<head>` next to the new ones (failed locally, then on CI); crawlers always load pages fully.

## [1.22.0] - 2026-10-13

### Security
- Magic links: `POST /api/auth/sign-in/magic-link` now answers 404. Calling it directly skipped the CAPTCHA and the per-recipient limit (3 emails / 10 min) of `auth.signInMagicLink`, so anyone could flood an inbox and keep replacing that person's sign-in code. Links are sent only through the sign-in form's server action.
- Logs and `jobs.last_error` no longer carry personal data from database errors: Drizzle puts the query parameters (e.g. an email) in the message, Postgres the offending value. New `errorSummary(error)` (`core/logger`) keeps only `Database error <SQLSTATE> <constraint>` for them; other errors keep their message. Log fields named like `email` or `phone` are redacted. `instrumentation.ts` goes through the same filter.

### Fixed
- Paid periods (VNPay): two payments for the same plan confirmed at the same time could both start from the same date, so the user lost a paid period (8 parallel 30-day grants gave 120 days). `grantPeriod` now takes a per-user-and-plan lock for its transaction.
- Jobs: a job whose worker died on the last allowed attempt was re-claimed forever; it now becomes `dead`. A worker whose lease expired and was taken over can no longer overwrite the newer run's result (`job.stale_finish` in the log).
- Jobs: `tick()` shares one time budget between periodic tasks and jobs, and jobs claimed but not started before the deadline go back to the queue without using an attempt. VNPay `querydr` and Resend calls time out after 10 s.
- `/api/analytics/collect`: a JSON body that is not an object (`null`, a list) answered 500; it now answers 400. Bodies announced larger than 2 KB are refused before reading.

## [1.21.0] - 2026-10-08

### Security
- Sign-in codes (6 digits by email): the code row is locked while a guess is checked. Before, guesses sent at the same time could each read the attempt count before any was written, so more than 5 were checked (a test sends 20 at once).
- Share images (`/api/og`) draw only page titles the site signed (`&s=`, HMAC with `OG_IMAGE_SECRET`, else `BETTER_AUTH_SECRET`). Any other title gets the generic brand image, so nobody can make an image with the brand and their own text on your domain. Without a key (e.g. a build without secrets) pages use the generic image.

### Changed
- `bootstrap/seo.ts` `getSeoSite()` replaces `seoSite(getPublicEnv().NEXT_PUBLIC_SITE_URL)` in starter pages, sitemap and feed. **Projects:** do the same in your own pages (`grep -rn "seoSite(getPublicEnv" app product`), otherwise their share images are the generic one.

## [1.20.0] - 2026-10-08

### Added — page transitions
- `components/layout/page-transition.tsx`: `PageTransition` wraps the layout's `<main>`; a page change made with `PageLink` (or a link with `transitionTypes={[PAGE_TRANSITION]}`) fades the old page out and the new one in (React `<ViewTransition>`, no Next.js config needed). Form actions and filter updates inside a page do not animate.
- `ButtonLink`, the starter header, mobile menu, blog links and the 404 back link use `PageLink`.
- `app/globals.css`: the page animation classes, and every view transition is instant for visitors who prefer reduced motion.
- Projects can name their own elements (shared photos, a sticky header kept above the page) with `<ViewTransition name>` or `view-transition-name`.

## [1.19.0] - 2026-10-08

### Changed — in-place page navigation
- `ButtonLink` renders `next/link` for same-site page paths (exported helper `isPagePath`): clicking it changes the page in place (header, footer and floating buttons stay, pages are prefetched) instead of reloading the whole document. Anchors (`#contact`), other sites, `mailto:`/`tel:` and `/api/` routes stay plain links.
- Starter header and mobile menu, blog lists, tags, pagination, back links, MDX links to site pages and the 404 back link use `next/link`. The mobile menu closes itself after a choice.
- Language switches and the error page keep a full page load on purpose (new `<html lang>`, fresh state after an error).
- `next/link` writes `/en/#features` as `/en#features` (same page): tests that compare `href` values should expect that form.

## [1.18.3] - 2026-10-08

### Changed
- `vercel.json`: `style/**` and `perf/**` branches no longer build previews either (Hobby deploy quota).
- The app-profile blog E2E reads the blog's nav label and title from `content/vi/app.ts`, so projects can rename the blog (e.g. "Cẩm nang").

## [1.18.2] - 2026-10-08

### Changed
- Next.js 16.4.0 and eslint-config-next 16.4.0 (from 16.3.8). No code changes needed.

## [1.18.1] - 2026-10-08

### Fixed — two-step verification
- An authenticator-app setup started but not confirmed counted as a second factor in the "fresh factor needed" check, so starting it again (or adding a passkey) was refused and a new staff member could not finish setting up.
- The signed-in devices list showed staff sessions older than 12 hours (already ended).

## [1.18.0] - 2026-10-07

### Added — project dashboard on /admin, livelier admin shell
- `product/layout.tsx` may export `ProductAdminOverview({ locale })` (async allowed): drawn at the top of /admin in place of the manifest's `adminOverview` figures.
- `Stat` (components/admin/stat.tsx) takes an optional `delta` (change vs a previous period, colored by direction) and `hint`.
- The admin/dashboard sidebar is a `muted` panel apart from the page, its current item tinted with the brand color (`--sidebar`, `--sidebar-accent` in app/globals.css).

## [1.17.1] - 2026-10-07

### Fixed — sign-in from the email
- The confirmation page's button and the 6-digit code form did not sign the browser in (an error page instead): a server-action redirect to the one-time link is followed by Next.js on the server, which used the link up and kept the session cookie. Both now open the link in the browser. Browser E2E covers both paths.

## [1.17.0] - 2026-10-07

### Added — staff two-step verification and modern sign-in
- **Second factor for staff** (`config/auth.ts` `staff`, on by default): editors and admins set up a passkey (Face ID, fingerprint, device PIN; user verification required) or an authenticator app with ten single-use backup codes, then pass it once per session before the admin area. Sessions record when they passed it (`sessions.second_factor_at`).
- **Staff sessions end after 12 hours** (`staff.sessionHours`); customers keep the usual sessions.
- **Step-up:** `requireFreshSecondFactor(back)` (app/_lib/admin.ts) before sensitive actions; the starter uses it for user role and status changes. Adding, removing or changing a factor also needs a fresh second factor once one exists.
- **`/security`** page: passkeys, authenticator app (QR code), backup codes, signed-in devices (sign out one or all others), recent activity. **`/verify`**: the second-factor check.
- **Security emails** to staff on a sign-in from a new browser, and to anyone whose second factors change (`auth_events` log).
- **Sign-in email:** links to `/login/confirm` (mail scanners cannot use the one-time link up) and carries a 6-digit code for signing in on another device. **Passkey sign-in** button on the login page.
- **Optional Cloudflare Turnstile** on the sign-in form (`NEXT_PUBLIC_TURNSTILE_SITE_KEY` + `TURNSTILE_SECRET_KEY`); CSP allows it only when set.
- Migration `0005` (additive): `passkeys`, `two_factors`, `auth_events`, `sessions.second_factor_at`, `users.two_factor_enabled`.

## [1.16.0] - 2026-10-07

### Added — run-time theme
- `product/layout.tsx` may export `productTheme()` returning `{ colors, name }` (or null): the theme is chosen at run time, e.g. from an admin setting, instead of only `config/brand.ts`. `name` is rendered as `<html data-theme>` for project CSS per theme. A failing load or invalid colors fall back to `brand.colors` (`resolveTheme` in `components/ui/theme.ts`).

## [1.15.0] - 2026-10-07

### Added — per-user product admin menu
- `productAdminNav` entries may add `allow(user)` (sync or async) to narrow `roles` per user, e.g. a product staff permission. `productAdminNavFor` (`app/_lib/admin.ts`) is now async.

### Fixed
- Blog/Markdown bodies: paragraphs, headings and lists inside the `display: contents` wrappers now get the `.prose-blog` spacing (they were stuck together).

## [1.14.0] - 2026-10-07

### Added — project CSS and blog style hooks
- `product/styles.css` (project-owned) is loaded after `app/globals.css`: project typography or component tweaks without editing starter files.
- Blog pages render stable class names (`blog-post`, `blog-title`, `blog-meta`, `blog-cover`, `blog-tags`) and the post's cover image above the text.

## [1.13.1] - 2026-10-07

### Fixed — `dark:` utilities follow the brand scheme
- With `colors.scheme: "dark"`, shadcn/ui `dark:` styles stayed off for visitors whose system is light (a red button kept white text on light red: failed contrast). `dark:` now follows `data-scheme` on `<html>` (`app/globals.css` `@custom-variant dark`): always for dark, never for light, the system's choice for auto.

## [1.13.0] - 2026-10-07

### Added — dark-only (or light-only) brands, corner radius
- `config/brand.ts` `colors.scheme`: `"auto"` (default, follows the visitor's system), `"dark"` or `"light"` (always that palette; dark also switches the status colors and toasts, and prints black on white). `colors.radius` sets `--radius` (e.g. `"0"` for square corners). Values are validated like the colors.

## [1.12.1] - 2026-10-07

### Changed — Vercel builds production only
- `vercel.json`: pushes to work branches (`feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `test/`, `ci/`, `upgrade/`, `release/`, `dependabot/`) no longer create preview deployments; merging to `main` deploys production. The Hobby limit (100 deployments a day) is per account, so previews of busy PRs used to block production deploys. CI still runs every check and E2E on each PR.

## [1.12.0] - 2026-10-07

### Added — product figures on the admin overview
- `product/manifest.ts` may return `adminOverview: async (locale) => ProductStat[]` (`core/product/context.ts`): the admin overview shows them first, each a link when it has `href`. Projects no longer need to edit the starter-owned `app/[locale]/admin/page.tsx` to show orders, bookings or revenue there.

## [1.11.0] - 2026-10-07

### Changed — CI and dependencies
- E2E keeps a Playwright trace of each failed test; CI uploads `test-results/` as an artifact (`e2e-traces`, `e2e-app-traces`, 7 days).
- knip no longer loads Playwright configs (a project’s `tests/e2e/server-env.ts` may touch its test database): specs are listed as entries.
- esbuild >= 0.25 under drizzle-kit (GHSA-67mh-4wv8-2f99, dev server only). Known, not fixable yet: braces GHSA-vfj7-8cjw-p6xm (lint-time only, no patched release).
- @aws-sdk 3.1146, lucide-react 1.52, radix-ui 1.7.

## [1.10.0] - 2026-10-07

### Fixed — random E2E timeouts in CI
- Pages sometimes never finished loading under `next start`: one `/_next/image` variant stopped answering (requests for the same variant wait on the first) and every page using it timed out. The CI E2E build sets `E2E_UNOPTIMIZED_IMAGES=1` (`next.config.ts`: `images.unoptimized`), so images are served as files there. Production (Vercel) is unchanged. Found with Playwright traces on Bắc Việt.

### Added — agent setup
- `.claude/settings.json`: allowed read-only and check commands (pnpm checks, git/gh reads), asked before `db:migrate` / branch deletion / hard reset, denied force-push, repo visibility/deletion and reading `.env.local` / `.env.vercel` / `.env.production*`.
- Hook: every TypeScript file Claude edits is linted at once (`.claude/hooks/check-edited.mjs`); problems go back to Claude.
- `CLAUDE.md`: no regex/JSON/multi-line code inside shell commands (Git Bash drops backslashes); use Context7 for library docs.
- Skill `merge-stack`: merging stacked PRs (migrations first, retarget children before deleting a base branch, CI per PR, flaky reruns).
- `.mcp.json`: Context7 MCP (current docs for Next.js, Drizzle, better-auth…). Claude Code asks once before enabling a project MCP server.

## [1.9.0] - 2026-10-07

### Added — guardrails against growth
- `pnpm check` also runs `pnpm knip` (unused files, dependencies, unlisted dependencies; config `knip.json`) and `pnpm dup` (jscpd copy-paste, max 1% duplicated; config `.jscpd.json`). `pnpm knip:exports` reports unused exports without failing.
- ESLint `max-lines`: 450 lines per file (blank lines and comments not counted; `components/ui`, `*content.ts`, tests and migrations exempt).
- Skill `refactor` (`.claude/skills/refactor`): scan → choose → risk levels R0–R4 → small verified commits; R4 (money, payments, auth, schema) never merged without the owner.

### Changed — CI minutes
- CI runs for `main` and for PRs that target `main` only (stacked PRs are tested when retargeted to `main`), skips docs-only changes, and caches Playwright browsers.

## [1.8.0] - 2026-10-07

### Added — VietQR bank transfer QR
- `core/payments/vietqr.ts`: `vietQrPayload()` builds the NAPAS/EMVCo VietQR string (bank BIN, account, amount, note, CRC-16) and `vietQrSvg()` renders it as an inline SVG on the server (no outside image service; fits `img-src 'self'`). Dependency: `uqr` (MIT, no dependencies).

## [1.7.0] - 2026-10-07

### Changed — static blog with blog source "content"
- `loadBlog()` no longer forces request-time rendering: posts come from the data cache (tag `blog`), so blog pages and the home page are static (CDN) and regenerate on publish; `revalidate = 3600` on the home and blog pages as a safety net. Database posts are generated on first request (ISR).
- A build without runtime secrets (no database) renders the repo's MDX posts in their place, still under the `blog` tag so the first publish refreshes them.
- Publishing expires the `blog` tag at once (`{ expire: 0 }`, not stale-while-revalidate), so regenerated static pages never keep old posts.
- Post pages with blog source "content" stay request-time (a static copy of a URL visited before publishing would keep its 404).

## [1.6.6] - 2026-10-06

### Fixed
- The localized 404 for unknown URLs has a translated `<title>` (WCAG 2.4.2) and is not indexed.

## [1.6.5] - 2026-10-06

### Fixed
- Unknown URLs rendered the framework's bare English 404 (no header, footer or translation): `app/[locale]/[...rest]/page.tsx` now sends them to the localized `not-found.tsx`.

## [1.6.4] - 2026-10-06

### Added
- Optional `ProductNotFound({ locale })` export in `product/layout.tsx`: content under the 404 message (e.g. popular tours).

## [1.6.3] - 2026-10-06

### Fixed
- Blog source "content": the old URL of a renamed post redirects permanently to the new one (as the admin hint promised); cached map `movedPost()` under the tag `blog`.
- Admin posts accept only a site path as cover (`/blog/cover.jpg`): external images were blocked by the CSP and next/image. Hint text updated.
- New posts default to today's date in `appConfig.timeZone` (was UTC: posts created before 7:00 in Hanoi were dated the day before).
- `launch:check` matches the `data-demo` attribute only (not `data-demonstration` or a class named data-demo).

## [1.6.2] - 2026-10-06

### Added
- Optional `ProductHomePage({ locale })` export in `product/home.tsx`: replaces the starter home page body (hero, marketing blocks); metadata unchanged.
- `launch:check` fails when the home page has `data-demo` markup (placeholder reviews, sample figures): mark demo content with `data-demo="<what>"`.

## [1.6.1] - 2026-10-06

### Fixed
- `tests/integration/blog-module.test.ts` pins `source: "mdx"` (it failed in projects using blog source "content").

## [1.6.0] - 2026-10-06

### Added — blog posts written in the admin (ADR-0007 amendment)
- `blogConfig.source: "mdx" | "content"` (default "mdx", unchanged). With "content" (needs `features.content`): content type `post` registered by the starter (`bootstrap/content-types.ts`, `allContentTypes()`), admin pages `/admin/posts` (list, new, edit; menu "Bài viết"), review workflow, Draft Mode preview, old-URL redirects; posts render with `MarkdownContent`.
- `app/_lib/blog.ts`: `loadBlog()` (async; cached published posts under tag `blog`) and `fileBlog()` for static params. `modules/blog`: `blogFromPosts`, `postFromContent`, `contentPostSchema`, `contentPostProblems`; `Post.format` ("mdx" | "markdown").
- `pnpm blog:import --as <admin> [--apply]`: copies the MDX posts into the content module.
- Content keys `admin.nav.posts`, `admin.posts.*`.

### Changed
- Blog pages read the blog through `loadBlog()` (`requireBlog()` is async). `/blog/rss.xml` renders per request with `cache-control: s-maxage=600` instead of `force-static`.
- `productContentTypes()` callers use `allContentTypes()` (starter + project types).

### Fixed
- `/blog/rss.xml` (default-locale feed, linked from the blog page and its metadata) was a 404: the proxy matcher skipped paths with a dot, so the locale rewrite never ran. It is now matched explicitly.
- Blog routes export `generateStaticParams` only for file posts (a static route cannot use request-time APIs).

## [1.5.2] - 2026-10-06

### Security
- `MarkdownContent` (components/blog/markdown.tsx): renders staff-edited text (content module, database) as plain Markdown plus `<Callout>` blocks, with no JSX, expressions, ESM or raw HTML, and only http(s)/mailto/tel/relative links. `MdxContent` evaluates JavaScript: a project that rendered database text with it let any editor read server secrets or run code on the server (e.g. `{process.env.DATABASE_URL}` in a draft preview). **Projects: render every database-stored body with `MarkdownContent`.**

## [1.5.1] - 2026-10-06

### Added
- `content.listMoved(type)`: every old published slug of live items and its current slug in one query, for a cached redirect map (instead of one `findMoved` query per unknown URL); also on `ProductContext.content`.

### Fixed
- Draft Mode on a slug that only the live copy still uses (the draft was renamed) no longer flags the live copy as a preview: `getBySlug` returns `draft` and `readContent` sets `preview` from it.

## [1.5.0] - 2026-10-06

### Added
- `content.findMoved(type, slug)`: the current public slug of a live item that was published under an older slug (from the version history), so public pages can permanently redirect old URLs. No migration.

## [1.4.1] - 2026-10-06

### Fixed
- Admin and dashboard pages no longer render the public site header, footer and `ProductLayoutExtras` (floating contact buttons) around their AppShell (`components/layout/site-chrome.tsx`, client-side path check; public pages stay static).

## [1.4.0] - 2026-10-06

### Added — content validation
- `contentTypes[type].validate(data)` (problem fields; empty = complete): the content module refuses submit, approve and scheduled publishing of an incomplete draft (`VALIDATION_ERROR`, `details.problems`); drafts may stay incomplete. The workflow panel shows `?result=incomplete` (content key `admin.content.incomplete`).

## [1.3.1] - 2026-10-06

### Fixed
- `app/sitemap.ts` loads the container only for a dynamic `sitemapPaths` (importing it eagerly pulled in the database and auth and made the blog sitemap test time out).

## [1.3.0] - 2026-10-06

### Security
- `source-map-js` forced to >= 1.2.2 (GHSA-68fv-2mgg-jv7q, high; build-time via next > postcss) with a pnpm override in `pnpm-workspace.yaml`.

### Added — published content for products
- `ProductContext.content.listPublished(type)` (content module on): product services can build catalogs from published items.
- `sitemapPaths` may be an async function `({ content }) => paths`; the sitemap is then rendered per request (builds have no database).

## [1.2.0] - 2026-10-06

### Added — project header and fonts
- Optional `ProductHeader({ locale })` and `productFontVariables` exports in `product/layout.tsx`: replace the starter header; load fonts with next/font into `--brand-font-sans` / `--brand-font-heading` (Tailwind `font-sans`, `font-heading`; h1–h3 use the heading font). Without them nothing changes.

## [1.1.1] - 2026-10-05

### Fixed — CI in projects
- `Build + E2E` has a Postgres service and `E2E_DATABASE_URL`, so a project in profile app runs its own E2E in CI (the build still gets no secrets). The starter's example-app E2E job runs only in the starter repo (no `starter.lock.json`).

## [1.1.0] - 2026-10-05

CMS groundwork: editor role, media library (Cloudinary), editorial workflow, project footer, UI foundation. **Two starter migrations** (`media_assets`; `content_items`, `content_versions`): run them on a database copy first.

### Added — UI foundation
- Status color tokens `danger` / `warning` / `success` (light and dark, WCAG AA as text) in `app/globals.css`; raw palette colors removed from starter components.
- `Notice` (`components/feedback/notice.tsx`; `ResultNotice` uses it), `Table` primitives (`components/ui/table.tsx`) on every admin list, `EmptyState` on every empty admin list.
- `SubmitButton` takes `variant` / `size` and sets `aria-busy`; every mutating form uses it (no double submits).
- axe scans the admin pages in the app E2E. Skill `ui-components`: status colors, Notice / Table, SubmitButton rule, a section for staff-facing pages.

### Added — project footer
- Optional `ProductFooter({ locale })` export in `product/layout.tsx` replaces the starter footer (one footer with the project's columns and legal block).

### Added — editorial workflow (CMS, ADR-0009)
- Module `content` (profile app, requires admin): drafts and live copies as JSON per project content type (manifest `contentTypes`), review (editor submits, admins emailed; admin publishes, schedules or sends back with a note), hide/show, version history with restore, optimistic locking (`revision`, `CONFLICT`), scheduled publishing on the jobs tick (`content.publish_due`).
- Review queue `/admin/content`, `<WorkflowPanel>` / `<ContentResult>` (`app/_components/workflow-panel.tsx`) for project edit pages; admin workflow actions are audited.
- Draft Mode preview `/api/content/preview`; `readContent(type, slug)` (`app/_lib/content.ts`) and `<PreviewBanner>` for public pages.
- `appConfig.timeZone` (default `Asia/Ho_Chi_Minh`) and `zonedToUtc` / `utcToZoned` (`core/i18n/time-zone.ts`).

### Added — media library (CMS groundwork, ADR-0008)
- Module `media` (profile app, requires admin): public images on Cloudinary's free plan. Staff (editors and admins) upload several images at once at `/admin/media`; the browser posts straight to Cloudinary with a server signature (`allowed_formats` signed); on confirm the server reads what Cloudinary stored and rejects other formats or sizes. Alt text per locale, focal point picker, search, deletion blocked while a project reports the image in use (manifest `mediaInUse`), hourly purge of unconfirmed uploads.
- `media.imageProps(asset, { aspect, widths })` + `<MediaImage>`: responsive `srcSet` from Cloudinary (`f_auto,q_auto`, crop around the focal point), no Vercel image-optimization quota.
- Adapter `providers/media/cloudinary.ts` over the REST API (no SDK); signature checked against Cloudinary's documented example.
- `AppError` code `CONFLICT` (409). CSP allows Cloudinary origins when the module is on.

### Added — editor role (CMS groundwork)
- Role `editor` besides `user` and `admin` (no migration). `hasRole` is hierarchical (admin ⊇ editor ⊇ user); `requireRole(h, "editor")` admits admins.
- `requireStaff(role)` in `app/_lib/admin.ts`; `requireAdmin()` = `requireStaff("admin")`. Editors open the admin layout but only product pages whose `productAdminNav` entry lists `roles: ["editor"]`; every starter admin page (users, jobs, billing, audit) stays admin-only.
- Admin user page: choose user / editor / admin. `pnpm admin:grant <email> --role editor`.

## [1.0.2] - 2026-10-05

### Security
- `better-auth` 1.7.7: fixes a critical Magic Link account takeover when Google (or another OAuth provider) is enabled ([GHSA-965c-763c-88jm](https://github.com/better-auth/better-auth/security/advisories/GHSA-965c-763c-88jm)). Magic links sent before the upgrade stop working; users request a new one.

### Changed
- Dependency updates (next 16.3.8, next-intl 4.14.9, AWS SDK, Polar SDK, vitest…).
- E2E helpers read magic-link tokens with the new `magic-link:` identifier prefix.

## [1.0.1] - 2026-10-05

### Changed — agent skills (ideas from DietrichGebert/ponytail, adapted; plugin not installed)
- `karpathy-guidelines` §2: reuse order before new code (repo → stdlib → platform feature → installed dependency) and `// simplification:` comments for deliberate shortcuts.
- `systematic-debugging`: grep every caller and fix in the shared function.

### Fixed
- Blog: unknown slugs, pages and tags are 404 without Next's `NoFallbackError` in the server log (`dynamicParams = false` removed; the pages already call `notFound()`).

## [1.0.0] - 2026-10-05

First stable release. Same code as `1.0.0-rc.16`.

- All REQUIREMENTS §3 items done: two real projects (site: Hạ Long Tours; app: Bắc Việt Travel, deployed with real VNPay
  sandbox payments), upgrades across tags (rc.1→rc.2, rc.6→rc.7, rc.12→rc.16), minimal configuration in CI.
- The migration-during-upgrade step is covered by CI (owner decision 2026-10-05, docs/REUSE-PROOFS.md).

## [1.0.0-rc.16] - 2026-10-05

### Added — found on Bắc Việt Travel (project B)
- VNPay `query()` (querydr) on the payment adapter: `paid` with IPN-shaped params, `unpaid`, `not_found`; response signature verified. Periodic `billing.reconcile_vnpay` confirms orders paid at VNPay whose IPN never arrived (G11).
- Favicon from the brand: `app/icon.tsx`. `pnpm launch:check` reports a missing favicon.

### Fixed
- `/favicon.ico` and any one-segment path with a dot answered 500 (reached the home page as the locale); now 404 (G12).
- VNPay billing orders send their stored `createdAt` as `vnp_CreateDate`, so querydr finds them.
- Storage uploader: the file input is disabled until hydration (a file picked earlier was dropped silently); fixes a flaky E2E. The admin E2E retries the confirm-dialog trigger for the same reason.

### Docs
- V1.0 reuse proofs complete: project B (Bắc Việt Travel) recorded; migration-upgrade step covered by CI (owner decision 2026-10-05).

## [1.0.0-rc.15] - 2026-10-05

### Added — agent skills (ideas from obra/superpowers, adapted; plugin not installed)
- Skill `systematic-debugging`: root cause before any fix; stop after 3 failed fixes.
- Skill `receiving-code-review`: verify each review finding against the code and repo rules before changing it.
- `karpathy-guidelines` §5 "Verify before claiming done": every "done" cites a command run in the session and its output.

### Added — reuse/security findings (rc.15)
- Shared VNPay IPN: `/api/billing/vnpay/ipn` verifies the signature once, then offers the order to the product (manifest `vnpayIpn`), then to billing. Works without the billing module. Helpers `checkVnpayOrder`, `VNPAY_CONFIRMED` in `core/payments/vnpay-ipn.ts` (reuse finding G8b).
- Per-user rate limit on Polar checkout/portal and VNPay payment creation (10 / 10 min).
- Periodic `billing.purge_orders`: deletes VNPay orders still pending after 24 h.

### Fixed
- `/pricing`: the free plan shows a formatted price ("0 ₫" / "$0") instead of "0".
- `pnpm launch:check`: robots.txt is reported as blocking the site only when the `User-agent: *` group has `Disallow: /` (blocking one bot such as GPTBot is fine).

## [1.0.0-rc.14] - 2026-10-02

### Added — ship fast (lessons from ShipFast, keeping the architecture and tests)
- `docs/QUICKSTART.md` (clone → configure → deploy → check on one page) and `docs/LAUNCH.md` (domain, email DNS SPF/DKIM/DMARC, payments, legal-page prompt, monitoring).
- `pnpm setup:check`: Node version, env missing for the profile and enabled modules, database reachable. Prints names only. Uses the same rules as runtime (`envProblems()` in `bootstrap/env.ts`).
- `pnpm launch:check <url>`: HTTPS, title/description/canonical, share image, security headers, robots.txt, sitemap, `/api/health`, legal pages of a deployed site.
- Landing blocks in `components/marketing/`: `Pricing`, `Steps`, `ProblemSolution`, `Testimonials`, `LogoCloud`. The home page renders each one when its optional key is set in `content/<locale>/marketing.ts`; the billing `/pricing` page now uses `Pricing` too.
- `scripts/ts-alias.mjs`: lets `node` run scripts that import project code (`@/…`).

## [1.0.0-rc.13] - 2026-10-02

### Added — dashboard kit (patterns from shadcn-admin, no fork)
- `components/app-shell/`: `AppShell` for dashboard and admin — shadcn `sidebar` (collapsible, state kept in the `sidebar_state` cookie, sheet on mobile, current page from the URL), skip link; `PageHeader` (breadcrumb, the page's only `h1`, description, actions).
- `components/feedback/`: `EmptyState`, `ErrorState`, `ConfirmDialog` (admin "disable user" / role changes now ask first).
- `components/forms/`: `FormField` (label + input + error with aria wired), `FormError`, `SubmitButton` (`useFormStatus`), `FormState<F>` + `toFormState(error, fields)` mapping zod / `AppError` to field or form errors. Contact, login and the notes example use them.
- shadcn `sidebar`, `tooltip`, `skeleton` in `components/ui/`; sidebar colors derive from the brand tokens.

### Changed
- Notes example: field errors show under the field (`#note-title-error`) instead of one message for the form.

### Removed
- `components/dashboard/shell.tsx` (`DashboardShell`) — use `AppShell` (see UPGRADING).

## [1.0.0-rc.12] - 2026-10-01

### Fixed (found on a real deployment, reuse finding G10)
- Dynamic pages that read `content/` from disk (e.g. a booking page listing tours from MDX) returned 404 on Vercel: the files were not bundled with the serverless function. `next.config.ts` now traces `content/**` into every function.

## [1.0.0-rc.11] - 2026-10-01

### Added — admin pages for product features (reuse finding G9)
- `productAdminNav` in `product/manifest.ts`: product pages appear in the `/admin` menu (optional export; older manifests keep working).
- `ProductContext.audit` (admin module on): product admin actions write to the same audit log as user management.

## [1.0.0-rc.10] - 2026-10-01

### Added — found while building a real app project (reuse findings G7, G8)
- `ProductContext` (`core/product/context.ts`): `createProduct(db, ctx)` now also receives `logger`, `mail`, `rateLimiter(name, rule)`, `payments`, `jobs` (when the jobs module is on) and `now`.
- Product jobs: `createProduct` may return `jobs: { handlers, periodic }`; they are registered with the jobs module (periodic tasks run as `product.<name>` on every tick). Ignored with a warning when the jobs module is off.
- `container.payments.vnpay`: one-time VNPay payments configured by env alone (no billing module needed), with a `sandbox` flag. The billing module reuses the same instance.
- Env: `VNPAY_TMN_CODE` and `VNPAY_HASH_SECRET` must be set together.

### Changed
- `OneTimePaymentProvider` moved to `core/ports/payments.ts` (still re-exported by `@/modules/billing`).

## [1.0.0-rc.9] - 2026-10-01

### Fixed (found on the first real Vercel deployment)
- Without `NEXT_PUBLIC_SITE_URL`, canonical URLs, sitemap and share images pointed to `http://localhost:3000`. On Vercel the production domain (`VERCEL_PROJECT_PRODUCTION_URL`) is now used as fallback, and a Vercel production deployment with a missing or localhost URL fails with a clear error.
- Profile site: `/dashboard` redirected to a login page that does not exist; it is now a plain 404.

## [1.0.0-rc.8] - 2026-10-01

### Added — production hardening
- Error pages: `app/[locale]/error.tsx` (localized, shows a reference digest) and `app/global-error.tsx`; `instrumentation.ts` logs every server request error as one structured line (path without query).
- `/api/health` (200 / 503, `no-store`): database check and deployed commit; `container.health()`.
- `container.rateLimiter(name, rule)`: shared limiter for project features (Upstash when configured) — reuse finding G2.
- HTML version for plain-text emails (escaped, branded), applied automatically by the email module.
- Generated share images `/api/og` (title, brand colors, Vietnamese diacritics); `createMetadata` uses them for pages without an image (`seo.dynamicOgImage`).
- `.github/dependabot.yml` (weekly npm, monthly actions; TypeScript and ESLint majors pinned).

### Changed
- CI actions upgraded (checkout v7, setup-node v7, pnpm/action-setup v6; Node 24 runtime).
- `seo.defaultOgImage` defaults to the generated `/api/og` (the old `/og.png` never existed in the repo).
- Content: `error` section in `content/*/marketing.ts` (add it in projects).
- README, security review (rc.8 re-review) and REQUIREMENTS DoD updated with evidence.

## [1.0.0-rc.7] - 2026-10-01

### Added — UI kit (shadcn/ui) and reuse findings G1–G4
- shadcn/ui (Radix, new-york) in `components/ui/`: Button, Input, Textarea, Label, Select, Popover, Calendar, DatePicker (vi/en, submits YYYY-MM-DD), Dialog, Sheet, Accordion, Carousel, Separator, Toaster (sonner); `components.json`; icons via `lucide-react`.
- Theme: shadcn tokens derived from the 7 brand colors in `app/globals.css` (one source: `config/brand.ts`).
- Mobile menu (sheet) in the site header (G3); FAQ as an accessible accordion with answers kept in the HTML.
- `Hero` accepts an optional background `image` (G4); `content.hero.image` is optional.
- `product/layout.tsx` → `ProductLayoutExtras`: site-wide project UI after the footer (G1). `<Toaster />` mounted in the layout.
- Accessibility check (axe, WCAG 2 A/AA) in `tests/e2e/starter.spec.ts`; skill `.claude/skills/ui-components`.

### Changed
- `components/ui/button.tsx` is now shadcn's `Button` (+ `buttonVariants`); `ButtonLink` keeps its API.
- Content: `nav.menu` and `nav.close` in `content/*/marketing.ts` (add them in projects).

## [1.0.0-rc.6] - 2026-10-01

### Added — blog module (ADR-0007)
- `blog` module (site + app): MDX posts in `content/blog/<locale>/`, validated frontmatter, index with pagination, post and tag pages (all prerendered), drafts in development only.
- SEO for posts: OpenGraph `article`, JSON-LD `BlogPosting` (`articleJsonLd`), hreflang between translations (`translationKey`), sitemap entries, RSS feed per locale.
- `createMetadata` accepts `alternatePaths` (per-locale paths) and `article`.
- `init:project --modules blog`; sample posts removed unless `--keep-example`.

### Changed
- Content: new `blog` section in `content/*/app.ts` (add it in projects). New `config/blog.ts` (project-owned).

## [1.0.0-rc.5] - 2026-10-01

### Added — V1.2 ops (ADR-0006)
- `admin` module: `/admin` (404 for non-admins) with overview stats, users (search, disable/enable, role), failed jobs (retry), billing (failed webhooks, reprocess), audit log; every action recorded in `audit_logs`; `pnpm admin:grant <email>`.
- `analytics` module (site + app): first-party page views in Postgres, path-only, no IP/user agent stored, consent banner (daily visitor hash only with consent), stats in admin, 13-month retention, included in account export.
- `storage` module: direct uploads to S3-compatible storage (Cloudflare R2) with presigned URLs; type/size/quota checks (quota = `storage.max_bytes` entitlement), post-upload verification, expiring download URLs, objects deleted before the account; "My files" page.
- `jobs.list/retry`, `billing.adminOverview/retryWebhookEvent`, `entitlements.countActiveOwners`.
- Starter migration `0002` (audit_logs, analytics_events, files). docker compose `storage` service (SeaweedFS) for development and CI.

### Changed
- CSP `connect-src` accepts extra origins (`securityHeaders({ connectSrc })`); next.config adds `STORAGE_ENDPOINT`.
- Content: new `files`, `consent`, `admin` sections and `dashboard.nav.admin` in `content/*/app.ts` (add them in projects).
- Plans: new entitlement `storage.max_bytes` (projects with their own `config/billing.ts` plans must add it).

## [1.0.0-rc.4] - 2026-10-01

### Added — V1.1 SaaS (ADR-0002, ADR-0005)
- `jobs` module: Postgres job queue (SKIP LOCKED claim, lease, backoff, dead, dedupe, purge), `/api/jobs/run`, Vercel Cron (`vercel.json`).
- `entitlements` module: time-bounded access grants, stacked periods, typed `can` / `getLimit`.
- `billing` module: Polar subscriptions (checkout, customer portal, webhook state machine with sweeper and reconcile, official SDK verification) and VNPay one-time period purchases (signed payment URL, IPN, return page); pricing page and dashboard billing page.
- Email retries through jobs when direct send fails.
- Account deletion revokes live Polar subscriptions first (aborts if the provider fails); account export includes billing records; financial records are anonymized, not deleted.
- `init:project --modules billing` (adds jobs + entitlements); starter migration `0001` (jobs, access_grants, webhook_events, subscriptions, billing_orders).
- Tests: integration (jobs concurrency, webhooks duplicate/out-of-order/crash/dead, VNPay IPN codes), provider tests (Polar SDK signature, VNPay HMAC), browser E2E for billing with signed simulated provider traffic.

### Changed
- Module nav labels can be per-locale. Content: new `billing` section in `content/*/app.ts` (add it in projects).

## [1.0.0-rc.3] — 2026-09-30

Upgrade friction found by upgrading Hạ Long Tours rc.1 → rc.2 (docs/REUSE-PROOFS.md U1–U4).

### Changed
- Starter version lives in `.starter-version`; `package.json` version fixed at `0.0.0`; `init:project` sets the project version to `0.1.0`.
- E2E split into starter-owned, content-agnostic `tests/e2e/starter.spec.ts` and project-owned `tests/e2e/site.spec.ts`.

### Docs
- Release rules that keep upgrades conflict-free (CONTRIBUTING); conflict-resolution table (UPGRADING).

## [1.0.0-rc.2] — 2026-09-30

Extension points found by the first real project (Hạ Long Tours, docs/REUSE-PROOFS.md F1–F7).

### Added
- `config/navigation.ts` (header links, per-locale labels) over `config/navigation.defaults.ts`.
- `product/home.tsx` `ProductHomeSections`: product sections on the home page.
- `sitemapPaths` in `product/manifest.ts`; sitemap also lists `/terms`, `/privacy`.
- `serializeJsonLd` (core/seo) and `<JsonLd>` (components/ui).
- `ContactForm` `defaults` prop.
- `tests/e2e/server-env.ts`: env for the Playwright production server.

### Changed (breaking for content)
- Hero button targets come from content (`hero.primaryHref`, `hero.secondaryHref`).
- Header link labels moved from `content.nav` to `config/navigation.ts`.

### Security
- Magic-link requests are rate limited per client (5/10 min) and per recipient (3/10 min) in `AuthService`; server-side `auth.api.*` calls bypassed Better Auth's HTTP limiter (P1).
- Email logs contain only `{ id, kind }` — no subject (which carried the contact sender's name).
- Rate limiters fall back to in-memory when Upstash fails; the contact form never throws on limiter errors.

### Fixed
- `config/brand.ts` colors now drive the theme (light/dark CSS variables generated and validated from config).

### Added
- `pnpm test:e2e:app`: browser E2E for profile app on a fresh app-profile clone (sign in, notes CRUD, IDOR, export, delete, sign out, rate limit, invalid link) + CI job.

## [1.0.0-rc.1] — 2026-09-30

### Added
- V1.0: `pnpm init:project` (name, profile, modules, removes the example slice, writes `starter.lock.json`), `pnpm verify:init`, security review report, DEPLOY and REUSE-PROOFS docs, full README.

### Security
- Contact subject strips control characters; production requires an https site URL; `BETTER_AUTH_SECRET` ≥ 32 chars; no client IP in honeypot logs; invalid/expired magic links land on the login page with a message.

### Changed
- Example notes strings live in `product/_example-notes/content.ts`; `productNav` labels are per-locale; Better Auth `appName` comes from `config/app.ts`.

### Added (earlier phases)
- V0.2: profile "app": Postgres 18 (docker, UUIDv7), Drizzle with split starter/product migrations, Better Auth (magic link + optional Google, trusted-provider account linking) behind `AuthService`, roles and disabled users, optimistic `/dashboard` redirect in proxy, dashboard shell, account export (JSON) and delete (cascade), legal page templates, example-notes vertical slice with ownerId scoping, `no-db-in-ui-and-routes` lint rule, integration tests on real Postgres (CI service), `getPublicEnv()` so marketing pages prerender without secrets.
- V0.1b: `MailPort` (core/ports), `email` module (direct send) + Resend REST provider, rate limiting (Upstash REST or in-memory fallback), contact form (zod validation, honeypot, rate limit, server action, localized errors), "email off" tests, lint rules for module public API, modules-no-upward, vendor SDKs and DB drivers (8 rules, all with fixtures).
- V0.1a foundation: Next.js 16 + TS strict + Tailwind 4, config defaults/overrides, next-intl (vi default, en), env validation per profile/module, AppError, structured logger with redaction, SEO helpers + robots/sitemap with hreflang, marketing blocks, module system (defineModule/assertModuleEnabled/validateModules), lazy bootstrap container, dependency-cruiser rules with fixture test, security headers, CI (check + no-secrets build + E2E).
- Design documentation: README, ARCHITECTURE, AGENTS, CLAUDE, ROADMAP, REQUIREMENTS, SECURITY, CONTRIBUTING.
- ADR-0001 (stack), ADR-0002 (hosting/jobs), ADR-0003 (agent tooling), ADR-0004 (config overrides & migrations).
- Project skills under `.claude/skills/`.
- Design fixes over v2.1: see `docs/DESIGN-CHANGES-v2.2.md`.
