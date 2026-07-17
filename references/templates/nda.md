# Confidentiality Templates — Indian Law

> Placeholder rules, the common placeholder glossary, and document anatomy are in `_conventions.md` — read it once per drafting session and apply it to every document produced from this file.

---

## Template: Mutual Non-Disclosure Agreement

**Purpose / When to use**: Use when both parties will exchange confidential information — typically exploratory business discussions, partnership or joint-venture talks, co-development conversations, or pre-diligence between a startup and a strategic counterparty. Choose the mutual form whenever disclosure genuinely flows both ways; if only one side is disclosing (e.g., a founder pitching a vendor, or a company sharing data with a contractor), use the One-Way NDA below instead — a mutual NDA imposes needless obligations on the disclosing side.

**Key statutes**:
- Indian Contract Act, 1872 — Sections 73–74 (damages for breach; liquidated damages must be a genuine pre-estimate, not a penalty)
- No standalone trade-secret statute in India — confidential information is protected through contract and equitable remedies (injunctions, breach of confidence)
- Section 72A of the Information Technology Act, 2000 — criminal liability for disclosure of personal information in breach of a lawful contract
- Digital Personal Data Protection Act, 2023 — applies where personal data is exchanged under the NDA

**Stamp duty & execution**: Nominal stamp paper — typically INR 20 (Rupees Twenty only) to INR 500 (Rupees Five Hundred only) depending on the state of execution; e-stamping is available in most states. No registration under the Registration Act, 1908. No witnesses required. E-signature (Aadhaar eSign / DSC) is valid under the Information Technology Act, 2000; plain image signatures are weaker evidence but not invalid.

**Drafting notes**:
- **Purpose clause should be narrow.** A broad Purpose ("any business discussions between the Parties") lets the counterparty use your information widely; tie it to the specific transaction or evaluation.
- **Survival period**: 2–3 years for ordinary business information (pricing, plans, financials that go stale); 5 years is the market standard default; indefinite survival only for trade secrets, and then only if "trade secret" is narrowly defined — an indefinite obligation over everything invites an enforceability challenge as unreasonable.
- **Marking requirements trade-off**: requiring every disclosure to be marked "Confidential" gives certainty but leaks protection for oral and unmarked disclosures; the "reasonably should be understood to be confidential" standard (used below) is broader but vaguer. For engineering-heavy exchanges, prefer the broad standard.
- **Return or destroy** must carve out automatic electronic backups and copies retained for legal or regulatory compliance (the carve-out is built into Clause 5 below) — otherwise the clause is impossible to comply with literally.
- **Residual-knowledge clause** (the `[OPTIONAL:]` in Clause 3) strongly favours the receiving side; include it only when your client is primarily the recipient, and resist it when your client is primarily the discloser.
- Do not add a liquidated damages figure unless it is a genuine pre-estimate of loss — under Section 74 of the Indian Contract Act, 1872, courts award only reasonable compensation not exceeding the stipulated sum. Injunctive relief (Clause 7) is the primary practical remedy.

---

# MUTUAL NON-DISCLOSURE AGREEMENT

This Mutual Non-Disclosure Agreement ("**Agreement**") is entered into on [EFFECTIVE_DATE] ("**Effective Date**")

**BETWEEN:**

1. **[PARTY_A_NAME]**, [PARTY_A_TYPE], bearing CIN [PARTY_A_CIN], having its registered office at [PARTY_A_ADDRESS] (hereinafter referred to as "**Party A**"), which expression shall, unless repugnant to the context or meaning thereof, be deemed to mean and include its successors and permitted assigns;

**AND**

2. **[PARTY_B_NAME]**, [PARTY_B_TYPE], bearing CIN [PARTY_B_CIN], having its registered office at [PARTY_B_ADDRESS] (hereinafter referred to as "**Party B**"), which expression shall, unless repugnant to the context or meaning thereof, be deemed to mean and include its successors and permitted assigns.

Party A and Party B are individually referred to as a "**Party**" and collectively as the "**Parties**".

**WHEREAS:**

A. The Parties wish to explore a potential business relationship concerning [PURPOSE_OF_DISCLOSURE] ("**Purpose**").

B. In connection with the Purpose, each Party may disclose to the other certain confidential and proprietary information.

C. The Parties wish to set forth the terms and conditions governing the disclosure and protection of such confidential information.

**NOW, THEREFORE**, in consideration of the mutual covenants herein and for other good and valuable consideration, the receipt and sufficiency of which are hereby acknowledged, the Parties agree as follows:

### 1. Definition of Confidential Information

