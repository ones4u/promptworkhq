---
title: "Secrets management pricing in December 2026: Doppler free for 3 users then $8 each, Infisical $20 per identity, Bitwarden $6 a user, AWS $0.40 a secret — what 20 secrets and 100,000 reads cost"
description: "A micro-SaaS with 20 API keys and 100,000 secret reads a month can store them for $0 on Doppler's, Infisical's or Bitwarden's free tiers, $0.30 on Azure Key Vault, $1.11 on Google Secret Manager or $8.50 on AWS Secrets Manager. Here are the plan prices and unit rates we read from the vendors' own pricing pages on 27 December 2026, with worked monthly and annual costs for a solo developer, a five-person team and a 20-person team."
slug: secrets-management-pricing-december-2026-doppler-infisical-bitwarden-aws-azure-key-vault-google-secret-manager
date: 2026-12-27
tags: secrets management, Doppler, Infisical, Bitwarden, AWS Secrets Manager, Azure Key Vault, Google Secret Manager, pricing, December 2026
---

**A micro-SaaS usually has the same secret problem: a dozen or more API keys — database URLs, Stripe keys, email tokens, OAuth secrets — spread across `.env` files in three environments.** The tools that fix it price in two completely different ways. **Per-seat platforms** (Doppler, Infisical, Bitwarden Secrets Manager) charge per user or per identity and include your secrets. **Cloud key vaults** (AWS Secrets Manager, Azure Key Vault, Google Secret Manager) charge almost nothing per seat and instead bill per secret, per version or per API call.

Those two models cross over at different points. For **one developer with 20 secrets and 100,000 reads a month**, the per-seat tools cost **$0** (all three have a free tier) while the cloud vaults cost **$0.30 to $8.50**. For a **20-person team that needs SSO, access control and audit logs**, the per-seat tools cost **$120 to $420 a month** while cloud vaults still charge **$15 to $65** — but you build the access control and audit trail yourself, and logging and rotation glue are billed separately by your cloud provider.

Every price below was read from the vendor's own pricing page on **27 December 2026** (checked 2026-12-27). All figures are USD as published, before tax; worked totals are our own arithmetic.

## The plans side by side

| Vendor | Free tier | Entry paid plan | Team / advanced plan | Enterprise |
| --- | --- | --- | --- | --- |
| **Doppler** | Developer: **free for 3 users**, then **$8 per extra user/month** | Same Developer plan | **Team $21 per user/month** (14-day free trial) | Custom (on-prem or cloud) |
| **Infisical** | Free: **up to 5 identities**, unlimited projects, 100+ integrations | **Pro $20 per identity/month**, billed annually (save 13%) | **Advanced $40 per identity/month**, billed annually | Custom |
| **Bitwarden Secrets Manager** | Free: unlimited secrets, sharing, machine accounts, **up to 3 projects** | **Teams $6 per user/month**, billed annually | **Enterprise $12 per user/month**, billed annually | Custom |
| **AWS Secrets Manager** | No standing free tier (new AWS accounts get up to $200 in credits from 15 July 2025) | **$0.40 per secret/month** + **$0.05 per 10,000 API calls** | — | — |
| **Azure Key Vault** | Vaults free; operations billed | **$0.03 per 10,000 operations** (secrets and standard keys) | HSM-backed keys from $1 per key/month | Dedicated HSM pools |
| **Google Secret Manager** | **6 active secret versions** free, **10,000 access operations** free, 3 rotation notifications free per month | $0.06 per extra active version-month; **$0.03 per 10,000** extra access operations | Rotation notifications $0.05 each after 3 | — |

What the paid tiers add (as listed on the pages):

