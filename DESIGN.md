# Freelance Autopilot — DESIGN ledger

**Goal:** Automate discovery → qualification → tailoring → apply for freelance/contract AI work,
**without ever creating an account on a freelance marketplace.**

**Hard constraint (from user):** No account creation for freelance work.
→ Rules OUT: Upwork, Fiverr, Toptal, Contra, Braintrust, Mercor, Outlier, Mindrift, Wellfound, etc.
→ Rules IN: sources with public APIs/feeds + apply-channels that need no login (email, open ATS forms).

**Honest scope statement (no-simulation principle):** "Fully auto-apply and get hired" is NOT
achievable or safe. Anti-bot (CAPTCHA/file upload), ToS, and quality judgment require a human at
the outbound step. The automatable win is: **eliminate the search + qualification + tailoring grind,
and reduce "apply" to one-click approvals.** Everything up to the send is automated; the send is gated.

---

## 1. Sources (all VERIFIED live + no-auth, 2026-07-03)

| Source | Endpoint | Format | Apply channel | ToS note |
|---|---|---|---|---|
| RemoteOK | `remoteok.com/api?tag=artificial-intelligence` | JSON | link/company | link-back required |
| Remotive | `remotive.com/api/remote-jobs?search=machine+learning` | JSON | link/company | respectful use only |
| HN Who-is-hiring | `hn.algolia.com/api/v1/search?tags=comment,story_<ID>` | JSON | **email (direct)** | public, no auth |
| Greenhouse | `boards-api.greenhouse.io/v1/boards/{co}/jobs?content=true` | JSON | open form | public GET |
| Lever | `api.lever.co/v0/postings/{co}?mode=json` | JSON | open form | public GET, filterable |
| Ashby | `api.ashbyhq.com/posting-api/job-board/{co}?includeCompensation=true` | JSON | open form | public GET, has comp |
| WWR / NoDesk | HTML | scrape | link/company | secondary |

**HN Who-is-hiring is the anchor source** — it is the only high-volume, account-free, *apply-by-email*
freelance channel. Fully automatable end-to-end (draft → human approve → Gmail send).
ATS fan-out (Greenhouse/Lever/Ashby) is the anchor for real AI-engineering *contract* roles, but
submission is a form → semi-automated (draft packet, human submits).

Company list for ATS fan-out = curated seed of AI-native cos + auto-discovered board tokens
(from HN posts, job aggregators). Stored as data, not hardcoded (no-overfit principle).

---

## 2. Architecture — LangGraph pipeline (idempotent, resumable, cron-driven)

```
                    ┌─ ingest_remoteok ─┐
                    ├─ ingest_remotive ─┤
   [cron/flock] ──▶ ├─ ingest_hn_hiring ┼─▶ normalize ─▶ dedup(hash vs store)
                    ├─ ingest_ats_fanout┤        (parallel fan-out)
                    └─ ingest_wwr ──────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                                ▼
  classify_relevance (Qwen: score vs profile)     classify_apply_channel
        │  drop < threshold                         EMAIL | FORM | ACCOUNT_REQ(drop+log)
        ▼
   enrich (fetch full JD → requirements/comp/seniority)
        ▼
   rank (relevance × freshness × comp × apply-ease)
        ▼
   tailor  ── faithfulness gate (grounded in real resume; NO fabricated experience)
        │      produces: positioning bullets + cover email/message
        ▼
   route ─┬─ EMAIL → draft via Gmail MCP → APPROVAL QUEUE → (human ok) → send
          ├─ FORM  → application packet (field answers) + deep link → human submits
          └─ ACCOUNT_REQUIRED → excluded by constraint; counted in report (never silent)
        ▼
   persist (Mongo postings + application ledger; FalkorDB company/role graph)
        ▼
   report (daily digest: seen / relevant / drafted / awaiting-approval)
```

**The only manual steps:** (1) approve+send an email, (2) submit an ATS form. Nothing else.

