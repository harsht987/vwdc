# ADR-001: Customers, families and plans

**Status:** Proposed
**Date:** 30 December 2026
**Deciders:** VWDC owner, project lead

## Context

VWDC keeps leads and clients in Excel. The new CRM must show a customer, their family, and every policy or SIP with its reference number and expiry. One health policy often covers several family members. Renewals must reach the right staff member, or Admin if that person is inactive.

How existing products handle this:

- Oracle Siebel Insurance groups contacts into a household and shows their policies and accounts together, partly to find cross-sell opportunities. ([Oracle](https://docs.oracle.com/cd/G30562_01/books/InsuranceSIA/c-About-Managing-Households-agc1028187.html))
- Less Annoying CRM links family members to each other. It covers both cases: separate policies per person, and several people on one policy. ([Less Annoying CRM](https://www.lessannoyingcrm.com/blog/how-to-use-lacrm-as-an-insurance-agent))

## Decision

Store each person once, group people into a family, and store each plan once with a list of the people it covers.

| Record | Holds |
|---|---|
| Person | Name, mobile, date of birth, KYC status, source, assigned staff |
| Family | The group, its main customer, and each member's relation to that customer |
| Plan | Product, company, reference no., amount, dates, status, nominee |
| Plan cover | Which people a plan covers |
| Renewal | Old plan, new plan, date, staff member |

## Options considered

| | A. Family as text on the customer | B. Linked people, plans with a cover list (chosen) | C. Every member is a separate customer |
|---|---|---|---|
| Effort | Low | Medium | Low |
| One policy for several people | No | Yes | Duplicated |
| Family total is correct | No | Yes | No, shared policies count twice |
| Member can become a customer later | Re-entry needed | Yes | Yes |

## Trade-offs

Option B needs more tables and a clear way to link people. In return, a shared policy has one reference number, one premium and one renewal call. A and C are quicker to build but give wrong totals or duplicate calls.

## Consequences

- **Easier:** family view, cross-sell gaps, correct yearly amount, one renewal per policy.
- **Harder:** importing Excel, because family links must be confirmed by a person.
- **Revisit:** SIP instalment tracking, claims, commission, and customers who belong to two families.

## Limits of the demo

The demo links people by name and keeps data only until the page is refreshed. The real system must use record IDs, a login for each user, and access checks on the server.

## Next steps

1. [ ] Get a sample of VWDC's Excel columns with personal data removed
2. [ ] Confirm the product list and which products expire
3. [ ] Agree who may see and edit family details
4. [ ] Decide whether an inactive staff member's customers wait with Admin or move automatically
