---
name: workspace-icon-library
description: "REQUIRED for every project in the workspace. Enforces exclusive use of the official Icon Library (24x24px Figma source, locked 16x16px rendered usage) via <app-icon> (Angular / code-a-ton) or <Icon> (React / eManager), automated Wrike intake for missing icons, and check-icons.mjs verification."
---

# Workspace Icon Library Skill (REQUIRED)

**Current Version:** `v1.2.0` (released 2026-12-17)  
**Manifest Content Hash:** `17feba3a3b2203e52e56765d06cfcd9ec088336e2165c6f18f5ea3acac16c8fd`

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
2. Submit via `POST https://code-a-ton-icons.replit.app/api/icon-requests` with `Content-Type: application/json` and the **exact** required JSON schema below:

```json
{
  "requestedIconName": "prescription-refill",
  "fullName": "Jane Doe",
  "email": "jane.doe@company.com",
  "isP1": "No, this request is NOT for a P1",
  "hasCustomerCases": "No, there are no known cases for this item.",
  "module": "prescription-refill",
  "description": "16x16 toolbar icon for requesting a medication refill.",
  "iconCount": 1,
  "release": "The upcoming release",
  "targetDate": "2026-12-31"
}
```

**Required JSON keys & exact allowed enum values:**
- `requestedIconName` *(string, required)*: Proposed lowercase-hyphen icon name.
- `fullName` *(string, required)*: Requester full name.
- `email` *(string, required, valid email)*: Requester email address.
- `isP1` *(enum, required)* — must be one of:
  - `"No, this request is NOT for a P1"`
  - `"Yes, this request is for a P1"`
  - `"Not sure, P1 status is pending"`
- `hasCustomerCases` *(enum, required)* — must be one of:
  - `"No, there are no known cases for this item."`
  - `"Yes, there is at least one known case for this item."`
- `module` *(string, required)*: Wrike generates the task header as `Icon Design - <module>`. Set this to `requestedIconName` by default (e.g. `"delete"` → `Icon Design - delete`) — never send `"NA"` or `"N/A"` — or use a specific icon/module title only when the user explicitly provides one.
- `description` *(string, required)*: Clear visual and functional description of the requested icon.
- `iconCount` *(integer >= 1, required)*: Number of icons requested.
- `release` *(enum, required)* — must be one of:
  - `"The upcoming release"`
  - `"The following release"`
  - `"A future release"`
  - `"Other"`
- `targetDate` *(string YYYY-MM-DD, required)*: Target delivery date.
- `attachmentBase64` *(string | null, optional)* and `attachmentFilename` *(string | null, optional)*: Optional reference screenshot.

3. Place the official placeholder tagged with the returned verified Wrike/fallback `requestId` (`response.request.requestId`):
   - React: `<Icon placeholder requestId="WRIKE-..." label="Pending icon" />`
   - Angular: `<app-icon [placeholder]="true" requestId="WRIKE-..." label="Pending icon"></app-icon>`
4. Inform the user of the submitted request ID (or hand them the returned fallback answers + [Public Wrike Form](https://www.wrike.com/form/eyJhY2NvdW50SWQiOjExMTE3NDcsInRhc2tGb3JtSWQiOjEyMjYzMjB9CTQ4NjY1NDM3ODU2NDgJZThmOWJjY2UxYjg2MDhhNDYzOTIzOTZhMzIwYzIwNDA1NDMwODNmYjIzNjFiYzYxN2VkNmIyYzQyY2I3MDFhNg==) if `automatedSubmissionSucceeded` is `false`).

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
