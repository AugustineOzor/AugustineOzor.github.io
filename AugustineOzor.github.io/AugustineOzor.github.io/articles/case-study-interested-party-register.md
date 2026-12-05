# Case Study: Building an Interested-Party Register in Two Weeks

*A worked example of ISO 27001 Clause 4.2 for a mid-size fintech. The company, people and contract terms are fictional and used for illustration. The regulations cited are real.*

## The situation

**NorthBridge Payments** (fictional) is a 220-person fintech that moves money for small businesses. It is preparing for ISO 27001 certification, holds a New York banking license through a sponsor bank, serves a few EU customers, and processes card data through a third-party payment processor.

The CISO has already documented the organization's context under Clause 4.1. The next question is Clause 4.2: who depends on this ISMS, and what do they want from it?

**Goal:** an interested-party register of roughly 25 testable requirements.
**Time:** about two weeks, covering interviews and synthesis.

Every later decision in the project, including scope, risk treatment and control selection, has to point back to a row in this register.

## Step 1: Build the party list

We started with the ten parties that appear in almost every ISMS: customers, regulators, investors and the board, employees, contractors, suppliers, banking partners, insurers, auditors, and the industry and public.

We then added what is specific to NorthBridge: the sponsor bank, the payment processor, the cloud provider and EU data protection authorities. After merging overlaps, we landed on **14 parties**.

The target range is 12 to 18. Fewer than that usually means something is missing. More than that usually means trivia has crept in.

| # | Party | Group |
|---|---|---|
| 1 | Enterprise customers | Customers |
| 2 | End users (small-business account holders) | Customers |
| 3 | NY DFS | Regulator |
| 4 | EU data protection authorities | Regulator |
| 5 | Board and investors | Governance |
| 6 | Employees | Internal |
| 7 | Contractors and freelancers | Internal |
| 8 | Cloud provider | Supplier |
| 9 | Payment processor | Supplier |
| 10 | Sponsor bank | Banking partner |
| 11 | Cyber insurance provider | Insurer |
| 12 | Certification body | Auditor |
| 13 | Internal audit | Auditor |
| 14 | Industry and public | Public |

## Step 2: Schedule the interviews

We blocked one week for interviews of 20 to 30 minutes each.

- **Five internal:** the CEO, CTO, CISO, Compliance Officer and Customer Success lead.
- **Three external proxies:** the payment processor's account manager, a SOC lead from the cloud provider's side, and the security team at the largest customer.

Parties we could not interview directly, such as regulators and the public, were covered through the people who deal with them every day, plus their published rules.

## Step 3: Use the same four questions every time

A fixed structure kept the answers comparable.

1. What does our security mean to you?
2. What would have to go wrong for you to be upset?
3. What is in writing (a contract, a regulation, an RFP) that we have to meet?
4. What is unwritten but you would expect us to handle?

Questions 3 and 4 do the heaviest lifting. Question 3 gives you the documented requirements. Question 4 surfaces the expectations that cause the blowup after a breach.

## Step 4: Translate vague into testable

The raw interview notes were full of statements that no auditor could test. Each one was translated.

| What we heard | What we wrote down |
|---|---|
| "We need to be secure." | An annual SOC 2 Type II report, plus breach notification within 72 hours |
| "Customers expect their data to be safe." | Encryption at rest and in transit, plus data loss prevention on sensitive data |
| "The regulator wants compliance." | Specific clause references, each with documented evidence |

The rule we followed: **name the regulation, the clause and the section.** "The regulator wants compliance" is useless in an audit. "23 NYCRR 500.12 requires multi-factor authentication for access to internal networks from an external network" is something you can test.

## Step 5: Build the register

One row per requirement, so a party with several requirements gets several rows. The columns are Party, Need or Expectation, Documented Requirement and ISMS Response. We added a fifth column for Step 6.

