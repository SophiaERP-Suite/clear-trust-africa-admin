# Clear Trust Africa Admin

The admin portal for Clear Trust Africa, used by Clear Trust Africa staff (SuperAdmin, Admin and CaseManager roles) to run background checks end to end:

- approve employers
- review applicants
- work checks through their stages
- search NPF and NIMC records
- issue certificates
- handle incident reports and payments
- maintain the system's set-up in the Control Panel

It's a React + TypeScript single-page app. All data comes from the [ClearTrustAfricaAPI](https://github.com/SophiaERP-Suite/ClearTrustAfricaAPI) back end.

> **Status (December 2026): on hold, not ready for production.** Two things must be fixed before this portal is put in front of real users:
> - A SuperAdmin login token is hard-coded in the source, and the login redirect is switched off.
> - Most API calls are hard-coded to `localhost`.
>
> On top of that, `npm run build` currently fails, so the automatic deployment hasn't succeeded since that started. See [Known issues](#known-issues).

## Contents

- [How it fits with the other apps](#how-it-fits-with-the-other-apps)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [How login works](#how-login-works)
- [Project structure](#project-structure)
- [Pages](#pages)
- [Building and deployment](#building-and-deployment)
- [Known issues](#known-issues)

## How it fits with the other apps

Clear Trust Africa is a set of separate apps served under one domain:

| App | Path | Repository |
| --- | --- | --- |
| Login | `/xt/login` | [TBC] |
| Admin portal (this repo) | `/xt/cta_adm` | `clear-trust-africa-admin` |
| Employer portal | `/xt/cta_emp` | [TBC] |
| API | Its own host | `ClearTrustAfricaAPI` |

Users sign in on the login app, which stores a JWT. The admin portal is meant to read that token, check it against the API (`GET /auth/profile`) and send unsigned-in users back to the login app. Today that redirect is commented out; see [How login works](#how-login-works).

## Tech stack

| Part | What's used |
| --- | --- |
| Framework | React 19 with TypeScript 5.9 |
| Build tool | Vite 7 (the `rolldown-vite` build, pinned through `overrides` in `package.json`) |
| Styling | Tailwind CSS 4 (through `@tailwindcss/vite`), plus CSS and JS from a bought admin theme in `src/assets2/` |
| Routing | React Router 7, with every route under the base path `/xt/cta_adm` |
| Forms | React Hook Form |
| HTTP | `fetch` in most request files; one shared Axios instance (`src/api/axios.ts`) for Control Panel calls |
| Charts | Recharts |
| Rich text | Tiptap, sanitised with DOMPurify when shown |
| PDFs | jsPDF and html2canvas, for receipts and certificates |
| Notifications | React Toastify |
| IDs in URLs | Hashids: record IDs are encoded before they go in a URL |

## Getting started

### What you need

- **Node.js 22 or later.** Vite 7 needs 20.19+, but Node 20 reached end of life in April 2026.
- The **API running locally** on `http://localhost:5181`. Follow the ClearTrustAfricaAPI README and start it with its `http` profile. Most pages call that address directly (see [Known issues](#known-issues)).

### 1. Install

```bash
git clone https://github.com/SophiaERP-Suite/clear-trust-africa-admin.git
cd clear-trust-africa-admin
npm ci
```

`npm ci` installs the exact versions in `package-lock.json`. Use it instead of `npm install`, so everyone runs the same versions.

### 2. Create `.env.local`

```
VITE_API_BASE_URL=http://localhost:5181
```

`.env.local` is ignored by Git (the `*.local` rule in `.gitignore`). See [Environment variables](#environment-variables).

### 3. Run it

```bash
npm run dev
```

Open **http://localhost:5173/xt/cta_adm/**. The `/xt/cta_adm/` part matters: the app is built to live under that path, and the root address shows nothing.

### Other scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run build` | Type-check (`tsc -b`), then build to `dist/`. **Currently fails**: see [Known issues](#known-issues) |
| `npm run preview` | Serve the built `dist/` folder locally |
| `npm run lint` | ESLint |

## Environment variables

Vite only passes variables that start with `VITE_` to the app, and they are built into the JavaScript the browser downloads. **Never put a secret in them.** API keys and passwords belong in the API, not here.

| Variable | Required | What it's for |
| --- | --- | --- |
| `VITE_API_BASE_URL` | Yes | Base address of the ClearTrustAfricaAPI, without a trailing slash. Local: `http://localhost:5181`. |

Right now only the Control Panel calls (the 10 files that use `src/api/axios.ts`) read this variable. The other 13 request files have `http://localhost:5181` typed into the code. Until that's fixed, changing the variable won't move the whole app to another API.

There's no `.env.example` in the repository. Add one with the line above, so the next developer knows what to set.

## How login works

**How it's meant to work:**

1. The user signs in on the login app (`/xt/login`), which puts the JWT in `localStorage` as `accessToken`.
2. When the admin portal loads, `RequireLogin` (`src/utils/RequireLogin.tsx`) reads the token and calls `GET /auth/profile`.
3. If the API accepts it, the user is stored in `AuthContext` and the portal renders. If not, the token is removed and the user is sent back to `/xt/login`.
4. Every request sends the token as `Authorization: Bearer <token>`.

**How it works in the code today:**

- `RequireLogin` ignores `localStorage` and uses a **hard-coded SuperAdmin token**, typed into the file.
- The two lines that redirect to the login app are commented out.
- The portal renders whether or not the profile check succeeds.

This was clearly done to make local development easier. It has to be undone before release (see [Known issues](#known-issues), item 1).

Roles come from the token's role claim in the form `<Role> - <Scope>`, e.g. `SuperAdmin - Global`, exactly as the API issues them. The API decides what each role may do. Hiding a menu item in this portal is not access control.

## Project structure

```
clear-trust-africa-admin/
├── .github/workflows/deploy.yml   Builds and FTP-deploys on every push to main
├── public/                        Logos, favicon, coat of arms (served as-is)
├── src/
│   ├── main.tsx, App.tsx          Entry point; router with basename /xt/cta_adm
│   ├── routes/AppRoutes.tsx       Every page route
│   ├── layout/                    AdminLayout, dashboard shell, rich-text editor and renderer
│   ├── components/                Shared pieces: modal, chat panel, header, footer
│   ├── pages/admin/               One folder per section (see Pages)
│   ├── api/                       Request functions, mostly for the Control Panel (Axios)
│   ├── utils/
│   │   ├── Requests/              Request functions for checks, applicants, NPF, NIMC, payments, incidents (fetch)
│   │   ├── ResponseHandlers/      Turn API responses into UI state
│   │   ├── AuthProvider.tsx       Login state (AuthContext, useAuth)
│   │   ├── RequireLogin.tsx       Guards the whole app (see How login works)
│   │   └── hashids.ts             Encodes record IDs for URLs
│   ├── types/                     TypeScript types matching the API's DTOs
│   └── assets2/                   CSS, JS and images from the admin theme
├── vite.config.ts                 base: "/xt/cta_adm/"
└── vercel.json                    Rewrites every path to index.html (only used if hosted on Vercel)
```

Request code lives in two places for historical reasons: `src/api/` (Axios, reads the environment variable) and `src/utils/Requests/` (`fetch`, hard-coded address). New request code should go in `src/api/` and use the shared Axios instance.

## Pages

All paths are under `/xt/cta_adm`.

| Path | Page | What it's for |
| --- | --- | --- |
| `/` or `/Dashboard` | Dashboard | Overview figures and charts |
| `/ApplicantsMgt` | Applicants | List applicants; `/:id` for one applicant's details and documents |
| `/EmployersMgt` | Employers | List employer organisations; `/EmployerNew` to add one |
| `/Tracker` | Check tracker | All checks, stats, overdue checks, checks awaiting assignment or approval, expiring certificates; `/:id` for one check |
| `/Tracker/Certificate/:id` | Certificate | View and download a check's certificate |
| `/CTASearch` | Record search | NPF and NIMC searches; `/Compare/:id` to compare a record with an applicant; `/NPF/:id` for an NPF profile |
| `/IncidentMgt` | Incidents | Incident reports; `/IncidentReportDetails/:irid` for one report |
| `/FinanceMgt` | Payments | Payments list; `/Receipt/:id` for a printable receipt |
| `/Reports` | Reports | Investigation reports |
| `/Communication` | Messages | Messaging with organisations |
| `/OrganizationProfile` | Profile | Clear Trust Africa's own organisation details |
| `/ControlPanel/*` | Control Panel | Users, roles, permissions, role permissions, check types, stages and statuses, incident types and action types, partners, organisation types, countries, states and cities, notification settings, system settings, audit log |

Any other path redirects to the dashboard.

IDs in URLs are encoded with Hashids (salt and minimum length in `src/utils/hashids.ts`), so `/ApplicantsMgt/8Qx3kLmP2a` rather than `/ApplicantsMgt/12`. This only makes URLs tidier. The salt is in the browser code, so anyone can decode them, and the API must still check permissions on every request.

## Building and deployment

### Build

```bash
npm run build
```

This type-checks with `tsc -b`, then bundles to `dist/`. Because `vite.config.ts` sets `base: "/xt/cta_adm/"`, the built files expect to be served from that path.

### Automatic deployment

`.github/workflows/deploy.yml` runs on every push to `main`:

1. Installs Node 20 and the dependencies.
2. Runs `npm run build`.
3. Uploads `dist/` by FTP to the server.

It needs these GitHub repository secrets (Settings → Secrets and variables → Actions, under the `production` environment):

| Secret | What it is |
| --- | --- |
| `FTP_CTA_HOST` | FTP server address |
| `FTP_CTA_USER` | FTP user name |
| `FTP_CTA_PWD` | FTP password |
| `FTP_PORT` | Optional; defaults to 21 |
| `FTP_CTA_ADM_PATH` | Folder on the server the site is served from (the one behind `/xt/cta_adm/`) |

The workflow doesn't set `VITE_API_BASE_URL`, so production builds have no API address for the Control Panel calls. Add it as a repository variable and pass it to the build step:

```yaml
      - name: Build Project
        run: npm run build
        env:
          VITE_API_BASE_URL: ${{ vars.VITE_API_BASE_URL }}
```

### Server set-up

The server must send `index.html` for any path under `/xt/cta_adm/` that isn't a real file, so links like `/xt/cta_adm/Tracker/abc123` work after a page refresh. [TBC: which web server hosts this (IIS or Apache) and where its rewrite rule is kept.] `vercel.json` does the same job, but only if the site is hosted on Vercel.

## Known issues

From a read-through and a test build in December 2026. None of these is fixed yet.

### Must fix before go-live

1. **A SuperAdmin token is hard-coded in `src/utils/RequireLogin.tsx`, and the login check is switched off.**
   - The token belongs to user 6 (`info@cleartrustafrica.com`, role `SuperAdmin - Global`). It expired on 5 September 2026, so it no longer works.
   - Until then, anyone with access to this repository or the built JavaScript could act as a SuperAdmin on the API.
   - It is still in the Git history.

   To fix:
   - Read the token from `localStorage` instead.
   - Restore the redirect to the login app, using an environment variable for its address rather than `localhost:5174`.
   - Only render the portal when the profile check succeeds.
   - If the token may have been used by anyone it shouldn't have been, check the API's audit trail for user 6 before 5 September 2026.
2. **Most API calls go to `localhost`.** 13 files hard-code `http://localhost:5181`, including all of `src/utils/Requests/` and the incident, messaging, notification and partner request files. Some images do the same: the receipt logo and the certificate's coat of arms point to `localhost:5173`/`5174`. In production these calls fail for everyone. Change them all to use `import.meta.env.VITE_API_BASE_URL`, ideally through the shared Axios instance. Use relative paths (`/xt/cta_adm/...`) or imports for the images.
3. **`npm run build` fails, so every deployment fails.** `tsc -b` reports 25 errors:
   - 23 are unused imports and variables, because `noUnusedLocals` is on.
   - 2 are real. `src/api/incidentMgt.ts` line 18 uses an undefined `originalId`, and builds a broken URL (`${BaseURL}  http://localhost:5181/...`). There's also an unused type in `modal.tsx`.

   The bundle itself builds fine with `npx vite build`, but the GitHub workflow stops at the type check. Fix the errors rather than turning off the check.
4. **Some calls use endpoints the API doesn't have.** 11 calls go to `/api/employer/IncidentReports/...` and `/api/employer/IncidentEscalation/...`. The ClearTrustAfricaAPI code reviewed in December 2026 has `/api/IncidentReports` and `/api/IncidentChats` instead. Either the API is missing these, or these calls are out of date. Check against the API's `docs/API_ENDPOINTS.md`.

### Should fix soon

5. **The access token is kept in `localStorage`.** Any script on the page can read it, so a cross-site scripting bug would leak admin sessions. Keep DOMPurify on every place that renders HTML from the API. Longer term, move to an HttpOnly cookie set by the API.
6. **The shared Axios instance reads the token once, when the app loads.** After a fresh login, Control Panel calls send the old (or missing) token until the page is reloaded. Read the token in a request interceptor instead.
7. **The deploy workflow uses Node 20**, which reached end of life in April 2026. Change `node-version` to `22` and `npm install` to `npm ci`.
8. **Plain FTP sends the password unencrypted.** Switch the deploy step to FTPS (`protocol: ftps`) or SFTP if the server supports it.
9. **There's no `.env.example`** (see [Environment variables](#environment-variables)).

### Tidy-up

10. **Leftover template and placeholder content.**
    - The footer links to the theme author on ThemeForest and to placeholder social media pages.
    - The employer profile shows "Lorem ipsum" text.
    - `public/` has test images (`test.jpg`, `logo-test.png`, `vite.svg`).
11. **`src/assets2/js/` contains files that aren't part of the theme.** `inpage.js`, `contentScript*.js` and `secp256k1-*.js` look like browser-extension scripts captured when the theme was saved from a web page. Nothing in the app imports them. Remove them, and `src/index2.html`, after checking.
12. **The package is still named `alphacheck`**, the project's old name. `package.json` and the old README point to the `alpha-check` repository. Rename it to `clear-trust-africa-admin`.
13. **The JavaScript bundle is over 500 kB.** Loading pages with `React.lazy` would make the first load faster.
14. **`.prettierrc` is empty**, so the formatting rules aren't set. Agree a config, or delete the file.

## Contacts

