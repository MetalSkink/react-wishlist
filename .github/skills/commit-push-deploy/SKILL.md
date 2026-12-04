---
name: commit-push-deploy
description: Commit the intended changes using this repository's "pu DDMM" message format, push the current branch, then deploy the Vite site to GitHub Pages.
---

# Commit, push, and deploy

Use this workflow when the user asks to publish the current changes by committing, pushing, and deploying this repository.

1. Inspect `git status` and the recent commit subjects. Do not include unrelated user changes. If the intended changes are unclear or unrelated changes cannot be safely kept out of the commit, stop and ask.
2. Run the project build with `npm run build`. Do not commit, push, or deploy if it fails.
3. Stage only the intended files, then create a commit whose subject follows the existing format: `pu DDMM`, with the local calendar day and month as two digits each (for example, `pu 0312` on December 3). Do not add a year or change the prefix.
4. Push the current branch with `git push`. If the push fails, stop; do not deploy an unpushed commit.
5. Deploy with `npm run deploy`. The package script builds the site and publishes `dist` to the `gh-pages` branch. If deployment fails, report the failure without retrying with a different or force-push command.
6. Report the commit subject and whether push and deployment succeeded.

Never use `git add .`, rewrite history, force-push, or deploy when the user asked only for a commit or push.