- **Doppler Team** adds change requests, SAML SSO, identity-based authentication, role-based access controls, environment-scoped roles, 90-day activity logs, automatic secret rotation, service accounts, config inheritance, trusted IPs and priority support (comparison table: 500 users, 250 projects, 15 environments, 100 configs per environment, 100 config syncs). Team add-ons: custom roles, user groups and extra integration syncs are **+$9 per seat per month each**. The page's headline is that "AI agents and non-human identities ride free".
- **Infisical Pro** adds access controls, secret rotation, SAML SSO, 30-day audit logs, secret versioning, point-in-time recovery and 3 honey tokens; **Advanced** adds dynamic secrets, SOC 2 Type II, custom roles, SSO/MFA enforcement, 90-day audit logs, temporary access, 10 honey tokens and higher rate limits. Environments: 3 on Free, 6 per project on Pro, 12 on Advanced; secret syncs: 10 / 25 / 50. Pro and Advanced include a 14-day free trial.
- **Bitwarden Teams** adds unlimited secrets and projects, up to **20 machine accounts**, event logs and user groups; **Enterprise** adds up to **50 machine accounts**, granular access control, passwordless SSO, SCIM, account recovery and self-hosting.

## Cloud vault unit rates in detail

**AWS Secrets Manager** — $0.40 per secret per month; $0.05 per 10,000 API calls. Creating a new version (for example when rotating) is not charged. The page's own example: 15 secrets and 4,040 calls cost $6.00 + $0.02 = **$6.02 a month**.

**Azure Key Vault** — no per-secret fee at all. Every authenticated REST API call is one operation: secrets operations cost **$0.03 per 10,000** (create/update, get, list); software-protected keys are also $0.03 per 10,000 (RSA 2048); advanced key types (RSA 3072/4096, ECC) are $0.15 per 10,000. HSM-protected keys exist only in the Premium tier: RSA 2048 **$1 per key per month** plus $0.03 per 10,000 operations; advanced key types $5 per key/month for the first 250 (falling to $0.40 above 4,000) plus $0.15 per 10,000. Certificate renewals are $3 each; scheduled key rotation is $1 per rotation; a Managed HSM pool (Standard B1) is **$3.20 an hour**.

**Google Secret Manager** — the first **6 active secret versions** per billing account each month are free; beyond that a version costs **$0.000082192 an hour**, which the page's example rounds to **$0.06 per version-month**. Access operations: first 10,000 free, then **$0.03 per 10,000**. Rotation notifications: first 3 free, then $0.05 each. Destroyed versions and management operations (create, destroy, change state) are free. The page's example: 250 active versions + 50,000 accesses + rotation notifications = **$15.76**. An automatic replication policy is billed as one location; user-managed replication to three locations bills each replica.

## Worked cost: a solo micro-SaaS with 20 secrets and 100,000 reads a month

| Option | Monthly | Annual | What you get |
| --- | --- | --- | --- |
| Doppler Developer (1 user) | **$0** | $0 | Free for 3 users; 10 projects, 4 environments, 5 config syncs, 3-day logs |
| Infisical Free | **$0** | $0 | 5 identities, unlimited projects, 3 environments, 10 secret syncs |
| Bitwarden Secrets Manager Free | **$0** | $0 | Unlimited secrets, 3 projects, machine accounts, 2FA |
| AWS Secrets Manager | **$8.50** | $102.00 | 20 × $0.40 = $8.00 + 10 × $0.05 = $0.50 |
| Azure Key Vault | **$0.30** | $3.60 | 100,000 ÷ 10,000 × $0.03 = $0.30 (no per-secret fee) |
| Google Secret Manager | **$1.11** | $13.32 | (20 − 6) × $0.06 = $0.84 + 9 × $0.03 = $0.27 |

At this size the free tiers of all three per-seat tools win outright; among the cloud vaults, AWS is more than seven times the cost of Google and about 28 times Azure's, because AWS charges per secret while the other two charge per operation.

## Worked cost: a 5-person team with 50 secrets and 1 million reads a month

