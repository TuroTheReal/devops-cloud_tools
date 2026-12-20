# Quote no. [no.]

> ⚠️ These templates follow **French law** (you invoice from France); only the language is English. French legal mentions are kept verbatim.
> **Why this doc:** your priced offer which, once signed **"bon pour accord"** (binding acceptance, literally "approved for agreement"), **becomes the contract**. The starting point of the cycle.
> Commercial proposal (descriptive quote): page 1 gives the decision (prices, total, deposit), the next pages the detail (scope, deliverables, schedule), the last page the commitment (amounts recalled and signature).
> **Once signed "bon pour accord", it has contractual value: it IS the contract.** Take care with the excluded scope and the acceptance criteria, that is what prevents disputes.
> ⚠️ Not legal advice. The required mentions depend on your status (micro-enterprise, VAT) and the type of client (B2B/B2C): check the current rules on service-public.fr / URSSAF (see `SOURCES.md`).
> **Work on a copy, never on this file.** `cp devis.md ~/Documents/clients/x/quote-2026-001.md`, then fill the copy.
> Replace the `[placeholders]`. Keep the sections you need, delete the rest. Leave the `>` lines: they never reach the PDF. Nor do the `<!-- saut de page -->` lines: `md2pdf.sh` turns them into page breaks.
> **Two PDFs, signed in the same electronic signature request**, a mandatory signature on each:
> 1. this quote: `scripts/utils/md2pdf.sh quote-N.md`;
> 2. the contractual terms: frozen CGV of the version in force (filled copy, e.g. `cgv-v1.0.md`, never the blank template), filled data processing agreement, signature page (`acceptation.md`), separated by page breaks: `{ cat cgv-v1.0.md; printf '\n<!-- saut de page -->\n\n'; cat dpa-N.md; printf '\n<!-- saut de page -->\n\n'; cat acceptation-N.md; } > terms-N.md`, then `scripts/utils/md2pdf.sh terms-N.md`.
> `md2pdf.sh` warns if any placeholder a client would see is left.

| Provider | Client |
| --- | --- |
| [name], [legal status], SIRET [no.] | [company name], SIREN [no.] |
| [address] | [address] |
| [email] | Represented by [name, position] |

> Client SIREN: delete it if it has none (unregistered association, private individual). Never a phone number: contact by email only.

- **Date:** [DD/MM/YYYY] · **Valid until:** [DD/MM/YYYY] ([30] days)
- **Offer:** [infrastructure / website redesign / AI environment setup] (chapter [A, B or C] of part 2 of the CGV)
- **Purpose:** [the mission in one or two lines]

## Summary

> One line per billed item, short label: the detail (content, trigger, consideration for a rate) goes in the scope (§2). An option taken is an `Option: …` line; an item included or offered keeps its line, with "included" or "offered" as price.
> Infrastructure mission billed by the day: replace the table with `| Service | Quantity | Unit price excl. VAT | Total excl. VAT |`.

| Service | Price excl. VAT |
| --- | --- |
| [service] | [€] |
| **Total** | **[€]** |

[VAT mention]

**Payment schedule**

| Instalment | Amount |
| --- | --- |
| Deposit (acompte) of [40]% on signature | [€] |
| Balance, [on acceptance / before going live / before the installation call] | [€] |

Payment by bank transfer, within 15 days of the invoice date.

> The schedule follows the offer's chapter of the CGV (part 2). Always write "acompte" (deposit), never "arrhes" nor nothing: under French law, an advance payment not qualified counts as arrhes (service-public F10978), which the client can forfeit to walk away.

### Possible options, not included in the total

> Fill in or delete: what the client can add later, priced now. An option read at decision time sells better than a follow-up three months on.

| Option | What it adds | Price excl. VAT |
| --- | --- | --- |
| [option] | [what it adds] | [€] |

## 1. Context and objectives

> Fill in: the client's problem and what the mission must solve.

## 2. Scope included

> Fill in: what is covered, broken down finely enough to leave no ambiguity. Every line of the summary has its detail here.

- [Work package / feature 1]
- [Work package / feature 2]

## 3. Scope excluded

> Fill in: what is not included. The list that prevents the most disputes. Any addition goes through an avenant (contract amendment).

- [Out of scope 1]
- [Out of scope 2]

## 4. Third-party costs

Third-party costs needed for the mission, in particular hosting, domain names, licences and subscriptions, **remain the Client's and are taken out in the Client's name**. The Provider does not advance them.

Any on-site travel, if requested, is a separate line in the summary.

## 5. Deliverables

> Fill in: per deliverable, what it is, its format, who validates it and within what lead time.

| Deliverable | Format | Validated by | Approval lead time |
| --- | --- | --- | --- |
| [deliverable] | [e.g. Git repo + doc] | [client] | [e.g. 8 business days] |

