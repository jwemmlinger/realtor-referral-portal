# Realtor Partner Portal

A self-contained **Salesforce Visualforce** partner portal that lets real-estate agents submit homebuyer referrals to a mortgage lender and track each buyer's loan progress in real time. It runs as a public **Salesforce Site** and is built as a single page with inline CSS/JS — **no static resources, no external dependencies, no Apex required** to demo.

> Live demo route (example): `https://<your-site-domain>.my.salesforce-sites.com/realtorportal`

![Salesforce](https://img.shields.io/badge/Salesforce-Visualforce-00A1E0) ![API](https://img.shields.io/badge/API-v62.0-blue) ![License](https://img.shields.io/badge/license-MIT-green)

---

## Disclaimer

This is a **front-end demonstration template**. The brand (**Northstar Lending Group**), the partner agency (**Coastal Realty Group**), all loan officers, buyers, amounts, and pipeline records are **fictional sample data** created solely for demo purposes. They do not represent any real company, person, or transaction. No credentials, secrets, or confidential information are stored in this repository.

---

## What it does

The portal models a lender ↔ realtor referral relationship from the **agent's** point of view:

1. **Sign in** to a branded partner portal (demo login is pre-filled and simulated).
2. **See performance at a glance** — active leads, dollars funded this month, average pre-approval time, and pull-through rate.
3. **Submit a new buyer lead** from an open house in seconds via a quick intake form.
4. **Track every buyer** through the loan lifecycle: New Lead → Pre-Approved → Application → Underwriting → Clear to Close → Funded (plus a Stalled state).
5. **Drill into any lead** to see contact details, the assigned loan officer, an auto-generated activity timeline, and add collaboration notes.
6. **Run an affordability estimator** to show buyers a realistic monthly payment on the spot.

## Features

- **Realtor-facing dashboard** — KPI metric tiles + active buyer pipeline in one responsive view.
- **Buyer lead intake modal** — name, contact, loan purpose, property type, purchase price, target close, and self-reported credit; new leads are added to the top of the pipeline instantly.
- **Status pipeline with color-coded badges** — seven lifecycle stages, each with its own styling.
- **Lead detail drawer** — full buyer summary grid, an auto-built milestone timeline, and a live note composer.
- **Affordability estimator** — range slider that computes principal &amp; interest for a 30-year term at a sample rate.
- **Toast notifications** — lightweight confirmations on submit and note actions.
- **Inline SVG brand mark** — wordmark logo drawn in SVG, so there is no image asset to ship or license.
- **System font stack** — no font files; renders crisply on every device out of the box.
- **Fully responsive** — single-column on mobile, multi-column on desktop (≥760px).
- **Zero dependencies** — one `.page` file containing all HTML, CSS, and JavaScript.

## Project structure

```
realtor-referral-portal/
├── force-app/main/default/
│   └── pages/
│       ├── RealtorReferralPortal.page           # The portal (HTML + CSS + JS)
│       └── RealtorReferralPortal.page-meta.xml   # API v62.0, label "Realtor Partner Portal"
├── sfdx-project.json
├── .gitignore
└── README.md
```

## Prerequisites

- A Salesforce org (Developer Edition, Sandbox, or scratch org)
- [Salesforce CLI (`sf`)](https://developer.salesforce.com/tools/salesforcecli) v2+
- The org authorized with the CLI (`sf org login web`)

## Deploy

```bash
# Authorize your org (first time only)
sf org login web --alias MyOrg

# Deploy the page
sf project deploy start --source-dir force-app --target-org MyOrg
```

Then open it directly to preview:

```bash
sf org open --path /apex/RealtorReferralPortal --target-org MyOrg
```

## Publish as a public Site

1. **Setup → Sites** → create or pick a Site and assign a path (e.g. `/realtorportal`).
2. Set the Site's **Active Site Home Page** (or add a web address) to `RealtorReferralPortal`.
3. Grant the **Site Guest User** profile access to the Visualforce Page `RealtorReferralPortal`.
4. Visit `https://<your-site-domain>.my.salesforce-sites.com/realtorportal`.

Because the page ships no static resources, there is nothing extra to expose to the guest user and no font/logo caching to manage.

## How it works (architecture)

Everything lives in one Visualforce page rendered with `standardStylesheets="false"` for a clean, framework-free canvas:

- **Markup** — three regions: a fixed login screen, the main app (top bar + hero + metrics + pipeline + estimator), and two modals (lead intake and lead detail), plus a toast element.
- **Styling** — a single `<style>` block driven by CSS custom properties (`--brand`, `--navy`, etc.) for one-line rebranding.
- **Logic** — one IIFE assigned to `window.RR` exposing `login`, `logout`, `openModal`, `submit`, `openDetail`, `addNote`, `calc`, etc. The pipeline is an in-memory array; the milestone timeline for each lead is generated from its current status.

## Customization

| Want to change… | Where |
| --- | --- |
| **Brand name / wordmark** | The two `.brandmark` blocks in the markup (login + top bar). Edit the `<b>`/`<i>` text and the SVG `<path>`. |
| **Colors** | The `:root` CSS variables at the top of the `<style>` block. |
| **Sample pipeline** | The `pipeline` array in the `RR` IIFE. |
| **Lifecycle stages** | The `STATUS`, `FLOW`, and `MILESTONE` maps; add a matching `.b-*` badge class in CSS. |
| **Estimator rate / term** | The `calc()` function (`r` and `n`). |
| **Partner agency name** | Replace the `Coastal Realty Group` strings in the markup and `MILESTONE`/note text. |

## Wiring to real Salesforce data

This template is front-end only. To make it production-ready:

- Add an **Apex controller** with `@RemoteAction` methods (or expose an Apex REST / Lightning endpoint) and replace the in-memory `pipeline` array with a server fetch.
- On **Submit Lead**, insert a `Lead` (or custom object) record and route it via Assignment Rules / Omni-Channel.
- Persist **notes** as `Task`/`FeedItem` records tied to the lead.
- Secure guest access with field-level security and a dedicated guest profile, and validate all inputs server-side.

## License

MIT — see below. Provided as-is for demonstration and learning purposes.
