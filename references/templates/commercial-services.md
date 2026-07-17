# Commercial & Services Templates — Indian Law

All templates in this file follow the drafting conventions in `_conventions.md` — read that file once per session and apply it to every document produced from here.

---

## Template: Master Services Agreement (MSA)

**Purpose / When to use**
The framework contract for an ongoing service-provider–client relationship: it fixes the legal terms (IP, liability, confidentiality, payment mechanics, termination) once, while each project is scoped in a separate Statement of Work executed under it. Use the MSA + SOW pattern whenever more than one project or a long-running engagement is expected; for a genuine one-off engagement with an individual, prefer the Consultancy / Freelancer Agreement below. This template is drafted from the service provider's side ([COMPANY_NAME] is the provider) — flip perspective deliberately if the startup is the buyer (see the Vendor / Supplier Agreement below).

**Key statutes**
- Indian Contract Act, 1872 (formation, breach, damages)
- CGST Act, 2017 — Section 7 (supply) and Section 9 (levy); GST on IT/professional services at 18%
- Income Tax Act, 1961 — Section 194J: TDS on fees for professional services (10%) or fees for technical services (2%); Section 194C (1% payee is individual/HUF, 2% others) where the engagement is a works contract
- Digital Personal Data Protection Act, 2023 and Information Technology Act, 2000 (data clauses in Section 10)

**Stamp duty & execution**
Service agreements attract ad-valorem stamp duty in some states — see `references/jurisdiction-guide.md` §5 for the execution state's rate before printing. Signed by an authorised signatory of each company (director or person authorised by board resolution); no witnesses required; **no registration** under the Registration Act, 1908. E-stamp before or at signing; an unstamped agreement risks inadmissibility under Section 35 of the Indian Stamp Act, 1899.

**Drafting notes**
- This template is deliberately provider-friendly: non-refundable advance (4.2), pay-first-dispute-later invoices (4.7), 15% termination-for-convenience fee (5.4), IP transfer conditional on full payment (6), and a 6-month fee liability cap (14). Soften these only as a negotiated concession, clause by clause.
- The liability cap in Section 14 has no carve-outs. If the client insists, concede carve-outs narrowly per Clause 4(c) of `clause-library.md` (confidentiality breach, IP indemnity, fraud/wilful misconduct) rather than lifting the cap.
- Section 12 gives court jurisdiction. If the parties prefer arbitration, replace Section 12 with Clause 2 (Arbitration) from `clause-library.md` — never include both.
- Deemed acceptance after 15 days (2.2) is the provider's main protection against clients sitting on deliverables — resist extending it beyond 30 days.
- If specific uptime/response commitments are needed, attach the SLA template below as a Schedule and say so expressly in Section 16.3; otherwise Section 16.3 deliberately disclaims any service levels.

# MASTER SERVICES AGREEMENT

Project Details, Terms, And Conditions Between [CLIENT_NAME] & [COMPANY_NAME]

[EFFECTIVE_DATE]

This Master Services Agreement ("**Agreement**") is entered into and made effective on [EFFECTIVE_DATE] by and between

1. **[COMPANY_NAME]**, a company registered under the Companies Act, 2013, with its registered office at [COMPANY_ADDRESS] (operating under the trade name **[COMPANY_NAME]**) which expression unless repugnant to its context shall mean and include its successors, assigns, affiliates and related entities, of the **First Part**;

and

2. **[CLIENT_NAME]**, a company registered under the Companies Act, 1956/2013, having its registered office at [CLIENT_ADDRESS] ("**Client**") which expression unless repugnant to its context shall mean and include its successors, assigns, affiliates and related entities, of the **Second Part**.

[COMPANY_NAME] and [CLIENT_NAME] shall be referred to individually as "**Party**", and jointly as "**Parties**", where the context so requires.

**WHEREAS:**

A. **[COMPANY_NAME]** is an IT design and development Company with knowledge in specific domains and is engaged inter alia in the business of providing services in relation to [SERVICES_DESCRIPTION].

B. **[CLIENT_NAME]** desires that [COMPANY_NAME] provide certain Services to Client, on the terms and conditions set forth below and as defined in the respective Statement(s) of Work.

**NOW, THEREFORE**, in consideration of the foregoing recitals, of the mutual terms and conditions of this Agreement, and for other good and valuable consideration, the receipt and adequacy of which are acknowledged, the Parties agree as follows:

### 1. Definitions

When used in this Agreement or in each Statement of Work, the capitalised terms listed in this section shall have the meaning as provided below. Other capitalised terms used in this Agreement shall have the meaning respectively assigned to them elsewhere in this Agreement or in each Statement of Work.

**1.1** **"Agreement"** means this Master Services Agreement, its schedules, exhibits, and each Statement of Work together with all amendments as approved In Writing by the Parties from time to time.

**1.2** **"Change Order"** means documents evidencing an agreement of the Parties to a change of the Agreement, which is signed or otherwise agreed In Writing by both Parties.

**1.3** **"Commercially Reasonable Efforts"** mean that the Party obliged to perform shall take all such steps and perform in such a manner as if it were acting in a determined, prudent and reasonable manner with due regard to any financial implications in order to achieve the desired result and perform the obligations set out in this Agreement and/or any Statement of Work.

**1.4** **"Deliverable" or "Deliverables"** means all software, code, programs, documentation and other works of authorship that [COMPANY_NAME] creates, develops or modifies pursuant to Specifications under a Project or Statement of Work for the Client.

**1.5** **"Intellectual Property Rights"** mean copyright rights, trademark rights, patent rights, trade secret rights, authors' rights, as may exist at any time, and all renewals and extensions thereof, under the laws of any state, country or jurisdiction.

**1.6** **"Project"** means the specific project to be performed by [COMPANY_NAME] for the Client under the relevant Statement of Work.

**1.7** **"Services"** is defined as any and all work to be performed by the [COMPANY_NAME] specified herein or in the SOW, including without limitation all professional, management, labour, and general services.

**1.8** **"Specifications"** means the specifications of the Deliverables as to its intended functionality and features, with reference to Services, a description or type of Services and as agreed by the Parties in the relevant Statement of Work.

**1.9** **"Statement(s) of Work" or "SOW"** means the exhibit attached hereto, specifying the Services and/or Deliverables in respect of any specific Project to be provided by [COMPANY_NAME] to the Client. Additionally, Statement of Work shall mean any proposal of the Client or [COMPANY_NAME] or any other written instrument or plan(s) or equivalent authorised communication by Writing from one Party to other Party that at a minimum (i) is signed on behalf of both Parties by their authorised representatives or agreed to between the Parties by their authorised representatives; and (ii) contains a description or type of Services or Specifications of the Deliverables to be delivered, the time schedule for delivery of the Deliverables or performance of the Services, and such other terms and conditions as may be mutually agreed upon by the Parties.

**1.10** **"Written" or "In Writing"** means any communication in a written form, which shall include, without limitation, any communication by telex, facsimile and electronic e-mail transmission.

### 2. Services and Deliverables

**2.1** **Performance of Services/Deliverables.** [COMPANY_NAME] shall perform any Services or take steps to deliver the pre-agreed Deliverables on signing of or agreeing Statement of Work or otherwise agreeing In Writing. In the event that the terms of a Statement of Work are contrary to the terms in this Agreement, the terms of this Agreement shall be binding and shall prevail over the terms contained in that Statement of Work unless and to the extent that the Statement of Work explicitly provides that it is to take precedence over this Agreement and cross references the affected provisions of this Agreement.

**2.2** **Acceptance of Deliverables.** All Deliverables shall be subject to review and acceptance or rejection by the Client. Upon completion of Client's review of any Deliverables, the Client shall issue to [COMPANY_NAME] a Written notice of its acceptance or rejection of the Deliverables. Client will not unreasonably withhold acceptance. If the Client does not provide notice of its acceptance or rejection under this Agreement within 15 (fifteen) days following the delivery of the Deliverable, the Deliverable shall be deemed to have been accepted by the Client without any further contact or inquiry by [COMPANY_NAME]. Client's productive or commercial use of the Deliverable or Client's payment for the Deliverable shall also be deemed as acceptance by the Client. Client shall have the right to reject a Deliverable only upon the material non-conformity of a Deliverable with the Specifications agreed to in the Statement of Work. [COMPANY_NAME] shall not be liable for a deficiency or non-conformity of a Deliverable which results from the acts and/or omissions of Client or if Client has instructed [COMPANY_NAME] to prepare or perform the Deliverable in the particular manner which the Client later claims to be defective or materially non-conforming. All onward risks of the Deliverable once accepted shall solely lie with the Client.

**2.3** **Rejection of Deliverables and Exclusive Remedies.** To be valid and effective, a notice of rejection must include Client's reasons for rejection to [COMPANY_NAME] stated in Writing in reasonable detail. Within fifteen (15) business days of a notice of rejection, [COMPANY_NAME] shall either utilise Commercially Reasonable Efforts to correct the specified deficiencies or non-conformities, or provide Client with a remedial action plan, including a time frame for completion of the corrected Deliverables which shall not exceed thirty (30) business days from the time of [COMPANY_NAME]'s response to a notice of rejection. In the event that [COMPANY_NAME] fails to correct the rejected Deliverable within the time period specified in this paragraph, the Client may, at its option, terminate the relevant Statement of Work with no further cure period and [COMPANY_NAME] shall return such proportionate amounts to the Client that has been paid by the Client for the relevant rejected Deliverables. The remedies of this paragraph shall be Client's sole and exclusive remedies for rejection of Deliverables and are contingent upon Client's performance of all obligations required by this Agreement.

