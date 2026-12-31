# TimeCapsule — Digital Legacy & Dead Man's Switch Vault

Client-side prototype built for **SEU CS Spark 2026** (Round 1: Online Preliminary) under **Domain B — UN SDG 10 (Reduced Inequalities), Target 10.2**[cite: 1, 3, 15].

> **SIMULATED BUILD NOTICE:** This submission uses synthetic/dummy data only[cite: 9, 15]. Authentication, persistence, Email/SMS/WhatsApp dispatches, and receipt acknowledgements are simulated in-browser (`localStorage`) with no live backend or external messaging APIs[cite: 6, 15].

## Who Should Use It (Target Users)
* **Families Without Formal Legal Advisors:** Households managing informal savings, FDRs, insurance policies, or community funds who need a structured reference checklist.
* **Vault Owners (Primary Role):** Individuals who want to organize asset references, claim steps, and nominee contact details in one place.
* **Designated Nominees (Recipient Role):** Spouses, parents, or dependents who need a clear handover summary and receipt acknowledgement flow during a trigger event.
* **Community & NGO Facilitators (Adoption Context):** Awareness desks or micro-finance educators helping underserved families prepare claim-ready documentation.

## How to Use (Step-by-Step)
1. **Open the App:** Launch `index.html` directly in a modern browser or open the deployed HTTPS URL (no build step required)[cite: 4, 15].
2. **Sign In (RBAC Demo):** Use **1-Click Owner** (`owner.demo@timecapsule.local` / `Owner#2026`) or switch to **Nominee** (`nominee.demo@timecapsule.local` / `Nominee#2026`)[cite: 4, 15].
3. **Toggle Language:** Switch between **English** and **বাংলা** from the auth gate or sidebar[cite: 15, 16].
4. **Manage Synthetic Records (Owner):** Add or review demo assets (reference ID, approximate value, claim guide) and nominees (email, phone, relation)[cite: 9, 15].
5. **Simulate Handover & Receipts:** Click **Trigger Handover (Simulated)** on **Overview**, inspect logs under **Dispatch & Receipts**, then switch to **Nominee** to mark receipt acknowledgement[cite: 6, 15, 16].
6. **Export Handover Sheet:** Click **PDF Report / Print** to print or save the formatted handover form as PDF[cite: 15, 16].

## Key Benefits (Prototype & Estimated Value)
* **Reduced Risk of Unclaimed Assets:** Keeps account/locker references and branch claim checklists organized instead of scattered across notes.
* **Safer Handover Habits:** Encourages storing references and claim instructions rather than raw passwords, OTPs, or banking PINs[cite: 15, 16].
* **Bilingual Accessibility:** Supports both English and Bangla so non-English-speaking nominees can follow the workflow[cite: 15, 16].
* **Verifiable Handover Trail (Simulated):** Tracks `sent` → `delivered` → `acknowledged` states to illustrate accountability[cite: 6, 15].
* **Estimated Time Savings (Not a Measured Benchmark):** May save families several hours of document/branch hunting per year in real-world adoption; current tests only verify UI flows, role switching, receipt states, and print layout[cite: 5, 15].

## Pre-Created Demo Credentials (RBAC)
| Role | Email | Password | Permissions |
| :--- | :--- | :--- | :--- |
| Owner | `owner.demo@timecapsule.local` | `Owner#2026` | Add/remove assets & nominees, reset timer, trigger simulated handover, reset demo[cite: 15] |
| Nominee | `nominee.demo@timecapsule.local` | `Nominee#2026` | Read-only handover view & simulated receipt acknowledgement[cite: 15] |

## Build & Run Instructions
1. Keep `index.html` and `README.md` at the repository root[cite: 15].
2. Open `index.html` directly or host on any static HTTPS provider (GitHub Pages, Vercel, Netlify)[cite: 4, 15].

## Repeatable Test Steps
1. Open the live HTTPS URL and click **1-Click Owner**[cite: 4, 15].
2. Verify seeded synthetic assets/nominees or add a dummy record[cite: 9, 15].
3. Trigger a simulated handover and confirm entries in **Dispatch & Receipts**[cite: 6, 15, 16].
4. Switch to **Nominee** and acknowledge a receipt[cite: 15, 16].
5. Open **PDF Report / Print** and inspect `/docs`[cite: 4, 15, 16].

## Third-Party & Generative AI Disclosure
* **Third-party frontend assets:** Tailwind CSS (CDN) and Google Fonts (`Inter`, `Hind Siliguri`, `JetBrains Mono`)[cite: 6, 15, 16].
* **Generative AI contribution:** AI assisted in drafting UI scaffolding, bilingual copy, and simulation logic; the team reviewed, adapted, integrated, and tested the submission[cite: 6, 15].
* **Simulated components:** Auth, `localStorage` persistence, Email/SMS/WhatsApp dispatches, and delivery/receipt webhooks[cite: 6, 15, 16].

## Known Limitations & Safety
* No real backend database, live SMTP/SMS/WhatsApp delivery, cryptographic key escrow, or legal validity[cite: 15].
* Never store real NIDs, passwords, banking PINs, or API keys in this repo or app[cite: 6, 9, 15, 16].
* Submission freeze: no commits after **31 December 2026, 6:00 PM (BST)**[cite: 3, 5, 10].
