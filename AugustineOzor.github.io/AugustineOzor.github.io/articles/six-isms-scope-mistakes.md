# Six Scope Mistakes That Fail Audits

*The ISMS scope is the most-audited document in an ISO 27001 program. These are the six ways it most often goes wrong, and how to fix each one.*

An auditor reads your scope statement before almost anything else. It tells them what the certificate covers and where to dig. That makes it the document where mistakes are found fastest, and where they cost the most, because a wrong scope sends a wrong signal through the risk assessment, the Statement of Applicability and every control you implement afterwards.

None of these six mistakes needs deep expertise to avoid. They need honesty and a little discipline.

## Mistake 1: Convenient exclusions

**What it looks like:** The messiest part of the business is left out to make certification easier. "We exclude customer support." "We exclude the marketing CRM." "We exclude the legacy payments product."

**Why it fails:** Auditors spot this quickly because the exclusion does not pass the dependency test. Customer support handles personal data. The CRM holds prospect identifiers. The legacy product shares infrastructure with the new one. Once the auditor finds one, they start doubting everything else in the document.

**The fix:** Apply the dependency test to every exclusion by asking: *does the ISMS depend on this for any security outcome?* If it does, it is in scope. Put the messy part inside the boundary and deal with it properly.

## Mistake 2: "Not applicable" without justification

**What it looks like:** An exclusions list that says only "not applicable," or a bare list of names with no reasoning.

**Why it fails:** An exclusion with no written reason cannot be defended, and an unexplained exclusion is itself a finding.

**The fix:** Every exclusion gets a written reason that names which of the three legitimate categories applies:

1. **A separate legal entity** with its own ISMS, operations and regulator.
2. **A non-dependent activity** that does not touch the information assets in scope.
3. **A future or pre-launch product** not yet in production, with a note that it will be added at launch.

If an exclusion does not fit one of these, treat that as a sign it probably should not be an exclusion.

## Mistake 3: Forgetting suppliers

**What it looks like:** A scope that describes only what the company runs itself, with no mention of the cloud provider, the SaaS tools, the managed security monitoring service or the payment processor.

**Why it fails:** Clause 4.3 requires you to consider interfaces and dependencies with other organizations. If you rely on a supplier for a security outcome, it cannot vanish from the picture just because someone else operates it.

**The fix:** Add a dependencies section that names every supplier the ISMS relies on. You can state that you do not operate them directly, but you must show how you gain assurance over them, through due diligence, contract terms, audit rights and monitoring. Typical entries are:

- the cloud provider (Annex A 5.23),
- the payment processor and other suppliers holding your data (Annex A 5.19),
- the managed SOC or monitoring provider, and
- HR and other SaaS tools holding employee or customer records.

## Mistake 4: Scope by department instead of by information

**What it looks like:** "The ISMS covers the IT department."

**Why it fails:** Information does not respect the org chart. Customer data flows through sales, support, engineering and finance. A scope drawn around one team leaves the actual risk outside the boundary and tells the auditor nothing about what is protected.

**The fix:** Scope by what you protect, not who sits where. Describe the information assets, the business processes and the systems, and cover all six scope dimensions:

| Dimension | Question |
|---|---|
| Products and services | Which offerings are covered? |
| Business processes | Which core workflows are inside? |
| Information assets | Which data is covered? |
| Locations | Which physical and cloud locations? |
| People | Which functions, teams and contractors? |
| Technology | Which systems, networks and vendors? |

Teams can still be named, but as part of the "people" dimension, not as the definition of scope.

## Mistake 5: Unsigned, undated scope

**What it looks like:** A scope document with no approval, no date and no owner.

**Why it fails:** Without top management's signature and a date, the scope is just the implementer's opinion. Clause 5 expects leadership to own the ISMS, and an unsigned scope suggests they do not. An undated one also makes it impossible to tell which version the audit is supposed to test.

**The fix:** Have the CEO or top management sign it, stamp the date, and state the review cadence in the document itself. A simple approval block is enough:

> Approved by: Chief Executive Officer
> Date: [date]
> Next review: [date], or earlier on a change trigger

## Mistake 6: Scope frozen forever

**What it looks like:** A scope written for the first certification audit and never opened again, while the company launches products, enters new markets and acquires other businesses.

**Why it fails:** The ISMS then protects the company as it used to be. New systems and data sit outside the boundary without anyone deciding they should, and the next surveillance audit finds the gap.

**The fix:** Review the scope at least once a year, and add change triggers that force an earlier review:

- a new product or major feature going live,
- entry into a new region or regulatory regime,
- an acquisition or divestment,
- a significant change of supplier, hosting or office location.

Tying this to management review keeps it from being forgotten.

## A quick self-check

1. Does every exclusion pass the "does the ISMS depend on this?" test?
2. Does each exclusion have a written reason tied to one of the three legitimate categories?
3. Are all dependent suppliers named?
4. Is the scope drawn around information, processes and systems, not departments?
5. Is it signed, dated and given a review date?
6. When did it last change, and does it still match the business?

If any answer is no, you have found the next thing to fix before the auditor does.

## Takeaway

Most scope failures come from the same instinct: making the job look smaller than it is. Auditors are trained to spot that. A scope that is honest, specific, supplier-aware, signed and kept up to date is also the one that is easiest to defend, and it gives everything built on top of it a firm base.
