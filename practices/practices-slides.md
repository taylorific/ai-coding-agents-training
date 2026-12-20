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
class: compact-table
---

# Agents on three machines: where do you watch them?

A home server, a cloud VM and your laptop each run agents. Guess first: SSH into each one and
attach `tmux`?

<v-click>

Run an **agent multiplexer** on each machine and connect to all of them from one place.
[Herdr](https://herdr.dev) is one: free, open source, and agent-agnostic.

```bash
herdr machine add workbox     # once, for any machine you can reach over SSH
herdr --remote workbox        # attach; the agents keep running when you close the window
```

| Without | With one place to connect |
| --- | --- |
| A terminal per machine | Every machine's agents in one sidebar, by status: needs you, done, working |
| Close the laptop, lose the session | Agents keep running on their machine |
| Desk only | The Herdr phone app: answer the agent that needs you, over SSH or Tailscale |

Paul Stack's whole setup: *"`herdr --remote macstudio --session default`, that's my command"*.

</v-click>

<!--
Misconception: running agents on several machines means juggling several terminals. A runtime on
each machine keeps the agents alive; one client shows all of them, and you only look at the one
that needs you.

From herdr.dev, read 2026-12-19 (TUI docs 0.9.5): "Each machine keeps its own Herdr server,
sessions, and running processes." "Its agents keep running there while your laptop sleeps or the
app is closed." Transport is SSH; herdr "does not copy local command plugins, configuration,
executables, or secrets onto SSH hosts". License Apache 2.0.

Two products share the name: the Herdr TUI (`herdr`, shown here) and the newer desktop app on
herdr-core with the `hc` CLI (`hc machine add box@my-server`, `hc run --on my-server --bg claude`).
They don't share agents. The phone app (iPhone, iPad, Android) talks to herdr-core only, not the
TUI: "There's no Herdr account and no server of ours in between."

Status detection: the TUI reads the bottom of each pane for known agents (Claude Code, Codex,
Copilot CLI, Cursor, OpenCode, Pi, Antigravity CLI; state only for Amp, Kiro CLI and Gemini CLI).
The desktop app reads only the OSC 7501 status escape that an agent prints.

From the swamp Discord: Paul Stack (Stack72) 2026-10-30, herdr at home on a Mac Studio, "herdr
--remote macstudio --session default ... that's my command 😄 easy!!". archran 2026-11-18: "I leave
it running on my home machine and connect to via tailnet on my mac air when I'm out of the house."
jpisgeek 2026-11-18, the desktop app: "you can see the machines in the top left I have with their
spaces ... and each agent gets its own section regardless of the hosts its on, in one spot", and the
phone app: "I can keep my lazy ass on the couch with my phone and yell at agents all over my
infra". webframp 2026-10-27: "herdr remote works on shitty United wifi". maphew 2026-10-30, on a
phone over tailnet SSH, couldn't type ctrl-enter to send to Pi; pasting the escape `\033[13;5u`
worked.

Alternatives people named: tmux with agent hooks, Orca (diff view and browser in one window), Rex
(built on Ghostty). Plain tmux over SSH also keeps agents alive; what it lacks is the one view
across machines and the agent status.
-->

---
hideInToc: true
level: 2
class: compact-table
---

# Herdr, Rex, Orca, Amp: four ways to watch your agents?

People in the swamp community switch between all four, and run two together. Guess first: are
they four versions of the same tool?

<v-click>

<div class="text-sm">

| | What it is | Which agents | Other machines | Status and setup |
| --- | --- | --- | --- | --- |
| **[Herdr](https://herdr.dev)** | Agent multiplexer: terminal UI, or desktop app on herdr-core | Any terminal agent | SSH; phone app | Reads the screen (TUI) or OSC 7501 (app); TOML or JS mods |
| **[Rex](https://superlogical.com/rex)** | A terminal with a multiplexer, from the Ghostty team | Any terminal agent | Rex Server, over SSH or Tailscale; iPhone | OSC 7501; Lua `init.lua` |
| **[Orca](https://orca.dev)** | Desktop IDE: an agent per git worktree, diff view, browser | 27 agents side by side | SSH, remote servers, cloud VMs | MIT licence; phone companion |
| **[Amp](https://ampcode.com)** | A coding agent, with its own apps | Amp only | Cloud "orbs": `amp -ox` | Built in; ask Puck "what needs me?" |

</div>

**No.** Herdr, Rex and Orca hold *any* agent; Amp is one agent that brings its own place to watch
it. mellens' rule: *"an Amp / Herdr / Zed hierarchy of human focus"*: Amp chugs away alone, the
multiplexer when you're steering, the editor when you're hands-on.

</v-click>

<!--
Misconception: these are interchangeable. They answer different questions. A terminal or
multiplexer (Rex, Herdr) holds whichever agents you start, on whichever machine; an IDE (Orca) adds
worktrees, diffs and a browser around them; Amp is the agent itself, with apps and cloud machines
for its own threads. Several people run two together: Rex as the terminal, Herdr inside it.

Facts read 2026-12-19:
- Herdr (herdr.dev, Apache 2.0, free): TUI 0.9.5 reads the bottom of each pane for known agents;
  the desktop app and phone app run on herdr-core and read the OSC 7501 status escape. TUI config
  is TOML; the app keeps JavaScript mods under ~/.config/herdr-app/.
- Rex (superlogical.com/rex): "a new type of terminal" combining "a native terminal app, built
  around the libghostty core, with a powerful multiplexer"; "We're the team behind Ghostty".
  Clients: Mac, iPhone and iPad, Windows in alpha; Linux client not yet. Servers: Linux, FreeBSD,
  Windows. "native support for Tailscale and SSH". Config in Lua, init.lua; ships "a built-in agent
  skill". OSC 7501 is its "program status" protocol (idle, working, done, blocked, error). Homepage
  says generally available; public testing began late October 2026. Price not stated.
- Orca (orca.dev, Stably AI, MIT, free): "the open-source desktop IDE for running Claude Code,
  Codex, Gemini CLI, and other coding agents side by side in isolated git worktrees"; diff viewer,
  per-worktree browser, SSH worktrees, remote Orca servers, cloud VMs; iOS and Android companion.
- Amp (ampcode.com): apps for Mac, iPhone and iPad, Android, Windows, Linux, with "the same
  threads, orbs, and Puck"; orbs: "Every agent gets its own cloud computer"; `amp -ox` runs a prompt
  in an orb and prints the thread URL. Puck: "A meta-agent for managing your other agents". Hobby
  tier free; Individual $20/month.

Swamp Discord:
- mellens 2026-11-20: "I'm happy to let Amp chug away while I do something else, but when I want
  more interaction I feel like I focus in with Orca. And then next level down I use nvim", then "an
  Amp / Herdr / Zed hierarchy of human focus". 2026-12-04: "every morning Amp wakes up and sends me
  a status update" (Amp's docs describe Puck, not a daily summary).
- Thomas 2026-10-30: "I switched from herdr to orca ... because it was nice having the diff
  view/browser all in one place".
- ElOgro 2026-11-19: Rex with Herdr inside, "Rex feels a little better and supports the crafting of
  other experiences through the OSC 7501". maphew: Rex "uses libghostty"; "the new herdr-core and
  herdr-app seem to be directly overlapping with Rex".
- jpisgeek 2026-11-19: Rex automations that call hc "to give me the herdr like agent functions
  where it's lacking"; the swamp extension @jpisgeek/rex-herdr. 2026-11-25: "Herdr and Rex both
  allow local connections as well."
- mellens 2026-11-02: "Having been in the world of Orca for a few weeks I found Rex really sparse
  out the box"; bixu 2026-11-25: "I haven't hit the ceiling on Rex yet".
- Others named: tmux with agent hooks, t3 code, Zed with Delta, Paseo.
-->

---
hideInToc: true
level: 2
class: compact-table
---

# Why customize the terminal your agents run in?

People share herdr and Ghostty themes with sounds, colours and panels. Guess first: just for looks?

<v-click>

**Mostly for attention.** With five agents running, the question is which one needs you now.

<div class="text-sm">

| Change | What you get | Example from the swamp community |
| --- | --- | --- |
| A sound for "done" and "needs input" | You know without looking | sntxrr's swamp theme: Frogger croaks |
| Status in each sidebar row | The blocked agent stands out | herdr's `[ui.sidebar.agents]` rows |
| A colour per machine or project | No typing into the wrong agent | jpisgeek's Nightwire theme |
| Your own panels | Approvals beside the agents | jpisgeek's swamp layout |

</div>

The settings are plain files, so let the agent write them. sntxrr: *"I just had `claude` port me
to the herdr desktop app. It gave ME the prompts."*

</v-click>

<!--
Misconception: terminal themes are a hobby. With several agents, a stalled agent waiting for a
"yes" costs more than any keystroke you save; sounds, status and colour are how you notice it.

herdr TUI (config docs 0.9.5, ~/.config/herdr/config.toml): `[ui.toast] delivery` notifies "when a
background agent finishes or needs input" (herdr, terminal, system or off; no popup for the tab
you're looking at); `[ui.sound]` takes mp3 files in `done_path` and `request_path`, per agent on or
off; themes by name (`[theme] name = "catppuccin"`) or `[theme.custom]` colours; sidebar rows from
tokens such as `state_icon`. The desktop app keeps settings, keys, layouts, themes and JavaScript
mods under ~/.config/herdr-app/. Both are plain files an agent can edit.

Sources, swamp Discord and GitHub:
- sntxrr, 2026-10-09 and his post "I made my terminal look like a swamp (and it croaks)": a matched
  herdr + Ghostty theme with Frogger notification sounds, github.com/sntxrr/herdr-swamp-club. "It
  tickles me pink every time I hear the 'happy frogs' sound from herdr." 2026-10-30 on the desktop
  app: "I just had claude port me to the herdr desktop app. It gave ME the prompts in fact."
- jpisgeek, 2026-11-26: github.com/jpisgeek/neon-custom ("workstreams, sessions and individual agent
  pane cards") and github.com/jpisgeek/nightwire ("fleet placement by machine, space, session and
  pane"); 2026-11-02 and 11-18: herdr-swamp-layout, "approvals, runs and quick-run panels for the
  swamp CLI, inside the Herdr desktop app", also a swamp extension.
- mellens, 2026-12-04: "If I've been neglecting it to play with whatever @jpisgeek has concocted
  this week in Herdr I end up with 15 agents blocked waiting on me". Customizing can become the
  work; stop when you notice blocked agents sooner.
-->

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
