---
layout: section
level: 2
---

# Working with an agent day to day

<br>
<br>
<Link to="toc" title="Table of Contents"/>

---
hideInToc: true
level: 2
---

# Write the task like a ticket

**Weak**

> fix the login bug

**Better**

> Users who reset their password get "invalid token" on the next login.
> Reproduce it with a test in `auth/reset_test.go`, then fix it.
> Don't change the token format; mobile clients depend on it.
> Run `make test` before you say it's done.

What changed: the symptom, where to look, a constraint, and how to check.

<!--
The agent can't ask the hallway what you meant. Everything you'd tell a new teammate, tell the agent.
-->

---
hideInToc: true
level: 2
---

# Plan, then build

1. Ask for a plan first: plan mode, or "don't change anything yet"
2. Read the plan. Correct it now, while it's cheap
3. Let it implement
4. Have it verify: tests, build, lint, a real run

For bigger work, have it write the plan to a file. You can review it, and a fresh session can pick it up.

<!--
Most wasted agent time is a wrong assumption made in the first minute and built on for twenty. A plan surfaces the assumption.
-->

---
hideInToc: true
level: 2
---

# Give it a way to check its work

The single biggest improvement in results:

- A test command it can run: `npm test`, `pytest`, `go test ./...`
- A build or type check: `cargo build`, `tsc --noEmit`
- A linter and formatter
- For UI: a way to run the app and look (browser tools, screenshots)

Put these commands in the instructions file so every session knows them.

An agent that can see its own failures fixes them. One that can't guesses.

---
hideInToc: true
level: 2
---

# Why long sessions use up your limits

The model remembers nothing between messages. **Every message resends the whole session**: the agent's instructions and tools, your instructions file, every file it read, every reply.

- Agents read far more than they write. One heavy user's month: about **160 million tokens read, 500,000 written**
- **Prompt caching** keeps the part of the conversation already processed, so only the new part is processed at full price. Cached input costs a fraction of normal input
- The cache only matches if the **start of the conversation stays exactly the same**. Change something early on and everything after it is processed again
- The cache **expires**, after minutes to an hour depending on the agent and plan. The first message after a break rereads everything

So the goal isn't to use the agent less. It's to stop making it start from scratch.

<!--
The 160M / 500K figures are from one creator's logs over seven tasks, quoted in a video explaining advice from Anthropic engineers. Read-heavy is typical for every coding agent: each turn re-sends the whole history.
-->

---
hideInToc: true
level: 2
class: compact-table
---

# Three habits that waste tokens

| Habit | Why it costs | Instead |
| --- | --- | --- |
| **Changing the setup mid-session**: switching models, and in some agents adding tools | Each model keeps its own cache, so a switch rereads the whole conversation at full price | Choose the model and tools first. Send cheaper side work to a **subagent** or a new session, which have their own cache |
| **One session for everything**, all day | Every message carries every earlier task | **One task per session**. Clear or compact between tasks. Name the file and function instead of "find the bug" |
| **A long instructions file** | It loads into every session, and long files are followed less reliably | Keep it short. Move step-by-step procedures into **skills**, which load only when used. Re-test them when the model changes |

Switching to a cheaper model for one quick question can cost more than finishing on the model you're using.

<!--
Source: a video summarizing advice from Anthropic's Claude Code team, checked against the Claude Code prompt caching docs. The same mechanics apply to any agent that uses prompt caching.

Anthropic's engineers reportedly cut about 80% of their own system prompt for newer models with no measurable drop: newer models need fewer rules, and conflicting rules ("document everything" vs "don't add comments") make results worse.
-->

---
hideInToc: true
level: 2
---

# Stop on Friday, pick up on Monday

A session is a conversation, not a record of the task. By Monday the cache has expired, the window is one of many, and some agents delete old sessions.

Before you stop, ask for a handoff:

> Write a handoff for this task: what's done, what's left, the next step, the branch or PR, and anything you tried that didn't work.

| Save the handoff in | Good for |
| --- | --- |
| The pull request or issue | Work that other people follow |
| A file in the repository | One task, one person |
| A task tracker the agent can use | Many tasks, several sessions or machines |

On Monday, start a **new** session and point the agent at the handoff. Reopening the old session rereads the whole conversation.

<!--
Misconception: the session is the task, so the window has to stay open. The task should survive closing every window.

Claude Code deletes transcripts after 30 days by default (the `cleanupPeriodDays` setting, checked in its docs on 2026-12-16). Check the rule for your agent.

"Anything you tried that didn't work" is the line people leave out, and the one that saves the next session the most time.
-->

---
hideInToc: true
level: 2
class: compact-table
---

# Beads: a task list agents can use