**2.4** **Change Order.** The Parties anticipate the modification of Statements of Work during the course of each Project. Either Party may propose a Change Order. [COMPANY_NAME] shall inform the Client in Writing within seven (7) days of receipt of a proposed Change Order as to the additional fees and expenses to be charged to carry out the proposed Change Order, and the new time of performance for the same and other terms and conditions. The additional or changed work shall commence only upon the execution of the Change Order. Notwithstanding any changes as above, the Client shall be responsible for and liable to pay for all the Deliverables or Services prior to a Change Order and for all non-cancelable committed Deliverables or Services and pre-approved materials ordered or services for Client.

**2.5** **Scope Control.** Any work, request, feature, or modification that falls outside the scope of the agreed Statement of Work shall be treated as a new engagement or Change Order and shall be billed separately at [COMPANY_NAME]'s then-current rates. Such out-of-scope work may also impact the timelines and Deliverables under the existing Statement of Work. [COMPANY_NAME] shall have no obligation to perform any out-of-scope work unless a Change Order or new Statement of Work has been mutually agreed upon and executed by both Parties.

### 3. Reliance on Inputs and Client Delays

**3.1** Client at its cost shall provide [COMPANY_NAME] with all information, documents, tools, designs, materials, non-standard hardware and software, directions, instructions, Specifications, functional requirements, specific software requirements and guidance access with appropriate rights ("**Inputs**") that may be reasonably necessary for [COMPANY_NAME]'s performance of the Services or delivery of Deliverables. All Inputs required by [COMPANY_NAME] shall be given in a timely manner and when provided, will be complete, accurate and up-to-date. [COMPANY_NAME] shall rely upon any Inputs relating to [COMPANY_NAME]'s performance of Services or delivery of Deliverables, provided to [COMPANY_NAME] by Client, Client's Project Manager, or any person designated by Client or Client's Project Manager. [COMPANY_NAME] shall in no event be liable to Client and/or any third party for any failure or defect caused due to [COMPANY_NAME]'s reliance upon any Inputs provided by the Client, or for any delay in performing the Services or delivering the Deliverables which arise from any delay caused by the dependency on Client, or by the Client in providing Inputs or assistance to [COMPANY_NAME] or on account of any occurrence, fact or circumstance resulting from [COMPANY_NAME]'s reasonable reliance upon such Inputs.

**3.2** **Client-Caused Delays.** Where any delay in the performance of Services or delivery of Deliverables is attributable to Client's failure to provide Inputs, approvals, feedback, access, or any other dependency in a timely manner, the project timelines shall automatically extend by a period equal to the duration of such delay, plus a reasonable re-mobilisation period not exceeding five (5) business days. [COMPANY_NAME] shall notify Client in Writing of any such delay and the revised timelines. Client shall remain liable for all fees and costs accrued during such delay period, and no penalty or liability shall attach to [COMPANY_NAME] on account of such extended timelines.

### 4. Payment Terms

**4.1** **Billing Model.** Unless otherwise specified in the Statement of Work, the billing model for each Project shall be one of the following, as agreed upon by the Parties in the relevant Statement of Work:

(a) **Fixed Price:** The total fees for the Project shall be as specified in the Statement of Work, payable in milestone-based instalments as defined therein; or

(b) **Time and Materials (T&M):** Deliverables and/or Services shall be provided to Client at [COMPANY_NAME]'s hourly/daily rates as specified in the Statement of Work, with invoicing on a fortnightly or monthly basis as agreed.

The applicable billing model, rates, and payment schedule shall be clearly defined in each Statement of Work.

**4.2** **Mandatory Upfront Payment.** Client shall pay a non-refundable advance of no less than [UPFRONT_PERCENTAGE]% (minimum thirty percent (30%)) of the total Project fees as specified in the Statement of Work ("**Advance Payment**"), prior to the commencement of any Services or delivery of Deliverables under such Statement of Work. [COMPANY_NAME] shall have no obligation to commence work until the Advance Payment is received in full. The Advance Payment shall be adjusted against the final milestone or invoice for the relevant Statement of Work.

**4.3** **Milestone Payments.** Where the billing model is Fixed Price, payment shall be tied to the completion of pre-agreed milestones as defined in the Statement of Work. Each milestone payment shall become due within seven (7) days of [COMPANY_NAME] delivering the milestone Deliverable and providing an invoice for the same. Where the billing model is T&M, [COMPANY_NAME] shall raise invoices as per the frequency specified in the Statement of Work, and payment shall be due within fifteen (15) days of the invoice date.

**4.4** **Late Payment Fee.** Any amount not paid by Client when due shall accrue interest at the rate of one and a half percent (1.5%) per month (or the maximum rate permitted by applicable law, whichever is lower), calculated from the due date until the date of actual payment. This shall be in addition to and without prejudice to any other rights and remedies available to [COMPANY_NAME] under this Agreement or at law.

**4.5** Client warrants to pay [COMPANY_NAME] the amounts as per the terms, at the times and in the manner as set forth in this Agreement or Statements of Work. Additionally, Client shall pay, unless otherwise specified in the Statements of Work, (i) [COMPANY_NAME]'s reasonable out-of-pocket expenses incurred as a result of [COMPANY_NAME]'s performance of Services or delivery of Deliverables; and (ii) all taxes, including without limitation, sales, service, use, excise, or value-added taxes, other than franchise or income tax, based upon or measured by the charges as set forth in this Agreement, or based upon any Deliverables or Services provided.

**4.6** Time is of the essence with respect to payment of [COMPANY_NAME]'s invoices and it is an essential condition to this Agreement. Delay in payment would amount to a material breach, in which case [COMPANY_NAME] shall have the right to suspend the Services or not create and deliver the Deliverables, terminate this Agreement and/or any relevant Statement of Work, in addition to and without waiving any other rights and remedies available at law or equity.

**4.7** If Client disputes the invoice, Client shall notify [COMPANY_NAME] in writing and to submit appropriate documentation justifying such dispute to [COMPANY_NAME] as soon as it is aware of the dispute, but in no event later than thirty (30) days after the invoice is received, failing which such dispute is waived. Notwithstanding any such dispute, Client agrees to pay the full amount of any such invoice pending the resolution of such dispute. [COMPANY_NAME] will respond to Client's written dispute within thirty (30) days of receipt of such dispute. [COMPANY_NAME] and Client agree to use reasonable efforts to resolve all disputes and [COMPANY_NAME] agrees to promptly refund any amounts due upon dispute resolution.

### 5. Term and Termination

**5.1** This Agreement will commence on the Effective Date specified above and shall remain in effect for a period of [TERM_MONTHS] months. Either Party may terminate this Agreement or Statement of Work for convenience by providing a thirty (30) calendar days prior notice in Writing to the other. In case of a breach of a material obligation under this Agreement and failure to remedy the same within a period of thirty (30) calendar days, the non-defaulting party may terminate the Agreement by providing a written notice.

**5.2** Upon any such termination, [COMPANY_NAME] shall deliver to Client all the Deliverables and/or Services under a Statement of Work regardless of whether such Deliverables and/or Services are completed and Client shall pay [COMPANY_NAME] for all such Deliverables and/or Services delivered or performed through the date of termination.

**5.3** **Non-Refundable Advance.** Upon termination for any reason, the Advance Payment made under Section 4.2 shall be non-refundable. Client shall additionally pay [COMPANY_NAME] for all work completed, Services performed, and expenses incurred up to the effective date of termination that exceed the Advance Payment, within fifteen (15) days of [COMPANY_NAME]'s final invoice.

**5.4** **Termination by Client for Convenience.** In the event Client terminates this Agreement or a Statement of Work for convenience under Section 5.1, Client shall pay [COMPANY_NAME] (i) all fees for Deliverables and/or Services completed or in progress up to the date of termination; (ii) any non-cancelable committed costs and pre-approved expenses; and (iii) a termination fee equal to fifteen percent (15%) of the remaining value of the Statement of Work, as compensation for re-allocation of resources and lost opportunity.

**5.5** Upon termination by [COMPANY_NAME] for non-payment by Client or any other basis permitted by this Agreement, [COMPANY_NAME] shall be entitled to retain all Deliverables and work product and/or output of the Services, and all right, title and interest, including, without limitation, all Intellectual Property Rights, in such Deliverables and/or output of Services until such time that Client has paid [COMPANY_NAME] in full for all Deliverables developed and/or Services executed by [COMPANY_NAME] in accordance with this Agreement and/or Statement of Work. If payment is not received or the Client's breach is not cured within sixty (60) calendar days after written notification of default, [COMPANY_NAME] shall have the option to dispose of the Deliverables and/or output of Services, and all right and title thereto, by auction, private sale or other reasonable disposition, and to apply any proceeds of such sale or disposition, to that outstanding sum owed by Client to [COMPANY_NAME].

### 6. Intellectual Property

Client shall own the rights, title and interest in and to all Intellectual Property Rights for all Deliverables and/or output from Services only upon Client's payment in full to [COMPANY_NAME] for all amounts due to [COMPANY_NAME] for such Deliverables and/or Services. Notwithstanding the preceding paragraph, Client acknowledges and agrees that the execution of the Services and/or delivery of Deliverables will involve the use by [COMPANY_NAME] of its methodologies, frameworks, solutions, software, tools, systems, processes, inventions, algorithms, procedures, techniques, experience, expertise, work approaches and like information and technology which are pre-existing at the date of this Agreement or which are subsequently brought into existence independently by [COMPANY_NAME] other than as a result of the performance under this Agreement ("[COMPANY_NAME] Background Technology"). All Intellectual Property Rights associated with [COMPANY_NAME] Background Technology shall remain the sole and exclusive property of [COMPANY_NAME] and Client shall acquire no rights to the same. [COMPANY_NAME] reserves the right to reuse, copy, and distribute, in its sole discretion, and without royalty or other obligation, standard development tools and standard modules and routines owned or used by [COMPANY_NAME] to develop or execute future deliverables and/or services for other clients. Client, to the extent required by law, hereby grants [COMPANY_NAME], a non-exclusive, worldwide perpetual and irrevocable licence to do the same.