## 3. Stack (reuses existing infra)
- **Orchestration:** LangGraph (langgraph-first imperative), resumable checkpointer.
- **Store:** Mongo (`freelance` db: postings, applications ledger) + FalkorDB graph (Company/Posting/Application/Contact nodes).
- **LLM:** local Qwen3-30B on 4090 for classify + tailor (GPU already provisioned). Claude only in interactive loop for review, not as a node.
- **Outbound:** Gmail MCP (`create_draft` → human approve → send). Sender identity honest.
- **Scheduling:** daily flock cron (existing pattern), fail-closed if source/LLM down.
- **Browser (Phase 4 only):** Playwright to *pre-fill* ATS forms as a draft; never auto-submit CAPTCHA.

## 4. Data model (canonical Posting)
`{id, source, company, company_board_token, title, description, url, apply_channel, apply_target(email|form_url), comp, tags, seniority, first_seen, content_hash, relevance_score, rank, state}`
state ∈ {new, relevant, drafted, awaiting_approval, applied, rejected_by_filter, account_required, error}

## 5. Guardrails (non-negotiable)
- **Faithfulness:** tailored materials grounded ONLY in the user's real resume/background; hard gate, downgrade-never-fabricate.
- **Anti-spam:** 1:1 personalized emails only, honest identity, per-day volume cap, no re-contact. Application emails are solicited (they said "email me") → CAN-SPAM-safe, but still capped + human-approved.
- **ToS:** attribution for RemoteOK/Remotive, identify User-Agent, rate-limit, respect robots. No account-gated scraping.
- **Idempotency:** dedup ledger prevents re-applying to the same posting ever.
- **No silent drops:** account-required + below-threshold counts always surfaced in the report.

## 6. Phasing (validate N>1 before advancing — build-the-machine principle)
- **P0 — Feed spine:** all source adapters → normalize → dedup → Mongo store (read-only). Prove ≥3 live sources.
- **P1 — Qualify:** relevance scoring + apply-channel classification + ranking. Validate against real profile.
- **P2 — Tailor:** cover/positioning generation + faithfulness gate.
- **P3 — Email loop:** Gmail draft → approval queue → send. HN Who-is-hiring end-to-end.
- **P4 — ATS packet:** form-answer packet + optional Playwright pre-fill (draft, not submit).
- **P5 — Ops:** cron + daily digest + graph enrichment + self-tuning thresholds.

## 7. Decisions — LOCKED 2026-07-03
- **D1 = EMAIL-ONLY.** Drop ATS-form + all account channels. Sources reduce to: HN Who-is-hiring
  (anchor) + any email-bearing listings surfaced by RemoteOK/Remotive. Whole pipeline becomes
  fully automatable end-to-end (no semi-manual form step). ATS fan-out deferred (not built).
- **D2 = AUTO-SEND, per-email approval.** Gmail MCP drafts → approval queue → one click sends.
- **D3 = SENIOR AI-ENG / ARCHITECTURE.** Relevance filter tuned to data-governance / LangGraph /
  RAG / AI-architecture contract work. Gig/training work excluded by the relevance classifier.

### Narrowed pipeline (email-only)
```
cron → ingest_hn_hiring + ingest_remoteok(email-extract) + ingest_remotive(email-extract)
     → normalize → dedup → classify_relevance(senior-AI-eng) → extract_contact_email
     → drop if no email → enrich JD → rank → tailor(faithfulness-gated)
     → Gmail draft → APPROVAL QUEUE → (1-click) send → persist ledger → daily digest
```
Postings with no extractable email are dropped-with-count (they'd require an account/form → out of scope).

### P0 scope (next build) — read-only feed spine
Adapters: HN July-2026 thread (`story_48747976`, roll monthly) + RemoteOK + Remotive
→ normalize → content-hash dedup → Mongo `freelance.postings`. Regex/LLM email extraction.
Deliverable: a queryable table of live senior-AI email-apply postings. No outbound yet.
Validate on ≥2 sources returning real rows before P1.
