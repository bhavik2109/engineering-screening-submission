# Technical Case Study
 
This case study is written at pattern level. It contains no client names, code, or internal details.
 
---
 
## Open Banking integrations for SME customers
 
### The problem
Small businesses that bank with a UAE digital bank often use a separate accounting platform. Their accountants download bank statements by hand and upload them, again and again. We built a bank-side Open Banking platform, under Central Bank of the UAE (CBUAE) guidelines, so approved third-party platforms (TPPs) could get account data directly. The business owner consents once to an account, and after that the TPP calls our APIs on their behalf. No daily downloads, no manual uploads.
 
### Architecture
A single API gateway routes each request to one of three services: consent, account information, or payments. Keycloak validates tokens. A webhook service pushes events back to the TPP. MongoDB stores consents, account data, and payment data, and the account and payment services call the bank's core systems. Services run on Kubernetes, deployed with Helm. Datadog covers metrics, ELK covers logs, and alerts reach the on-call engineer in Slack.
 
### Technical design
**Authentication and consent.** The consent screen is bank-hosted and uses the OAuth 2.0 authorization code flow with PKCE. Access tokens last about 180 seconds; refresh tokens last 365 days.
 
**TPP authentication.** TPPs authenticate with client credentials, mutual TLS, and signed JWTs.
 
**Consent model.** A consent is active, expired, or revoked, and scopes are enforced on every API call. Consents live in MongoDB because they carry optional fields and don't fit a rigid schema.
 
**APIs.** Accounts, balances, transactions, and payments. Transaction history is paginated, and payment history can be filtered.
 
**Webhooks.** TPPs get events they can't poll for, such as a failed payment. The same mechanism carries lending status updates ("application under process", "application approved") for the bank's Lending-as-a-Service product.
 
### The hard parts
**Consent expiry.** We started with one-month consents. They kept expiring, so customers re-approved constantly, which defeated the automation. Within the CBUAE guidelines we extended consent to 365 days, with a fresh approval after a year.
 
**A session that ended early.** The Keycloak session behind the 365-day refresh token expired sooner than expected. I built a proof of concept and read the Keycloak documentation closely, and found the fix: adding the `offline_access` scope.
 
**Data protection.** The guidelines require personal and TPP data to stay inside the bank's environment. That shaped where services ran and what each API could return.
 
### The result
It took about a year and a half to build. We shipped it and integrated 9 partners.
 
### What I took from it
In a regulated product, the rules are part of the design. And when a platform behaves oddly, a small proof of concept plus the official docs beats guessing.
 