# Problem 3: A release went live with an authentication step switched off

## Business problem

In an Open Banking platform, the authentication and consent step is how a customer approves a third-party platform (TPP) to use their account. If that step is skipped, requests can go through without the customer's approval being checked. This is a security and compliance risk, not a cosmetic bug.

## What happened

A new release went to production. A feature flag controlled an authentication step, and the new release had that flag's default set to off. With the flag off, the step was skipped. The release stayed live for a few hours before the post-release smoke test caught the problem. We worked out the window from the deployment time and the rollback time.

## How we found it

The post-release checks, run by QA, caught it. The smoke test showed the step was not being applied.

## How I investigated

| Check | What I found |
|---|---|
| Application logs | The step was being skipped |
| New config against the previous release | The flag's default had changed to off |
| Config across environments | The value differed from the other environments |
| Reproduced in a lower environment | Same behaviour with the same config, so the flag was the cause |

## Was anyone affected

Only test traffic hit the release during that window. No real customer requests went through without the step. The security and compliance team reviewed the logs for the window and signed off.

## Fix

| Step | What I did | Why |
|---|---|---|
| 1 | Rolled back the release | Fastest way back to a known good state |
| 2 | Fixed the flag's default in the config | The release itself was fine, and the problem was one config value |
| 3 | Redeployed with the corrected config | |

I worked with QA, the platform team, the product owner and the release manager, and the security and compliance team.

## Root cause

The default value of the flag in the new release was off. Nothing in the release process checked flag values before going live.

## Prevention

| Change | Why |
|---|---|
| Config check added to the release checklist | Flag values are read and confirmed before every release |
| Smoke test improved | It now exercises the step that was switched off |
| Safe flag defaults, reviewed in code review | A new or changed default is looked at by a second person |

## What I took from it

The smoke test saved us, but only after a few hours. That is too late for a security step. The better place to catch a bad default is earlier, in code review and the release checklist, which is what the changes above do. A flag that guards authentication should also fail safe, so a missing or wrong value means the step stays on.
