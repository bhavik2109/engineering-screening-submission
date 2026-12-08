# Technical Case Study
 
This case study is written at pattern level. It contains no client names, code, or internal details.
 
### Summary
I took over technical ownership of an Open Banking platform for a UAE digital bank halfway through the programme, after the original Technical Lead and Delivery Head left. Over about a year and a half we integrated 9 partners, and consents grew from about 10 to about 1,000. Three things were mine: the payment idempotency design, the partner onboarding process, and the fix for a production session issue that hit about 80 to 90 customers.
 
**Stack:** Java 17, Spring Boot, Spring Cloud, Kafka, MongoDB, Keycloak, Kubernetes and Helm, Azure CI/CD, Datadog, ELK.
 
### The problem
Small businesses that bank with this bank often keep their books in a separate accounting platform, and their accountants upload bank statements by hand. We built a bank-side platform, under Central Bank of the UAE (CBUAE) guidelines, so approved third-party platforms (TPPs) could pull account data directly. The business owner gives consent once, and from then on the TPP calls our APIs on their behalf.
 
### Architecture
The platform is Spring Boot microservices on Kubernetes, deployed with Helm through an Azure CI/CD pipeline. An API gateway handles routing and rate limiting and passes each request to the consent, account information, or payment service. Keycloak validates tokens, MongoDB holds consents, account data, and payments, and a webhook service sends events to TPPs. For monitoring we used Datadog, ELK with Kibana, and Slack alerts.
 
```
 TPP
  |  HTTPS + token
  v
 API GATEWAY <---------> KEYCLOAK
  |
  +--> Consent service ---+
  +--> Account service ---+--> MongoDB
  +--> Payment service ---+
            |
            +--> Core banking
            +--> Webhook service --> TPP
```
 
### What I led
Originally we created each TPP's client ID and secret by hand in the Keycloak dashboard. That doesn't scale, so I moved it to the Keycloak API behind a Postman collection, open only to the bank's internal team inside its own network. The same collection assigns scopes. I also wrote a reusable onboarding document. Every partner followed the same path: onboard on the sandbox and test our APIs, then get production access once the client had approved and the bank and the TPP had signed their agreement.
 
Then a production issue. Some TPP calls started failing with "session not active", because Keycloak had ended the session behind the refresh token. About 80 to 90 customers at one client were affected. I built a proof of concept and found that the `offline_access` scope fixed it. We tested in QA, then in the sandbox with the client, and only then went to production. That resolved it.
 
### Design decisions
Consent runs on a bank-hosted screen using the OAuth 2.0 authorization code flow with PKCE. Access tokens last about 180 seconds and refresh tokens 365 days, so an exposed token is only useful briefly, though it means more refreshes. TPPs connect over mutual TLS and also authenticate with client credentials and signed JWTs.
 
We stored consents in MongoDB because they carry optional fields and don't fit a rigid schema. The cost is less enforcement from the database, so the services check consent state (active, expired, revoked) and scope on every call.
 
For payments, I designed idempotency and the error codes into the API contract. A TPP that retries after a timeout never creates a second payment. We also handled core banking being unavailable after a valid request.
 
```
TPP sends payment
(token + idempotency key)
        |
        v
Gateway validates token, checks scope
        |
        v
Duplicate key?
  yes --> return original result
  no
        |
        v
Payment service --> core banking
        |                |
        | ok             | unavailable
        v                v
 result to TPP     clear error code
        |
        v
Webhook event to TPP
```
 
Services talk to each other through Kafka, and the webhook service tells TPPs about failed payments and lending status changes. The trade-off is eventual consistency: the TPP finds out the final status by event.
 
I set the logging approach: every create, update, and delete is logged, with a line before and after each core banking call, so we could see where a request stopped. Together with better error handling, that cut incident resolution time by about 50%. After one production issue we also tuned thread pool sizes.
 
Patterns we used: API gateway, repository, strategy (payment types and lending products), builder and DTO mapping, circuit breaker with retry, publish-subscribe, and idempotent receiver.
 
### Results
Consents grew from about 10 to about 1,000, and account transaction history calls from around 50 to 4,000-5,000 a day. Personal and TPP data stayed inside the bank's environment, as the guidelines require. I also mentored junior developers through code reviews.
 