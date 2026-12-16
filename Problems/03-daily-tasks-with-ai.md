# Daily work with AI

I use GitHub Copilot and Cursor through my working day. Here is what I use them for, and how I make sure I can trust what comes back.

## What I use it for

Standup and sprint prep. A Jira agent reads the tickets through MCP and summarises the sprint, so I walk into standups and planning already prepared. Prep used to take about an hour and now takes about 15 minutes. That is my own before-and-after comparison.

Tests. I write tests and test data with a skill that keeps the AI on my context. It takes about half the time, going by a comparison of similar tasks before and after.

Debugging. I work through logs and error screenshots with it. Once it helped me narrow down where a slow call came from.

Code review and unfamiliar code. I use it to review changes and to explain code I haven't seen before.

## Skills I build before I code

I have been building skills for about a year, across several Java projects. I started because I kept repeating the same prompts, and because I wanted new team members to get productive faster. Before that, everyone prompted the AI their own way.

In Java work, I build the skills first. The Java skill tells the AI how I want things done: project structure, naming and layering, how tests are written (structure, mocking, naming), which libraries and versions to use, and how to handle errors and logging. When I start coding, the AI stays on that context and writes test cases the way I would, instead of guessing. The same skill files run in Cursor and in Copilot.

I also built a security skill. It looks for injection and weak input validation, secrets in code, vulnerable dependencies, and authentication and authorisation mistakes. It has caught missing validation on an API input, a hard-coded value or secret, and an outdated dependency with a known issue. The one I remember best was a new API that had no access check yet. The skill flagged it, and I added the check before the API went to review.

The skills don't always get followed. Once the AI ignored the rule on which library or version to use. That is one reason I read the diff before I accept anything.

## Checking what comes back

A passing test proves nothing, so I check. I look for edge cases and failure paths, and I break the code on purpose to see the test fail. The tests go through code review like any other code, and the build reports coverage.

Whatever the task, I treat the output as a draft. I read the diff or the text, run the tests where there are tests, and check the Jira summary myself before it goes to anyone.

## With my team

I share rules files and prompt templates, and I mentor junior developers on using AI well. Five to six people on the team now use the same skills and rules. The team uses Copilot, and I add my own extras on top.
