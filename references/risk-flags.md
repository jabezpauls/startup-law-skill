# Risk Flags — Contract Review Patterns

When reviewing any contract, scan for these 10 red-flag patterns. For each flag found, report: the clause reference, the specific problematic language, why it is dangerous, and the recommended fix.

---

## 1. Unlimited / Uncapped Liability

**Look for**: Absence of any aggregate liability cap, or language such as "shall be liable for all damages" without any ceiling.

**Why dangerous**: Indian courts generally enforce liability caps as agreed between commercial parties. Without a cap, a single breach could expose the company to claims exceeding the entire contract value. Under Section 73 of the Indian Contract Act, 1872, damages must flow naturally from the breach, but absent a contractual cap, the claiming party will argue for maximum recovery.

**Recommended fix**: Add an aggregate liability cap tied to fees paid/payable:
> "The total aggregate liability of either Party under this Agreement shall not exceed the total fees paid or payable by the Client in the [6/12] months preceding the event giving rise to the claim."

Also exclude indirect, consequential, and punitive damages explicitly.

---

## 2. Broad Indemnity Without Cap or Carve-Outs

**Look for**: "Party A shall indemnify and hold harmless Party B against any and all claims, losses, damages, liabilities, costs, and expenses" — without monetary cap, without limiting to third-party claims, or without carve-outs for the indemnified party's own negligence.

**Why dangerous**: An uncapped, broad indemnity can be triggered for any claim regardless of fault, effectively making one party an insurer for the other. This is particularly risky when combined with unlimited liability.

**Recommended fix**:
- Cap indemnity at the same level as the liability cap
- Limit to third-party claims arising from the indemnifying party's breach
- Exclude claims arising from the indemnified party's negligence or wilful misconduct
- Add a duty to mitigate and a requirement for prompt notice

---

## 3. Unrestricted IP Assignment

**Look for**: "All intellectual property created by the Contractor/Employee/Vendor shall vest in the Client/Company absolutely, irrevocably, and in perpetuity, worldwide" — without carve-outs for pre-existing IP, background technology, or general skills/knowledge.

**Why dangerous**: Under Indian law, "work for hire" has limited statutory recognition (Section 17 of the Copyright Act, 1957 covers only employer-employee relationships, not contractors). A blanket assignment without carve-outs can inadvertently transfer the vendor's pre-existing tools, frameworks, and methodologies, crippling their ability to serve other clients.

**Recommended fix**:
- Carve out pre-existing IP and background technology (with a licence back to the client for use within the deliverables)
- Limit assignment to deliverables specifically created under the agreement
- Include a schedule listing pre-existing IP
- For contractors, use an explicit assignment clause rather than relying on "work for hire"

---

## 4. Overbroad Non-Compete

**Look for**: Post-termination non-compete clauses, especially those exceeding 1 year, covering geographies beyond India, or restricting the party from working in their entire field/industry.

**Why dangerous**: Section 27 of the Indian Contract Act, 1872 renders agreements in restraint of trade **void**, with the sole exception of sale of goodwill. Indian courts have consistently struck down post-employment/post-engagement non-compete clauses. Even during the term of the contract, non-competes must be reasonable in scope, geography, and duration.

**Recommended fix**:
- Remove post-termination non-compete entirely, or limit to a non-solicitation clause instead
- If during-term non-compete is needed, keep it narrow: specific competing products/services, limited geography (India), limited duration (term of agreement only)
- Use garden leave clauses as an alternative (pay during the restricted period)
- Non-solicitation of employees and clients for 12 months post-termination is generally enforceable

---

## 5. Auto-Renewal Without Exit / Notice Window

**Look for**: "This Agreement shall automatically renew for successive [1-year] periods unless terminated" — without specifying a notice window for non-renewal, or with an unreasonably short notice period (e.g., 7 days).

**Why dangerous**: Parties can get locked into unfavourable terms indefinitely. Without a reasonable notice window, one party may miss the cancellation deadline and be bound for another full term.

**Recommended fix**:
- Add a minimum 30-day (preferably 60-90 day) written notice requirement before the renewal date
- Cap the number of automatic renewals (e.g., maximum 2 renewals)
- Allow termination for convenience with 30-day notice regardless of renewal status
- Clearly state the renewal date and notice deadline

---

## 6. Unilateral Amendment Rights

**Look for**: "The Company reserves the right to amend the terms of this Agreement at any time" or "by posting updated terms on its website."

**Why dangerous**: Under the Indian Contract Act, 1872, a valid contract requires mutual consent (Sections 13-14). Unilateral amendment clauses undermine free consent and may be struck down as unconscionable. They create uncertainty about the actual terms governing the relationship.

