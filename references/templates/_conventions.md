# Drafting Conventions — All Templates

Every template in this directory follows these conventions. Read this file once per drafting session; apply it to every document you produce.

## Placeholders

- Placeholders appear as `[SCREAMING_SNAKE_CASE]` in square brackets. **Every placeholder must be resolved before delivery** — either filled with the user's facts or, if genuinely unknown, left in the draft AND listed in the "Next Steps" section as an open item.
- Bracketed numbers like `[30]` or `[5]` are market-standard defaults. Keep them unless the user's facts suggest otherwise; they may be delivered as-is.
- Optional clauses are marked `[OPTIONAL: ...]` with a usage note. Include or delete deliberately — never deliver the `[OPTIONAL:]` marker itself.

## Common Placeholder Glossary

| Placeholder | Meaning |
|------------|---------|
| `[PARTY_A_NAME]` / `[PARTY_B_NAME]` | Legal name exactly as per Certificate of Incorporation / PAN |
| `[PARTY_A_TYPE]` | "a private limited company incorporated under the Companies Act, 2013" / "a limited liability partnership registered under the LLP Act, 2008" / "an individual" |
| `[PARTY_A_CIN]` | Corporate Identity Number (companies) / LLPIN (LLPs) / PAN (individuals) |
| `[PARTY_A_ADDRESS]` | Registered office (entities) / residential address (individuals) |
| `[EFFECTIVE_DATE]` | DD/MM/YYYY |
| `[CITY]`, `[STATE]` | Jurisdiction / arbitration seat / stamp-duty state |
| `[DURATION]` | Term (e.g., "12 (twelve) months") |
| `[FEES]` / amounts | INR with Indian grouping and words: "INR 5,00,000 (Rupees Five Lakh only)" |

## Document Anatomy (Indian Convention)

Every full-form agreement follows this order:

1. **Title** — centred, bold, ALL CAPS
2. **Commencement** — "This [X] Agreement ('**Agreement**') is entered into on [EFFECTIVE_DATE]..."
3. **Parties** — numbered; entity type, CIN, registered office; the defined short name in bold quotes; "which expression shall, unless repugnant to the context or meaning thereof, be deemed to mean and include its successors and permitted assigns"
4. **Recitals** — "WHEREAS..." lettered A, B, C; ending "NOW, THEREFORE, in consideration of the mutual covenants herein and for other good and valuable consideration, the receipt and sufficiency of which are hereby acknowledged, the Parties agree as follows:"
5. **Definitions and Interpretation** — for any agreement with 5+ defined terms; alphabetical; include an interpretation sub-clause (singular/plural, headings for convenience, "including" is non-exhaustive, references to statutes include amendments)
6. **Operative clauses** — hierarchical numbering 1, 1.1, 1.1.1; defined terms bold on first definition, capitalised thereafter
7. **Boilerplate** — Governing Law, Dispute Resolution, Notices, Assignment, Severability, Waiver, Entire Agreement, Amendment, Counterparts, Force Majeure (commercial agreements), Stamp Duty
8. **Schedules / Annexures** — detail lives here (scope, fees, vesting tables, cap tables), not in the body
9. **Testimonium + Signature block** — "IN WITNESS WHEREOF..."; table with Name / Designation / Signature / Date / Place per party; add two witness lines for deeds, employment documents, and any document to be notarised or registered

## Language Rules

- Indian English spellings (favour, licence (n.)/license (v.), practise (v.)/practice (n.))
- Money: figures + words, Indian numbering (lakh/crore), e.g. "INR 25,00,000 (Rupees Twenty-Five Lakh only)"
- Numbers with legal effect: figures + words — "30 (thirty) days"
- Obligations: "shall"; permissions: "may"; representations: present tense
- One defined term per concept — never use "Consultant" and "Contractor" interchangeably in the same document
- Cite statutes with section numbers: "Section 62(1)(b) of the Companies Act, 2013"

## Cross-References to the Clause Library

Where a template says `[Insert Clause N (Name) from clause-library.md]`, open `references/clause-library.md`, copy the clause text, adapt party names/defined terms to the document, and renumber. Never deliver a document containing the instruction itself.

## Execution Checklist (adapt per template's own notes)

Before the signature block is used, confirm in "Next Steps":
1. **Stamp duty** — state, rate, who pays, e-stamp process (see `references/jurisdiction-guide.md` §5)
2. **Signing authority** — board resolution / authorised signatory for companies
3. **Witnesses / notarisation** — where the template requires it
4. **Corporate approvals the document itself triggers** — e.g. special resolution + MGT-14 for ESOP; PAS-3 within 15 days of allotment; FC-GPR within 30 days for foreign investment
5. **E-signature validity** — Aadhaar eSign / DSC valid under Section 10A read with Section 5, IT Act 2000; plain image signatures are weaker evidence but not invalid
