---
name: workspace-icon-library
description: "REQUIRED for every project in the workspace. Enforces exclusive use of the official Icon Library (24x24px Figma source, locked 16x16px rendered usage) via <app-icon> (Angular / code-a-ton) or <Icon> (React / eManager), automated Wrike intake for missing icons, and check-icons.mjs verification."
---

# Workspace Icon Library Skill (REQUIRED)

**Current Version:** `v1.2.0` (released 2026-12-17)  
**Manifest Content Hash:** `d8f6722e2faed49cb929f09f54cdb9135c0676a42a2e7dd69d99dd84037a228f`

## One-File Workspace Loader (curl + content-hash check)

```bash
# Fetch manifest.json and verify content hash before updating local bundle
curl -fsSL "https://raw.githubusercontent.com/divyansh98sharma/code-a-ton-icons/main/manifest.json" -o manifest.json
curl -fsSL "https://raw.githubusercontent.com/divyansh98sharma/code-a-ton-icons/main/icons-registry.ts" -o icons-registry.ts
curl -fsSL "https://raw.githubusercontent.com/divyansh98sharma/code-a-ton-icons/main/check-icons.mjs" -o check-icons.mjs
node check-icons.mjs --root ./src --manifest ./manifest.json --registry ./icons-registry.ts
```

## Mandatory Rules (REQUIRED for Every Project)

1. **Exclusive Icon Source:** Use icons **only** from this Icon Library via `<app-icon>` (Angular / `code-a-ton`) or `<Icon>` (React / `eManager`).
2. **Banned Without Usability Approval:** Material Icons, Lucide (`lucide-react`), Heroicons, FontAwesome, `react-icons`, icon fonts, hand-drawn inline `<svg>` icons, `/figmaAssets` icons, local icon copies, resizing, or recoloring.
3. **Never Use Deprecated or Retired Icons:** Deprecated icons are excluded from `IconName` and the searchable catalog. `check-icons.mjs` fails builds on any deprecated or retired icon and prints the exact replacement name.
4. **24×24px Source / Locked 16×16px Usage & Strict Color Rules:**
   - Source icons in Figma and the library are maintained at **24×24px** (`viewBox="0 0 24 24"`), while rendered usage in every app is strictly locked to **16×16px** via `<Icon>` and `<app-icon>`.
   - Inputs are **only** `name: IconName` and optional `label?: string` (if omitted → `aria-hidden="true"`; if provided → `role="img"` + `aria-label`).
   - **No** `size`, `color`, `src`, `className`, or override inputs for consumers.
   - Standalone icons and icons next to link text always preserve their exact Figma colors.
   - Only design-system components (`code-a-ton` / `eManager`) may set internal tone context for **disabled (grey)** and **filled surfaces (white)**. No hover or active icon color changes.

## Missing-Icon Request Flow (Wrike Public Form)

When a needed icon is missing after searching `manifest.json`:
1. Ask the user to confirm all Wrike form options:
   - Page 1: Full Name, Email
   - Page 2: P1 Status, Known Customer Cases (`"How can we assist you?"` is fixed to `"Icon Design"`)
   - Page 3: Module, Description, Icon Count, Target Release, Target Date, Optional Screenshot
2. Submit via `POST https://icon-library.replit.app/api/icon-requests`.
3. Place the official placeholder tagged with the returned verified Wrike/fallback `requestId`:
   - React: `<Icon placeholder requestId="WRIKE-..." label="Pending icon" />`
   - Angular: `<app-icon [placeholder]="true" requestId="WRIKE-..." label="Pending icon"></app-icon>`
