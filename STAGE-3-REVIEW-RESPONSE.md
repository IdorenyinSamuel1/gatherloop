# GatherLoop Conference Website — Stage 3 Review Response

**Document type:** Technical review response and evidence submission
**Project:** GatherLoop Conference Website — Group 3 Cloud and DevOps Capstone
**Stage:** Stage 3 — Website Development
**Team:** Team 3
**Review date:** 26 November 2026
**Response date:** 2 December 2026

| Document control | Detail |
| --- | --- |
| Repository | `https://github.com/IdorenyinSamuel1/gatherloop.git` |
| Branch | `main` (tracks `origin/main`) |
| Application commit reviewed | `7d147b230f46194d84ea3f3ec60fd34be4683385` — “final commit”, 25 November 2026 |
| Deployment target | Azure Blob Static Website Hosting, subject to formal Stage 2 approval |
| Local project path | `C:\my tools\GitHub\gatherloop-website` |
| Review status | **Evidence package prepared for re-review.** Acceptance remains a reviewer decision. |
| Evidence package status | `TESTING.md`, `screenshots/E01–E06` and `evidence/E07–E10` are present in the working tree but were added after commit `7d147b2`; they must be committed before final handover. |

## 1. Executive summary

The review’s conditional acceptance identified missing proof of build, screenshots,
testing results, README presence and source transfer. This response supplies those
items and corrects the two remaining documentation gaps in the original report.

**What is now confirmed:**

- The application source is committed and pushed to
  `https://github.com/IdorenyinSamuel1/gatherloop.git` on `main` at commit
  `7d147b2`.
- A clean dependency installation (`npm ci`) completed successfully (63 packages).
- A production build (`npm run build`) completed successfully (41 modules).
- `dist/` contains `index.html`, `404.html`, the logo SVG, CSS and JavaScript.
- Desktop and mobile layouts were exercised on the production preview.
- Navigation, the ticket placeholder, the 404 page, asset loading and console
  output were tested with recorded results.
- `README.md`, `HANDOVER.md`, `TESTING.md` and an evidence register now exist.

**What remains outstanding:**

- Stage 2 approval of Azure Blob Static Website Hosting.
- Client approval of all event content and the external registration URL.
- Commit and push of the new evidence files (`TESTING.md`, `screenshots/E01–E06`,
  `evidence/E07–E10`, this response).
- Stage 5 deployment and verification on the actual Azure endpoint.

No permission or claim is made that the site is live, that Azure has been
provisioned, or that Stage 3 has been formally accepted.

## 2. Scope and stage boundaries

| Stage 3 responsibility | Status |
| --- | --- |
| Develop and organise single-page source and public assets | Complete |
| Present approved information or clearly identified placeholders | Complete — all unapproved content labelled |
| Provide responsive desktop/mobile layouts and test interactions | Complete — tested at desktop and 390 px |
| Document setup, build, limitations and handover | Complete in `README.md`, `TESTING.md`, `HANDOVER.md` |
| Submit source/evidence through agreed method | Application committed and pushed; evidence files still need commit |

**Confirmed out of scope and not performed:**

- No Azure resource provisioning or Blob static-website configuration.
- No Linux VM, Nginx, database or backend.
- No payment processing, attendee records or fake registration system.
- No GitHub Actions workflow or Azure OIDC automation (that belongs to Stage 6).
- No claim that the public website is live.

## 3. Actual technical implementation

