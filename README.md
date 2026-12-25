# NZ Residential Electrical Compliance & FDE Hub (`v7.7`)

> **Free offline-first PWA for New Zealand Licensed Electricians (EWRB)** — Auto-fill official **WorkSafe WKS-14 CoC & ESC** and **EWRB Record of Inspection (RoI)** PDFs, verify **AS/NZS 3000:2018 Section 8** tests, and export 1-click **Council CCC (B-414 / Form 6)** `.zip` archives.

[![Live App (English)](https://img.shields.io/badge/Launch%20App-English%20(NZ)-0284c7?style=for-the-badge)](https://nz-elec-fde.pages.dev/?lang=en)
[![Live App (Bilingual)](https://img.shields.io/badge/中文界面%20%2F%20纯英文导出-Open-16a34a?style=for-the-badge)](https://nz-elec-fde.pages.dev/)
[![Compliance Guides](https://img.shields.io/badge/NZ%20Guides-AS%2FNZS%203000-0f172a?style=for-the-badge)](https://nz-elec-fde.pages.dev/guides/)

*This public repository hosts New Zealand electrical compliance cheat sheets, user guides, release notes, and feedback Issues for the NZ Residential Electrical FDE Command Center. Core application source code is maintained privately.*

---

## Quick Links
- **Launch Web / Mobile PWA (NZ English):** https://nz-elec-fde.pages.dev/?lang=en
- **Launch Web / Mobile PWA (Bilingual UI, strictly NZ English PDFs):** https://nz-elec-fde.pages.dev/
- **Online Compliance Guides:** https://nz-elec-fde.pages.dev/guides/
- **Sample Output Pack (`v7.7` Release ZIP):** https://github.com/sparky-tools/nz-elec-fde/releases/tag/v7.7
- **Report a Bug / Request a Feature:** [GitHub Issues](https://github.com/sparky-tools/nz-elec-fde/issues)
- **Privacy Policy & Statutory Disclaimer:** [PRIVACY.md](./PRIVACY.md)
- **Support Contact:** `electricalfde@gmail.com`

---

## ⚡ 30-Second Quick CoC / ESC Mode (1-Screen Express Certificates)

Most daily sparky jobs don't need an 8-stage new-build tracker. **30-Second Quick CoC / ESC Mode** puts everything on **one mobile-friendly screen** so you can finish your statutory paperwork before leaving the driveway.

### How It Works (3 Steps — Under 30 Seconds)
1. **Tap `⚡ 30s Quick CoC / ESC` & Pick a Preset** — Choose the official form and job preset. Your **EWRB Practising Licence**, name, company details, and **handwritten e-Signature** auto-fill from your saved profile.
2. **Enter Address + AS/NZS 3000 Section 8 Readings** — Type the installation address (optional `BC` / `15-digit ICP` / Client Name) and your test results (**Earth Continuity ≤ 0.5 Ω**, **IR ≥ 1.0 MΩ**, **RCD ≤ 300 ms**, **EFLI**, **Polarity**) with a live **PASS / FAIL** validation badge.
3. **Export Official PDF & Share Immediately** — Generates a flattened, regulation-aligned official NZ PDF, auto-archives it locally for **7-year ESR 2010 retention**, and lets you tap **`📤 Share PDF`** straight to **WhatsApp, Email, or AirDrop**.

### All 4 Official NZ Government PDFs Included
| Form | When to Use |
| --- | --- |
| **WKS-14 CoC & ESC** *(Combined)* | New sub-circuits, MSB upgrades, EV chargers, heat pumps, alterations & additions |
| **WKS-14 Standalone ESC** | Low-risk maintenance & like-for-like replacements |
| **WKS-14 Builder's Temp Supply CoC** | Temporary construction power boards (supports optional BC & ICP) |
| **EWRB Record of Inspection (RoI)** | Pre-filled High-Risk PEW pack for your independent Electrical Inspector (**Inspector signature intentionally left blank per ESR 2010 Reg 70**) |

### 10 Built-In NZ Residential Presets (+ Custom Scope)
Each preset auto-fills compliant **New Zealand English** `Description of Work` and the correct **PEW Risk classification**:
- `New Power & IC-F Lighting Sub-Circuits` *(General)*
- `Main Switchboard (MSB) Upgrade & MEN Earthing` *(High-Risk)*
- `Dedicated 32A EV Charger Circuit` *(General)*
- `Heat Pump / Hot Water Cylinder Circuit` *(General)*
- `Oven & Induction Cooktop Circuit` *(General)*
- `Bathroom Extraction Fan & Towel Rail` *(General)*
- `Grid-Connected Solar PV & Battery Inverter` *(High-Risk)*
- `Spa Pool / Detached Shed Submain` *(General)*
- `Builder's Temporary Supply Board` *(High-Risk)*
- `Like-for-Like Maintenance / Replacement` *(Low-Risk)*
- `Custom Scope` *(write your own NZ English description)*

> **Try it right now (free, no sign-up, works offline):** [**⚡ Launch 30s Quick CoC / ESC →**](https://nz-elec-fde.pages.dev/?lang=en)

---

## See Real Generated Output (100% Synthetic NZ New-Build Sample)

Below are actual PDFs generated end-to-end by **v7.7** for a **100% fictional** Rolleston, Selwyn new build (`42 Kauri Crescent, Rolleston, Selwyn 7614` · `BC260418` · `ICP 0000884210OR4F2` · *synthetic data only*):

| Official WorkSafe WKS-14 CoC & ESC | Official EWRB Record of Inspection (RoI) | Council CCC Pre-Submission Summary |
| :---: | :---: | :---: |
| [![WKS-14 CoC & ESC Preview](./samples/42-kauri-crescent-rolleston/previews/preview-wks14-coc-esc.png)](./samples/42-kauri-crescent-rolleston/pdfs/OFFICIAL-WKS14-CoC-ESC-COC-2026-042.pdf) | [![EWRB RoI Preview](./samples/42-kauri-crescent-rolleston/previews/preview-ewrb-roi.png)](./samples/42-kauri-crescent-rolleston/pdfs/OFFICIAL-EWRB-RoI-ROI-2026-042.pdf) | [![Council CCC Summary Preview](./samples/42-kauri-crescent-rolleston/previews/preview-council-ccc-summary.png)](./samples/42-kauri-crescent-rolleston/pdfs/Council_CCC_Summary_42_Kauri_Crescent_Rolles_20261221.pdf) |

- **ESR 2010 Reg 70 built-in:** The **EWRB RoI Inspector signature is intentionally left blank** because only an independent Electrical Inspector may sign High-Risk PEW inspections.
- **Browse all 6 sample PDFs:** [`samples/42-kauri-crescent-rolleston/`](./samples/42-kauri-crescent-rolleston/README.md) (WKS-14 CoC/ESC, Standalone ESC, Temp Supply CoC, EWRB RoI, Section 8 Test Sheet, Council CCC Summary).
- **Download complete 10-file Council Submission `.zip`:** [Release `v7.7` — `Sample_Council_Submission_Pack_42_Kauri_Crescent_v7.7.zip`](https://github.com/sparky-tools/nz-elec-fde/releases/tag/v7.7)

---

## Key Features (`v7.7`)

- **30-Second Quick Certificate Mode**: 1-screen express workflow for small jobs, MSB upgrades, EV chargers, heat pumps, solar PV, temp supply, and maintenance — supports all **4 official NZ government PDFs** (`WKS-14 CoC/ESC`, `WKS-14 Standalone ESC`, `Temp Supply CoC`, `EWRB RoI`) with 10 NZ job presets + Custom.
- **Zero-Duplicate Profile Sync**: Save Electrician Name, EWRB Practising Licence, Company, Contact Details, and handwritten e-Signature once — auto-fills every new job and all 11 statutory templates.
- **Strict NZ English Statutory Output**: UI can toggle English / 中文, while all statutory filing fields, printouts, and exported PDFs remain strictly **New Zealand English**.
- **Built-In Inline AI Pre-Check (Zero API Key Setup)**: Instant Layer 1 local rules + built-in Gemini AI pre-auditing right inside the form modal, with **1-click apply** for compliant English `Description of Work` (daily free quota per device).
- **Offline-First & 1-Click ZIP Archive**: Stores site photos and PDFs locally in IndexedDB; export a **Full Project Archive (`.zip`)** or **Government / Council Submission Pack (`.zip`)** anytime for 7-year ESR 2010 retention.
- **Direct Mobile Sharing**: One-tap native share (`WhatsApp / Email / AirDrop`) immediately after generating any official PDF.

---

## 📱 How to Use on Mobile (iPhone & Android — No App Store Needed)

This app is an **offline-first Progressive Web App (PWA)**. Install it straight to your phone's home screen in 10 seconds — no App Store or Google Play download required.

### 1. Install to Home Screen
- **iPhone (Safari):**
  1. Open https://nz-elec-fde.pages.dev/?lang=en in **Safari**.
  2. Tap the **Share** button (square with upward arrow).
  3. Scroll down and tap **Add to Home Screen** → **Add**.
- **Android (Chrome):**
  1. Open https://nz-elec-fde.pages.dev/?lang=en in **Chrome**.
  2. Tap the **⋮** menu (top right) → **Install app** or **Add to Home screen**.

*(Bilingual UI option: open https://nz-elec-fde.pages.dev/ and toggle English / 中文 anytime in the top-right corner — all exported PDFs and statutory filings stay strictly NZ English.)*

### 2. On-Site Field Workflow
- **Fast Navigation**: Use the bottom 5-tab bar (**Stages / Forms / Comply / Docs / Log**); tap **Show Site Details & PEW Risk** at the top to edit EWRB/ICP/BC details anytime.
- **Zero-Typing Tools**: Tap the floating **`📷 Quick Snap`** button to photograph switchboards, test meters, or documents straight into the IndexedDB vault, or **`🎤 Quick Voice`** to log progress hands-free.
- **30-Second Certificates**: Tap **`⚡ 30s Quick CoC / ESC`** to pick a job preset, enter Section 8 test values, and export any of the **4 official NZ PDFs** (`WKS-14 CoC/ESC`, `Standalone ESC`, `Temp Supply CoC`, `EWRB RoI`).
- **Instant Mobile Share**: Right after exporting a PDF, tap **`📤 Share PDF (WhatsApp/Email)`** to send it straight to the homeowner, builder, or Electrical Inspector via **WhatsApp, Email, or AirDrop**.
- **Offline `.zip` Backup**: In the **Docs** tab, tap **`📦 Download Full Archive (.zip)`** or **`🏛️ Gov / Council Pack (.zip)`** to save the entire project folder straight to your phone's **Files** app.
- **One-Tap Updates**: Whenever a new version launches, tap the **`⚡ v7.7`** badge in the top-right corner to clear cached app files and load the latest release without losing any saved jobs.

---

## AS/NZS 3000:2018 Section 8 Quick Reference (NZ Residential)

| Mandatory Test | Pass Limit | Key Notes |
| --- | --- | --- |
| **Earth Continuity** | `<= 0.5 Ohm` | Main earthing conductor, MEN link, protective earthing |
| **Insulation Resistance (IR)** | `>= 1.0 MOhm` | 500V DC (`>200 MOhm` supported directly) |
| **RCD Trip Time** | `<= 300 ms` | 30mA Type A RCDs on lighting, socket & wet-area circuits |
| **Polarity & Connections** | `PASS` | Verify no reversed phase/neutral or transposed earths |
| **Fault Loop Impedance (EFLI)** | Per MCB curve | Verify automatic disconnection time under fault |

## NZ Statutory Forms & Deadlines (ESR 2010)

| Document | Legal Purpose | Statutory Deadline | Retention |
| --- | --- | --- | --- |
| **WKS-14 CoC** | Certifies PEW complies with AS/NZS 3000 & ESR 2010 | Before connection / within 20 working days of completion | **7 years** |
| **WKS-14 ESC** | Certifies connected installation is safe to use | **Within 20 working days** after connection/livening | **7 years** |
| **EWRB RoI** | Independent inspection of High-Risk PEW (Reg 70) | Signed by an **independent Electrical Inspector** before livening | **7 years** |
| **Council CCC Pack** | Building Consent sign-off (`G9`, `F7 / NZS 4514`, `G4`, `H1 / NZECP 54`) | Submit clean PDF pack to minimise Council RFIs | **7 years** |

---

## Documentation
- [AS/NZS 3000 Section 8 Testing Cheat Sheet](./docs/as-nzs-3000-section-8-cheat-sheet.md)
- [WorkSafe WKS-14 CoC/ESC & EWRB RoI Guide](./docs/wks14-coc-esc-roi-guide.md)
- [新西兰电工合规文档中文指南](./docs/nz-electrician-docs-zh.md)
- [Changelog & Release Notes](./CHANGELOG.md)
- [Privacy Policy & Disclaimer](./PRIVACY.md)

## Pricing & Roadmap
- **Currently Free (Early Access)**: Core offline PWA, 30s Quick CoC/ESC/Temp/RoI, all 11 forms & PDF exports, 1-click `.zip` archives, and daily free AI pre-checks are free to use during early access.
- **Upcoming Pro Plan**: Optional email-based multi-device cloud sync, unlimited AI multimodal auditing/OCR, and team/company document retention workspaces. Existing local & ZIP export workflows remain yours permanently.

---

> **Disclaimer**: Independent compliance productivity tool — not affiliated with or endorsed by WorkSafe NZ, EWRB, MBIE, or any Council BCA. Under ESR 2010, legal responsibility for electrical safety and certification remains solely with the signing Licensed Electrical Practitioner.
>
> **Copyright**: © 2026 INPROJECTS LIMITED (NZBN 9429049292558), trading as Sparky Tools NZ. All rights reserved. Official WKS-14 & EWRB RoI templates remain Crown Copyright of WorkSafe New Zealand / EWRB.
