<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.webp">
  <img src="assets/banner-light.webp" width="100%" alt="Chestnut. Your agentic workhorse terminal. The heavy lifting, handled. Runs Claude Code, Codex and OpenCode.">
</picture>

<p align="center">
  <a href="https://github.com/youtilityapps/chestnut/releases/latest/download/chestnut-arm64.dmg"><strong>Download for macOS</strong></a>
  &nbsp;·&nbsp;
  <a href="https://getchestnut.ai">Website</a>
  &nbsp;·&nbsp;
  <a href="https://getchestnut.ai/docs">Docs</a>
  &nbsp;·&nbsp;
  <a href="https://getchestnut.ai/news">News</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/youtilityapps/chestnut/releases/latest">Latest release</a>
</p>

<p align="center">
  Runs Claude Code, Codex and OpenCode · Free for personal use · macOS app
</p>

## Why Chestnut

Coding agents now do real work, and most of us run several at once: one planning a ticket, one building it, one testing, one reviewing. In a plain terminal that turns into a wall of tabs. You lose track of which session is waiting on you, what each one actually did, whether its pull request went green, and where the conversation from last Tuesday went once its window closed.

Chestnut is the terminal built for that work. It runs the agents you already use and already pay for, side by side in one window, and keeps every stage of the work in view and on the record: the ticket, the sessions, the review, the pull request and its checks, and a write-up of your day. Every conversation stays searchable on your own Mac, so nothing an agent learned for you is lost. The aim is simple: let Chestnut stay on top of your agents, so you can stay focused on what really needs your attention.

Chestnut is not an AI model or a reseller of one. Each session is your own copy of Claude Code, Codex or OpenCode, running on your own plan, API key or model provider.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/app-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/app-light.webp">
  <img src="assets/app-light.webp" width="100%" alt="The Chestnut window: sessions grouped by ticket on the left, each with its status, a Claude Code session in the middle, and the Inspector on the right with the session's artifacts, timeline, pull request and changes.">
</picture>

## Contents