| Option | Monthly | Annual | Notes |
| --- | --- | --- | --- |
| Doppler Developer (5 users) | **$16** | $192 | 3 users free + 2 × $8 per additional user |
| Doppler Team (5 users) | **$105** | $1,260 | 5 × $21 |
| Infisical Pro (5 identities, annual) | **$100** | $1,200 | 5 × $20 |
| Infisical Advanced (5 identities, annual) | **$200** | $2,400 | 5 × $40 |
| Bitwarden Teams (5 users, annual) | **$30** | $360 | 5 × $6 |
| AWS Secrets Manager | **$25.00** | $300.00 | 50 × $0.40 = $20.00 + 100 × $0.05 = $5.00 |
| Azure Key Vault | **$3.00** | $36.00 | 1,000,000 ÷ 10,000 × $0.03 |
| Google Secret Manager | **$5.61** | $67.32 | 44 × $0.06 = $2.64 + 99 × $0.03 = $2.97 |

Here the picture flips: **Bitwarden Teams at $30 a month is about the same as AWS Secrets Manager ($25) once you add the logging and rotation automation AWS leaves to you, and far less than Doppler Team ($105) or Infisical Pro ($100)** — but Bitwarden's per-user price applies to every user who needs access, while Doppler's Developer plan covers 5 users for $16 as long as you can live with its limits (10 projects, 4 environments, 10 configs per environment, 5 config syncs, 3 days of activity logs).

## Worked cost: a 20-person team with 100 secrets and 5 million reads a month

| Option | Monthly | Annual | Notes |
| --- | --- | --- | --- |
| Doppler Team (20 users) | **$420** | $5,040 | 20 × $21 |
| Infisical Pro (20 identities, annual) | **$400** | $4,800 | 20 × $20 (machine identities also count as identities) |
| Bitwarden Teams (20 users, annual) | **$120** | $1,440 | 20 × $6 |
| Bitwarden Enterprise (20 users, annual) | **$240** | $2,880 | 20 × $12; up to 50 machine accounts, SSO, SCIM |
| AWS Secrets Manager | **$65.00** | $780.00 | 100 × $0.40 = $40.00 + 500 × $0.05 = $25.00 |
| Azure Key Vault | **$15.00** | $180.00 | 5,000,000 ÷ 10,000 × $0.03 |
| Google Secret Manager | **$20.61** | $247.32 | 94 × $0.06 = $5.64 + 499 × $0.03 = $14.97 |

At this scale, the cloud vaults' usage bill is still small relative to per-seat pricing. What the cloud bill does **not** include on the page: identity management, audit logging, secret rotation automation, and the engineering time to wire them together. Every self-serve per-seat plan above bundles rotation, logs and access control at some tier; AWS's own example of a "production-scale web application" uses 15 secrets and 4,040 calls — $6.02 — but the rotation that calls the API is a separate service you pay for.

## Break-even notes

- **Infisical Pro vs Free:** Free covers 5 identities; the sixth identity on Pro costs $20 a month, so a solo project with a database and a CI machine account can stay free longer than the user count suggests.
- **Doppler:** the free tier covers 3 users; each extra user is $8 a month on Developer, so 4 users cost $8 and 5 cost $16 (the Developer comparison table allows up to 25 users). Team at $21 per user only makes sense once you need SSO, 90-day logs or change requests — at 3 users that is $63 a month.
- **Bitwarden:** Teams is $6 per user a month (annual). It includes unlimited secrets and projects — the Free plan caps projects at 3 — so a team paying for Teams is buying project count, machine accounts and logs, not storage.
- **Azure vs AWS:** Azure has no per-secret charge, so a vault with many rarely-read secrets (100 secrets, 10,000 reads a month = $0.03) is far cheaper than AWS ($40.00 + $0.05). Azure's HSM keys ($1 per key/month) and rotation ($1 per rotation) are the paid extras.
- **Google's free allowance is counted in versions, not secrets.** Every rotated version that stays enabled counts as an active version, so a secret with 10 live versions consumes 10 of the allowance.