"**Confidential Information**" means any and all non-public information disclosed by either Party (the "**Disclosing Party**") to the other Party (the "**Receiving Party**"), whether in written, oral, electronic, visual, or other form, that is designated as confidential or that reasonably should be understood to be confidential given the nature of the information and the circumstances of disclosure. Confidential Information includes, without limitation, business plans, financial data, technical data, product designs, client lists, pricing strategies, source code, algorithms, trade secrets, marketing strategies, and any other proprietary information.

### 2. Obligations of the Receiving Party

The Receiving Party shall: (a) maintain the Confidential Information in strict confidence using no less than the same degree of care it uses to protect its own confidential information, and in any event no less than reasonable care; (b) not disclose the Confidential Information to any third party except to its employees, directors, advisors, and contractors who have a need to know for the Purpose and are bound by confidentiality obligations no less restrictive than those contained in this Agreement; (c) not use the Confidential Information for any purpose other than the Purpose; and (d) be responsible for any breach of this Agreement by its employees, directors, advisors, or contractors.

Where the Confidential Information includes personal data, the Receiving Party shall process such personal data only for the Purpose and in compliance with the Digital Personal Data Protection Act, 2023 and the rules made thereunder, and shall implement reasonable security safeguards to prevent a breach of such personal data.

### 3. Exceptions

The obligations under Clause 2 shall not apply to information that: (a) is or becomes publicly available through no fault of the Receiving Party; (b) was lawfully in the Receiving Party's possession prior to disclosure, as evidenced by written records; (c) is lawfully received from a third party without restriction on disclosure and without breach of any obligation of confidentiality; (d) is independently developed by the Receiving Party without reference to or use of the Confidential Information, as evidenced by written records; or (e) is required to be disclosed by law, regulation, or order of a court or governmental authority, provided that the Receiving Party gives the Disclosing Party prompt prior written notice (to the extent legally permissible), discloses only the minimum necessary, and cooperates in seeking a protective order or other appropriate remedy.