## 6. Acceptance criteria

> Fill in: measurable definition of "done" per deliverable. This is what is checked at acceptance.

- [Criterion 1, verifiable]
- [Criterion 2, verifiable]

## 7. Prerequisites and limits

> Fill in: what the mission assumes on the client's side, access, environments, data, point of contact. If this changes, the estimate changes.

- [Prerequisite / dependency on the client's side]

## 8. Schedule

> Fill in: milestones, dates or lead time, and blocking dependencies.

| Milestone | Date / lead time | Dependency |
| --- | --- | --- |
| [milestone] | [date] | [depends on …] |

## 9. Conditions

- **Modification:** any change of scope is the subject of a signed avenant (contract amendment, article 1193 of the French Civil Code).
- **Contractual terms:** the general terms of sale (CGV), **version [1.0] dated [DD/MM/YYYY]** (part 1 and the chapter of the offer named at the top), and the data processing agreement (article 28 GDPR) are part of the contract. They are attached in the document "Contractual terms of quote no. [no.]", signed together with this quote. The CGV carry in particular acceptance, warranty, **assignment of intellectual property on payment in full**, the liability cap, late payment penalties and sensitive data (§16 bis).
- **Artificial intelligence:** the Provider uses an artificial intelligence service on the code, the configuration, the Client's public content and the information provided to frame the mission. It sends it none of the Client's logs, databases, exports or mailboxes, unless authorised on the signature page of the contractual terms.

> **Citing the CGV version is essential**: it is what proves which one was accepted.

<!-- saut de page -->

## Bon pour accord (binding acceptance)

- **Total amount:** [€] excl. VAT ([VAT mention])
- **Deposit of [40]% due on signature:** [€]
- **Balance:** [€], [due when]

The Client accepts this quote, together with the general terms of sale (version [1.0] dated [DD/MM/YYYY]) and the data processing agreement (article 28 GDPR) attached in the contractual terms of quote no. [no.].

**Client:** [company name], represented by [name, position]

**Date:**

**Signature**, preceded by the words "Bon pour accord":

> The three amounts repeat those of the summary, with no other calculation: one calculation, two displays.
> You do not sign: your quote sent is the offer, the client's signature the acceptance (article 1113 of the French Civil Code). Keep the sending email as proof.
> **Sign remotely** (email or electronic signature), never at the client's premises: a quote signed on site with a professional employing 5 people or fewer, for a service outside its main activity, gives it 14 days to withdraw (art. L.221-3 of the French consumer code).

<details>
<summary><b>Mandatory FR mentions, checklist</b> <i>(check according to B2C / B2B and your status)</i></summary>

Source: service-public F31144 (see `SOURCES.md`). **Required** for a consumer / personal-services client; **strongly recommended** in B2B.

- [ ] Quote date
- [ ] Provider: name, legal status, address, SIREN/SIRET (French business registration numbers)
- [ ] Client: name, address
- [ ] Detailed description of each service
- [ ] Breakdown: quantity/hours, hourly or fixed price per line
- [ ] VAT rate + **total excl. VAT and incl. VAT** (or exemption mention, see below)
- [ ] Breakdown of ancillary costs (excl. VAT / incl. VAT)
- [ ] Offer validity period
- [ ] Date / lead time for execution or delivery
- [ ] Advance payment qualified as an **acompte** (deposit), with its amount
- [ ] **Micro-enterprise under franchise de TVA (VAT exemption for small businesses):** prices excl. VAT + the mention **"TVA non applicable, article 293 B du CGI"** (VAT not applicable, article 293 B of the French Tax Code).
- [ ] Keep a copy **≥ 1 year**.

_Note: the handwritten mention "devis reçu avant l'exécution des travaux" (quote received before the work was carried out) is a **construction/building-works** rule, not required for an intellectual/software service. A signed "bon pour accord" is enough._

</details>

<details>
<summary><b>Example (generic, to delete)</b></summary>

**Mission:** setting up a CI/CD pipeline + monitoring for the [X] app.

- **Summary:** CI/CD pipeline €3,500, infrastructure as code staging + prod €1,500, dashboards and alerts €1,000, total €6,000 excl. VAT.
- **Payment schedule:** 40% deposit on signature (€2,400), balance on acceptance without reservations (€3,600), payment within 15 days.
- **Scope in:** GitHub Actions pipeline (lint/test/build/deploy), Terraform infrastructure as code (staging + prod), dashboards + alerts.
- **Scope out:** application development, data migration, 24/7 on-call (→ see separate maintenance contract).
- **Acceptance criterion:** a push to `main` deploys to staging in < 10 min, documented rollback tested once, an alert firing on a load test.
- **Micro-enterprise:** "TVA non applicable, article 293 B du CGI" (VAT not applicable, article 293 B of the French Tax Code).

</details>
