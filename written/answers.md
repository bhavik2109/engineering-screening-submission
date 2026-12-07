# Written Answers

## 1. An unconventional route taken in my experience

**Stepping into a role I was never hired for**

On a Banking-as-a-Service integration programme for a UAE digital bank, our Technical Lead and then our Delivery Head both left, one after the other. Normally you'd hire replacements. Nobody was hired, so the work landed on me.

Before he left, the Technical Lead handed over the platform and also the parts that weren't code: talking directly to clients during integrations, gathering requirements alongside the Product Owner, and helping partners when something broke. Delivery came to me too, meaning getting the product to the Product Owner and the bank.

I had never done client-facing work at that level. So I started with one client's communication, then took on more clients, then the delivery. The hardest part was building that confidence while real partners were waiting on me.

We delivered 9 partner integrations. Along the way I learned to work across countries, languages and cultures, with colleagues and partners from the UAE, Saudi Arabia, Ukraine, Russia, Singapore and Japan. The biggest lesson: owning something means doing the work around the code too.

## 2. A time I focused intensely to complete a task

**Migrating 193 repositories to the cloud before the deadline**

Alongside my feature work on a banking project, I was assigned to lead the migration of 193 repositories from GitHub Enterprise Server to GitHub Enterprise Cloud. The deadline was fixed, and there was a catch: many repositories had credentials committed in their git history. Even after the credentials were moved out of the code, the old values were still visible in history. So each repository needed cleaning, and its credentials moved to environment-level secrets, before it could move.

Doing that by hand, one repository at a time, wouldn't have met the deadline. So I wrote scripts, with GitHub Copilot's help. They listed the repositories and rewrote history to strip the sensitive values, and then a workflow moved each cleaned repository to the cloud. I kept at it until all 193 were done, and finished before the deadline.

GitHub workflows were new to me; my earlier experience was on Azure, so I learned them by doing. The bigger lesson: on a large, repetitive task, working harder isn't the answer. Build something that does it reliably.

## 3. Joining a new project with a lot of context to absorb

**Joining a live regulatory reporting platform at a bank**

The platform was several services talking to each other over Kafka. Trades came in from upstream systems, our services enhanced them, and sent them back upstream. There was also file processing: files came from cloud storage, got saved to the database, and were cached in Redis so later reads skipped the database. It was a lot to take in, in a domain where mistakes are expensive.

I started with people and purpose, not code. I collected the existing documents and asked the team how things worked. Then I asked my managers to set up short knowledge-transfer sessions with the engineers, QA and the business analysts. Together they gave me three views of one system: how the pieces fit, what the business needs from them, and how testing is done.

Only then did I read the code and run the services locally to watch how the APIs and services behaved. Requirements and business context came first, the code second. After that I started picking up Jira tickets and delivering them.

My first delivered ticket was the turning point. Seeing my work in production, in real regulatory reporting, gave me confidence. I stopped feeling like the new person and started feeling like part of the team.
