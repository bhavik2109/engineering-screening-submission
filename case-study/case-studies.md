# Technical Case Studies

These case studies are written at pattern level. They contain no client names, code, or internal details.

---

## Open Banking integrations for SME customers

### The problem
Small businesses that bank with a UAE digital bank often use a separate accounting platform. Their accountants download bank statements by hand and upload them to the accounting system, again and again. We were asked to remove that step. The goal was a bank-side Open Banking platform, built under Central Bank of the UAE (CBUAE) guidelines, that lets approved third-party platforms (TPPs) get account data directly.

### The design
The business owner logs in once and consents to one account. After that, the TPP calls our APIs for account details and transaction history on the customer's behalf. No daily downloads, no manual uploads.

The consent flow runs on a bank-hosted screen built on OAuth 2.0. The customer signs in there and approves access. The same consent model covers payments.

Webhooks cover events a TPP can't poll for. If a customer's payment fails partway through, the TPP gets a notification. Lending updates use the same mechanism, such as "application under process" or "application approved", for the bank's Lending-as-a-Service product.

### The hard parts
Consent expiry was the first. We started with one-month consents. They kept expiring, so customers had to re-approve constantly, which defeated the point of automating. Within the CBUAE guidelines, we extended consent to 365 days. After a year, the customer approves again, so the security model stays intact.

Data protection was the second. The guidelines require personal data and TPP data to stay strictly inside the bank's environment, never exposed outside. That shaped where services ran and what each API could return.

### The result
It took about a year and a half to build. We shipped the product and integrated 9 partners.

### What I took from it
In a regulated product, the rules are part of the design. They aren't paperwork you add at the end.

---

## AI-assisted development: Cursor and MCP proofs of concept

### Context
I worked on an old enterprise application written in Java 6, with a UI built in RichFaces. The client wanted the UI moved to Vaadin. Around the same time, the organisation was trying out AI tools for development, and I got to try them on real work.

### Using Cursor on a real migration
I didn't know RichFaces or Vaadin. Rather than learn both before starting, I used Cursor to do the migration and spent my effort on prompts: describing what each screen did and what the Vaadin version should look like.

I showed the result to the client and it went to their QA environment. About 70% behaved as expected on the first deployment. The remaining 30% we fixed over the next iterations. For a framework I'd never used, in little time, that was a decent start.

This was a hands-on trial on a real task, not a benchmark. It showed me the tool is good at getting a working first version fast, and that a first version isn't a finished one.

### MCP proofs of concept
I built a proof of concept with the Model Context Protocol (MCP). An MCP server sits in front of a set of APIs, and the model decides which API to call for a question. On a sample trading platform I asked "what is my P&L?", and the model picked the right API, fetched the data and answered.

We also connected Jira through MCP internally. From the chat, a developer could list their tasks, change a ticket's status, update its fields, add comments, and do other routine ticket operations without opening Jira.

### What I took from it
AI shortens the path into unfamiliar technology a lot. MCP is useful when you want a model working with your own systems and not just general knowledge. Either way, someone still has to check what comes out.