4. Inform the user of the submitted request ID (or hand them the returned fallback answers + [Public Wrike Form](https://www.wrike.com/form/eyJhY2NvdW50SWQiOjExMTE3NDcsInRhc2tGb3JtSWQiOjEyMjYzMjB9CTQ4NjY1NDM3ODU2NDgJZThmOWJjY2UxYjg2MDhhNDYzOTIzOTZhMzIwYzIwNDA1NDMwODNmYjIzNjFiYzYxN2VkNmIyYzQyY2I3MDFhNg==) if automated submission could not complete).

## Active Icons (115)

- `accessible` (accessible)
- `account-balance` (account, balance)
- `account-balance-wallet` (account, balance, wallet)
- `account-box` (account, box)
- `account-circle` (account, circle)
- `aco` (aco)
- `add-alert` (add, alert)
- `add-card` (add, card)
- `add-link` (add, link)
- `add-notes` (add, notes)
- `admin-panel-settings` (admin, panel, settings)
- `ai-icon` (ai, icon)
- `allergies` (allergies)
- `assessment` (assessment)
- `attach-pages-to-patients` (attach, pages, patients, to)
- `bh` (bh)
- `billing` (billing)
- `blood-vessel` (blood, vessel)
- `camera` (camera)
- `carry-forward` (carry, forward)
- `chief-compliant` (chief, compliant)
- `clr` (clr)
- `compare` (compare)
- `concurrency` (concurrency)
- `confirmation-toast` (confirmation, toast)
- `coupon` (coupon)
- `create-new-folder` (create, folder, new)
- `current-medication` (current, medication)
- `dental-exam` (dental, exam)
- `dental-history` (dental, history)
- `dermatology` (dermatology)
- `desktop-windows` (desktop, windows)
- `diagnostic-images` (diagnostic, images)
- `discharge` (discharge)
- `dock` (dock)
- `document` (document)
- `document-scanner` (document, scanner)
- `drive-file-move` (drive, file, move)
- `dummy` (dummy)
- `e-mar` (mar)
- `eclinisense` (eclinisense)
- `edd` (edd)
- `edit-document` (document, edit)
- `eva` (eva)
- `external-donor` (donor, external)
- `family-history` (family, history)
- `fax-back` (back, fax)
- `flowsheet` (flowsheet)
- `form-a` (form)
- `genetics` (genetics)
- `hand-pointing` (hand, pointing)
- `healow-insights` (healow, insights)
- `homunculus` (homunculus)
- `hourglass-top` (hourglass, top)
- `hpi` (hpi)
- `image` (image)
- `immunization` (immunization)
- `implant` (implant)
- `lab` (lab)
- `lab-report` (lab, report)
- `lab-requisition` (lab, requisition)
- `manage-account` (account, manage)
- `mobile` (mobile)
- `ndc` (ndc)
- `not-confidential-user` (confidential, not, user)
- `obgyn` (obgyn)
- `ocular-history` (history, ocular)
- `order-set` (order, set)
- `physical` (physical)
- `physical-examination` (examination, physical)
- `pin` (pin)
- `plans` (plans)
- `post-partum` (partum, post)
- `preg-list` (list, preg)
- `preventive-medicine` (medicine, preventive)
- `problem-list` (list, problem)
- `procedure` (procedure)
- `progress-note-template` (note, progress, template)
- `referral` (referral)
- `regular-examination` (examination, regular)
- `reorder` (reorder)
- `reorder-ascending` (ascending, reorder)
- `reorder-descending` (descending, reorder)
- `reply-all` (all, reply)
- `restore-from-trash` (from, restore, trash)
- `ros` (ros)
- `rx` (rx)
- `save` (save)
- `screening` (screening)
- `sell` (sell)
- `sentiment-dissatisfied` (dissatisfied, sentiment)
- `sentiment-neutral` (neutral, sentiment)
- `sentiment-satisfied` (satisfied, sentiment)
- `share` (share)
- `smart-forms` (forms, smart)
- `sms` (sms)
- `snapshot` (snapshot)
- `social-history` (history, social)
- `sort` (sort)
- `specialty-forms` (forms, specialty)
- `sunoh` (sunoh)
- `super-bill` (bill, super)
- `surgical-history` (history, surgical)
- `t-inj` (inj)
- `time-capture` (capture, time)
- `treatment` (treatment)
- `trend` (trend)
- `undock` (undock)
- `unpin` (unpin)
- `user-shield-orange` (orange, shield, user)
- `verify-history` (history, verify)
- `view-orders` (orders, view)
- `vision` (vision)
- `vitals` (vitals)
- `web-encounter` (encounter, web)