### 7. Confidentiality Obligations

**7.1** For the purpose of this Agreement, the Party disclosing Confidential Information shall be referred to as the "Disclosing Party" and the Party receiving Confidential Information shall be referred to as the "Receiving Party". The term "Confidential Information" as used in this Agreement shall mean any and all information and material that may be disclosed by the Disclosing Party to the Receiving Party in the course of this Agreement in written or otherwise tangible form which is clearly marked "Confidential" or "Proprietary", or is of such nature that the Parties in their reasonable judgment ought to consider it as confidential.

**7.2** Confidential Information shall not be used by the Receiving Party other than for the purposes under this Agreement for which the Confidential Information was disclosed. The Receiving Party shall have the right to divulge the Confidential Information to its employees, Affiliates, consultants and agents on a need to know basis, who shall be bound by the confidentiality obligations specified in this Agreement to the same extent as that of the Receiving Party and Receiving Party is responsible for all acts or omissions of such employees, Affiliates, consultants and agents. The Receiving Party shall protect such Confidential Information from disclosure to third parties and shall hold it as confidential using the same degree of care as it uses to protect its own confidential or proprietary material of like importance. The confidentiality obligations specified in this Agreement shall continue for a period of five (5) years from the termination or expiration of this Agreement.

**7.3** The confidentiality obligations specified in this Agreement shall not apply to any Confidential Information which:

1. is generally available to the public;
2. is in the Receiving Party's possession prior to receiving it;
3. is lawfully disclosed to the Receiving Party by a third party who to the best of Receiving Party's knowledge does not bear a confidentiality obligation to the other party;
4. was independently developed by the Receiving Party without use of the Confidential Information;
5. is disclosed by the Receiving Party with the Disclosing Party's prior approval in Writing;
6. is required to be disclosed by law, court order, governmental authority, regulation of any recognised stock exchange or any other competent authority.

**7.4** The Receiving Party shall (i) promptly notify the Disclosing Party to the extent lawful and practical to enable the Disclosing Party to protect its Confidential Information, (ii) at the request and sole expense of the Disclosing Party, cooperate reasonably with the Disclosing Party's efforts to contest or limit the scope of the order or directive and (iii) limit any disclosure to the minimum that is necessary to comply with the regulation, order or directive.

### 8. Independent Parties

This Agreement is neither intended to nor will it be construed as creating a joint venture, partnership or other form of business association between the parties, nor an obligation to buy or sell products using or incorporating the Confidential Information.

### 9. Disclaimer and Warranty Limitation

**9.1** Except as expressly set forth herein, both Parties hereby disclaim all warranties to each other and all third-parties, with respect to express, implied, statutory warranties including, without limitation, with respect to the services or deliverables (and all portion or components thereof), implied warranties of merchantability, quality, non-infringement, and fitness for a particular purpose.

**9.2** **Software Warranty Limitation.** All software, code, and technology Deliverables are provided on an **"as-is"** basis upon acceptance, except as expressly warranted in the relevant Statement of Work. [COMPANY_NAME] does not warrant that any software Deliverable will be error-free, uninterrupted, or free from vulnerabilities after acceptance by the Client. Any warranty for defect correction shall be limited to the warranty period specified in the Statement of Work, or if not specified, thirty (30) days from acceptance. After expiry of the warranty period, any further support, maintenance, or bug fixes shall be governed by a separate support agreement or Statement of Work and shall be chargeable.

### 10. Data Protection and Security

**10.1** **Client Data Responsibility.** Client shall be solely responsible for the legality, accuracy, integrity, and quality of all data provided to [COMPANY_NAME] or processed through any Deliverable or Service. Client warrants that it has obtained all necessary consents, approvals, and authorisations required under applicable law (including but not limited to the Digital Personal Data Protection Act, 2023, the Information Technology Act, 2000, and any rules thereunder) for the collection, processing, storage, and transfer of any personal data or sensitive information provided to [COMPANY_NAME] or processed through the Deliverables.

**10.2** **Limitation on Data Liability.** [COMPANY_NAME] shall not be liable for any claims, damages, losses, or regulatory penalties arising from (i) the Client's failure to obtain necessary consents or comply with applicable data protection laws; (ii) the misuse, unauthorised access, or breach of data occurring after the Deliverable has been accepted and deployed by the Client or on systems controlled by the Client; or (iii) any data processing carried out by the Client or its end-users using the Deliverable in a manner not contemplated in the Specifications.

**10.3** **Security Measures.** During the term of this Agreement, [COMPANY_NAME] shall implement and maintain commercially reasonable technical and organisational security measures appropriate to the nature of any personal data or Confidential Information handled by [COMPANY_NAME] in the course of performing the Services. However, [COMPANY_NAME] makes no guarantee of absolute security and shall not be liable for breaches resulting from sophisticated cyberattacks, zero-day vulnerabilities, or other events beyond [COMPANY_NAME]'s reasonable control.

### 11. No Waiver

The failure of either party to enforce any right resulting from breach of any provision of this Agreement by the other party will not be deemed a waiver of any right relating to a subsequent breach of such provision or of any other right hereunder.

### 12. Governing Law

This Agreement will be governed by the laws of India without reference to conflict of law principles, if any. Any disputes arising from this Agreement shall be subject to the exclusive jurisdiction of the courts in [CITY], [STATE].

### 13. Entire Agreement

This Agreement constitutes the sole and entire agreement between the parties with respect to the Confidential Information and all restrictions thereon; it supersedes any and all prior or contemporaneous oral or written agreements, negotiations, communications, understandings and terms, whether express or implied regarding the Confidential Information, and may not be amended except in a writing signed by a duly authorised representative of the respective parties. Any other agreements between the parties, including non-disclosure agreements, will not be affected by this Agreement.

### 14. Liability

The Parties mutually agree to waive, to the fullest extent permitted by law, any claim, liability, prayer or recovery of any indirect, incidental, consequential, special, exemplary, punitive, restitutionary or disgorgement damages, reliance damages, speculative damages, losses, costs or expenses or any lost profits or lost contracts, lost goodwill, lost business, lost general overhead, loss of reputation, loss of market share, loss of data, loss of anticipated savings, business interruptions, loss of the use of money, interest payments incurred to third parties, and such like claims of damages, losses, costs or expenses from the other party and any third party in connection with or arising out of this Agreement (even if such Party has been advised of the possibility of such damages, losses, costs or expenses whether based on an action or claim in contract, equity, negligence, tort or any other theory of law). In consideration for the fees as set forth in this Agreement, the Parties mutually agree that either Party's total liability under this Agreement and any relevant Statement of Work shall be limited to the total fees paid by the Client to [COMPANY_NAME] in the preceding six (6) months under the said Statement of Work, under which the liability or claim for damages arose.

### 15. Force Majeure

A Party shall not be liable for any event that is beyond the control of that Party or which could not have been reasonably foreseen, including without limitation, acts of god, man or state, civil unrest, terrorism, explosions, floods, hurricanes, earthquakes, mechanical breakdowns, strikes, labour unrest, breakdown in essential utilities, medical or other emergencies ("**Force Majeure**").

### 16. SLA and Post-Delivery Support

**16.1** **Warranty Support Period.** [COMPANY_NAME] shall provide bug-fix and defect-correction support for a period of [WARRANTY_PERIOD] days (if not specified in the SOW, thirty (30) days) from the date of acceptance of each Deliverable ("**Warranty Support Period**"), at no additional cost to the Client. This support shall be limited to defects in the Deliverable that are attributable to [COMPANY_NAME] and do not arise from Client's modifications, misuse, or third-party integrations not specified in the SOW.

**16.2** **Post-Warranty Support.** Any support, maintenance, hosting, or bug-fix services required after the expiry of the Warranty Support Period shall be governed by a separate Statement of Work or support agreement, and shall be chargeable at [COMPANY_NAME]'s then-current rates.

**16.3** **Service Levels.** Where specific service levels, uptime guarantees, response times, or resolution times are required, the same shall be expressly agreed upon and documented in the relevant Statement of Work. In the absence of such express agreement, [COMPANY_NAME] shall use Commercially Reasonable Efforts to address reported issues in a timely manner but shall not be bound by any specific service level commitments.

### 17. Publicity

[COMPANY_NAME] shall be entitled to advertise and represent that the Client is a customer of [COMPANY_NAME] and the broad nature of work performed by [COMPANY_NAME] for the Client. [COMPANY_NAME]'s publicity shall not disclose any Confidential Information.

### 18. Counterparts

This Agreement may be executed in two or more counterparts, each of which shall be deemed an original and all of which together shall constitute one instrument. An electronic copy of an executed signature page delivered by facsimile transmission or e-mail shall be binding to the same extent as an original copy of an executed signature page delivered otherwise. A Party that delivers an electronic copy of an executed signature page agrees to later deliver an original counterpart to the other Party, if requested.

### 19. Headings

The headings used in this Agreement are for convenience and identification only, and shall not be deemed to limit, amplify or define the contents of the respective sections or paragraphs to which they pertain.

### 20. Severability

If any provision or part of this Agreement shall be determined to be illegal, invalid or unenforceable, that part shall be severed from this Agreement and the remaining parts shall be valid and enforceable.

### 21. Stamp Duty

