# Moving 193 repos from GitHub Enterprise Server to GitHub Enterprise Cloud

## The job

We had to move 193 production repos from GitHub Enterprise Server to GitHub Enterprise Cloud. Each one came with its full git history, branches and tags, pipelines and CI config, and access, teams and permissions. The deadline was about two months, and the move took more than one.

## Where AI came in

I used GitHub Copilot to build the shell script that did the move. It wrote the first version, then added error handling and retries, and a log with a per-repo report. When I wasn't sure about a GitHub API or command, I asked it to explain. It didn't get anything significant wrong, just small things I fixed as I went.

## How I kept it safe

I started with a read-only dry run, so I could see what the script would do before it changed anything. Then I ran it on one or a few repos. A teammate reviewed the script before it touched production. After that I moved repos in batches of about 20, so a bad batch would cost 20 repos, not all 193. Once the migration was done, I compared source and target to prove the move was complete instead of assuming it.

## What turned up

Secrets. All 193 repos had them in their git history: credentials in config files, tokens or API keys in old commits, and usernames and passwords in scripts. A secret-scanning tool found them. Before moving each repo, I rewrote its history with a cleaning tool to remove and mask the sensitive data. The exposed credentials were rotated or revoked, depending on the credential.

Git LFS. About 10 to 25 repos failed because they used it. LFS data moves separately from the repo, and in these repos it was more than 20 GB, mostly large CSV data files. Those needed manual fixes.

## What AI changed

I finished before the deadline, and I would not have without AI. By hand it would have taken far longer. I'd say AI saved much more than half the time. What it didn't do was decide how to roll out, what to check, and what to do with the repos that failed.
