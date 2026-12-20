# MYCUTI, Premium UI/UX Transformation

Drop-in replacement built from the existing single-file app. No rebuild, no schema change.

## Files
| File | Purpose |
|---|---|
| `index.html` | Transformed app (required). Works standalone. |
| `manifest.json` | PWA manifest (only if the repo does not already have one). |
| `sw.js` | Offline app-shell service worker, stale-while-revalidate. |
| `icon.svg`, `icon-192.png`, `icon-512.png` | App icons (T + clock mark). |

If the repo already has `manifest.json` / `sw.js` / icons, keep yours and replace
only `index.html`, it links `manifest.json` and registers `sw.js` (registration
failure is caught, so the app still runs without them).

## Preserved exactly
- Storage keys `mycuti_data_v1` and legacy `cuti_data_2027_v1`; existing data loads as-is.
- All 61 original element IDs; entry shape `{id,type,start,end,note,days,skippedHolidays}`.
- Calculation functions unchanged byte-for-byte: `analyzeRange`, `computeTotals`,
  `isNonWorkingDay`, `datesInRange`, `getQuota`, `setQuotaField`, holiday generation
  (Federal + Selangor 2027–2031), half-day rules, cross-year splitting.
- JSON export/import and CSV export, calendar modes, year pills.

## New
- Dashboard: annual balance ring + progress, sick balance bar, upcoming days,
  next leave, next public holiday, recent activity, greeting + date.
- Themes: Light / Dark / System x Ocean Blue (default), Emerald Green,
  Midnight Dark, Lavender Purple, Minimal Neutral. CSS variables throughout.
  Legacy `theme: white-glass|midnight` migrates automatically and stays in sync,
  so rolling back to the old file keeps a sensible theme.
- Language: BM/EN instant switch, every new string translated, persisted.
- Autosave: settings/name save on input (debounced) with Saving… / All changes
  saved / Save failed status. The leave form autosaves a *draft*
  (`mycuti_draft_v1`, separate from app data) and restores it after refresh;
  a record is only created on explicit "Add Record".
- Records search + type filter; status colours (completed green, upcoming amber).
- Calendar: weekend shading, leave-type fills, holiday dots, today ring.
- Print / PDF report (browser print stylesheet: balance + records).
- PWA install prompt button (appears when the browser offers installation).
- Mobile floating bottom nav with SVG icons; desktop left sidebar.

## Notes / outstanding
- The uploaded file contained no PDF export and no manifest/service worker;
  print-to-PDF and the PWA files above are additions, not replacements.
- Holiday data is unchanged, including the original caveat that replacement
  holidays are not auto-calculated.
- Suggested commit: `feat(ui): premium dashboard, theme system, autosave, PWA shell`


## v2.1.0, Slide panels + advanced PWA

- Left drawer: profile card (name + annual balance), Dashboard, Apply Leave,
  Leave Calendar, Leave History, Leave Balance, Leave Reports (print/PDF),
  Settings, About. All route to existing functions; no dummy pages.
- Right panel: quick actions, language, Light/Dark/System, 5 accent themes,
  app info (version, install status, connection, last saved, local-only sync),
  install button + install instructions.
- Gestures: swipe from left/right screen edge (26px zone) to open, swipe back
  to close; vertical scrolls, form controls, pill rows and calendar grid are
  excluded. Menu/quick buttons in header as non-gesture alternative.
- Accessibility: dialog roles, aria-expanded/hidden, focus trap + restore,
  Escape, overlay tap, scroll lock, reduced-motion respected.
- PWA: custom install banner (dismissal remembered 30 days), installed
  detection, standalone safe-area CSS, offline indicator (honest: data is
  local-only, no cloud sync), update banner with UPDATE NOW that waits for
  user confirmation and warns if a form draft exists, app shortcuts via
  ?tab= deep links (utama/apply/kalendar/rekod), maskable icon.
- sw.js: cache mycuti-v3-2.1.0; navigations network-first with offline shell
  fallback; assets stale-while-revalidate; new worker waits for SKIP_WAITING
  message instead of force-activating. Bump CACHE_VERSION per deployment.
- Suggested commit: feat(panels,pwa): slide panels, edge gestures, install/update/offline UX

## v2.2.0, Brand identity & app logo
- New "M-Rise" symbol: geometric M + amber calendar binder rings + sunrise dot.
- Lockup MY(navy)CUTI(ocean) + tagline "Manage Your Leave, Simply." in header,
  desktop sidebar, left drawer, right panel, install banner, empty states,
  About, standalone splash screen, browser title/metadata.
- Brand colours fixed across user accent themes. See BRAND.md.
- New assets: logo.svg, logo-dark.svg, logo-symbol.svg, logo-symbol-white.svg,
  logo-mono.svg, icon-maskable-512.png, apple-touch-icon.png, favicon.ico,
  favicon-32/16.png, brand-preview.png. Manifest name/short_name: MYCUTI,
  theme #0B5FFF, background #0A1F44. SW cache mycuti-v4-2.2.0.
- Suggested commit: feat(brand): new MYCUTI logo, icons, PWA branding

## v2.3.1, Remove Buy Me a Coffee
- Removed the header coffee button, the Settings coffee entry, the QR modal,
  the Save QR action, related BM/EN text, and the embedded QR image.
- Generic confirmation and information modals remain unchanged.
- SW cache mycuti-v4-2.3.1.
