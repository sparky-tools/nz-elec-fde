# Changelog

## v7.7 (2026-12-21)
- **NZDT (+13) Timezone Fix**: Fixed 1-day-off UTC date shift across `addWorkingDays`, `addCalendarDays`, `addYears`, `todayISO`, and PDF generation dates so 20-working-day ESC deadlines and 7-year ESR 2010 retention dates match New Zealand local time accurately.
- **Official PDF & Naming Polish**:
  - `F04` Temp Supply CoC now includes Building Consent (`BC`) and `ICP` numbers in Location Details when provided.
  - `F03` renamed from hardcoded `ORION-ICP` to generic `LINES-ICP` for nationwide New Zealand lines networks.
  - `F06` smoke alarm quantities now use clean singular/plural grammar (`1 unit` / `N units`).
  - `Council_CCC_Summary` now renders clean English Stage titles without leftover digits/Chinese prefixes.
- **Public Synthetic Sample Pack**: Published full fictional Rolleston, Selwyn new-build PDF previews, 6 sample PDFs, and downloadable 10-file Council Submission `.zip` on Release `v7.7`.

## v7.6 (2026-12-17)
- **Inline AI Compliance Pre-Check**: Run Layer 1 local rules + built-in Gemini AI checks directly inside the form editor modal without switching tabs.
- **1-Click Apply Description**: Insert compliant NZ English `Description of Work` straight into the active form and auto-save.
- **Pure English Audit Output in EN Mode**: Both local hard rules and Gemini prompts dynamically switch to concise New Zealand English when `?lang=en` is active.

## v7.5 (2026-12-15)
- Expanded **30s Quick Express Mode** to switch between all **4 official NZ government PDFs** (`WKS-14 CoC/ESC`, `WKS-14 Standalone ESC`, `Temp Supply CoC`, `EWRB RoI`).
- Added **10 high-frequency NZ residential presets** (MSB upgrade, EV charger, lighting/power, heat pump/HWC, oven/induction, bathroom extraction, solar PV, spa/shed submain, temp supply, maintenance) + Custom scope.

## v7.4 (2026-12-15)
- Added **30s Quick CoC/ESC** express modal on the top toolbar.
- Added zero-config server-side AI proxy (`/api/ai`) powered by `gemini-3.5-flash-lite` with per-IP daily quota protection.

## v7.3 (2026-12-15)
- Launched bilingual static compliance guides (`/guides/`) covering WKS-14 CoC/ESC, High-Risk PEW & RoI, AS/NZS 3000 Section 8 testing, and Chinese NZ electrician documentation.
- Verified ownership and submitted sitemaps to Google Search Console & Bing Webmaster Tools.

## v7.0 – v7.2 (2026-12-15)
- Fixed ICP number mapping on official `WKS-14` & `EWRB-RoI` PDFs.
- Added cross-project **Global Electrician Profile**, 400ms debounced auto-save, field-level sync merge, and native mobile PDF sharing (`navigator.share`).
- Added zero-dependency offline **1-Click ZIP Archive** (`Full Project` & `Government / Council Pack`) and full standard A4 PDF generation for all 11 forms + CCC summary.
- Migrated all photos to IndexedDB with live search, sync badges, and 7-year retention dates.
- Enforced strict NZ English filing content across all forms, presets, printouts, and PDFs (including automatic Nominatim `en-NZ,en` address normalization).
- Added SEO Meta, JSON-LD (`SoftwareApplication` + `FAQPage`), `robots.txt`, `sitemap.xml`, and `llms.txt`.