| Area | Actual implementation | Notes |
| --- | --- | --- |
| Frontend | React 18.3.1 + Vite 5.4.21 + plain JavaScript | No TypeScript |
| Styling | Plain CSS in `src/styles.css` | No CSS framework |
| Page structure | Header, Hero, About, Speakers, Schedule, Tickets, Contact, Footer, Placeholder | Single page, anchor navigation |
| Content | `src/data/content.js` | All placeholders centralised and labelled |
| Entry/error docs | `index.html`; `public/404.html` copied to `dist/404.html` | Both verified in build output |
| Build output | Vite `dist/` | Deploy `dist/` contents to `$web` root |
| Asset paths | `base: './'` in `vite.config.js` | Configuration; Azure endpoint verification still required in Stage 5 |
| Dependencies | `react`, `react-dom`, `vite`, `@vitejs/plugin-react` | `npm-shrinkwrap.json` committed |
| Security | No runtime environment variables, secrets or credentials | Public assets are the logo SVG and 404 page only |
| Hosting target | Azure Blob Static Website Hosting | Recommended in Stage 2; not approved or provisioned here |

### 3.1 Corrections to earlier wording

| Review item | Correction applied |
| --- | --- |
| Traffic claim | README no longer claims the site “handles” morning spikes. It states that static hosting removes application-server maintenance, while capacity/performance depend on hosting configuration, request pattern, asset sizes and any edge/CDN setup. No load test exists. |
| Cost claim | README now states that storage, requests, data transfer and optional edge services may incur charges. |
| Hosting-agnostic wording | Replaced with “static frontend designed for the agreed Azure static-hosting target, with portable source code.” |
| Relative asset paths | `base: './'` is described as configuration, not proof. Verification on Azure is assigned to Stage 5. |
| OIDC stage reference | Automation is referenced only as a later-stage activity (Stage 6); no workflow exists. |
| Stage status | Status is “Website implementation complete; final evidence and repository handover pending” — not “accepted” or “live”. |
| Team designation | Stage 2 = architecture planning; Stage 4 = Azure provisioning; Stage 5 = deployment; Stage 6 = automation. |

## 4. Actual project structure

```text
gatherloop-website/
├── index.html
├── package.json
├── npm-shrinkwrap.json
├── vite.config.js
├── README.md
├── TESTING.md
├── HANDOVER.md
├── STAGE-3-REVIEW-RESPONSE.md
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── styles.css
│   ├── data/content.js
│   └── components/
│       ├── Header.jsx
│       ├── Hero.jsx
│       ├── About.jsx
│       ├── Speakers.jsx
│       ├── Schedule.jsx
│       ├── Tickets.jsx
│       ├── Contact.jsx
│       ├── Footer.jsx
│       └── Placeholder.jsx
├── public/
│   ├── 404.html
│   └── gatherloop-mark.svg
├── screenshots/
│   ├── E01-desktop-homepage.png
│   ├── E02-desktop-page-sections.png
│   ├── E03-mobile-homepage.png
│   ├── E04-mobile-page-sections.png
│   ├── E05-navigation-test.png
│   └── E06-placeholder-content.png
├── evidence/
│   ├── E07-build-output.txt
│   ├── E08-dist-file-check.txt
│   ├── E09-browser-console-check.txt
│   ├── E10-repository-handover.txt
│   ├── clean-install-output.txt
│   └── environment.txt
└── .gitignore
```

## 5. Compliance review against the Stage 3 brief

| Requirement | Status | Evidence / action |
| --- | --- | --- |
| Stage 2 alignment | Recommended architecture supported; formal approval pending | No architecture change; Azure Blob target documented |
| Single-page website | Complete | Source and E01/E02 |
| Header/navigation/ticket CTA | Complete | E01/E02; navigation test in E09 |
| Hero/About/Speakers/Schedule | Complete with placeholders | E01/E02/E06 |
| Tickets/registration | Clear placeholder only | E06 and E09 registration notice |
| Contact/footer | Complete with placeholders | E02/E04 |
| Responsive design | Verified at desktop and 390 px | E01–E04; E09 mobile results |
| Functional elements | Tested | E09 navigation, CTA, 404, assets |
| Browser errors | No console errors | E09 |
| Source/assets | Complete; no broken local references | E09 and E10 |
| README.md | Present | Repository root |
| Screenshots | E01–E06 supplied | `screenshots/` |
| Testing report | Present | `TESTING.md` and E09 |
| Handover notes | Present and updated with repo/commit | `HANDOVER.md` |
| Source submission | Application pushed at `7d147b2`; evidence files pending commit | E10 |
| Stage restrictions | No Azure/VM/Nginx/workflow added | E10 and source inspection |
| Credential safety | No secrets, keys or private attendee data in source | Source/public asset review |

