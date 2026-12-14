# Problem 2: A production service stopped responding because its thread pool filled up

## Business problem

Third-party platforms (TPPs) call the account information service of our Open Banking platform for account and transaction data. When it stops responding, TPPs cannot show their customers balances or transactions. A single request can end in a call to core banking, and the service ran its work on a thread pool.

## What happened

In production, an alert came through on Slack and Datadog. From outside, the service had stopped responding. It was unresponsive for under 30 minutes, and during that time TPP requests timed out or failed.

## How I investigated

I started with the logs and metrics to see when it began and what was happening around it. Then I took a thread dump to see what the threads were doing.

The metrics showed active threads at the pool maximum, the request queue and latency climbing, and core banking response time rising.

The dump showed every thread in the pool busy, with new requests queued behind them. The busy threads were waiting on core banking calls.

## Root cause

Our service made too many calls, some of them repeated, to core banking, and those calls were slow. The threads sat waiting on them, the pool filled up, and new requests had no free thread to run on. The service looked dead, although it was only waiting.

## Fix

| Change | Why |
|---|---|
| Resized the thread pool | New size set on the DevOps and platform team's rule of thumb |
| Added caching for the repeated core banking calls | Account data is cached with a TTL of 5 seconds, so it stays close to real time while fewer calls reach core banking and fewer threads sit waiting |
| Set a 2 second timeout on the core banking calls | A slow call can't hold a thread for long |
| Added monitoring and alerts | We find out earlier next time |

## Effort and result

The outage itself was short. We got the service back by scaling out more pods. The full fix, including the pool, caching, timeouts and alerts, took a day or two from the alert, mostly because the caching needed development and testing. After the change I watched active threads and latency in Datadog, and the service stayed stable.

## Why I did not just make the pool bigger

A bigger pool lets more calls reach core banking at the same moment. If core banking is already struggling, that can make things worse. So I paired the new pool size with timeouts, so the pool stays big enough for normal load without piling more work onto core banking.

## What I took from it

The pool being too small was the visible problem. The repeated calls that kept it busy were the real one, so caching and timeouts did more for us than the bigger pool did.