The stamp duty payable on this Agreement, if any, shall be borne equally by both Parties. Each Party shall ensure that its copy of this Agreement is duly stamped in accordance with the applicable stamp duty laws of the State in which it is executed.

**IN WITNESS WHEREOF**, the Parties have executed this Agreement as of the Effective Date.

| For [COMPANY_NAME] | For [CLIENT_NAME] |
|:---|:---|
| Name: _________________ | Name: _________________ |
| Designation: _________________ | Designation: _________________ |
| Date: _________________ | Date: _________________ |
| Place: _________________ | Place: _________________ |

---

## Template: Statement of Work (SOW)

**Purpose / When to use**
The project-level document executed under an existing MSA: it carries only the project-specific commercial detail (scope, milestones, fees, personnel) while the MSA supplies all legal terms. Use one SOW per project; never restate MSA legal terms in a SOW. If no MSA exists, either sign the MSA first or convert this into a standalone agreement by importing the MSA's legal clauses — do not sign a bare SOW with no parent terms.

**Key statutes**
- Indian Contract Act, 1872
- CGST Act, 2017 — Section 7 (supply) and Section 9 (levy); GST additional at the prevailing rate (18% for most services)
- Income Tax Act, 1961 — TDS deducted by the Client at source: Section 194J (professional fees 10%; technical services 2%) or Section 194C (works contracts, 1%/2%) as applicable

**Stamp duty & execution**
Where the parent MSA is duly stamped, a SOW referencing it is commonly executed on plain paper, but some states levy ad-valorem duty on each service agreement — check `references/jurisdiction-guide.md` §5 for the execution state. Signed by authorised signatories of both parties (ideally the same signatories as the MSA); no witnesses; no registration.

**Drafting notes**
- The precedence line in the preamble mirrors MSA Section 2.1 (MSA prevails unless the SOW explicitly overrides with cross-reference). Keep them consistent — a SOW that silently contradicts the MSA loses.
- Make acceptance criteria in the milestone table objective and testable ("passes UAT test cases listed in Annexure 1"), not "to Client's satisfaction" — subjective criteria defeat the MSA's deemed-acceptance protection.
- Payment triggers should reference delivery/acceptance events, not calendar dates alone, so payment tracks actual progress.
- Record every assumption that fees were priced on (environment access, single revision round, Client-provided content); Clause 3 of the MSA (Inputs) then does the work when the Client is late.
- Fill the total row in words as well: "INR [TOTAL_FEES] (Rupees [AMOUNT_IN_WORDS] only)".

# STATEMENT OF WORK

**SOW Reference No.:** [SOW_NUMBER]

This Statement of Work ("**SOW**") is entered into on [EFFECTIVE_DATE] pursuant to the Master Services Agreement dated [MSA_DATE] ("**MSA**") between **[PARTY_A_NAME]** ("**Service Provider**") and **[PARTY_B_NAME]** ("**Client**"). Terms capitalised but not defined herein shall have the meanings ascribed to them in the MSA. In the event of any conflict between this SOW and the MSA, the terms of the MSA shall prevail unless this SOW explicitly states otherwise.

### 1. Project Description

[PROJECT_DESCRIPTION — brief overview of the project scope, objectives, and background]

### 2. Scope of Services

The Service Provider shall perform the following services:

| S.No. | Service / Deliverable | Description |
|-------|----------------------|-------------|
| 1 | [DELIVERABLE_1] | [DESCRIPTION_1] |
| 2 | [DELIVERABLE_2] | [DESCRIPTION_2] |
| 3 | [DELIVERABLE_3] | [DESCRIPTION_3] |

### 3. Milestones and Timeline

| Milestone | Deliverable | Target Date | Acceptance Criteria |
|-----------|------------|-------------|-------------------|
| M1 | [MILESTONE_1_DELIVERABLE] | [DATE] | [CRITERIA_1] |
| M2 | [MILESTONE_2_DELIVERABLE] | [DATE] | [CRITERIA_2] |
| M3 | [MILESTONE_3_DELIVERABLE] | [DATE] | [CRITERIA_3] |

### 4. Fees and Payment Schedule

| Milestone | Amount (INR) | Payment Trigger |
|-----------|-------------|----------------|
| M1 | [AMOUNT_1] | On signing / commencement |
| M2 | [AMOUNT_2] | On acceptance of M1 deliverables |
| M3 | [AMOUNT_3] | On final acceptance |
| **Total** | **[TOTAL_FEES]** | |

All amounts are exclusive of applicable GST, which shall be charged additionally at the prevailing rate. TDS shall be deducted at source as per applicable Income Tax provisions.

### 5. Assumptions and Dependencies

- [ASSUMPTION_1]
- [ASSUMPTION_2]
- Client shall provide [SPECIFIC_INPUTS] within [TIMELINE] of request.

### 6. Acceptance

Deliverables shall be subject to the acceptance procedure set forth in the MSA. The Client shall provide written acceptance or rejection with reasons within [15] business days of delivery.

### 7. Key Personnel

| Role | Name | Responsibility |
|------|------|---------------|
| Project Manager (Service Provider) | [NAME] | Day-to-day project management |
| Project Manager (Client) | [NAME] | Requirements, approvals, inputs |

### 8. Change Orders

Any changes to the scope, timeline, or fees shall be documented through a Change Order signed by both Parties as per the MSA.

**IN WITNESS WHEREOF**, the Parties have executed this SOW as of the date first written above.

| For [PARTY_A_NAME] (Service Provider) | For [PARTY_B_NAME] (Client) |
|:---|:---|
| Name: _________________ | Name: _________________ |
| Designation: _________________ | Designation: _________________ |
| Date: _________________ | Date: _________________ |

---

## Template: Service Level Agreement (SLA)

**Purpose / When to use**
A Schedule/Addendum attached to an MSA or SOW when the engagement includes ongoing operation of a hosted service, application, or support function and the client requires measurable availability and response commitments — typically SaaS subscriptions, managed hosting, or post-launch AMC/support retainers. It converts the MSA's soft "Commercially Reasonable Efforts" standard (MSA Section 16.3) into hard numbers, but confines the client's remedy to service credits. Do not attach an SLA to pure project-delivery SOWs (build-and-hand-over work) — there the warranty period in the MSA/SOW is the correct mechanism.

**Key statutes**
- Indian Contract Act, 1872 (service credits operate as agreed, pre-estimated compensation; the sole-remedy framing keeps them contractual rather than penal)
- CGST Act, 2017 — Sections 7 and 9 (service credits adjust the taxable value of the monthly invoice; issue a GST credit note for the adjustment)
- Information Technology Act, 2000 (electronic records and logs relied on for uptime measurement)

**Stamp duty & execution**
As a schedule to a stamped MSA or SOW, the SLA is normally covered by the parent instrument's stamping; if executed later as a standalone addendum, stamp it as an agreement in the execution state — see `references/jurisdiction-guide.md` §5. Signed by the same authorised signatories as the parent agreement; no witnesses; no registration.

**Drafting notes**
- Written from the service provider's side: credits are the sole and exclusive remedy, capped at [20]% of monthly fees, and the exclusions list is broad. A buyer-side client will push for termination rights at lower thresholds and carve-outs from the sole-remedy clause — concede the chronic-failure trigger (Clause 8) before conceding damages.
- The provider's monitoring tool is the system of record (Clause 3.3). If the client insists on its own monitoring, agree a single named third-party tool instead — never leave measurement undefined.
- Match the availability figure to the hosting stack beneath you: never commit 99.9% to your client if your cloud provider commits only 99.9% to you — leave headroom (commit 99.5%) or pass through the hosting provider's SLA.
- Severity response times run within Business Hours for Severity 3-4 but on a 24x7 clock for Severity 1 — price the support retainer accordingly, and only offer 24x7 Severity 1 cover if an on-call rota actually exists.
- Resolution times are stated as **targets**, not guarantees; only the response times and the uptime percentage attract credits. Keep that distinction — guaranteed resolution times are unpriceable.
- Credits lapse if not claimed within [30] days (Clause 6.3) and apply only against future invoices — never as cash refunds, which keeps the regime clean on termination.

# SERVICE LEVEL AGREEMENT

## Schedule [SCHEDULE_NUMBER] to the [Master Services Agreement dated [MSA_DATE] / Statement of Work No. [SOW_NUMBER] dated [SOW_DATE]]

This Service Level Agreement ("**SLA**") is entered into on [EFFECTIVE_DATE] between **[PROVIDER_NAME]** ("**Service Provider**") and **[CLIENT_NAME]** ("**Client**") and forms an integral part of the [Master Services Agreement dated [MSA_DATE] / Statement of Work No. [SOW_NUMBER]] (the "**Parent Agreement**"). Terms capitalised but not defined herein shall have the meanings ascribed to them in the Parent Agreement. In the event of any conflict between this SLA and the Parent Agreement, this SLA shall prevail solely in respect of service levels, service credits, and the remedies for their breach; the Parent Agreement shall prevail in all other respects.

This SLA applies to the following services: [COVERED_SERVICES — e.g., hosting and operation of the [PLATFORM_NAME] production environment and Level 1-3 application support] (the "**Covered Services**").

### 1. Definitions

**1.1** "**Business Hours**" means 09:30 to 18:30 Indian Standard Time (IST), Monday to Friday, excluding public holidays notified in the State of [STATE].

**1.2** "**Downtime**" means any period, measured in minutes, during which the Covered Services are unavailable or materially inoperable for the Client's users, as recorded by the Monitoring Tool, but excluding Scheduled Maintenance and the exclusions set out in Clause 7.

**1.3** "**Incident**" means any event reported by the Client through the Support Channel, or detected by the Service Provider, that causes or may cause an interruption to, or a reduction in the quality of, the Covered Services.