## 6. Evidence register

| ID | File | What it shows | Status |
| --- | --- | --- | --- |
| E01 | `screenshots/E01-desktop-homepage.png` | Desktop homepage: header, hero and hierarchy | Supplied |
| E02 | `screenshots/E02-desktop-page-sections.png` | Full desktop page including lower sections and footer | Supplied |
| E03 | `screenshots/E03-mobile-homepage.png` | Mobile homepage at 390 px | Supplied |
| E04 | `screenshots/E04-mobile-page-sections.png` | Mobile Schedule/Tickets/Contact area at 390 px | Supplied |
| E05 | `screenshots/E05-navigation-test.png` | Tickets section reached via navigation | Supplied |
| E06 | `screenshots/E06-placeholder-content.png` | Visible placeholder badges and ticket CTA context | Supplied |
| E07 | `evidence/E07-build-output.txt` | Actual `npm run build` output | Supplied |
| E08 | `evidence/E08-dist-file-check.txt` | Actual `dist/` recursive file listing | Supplied |
| E09 | `evidence/E09-browser-console-check.txt` | Console result and functional/mobile test record | Supplied |
| E10 | `evidence/E10-repository-handover.txt` | Remote, branch, commit, status and tracked files | Supplied |

Supporting raw evidence: `evidence/clean-install-output.txt`,
`evidence/environment.txt`, `evidence/build-output.txt`,
`evidence/dist-file-check.txt`, `evidence/repository-handover.txt` and
`evidence/credential-scan.txt`.

## 7. Source and repository evidence

```text
origin  https://github.com/IdorenyinSamuel1/gatherloop.git (fetch)
origin  https://github.com/IdorenyinSamuel1/gatherloop.git (push)
main
## main...origin/main
COMMIT 7d147b230f46194d84ea3f3ec60fd34be4683385
DATE   2026-11-25 11:05:48 +0100
SUBJECT final commit
```

The repository is clean for the application source at the recorded commit. The
new documentation and evidence files are currently uncommitted; a follow-up commit
is required before the handover is fully transferred. No credentials, access keys,
tokens or private attendee information are included in the tracked source or public
assets. A credential-pattern scan (`evidence/credential-scan.txt`) returned only
prose statements that no secrets are required.

## 8. Build and dependency evidence

Environment:

| Item | Value |
| --- | --- |
| OS | Windows 11 Pro 64-bit |
| Node.js | v26.5.0 |
| npm | 11.17.0 |
| Git | 2.55.0.windows.3 |
| Prerequisite stated | Node.js 18+ |

Commands and results:

```text
npm ci          -> added 63 packages, exit code 0
npm run build   -> 41 modules transformed, built in 2.60 s, exit code 0
```

```text
404.html                    1545 bytes
gatherloop-mark.svg          384 bytes
index.html                   749 bytes
assets/index-ByGT_o1R.js  154708 bytes
assets/index-CUS_irwD.css   8557 bytes
```

## 9. Functional and browser test record

Tested against the production preview (`dist/`) at `http://localhost:4175/`.

