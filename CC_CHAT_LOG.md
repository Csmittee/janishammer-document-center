# CC_CHAT_LOG.md — janishammer-document-center
> Version 1.7 — 2026-12-01
> Changes: CC_PROMPT_wh_v0.13_cascade_v1.0 entry added
> Previous: Version 1.6 — 2026-11-24 (CC_PROMPT_docs_privacy_leads_v1.0 entry added). Earlier: Version 1.5 — 2026-11-10 (per-business view entry added). Older chain: Versions 1.0–1.4, 2026-11-03 to 2026-11-10 (entries below)

---
## 2026-12-01 — CC_PROMPT_wh_v0.13_cascade_v1.0 (White House v0.13 cascade; site PR janishammer-document-center#7, central PR janishammer-central#83)
**Did:** 3 paths: CLAUDE.md (Standard line v0.13, new; nothing else changed), this log, docs/archive/CC_CHAT_LOG_ARCHIVE_2026.md (NEW: oldest entries moved verbatim, log was over 12,288 bytes; 3 live entries kept; not in the order's list, forced by the size cap, CC_SKILL Section 6 step 9). No page, style, script, picture, generator, workflow, `_redirects`, `_headers` or function touched.
**Updated:** NONE (no rule file in this repo). **New files:** docs/archive/CC_CHAT_LOG_ARCHIVE_2026.md.
**Pending Chat verify:** H1 merged diff = the listed paths only; H2 Cloudflare Pages deploy of the merge (branch control UNVERIFIED here; if a main deploy fails while its branch preview passed, the owner sets Preview branch = None and retries).
**Flags:** documents only, injector untouched, no WORKER CHANGE; NOT VERIFIED LIVE (Cloudflare deploy of this PR).
**Previous PR QA:** janishammer-central#68 PASS (closed by CC from ticks 2026-12-01); bicu-website#5 PASS (owner in chat). **Owner QA:** n/a — covered by janishammer-central#83 (documents only, NO STEPS, no boxes).
---

## 2026-11-24 — CC_PROMPT_docs_privacy_leads_v1.0 (order 1 of 2; order 2 = I-Flex catalog download)
**Did:** privacy notice v1.1-draft (updated 2026-11-25): src/privacy-notice.md = Appendix A byte for byte (version lines, 2 bullets, 3 sentences EN; same in TH), documents.json (`privacy-notice` version and updated only), privacy-notice.html and pdf/privacy-notice.pdf rebuilt with `build_docs.py --only privacy-notice`. v1.0-draft archived first in archive/privacy-notice/v1.0-draft-2026-11-03/ (cmp-identical to the old files). Rental retention placeholder untouched.
**Updated:** NONE (no rule). **New files:** the 2 archive files.
**Pending Chat verify:** H1 diff of src/privacy-notice.md and documents.json against Appendix A after the merge. Owner QA steps 1–4.
**Flags:** 10 paths (2 new). Other five pages + index.html sha256 identical; other five PDFs identical (raw and extracted text). Raw-source scan 0 matches. The order is dated 2026-11-25 (document text uses that date as ordered); file versions here use the session date 2026-11-24. NOT VERIFIED LIVE.
**Previous PR QA:** janishammer-document-center#4 PASS and #5 PASS (closed by CC from ticks; no QA-FAIL comments). **Owner QA:** this PR PENDING (steps 1–4)
---
## 2026-11-10 — Per-business view (owner request in session chat, follow-up to CC_SESSION_docs_themes_v1)
**Did:** assets/list.js (`/?b=<business id>` shows only that business, with its own banner and issuer; unknown id shows a short message; `/` unchanged), tools/build_docs.py (the two "← All documents" links go to the document's own business view), the six read pages rebuilt with `--no-pdf` (diff = exactly 12 link lines, 2 per page; no PDF, src or document text changed), CLAUDE.md (new constraint), PROJECT_STATE, this log. 7 changed files in addition to the state files.
**Why:** owner asked 2026-11-10: the LINE menu opens the root list, which also shows the SayCheer cookie notice; each site or service must see only its own documents. Hiding is not protection (`"on": false` and exact addresses stay public); this is about what each audience is shown.
**Updated:** NONE here (rule text is in janishammer-central, WF-12 clause 7). **New files:** none.
**Pending Chat verify:** owner QA steps 1–4 on the PR. NOT VERIFIED LIVE.
**Flags:** requesters (LINE menu, others) must switch their link to `/?b=<business id>` once; `/` keeps working until then. A stale cached list.js would still show the full list (hard refresh). 404.html still links to `/` (unknown address, business unknown).
**Previous PR QA:** janishammer-document-center#4 PENDING (owner QA steps 1–5). **Owner QA:** this PR PENDING (steps 1–4)
---
