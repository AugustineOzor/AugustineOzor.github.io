# Case Study: Building an ISO 27001 Asset Inventory in One Week

*A worked example of Annex A 5.9 for a mid-size fintech. The company, people and entries are fictional and used for illustration.*

## The situation

**NorthBridge Payments** (fictional) is a 220-person fintech preparing for ISO 27001 certification. Context, interested parties and scope are already written. Now the CISO needs an asset inventory, because the risk assessment, the control selection and the evidence plan all depend on it.

The previous "inventory" was a spreadsheet of cloud servers. It listed infrastructure, not information, and nobody could say who owned any of it.

**Goal:** a real inventory of 30 to 40 entries, each with named owners, a classification and a CIA score.
**Time:** about one week.

## Step 1: Inventory the existing data sources (30 minutes)

Before talking to anyone, we collected the raw material that already existed:

- the cloud configuration export,
- a list of SaaS tools from finance, covering anything that had gone through security review or had a data processing agreement,
- the device list from mobile device management, and
- the vendor list.

None of these is an inventory on its own. Together they are the starting list that the interviews would correct and extend.

## Step 2: Run four discovery sessions (3 hours in total)

We ran four sessions of 30 to 45 minutes, grouping functions that share systems:

1. Engineering
2. Operations and Support
3. HR and Finance
4. Sales and Marketing

Every session used the same three questions:

1. What information does your team rely on?
2. Where does it live?
3. What happens if you lose it?

The third question does double duty. The answer tells us whether an asset exists and also gives the first draft of its availability and integrity scores.

Combining the Step 1 lists (bottom-up), the interviews (inside-out) and a quick walk through onboarding, payments and payroll (top-down) gave us all three discovery methods. The interviews turned up the things no export shows: a shared drive of signed contracts, a spreadsheet of partner bank contacts, and a box of printed ID photocopies.

## Step 3: Group into useful logical units

The first draft had more than 200 lines. Nobody can own or review that.

The rule we followed: group at the level a business person would recognise. "Customer KYC records" is an asset. `kyc_records.csv`, the verification logs and the audit trail are not three assets. They are parts of one. Each group became a single row.

That brought 200-plus lines down to **36 assets**, a number a person can review in an afternoon.

## Step 4: Assign a data owner and a system owner

Every asset got named humans, not teams. We used two roles:

- **Data owner:** accountable for the information itself.
- **System owner:** accountable for the system that holds it.

To choose the data owner we applied the "pays the price" test: who suffers, in money, regulation or reputation, if this data leaks, is corrupted or disappears? That person owns it, even when someone more technical is closer to it. Where the two roles differ, we recorded both.

For example, the Head of Compliance owns the KYC records, because they answer to the regulator for what is in them, while the CTO owns the database that holds them.

## Step 5: Classify and CIA-score every asset

Each asset received:

- a **classification**: Public, Internal, Confidential or Restricted; and
- a **CIA score** of Low, Medium, High or Critical for confidentiality, integrity and availability.

Every score had a one-sentence justification tied to a regulation, a contract or an operational impact. "High" on its own is an opinion. "High, because a four-hour outage stops payment processing" is something an auditor can follow.

A sample of the finished inventory:

| # | Asset | Type | Data owner | System owner | Class. | C / I / A | Justification (short) |
|---|---|---|---|---|---|---|---|
| 1 | Customer KYC records | Information | Head of Compliance | CTO | Restricted | Critical / High / Medium | Identity documents and regulated personal data; errors affect onboarding decisions |
| 2 | Transaction ledger | Information | CFO | CTO | Restricted | High / Critical / Critical | Basis of reporting and settlement; an outage stops payments |
| 3 | Employee records | Information | Head of People | Head of People | Confidential | High / High / Low | Personal data under employment contracts and privacy law |
| 4 | Support tickets | Information | Head of Customer Support | Head of Customer Support | Confidential | Medium / Medium / Medium | May contain customer personal data |
| 5 | Source code | Information | CTO | CTO | Confidential | High / Critical / High | Intellectual property; tampering would affect every customer |
| 6 | Payment API | Software | CTO | Head of Platform | Confidential | High / Critical / Critical | Core product; downtime is revenue loss and breaches customer contracts |
| 7 | Cloud production environment | Infrastructure | CTO | Head of Platform | Confidential | Critical / Critical / Critical | Hosts the platform and all customer data |
| 8 | Employee laptops | Hardware | CISO | IT Manager | Internal | Medium / Medium / Medium | Hold cached data and credentials; managed through device policy |
| 9 | CRM platform | Software (SaaS) | Head of Sales | Sales Operations Lead | Confidential | Medium / Medium / Low | Holds prospect identifiers |
| 10 | Third-party payment processor | Service | CFO | Head of Platform | Restricted | Critical / High / Critical | Holds copies of transaction data and is a dependency for payment flow |
| 11 | Managed security monitoring | Service | CISO | CISO | Confidential | High / High / High | Monitors the production environment |
| 12 | Printed ID photocopies and contracts | Information (paper) | Head of Compliance | Office Manager | Restricted | High / Medium / Low | Regulated identity data on paper; stored in locked cabinets |

The full inventory held 36 entries in the same format, including the SaaS tools, the vendor copies and the paper records. Every row also carried **locations**, the fourth mandatory field: primary, backup, vendor copy and paper.

## Step 6: Set the quarterly review and change triggers

An inventory that is not maintained goes stale quickly. We set:

- **Review cadence:** quarterly at a minimum.
- **Change triggers:** a new SaaS onboarding, a new vendor, a new product, a new regulator, or an acquisition.
- **Review owner:** the CISO.

We also made inventory entry part of the production change process, so a new system cannot go live without an inventory record.

## Build it in a tool, not a spreadsheet

One decision mattered more than it looks. The team could have kept the inventory in a spreadsheet. Instead they entered it in a live asset register in their GRC tool, because every record there is persistent and feeds the later work: the CIA workshop, scope decisions, the risk register and the Statement of Applicability evidence. A spreadsheet is a copy that drifts out of date. A register that the rest of the program reads from stays connected to everything else.

## What we learned

1. **The raw lists got us about two-thirds of the way.** The interviews found the rest, especially the paper records and shared drives.
2. **Grouping made the inventory usable.** 36 business-level assets can be owned, scored and reviewed. 200 table-level lines cannot.
3. **Naming the owner changed behavior.** Once the Head of Compliance saw their name next to the KYC records, they started asking about retention and access, questions nobody had asked before.
4. **Vendor copies and SaaS were the biggest surprises.** Several tools holding customer personal data had never been listed anywhere.

## The result

After about a week, NorthBridge had a **36-entry inventory**, with every asset owned by a named person, classified, scored for confidentiality, integrity and availability, and located. The CISO could answer the auditor's first question, "what are you protecting and who is responsible for it?", in one view.

## Quick checklist

- [ ] Raw lists collected from cloud, SaaS, devices and vendors
- [ ] Four discovery sessions with the same three questions
- [ ] Assets grouped at a business-recognisable level
- [ ] Named data owner and system owner for every asset
- [ ] Classification and CIA score with a one-sentence justification
- [ ] Locations recorded, including vendor copies and paper
- [ ] Quarterly review, change triggers and a named review owner
- [ ] Inventory kept in a live tool that feeds risk and evidence work