**Recommended fix**:
- Require mutual written consent for all amendments
- If some flexibility is needed (e.g., SaaS terms), require reasonable advance notice (30 days), right to terminate without penalty if terms are materially changed, and deem continued use after notice period as acceptance

---

## 7. Foreign Governing Law for Indian-Indian Parties

**Look for**: Two Indian-incorporated parties agreeing to be governed by the laws of Singapore, Delaware, England, or any non-Indian jurisdiction.

**Why dangerous**: Enforcement of foreign judgments in India is complex. Only judgments from "reciprocating territories" (Section 44A, CPC) are directly enforceable. Litigating in a foreign jurisdiction is expensive and impractical for most Indian startups. Indian courts may also refuse to enforce terms that violate Indian public policy (Section 28, Indian Contract Act).

**Recommended fix**:
- Use "Laws of India" as governing law
- If the counterparty insists on foreign law, negotiate for Indian-seated arbitration (enforceable under the Arbitration and Conciliation Act, 1996)
- For contracts with a foreign parent/subsidiary, consider a compromise: Indian governing law with Singapore-seated arbitration (SIAC)

---

## 8. Missing Stamp Duty Compliance

**Look for**: Agreement has no mention of stamp duty, or was executed on plain paper without e-stamping, or stamp duty allocation between parties is not specified.

**Why dangerous**: Under Section 35 of the Indian Stamp Act, 1899, an unstamped or insufficiently stamped instrument is **inadmissible as evidence** in any court or before any authority. This means the entire agreement becomes unenforceable if challenged. Stamp duty is a state subject — rates vary by state and agreement type.

**Recommended fix**:
- Add a stamp duty clause specifying which party bears the cost
- Ensure the agreement is executed on e-stamp paper of appropriate value for the state of execution
- For agreements executed in multiple states, stamp as per the state with the higher rate
- If stamping was missed, it can be rectified by paying the deficit plus penalty to the Collector (Section 35, proviso)

---

## 9. Perpetual Confidentiality Obligations

**Look for**: "The obligations of confidentiality shall survive in perpetuity" or absence of any time limit on confidentiality.

**Why dangerous**: Perpetual obligations are impractical to enforce and create indefinite risk. While trade secrets may warrant longer protection, general business information does not. Indian courts assess reasonableness of duration.

**Recommended fix**:
- Set a definite survival period: 3-5 years post-termination for general confidential information
- Carve out trade secrets for longer/indefinite protection (but define "trade secrets" narrowly)
- Include a clause that confidentiality obligations end when information becomes public through no fault of the receiving party

---

## 10. Penalty Clauses Disguised as Liquidated Damages

**Look for**: Pre-determined damages that are disproportionate to the likely actual loss. For example: "For each day of delay, the Vendor shall pay INR 1,00,000" on a contract worth INR 5,00,000 total, or flat "penalty" amounts that bear no relationship to actual harm.

**Why dangerous**: Section 74 of the Indian Contract Act, 1872 provides that where a contract specifies a sum as "penalty" or "liquidated damages," the party complaining of breach is entitled only to "reasonable compensation" not exceeding the stipulated amount. Indian courts (ONGC v. Saw Pipes, 2003) have held that the stipulated amount is the upper ceiling, but the court will assess whether it represents a genuine pre-estimate of loss. Excessive amounts will be reduced.

**Recommended fix**:
- Ensure pre-determined damages represent a genuine pre-estimate of likely loss
- Use the term "liquidated damages" rather than "penalty"
- Tie the amount to measurable harm (e.g., percentage of delayed deliverable's value per week, capped at a reasonable total)
- Add a clause: "The Parties agree that the liquidated damages specified herein represent a genuine pre-estimate of the loss likely to be suffered and are not by way of penalty"

---

## Quick-Reference Checklist

When reviewing any contract, verify the following are present and reasonable:

- [ ] Liability is capped (aggregate and per-incident)
- [ ] Indirect/consequential damages are excluded
- [ ] Indemnity is mutual, capped, and limited to third-party claims
- [ ] IP assignment is limited to deliverables, with pre-existing IP carved out
- [ ] Non-compete (if any) is limited to during-term only
- [ ] Non-solicitation is reasonable (12 months, employees + clients)
- [ ] Termination for convenience exists with reasonable notice (30+ days)
- [ ] Auto-renewal has a clear notice window (30-90 days)
- [ ] Governing law is India; jurisdiction is a specific Indian city
- [ ] Dispute resolution clause exists (arbitration or courts)
- [ ] Stamp duty clause is present
- [ ] Confidentiality has a defined survival period (3-5 years)
- [ ] Data protection/privacy clause exists (if personal data is involved)
- [ ] Force majeure clause is present
- [ ] Payment terms are clear with defined timelines
