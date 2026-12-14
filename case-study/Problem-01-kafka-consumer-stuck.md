# Problem 1: Webhook events stopped for about a day because a Kafka consumer got stuck

## Business problem

Third-party platforms (TPPs) using our Open Banking payments API depend on webhook events to learn that a payment failed or was cancelled, and why. If those events stop, a TPP can show a customer the wrong payment status. We also post the same events to a Slack channel, so the team can see why payments fail.

## What happened

The consumer that sends these events got stuck, in both sandbox and production. Events stopped for about a day. We noticed because the Slack messages for failed and cancelled payments stopped arriving. No TPP had complained yet, so we caught it first.

## How I investigated

| Check | What I saw |
|---|---|
| Consumer lag | Kept growing, so the consumer was not keeping up with the topic |
| Pod logs | Errors and exceptions, including a max poll interval exceeded message |
| Consumer group | Rebalance and "member left group" logs |
| Thread dump and call timings | Slow or failing calls to Slack or the TPP endpoint |

## Root cause

The consumer spent too long processing a batch because outbound calls were slow. That went past the poll timeout, so Kafka dropped the consumer from its group and it stopped consuming. Lag grew until we restarted it.

## Immediate fix

I restarted the service pod. The consumer recovered and the service went back to normal. Events were delayed, not lost, and they were delivered after the restart. To check, I compared the failed and cancelled payments against the events that were delivered.

## What I changed afterwards

| Change | Why |
|---|---|
| Consumer lag alert | We find out from an alert, not because Slack went quiet |
| Timeout and retry limit on outbound calls | One slow endpoint can no longer hold the consumer |
| Smaller batch size, poll timeout kept | One batch fits inside the poll timeout |
| Slow outbound call moved off the polling thread | A slow endpoint no longer holds the consumer |
| Dead-letter topic | One bad message cannot block the ones behind it |
| Liveness probe tied to the consumer | Kubernetes restarts a stuck pod by itself |

I worked on this with the product owner and the platform team.

## Permanent fix

A restart clears the symptom. To stop a stuck consumer coming back, the fix has to cover four layers.

| Layer | Permanent fix | Why it holds |
|---|---|---|
| Processing | Keep the consumer loop fast. Do the slow outbound call (Slack, TPP webhook) off the polling thread, or in small batches that always finish inside the poll timeout | A slow endpoint can no longer push the consumer past the poll timeout |
| Failure handling | Bounded retries with backoff, then move the message to a dead-letter topic | One bad or slow message cannot block the ones behind it |
| Detection | Alert on consumer lag growth and on rebalance count, not only on errors | We hear about it in minutes, not a day |
| Recovery | A liveness probe tied to consumer activity, so Kubernetes restarts a stuck pod by itself | The manual restart becomes automatic |

## Why I did not just raise the timeout

Raising the poll timeout was the quick fix. The catch is that a consumer that is really stuck then takes longer to get noticed. So I kept the timeout and cut the batch size instead, and added the lag alert so we would not be waiting on the timeout to find out.

## What I took from it

Nothing alerted us for about a day, and the restart itself took minutes. The real gap was monitoring, so the lag alert did more for us than the restart did.