- [In 20 seconds](#in-20-seconds)
- [Features](#features)
  - [Sessions, organized in one window](#sessions-organized-in-one-window)
  - [Voice](#voice)
  - [Remote machines](#remote-machines)
  - [The Inspector](#the-inspector)
  - [Review](#review)
  - [Search and history](#search-and-history)
  - [Friction: see where work went wrong](#friction-see-where-work-went-wrong)
  - [Notebook](#notebook)
  - [Open Bundles](#open-bundles)
  - [Agents that drive Chestnut](#agents-that-drive-chestnut)
  - [Command line](#command-line)
  - [Starting work and the keyboard](#starting-work-and-the-keyboard)
  - [Make it yours](#make-it-yours)
- [Your work stays yours](#your-work-stays-yours)
- [Pricing](#pricing)
- [Install](#install)
- [Getting started](#getting-started)
- [Questions and answers](#questions-and-answers)
- [Help and feedback](#help-and-feedback)

## In 20 seconds

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/voice.webp" width="100%" alt="Someone clicks the microphone and says: start a new lumen kickoff workflow for LUMEN-3450. Chestnut shows the words and suggests actions, and a new session starts in a new group.">
      <br><strong>Approve by voice.</strong> Say it, check it, done.
    </td>
    <td width="50%" valign="top">
      <img src="assets/inspector.webp" width="100%" alt="Beside a running session, the Inspector shows a pull request's checks. The last check finishes and the pull request reads checks passed.">
      <br><strong>The Inspector goes green.</strong> Checks finish beside the session.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/search.webp" width="100%" alt="Someone searches for rate limit. One list shows a session, messages from Claude, Codex and OpenCode, and a merged pull request; they open the session where it stopped.">
      <br><strong>Find last week.</strong> One search across every agent.
    </td>
    <td width="50%" valign="top">
      <img src="assets/bundle.webp" width="100%" alt="Someone opens a review queue that their own bundle adds, clicks Ask agents to review all, and each waiting pull request switches to Reviewing.">
      <br><strong>Use a bundle.</strong> Open its view, hand the queue to agents.
    </td>
  </tr>
</table>

## Features

### Sessions, organized in one window

Claude Code, Codex and OpenCode, organized in one window. Chestnut runs your agents side by side and keeps the work in order. Every session has a status badge and a group, and one click takes you to the one that is waiting. Behind each session sits its record: what it did, in its own timeline and summary.

- **Grouped by ticket.** A ticket's plan, build, test and review sessions sit together, each with its status. Groups and colours keep every agent's sessions in order, and the AI organizer proposes the groups.
- **Needs you.** A session waiting on you turns amber, and the rail counts it. One click opens it, and you answer the agent in its own terminal.
- **Plan usage at a glance.** Each plan's 5-hour and weekly usage sits in the status bar.
- **Rate limits handled.** When a session stops on a temporary rate limit or server error, Chestnut waits and types `continue` for you, with a countdown in the tab's header. When you hit your usage cap, the session is parked and its header shows when the cap resets.
- **Teams and helpers.** A Claude Code lead's teammates and any agent's helpers show as one badge on its card.
- **Agent-set titles and colours.** A session can name its own card, caption its progress and pick its colour.
- **Four views per session.** Terminal, Terminal + Inspector, Changes or Files, one key apart (⌃1 to ⌃4), and Command+P on macOS or Ctrl+P on Windows and Linux to go to any file.

### Voice

Press Command+K on macOS or Ctrl+Period on Windows and Linux and talk. Dictate into the session or any text field, or say a command and see what Chestnut will do before it runs.

- **Dictation runs on your Mac.** Microphone audio stays on your Mac, the speech model runs there, and dictation needs no API key.
- **Commands you can check first.** Say "Start a new lumen kickoff workflow for LUMEN-3450", "Open the review queue" or "Search last week's rate limits". Chestnut shows what it heard and what it will do, and nothing runs until you pick it.
- **Actions use your own key.** Once you set up actions, Chestnut sends what you say at each pause, and the session, project and machine names it needs, to Anthropic or OpenAI, whichever you chose, with your own API key.
- **Off until you turn it on**, in Settings, Voice.

### Remote machines

Run agents on your other machines over ssh, in a new clone or a checkout already there. Their sessions sit in the same list, with the machine named in each header.

- **Machines.** Run Claude Code, Codex and OpenCode on another machine over ssh. The machine needs python3, git and the agent; Test connection checks all three.
- **Survives a dropped connection.** Remote sessions keep running when you quit Chestnut and reattach when you open it again. If the connection drops, the session offers Reconnect.
- **Workspaces.** Every checkout your sessions use, with its git and pull request state, and safe clean up.
- **History from every machine.** Filter history by the machine and the workspace a conversation ran in.

### The Inspector

Everything a session touches, right beside it. The Inspector is a panel that rides alongside every session. It gathers the pull requests, live CI checks, the ticket and the files the agent made, so you never leave the terminal to find out whether the work landed.

- **Pull requests and their checks**, live until they finish.
- **The ticket and every link the agent cited.** Tickets an agent cites open on your own Linear or Jira site.
- **The files and artifacts the agent produced**, ready to open.
- **A timeline** of what the session did, step by step.

Claude Code fills the Inspector on its own, and so do Codex pull requests. Codex and OpenCode add their tickets, files and links through the `chestnut` command; OpenCode pull requests do not appear on their own yet.

### Review

Review what a session changed, on your Mac or a remote machine: read the diff, comment on any lines, and send your comments to the agent.

### Search and history

Every session and conversation, one search away. Type in the search field at the top of the window and results arrive grouped: sessions, messages, pull requests and tickets, artifacts, Notebook days, projects and prompts. Press Command+Enter on macOS or Ctrl+Enter on Windows and Linux for the Search view, with every matching message and filters for project and date.

- **One search across every agent.** Claude Code, Codex and OpenCode conversations, including the history you already have. Conversations you have in another terminal are imported too.
- **Find in place.** Command+F on macOS or Ctrl+F on Windows and Linux finds inside the open conversation; with a terminal focused it searches everywhere.
- **Each turn at a glance.** History folds an agent's work between your messages into one line: how long it worked and which tools it ran.
- **Pick up where you left off.** Open an old conversation and reopen it in a tab, on the agent it ran on, in the same folder.
- **Projects.** Group work by folder, and filter your history by project.
- **Export to markdown.** An agent can write the sessions you pick to markdown files, with an index.
- **Backups.** Settings, Backup & storage saves a copy of Chestnut's database, or a zip with every conversation as its own file. Claude Code deletes its own old transcripts, so Chestnut's copy may be the only one left.

### Friction: see where work went wrong

See where work went wrong, and fix the setup, not the prompt. Friction, a built-in bundle, reads each transcript for the interruptions, rejected tool calls and failing commands that slow your agents down, and points at the setup to fix: AGENTS.md, skills, commands or MCP config.

- Chestnut automations run on your own agents, and AI analysis pinpoints where a session went off course.
- Turn a finding into a fix prompt, ready to run or to file as a GitHub issue.

### Notebook

A built-in bundle that writes up your day from your sessions, with every session it came from beside it. Every line links back to its session.

### Open Bundles

Your agents are handled. Now build what you want on top.

A bundle builds a new experience into the Chestnut terminal. It starts from what Chestnut already runs: your agents' terminals and their live state, the history of every session, voice, and your remote machines. On top of that it adds its own view in the rail, panels in the Inspector, voice actions, and tools and skills your agents can use. Build one for yourself, or install one someone else made.

- **Built in:** Notebook and Friction.
- **Write your own** in Python or TypeScript, from a folder of files. [Your first bundle](https://getchestnut.ai/docs/bundle-quick-start) takes you from an empty folder to an installed panel, and [Building a bundle](https://getchestnut.ai/docs/building-a-bundle) is the full reference.
- **Ideas to build**, each shown on the website:
  - **Dispatch:** every agent's ticket, branch and PR on one board, with who is waiting on you and which branches collide.
  - **Bake-off:** run Claude Code and Codex on one ticket from one commit, compare the two runs, keep one branch.
  - **Ship Board:** every agent's open pull request in one list, cheapest to ship first, with an agent to fix what blocks it.
  - **Price Tag:** see what each pull request cost in agent work, and what was spent on work that never became one.
  - **Drift:** shows which docs fell behind merged code that agents still read, and drafts the update as a PR.
  - **Waiting Tax:** see where your agents sat waiting on you this week, and the allow rule that ends each repeat stop.

An installed bundle runs as you and can send what it reads wherever its code sends it, so install only bundles you trust. Chestnut shows what a bundle says it may do before anything in it runs.

### Agents that drive Chestnut

- **Chestnut's tools for agents.** A connected session can launch, search and group other sessions, set its own title and progress caption, and tidy the session list. Sessions Chestnut starts get this once you connect their agent, on first run or in Settings.
- **Bundles for agents.** Bundles give your sessions their own MCP tools and skills.
- **Answers from the docs.** Any connected session can read the user guide with `chestnut docs`, and in Claude Code you can type `/chestnut:help` followed by your question.

### Command line

Sessions, conversations, projects and machines all answer to the `chestnut` command, from your own terminal or a script. Some things you can do:

```sh
# Start an agent session in a folder, with its first prompt.
chestnut session launch --cwd ~/code/lumen --initial-prompt "Fix LUMEN-4031"

# List the sessions that are running right now.
chestnut session list --status processing

# Answer a session that is waiting on you.
chestnut session input sess_8c2f41 "Yes, run the migration"

# Search every conversation for a ticket key, a word or a quoted phrase.
chestnut conversation search --all --query LUMEN-4031

# Export a conversation as Markdown files.
chestnut conversation export --session sess_8c2f41 --directory ~/lumen-export

# Add an ssh host that sessions can run on.
chestnut machine create --name ci-runner-1 --destination ci@ci-runner-1.example.com

# Read your Claude and Codex plan usage as JSON, ready for a script.
chestnut agent usage --json
```

Your agents can be given the same commands, so a session can open new sessions and search your history itself.

### Starting work and the keyboard

- **Quick Launch.** Saved prompts, each with its project, agent and model, one click from running.
- **New session sheet.** Recent workspaces and projects in one sheet, driven from the keyboard, with each place to run marked.
- **Keyboard first.** Command+T on macOS or Ctrl+T on Windows and Linux opens a session; Command+W and Command+1 to 9 close and switch between sessions.
- **Reopen closed tabs.** Cmd+Shift+T brings back the tab you just closed.

### Make it yours

- **Themes and terminal font.** Eleven colour themes, or your own from one colour, in light and dark, and any monospace font.
- **Prompt library.** Keep your own prompts, and tune Chestnut's built-in ones with a reset to default.
- **Help built in.** The user guide opens inside the app and works offline.
- **Updates from the footer.** Check for an update and install it without opening Settings.

## Your work stays yours

- **Your conversations stay on your Mac.** They live in a SQLite database under your home directory, and Chestnut uploads none of them.
- **No account needed.** The free app runs without signing in. An account is for Chestnut Pro, sending feedback privately and test builds, not your data, and signing in uploads nothing.
- **AI work runs on your own plan.** Summaries, friction analysis and the daily Notebook entry launch background sessions on your own agent, the same way your sessions already do. Chestnut asks you once, at setup, before any of it runs, with a switch for each thing it would start on its own. Every run is visible in the Tasks view, and you can change any of it later in Settings.
- **What the app itself sends.** For automatic updates, the app sends basic technical details with its update checks, with a random install ID that names no account once you agree to the privacy policy, and we keep no list of your machines. If you switch on crash reporting, a crash reports the error and where in the code it happened, plus the app version and your operating system. Never your conversations, your prompts or your file paths. Crash reporting is off until you turn it on.
- **Three things can send text elsewhere, all your choice:** voice actions, once you set them up, with your own API key; Friction filing an issue on GitHub through your own account when you ask it to; and a bundle you install, which runs as you.

Full details: [privacy policy](https://getchestnut.ai/privacy).

## Pricing

| | Free | Pro |
|---|---|---|
| **For** | Personal projects, learning, students, and open source | Anyone being paid for the work, or doing it for a business |
| **Price** | $0 | $10 per user per month, or $96 a year (20% off) |
| **What you get** | The full app, with no feature limits: the terminal, session launch, steering and automations, full-text search across every project, Friction analysis and trends, AI summaries, the Notebook, and your agent's access to your own history | Everything in Free, plus the commercial-use licence for paid and business work, early access to beta builds, email support, and a gold Pro badge in the app and on the website |

Pro starts with a 30-day free trial on your first Pro subscription. A payment method is required to start it, you are not charged during the trial, and you are charged automatically when it ends unless you cancel first. You can cancel at any time from your account page, and if Pro is not what you expected you can ask for a refund within 30 days of a charge. Pro checkout is available in the US and Canada. Where the work is for a business, the licence is the business's to buy. See [pricing](https://getchestnut.ai/#pricing) for the full terms.

## Install

Chestnut runs on Apple silicon Macs with macOS 13 Ventura or later. You need at least one of Claude Code, Codex or OpenCode installed and signed in.

1. [Download `chestnut-arm64.dmg`](https://github.com/youtilityapps/chestnut/releases/latest/download/chestnut-arm64.dmg).
2. Open it and drag Chestnut into your Applications folder.
3. Open Chestnut from Applications.

Chestnut is signed and notarized by Apple, and it tells you when a new version is ready to install. Every version's notes are on the [releases page](https://github.com/youtilityapps/chestnut/releases) and in the app's News view.

## Getting started

The first launch walks you through a few short steps:

1. **Licence and privacy.** Read and agree to the licence and the privacy policy.
2. **Agents on this Mac.** Chestnut checks for Claude Code, Codex and OpenCode and shows each as ready, installed but not signed in, or not installed. Any one ready agent is enough.
3. **Existing conversations.** Chestnut counts the conversations already on your Mac and asks before indexing them, so your history is searchable straight away. Nothing is uploaded.
4. **Connect agents.** Optionally add a short note and the `chestnut` command to your agents' sessions, so they can keep their session card up to date and search your history. **See exactly what we add** shows the full text first.
5. **Automations.** Choose whether Chestnut may write summaries and a daily Notebook entry on one of your agents, and whether to send crash reports.
6. **Sign in, or continue without an account.** The free app works fully without one.

Then open **Terminals** on the rail, choose **New session**, and start working. The [Getting started guide](https://getchestnut.ai/docs/getting-started) explains every step.

## Questions and answers

<details>
<summary><strong>Which coding agents does Chestnut run?</strong></summary>

Claude Code, Codex and OpenCode, each on whatever plan, API key or model provider it already uses: an agentic terminal for the agents you already pay for, not an inference reseller. Any one of them is enough to set Chestnut up.
</details>

<details>
<summary><strong>Do I have to start sessions inside Chestnut for them to show up?</strong></summary>

No. Conversations you have in another terminal are imported into History too. Only sessions started in Chestnut get the session list, the Inspector and progress reporting.
</details>

<details>
<summary><strong>Does Chestnut use my agent's plan?</strong></summary>

Some features do. Automatic summaries, the daily Notebook entry and suggested fixes each run a real session on one of your agents. The setup screens ask before turning them on, and you can change that later in Settings. Connecting an agent also adds a short note to its sessions, which uses a little of its plan.
</details>

<details>
<summary><strong>Does voice send my audio anywhere?</strong></summary>

No. Microphone audio stays on your Mac, and the speech model runs there. If you turn on actions, Chestnut sends what you say at each pause, and the names it needs, to Anthropic or OpenAI, whichever you chose, with your own API key. Voice is off until you set it up and agree in Settings, Voice.
</details>

<details>
<summary><strong>When do I need a Pro licence?</strong></summary>

When somebody is paying you for the work, or the work is for a business, including your own. Your own projects, learning, hobby work and unpaid open source stay free.
</details>

<details>
<summary><strong>Is it safe to install a bundle someone sent me?</strong></summary>

Only if you trust the person who wrote it. An installed bundle runs as you, and can send what it reads wherever its code sends it. Chestnut shows what the bundle says it may do before anything in it runs, and names what it cannot enforce.
</details>

<details>
<summary><strong>How do I update?</strong></summary>

Click the app name and version at the bottom of the window and choose Check now. Settings, About & updates shows the same status.
</details>

<details>
<summary><strong>Does it run on Intel Macs, Windows or Linux?</strong></summary>

Not today. Chestnut runs on Apple silicon Macs with macOS 13 or later. Sessions can also run on ssh hosts you add, from that Mac.
</details>

<details>
<summary><strong>What is in this repository?</strong></summary>

Chestnut's releases, its issue tracker and its discussions. The app's source code is not published here. Chestnut is free for personal use under its [licence](https://getchestnut.ai/licence).
</details>

More answers: [Questions and answers](https://getchestnut.ai/docs/questions-and-answers) and the [FAQ](https://getchestnut.ai/#faq).

## Help and feedback

The user guide is built into the app (Help on the rail) and online at [getchestnut.ai/docs](https://getchestnut.ai/docs). When something looks broken, start with [Troubleshooting](https://getchestnut.ai/docs/troubleshooting).

- **Found a bug?** Use Send feedback under Help in the app, which fills in your version for you, or [open an issue](https://github.com/youtilityapps/chestnut/issues/new/choose).
- **Have an idea or a question?** [Start a discussion](https://github.com/youtilityapps/chestnut/discussions).
- **Something private?** Email [support@getchestnut.ai](mailto:support@getchestnut.ai).

<p align="center"><sub>Chestnut was built in Chestnut.</sub></p>