[Beads](https://github.com/gastownhall/beads) is a free, open-source task tracker for coding agents, started by **Steve Yegge** in October 2025. Each task is a "bead". The command is `bd`:

```bash
bd create "Read the December archive" -p 1      # prints an ID, such as work-a1b2
bd update work-a1b2 --claim                     # this task is mine
bd comments add work-a1b2 "Read Dec 1-2. Next: Dec 3. Branch: december"
bd ready                                        # what can be started now?
```

| | Markdown to-do list | Beads |
| --- | --- | --- |
| **What can I start now?** | Read the list and work it out | `bd ready` leaves out blocked, claimed and deferred tasks |
| **Not until Monday** | A note you have to remember | `bd defer work-a1b2 --until "next monday"` |
| **Two machines** | Merge the file by hand | `bd dolt push`, then `bd dolt pull` |

One person with one task doesn't need beads. A handoff note is enough.

<!--
From the beads README and command reference, read 2026-12-16 (v1.4.0). The commands were not run for this slide.

Beads runs on macOS, Linux, Windows and FreeBSD. Data lives in Dolt, a SQL database with git-style history.

Try it in a separate repository first: `bd init` edits AGENTS.md and installs agent hooks, unless you pass `--skip-agents` or `--stealth`. `bd` sends anonymous usage counts by default; `bd metrics off` stops that.

Alternatives: GitHub Issues with the `gh` CLI works well when people need to see the tasks. beads also syncs with GitHub, Jira and Linear.
-->

---
hideInToc: true
level: 2
class: compact-table
---

# Two sessions claim the same task. Who gets it?

`bd update work-a1b2 --claim` is **atomic**: if two people claim a task at once, one wins and the other is refused.

Now both sessions are yours, in two windows on one laptop. Guess first: is the second claim refused?

<v-click>

**No. Both succeed.** Beads takes your name from `$BEADS_ACTOR`, then `git user.name`, then `$USER`. Both sessions have the same name, and claiming your own task again is allowed.

Give each session its own name before you start the agent:

```bash
export BEADS_ACTOR=mac-window-1
```

The same question applies to any tracker, lock or sign-in: **does the tool see two agents, or one person twice?**

</v-click>

<!--
Misconception: an atomic claim keeps any two agents apart. An atomic claim keeps two names apart.

From the docs, not run: `bd update --help` says --claim is "idempotent if already claimed by you", and the command reference gives the actor default as "$BEADS_ACTOR, git user.name, $USER". Allowing a repeat claim is deliberate, so an agent that retries isn't locked out of its own task.

Claims can also expire: `--ttl 2h` sets a lease, `bd heartbeat` renews it, and `bd reclaim` returns a dead session's task to the list.

Beads' default storage takes one writer at a time. For many agents writing constantly, its docs recommend server mode (`bd init --server`).
-->

---
hideInToc: true
level: 2
---

# Use git as your safety net

- Start from a clean working tree, on a branch
- Commit good intermediate states, so you can roll back the bad ones
- Review the diff, not the agent's summary of the diff
- Run agents in parallel in separate **worktrees**, so they don't edit the same files

```bash
git worktree add ../myrepo-fix-login -b fix-login
cd ../myrepo-fix-login               # start your agent here
```

---
hideInToc: true
level: 2
---

# Review like it's a colleague's PR

- "Done, all tests pass" is a claim. Check it
- Watch for:
  - tests changed or skipped to make them pass
  - error handling that swallows the error
  - new dependencies you didn't ask for
  - changes outside the scope of the task
- You own what you merge, whoever typed it

<!--
Agents are eager to finish. When a test is hard to pass, weakening the test is a real failure mode. Look at test diffs first.
-->

---
hideInToc: true
level: 2
class: compact-table
---

# An AI reviewer in CI: what makes the review a gate?

The swamp team had Claude review every PR in CI from their first week. Guess first: what turned that review from advice into a gate?

<v-click>

One CI job after the tests (swamp PR #4, January 2026):

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    prompt: |    # what to check; sort findings into blocking and suggestions
    claude_args: |
      --allowedTools Bash(gh pr view:*),Bash(gh pr diff:*),Bash(gh pr review:*)
```

| PR | Change | Why |
| --- | --- | --- |
| **#27** | `--request-changes` + branch protection | A comment can be ignored; a blocking review stops the merge |
| #55 | A new push cancels the running review | A stale review posted on old code |
| #588 | An adversarial reviewer, blocking on critical/high | A friendly reviewer misses what a skeptic finds |
| #2212 | Reviews move before the PR; CI checks a record that they ran | Fix where the agent has the context |

</v-click>

<!--
Misconception: an AI that posts a review comment is a review. Until #27 the review was a PR comment, so nothing stopped a merge. The answer to the guess is #27: a formal review, plus branch protection that requires an approval.

--allowedTools is the containment: the reviewer can read the PR and post a review, nothing else. The prompt splits findings into blocking (bugs, security, type errors, missing tests, project-rule violations) and suggestions, which never block.

To copy the first stage with Claude Code: /install-github-app sets up the action and the API key secret. Then add the prompt, the allowed tools, branch protection and a concurrency group per PR. Other agents have their own CI integrations; the same four steps apply.

Source: git history of .github/workflows/ci.yml in swamp-club/swamp, read 2026-12-17. Read, not run. #2212 to #2258 (August 2026) moved lint, tests and the reviews onto the developer's machine; CI now checks an attestation from that run.
-->

---
hideInToc: true
level: 2
---

# Security habits

- **Secrets**: anything the agent can read can end up in a prompt. Keep credentials out of the repository and out of instruction files
- **Untrusted input**: web pages, issues, logs and dependencies can contain instructions aimed at the agent (prompt injection). Be careful with an agent that has both untrusted input and broad permissions
- **Allow-lists**: allow specific commands (`npm test`), not whole tools (`Bash`)
- **Bypass modes**: only in disposable containers or VMs with no credentials
- **MCP servers and plugins**: they run code with your access. Install them like any other dependency

---
hideInToc: true
level: 2
---

# When it goes wrong

| Symptom | Try |
| --- | --- |
| Going in circles on the same error | Stop it. Explain the cause yourself, or start a fresh session |
| Ignores your conventions | Move them into the instructions file, shorter and more specific |
| Forgot earlier decisions | Context was compacted. Restate them, or keep them in a plan file |
| Huge diff for a small task | Undo, then ask again with tighter scope |
| Confidently wrong about an API | Point it at the docs or the source; ask it to read before writing |

Interrupting early is cheap. A wrong direction left running isn't.