[OPTIONAL: **Residual Knowledge.** Nothing in this Agreement shall restrict a Receiving Party from using the general knowledge, skills, and experience retained in the unaided memory of its personnel who have had access to the Confidential Information, provided such personnel have not intentionally memorised the Confidential Information for the purpose of retaining or using it. — Include only if the client is primarily the receiving side; this clause materially dilutes the discloser's protection.]

### 4. Term

This Agreement shall remain in effect for a period of [DURATION] from the Effective Date, unless terminated earlier by either Party upon [30] (thirty) days' written notice to the other Party. The obligations of confidentiality under this Agreement shall survive the termination or expiry of this Agreement for a period of [5] (five) years[, provided that obligations with respect to information constituting a trade secret shall survive for so long as such information remains a trade secret under applicable law].

### 5. Return or Destruction of Confidential Information

Upon termination or expiry of this Agreement, or upon the written request of the Disclosing Party, the Receiving Party shall promptly return or destroy all Confidential Information in its possession, including all copies, extracts, and summaries thereof, and shall certify such return or destruction in writing. Notwithstanding the foregoing, the Receiving Party may retain: (a) copies of Confidential Information stored in automatic electronic backup or archival systems in the ordinary course of business; and (b) copies required to be retained under applicable law or regulation; provided that any Confidential Information so retained shall remain subject to the confidentiality obligations of this Agreement for so long as it is retained.

### 6. No Grant of Rights

Nothing in this Agreement shall be construed as granting any rights, by licence or otherwise, in any Confidential Information, or in any patent, copyright, trademark, or other intellectual property right of the Disclosing Party. No warranty, express or implied, is given as to the accuracy or completeness of any Confidential Information. Nothing in this Agreement obliges either Party to disclose any information or to enter into any further agreement.

### 7. Remedies

The Parties acknowledge that any breach of this Agreement may cause irreparable harm to the Disclosing Party for which monetary damages may be an inadequate remedy. The Disclosing Party shall be entitled to seek injunctive or other equitable relief in addition to any other remedies available at law or in equity, including damages under Sections 73 and 74 of the Indian Contract Act, 1872.

### 8. Governing Law and Jurisdiction

This Agreement shall be governed by and construed in accordance with the laws of India. Any disputes arising out of or in connection with this Agreement shall be subject to the exclusive jurisdiction of the courts at [CITY], [STATE].

### 9. Entire Agreement

This Agreement constitutes the entire agreement between the Parties with respect to the subject matter hereof and supersedes all prior or contemporaneous oral or written agreements, negotiations, and understandings. No amendment shall be effective unless made in writing and signed by both Parties.

### 10. Stamp Duty

The stamp duty payable on this Agreement, if any, shall be borne equally by both Parties. Each Party shall ensure that its copy of this Agreement is duly stamped in accordance with the applicable stamp duty laws of the State in which it is executed.

**IN WITNESS WHEREOF**, the Parties have executed this Agreement as of the Effective Date.

| For [PARTY_A_NAME] | For [PARTY_B_NAME] |
|:---|:---|
| Name: _________________ | Name: _________________ |
| Designation: _________________ | Designation: _________________ |
| Signature: _________________ | Signature: _________________ |
| Date: _________________ | Date: _________________ |
| Place: _________________ | Place: _________________ |

---

## Template: One-Way Non-Disclosure Agreement

**Purpose / When to use**: Use when only one party discloses confidential information — a founder sharing a deck or product roadmap with a prospective vendor, a company giving a contractor access to source code or customer data, or an early conversation with a candidate hire. The one-way form places obligations solely on the recipient, so it is faster to negotiate and does not saddle the discloser with reciprocal duties. If the discussion is likely to become genuinely two-way (e.g., a partnership where both sides open their books), use the Mutual NDA above instead of stretching this form.

**Key statutes**:
- Indian Contract Act, 1872 — Sections 73–74 (damages for breach; liquidated damages capped at reasonable compensation)
- No standalone trade-secret statute in India — protection is through contract and equitable remedies (injunctions, breach of confidence)
- Section 72A of the Information Technology Act, 2000 — criminal liability for disclosure of personal information in breach of a lawful contract
- Digital Personal Data Protection Act, 2023 — applies where personal data is disclosed under the NDA

**Stamp duty & execution**: Nominal stamp paper — typically INR 20 (Rupees Twenty only) to INR 500 (Rupees Five Hundred only) depending on the state of execution; e-stamping available in most states. No registration required under the Registration Act, 1908. No witnesses required. E-signature (Aadhaar eSign / DSC) is valid under the Information Technology Act, 2000.

**Drafting notes**:
- This template is drafted discloser-favourably (the usual posture — the party proposing a one-way NDA is the discloser). If acting for the recipient, push for: a marking requirement, a shorter survival period, and the residual-knowledge carve-out.
- **Purpose clause should be narrow** — name the specific evaluation or engagement, not "any discussions between the Parties".
- **Survival period**: 2–3 years for commercially perishable information; [5] years standard; indefinite only for narrowly defined trade secrets.
- The recipient is often an individual (consultant, candidate) — use PAN in place of CIN and residential address in place of registered office, and adjust `[RECEIVING_PARTY_TYPE]` accordingly.
- Stamp duty is placed on the Receiving Party by default here; this is negotiable — the discloser bearing it is equally common and removes a friction point for small counterparties.
- Consider adding a no-solicitation or standstill clause only if the facts demand it; do not bloat a simple NDA into a relationship agreement.

---

# NON-DISCLOSURE AGREEMENT

This Non-Disclosure Agreement ("**Agreement**") is entered into on [EFFECTIVE_DATE] ("**Effective Date**")

**BETWEEN:**

1. **[DISCLOSING_PARTY_NAME]**, [DISCLOSING_PARTY_TYPE], bearing CIN [DISCLOSING_PARTY_CIN], having its registered office at [DISCLOSING_PARTY_ADDRESS] (hereinafter referred to as the "**Disclosing Party**"), which expression shall, unless repugnant to the context or meaning thereof, be deemed to mean and include its successors and permitted assigns;

**AND**

2. **[RECEIVING_PARTY_NAME]**, [RECEIVING_PARTY_TYPE], bearing CIN/PAN [RECEIVING_PARTY_CIN_OR_PAN], having its registered office / address at [RECEIVING_PARTY_ADDRESS] (hereinafter referred to as the "**Receiving Party**"), which expression shall, unless repugnant to the context or meaning thereof, be deemed to mean and include its successors and permitted assigns.

The Disclosing Party and the Receiving Party are individually referred to as a "**Party**" and collectively as the "**Parties**".

**WHEREAS:**

A. The Disclosing Party possesses certain confidential and proprietary information relating to [SUBJECT_MATTER].

B. The Disclosing Party wishes to disclose such information to the Receiving Party for the limited purpose of [SPECIFIC_PURPOSE] ("**Purpose**"), subject to the terms and conditions set forth herein.

**NOW, THEREFORE**, in consideration of the mutual covenants herein and for other good and valuable consideration, the receipt and sufficiency of which are hereby acknowledged, the Parties agree as follows:

### 1. Definition of Confidential Information

"**Confidential Information**" means any and all non-public information disclosed by the Disclosing Party to the Receiving Party, whether in written, oral, electronic, visual, or other form, that is designated as confidential or that reasonably should be understood to be confidential given the nature of the information and the circumstances of disclosure. Confidential Information includes, without limitation, business plans, financial data, technical data, product designs, client lists, pricing strategies, source code, algorithms, trade secrets, marketing strategies, and any other proprietary information of the Disclosing Party.

### 2. Obligations of the Receiving Party

The Receiving Party shall: (a) maintain the Confidential Information in strict confidence using no less than the same degree of care it uses to protect its own confidential information, and in any event no less than reasonable care; (b) not disclose the Confidential Information to any third party except to its employees, directors, advisors, and contractors who have a need to know for the Purpose and are bound by confidentiality obligations no less restrictive than those contained in this Agreement; (c) not use the Confidential Information for any purpose other than the Purpose; and (d) be responsible for any breach of this Agreement by its employees, directors, advisors, or contractors.

Where the Confidential Information includes personal data, the Receiving Party shall process such personal data only for the Purpose and in compliance with the Digital Personal Data Protection Act, 2023 and the rules made thereunder, and shall implement reasonable security safeguards to prevent a breach of such personal data.

### 3. Exceptions

The obligations under Clause 2 shall not apply to information that: (a) is or becomes publicly available through no fault of the Receiving Party; (b) was lawfully in the Receiving Party's possession prior to disclosure by the Disclosing Party, as evidenced by written records; (c) is lawfully received from a third party without restriction on disclosure and without breach of any obligation of confidentiality owed to the Disclosing Party; (d) is independently developed by the Receiving Party without reference to or use of the Confidential Information, as evidenced by written records; or (e) is required to be disclosed by law, regulation, or order of a court or governmental authority, provided that the Receiving Party gives the Disclosing Party prompt prior written notice (to the extent legally permissible), discloses only the minimum necessary, and cooperates in seeking a protective order or other appropriate remedy.

### 4. Term

This Agreement shall remain in effect for a period of [DURATION] from the Effective Date, unless terminated earlier by the Disclosing Party upon [30] (thirty) days' written notice to the Receiving Party. The obligations of confidentiality under this Agreement shall survive the termination or expiry of this Agreement for a period of [5] (five) years[, provided that obligations with respect to information constituting a trade secret shall survive for so long as such information remains a trade secret under applicable law].

### 5. Return or Destruction of Confidential Information

Upon termination or expiry of this Agreement, or upon the written request of the Disclosing Party, the Receiving Party shall promptly return or destroy all Confidential Information in its possession, including all copies, extracts, and summaries thereof, and shall certify such return or destruction in writing. Notwithstanding the foregoing, the Receiving Party may retain: (a) copies of Confidential Information stored in automatic electronic backup or archival systems in the ordinary course of business; and (b) copies required to be retained under applicable law or regulation; provided that any Confidential Information so retained shall remain subject to the confidentiality obligations of this Agreement for so long as it is retained.

### 6. No Grant of Rights

Nothing in this Agreement shall be construed as granting to the Receiving Party any rights, by licence or otherwise, in any Confidential Information, or in any patent, copyright, trademark, or other intellectual property right of the Disclosing Party. No warranty, express or implied, is given as to the accuracy or completeness of any Confidential Information. Nothing in this Agreement obliges the Disclosing Party to disclose any information or either Party to enter into any further agreement.

### 7. Remedies

The Receiving Party acknowledges that any breach of this Agreement may cause irreparable harm to the Disclosing Party for which monetary damages may be an inadequate remedy. The Disclosing Party shall be entitled to seek injunctive or other equitable relief in addition to any other remedies available at law or in equity, including damages under Sections 73 and 74 of the Indian Contract Act, 1872.

### 8. Governing Law and Jurisdiction

This Agreement shall be governed by and construed in accordance with the laws of India. Any disputes arising out of or in connection with this Agreement shall be subject to the exclusive jurisdiction of the courts at [CITY], [STATE].

### 9. Entire Agreement

This Agreement constitutes the entire agreement between the Parties with respect to the subject matter hereof and supersedes all prior or contemporaneous oral or written agreements, negotiations, and understandings. No amendment shall be effective unless made in writing and signed by both Parties.

### 10. Stamp Duty

The stamp duty payable on this Agreement, if any, shall be borne by the Receiving Party, which shall ensure that this Agreement is duly stamped in accordance with the applicable stamp duty laws of the State in which it is executed.

**IN WITNESS WHEREOF**, the Parties have executed this Agreement as of the Effective Date.

| For [DISCLOSING_PARTY_NAME] | For [RECEIVING_PARTY_NAME] |
|:---|:---|
| Name: _________________ | Name: _________________ |
| Designation: _________________ | Designation: _________________ |
| Signature: _________________ | Signature: _________________ |
| Date: _________________ | Date: _________________ |
| Place: _________________ | Place: _________________ |
