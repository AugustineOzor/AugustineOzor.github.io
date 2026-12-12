# ISO 27001 Clause 4.3: How to Determine the ISMS Scope

*Draw the boundary once, draw it honestly, and the rest of the program has something solid to stand on.*

If you ask an auditor which document they read most closely, the answer is the scope statement. It tells them what the certificate covers, where to look, and what to challenge. Get it right and the rest of the program flows. Get it wrong and you are in trouble in one of two ways. Too narrow, and the certificate is meaningless. Too broad, and you never finish. Either way, you end up redoing it under audit pressure.

## What Clause 4.3 actually asks for

The standard says the organization shall determine the boundaries and applicability of the ISMS to establish its scope. In doing so it must consider:

- **(a)** the external and internal issues from Clause 4.1,
- **(b)** the requirements of interested parties from Clause 4.2, and
- **(c)** the interfaces and dependencies between activities performed by the organization and those performed by other organizations.

The scope must also be available as documented information.

In plain English: draw a clear boundary around your ISMS, based on your context, your interested parties and your dealings with other organizations, and write it down.

A good mental model is a perimeter drawn on a map of the company. Inside the perimeter, the ISMS protects, audits and certifies. Outside it, things are legitimately out, with a documented reason. The boundary is where the auditor focuses every later question.

## Six dimensions of a scope statement

A real scope statement draws the boundary across six dimensions. If one is missing, the scope is vague.

| Dimension | The question it answers |
|---|---|
| Products and services | Which offerings are covered? |
| Business processes | Which core workflows are inside? |
| Information assets | Which data is covered? |
| Locations | Which physical sites and cloud environments? |
| People | Which functions, teams and contractors? |
| Technology | Which systems, networks and vendors? |

Most weak scope statements describe two or three of these and leave the rest to assumption. Auditors do not accept assumptions.

## The dependency rule

Clause 4.3(c) is where many organizations get caught. It tells you to consider interfaces and dependencies. In practice that means: if the ISMS relies on something for a security outcome, you cannot simply wave it away because you do not operate it.

Some typical examples:

- **A third-party payment processor** that holds copies of transaction data belongs in scope as a supplier (Annex A 5.19).
- **A managed SOC provider** monitoring your environment belongs in scope as a supplier.
- **Your cloud account** belongs in scope as a cloud service (Annex A 5.23).
- **A human resources SaaS tool** that manages employee records belongs in scope as a vendor.

A simple test helps. For every "out of scope" claim, ask: **does the ISMS depend on this for any security outcome?** If the answer is yes, it cannot be excluded. You can say plainly that you do not operate it directly, but you must show how you gain assurance over it, through supplier due diligence, contract terms, audit rights and monitoring.

## What you can legitimately exclude

Some exclusions are perfectly defensible. Three categories come up most often.

1. **Separate legal entities.** A subsidiary with its own ISMS, its own operations and its own regulator can sit outside the boundary. Document where the entity boundary lies.
2. **Non-dependent activities.** A line of business that does not touch the information assets in scope, such as the software for physical retail stores in a fintech that also happens to run shops.
3. **Future products and pre-launch capabilities.** Anything not yet in production can be left out, with a note that it will be added at launch.

Every exclusion needs a written justification in the scope statement. Writing "not applicable" and nothing else is a finding waiting to happen.

## What a scope statement looks like on paper

A strong scope statement runs one or two pages and has four parts:

1. **Inclusions**, covering all six dimensions explicitly.
2. **Exclusions**, each with a written justification.
3. **Dependencies**, naming the third parties, cloud providers and vendors that are in scope as suppliers.
4. **Approval**, a dated signature from the CEO or top management.

Here is a short, fictional example of how the pieces read together:

> **Scope of the ISMS (illustrative)**
> The ISMS of ExampleCo covers the design, operation and support of its small-business payments platform, including account onboarding, payment processing and customer support. It covers all customer and employee personal data and transaction records processed by the platform, hosted in the company's cloud environment and operated from its two offices. It applies to all employees and to contractors with access to production systems, and to the production network, identity provider, source code repositories and supporting tools.
> **Exclusions:** the pre-launch lending product (not yet in production, to be added at launch).
> **Dependencies:** the cloud provider, the card payment processor and the managed monitoring provider are in scope as suppliers and are assured through the supplier security process.
> **Approved by:** Chief Executive Officer, dated.

## The most common failure: the convenient exclusion

By a wide margin, the number one scope failure is excluding the messiest part of the business to make certification easier. Auditors spot it quickly because the exclusion does not pass the dependency test. Typical examples:

- **"We exclude customer support."** But support handles regulated personal data, so it cannot be excluded.
- **"We exclude the marketing CRM."** But the CRM holds prospect data, including identifiers, so it cannot be excluded.
- **"We exclude our legacy payments product."** But it shares infrastructure with the new product, so it cannot be excluded.

Convenience-driven exclusions tend to be caught in the first audit, and they can turn into a public challenge to your certification. The honest approach is cheaper in the long run: put the messy part in scope and deal with it.

## Why scope shapes everything downstream

Scope is not a standalone document. It sets off a chain of decisions:

- Scope determines which information assets enter the risk assessment.
- The risk assessment determines which Annex A controls are applicable and go into the Statement of Applicability.
- The Statement of Applicability determines which controls you implement and produce evidence for.

If the scope is wrong, every link in that chain is wrong with it. That is why it pays to spend the time on this step.

## A quick checklist

- [ ] All six dimensions are addressed explicitly
- [ ] Every exclusion has a written justification
- [ ] Each exclusion has passed the "does the ISMS depend on this?" test
- [ ] Suppliers and cloud providers the ISMS relies on are listed as dependencies
- [ ] The statement is traceable to your context (4.1) and interested-party register (4.2)
- [ ] Top management has approved and dated it
- [ ] The statement is available as documented information

## Takeaway

Context tells you the situation. Interested parties tell you who must be satisfied. Scope states what the ISMS covers in order to satisfy them. With all three in place, the Clause 4 foundation is complete, and you can write a scope statement that stands up line by line in front of an auditor.
