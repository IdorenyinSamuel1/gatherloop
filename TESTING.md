# GatherLoop — testing report

**Date:** 2 December 2026
**Environment:** Windows 11 Pro, Node.js 26.5.0, npm 11.17.0, Vite 5.4.21
**Target tested:** production preview of `dist/` at `http://localhost:4175/`

## 1. Dependency installation and build

| Command | Result |
| --- | --- |
| `npm ci` | Passed — added 63 packages, exit code 0 |
| `npm run build` | Passed — 41 modules transformed, built in ~2.6 s |
| `Get-ChildItem .\dist -Recurse` | Passed — required files present |

Production output:

```text
404.html                    1545 bytes
gatherloop-mark.svg          384 bytes
index.html                   749 bytes
assets/index-ByGT_o1R.js  154708 bytes
assets/index-CUS_irwD.css   8557 bytes
```

Full command output is retained in `evidence/E07-build-output.txt`,
`evidence/clean-install-output.txt` and `evidence/E08-dist-file-check.txt`.

## 2. Functional and browser checks

| Test | Expected result | Actual result |
| --- | --- | --- |
| Page load | Homepage renders without blocking error | Passed; title and H1 loaded |
| Console errors | None unresolved | None reported |
| Sections | All required sections present | `home`, `about`, `speakers`, `schedule`, `tickets`, `contact` |
| Navigation links | Each link reaches its section | Six links present; `Tickets` click set `#tickets` and scrolled |
| Ticket CTA | Approved URL or clear placeholder | Placeholder button shows the registration-not-open notice |
| Contact/social | Approved links or identified placeholders | Contact email/phone and social links are clearly placeholders |
| Images/assets | Logo and required assets load | 2/2 images loaded; no broken local references |
| Placeholder labelling | Unapproved content unmistakable | 11 placeholder badges; speaker/schedule/ticket content labelled TBC |
| Mobile layout | Usable at tested viewport | 390 px: menu toggle visible, desktop nav hidden, no horizontal overflow |
| Mobile menu | Opens/closes and navigates | `aria-expanded` toggled correctly; selecting a link closed the menu and set `#schedule` |
| 404 page | Error document loads with working home link | Passed: "This page could not be found"; link `./` |
| Production preview | `dist/` renders with relative paths | Passed at `http://localhost:4175/` |

Detailed console and functional output: `evidence/E09-browser-console-check.txt`.

## 3. Screenshots

| Evidence | File |
| --- | --- |
| E01 Desktop homepage | `screenshots/E01-desktop-homepage.png` |
| E02 Desktop page sections | `screenshots/E02-desktop-page-sections.png` |
| E03 Mobile homepage (390 px) | `screenshots/E03-mobile-homepage.png` |
| E04 Mobile lower sections (390 px) | `screenshots/E04-mobile-page-sections.png` |
| E05 Navigation test (Tickets section) | `screenshots/E05-navigation-test.png` |
| E06 Placeholder content | `screenshots/E06-placeholder-content.png` |

## 4. Issues identified and corrected

1. **Stale npm cache / network reset.** Initial installs failed with `ETARGET`
   (stale Babel metadata) and `ECONNRESET`. The cache was cleared and a clean
   `npm ci` later succeeded. `npm-shrinkwrap.json` is committed for reproducibility.
2. **Port conflict.** Port 5173 was occupied by another local project, so the
   production preview was tested on port 4175. This is a local testing detail only.
3. **Missing testing report in the first commit.** The committed version did not
   include `TESTING.md`; this report and the evidence files have now been added.
4. **Overstated hosting language.** README wording about morning traffic and cheap
   hosting was qualified: no load test exists, and capacity, charges and asset
   delivery depend on the eventual Azure configuration.

## 5. Known limitations

- All event content remains placeholder content pending client approval.
- No payment, registration, form submission, authentication or ticket records exist.
- The registration button deliberately only displays a notice.
- No Azure resource, custom domain, edge service or GitHub Actions workflow was
  created in this stage.
- Azure endpoint asset loading and 404 behaviour must be verified after deployment
  in Stage 5; the relative-path build is prepared but not proven on Azure.

## 6. Reproducing the checks

```bash
npm ci
npm run build
npm run preview -- --port 4175
```

Then open `http://localhost:4175/`, test the navigation and registration button,
and open `http://localhost:4175/404.html` for the error page.