| Test | Expected result | Actual result |
| --- | --- | --- |
| Page load | Homepage renders without blocking error | Passed; title and H1 loaded |
| Section navigation | Each link reaches correct section | Six links present; `Tickets` set `#tickets` and scrolled |
| Ticket CTA | Approved URL opens or action clearly placeholder | Placeholder notice displayed; no payment implied |
| Contact/social links | Approved links work; placeholders identified | Placeholders identified; no broken links |
| Images/assets | Logo and assets load; no broken references | 2/2 images loaded; no broken local references |
| Mobile layout | Usable at tested viewport | 390 px: toggle visible, desktop nav hidden, no overflow |
| Mobile menu | Opens/closes and navigates | `aria-expanded` true/false; link closed menu and set `#schedule` |
| Console/network | No unresolved blocking errors | No console errors |
| Production build | Clean install/build succeeds | `npm ci` and `npm run build` passed |
| Production preview | `dist/` renders with relative paths | Passed on local preview |
| 404 page | Error document loads with home link | Passed; title and heading correct; home link `./` |

## 10. Placeholders and client sign-off

| Placeholder | Required action | Status |
| --- | --- | --- |
| Conference date/time | Replace with approved date/time | Pending approval |
| Venue/city | Replace with confirmed details | Pending approval |
| Speakers | Use only approved names, roles, bios and photos | Pending approval — no invented people |
| Schedule | Replace TBC sessions/times/facilitators | Pending approval |
| Ticket tiers/prices | Add confirmed categories, prices and inclusions | Pending approval |
| Registration URL | Replace with approved external link and test it | Pending approval |
| Contact details | Replace `hello@gatherloop.example` | Pending approval |
| Social media | Add approved accounts and verify links | Pending approval |

## 11. Stage 5 deployment handover

- **Source:** `https://github.com/IdorenyinSamuel1/gatherloop.git`, branch `main`,
  application commit `7d147b2` (plus the evidence commit still to be created).
- **Project root / entry document:** `index.html`.
- **Build commands:** `npm ci` then `npm run build` (Node.js 18+; tested on Node 26.5.0).
- **Output:** contents of `dist/`.
- **Upload rule:** copy the **contents** of `dist/` into the root of the Azure
  `$web` container — do not upload `dist/` as a nested folder.
- **Configure:** static website index document `index.html`; error document `404.html`.
- **Verify after upload:** homepage, CSS/JS/logo assets, navigation, mobile layout,
  404 behaviour and public endpoint.
- **Still pending:** Stage 2 approval, custom domain/HTTPS decision, approved content
  and external registration URL.
- **Rollback:** retain the previous `$web` contents (or a known-good build) before
  replacing them; restore if endpoint verification fails.

## 12. Acceptance checklist

| Check | Status |
| --- | --- |
| Implementation matches formally approved Stage 2 decision | Pending — Stage 2 is still a recommendation |
| Complete source and public assets submitted | Application source pushed; evidence commit pending |
| README.md and HANDOVER.md included and accurate | Yes — updated in working tree |
| Source committed/pushed or transferred | Application at `7d147b2`; evidence files pending commit |
| Exact repo/branch/commit recorded | Yes — repo, `main`, `7d147b2` |
| Desktop and mobile screenshots | Yes — E01–E04 |
| Testing report with actual results | Yes — `TESTING.md` and E09 |
| Clean dependency installation and build demonstrated | Yes — E07 and clean-install output |
| Placeholders and non-functional actions clearly identified | Yes — E06 and E09 |
| No credentials or private data | Yes — none found in tracked source/public assets |
| Stage 5 receives build/output/limitations/deployment details | Yes — Section 11 and `HANDOVER.md` |

## 13. Outstanding actions before final acceptance

1. Commit and push `TESTING.md`, `STAGE-3-REVIEW-RESPONSE.md`, `screenshots/E01–E06`
   and `evidence/E07–E10`; record the new commit ID.
2. Obtain formal Stage 2 Team Lead approval for Azure Blob Static Website Hosting.
3. Obtain client approval for all placeholder content and the registration URL.
4. Replace placeholders in `src/data/content.js` and re-run the build/tests.
5. Deploy in Stage 5, then verify the public Azure endpoint and record evidence.

## 14. Review decision requested

The implementation and local evidence package are submitted for re-review. The
remaining acceptance conditions are formal Stage 2 approval, client content
sign-off, commit of the evidence package, and Stage 5 deployment verification.