**1.4** "**Monitoring Tool**" means [MONITORING_TOOL_NAME], or such replacement tool as the Service Provider may notify in writing, whose logs shall be the system of record for measuring Uptime and Downtime.

**1.5** "**Resolution Time**" means the elapsed time between the Service Provider's first response to an Incident and the restoration of the Covered Services to substantially normal operation, whether by permanent fix or temporary workaround.

**1.6** "**Response Time**" means the elapsed time between the logging of an Incident through the Support Channel and the Service Provider's first substantive human response (an automated acknowledgement does not constitute a response).

**1.7** "**Scheduled Maintenance**" means any planned maintenance of the Covered Services of which the Service Provider has given the Client at least 48 (forty-eight) hours' prior written notice, carried out during the window of [MAINTENANCE_WINDOW — e.g., 01:00 to 05:00 IST], and not exceeding [8] hours in aggregate per calendar month.

**1.8** "**Support Channel**" means [SUPPORT_EMAIL] and/or the ticketing system at [TICKETING_URL], and for Severity 1 Incidents additionally the telephone escalation numbers listed in Clause 4.

**1.9** "**Uptime**" for a calendar month means, expressed as a percentage: (Total Minutes in the month − Scheduled Maintenance minutes − Downtime minutes) ÷ (Total Minutes in the month − Scheduled Maintenance minutes) × 100.

### 2. Service Availability Commitment

**2.1** The Service Provider shall ensure that the Covered Services achieve an Uptime of at least [99.5]% in each calendar month ("**Availability Commitment**").

**2.2** The Availability Commitment shall be measured monthly, per calendar month, on the basis of the Monitoring Tool's records, excluding Scheduled Maintenance windows notified at least 48 (forty-eight) hours in advance in accordance with Clause 1.7.

**2.3** Emergency maintenance necessitated by a critical security vulnerability may be carried out on shorter notice, provided the Service Provider gives the Client as much prior notice as is reasonably practicable and a written post-facto report within 2 (two) business days. Emergency maintenance not exceeding [2] hours per calendar month shall be treated as Scheduled Maintenance for measurement purposes; any excess shall count as Downtime.

### 3. Incident Management

**3.1** The Client shall report Incidents through the Support Channel, providing sufficient detail to reproduce or diagnose the Incident. The Service Provider shall assign a severity level in accordance with the matrix in Clause 4 and may re-classify an Incident on reasonable grounds, notifying the Client of any re-classification with reasons.

**3.2** Severity 1 and Severity 2 Incidents shall be worked on continuously (24x7 for Severity 1; during Business Hours extended as reasonably necessary for Severity 2) until resolved. Severity 3 and Severity 4 Incidents shall be worked on during Business Hours.

**3.3** The Monitoring Tool's logs and the ticketing system's timestamps shall be the system of record for all measurements under this SLA, absent manifest error.

### 4. Incident Severity Matrix

| Severity | Definition | Response Time | Resolution Target | Escalation Contact |
|----------|-----------|---------------|-------------------|--------------------|
| **Severity 1 (Critical)** | Covered Services completely unavailable, or a security breach or data-loss event in progress; no workaround exists; all or a majority of users affected | [30] minutes (24x7) | [4] hours | [SEV1_CONTACT_NAME], [SEV1_PHONE] — escalate to [PROVIDER_ESCALATION_HEAD — e.g., Head of Engineering] if unresolved in [2] hours |
| **Severity 2 (High)** | A core function of the Covered Services is materially degraded or unavailable; a workaround may exist but is burdensome; a significant group of users affected | [2] Business Hours | [1] business day | [SEV2_CONTACT_NAME], [SEV2_EMAIL] |
| **Severity 3 (Medium)** | A non-core function is impaired; a reasonable workaround exists; limited user impact | [8] Business Hours | [5] business days | Ticketing system |
| **Severity 4 (Low)** | Cosmetic defects, documentation errors, general queries, and enhancement requests | [2] business days | Next scheduled release / mutually agreed date | Ticketing system |

Resolution figures for Severity 1 and 2 are targets against which the Service Provider shall use best efforts; failure to meet a Resolution Target for 2 (two) or more Severity 1 Incidents in a calendar month shall be treated as a Severity 1 service level breach for the purposes of Clause 8.

### 5. Service Credits

**5.1** If Uptime in any calendar month falls below the Availability Commitment, the Client shall be entitled to a service credit ("**Service Credit**") calculated as a percentage of the monthly fees payable for the Covered Services for that month, as follows:

| Monthly Uptime achieved | Service Credit (% of monthly fee) |
|------------------------|-----------------------------------|
| Below [99.5]% but at least [99.0]% | [5]% |
| Below [99.0]% but at least [98.0]% | [10]% |
| Below [98.0]% but at least [95.0]% | [15]% |
| Below [95.0]% | [20]% |

**5.2** If the Service Provider fails to meet the Response Time for a Severity 1 or Severity 2 Incident in a calendar month, the Client shall be entitled to an additional Service Credit of [2]% of the monthly fee per such failure, subject always to the aggregate cap in Clause 5.3.

**5.3** The aggregate Service Credits in respect of any calendar month shall not exceed [20]% of the monthly fees payable for the Covered Services for that month.

### 6. Sole and Exclusive Remedy; Application of Credits

**6.1** The Parties agree that Service Credits are a genuine pre-estimate of the Client's loss from a failure to meet the service levels, and constitute the Client's **sole and exclusive remedy** for any failure by the Service Provider to meet the service levels under this SLA, save as provided in Clause 8 (Chronic Failure).

**6.2** Service Credits shall be applied as a deduction against the next invoice(s) raised for the Covered Services, supported by a corresponding GST credit note where required. Service Credits shall not be payable in cash, shall not be transferable, and shall carry no residual value on expiry or termination of the Parent Agreement.

**6.3** To claim a Service Credit, the Client shall raise a written claim within [30] days of receiving the monthly SLA report for the relevant month, failing which the claim is waived. The Service Provider shall confirm or dispute the claim within [15] days of receipt.

### 7. Exclusions

No Downtime shall be counted, and no Service Credit shall accrue, to the extent a failure to meet a service level arises from:

(a) Scheduled Maintenance and permitted emergency maintenance under Clause 2.3;

(b) acts, omissions, equipment, software, or network of the Client or its users, including misuse of the Covered Services, exceeding agreed usage limits, or failure to implement updates or fixes provided by the Service Provider;

(c) failures of third-party services, hosting infrastructure, internet connectivity, telecommunications, domain name systems, or payment gateways not within the Service Provider's reasonable control, including outages of [HOSTING_PROVIDER — e.g., the cloud infrastructure provider named in the Parent Agreement];

(d) a Force Majeure Event as defined in the Parent Agreement;

(e) features, modules, or environments designated in writing as beta, pilot, trial, sandbox, or evaluation;

(f) suspension of the Covered Services permitted under the Parent Agreement, including for non-payment; or

(g) Incidents for which the Client refuses or unreasonably delays access, information, or approvals required to diagnose or resolve the Incident.

### 8. Chronic Failure; Termination Right

**8.1** A "**Chronic Failure**" occurs if: (a) a Severity 1 service level breach (as described in Clause 4) occurs in each of 3 (three) consecutive calendar months; or (b) Uptime falls below [95.0]% in any 2 (two) consecutive calendar months.

**8.2** Upon a Chronic Failure, the Client may terminate the Covered Services (and, if the Covered Services are the sole subject of the Parent Agreement, the Parent Agreement) by 30 (thirty) days' written notice given within [60] days of the Chronic Failure arising, **without payment of any termination fee** (including any fee under Section 5.4 of the Parent Agreement), and shall be liable only for fees accrued up to the effective date of termination. Accrued Service Credits shall be set off against the final invoice.

### 9. Reporting

**9.1** The Service Provider shall deliver to the Client, within [10] business days of the end of each calendar month, a written SLA report for that month setting out: (a) Uptime achieved and Downtime minutes with timestamps; (b) Scheduled Maintenance carried out; (c) all Incidents logged, their severity, Response Times, and Resolution Times; (d) Service Credits accrued, if any; and (e) root cause analysis for each Severity 1 Incident.

**9.2** The Parties' representatives shall review the SLA report on a [monthly / quarterly] service review call.

### 10. Review and Adjustment

**10.1** The Parties shall review the service levels, severity definitions, and Service Credit tiers in this SLA every [12] months from the Effective Date, and additionally upon any material change to the scope of the Covered Services, the Client's usage volumes, or the underlying hosting arrangements.

**10.2** Any adjustment to this SLA shall be recorded in a written amendment or Change Order signed by both Parties in accordance with the Parent Agreement. Until so recorded, the existing service levels continue to apply.

### 11. General

**11.1** This SLA does not create any obligations or remedies beyond those expressly stated. The limitation of liability, governing law, and dispute resolution provisions of the Parent Agreement apply to this SLA.

**11.2** Capitalised terms, notices, and interpretation follow the Parent Agreement.

**IN WITNESS WHEREOF**, the Parties have executed this SLA as of the Effective Date.

| For [PROVIDER_NAME] (Service Provider) | For [CLIENT_NAME] (Client) |
|:---|:---|
| Name: _________________ | Name: _________________ |
| Designation: _________________ | Designation: _________________ |
| Date: _________________ | Date: _________________ |

---

## Template: Consultancy / Freelancer Agreement

**Purpose / When to use**
A standalone engagement contract between a company and an individual independent contractor for a defined scope — design, development, content, advisory-adjacent professional work. Use this (not the MSA + SOW pattern) for one-off individual engagements; use the Employment Agreement if the person will work under the company's control, on its premises/hours, with its equipment — labels do not defeat substance, and a mislabelled "consultant" can be reclassified as an employee with PF/gratuity exposure.