## Notes and discrepancies

- **Doppler's own page gives two user caps.** The Developer plan card says "Free for 3 users $8/mo per additional user", while the comparison table lists 25 users for Developer and 500 for Team. We treat 3 free users + $8 each thereafter as the billing rule and 25 as the developer cap.
- **Infisical shows annual prices only.** Pro ($20) and Advanced ($40) are marked "Billed annually — save 13%"; the monthly price is not shown on the page we read. Infisical also counts machine identities in its "identities" number, so CI service accounts consume the same 5 free or paid identities as people.
- **Google's pricing table wording is easy to misread.** "0 month to 6 month $0.00 / 6 month and above $0.000082192 per hour" is a **6-version free allowance**, not a time limit: the page's own example applies $0.06 per version-month to every version above six.
- **AWS has no standing free tier for Secrets Manager.** The page says new AWS customers get up to $200 in credits from 15 July 2025, with a 6-month free plan and 12 months to use the credits.
- **Azure Key Vault has no per-secret monthly fee.** That is why 20 secrets with no reads cost $0 on the pricing page — the bill is purely per 10,000 operations.
- **HashiCorp Vault is not in the table.** The HashiCorp pricing page we read on 27 December 2026 listed HCP Terraform plans and a $500 HCP trial credit; it showed no public list price for Vault, so Vault is sold through sales and cannot be compared on unit rates.
- **Currencies and taxes.** All prices are USD, exclusive of taxes. Azure adds that prices are estimates converted at London closing rates, and that actual prices vary by agreement.

## Sources

- Doppler, [Pricing](https://www.doppler.com/pricing) — Developer free for 3 users then $8/user/month, Team $21/user/month with 14-day trial, Enterprise custom, add-ons $9/seat/month each, comparison limits; checked 2026-12-27.
- Infisical, [Pricing](https://infisical.com/pricing) — Free up to 5 identities, Pro $20/identity/month billed annually (save 13%), Advanced $40/identity/month billed annually, Enterprise custom, environments/sync limits, 14-day trial; checked 2026-12-27.
- Bitwarden, [Secrets Manager](https://bitwarden.com/products/secrets-manager/) — Free (unlimited secrets, 3 projects, machine accounts), Teams $6/user/month, Enterprise $12/user/month, annual USD billing; checked 2026-12-27.
- AWS, [Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/) — $0.40 per secret per month, $0.05 per 10,000 API calls, free Tier credits from 15 July 2025, worked examples; checked 2026-12-27.
- Microsoft Azure, [Key Vault pricing](https://azure.microsoft.com/en-us/pricing/details/key-vault/) — secrets operations $0.03/10,000, certificate renewals $3, HSM-protected keys $1/key/month and tiers, key rotation $1, Managed HSM pool $3.20/hour; checked 2026-12-27.
- Google Cloud, [Secret Manager pricing](https://cloud.google.com/secret-manager/pricing) — 6 free active versions, $0.000082192/hour per version-month ($0.06), 10,000 free access operations then $0.03/10,000, rotation notifications $0.05, worked example $15.76; checked 2026-12-27.
- HashiCorp, [Product pricing](https://www.hashicorp.com/en/pricing) — HCP Terraform plans and $500 HCP trial credit; no public Vault list price shown; checked 2026-12-27.

## Related guides

More micro-SaaS stack pricing: [Micro-SaaS running costs, three stacks](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/), [Authentication pricing December 2026](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/), [Managed database pricing December 2026](/blog/managed-database-pricing-december-2026-supabase-neon-planetscale-mongodb-atlas-turso-cockroachdb/), [PaaS hosting pricing December 2026](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/) and [LLM gateway pricing December 2026](/blog/llm-gateway-pricing-december-2026-openrouter-portkey-cloudflare-vercel-litellm/).
