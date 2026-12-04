# Dated Supporting Evidence Collection Checklist (SYE3104 Practical Exam)

Save all dated screenshots, exported logs, receipts, and sign-offs inside the numbered folders below so your final submission matches **Archive Index (Part f)** and **Examination Instruction 5**.

> **Confidentiality Rule:** Redact or omit private phone numbers, student IDs, and personal email addresses before submitting.
>
> **Live deliverable:** <https://fluff-cakes-zz9u.arcada.app/> - 4 hash routes (`/#/`, `/#/about`, `/#/menu`, `/#/order`), React 19 + TypeScript single-page application with two serverless API routes (`/api/content`, `/api/orders`).

**Status key:** `[x]` artefact is filed in this pack · `[ ]` artefact is still outstanding and must be captured before submission.

---

## `01_Initiation/` (Days 1–2)
- [ ] `2026-11-14_Lecturer_Approval_Request.png` — Screenshot of the scope pitch sent to the lecturer on 14 Nov. The request text is already transcribed in `01_Lecturer_Approval_Message.docx`.
- [ ] `2026-11-16_Lecturer_Scope_Approval_Reply.png` — Screenshot of the lecturer's dated approval reply (received 16 Nov, one day after the Day 2 target of 15 Nov).
- [ ] `2026-11-16_Signed_Project_Charter.pdf` — Signed copy of `Fluff_Cakes_Project_Charter.docx` (signature and acceptance cells are still blank).

## `02_Planning/` (Days 2–4)
- [ ] `2026-11-17_Schedule_and_Budget_Baseline_v1.xlsx` — Locked baseline copy of `Schedule_and_Budget.xlsx`.
- [ ] `2026-11-17_WBS_Stakeholder_Risk_Baseline.pdf` — Copies/exports of Parts (b), (c) WBS, and (d).

## `03_Design_and_Build/` (Days 3–10)
- [ ] `2026-11-18_Sponsor_Content_Confirmation.png` — Screenshot of Sponsor sending/approving text & assets.
- [ ] `2026-11-19_Wireframe_Sketches.jpg` — Photo/scan of low-fidelity mobile & desktop wireframes.
- [ ] `2026-11-22_Git_Commit_History.png` — Screenshot of `git log --stat` showing the dated build commits (471d1e95, 05025b96, 70d9a2f3, all 22 Nov 2026). A capture of the repository is already filed as `Photo of github repo with the webpages.png` at the root of this folder.

## `04_Testing_and_Updates/` (Days 6, 10–12, plus post-submission review)
- [x] `predeploy_qa_link_check.txt` — Automated sandbox verification log, 14 Nov 2026. **Superseded:** it audited an earlier 4-file static prototype (66,836 bytes), not the delivered site. Retained for history only; a SUPERSEDED header now points to the live audit.
- [x] `2026-12-04_live_build_audit.txt` — Live HTTP audit of the delivered build: 4 of 4 routes HTTP 200, application shell 415,279 bytes (405.5 KB), 15 referenced images totalling 2,842,159 bytes (2.71 MB), largest single image 473,635 bytes (462.5 KB), full-browse payload 3,257,438 bytes (3.11 MB), 10 internal links checked with 0 broken.
- [x] `2026-12-04_responsive_render_check.txt` — Browser render check at 360 px and 1280 px: 0 console errors, 0 failed requests, no horizontal overflow on any route, all images resolved after full-page scroll.
- [x] `2026-12-04_mobile360_home.png`, `_about.png`, `_menu.png`, `_order.png` — Mobile viewport captures of the four delivered routes.
- [x] `2026-12-04_desktop1280_home.png`, `_about.png`, `_menu.png`, `_order.png` — Desktop viewport captures of the four delivered routes.
- [ ] `2026-11-19_Progress_Update_1.pdf` — Dated Day 6 baseline comparison snapshot (baseline-v-actual content is already in Part (e), Table 2).
- [ ] `2026-11-23_Progress_Update_2.pdf` — Dated Day 10 baseline comparison snapshot (baseline-v-actual content is already in Part (e), Table 3).
- [ ] `2026-11-25_Peer_UAT_Feedback_Log.pdf` — Export of 3 anonymised peer tester responses (Tester-01 to Tester-03). The written feedback is already transcribed in Part (e) Table 6 and in the Charter UAT table; the numeric 1–5 scale was not captured and is not claimed.
- [ ] `2026-11-25_Mobile_Data_Receipts_MoMo.png` — Redacted MoMo/bundle confirmations supporting the UGX 20,000 actual spend.

## `05_Deployment_and_Handover/` (Days 13–14)
- [ ] `2026-11-26_Live_Site_Screenshot.png` — Screenshot of the public `https://fluff-cakes-zz9u.arcada.app/` URL working externally. Route captures already filed under `04_Testing_and_Updates/` are dated 4 Dec 2026 and are labelled as post-submission.
- [ ] `2026-11-27_Sponsor_Acceptance_Signoff.png` — Signed acceptance sheet or dated Sponsor WhatsApp/email confirmation. **Held by the PM, to be filed tonight.** The Charter sign-off cells and the Closure Package signature cell already point at this filename.
- [ ] `2026-11-27_Sponsor_Handover_Guide.pdf` — The 1-page sponsor handover guide referenced in the Charter and the Closure Package.

## `06_Post_Submission_Review/` (verification performed after submission)
- [x] `2026-12-04_live_deployment_measurement.json` — PII-safe measurement record of the live deployment (sizes, route statuses, link check, API field names and row counts only; no customer values are reproduced).

## Evidence root — site and tracker captures
- [x] `photo of Home page.png`, `photo of About webpage.png`, `Photo of Cake Menu webpage.png` — Route captures of the delivered site, taken 1–2 Dec 2026 (post-window).
- [x] `photo of trello.png` — Trello tracker export showing the Done list, dated due dates (M1 lecturer approval 15 Nov, execution updates 24 Nov, risk/comms 24 Nov, master report 27 Nov, defence guide 27 Nov, closure package 28 Nov) and the empty "Part G" list.
- [x] `Photo of github repo with the webpages.png` — Repository state: public repo, 3 commits, 1 branch, 0 tags.

---

## Open items that must be closed before the Friday 11:59 PM deadline

1. **Lecturer approval screenshot** (`2026-11-16_Lecturer_Scope_Approval_Reply.png`) — the date is documented, the image is not filed.
2. **Sponsor acceptance** (`2026-11-27_Sponsor_Acceptance_Signoff.png`) — held by the PM, to be filed tonight. The Charter and Closure Package already reference it.
3. **MoMo receipts** (`2026-11-25_Mobile_Data_Receipts_MoMo.png`) — the actual spend of UGX 20,000 is recorded, but the receipts are not filed.
4. **ISS-03 (open)** — full-browse payload 3,257,438 bytes (3.11 MB) against the 250 KB target, and 4 of 15 images above the 250 KB per-image threshold. Fixing it needs a redeploy, and no deployment credential was available on the review machine. The compressed image set in the submission ZIP would bring the largest image to 120,440 bytes; copying it over `website/public/images` and redeploying closes it.
5. **ISS-04 (open)** — `GET /api/orders` returns stored customer enquiry records to any visitor without authentication. This is a release blocker before sponsor handover; it needs a service-role credential and a redeploy.