| # | Party | Need or expectation | Documented requirement | ISMS response | In ISMS scope? |
|---|---|---|---|---|---|
| 1 | Enterprise customers | Their data stays confidential and the service stays up | Master services agreement: encryption at rest and in transit | Cryptography control and key management procedure | Yes |
| 2 | Enterprise customers | Assurance the controls actually work | MSA: annual SOC 2 Type II report | Evidence register and annual audit calendar | Yes |
| 3 | Enterprise customers | Early warning if something goes wrong | MSA: incident notice within 72 hours | Incident response procedure with customer notification step | Yes |
| 4 | Enterprise customers | A named person to call | MSA: designated security contact | Contact listed in the incident plan, owned by the CISO | Yes |
| 5 | End users | Their money and details are safe | Terms of service: protection of personal data | Access control and data protection controls | Yes |
| 6 | End users | Fast, fair handling of fraud and disputes | Product dispute policy | Handled in product operations, not the ISMS | No |
| 7 | NY DFS | Proof of a working cybersecurity program | 23 NYCRR 500.17(b): annual certification of compliance | Governance under Clauses 4 to 10, owned by the Compliance Officer | Yes |
| 8 | NY DFS | Controlled access to systems and data | 23 NYCRR 500.7: limit access privileges and review them periodically | Access management procedure and quarterly access review | Yes |
| 9 | NY DFS | Strong authentication | 23 NYCRR 500.12: multi-factor authentication for external access and privileged accounts | MFA enforced through the identity provider | Yes |
| 10 | NY DFS | Fast notice of serious events | 23 NYCRR 500.17(a): notify within 72 hours of a determined cybersecurity event | Incident procedure with regulatory notification decision tree | Yes |
| 11 | EU data protection authorities | Personal data breaches are reported on time | GDPR Art. 33: notify the authority within 72 hours where feasible | Breach assessment step in the incident procedure | Yes |
| 12 | EU data protection authorities | Security appropriate to the risk | GDPR Art. 32: appropriate technical and organizational measures | Risk assessment and Statement of Applicability | Yes |
| 13 | Board and investors | Security risk is understood and governed | Board charter: quarterly risk reporting | Management review under Clause 9.3 | Yes |
| 14 | Board and investors | Diligence-ready evidence for funding rounds | Investor term sheet: security questionnaire responses | Evidence register supports questionnaire answers | Yes |
| 15 | Employees | Their HR records stay private | Employment contract and privacy notice | Access restrictions on HR systems | Yes |
| 16 | Employees | Clear training on what to do | Internal policy: annual security awareness training | Awareness program under Clause 7.3 | Yes |
| 17 | Employees | A fair and diverse workplace | Equal opportunity policy | Addressed through HR | No |
| 18 | Contractors | Only the access their job needs | Contractor agreement: least privilege and time-limited access | Joiner, mover and leaver process includes contractors | Yes |
| 19 | Cloud provider | Customers follow the shared responsibility model | Provider terms: customer secures its own configuration and identities | Cloud configuration baseline and monitoring | Yes |
| 20 | Payment processor | Card data is handled safely | PCI DSS v4.0 Req. 8.4.2: MFA for all access into the cardholder data environment | MFA on the cardholder data environment, tested annually | Yes |
| 21 | Payment processor | Logs available for investigation | PCI DSS v4.0 Req. 10.5.1: retain audit log history for at least 12 months | Central logging with 12-month retention | Yes |
| 22 | Sponsor bank | Ongoing assurance over the partner | Program agreement: annual security review and right to audit | Supplier audit rights built into the audit program | Yes |
| 23 | Cyber insurance provider | Basic controls in place before renewal | Policy conditions: MFA on remote access and tested backups | Backup restore test twice a year, evidence retained | Yes |
| 24 | Certification body | A functioning, evidenced ISMS | ISO/IEC 27001 certification rules: initial audit then annual surveillance audits | Internal audit and management review ahead of each visit | Yes |
| 25 | Industry and public | Honest, timely disclosure after a breach | Customer and regulator notice obligations; public statements policy | Communications step in the incident procedure | Yes |

The contract terms in this table are invented for the case study. The regulatory and standard references are real, but check the current text of each before relying on it in your own register.

## Step 6: Mark what the ISMS will not address

Three rows in the register are real requirements that the ISMS should not carry:

- **Row 6, dispute handling for end users.** Owned by product operations, with its own SLAs.
- **Row 17, equal opportunity and diversity.** Owned by HR.
- **Other product features,** such as fraud scoring rules, tracked in the product roadmap.

Each is marked "No" with a note on where it is handled. That means that when an auditor asks why dispute resolution is not in scope, the answer is already written down. It also stops those items drifting into the ISMS during later scope discussions.

## What we learned

1. **Question 4 paid for the whole exercise.** The insurer's backup-testing condition and the enterprise customer's request for a named security contact were both unwritten until someone was asked what they would expect.
2. **Several parties wanted the same thing.** The 72-hour notification window appears in the customer contracts, the NY DFS rule and GDPR. One well-designed incident procedure satisfies all three, so we built it once.
3. **Specificity is what makes it operational.** Clause numbers turned each row into something a control owner could act on and an auditor could test.
4. **Verbal requirements had to be confirmed in writing.** Two requirements from interviews were dropped until the party confirmed them by email.

## The result

After about two weeks, NorthBridge could answer the question "who depends on this ISMS, and what do they want from it?" with a **25-row register covering 14 parties.**

The next module is scope (Clause 4.3). Context shows the situation, the register shows who must be satisfied, and scope states what the ISMS covers to satisfy them. Because every row has an owner and a response, the scope statement can be defended line by line.

## Quick checklist

- [ ] 12 to 18 parties, including company-specific ones
- [ ] 8 interviews: 5 internal and 3 external proxies
- [ ] The same four questions in every interview
- [ ] Every vague statement translated into a testable requirement
- [ ] Regulation, clause and section named wherever one applies
- [ ] One row per requirement, with an ISMS response for each
- [ ] Out-of-scope requirements marked, with where they are handled
