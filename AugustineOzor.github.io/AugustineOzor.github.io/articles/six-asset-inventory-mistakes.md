# Six Asset Inventory Mistakes That Auditors Catch

*Annex A 5.9 looks simple: keep a list of your assets and who owns them. These are the six ways that list most often goes wrong, and how to fix each one.*

An asset inventory is the foundation of an ISMS. Risk assessment, control selection and evidence collection all start from it. That is also why auditors check it early. A weak inventory is easy to spot, and once they find one, they tend to look harder at everything built on top of it.

None of these mistakes is hard to avoid. Most come from treating the inventory as a paperwork exercise instead of a working record.

## Mistake 1: A server list is not an asset inventory

**What it looks like:** An export from the cloud configuration tool, handed over as the inventory.

**Why it bites:** That export lists infrastructure. It says nothing about the information the company is actually protecting. Information lives in the data, not in the servers that happen to hold it. An auditor will notice within minutes that the list has no customer records, no contracts and no business context.

**The fix:** Walk business processes, not infrastructure. For each critical process, such as onboarding, payments or payroll, ask what information is created, changed, transferred and stored at every step. The servers then show up as the places where information lives, instead of being the starting point. The 2022 edition of the standard asks for both information and the other associated assets that handle it, so both belong on the list.

## Mistake 2: SaaS tools are missing

**What it looks like:** Zendesk, HubSpot, BambooHR or similar tools hold regulated data, yet they do not appear anywhere on the inventory.

**Why it bites:** SaaS tools are where a great deal of customer and employee data now sits, and they are usually adopted by departments, not by IT. A missing SaaS tool holding regulated data is a major gap, because it means data exists that nobody is protecting or reviewing.

**The fix:** Ask the finance team. Every paid SaaS subscription appears in expense reports or on a card statement, which makes that list a reliable starting point. Cross-check it against any tools that have gone through a security review or have a data processing agreement, then add the ones that hold information.

## Mistake 3: Vendor copies are invisible

**What it looks like:** The payment processor holds a copy of your transaction data, but the inventory only lists what lives in your own cloud account.

**Why it bites:** Data that sits with a supplier is still your responsibility. If it leaks, the regulator and the customer will ask you, not the vendor. Leaving it off the inventory means nobody has asked how it is protected, how long it is kept or how it is returned or deleted.

**The fix:** Record every place the data lives, including outside your environment. For each asset, capture the primary location, backups, vendor copies and paper. Where a vendor holds a copy, link it to the supplier entry so the assurance you gain over that supplier covers it.

## Mistake 4: Owners are "teams"

**What it looks like:** An owner column that says "Engineering," "IT" or "Finance."

**Why it bites:** The control says an inventory including owners shall be developed and maintained. A team cannot make a classification decision, approve access or sign off on disposal. When an auditor asks "who owns this?" and the answer is a department, they will push back.

**The fix:** Name a human, by job title and name. Use two owner roles where they differ:

- **Data owner**, accountable for the information itself.
- **System owner**, accountable for the system holding it.

To choose the data owner, apply the "pays the price" test: who suffers in money, regulation or reputation if this data leaks, is corrupted or becomes unavailable? That person owns it, even if a more technical colleague sits closer to it.

## Mistake 5: No classification or CIA scoring

**What it looks like:** A tidy list of assets and owners with nothing about how sensitive or critical each one is.

**Why it bites:** Without classification and CIA scores, you cannot say which assets matter most, which means the risk assessment has no way to prioritise. A list without them describes what you have but not what you need to protect.

**The fix:** Make these fields mandatory for every asset:

| Field | What to record |
|---|---|
| Owner | Named data owner and system owner |
| Classification | Public, Internal, Confidential or Restricted |
| CIA scoring | Low, Medium, High or Critical for each of confidentiality, integrity and availability, with a one-sentence justification |
| Location | Primary, backup, vendor copies and paper |

The justification is what makes the score defensible. "High, because a four-hour outage stops payment processing" can be tested. "High" cannot.

## Mistake 6: Never reviewed

**What it looks like:** An inventory built 18 months ago, when the company was half its present size, and untouched since.

**Why it bites:** A stale inventory describes a company that no longer exists. New tools, new vendors and new data flows are missing, and former owners may have left. An auditor reading a document that is obviously out of date will question whether the rest of the ISMS is any more current.

**The fix:** Review it at least quarterly, and add change triggers that force an earlier look:

- a new SaaS tool is onboarded,
- a new vendor is signed,
- a new product launches,
- a new regulator comes into scope, or
- the company merges with or acquires another.

Name the review owner, usually the CISO, and tie new-system approval to an inventory entry, so the list updates as a side effect of normal work.

## A quick self-check

1. Does the list describe information and processes, or only servers?
2. Is every paid SaaS tool accounted for?
3. Are vendor copies and paper records included?
4. Does every asset have a named person as owner?
5. Does every asset carry a classification, CIA scores with reasons, and a location?
6. When was it last reviewed, and is the next review scheduled?

If any answer is no, you have found the next fix before the auditor does.

## Takeaway

A good inventory is built around information, includes what sits outside your walls, names real owners, scores what matters and stays current. Those are habits, not heavy lifting, and they make every later step of the ISMS easier to carry out and to defend.
