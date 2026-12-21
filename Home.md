Welcome to the cascade-mac wiki!

## Cascade for Mac

Cascade keeps a coding task’s worktree, agent, terminal, and diff together. Use this wiki for project context and design decisions that help contributors understand how Cascade works.

[Get Cascade](https://github.com/alexcding/cascade-mac/releases/latest) · [Setup guide](https://github.com/alexcding/cascade-mac#connect-your-tools) · [Open issues](https://github.com/alexcding/cascade-mac/issues) · [Contributor guide](https://github.com/alexcding/cascade-mac/blob/main/AGENTS.md)

## Start a task from an issue

1. Open **New Task** with **⌘N** and choose a project.
2. Paste a GitHub issue link. Choose the base branch and start Claude Code, Codex, or a shell.
3. Inspect the changes in **Diff**. Run the checks that cover the change before opening a pull request.

Keep the acceptance criteria on the issue and attach verification results to the pull request. That gives the next contributor a direct path from the original problem to the fix.

## Project context

| Area | What to know |
| --- | --- |
| Mac app | SwiftUI and AppKit provide the workspace. Start with the [native app guide](https://github.com/alexcding/cascade-mac/blob/main/macos/README.md). |
| GitHub and Jira | The Rust backend refreshes local snapshots. A screen can display cached results while a refresh runs. See the [backend design](https://github.com/alexcding/cascade-mac/blob/main/docs/BACKEND-ARCHITECTURE.md). |
| Terminal and chat | A terminal’s Chat view displays its existing conversation. A separate Chat tab can use the same worktree with its own conversation. |
| Recovery | See [data recovery](https://github.com/alexcding/cascade-mac/blob/main/docs/DATA-RECOVERY.md) before restoring local state. |

## Example design note — Verify a CI repair

**Status — Proposal.** This example illustrates how to document a workflow decision. It does not enable an automation.

**Problem.** Starting an agent confirms that the process launched. How can a contributor tell whether it actually fixed the failing check?

**Proposed approach.** Record the failing revision and reproduce the failure. Keep the repair in one agent session so the next turn can use the original diagnosis. Have a separate test runner verify the patch.

| Observation | Next step |
| --- | --- |
| The original test now passes and related checks pass | Show the diff, revision, test count, and result for review. |
| The same test still fails | Send the failure details back to the same session. Stop after two repair attempts. |
| No tests ran, or the runner failed to start | Report that verification is incomplete. |
| The pull request moved to a newer commit | Recheck the current revision before reporting success. |

A local pass is useful evidence. Only a passing check on the pushed revision confirms that remote CI is green.

## Maintaining this wiki

For each design note, describe the problem, the decision or proposal, and how to verify the result. Link the relevant issue or pull request when one exists. Keep personal preferences, private transcripts, and credentials out of this public wiki.
