# Business Model: Campus Transit OSS

## 1. Overview
Campus Transit OSS is a shuttle tracking API and mobile client for Nigerian
universities. This document compares two ways to make it financially sustainable
while keeping it open source.

## 2. Strategy A: Open-Core
**Free (open source):** core tracking API, basic mobile client, documentation.
**Paid (commercial license):** analytics dashboard, SSO with the university
portal, admin and audit logs, multi-campus management, priority support.

- Pros: strong community growth, universities can try it free, revenue from
  enterprise features.
- Cons: hard to decide which features are free vs paid; a company could fork
  the free core; revenue grows slowly at first.
** my view ** At FUT Minna, students would use the tracking app for free, while the school management would pay for the admin dashboard and usage reports. This works because the university can test it first before spending money.
## 3. Strategy B: Managed SaaS Hosting
Universities pay a yearly fee and we host, update and support the platform.

- Pros: steady recurring income; universities need no technical team.
- Cons: hosting costs (servers, data) in a country with power and internet
  challenges; needs reliable support staff; data protection duties under the
  Nigeria Data Protection Act 2023.
**my view**"Hosting for universities is risky because of power cuts, unstable internet and the high cost of servers paid in dollars. We would also need to protect student data properly
## 4. Comparison
| Factor | Open-Core | Managed SaaS |
|---|---|---|
| Revenue | Licenses for premium features | Yearly hosting and support fees |
| Startup cost | Low | Higher (servers, support) |
| Community growth | Strong | Moderate |
| Risk | Forks of the free core | Downtime and data protection |
| Fit for Nigerian universities | Good for tight budgets | Good for schools with no IT team |

## 5. Protecting IP
- Release the core under **Apache-2.0** (permissive, patent protection) or
  **AGPLv3** (stops companies from hosting it closed-source without sharing).
- Keep premium modules in a separate repository under a commercial license.
- Register the project name and logo as trademarks to stop confusing copies.
- Use a Contributor License Agreement or DCO so ownership of contributions is clear.

## 6. Community trust
- Publish a public roadmap and decisions in the open.
- Keep core features free, and never move existing free features behind a paywall.
- Follow the Code of Conduct and respond to issues and security reports quickly.
- Be clear about pricing and about how student data is handled.

## 7. Recommendation
Start with **Open-Core** for low cost and fast adoption, then add **managed
hosting** as an optional paid service for universities without IT teams.
This combines community growth with steady income.
**why i chose this** i chose open-core because It costs little to start, with no servers needed at first
