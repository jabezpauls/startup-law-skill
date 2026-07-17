<p align="center">
  <h1 align="center">startup-law-skill</h1>
  <p align="center">
    <strong>Indian Startup & Corporate Law Co-Pilot for AI Agents</strong>
  </p>
  <p align="center">
    <a href="#install"><img src="https://img.shields.io/badge/Claude_Code-skill-blueviolet?style=flat-square" alt="Claude Code Skill"></a>
    <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="MIT License"></a>
    <a href="#coverage"><img src="https://img.shields.io/badge/Statutes-10+_Indian_Acts-orange?style=flat-square" alt="Statutes"></a>
    <a href="#whats-inside"><img src="https://img.shields.io/badge/Templates-18_documents-blue?style=flat-square" alt="Templates"></a>
    <a href="#whats-inside"><img src="https://img.shields.io/badge/Clauses-21_composable-teal?style=flat-square" alt="Clauses"></a>
  </p>
</p>

---

Draft contracts, review agreements, answer compliance questions, and navigate startup legal matters — all grounded in Indian statutes. Built for founders who can't afford a full-time legal team but still need to move fast and stay compliant.

> **1/ many AI tools that will help founders build and run a 20X company.**

## What It Does

- **Draft 18 document types** — NDAs (mutual/one-way), MSA, SOW, SLA, Freelancer, Vendor/Supplier, Offer Letter, Employment, Advisory, Internship, Founders' Agreement, IP Assignment Deed, ESOP Scheme + Grant Letter, Term Sheet, SAFE Note (India-adapted with CCPS), Convertible Note, SHA, SSA
- **Enforce a drafting quality gate** — placeholder resolution, defined-term consistency, Section 27 / Section 74 enforceability screen, execution and stamp-duty checklist on every draft
- **Review any contract** — 15 red-flag patterns with structured red/yellow/green analysis and paste-ready redlines
- **Answer Indian law questions** — Companies Act 2013, FEMA, DPDP Act 2023, Indian Contract Act, IP laws, GST, with section numbers cited
- **Startup-specific guidance** — DPIIT registration, 80-IAC exemption, ESOP mechanics (Rule 12), cap table, founder reverse-vesting, priced-round structuring (Term Sheet → SSA + SHA → AoA)

## What's Inside

```
startup-law-skill/
├── SKILL.md                              # Core instructions: workflows, quality gate, law Q&A domains
└── references/
    ├── templates/
    │   ├── _conventions.md               # Placeholder rules, document anatomy, execution checklist
    │   ├── nda.md                        # Mutual + one-way NDA
    │   ├── commercial-services.md        # MSA, SOW, SLA, Freelancer, Vendor/Supplier
    │   ├── employment.md                 # Offer Letter, Employment, Advisory, Internship
    │   ├── founders-and-equity.md        # Founders' Agreement, IP Assignment Deed, ESOP Scheme + Grant
    │   └── fundraising.md                # Term Sheet, SAFE (CCPS), Convertible Note, SHA, SSA
    ├── clause-library.md                 # 21 composable Indian law clauses + combination guide
    ├── compliance-calendar.md            # MCA/ROC/GST filing deadlines + penalties
    ├── risk-flags.md                     # 15 red-flag patterns for contract review
    └── jurisdiction-guide.md             # Courts, arbitration, stamp duty (5 states), FEMA
```

Every template ships with a header block — purpose, key statutes, stamp duty & execution requirements, and drafting notes flagging the known traps (Section 27 non-competes, FEMA put options, Rule 12 ESOP eligibility, MSMED 45-day payments, IP-deed conveyance duty).

## Install

**Claude Code:**
```bash
git clone https://github.com/fludigo/startup-law-skill ~/.claude/skills/startup-law-skill
```

**Other AI agents (Cursor, Windsurf, Cline, Aider, etc.):**
Copy the `SKILL.md` and `references/` folder into your project root or agent config directory. Point your agent's system prompt to read `SKILL.md` as context.

**Manual / Claude.ai / ChatGPT:**
Paste the contents of `SKILL.md` into your system prompt or project instructions. Attach reference files as needed.

## Usage Examples

```
> Draft a mutual NDA between my company and a client in Mumbai
> Review this clause: "The vendor assigns all IP irrevocably worldwide"
> What are the annual ROC filings for a Pvt Ltd company?
> Draft an ESOP grant letter for 1% equity with 4-year vesting
> We're raising a seed round — what documents do we need?
```

## Coverage

| Area | Statutes Referenced |
|------|-------------------|
| Corporate | Companies Act 2013, MCA Rules |
| Foreign Investment | FEMA 1999, FEMA 20(R) |
| Contracts | Indian Contract Act 1872 |
| Data Privacy | DPDP Act 2023, IT Act 2000 |
| IP | Copyright Act 1957, Trademarks Act 1999, Patents Act 1970 |
| Tax/Compliance | Income Tax Act, GST Act, Stamp Act 1899 |
| Dispute Resolution | Arbitration & Conciliation Act 1996 |

## Contributing

Found a clause that needs updating? A filing deadline that changed? PRs welcome. This is a living document — Indian law moves fast.

## Disclaimer

> AI-generated legal content. Always review with a qualified Indian advocate before execution.

## License

MIT

---

<p align="center">
  Trusted by the founders of <a href="https://fludigo.tech"><strong>Fludigo</strong></a>
</p>
