# Privacy Policy & Statutory Disclaimer

**Effective Date:** 2026-12-20  
**Product:** NZ Residential Electrical FDE Command Center (`https://nz-elec-fde.pages.dev/`)  
**Support Contact:** `electricalfde@gmail.com`

---

## 1. Privacy Policy (NZ Privacy Act 2020)

This application is built with an **offline-first, local-storage-first** architecture to protect electricians, builders, and homeowners:

1. **Local-First Data Storage**: By default, your sites, electrician profile, EWRB licence number, e-Signature, test readings, photos, and generated PDFs are stored **locally in your own browser** (`localStorage` and `IndexedDB`). We do not collect, sell, or store your project records on our servers by default.
2. **Optional Cloud Sync**: If you explicitly configure your own Supabase project credentials in Settings, project data and files sync directly between your devices and your own Supabase database/storage bucket.
3. **Optional AI Compliance Check & OCR**: When you click an AI feature (Inline AI Check, OCR meter reading, invoice OCR, or photo classification), only the specific text or image you submit for that check is sent securely via our Cloudflare Pages proxy (`/api/ai`) to the Google Gemini API. We do not retain submitted documents or images on our server.
4. **Support Messages**: When you submit the in-app **Contact Support** form, your message and reply email are forwarded solely so we can respond to your inquiry.
5. **Web Analytics**: We use privacy-friendly, cookieless Cloudflare Web Analytics to measure aggregate traffic (page views, country, device type) without tracking individual identities or form contents.

## 2. Statutory Compliance Disclaimer

- **Independent Tool**: NZ Residential Electrical FDE Command Center is an **independent productivity and pre-check tool**. It is **not** an official government system and is not endorsed by WorkSafe New Zealand, the Electrical Workers Registration Board (EWRB), MBIE, or any New Zealand Territorial Authority (Council / BCA).
- **Legal Responsibility**: Under the **Electricity (Safety) Regulations 2010 (ESR 2010)** and **AS/NZS 3000:2018**, legal responsibility for electrical safety, testing accuracy, independent inspection requirements (including **Reg 70 RoI** independence), and statutory certification remains **solely with the signing Licensed Electrical Practitioner**.
- **7-Year Record Retention**: Under ESR 2010, CoCs, ESCs, and RoIs must be retained for at least 7 years. Use the built-in **1-Click Project Archive (`.zip`)** export to back up your official PDFs and supporting documents permanently.

## 3. Contact

For privacy requests, compliance feedback, or Council/industry inquiries, email **`electricalfde@gmail.com`** or use the in-app **Contact Support** dialog.