**Key statutes**
- Indian Contract Act, 1872
- Income Tax Act, 1961 — Section 194J: TDS at 10% on professional fees (2% where the fees are for technical services); Section 194C (1% for individual/HUF payees) if the engagement is in substance a works contract
- CGST Act, 2017 — Sections 7 and 9: GST at 18% chargeable only if the Consultant is GST-registered (registration threshold for services: aggregate turnover above INR 20,00,000 (Rupees Twenty Lakh only) in most states)
- Copyright Act, 1957 — Section 19 requires a written, signed assignment for contractor works (unlike employees under Section 17); hence the express IP clause

**Stamp duty & execution**
Agreement-rate stamp duty in the execution state, borne by the Company per Clause 11 — see `references/jurisdiction-guide.md` §5; some states charge ad-valorem duty on service agreements. Signed by an authorised signatory of the Company and by the Consultant personally; no witnesses required; no registration.

**Drafting notes**
- The independent-contractor clause (Clause 6) is the heart of the document: keep fees invoice-based, avoid monthly-salary framing, and do not extend employee benefits, or reclassification risk rises.
- IP assignment must be express and in writing — the employee default under Section 17 of the Copyright Act, 1957 does not apply to contractors. Clause 7 of `clause-library.md` includes the moral-rights waiver; keep it.
- Confirm the correct TDS section before first payment: 194J at 10% for professional services is the usual case for freelancers; using 194C at 1%/2% for what is really professional work invites a short-deduction demand.
- If the Consultant is not GST-registered, record that in Schedule A and pay without GST; if registered, collect a valid GST invoice with the Consultant's GSTIN to preserve input credit.
- Do not add a post-termination non-compete — void under Section 27 of the Indian Contract Act, 1872 (see Clause 9 of `clause-library.md`). Non-solicitation plus confidentiality is the enforceable combination.

# CONSULTANCY / FREELANCER AGREEMENT

This Agreement is entered into on [EFFECTIVE_DATE]

**BETWEEN:**

1. **[COMPANY_NAME]**, a company registered under the Companies Act, 2013, bearing CIN [CIN], having its registered office at [ADDRESS] ("**Company**");

**AND**

2. **[FREELANCER_NAME]**, an individual having PAN [PAN_NUMBER], residing at [ADDRESS] ("**Consultant**").

**WHEREAS** the Company wishes to engage the Consultant to provide certain professional services, and the Consultant agrees to provide such services, on the terms set forth herein.

### 1. Scope of Services

The Consultant shall provide the following services: [DESCRIPTION_OF_SERVICES] as more particularly described in **Schedule A** attached hereto.

### 2. Term

This Agreement shall be effective from [START_DATE] to [END_DATE], unless terminated earlier in accordance with this Agreement.

### 3. Fees and Payment

3.1 The Company shall pay the Consultant a fee of INR [FEES] ([FEES_IN_WORDS]) [per month / per project / per milestone] as detailed in **Schedule A**.

3.2 The Consultant shall raise a valid tax invoice by the [5th] of each month for the preceding month's services. Payment shall be made within [15] days of receipt of a valid invoice.

3.3 All payments are subject to deduction of Tax at Source (TDS) at the applicable rate under the Income Tax Act, 1961.

3.4 The fees are exclusive of Goods and Services Tax (GST). If the Consultant is registered under GST, the Consultant shall charge GST at the applicable rate and provide a valid GST invoice.

### 4. Intellectual Property

[Insert Clause 7 (IP Assignment) from clause-library.md — with Background IP carve-out; substitute "Consultant" for "Service Provider" and "Company" for "Client"]

### 5. Confidentiality

[Insert Clause 6 (Confidentiality) from clause-library.md — 5-year survival]

### 6. Independent Contractor

6.1 The Consultant is an independent contractor and not an employee, agent, or partner of the Company. Nothing in this Agreement shall create an employment relationship or entitle the Consultant to any employee benefits including but not limited to provident fund, gratuity, medical insurance, or leave encashment.

6.2 The Consultant shall be solely responsible for payment of all taxes, professional tax, and statutory contributions arising from the fees received under this Agreement.

### 7. Non-Solicitation

[Insert Clause 8 (Non-Solicitation) from clause-library.md — 12-month period]

### 8. Termination

Either Party may terminate this Agreement by providing [15/30] days' written notice. Upon termination, the Consultant shall deliver all completed and in-progress work to the Company, and the Company shall pay for all services rendered up to the date of termination.

### 9. Limitation of Liability

[Insert Clause 4 (Limitation of Liability) from clause-library.md — capped at total fees paid]

### 10. Governing Law

This Agreement shall be governed by the laws of India. Courts at [CITY], [STATE] shall have exclusive jurisdiction.

### 11. Stamp Duty

Stamp duty payable on this Agreement shall be borne by the Company.

**Schedule A: Services, Deliverables, and Fees**

| S.No. | Service / Deliverable | Fee (INR) | Timeline |
|-------|----------------------|-----------|----------|
| 1 | [SERVICE_1] | [FEE_1] | [TIMELINE_1] |
| 2 | [SERVICE_2] | [FEE_2] | [TIMELINE_2] |
| **Total** | | **[TOTAL_FEE]** | |

GST registration status of Consultant: [GST-registered, GSTIN: [GSTIN] / Not registered under GST].

**IN WITNESS WHEREOF**, the Parties have executed this Agreement.

| For [COMPANY_NAME] | Consultant |
|:---|:---|
| Name: _________________ | Name: [FREELANCER_NAME] |
| Designation: _________________ | PAN: [PAN_NUMBER] |
| Date: _________________ | Date: _________________ |

---

## Template: Vendor / Supplier Agreement

**Purpose / When to use**
The procurement-side flip of the MSA: here the startup is the **Purchaser** buying goods or services from an external vendor (software tools, hardware, outsourced functions, marketing agencies, logistics). Use it as a framework with Purchase Orders for recurring supply, or as a one-shot agreement for a single procurement. Every risk allocation runs opposite to the MSA above — the Purchaser gets acceptance rights, vendor warranties, vendor indemnities, and audit rights; do not reuse provider-friendly MSA language when the startup is the buyer.

