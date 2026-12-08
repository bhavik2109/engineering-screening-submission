# Technical Case Study: Open Banking Platform for a UAE Digital Bank
 
This case study is written at pattern level. It contains no client names, code, or internal details.
 
## 1. Overview
 
I took over technical ownership of an Open Banking platform for a UAE digital bank halfway through the programme, after the original Technical Lead and Delivery Head left. Over about a year and a half we integrated 9 partners, and consents grew from about 10 to about 1,000.
 
**Stack:** Java 17, Spring Boot, Spring Cloud, Kafka, MongoDB, Keycloak, Kubernetes and Helm, Azure CI/CD, Datadog, ELK.
 
## 2. The problem
 
Small businesses often keep their books in a separate accounting platform, and accountants upload bank statements by hand. Under Central Bank of the UAE (CBUAE) guidelines, we built a bank-side platform so approved third-party platforms (TPPs) could get account data and initiate payments directly. The business owner consents once, and the TPP then calls our APIs on their behalf.
 
## 3. Architecture
 
```mermaid
flowchart LR
  TPP["TPP"] -->|"HTTPS + token"| GW["API gateway"]
  GW <--> KC["Keycloak"]
  GW --> CS["Consent service"]
  GW --> AS["Account service"]
  GW --> PS["Payment service"]
  CS --> DB[("MongoDB")]
  AS --> DB
  PS --> DB
  PS --> CB["Core banking"]
  PS --> WH["Webhook service"]
  WH -->|"events"| TPP
```
 
Spring Boot microservices on Kubernetes, deployed with Helm through Azure CI/CD. The gateway handles routing and rate limiting. Monitoring uses Datadog, ELK with Kibana and Slack alerts.
 
## 4. Key decisions
 
| Decision | Reason | How implemented |
|---|---|---|
| Bank-hosted consent with PKCE | A stolen code is useless alone | OAuth 2.0 authorization code flow with PKCE on Keycloak |
| Short access tokens, long refresh tokens | A leaked token is only useful briefly | Access about 180 seconds, refresh 365 days |
| Mutual TLS plus client credentials | The bank must know exactly which TPP is calling | Client and bank certificates, signed JWTs |
| MongoDB for consents | Optional fields, no rigid schema | Services enforce consent state and scope on every call |
| Idempotent payments | A retry must never create a second payment | Idempotency key, a repeat returns the original result |
| Kafka and webhooks | Status can change after the API call returns | Events published, TPPs notified (eventual consistency) |
| Traceable logging | Incidents were slow to diagnose | Every create, update and delete logged, with a line before and after each core call. Resolution time fell by about 50% |
 
```mermaid
flowchart TD
  A["TPP sends payment<br/>token + idempotency key"] --> B["Gateway validates token<br/>and checks scope"]
  B --> C{"Duplicate key?"}
  C -->|"yes"| D["Return original result"]
  C -->|"no"| E["Payment service"]
  E --> F["Core banking"]
  F -->|"ok"| G["Result to TPP"]
  F -->|"unavailable"| H["Clear error code"]
  G --> I["Webhook event to TPP"]
```
 
**Patterns:** API gateway, repository, strategy, builder and DTO mapping, circuit breaker with retry, publish-subscribe, idempotent receiver.
 
## 5. Results
 
Consents grew from about 10 to about 1,000, and transaction history calls from around 50 to 4,000-5,000 a day. Personal and TPP data stayed inside the bank's environment, as the guidelines require. Numbers are approximate.
 
## 6. My contribution
 
| Area | What I did |
|---|---|
| Ownership | Took over technical ownership and client communication after the leaders left |
| Partner onboarding | Replaced manual Keycloak setup with a Postman collection (internal network only) and wrote a reusable onboarding document. Every partner followed one path: sandbox, client approval, signed agreement, production |
| Payments | Designed idempotency and the error codes in the API contract |
| Production issue | "Session not active" errors hit about 80 to 90 customers at one client. I built the proof of concept that showed the `offline_access` scope fixed it, then tested in QA, then in the sandbox with the client, then production |
| People | Set the logging approach and mentored junior developers through code reviews |
 