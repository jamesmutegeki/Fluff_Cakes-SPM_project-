# Fluff Cakes — SPM Project (SYE3104)

Practical examination submission for **SYE3104: Software Project Management**, Uganda Christian University — Advent 2026.

The project plans, executes and closes a **4-route informational website for Fluff Cakes**, a bakery sponsor, over a 14-day baseline (14–27 November 2026). The delivered site is a React 19 + TypeScript single-page application (Vite build, Tailwind CSS) with a hash router, deployed over HTTPS on a free-tier host, plus two serverless API routes for the public cake catalogue and the order enquiry form.

**Live site:** <https://fluff-cakes-zz9u.arcada.app/> — routes `#/`, `#/about`, `#/menu`, `#/order`

## Deliverables

| # | File | Part | Content |
|---|------|------|---------|
| 01 | `01_Lecturer_Approval_Message.docx` | — | Scope pitch and written lecturer approval |
| 02 | `02_Fluff_Cakes_Project_Charter.docx` | A | Objectives, scope (as amended by CR-REAL-01), success criteria, authority |
| 03 | `03_Part_B_Fluff_Cakes_Stakeholder_Register_and_Plan.docx` | B | Stakeholder register, power/interest grid, engagement plan |
| 04 | `04_Part_C_Deliverable_WBS.docx` | C | Deliverable-based WBS, 8 work packages, dictionary |
| 05 | `05_Part_C_Schedule_and_Budget.xlsx` | C, F | Linked Gantt schedule, itemised budget, milestones |
| 06 | `06_Part_D_Risk_Comms_and_Quality.docx` | D | Risk register (R1–R7), communication and quality plans |
| 07 | `07_Part_E_Execution_Updates_and_Logs.docx` | E | Progress updates, issue log (ISS-01 to ISS-04), change control (CR-REAL-01) |
| 08 | `08_Part_F_Project_Closure_Package.docx` | F | Closure report, lessons learned, budget reconciliation |
| 09 | `09_Part_G_Defense_Prep_Guide.docx` | G | Defense questions, answers, evidence map |
| 10 | `10_SYE3104_Master_Practical_Report.docx` | A–G | Consolidated submission report |

`Fluff_Cakes_Project_Tracker.html` is an interactive single-page tracker for the same deliverables.

## Baseline figures

- **Critical path:** T01 → T02 → T03 → T05 → T07 → T08 → T10 → T11 → T12 = 14 days, zero float
- **Budget:** UGX 20,000 base cost + UGX 3,000 (15%) contingency = **UGX 23,000** authorised ceiling. Actual spend UGX 20,000; contingency released unspent
- **Milestones:** M1 academic scope approved (recorded 16 Nov, one day after the 15 Nov target, absorbed by the float ahead of T07) · M2 planning baseline v1.0 · M3 wireframes complete · M4 QA & peer UAT passed · M5 formal closure

## Scope amendment CR-REAL-01

On 21 November the sponsor asked for a way to receive order enquiries, which the approved scope of 16 November excluded. The request needed a serverless function and a datastore, so the hosting target changed from GitHub Pages to a free-tier host that serves functions. It was handled as a formal change request with a quantified impact on scope, schedule, cost (UGX 0) and risk, and approved on 22 November as a Phase-1 amendment with three conditions: a single `order_enquiries` table, no login and no payments, and enquiry records excluded from the submitted evidence pack. Charter Section 5 was amended in writing to match.

## Repository layout

```
├── 01–10 documents            # deliverable set
├── Fluff_Cakes_Project_Tracker.html
├── Evidence/                  # verification artefacts (approvals, QA, UAT, audits)
├── website/                   # the delivered website (Vite + React + serverless API routes)
└── uploads/                   # supporting reference material
```

## Website link - [Fluff Cakes](https://fluff-cakes-zz9u.arcada.app/#/)

## Website

```bash
cd website
npm install
npm run dev      # local development
npm run build    # production build
```

## Verification of the delivered build (4 December 2026)

Measured against the live build, not the source tree:

- 4 of 4 routes return HTTP 200; 10 internal paths checked, 0 broken
- Application shell 415,279 bytes; 15 referenced images totalling 2,842,159 bytes; largest single image 473,635 bytes; full-browse payload 3,257,438 bytes
- 0 console errors and 0 failed requests; no horizontal overflow at 360 px or 1280 px
- 3 of 3 peer testers returned written feedback, recorded as Tester-01 to Tester-03

Artefacts: `Evidence/04_Testing_and_Updates/2026-12-04_live_build_audit.txt`, `Evidence/04_Testing_and_Updates/2026-12-04_responsive_render_check.txt`, the eight viewport captures beside them, and `Evidence/06_Post_Submission_Review/2026-12-04_live_deployment_measurement.json`. The 14 November `predeploy_qa_link_check.txt` audited an earlier static prototype and is marked superseded.

## Open defects, reported rather than hidden

- **ISS-03 (Medium):** the full-browse payload is 3.11 MB against a 250 KB target, and 4 of the 15 images exceed the 250 KB per-image threshold. The compressed image set held in the source pack would bring the largest image to 120,440 bytes; the live build serves the uncompressed originals. Fix: deploy the compressed set, resize to a per-image budget, add route-level code splitting. Carried to the Phase-2 backlog.
- **ISS-04 (High, risk R7):** `GET /api/orders` returns stored customer enquiry records to any visitor without authentication. `POST` is also open; `PATCH`, `PUT` and `DELETE` return 405. Fix: make the read route admin-authenticated or remove it, delete the exposed rows in the datastore, redeploy and re-verify externally before sponsor handover.

Both need a redeploy with credentials that were no longer available on the review machine, so they are recorded as open rather than closed. No customer values appear anywhere in this repository or in the submitted evidence pack.

## Evidence

The WBS acceptance criteria require written artefacts, not just documents. `Evidence/` holds:

- `00_Evidence_Collection_Checklist.md` — the full inventory, with each item marked filed or outstanding
- `04_Testing_and_Updates/` — the superseded pre-deploy log, the live-build audit, the responsive render check, and eight viewport captures
- `06_Post_Submission_Review/` — the PII-safe measurement record

Still to be captured and filed before submission: the dated lecturer approval reply, the signed sponsor acceptance or a dated WhatsApp/email confirmation, the MoMo receipts for UGX 20,000, the Day 6 and Day 10 progress-update snapshots, and the peer UAT feedback export.