**Key statutes**
- Indian Contract Act, 1872
- CGST Act, 2017 — Sections 7 and 9: vendor must issue GST-compliant tax invoices (with the Purchaser's GSTIN) for the Purchaser to claim input tax credit; services generally at 18%
- Income Tax Act, 1961 — TDS by the Purchaser: Section 194C for works contracts, supply of labour, job-work, transport, and similar contractual work (1% where the payee is an individual/HUF, 2% for others); Section 194J for professional services (10%) and fees for technical services (2%). Classify each vendor once, at onboarding.
- MSMED Act, 2006 — Sections 15 and 16 (mandatory payment timelines and compound interest for Udyam-registered micro and small vendors; see Clause 5)
- Digital Personal Data Protection Act, 2023 and IT Act, 2000 (where the vendor processes personal data for the Purchaser)

**Stamp duty & execution**
Agreement-rate stamp duty in the execution state — some states levy ad-valorem duty on service agreements; see `references/jurisdiction-guide.md` §5. Individual Purchase Orders under a stamped framework agreement are ordinarily not separately stamped. Signed by authorised signatories of both parties; no witnesses; no registration.

**Drafting notes**
- **Check Udyam status at onboarding, before signing.** If the vendor is a registered micro or small enterprise, Section 15 of the MSMED Act, 2006 caps the payment period at 45 days from acceptance regardless of what the contract says — a "60-day" payment clause is simply overridden. Set the payment term at [30] days for MSME vendors and diarise the 45-day outer limit.
- The 3-times-RBI-bank-rate compound interest under Section 16 MSMED Act cannot be contracted out of, and the interest paid is not deductible for income tax. Late payment to MSMEs is genuinely expensive — treat the MSME flag as a payment-priority flag.
- Companies receiving goods/services from micro and small suppliers with dues outstanding beyond 45 days must file Form MSME-1 with the ROC half-yearly — put the vendor's Udyam number into the payables system so the finance team can report.
- The vendor's IP indemnity (Clause 8.1) is deliberately uncapped-adjacent: it sits outside the general liability cap via Clause 13(c). This is the market position for procurement — the buyer should never bear the vendor's infringement risk.
- If the vendor will touch personal data, Clause 10 (DPDP processor terms) is mandatory, not optional — under the DPDP Act, 2023 the Purchaser as Data Fiduciary remains liable for its Data Processors, so flow the obligations down.
- Keep the anti-bribery undertaking (Clause 14) even for small vendors — investor due diligence and enterprise-customer flow-downs increasingly require it.

# VENDOR / SUPPLIER AGREEMENT

This Vendor / Supplier Agreement ("**Agreement**") is entered into on [EFFECTIVE_DATE] ("**Effective Date**")

**BETWEEN:**

1. **[PURCHASER_NAME]**, [PURCHASER_TYPE — e.g., a private limited company incorporated under the Companies Act, 2013], bearing CIN [PURCHASER_CIN], having its registered office at [PURCHASER_ADDRESS] (hereinafter referred to as the "**Purchaser**"), which expression shall, unless repugnant to the context or meaning thereof, be deemed to mean and include its successors and permitted assigns;

**AND**

2. **[VENDOR_NAME]**, [VENDOR_TYPE], bearing [CIN/LLPIN/PAN] [VENDOR_CIN], having its registered office at [VENDOR_ADDRESS] (hereinafter referred to as the "**Vendor**"), which expression shall, unless repugnant to the context or meaning thereof, be deemed to mean and include its successors and permitted assigns.

The Purchaser and the Vendor are individually referred to as a "**Party**" and collectively as the "**Parties**".

**WHEREAS:**

A. The Purchaser wishes to procure [DESCRIPTION_OF_GOODS_OR_SERVICES] (the "**Supplies**") for its business.

B. The Vendor represents that it has the expertise, capacity, licences, and registrations necessary to provide the Supplies, and has agreed to provide the Supplies on the terms set out herein.

C. The Parties wish to record the framework terms that shall govern all Purchase Orders placed by the Purchaser on the Vendor.

**NOW, THEREFORE**, in consideration of the mutual covenants herein and for other good and valuable consideration, the receipt and sufficiency of which are hereby acknowledged, the Parties agree as follows:

### 1. Definitions and Interpretation

**1.1** "**Acceptance**" means the Purchaser's written confirmation under Clause 4 that Supplies conform to the applicable Purchase Order and Specifications.

**1.2** "**Deliverables**" means all goods, works, software, reports, and other outputs to be supplied by the Vendor under a Purchase Order.

**1.3** "**Purchase Order**" or "**PO**" means a written purchase order issued by the Purchaser referencing this Agreement, specifying the Supplies, quantities, Specifications, prices, delivery location, and delivery schedule.

**1.4** "**Specifications**" means the specifications, drawings, service descriptions, and quality standards set out or referenced in the applicable Purchase Order or in **Schedule A**.

**1.5** "**Supplies**" means the goods and/or services described in Recital A and detailed in each Purchase Order.

**1.6** **Interpretation.** Words in the singular include the plural and vice versa; headings are for convenience only; "including" is non-exhaustive; references to statutes include amendments, re-enactments, and rules made thereunder.

### 2. Scope; Purchase Orders

**2.1** This Agreement establishes the framework terms for all Supplies. No obligation to purchase arises from this Agreement itself; the Purchaser shall procure Supplies by issuing Purchase Orders, and only a Purchase Order creates a binding commitment to buy.

**2.2** The Vendor shall accept or reject a Purchase Order in writing within [3] business days of receipt; a Purchase Order not rejected within that period shall be deemed accepted. Commencement of performance also constitutes acceptance.

**2.3** In the event of conflict, the order of precedence shall be: (a) this Agreement; (b) the Purchase Order (except where the Purchase Order expressly overrides an identified clause of this Agreement); (c) Schedule A. The Vendor's standard terms, invoice terms, or order acknowledgements shall have no effect even if not expressly rejected.

**2.4** The Purchaser may, by written notice before delivery, modify or cancel a Purchase Order. For modifications, the Parties shall agree an equitable adjustment to price and schedule in writing. For cancellation, the Purchaser's sole liability shall be to pay for Supplies already delivered and accepted, and the Vendor's reasonable, documented, non-recoverable costs committed prior to cancellation.

### 3. Pricing, Invoicing, and Taxes

**3.1** Prices for the Supplies are set out in **Schedule A** / the applicable Purchase Order, are fixed for the term of the applicable Purchase Order, and are inclusive of all packing, freight, insurance-in-transit, and delivery costs to the delivery location, but exclusive of GST.

**3.2** **GST.** GST shall be charged additionally at the applicable rate. The Vendor shall issue a tax invoice compliant with the CGST Act, 2017 and rules thereunder, stating the Vendor's GSTIN, the Purchaser's GSTIN, HSN/SAC codes, and the place of supply. The Vendor shall upload its invoices in its GST returns within the prescribed timelines so that input tax credit is available to the Purchaser. If the Purchaser loses input tax credit due to the Vendor's default (including non-filing or non-payment of GST), the Vendor shall reimburse the Purchaser the credit lost together with any interest or penalty imposed on the Purchaser.

**3.3** **TDS.** The Purchaser shall deduct tax at source under the Income Tax Act, 1961 at the applicable rate — under Section 194C for contractual work, supply of labour, and works contracts (1% where the Vendor is an individual or HUF; 2% otherwise), or under Section 194J for professional services (10%) or fees for technical services (2%) — and shall furnish TDS certificates to the Vendor within statutory timelines. Amounts so deducted shall be treated as payment to the Vendor.

**3.4** **Payment terms.** Subject to Clause 5 (MSME), the Purchaser shall pay each undisputed invoice within [30] days of the later of (a) receipt of a valid tax invoice and (b) Acceptance of the relevant Supplies. The Purchaser may withhold amounts genuinely disputed in writing, paying the undisputed balance.

**3.5** No price escalation, surcharge, or additional cost shall apply unless agreed in a written amendment or Purchase Order revision signed by the Purchaser.

### 4. Delivery, Inspection, and Acceptance

**4.1** Time is of the essence for delivery. The Vendor shall deliver the Supplies to [DELIVERY_LOCATION] on or before the delivery date(s) in the Purchase Order. The Vendor shall notify the Purchaser in writing immediately upon becoming aware of any anticipated delay, stating reasons and a recovery plan.

**4.2** Title and risk in goods shall pass to the Purchaser upon delivery at the delivery location and Acceptance, whichever is later. Goods in transit are at the Vendor's risk.

**4.3** **Inspection and rejection.** The Purchaser shall have [15] business days from delivery (or, for services, from completion of the relevant milestone) to inspect and test the Supplies against the Purchase Order and Specifications. The Purchaser may reject, in whole or in part, Supplies that are defective, short-delivered, damaged, or non-conforming, by written notice stating reasons.

**4.4** For rejected Supplies, the Vendor shall, at the Purchaser's option and at the Vendor's cost: (a) repair or replace the rejected goods, or re-perform the deficient services, within [10] business days of the rejection notice; or (b) refund all amounts paid for the rejected Supplies within [15] days. Rejected goods shall be removed by the Vendor at its cost within [15] days of notice, failing which the Purchaser may return or dispose of them at the Vendor's cost and risk.

**4.5** Payment, use in emergency, or delay in inspection shall not by itself constitute Acceptance or a waiver of the Purchaser's rights in respect of latent defects.

### 5. MSME Vendors — Statutory Payment Terms

**5.1** The Vendor shall declare in **Schedule A** whether it is registered as a micro, small, or medium enterprise on the Udyam Registration portal, and shall provide its Udyam Registration Number and certificate. The Vendor shall notify the Purchaser in writing within [15] days of any change in its registration status.

**5.2** The Parties acknowledge that if the Vendor is a Udyam-registered micro or small enterprise, then notwithstanding Clause 3.4 or any other provision: (a) under Section 15 of the Micro, Small and Medium Enterprises Development Act, 2006, payment must be made within the period agreed in writing, which shall not exceed 45 (forty-five) days from the day of acceptance (or deemed acceptance) of the Supplies; and (b) under Section 16 of that Act, any delayed payment attracts compound interest with monthly rests at 3 (three) times the bank rate notified by the Reserve Bank of India, which liability cannot be waived by contract.

**5.3** The Purchaser's finance team shall record the Vendor's Udyam status in its payables system, and the Purchaser shall make such disclosures and filings as required by law in respect of dues to micro and small enterprises, including half-yearly reporting in Form MSME-1 to the Registrar of Companies where amounts remain outstanding beyond 45 (forty-five) days.

**5.4** The Vendor shall promptly furnish any confirmation or documentation the Purchaser reasonably requires for such statutory reporting.

### 6. Vendor Representations and Warranties

The Vendor represents, warrants, and undertakes that:

(a) **Title.** It has, and will pass to the Purchaser, good and marketable title to all goods supplied, free of all liens, charges, and encumbrances;

(b) **Quality and conformity.** The Supplies shall conform to the Purchase Order and Specifications, shall be new (unless otherwise agreed in writing), of merchantable quality, fit for the purpose made known to the Vendor, and free from defects in design, material, and workmanship for a warranty period of [12] months from Acceptance ("**Warranty Period**"); during the Warranty Period the Vendor shall repair, replace, or re-perform defective Supplies at its own cost within [10] business days of notice;

(c) **Non-infringement.** The Supplies, and the Purchaser's use of them as contemplated, do not and shall not infringe or misappropriate any third party's Intellectual Property rights;

(d) **Compliance with law.** It holds all licences, registrations (including GST registration where applicable), and consents required to provide the Supplies, and shall perform this Agreement in compliance with all applicable laws, including labour and employment laws, environmental laws, tax laws, and — where the Vendor deploys personnel — payment of all wages and statutory contributions (provident fund, ESI, gratuity, bonus) in respect of its own personnel, who shall at all times remain employees of the Vendor alone;

(e) **Authority.** It has full power and authority to execute and perform this Agreement, and its execution has been duly authorised.

### 7. Intellectual Property

**7.1** Any Deliverables created by the Vendor specifically for the Purchaser under a Purchase Order shall be "works made for hire" to the maximum extent permitted, and all Intellectual Property rights therein are hereby assigned to the Purchaser upon creation, subject to payment of the applicable fees. [Insert Clause 7 (IP Assignment) from clause-library.md — substitute "Vendor" for "Service Provider" and "Purchaser" for "Client" — where bespoke development forms part of the Supplies.]

**7.2** Each Party retains its pre-existing Intellectual Property. Where Vendor pre-existing IP is embedded in the Deliverables, the Vendor grants the Purchaser a non-exclusive, perpetual, irrevocable, royalty-free licence to use it as part of the Deliverables.

### 8. Indemnification by Vendor

**8.1** The Vendor shall indemnify, defend, and hold harmless the Purchaser, its directors, officers, and employees from and against all third-party claims, demands, losses, damages, liabilities, penalties, costs, and expenses (including reasonable legal fees) arising out of or relating to: (a) any actual or alleged infringement or misappropriation of Intellectual Property rights by the Supplies or their use; (b) the Vendor's violation of applicable law, including tax, labour, and data protection laws; (c) death, personal injury, or damage to tangible property caused by the Supplies or the Vendor's personnel; and (d) claims by the Vendor's personnel or subcontractors for wages, statutory dues, or employment-related benefits.

**8.2** For IP infringement claims, the Vendor shall additionally, at its cost and at the Purchaser's option: (a) procure the right for the Purchaser to continue using the affected Supplies; (b) replace or modify them to be non-infringing without degrading functionality; or (c) accept return of the affected Supplies and refund all amounts paid for them.

**8.3** The Purchaser shall give the Vendor prompt written notice of any claim, reasonable cooperation at the Vendor's expense, and (subject to the Purchaser's right to participate with its own counsel) control of the defence, provided the Vendor shall not settle any claim imposing non-monetary obligations on the Purchaser without the Purchaser's prior written consent.

