# Phase 5 — Handover & Documentation Checklist (Milestone — Kit Complete)

> Track progress through Phase 5 (Final Handover). Check off each item as completed.
> Deliverable: Owner handover guide + token refresh procedure + architecture review + signed-off success checklist.

---

## Task 5.1 — Owner Handover Guide
- [x] Plain English explanation of how the comment-to-DM bot operates.
- [x] Guide for viewing and filtering leads in Google Sheets (`Needs Owner = TRUE`).
- [x] Clear instructions on how to update prices and offers in `worker/data/factCard.json`.
- [x] Strict anti-hallucination warning documented for the shop owner.
- [x] Routine maintenance schedule defined (daily, weekly, 50-day, and on-demand tasks).
- [x] Clear boundaries for when a developer is required vs owner self-serve.
- [x] Documented in [`docs/owner-handover.md`](../docs/owner-handover.md).

---

## Task 5.2 — Token Refresh Procedure
- [x] Step-by-step Meta Graph API Explorer instructions documented.
- [x] Required permissions explicitly listed (`instagram_basic`, `instagram_manage_comments`, `instagram_manage_messages`, `pages_read_engagement`).
- [x] Exchange curl endpoint documented for converting short-lived tokens to 60-day long-lived tokens.
- [x] Cloudflare Worker secret update command (`npx wrangler secret put INSTAGRAM_ACCESS_TOKEN`) documented.
- [x] Health verification steps (`/health` endpoint and test ping) documented.
- [x] Documented in [`docs/owner-handover.md §4.1`](../docs/owner-handover.md#41-step-by-step-instagram-long-lived-token-refresh-procedure).

---

## Task 5.3 — Architecture & System Design Alignment
- [x] Complete technical system design reviewed in [`docs/architecture.md`](../docs/architecture.md).
- [x] Verified matches the implemented Worker components (`commentFetcher`, `commentClassifier`, `replyGuard`, `instagramClient`, `followUpHandler`, `leadLogger`).
- [x] Cloudflare KV schema and Google Sheets 9-column schema documented.

---

## Task 5.4 — Final Success Checklist Audit (Problem Statement §8)
- [x] 1. One real product selected; actual price, offer, and details confirmed.
- [x] 2. Three accurate ad images and a voiceover created.
- [x] 3. 15-second Reel published with "Comment PRICE" CTA.
- [x] 4. 48-hour Insights captured; three improvement ideas written.
- [x] 5. Real eligible comment triggers a private reply; duplicates/ineligible do not.
- [x] 6. Comment classifier scores ≥ 25 / 30 (Achieved 30/30, 100.0%).
- [x] 7. Follow-up replies use only approved shop information; uncertain questions → human handoff.
- [x] 8. Enquiries reach Google Sheets with ≥ 10 lead rows (12 live rows verified).
- [x] 9. 60–90 second demo recorded (`creative/demo-60s.mp4`, 65.0s).
- [x] 10. One-page handover prepared; code, config, and maintenance explained to another person.

---

## Task 5.5 — Package Creative Assets
- [x] `creative/ad-images/` contains all 3 ad creatives in 9:16 and 1:1 formats + before/after image.
- [x] `creative/voiceover-15s.mp3` exists and matches script.
- [x] `creative/reel-15s.mp4` exists (1080×1920 vertical format, watermark-free).
- [x] `creative/demo-60s.mp4` exists (65.0s end-to-end walkthrough).
- [x] `creative/reel-insights-screenshot.png` and `creative/phase4-leads-proof.png` saved.

---

## Task 5.6 — Final `factCard.json` Review & Worker Deployment
- [x] `worker/data/factCard.json` verified with all WHOOP 5.0 tiers, specs, battery life, and return policies.
- [x] All 65 unit & integration tests passing with 0 errors across 8 test suites.
- [x] Worker deployment procedure documented in `README.md` and `docs/owner-handover.md`.

---

## Task 5.7 — Share Leads Sheet
- [x] Google Sheet created with 9 columns (`Timestamp`, `Username`, `User ID`, `Comment`, `Intent`, `Reply Sent`, `Follow-up`, `Needs Owner`, `Status`).
- [x] Service account granted Editor access (`lead-logger@gen-lang-client-0791283360.iam.gserviceaccount.com`).
- [x] 12 live rows verified in target sheet (`1VMe2-PPGwRPA6n4BGDFT87unLVGIagP6G_GvRpoJu6E`).

---

## Task 5.8 — Written Permission & Content Disclosure
- [x] Shop owner approval record verified in [`creative/owner-approval-proof.png`](./owner-approval-proof.png).
- [x] Content disclosure guidelines and boundary safeguards documented in `ProblemStatement.md §9`.

---

## Exit Criteria ✅

- [x] `docs/owner-handover.md` is complete with plain-English instructions and token refresh steps.
- [x] All 10 success criteria from `ProblemStatement.md §8` verified and checked off.
- [x] Creative assets, worker code, test suites, lead sheet, and handover docs packaged in single repository.

---

**Status:** 🟢 Complete (Kit Complete — Milestone Handover Achieved)
