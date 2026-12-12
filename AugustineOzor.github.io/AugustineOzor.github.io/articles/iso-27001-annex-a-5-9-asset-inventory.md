# ISO 27001 Annex A 5.9: How to Build a Real Information Asset Inventory

*Most companies fake it with a server list. A real inventory is the foundation that makes every later workshop on risk, controls and evidence actually work.*

If your asset inventory is weak, you will feel it in every phase of the ISMS that follows. Risk assessment has nothing solid to assess. Control selection has no reason behind it. Evidence collection has no target. Annex A 5.9 sits near the start of the controls for exactly this reason, and auditors read it closely.

## What Annex A 5.9 actually requires

The control is called *Inventory of information and other associated assets*. Its wording is short: an inventory of information and other associated assets, including owners, shall be developed and maintained.

In plain English, that means three things: a list, a named owner for every item on it, and a commitment to keep it current. It is not optional and not a nice-to-have. It is an Annex A control that is almost always applicable and heavily audited.

The 2022 edition widened the phrase on purpose.

- **Information assets** are the data itself.
- **Other associated assets** are the systems, devices, locations, people and processes that handle that data.

Both belong on the inventory. A list of servers covers only the second half.

## The six asset types

For a typical fintech or SaaS company, the inventory covers six kinds of asset:

| Type | Examples |
|---|---|
| Information and data | KYC records, the transaction ledger, employee records, support tickets, source code, intellectual property |
| Software and applications | Payment API, merchant portal, Zendesk, HubSpot, BambooHR, internal tools |
| Hardware and infrastructure | Cloud production environment, employee laptops, owned network equipment, printers, mobile devices |
| Services | Outsourced SOC, third-party payment processor, identity verification, cloud regions |
| People | Key engineers, compliance staff, SOC analysts (some methodologies include them, others handle them through HR controls) |
| Facilities | Office locations, datacenter cages if you have any, document storage |

Whichever approach you take to people, write down the decision so an auditor can see it was deliberate.

## Every asset needs a single named owner

"The team" is not an owner. "IT" is not an owner. An owner is a named person, identified by job title and name. That person makes the calls on CIA scoring, classification, access decisions, retention and disposal.

Each asset typically has two kinds of owner:

- **Data owner:** accountable for the information itself. For example, the Head of Compliance owns KYC data because they are accountable for what is in it.
- **System owner:** accountable for the system that holds the data. For example, the CTO owns the PostgreSQL database instance that stores the KYC data.

A useful check is the **"pays the price" test.** The right data owner is the person who pays the price, in money, regulation or reputation, if the data leaks, is corrupted or becomes unavailable. It is their job, their budget, their career. That is who should own it, not the nearest technologist.

## How to actually find your assets

No single method finds everything, so use three.

1. **Top-down (process walk).** For each critical business process, such as onboarding, payments or payroll, walk through every step and ask: what information is created, modified, transferred and stored here?
2. **Bottom-up (system scan).** Pull lists from your cloud configuration service, SaaS admin consoles, mobile device management and vendor management tools. Tag the ones that hold information.
3. **Inside-out (interviews).** Spend about 30 minutes with each function head asking what data they rely on and where it lives.

Use all three. An inventory built from a single method routinely misses around 30% of assets, because each method has its own blind spots. Process walks miss shadow tools, scans miss paper, and interviews miss things people have stopped noticing.

## The four fields every asset needs

At a minimum, record these for each asset:

1. **Owner.** Data owner and system owner, both named.
2. **Classification.** Public, Internal, Confidential or Restricted.
3. **CIA scoring.** A rating of Low, Medium, High or Critical for confidentiality, integrity and availability, with a short justification for each.
4. **Location.** Every place the asset lives: primary, backup, vendor copies and paper.

The justification matters as much as the score. "High" with no reason is an opinion. "High, because an outage of more than four hours stops payment processing" is something an auditor can follow.

Here is one worked row, using a fictional company:

| Field | Entry |
|---|---|
| Asset | Customer KYC records |
| Type | Information |
| Data owner | Head of Compliance |
| System owner | CTO |
| Classification | Restricted |
| Confidentiality | Critical: contains identity documents and regulated personal data |
| Integrity | High: errors would affect onboarding decisions and reporting |
| Availability | Medium: delays slow onboarding but do not stop payments |
| Locations | Production database, encrypted backups, identity verification vendor copy |

## Six reasons inventories turn out weak

1. **A server list called an inventory.** It lists infrastructure, not information. An auditor catches this within minutes.
2. **Hidden SaaS.** Zendesk, HubSpot or BambooHR may hold regulated data and be missing from the list. That is a major gap.
3. **Invisible vendor copies.** Your payment processor holds a copy of your transaction data. That copy is still your responsibility and belongs on the inventory.
4. **Forgotten paper.** Printed contracts, photocopied IDs and audit binders are all covered. Annex A does not stop at the screen.
5. **Owners who are teams.** The auditor wants a named human.
6. **Never reviewed.** An inventory written 18 months ago, when the company had 60 people, does not describe a company with 200.

## Keeping the inventory alive

Review it at least quarterly. Also trigger a review when something changes:

- a new SaaS tool is onboarded,
- a new product launches,
- a new vendor is signed,
- a new regulator comes into scope, or
- the company merges with or acquires another.

The best safeguard is to make inventory entry part of the process. Every new system that goes into production should automatically create an inventory record, so the list stays current without anyone having to remember.

## A quick checklist

- [ ] Covers both information assets and other associated assets
- [ ] All six asset types considered, with a decision recorded on people
- [ ] Built with all three discovery methods
- [ ] Every asset has a named data owner and system owner
- [ ] Classification, CIA scoring with justification, and location recorded
- [ ] SaaS tools, vendor copies and paper records included
- [ ] Reviewed quarterly, with triggers for change

## Takeaway

The inventory is not paperwork to get past the audit. It is the list that every later phase draws on: you assess risk on these assets, pick controls to protect them and gather evidence that the controls work. Do it properly once, with named owners and all three discovery methods, and the rest of the ISMS becomes much easier to build and defend.