### 9. Confidentiality

[Insert Clause 6 (Confidentiality) from clause-library.md — mutual, 5-year survival; substitute "Vendor" and "Purchaser" for the generic party names. The Vendor shall not use the Purchaser's name, logo, or the existence of this Agreement in any publicity without the Purchaser's prior written consent.]

### 10. Data Protection

**10.1** Where the Vendor processes personal data on behalf of the Purchaser in connection with the Supplies, the Parties acknowledge that the Purchaser is the Data Fiduciary and the Vendor is a Data Processor for the purposes of the Digital Personal Data Protection Act, 2023.

**10.2** The Vendor shall: (a) process personal data only on the Purchaser's documented instructions and only as necessary to provide the Supplies; (b) implement reasonable security safeguards to prevent personal data breach, consistent with the Information Technology Act, 2000 and rules thereunder; (c) notify the Purchaser without undue delay, and in any event within [24] hours, of becoming aware of any personal data breach affecting the Purchaser's data, and cooperate in any notification to the Data Protection Board of India or affected Data Principals; (d) not engage any sub-processor for the Purchaser's personal data without the Purchaser's prior written consent, and flow down these obligations to any approved sub-processor; (e) upon expiry or termination, return or (at the Purchaser's election) delete all personal data of the Purchaser and certify deletion in writing; and (f) assist the Purchaser in responding to requests by Data Principals exercising their rights.

**10.3** The Vendor shall not transfer the Purchaser's personal data outside India except in compliance with applicable law and with the Purchaser's prior written consent.

### 11. Audit and Records

**11.1** The Vendor shall maintain complete and accurate records relating to the Supplies, invoicing, statutory compliance, and (where applicable) processing of personal data, for at least [3] years after the last delivery under this Agreement.

**11.2** The Purchaser (or its appointed auditor, bound by confidentiality) may, on [7] days' written notice and during business hours, not more than [once] per 12-month period (and additionally upon any suspected breach), audit such records and the Vendor's relevant facilities and systems to verify compliance with this Agreement. The Vendor shall cooperate reasonably. Each Party bears its own audit costs, save that if the audit reveals overcharging exceeding [5]% or a material breach, the Vendor shall bear the reasonable cost of the audit and promptly refund any overcharged amounts.

### 12. [OPTIONAL: Insurance — include where the Supplies involve on-site work, high-value goods, or data processing]

The Vendor shall obtain and maintain, at its own cost, for the term of this Agreement and [12] months thereafter: (a) commercial general liability insurance of not less than INR [1,00,00,000] (Rupees One Crore only) per occurrence; (b) employees'/workmen's compensation insurance as required by law for its personnel; and (c) [where the Vendor processes personal data or provides technology services: professional indemnity / cyber liability insurance of not less than INR [AMOUNT] (Rupees [AMOUNT_IN_WORDS] only)]. The Vendor shall furnish certificates of insurance on request and shall notify the Purchaser of any cancellation or material reduction in cover.

### 13. Term, Termination, and Consequences

**13.1** This Agreement commences on the Effective Date and continues for [24] months, and thereafter renews for successive [12]-month periods unless either Party gives [60] days' written notice of non-renewal. Expiry or termination of this Agreement does not affect Purchase Orders already accepted, which shall be completed on these terms unless also terminated.

**13.2** The Purchaser may terminate this Agreement or any Purchase Order: (a) for convenience, on [30] days' written notice, paying only for Supplies delivered and accepted (and Clause 2.4 cancellation costs) up to the effective date — no termination fee shall apply; (b) immediately, if the Vendor commits a material breach not cured within [15] days of written notice; (c) immediately, upon the Vendor's insolvency, winding up, or cessation of business; or (d) immediately, upon breach of Clause 10 (Data Protection) or Clause 14 (Anti-Bribery).

**13.3** The Vendor may terminate this Agreement if the Purchaser fails to pay undisputed amounts due and does not cure within [30] days of written notice.

**13.4** Upon termination: the Vendor shall deliver all completed and paid-for Deliverables and all Purchaser property and Confidential Information in its possession; the Purchaser shall pay for Supplies delivered and accepted up to the effective date; and Clauses 5 to 11, this Clause 13.4, and Clauses 14 to 16 shall survive.

### 14. Anti-Bribery and Ethical Conduct

The Vendor represents and undertakes that it has not, and shall not, directly or indirectly, offer, pay, promise, or authorise any bribe, kickback, facilitation payment, or other improper advantage to any public servant, government official, or private person to obtain or retain business or any improper advantage, in violation of the Prevention of Corruption Act, 1988 or any other applicable anti-corruption law; that it shall not offer any gift, hospitality, or inducement to any employee of the Purchaser beyond nominal courtesy; and that it shall promptly report to the Purchaser any solicitation of such payment in connection with this Agreement. Breach of this Clause entitles the Purchaser to terminate immediately under Clause 13.2(d) without any liability to the Vendor other than payment for Supplies already accepted.

### 15. Limitation of Liability

[Insert Clause 4 (Limitation of Liability) from clause-library.md — substitute "Vendor" for "Service Provider" and "Purchaser" for "Client"; set the cap at the fees paid or payable in the preceding [12] months; and retain sub-clause (c) carve-outs in full, ensuring the carve-outs cover the Vendor's indemnity under Clause 8, breach of Clause 9 (Confidentiality) and Clause 10 (Data Protection), and fraud or wilful misconduct.]

### 16. General Provisions

**16.1** **Independent contractor.** The Vendor is an independent contractor. Nothing herein creates any employment, agency, partnership, or joint venture between the Parties, and the Vendor's personnel shall have no claim against the Purchaser.

**16.2** **Assignment and subcontracting.** The Vendor shall not assign this Agreement or subcontract any material part of the Supplies without the Purchaser's prior written consent. The Purchaser may assign this Agreement to an affiliate or to a successor in a merger, amalgamation, or sale of business on written notice.

**16.3** **Notices.** All notices shall be in writing, in English, and delivered by hand, registered post/courier with acknowledgement, or e-mail (with confirmation of receipt) to the addresses in the party descriptions above or as updated by notice, and shall be deemed received on actual delivery or, for e-mail, on the next business day.

**16.4** **Governing law and dispute resolution.** [Insert Clause 1 (Governing Law & Jurisdiction) from clause-library.md, OR Clause 2 (Arbitration) — sole arbitrator, seat at [CITY] — but not both.]

**16.5** **Force Majeure.** [Insert Clause 5 (Force Majeure) from clause-library.md. If a Force Majeure Event affecting the Vendor continues beyond [30] days, the Purchaser may cancel affected Purchase Orders without liability.]

**16.6** **Severability, waiver, entire agreement, amendment, counterparts.** If any provision is held illegal, invalid, or unenforceable, it shall be severed and the remainder shall continue in force. No failure or delay in enforcing any right is a waiver of it. This Agreement, its Schedules, and the Purchase Orders constitute the entire agreement between the Parties regarding the Supplies and supersede all prior understandings; it may be amended only in writing signed by both Parties; and it may be executed in counterparts (including by electronic signature valid under the Information Technology Act, 2000), each of which is an original.

**16.7** **Stamp Duty.** [Insert Clause 11 (Stamp Duty & Registration) from clause-library.md — duty borne by [the Purchaser / equally by both Parties]; registration not required.]

**Schedule A: Supplies, Specifications, Pricing, and Vendor Declarations**

| S.No. | Item / Service | Specification | Unit Price (INR) | GST Rate | HSN/SAC |
|-------|---------------|---------------|------------------|----------|---------|
| 1 | [ITEM_1] | [SPEC_1] | [PRICE_1] | [GST_RATE_1]% | [HSN_SAC_1] |
| 2 | [ITEM_2] | [SPEC_2] | [PRICE_2] | [GST_RATE_2]% | [HSN_SAC_2] |

**Vendor declarations:**
- GSTIN: [VENDOR_GSTIN / Not registered under GST]
- PAN: [VENDOR_PAN]
- Udyam Registration: [Udyam-registered — [Micro / Small / Medium], Udyam Registration Number: [UDYAM_NUMBER] / Not registered on the Udyam portal]
- Applicable TDS section as classified by the Purchaser: [Section 194C / Section 194J]
- Bank details for payment: [ACCOUNT_NAME], [ACCOUNT_NUMBER], [IFSC], [BANK_BRANCH]

**IN WITNESS WHEREOF**, the Parties have executed this Agreement as of the Effective Date.

| For [PURCHASER_NAME] (Purchaser) | For [VENDOR_NAME] (Vendor) |
|:---|:---|
| Name: _________________ | Name: _________________ |
| Designation: _________________ | Designation: _________________ |
| Date: _________________ | Date: _________________ |
| Place: _________________ | Place: _________________ |
