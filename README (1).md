# Groww MF FAQ Assistant

**Assignment:** LIP Challenge — Mutual Fund FAQs (Facts-Only Q&A)  
**Platform chosen:** Groww AMC  
**AMC:** Groww Asset Management Limited (Groww AMC)

---

## Scope

### AMC
Groww Asset Management Limited — SEBI-registered AMC, incorporated 2020, AUM ~₹10,000 Cr+ as of 2025.

### Schemes Covered (3)

| # | Scheme | Category | Sub-category |
|---|--------|----------|--------------|
| 1 | Groww Large Cap Fund (Direct Growth) | Equity | Large Cap |
| 2 | Groww ELSS Tax Saver Fund (Direct Growth) | Equity | ELSS |
| 3 | Groww Multicap Fund (Direct Growth) | Equity | Multi Cap |

---

## What It Does

A chat-style FAQ assistant that:

- Answers factual questions about the three Groww AMC schemes above
- Covers: expense ratio, exit load, minimum SIP, lock-in period, benchmark, riskometer, fund manager, AUM, tax statements, and capital gains statement downloads
- Shows **one source link** with every answer
- **Refuses** investment advice, return predictions, or portfolio recommendations with a polite message and educational link
- Provides a *"last updated from sources"* timestamp on every answer

---

## Setup

### Option A — Live (Deployed on Vercel)
🔗 **[https://project-b271l.vercel.app/](https://project-b271l.vercel.app/)**  
No installation required. Open in any browser.

### Option B — Standalone HTML
1. Copy the widget HTML/JS code from the artifact
2. Save as `index.html`
3. Open in any modern browser
4. No server or API keys required — all answers are from a local knowledge base

### Option C — Extend with Claude API (RAG mode)
To add more schemes or live data:

```
POST https://api.anthropic.com/v1/messages
model: claude-sonnet-4-20250514
system: "You are a facts-only MF FAQ assistant for Groww AMC. Answer only from the
         provided corpus. Include one source URL. Refuse advice."
user: [user question + retrieved chunk]
```

---

## Key Facts Answered (Knowledge Base)

| Topic | Large Cap | ELSS Tax Saver | Multicap |
|-------|-----------|----------------|----------|
| Expense ratio | 1.39% | 1.49% | ~0.51% |
| Exit load | 1% within 7 days | Nil (lock-in applies) | 1% within 1 year |
| Min SIP | ₹500 | ₹500 | ₹500 |
| Lock-in | None | 3 years (SEBI mandate) | None |
| Benchmark | Nifty 100 TRI | Nifty 500 TRI | Nifty 500 Multicap 50:25:25 TRI |
| Riskometer | Very High | Very High | Very High |

---

## Disclaimer Used in UI

> ⚠️ **Facts only. No investment advice.** This assistant provides factual scheme information sourced from official public pages. It does not recommend, compare, or suggest any investment action. Mutual fund investments are subject to market risk.

---

## Known Limits

1. **Static knowledge base** — Facts were captured in May 2026 from official Groww pages. Expense ratios, NAV, and AUM change frequently; always verify on the official scheme page before any action.
2. **Three schemes only** — The assistant does not cover other Groww AMC schemes or schemes from other fund houses.
3. **Direct plans only** — Data is sourced for Direct Growth plans. Regular plan figures differ.
4. **No PII accepted** — The assistant does not accept, store, or process PAN, Aadhaar, phone, email, or account numbers.
5. **No performance claims** — The assistant does not compute, compare, or display returns. It links to official factsheets if performance data is needed.
6. **No live data** — NAV, AUM, and TER are not fetched in real time. For live NAV, visit [groww.in](https://groww.in).
7. **Pattern-matching retrieval** — The prototype uses regex-based retrieval (not semantic search). Edge-case phrasings may fall through to a "not found" response.

---

## Sources

See [`sources.md`](./sources.md) for the full list of 20 public URLs used.

---

## Files in This Submission

```
groww-mf-faq/
├── README.md          ← This file
├── sources.md         ← 20 public source URLs
├── sample-qa.md       ← 10 sample Q&A pairs with answers + links
└── disclaimer.md      ← Disclaimer snippet
```

---

*Built as part of the NextLeap PM Fellowship — LIP Challenge.*
