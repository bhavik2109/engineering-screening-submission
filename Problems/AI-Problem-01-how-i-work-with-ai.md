# How I work with AI day to day

I use GitHub Copilot and Cursor. They write a lot of my first drafts. I still own what ships, so most of my habits are about checking what comes back.

## Pair programming

I ask for a plan first and read it before any code gets written. That has saved me more than once. In one case the plan didn't account for a big file or payload, and I caught it at the plan stage. Accepting it would have meant reworking the code later.

I review every change before I accept it, and I run tests instead of trusting that something looks right.

## When I call a result ready

AI output is a draft until it clears four checks. The tests pass and I've read the diff. I've compared it against the source or the spec. A teammate has reviewed it. And I've run it in a lower environment first.

## Where I don't trust it

Security-sensitive code (authentication, tokens, secrets), data I can't verify or test, changes that touch many repos or production, and business rules. In those areas I do more of the work myself and check each step.

## What it gives me

On routine work I'm about twice as fast. It helps most with boilerplate, tests and test data, and explaining code I haven't seen before. About half the time I change what it gives me before I use it. The decisions and the review are still mine.

## Text and images

Text is enough for most code work. I add images when the input is visual, like an architecture or flow diagram, or a screenshot of an error or log that would take too long to describe.

## Rules files

I keep rules files in the project so the AI starts each session knowing the basics: project structure and coding standards, build, test and run commands, do and don't rules, and architecture and domain notes.

## Context

In a long session the model starts repeating or contradicting its own earlier code. So I start a new session for each task, open with a short summary or a plan file, and keep my prompts small and specific.

## Skills, MCP and agents

| What | What I built or used |
|---|---|
| Reusable prompts | A template for tasks I repeat, so the instructions are the same every time |
| MCP servers | Jira, GitHub, and a database or P&L data source |
| Jira agent | Reads tickets through MCP. Summarises a sprint, flags blocked or stale tickets, and groups tickets by theme or risk. I used it to prepare sprint planning and standups, and I check its output before sharing it |
| Workflow | A multi-step migration workflow, used for the server-to-cloud migration |
| Helper | A code-review or test-generation helper |
