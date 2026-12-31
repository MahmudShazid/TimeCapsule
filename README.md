# TimeCapsule — Digital Legacy & Dead Man's Switch Vault

Client-side prototype built for **SEU CS Spark 2026** (Round 1: Online Preliminary) under **Domain B — UN SDG 10 (Reduced Inequalities), Target 10.2**[cite: 1, 3, 15].

> **SIMULATED BUILD NOTICE:** This submission uses synthetic/dummy data only[cite: 9, 15]. Authentication, persistence, Email/SMS/WhatsApp dispatches, and receipt acknowledgements are simulated in-browser (`localStorage`) with no live backend or external messaging APIs[cite: 6, 15].

## Key Features (Prototype)
* Bilingual UI toggle (**English / বাংলা**)
* Role-based demo views (**Owner** and **Nominee**) with one-click login[cite: 4, 15]
* Asset & nominee management (including nominee email and phone fields)[cite: 15]
* Simulated Dead Man's Switch trigger and receipt status log (`sent` → `delivered` → `acknowledged`)[cite: 6, 15]
* Printable/saveable **Asset Handover Form** (browser Print-to-PDF)[cite: 15]
* Built-in `/docs` view inside the app[cite: 4, 15]

## Pre-Created Demo Credentials (RBAC)
| Role | Email | Password | Permissions |
| :--- | :--- | :--- | :--- |
| Owner | `owner.demo@timecapsule.local` | `Owner#2026` | Add/remove assets & nominees, reset timer, trigger simulated handover, reset demo[cite: 15] |
| Nominee | `nominee.demo@timecapsule.local` | `Nominee#2026` | Read-only handover view & simulated receipt acknowledgement[cite: 15] |

## Build & Run Instructions
No build step or external dependencies are required to run the client-side build[cite: 15]:
1. Place `index.html` at the repository root[cite: 15].
2. Open `index.html` directly in a modern browser, or deploy via any static HTTPS host (GitHub Pages, Vercel, Netlify)[cite: 4, 15].

## Repeatable Test Steps
1. Open the live HTTPS URL (or `index.html`) and click **1-Click Owner**[cite: 4, 15].
2. Verify seeded synthetic assets/nominees, or add a new dummy entry[cite: 9, 15].
3. Trigger a simulated handover from **Overview** and inspect **Dispatch & Receipts**[cite: 6, 15].
4. Switch to **Nominee** and simulate receipt acknowledgement[cite: 15].
5. Use **PDF Report / Print** to verify the handover sheet layout[cite: 15].

## Third-Party & Generative AI Disclosure
* **Third-party frontend assets:** Tailwind CSS (CDN) and Google Fonts (`Inter`, `Hind Siliguri`, `JetBrains Mono`)[cite: 6, 15].
* **Generative AI contribution:** AI assisted in drafting UI scaffolding, bilingual copy, and simulation logic; the team reviewed, adapted, integrated, and tested the final submission[cite: 6, 15].
* **Simulated components:** Auth, `localStorage` persistence, Email/SMS/WhatsApp dispatches, and delivery/receipt webhooks[cite: 6, 15].

## Known Limitations & Safety
* No real backend database, SMTP/SMS/WhatsApp delivery, cryptographic key escrow, or legal validity[cite: 15].
* Never store real NIDs, passwords, banking PINs, or API keys in this repo or app[cite: 6, 9, 15].
* Submission freeze: no commits after **31 December 2026, 6:00 PM (BST)**[cite: 3, 5, 10].
