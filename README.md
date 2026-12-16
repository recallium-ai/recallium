![Recallium: one memory for your coding agents and your team](images/recallium-banner.png)

# Recallium

**One memory for your coding agents and your team.**

Persistent memory for Claude Code, Codex, Cursor and GitHub Copilot, served as an MCP memory server. The decisions, fixes and rules your agents work out are kept with their files and commits, and shared with the teammates you choose. Your code remembers what changed. Recallium remembers why.

[![Website](https://img.shields.io/badge/recallium.ai-website-0a7cff)](https://recallium.ai)
[![Docs](https://img.shields.io/badge/docs.recallium.ai-documentation-0a7cff)](https://docs.recallium.ai)
[![npm](https://img.shields.io/npm/v/recallium?label=npx%20recallium)](https://www.npmjs.com/package/recallium)
[![MCP](https://img.shields.io/badge/MCP-server-purple)](https://modelcontextprotocol.io)
[![LongMemEval-S](https://img.shields.io/badge/LongMemEval--S-99.8%25%20hit%4010-2ea44f)](https://recallium.ai/benchmarks)
[![License](https://img.shields.io/badge/community%20edition-ELv2-orange)](LICENSE)

| At a glance | |
|---|---|
| What it is | Institutional engineering memory for teams and their coding agents: persistent, shared memory served over MCP |
| Agents | Claude Code, Codex, Cursor, GitHub Copilot, VS Code, Claude Desktop, OpenCode, Cline and 60+ MCP clients |
| How memory is captured | Automatically, at the point of creation. The installer adds Recallium's guidance and hooks to each agent, so the agent doing the work saves the decision, the alternatives it rejected, the root cause and the fix as they land, without you asking. Hooks send edit metadata (file paths, hashes, branch and commit) so each memory links to its files and commit. Source file contents are never sent, and whole sessions are not recorded. |
| Where it is stored | Recallium Cloud, hosted on Google Cloud; or the self-hosted community edition on Docker, on your own machine |
| Sharing | Personal by default. On Starter and Pro you share a project (one repository) with your team, and every teammate's agent reads and writes the same memory. Roles: Owner, Co-owner, Member, Viewer |
| Install | `npx -y recallium@latest install` connects every agent on the machine |
| Pricing | Cloud Free; Starter and Pro priced per engineer with a three-month free trial, no card; community edition free to self-host |
| Retrieval | 99.8% hit@10 on LongMemEval-S, [protocol published](https://recallium.ai/benchmarks) |

- [What Recallium is](#what-recallium-is)
- [Serving memory vs. engineering memory](#serving-memory-vs-engineering-memory)
- [How it works](#how-it-works)
- [Install](#install)
- [Steer it from your coding agent (optional)](#steer-it-from-your-coding-agent-optional)
- [Projects and workstreams](#projects-and-workstreams)
- [Teams and roles](#teams-and-roles)
- [Memory across the software lifecycle](#memory-across-the-software-lifecycle)
- [Supported coding agents and IDEs](#supported-coding-agents-and-ides)
- [Where it helps](#where-it-helps)
- [Rules files and Recallium](#rules-files-and-recallium)
- [How it compares](#how-it-compares)
- [Retrieval](#retrieval)
- [Privacy and data handling](#privacy-and-data-handling)
- [Pricing](#pricing)
- [FAQ](#faq)
- [Self-hosted community edition (formerly MiniMe MCP)](#self-hosted-community-edition-formerly-minime-mcp)
- [Migrating from the community edition to Recallium Cloud](#migrating-from-the-community-edition-to-recallium-cloud)
- [Links](#links)
- [License](#license)

## What Recallium is

Recallium is memory for the agents that do software development, such as Claude Code, Codex, Cursor, GitHub Copilot, Devin and Cline, and for the engineers who work beside them. It is served over the Model Context Protocol (MCP), so every coding tool on the team is a client of the same memory.

While an agent designs, decides, builds, debugs and ships, Recallium keeps the record it produces: the decision and the options rejected, the root cause and the fix, the constraint that drove a change, the rules the team follows, and where an effort stands. When a later session, another tool or a teammate's agent touches the same code, Recallium finds what the team already settled and feeds it to the agent before it starts. When one decision replaces another, agents follow the current one.

Teams also call this memory for development agents, developer agents, AI coding assistants or AI software engineering agents. All of those mean the agents that do the development work. Recallium is **not** a memory API for the end users of the product you ship; it is memory for the team that ships it.

## Serving memory vs. engineering memory

Every AI memory pitch sounds the same: your agent never forgets, persistent context, memory for AI. Two different products are sold under one word. **Serving memory** remembers the person your product talks to. **Engineering memory** remembers why your software is the way it is.

Serving memory lives in your product's runtime. A support bot remembers a customer's last three orders; a tutoring app remembers a student struggles with fractions. The unit of memory is a person, the job is personalization, the scale is millions of end users, so the bill is metered by requests and tokens. Engineering memory lives in your team's build process. The unit is a decision: what was chosen, what was rejected, the constraint that forced it, and what replaced it later. The readers are the engineers and coding agents building the product, so it is priced per engineer.

| | Serving memory | Engineering memory |
|---|---|---|
| Remembers | The person on the other side of the chat | Why the software is the way it is |
| Unit of memory | A fact about a user | A decision, a fix, a constraint, with its reasoning |
| Who reads it | Your product, on behalf of each end user | Every engineer and every coding agent on the team |
| What "current" means | The latest preference wins | The latest decision wins, and the old one stays on record |
| Scale | Millions of end users | One team, many repositories, many tools |
| Billed by | Requests, tokens, queries | Engineer |
| Cost of a stale memory | A slightly worse reply | A bug your security review already killed, shipped again |

That last row is the whole argument. In serving memory a stale fact is an annoyance; in engineering memory a stale fact is an incident. A stale memory is more dangerous than a missing one, which is why Recallium keeps the old decision on record and makes the current one explicit.

Mem0, Supermemory and Zep are serving memory, and good at it; Mem0 and Supermemory also ship Claude Code and Cursor plugins that remember the developer as a user. Letta builds stateful agents whose memory belongs to the agent. None of them is memory for the team: one record read and written by Claude Code on one laptop, Codex on another and Cursor on a third, often in the same afternoon. That is the job Recallium is built for.

Read more: [Serving Memory vs. Engineering Memory](https://recallium.ai/blog/serving-memory-vs-engineering-memory) · [Why Recallium](https://recallium.ai/why-recallium) · [Recallium vs Mem0](https://recallium.ai/vs/mem0) · [Recallium vs Supermemory](https://recallium.ai/vs/supermemory) · [All comparisons](https://recallium.ai/comparisons).

#engineering-memory #serving-memory #ai-memory #agent-memory #ai-agent-memory #memory-for-coding-agents #memory-for-development-agents #developer-agent-memory #ai-software-engineering-agents #sdlc-memory #team-memory #mcp #mcp-server #mcp-memory-server #model-context-protocol #claude-code #claude-code-memory #codex #codex-memory #cursor #cursor-memory #github-copilot #copilot-memory #claude-desktop #windsurf #cline #devin #ai-coding-agent #ai-coding-assistant #coding-agents #persistent-memory #context-management #llm-context #cross-session-memory #cross-tool-memory #developer-productivity #self-hosted #developer-tools #minime-mcp

## How it works

![Engineering context that compounds: your team works, Recallium organizes the context by project, workstream and files, and future work resumes from what the team already knows](images/recallium-flow.jpg)

1. **Your team works.** People and agents design, implement, debug, test and review. Decisions and lessons form while the work is fresh.
2. **Your agents capture it as they work.** The agent doing the work saves the reasoning while it still has it, organized by project, workstream and the files it is about, scoped by project access. Nobody has to remember to save.
3. **Future work starts informed.** Any connected agent retrieves the earlier decisions, warnings and next steps: why was this chosen, what did we try already, what should change next.

**Don't reconstruct engineering knowledge. Capture it at the point of creation.** Recallium doesn't watch your agents and extract what they did afterwards. It is part of their workflow: the installer adds Recallium's guidance and hooks to each agent, so the agent saves what it worked out when it works it out, and checks what the team already settled before it edits a file. You don't manage memory. When you want to steer, say so in plain language, and the integration attaches the context to the right project. Search works by meaning as well as by exact terms and file paths, so you ask the question you need answered instead of remembering a document title.

Read more: [How Recallium works](https://docs.recallium.ai/concepts/how-recallium-works) · [Agents capture on your behalf](https://docs.recallium.ai/concepts/how-recallium-works#agents-capture-on-your-behalf) · [Access follows the project](https://docs.recallium.ai/concepts/how-recallium-works#access-follows-the-project).

## Install

Recallium Cloud is the managed service. One command connects every coding agent on the machine. It needs Node.js 22 or later; nothing is installed first, every command runs through `npx`.

```bash
npx -y recallium@latest install
```

![The Recallium installer: eleven agents found on this machine, eight wired to api.recallium.ai, with install and uninstall modes and a system check](images/setup-recallium.jpg)

The installer detects the installed agents, signs you in once, shows its plan and writes nothing until you confirm. In every client the MCP server is named `recallium`, and the project name is derived from the Git repository. Then open a repository in your coding agent and ask, for example: *"What decisions and open tasks should I know about before I change the authentication flow?"*

| Command | Purpose |
|---|---|
| `npx -y recallium@latest install` | Detect coding agents, review the setup, connect them and sign in |
| `npx -y recallium@latest status` | Show client, sign-in, server and connected-agent state |
| `npx -y recallium@latest doctor` | Run capture-health and integration checks, with the repair for each failed one |
| `npx -y recallium@latest login` | Sign in again or replace a lost or revoked credential |
| `npx -y recallium@latest update` | Update when a newer client is available |
| `npx -y recallium@latest uninstall` | Open the Install / Modify screen and remove selected agents |
| `npx -y recallium@latest uninstall --all` | Remove all Recallium agent wiring and local Recallium state |

Use `--dry-run` on install or uninstall to preview the affected files first. The installer and uninstaller preserve configuration entries they do not own.

Recallium Cloud is open: [sign up](https://app.recallium.ai/sign-up) and start on Cloud Free, or on Starter or Pro with a three-month free trial and no card. See [Pricing](#pricing).

Read more: [Quickstart](https://docs.recallium.ai/quickstart) · [CLI reference](https://docs.recallium.ai/reference/cli) · [Install options](https://docs.recallium.ai/reference/cli#install-options) · [Remove Recallium](https://docs.recallium.ai/reference/cli#remove-recallium) · [Prerequisites and troubleshooting](https://docs.recallium.ai/guides/troubleshooting) · per-client setup for [Claude Code](https://docs.recallium.ai/guides/configure-ides/claude-code), [Codex](https://docs.recallium.ai/guides/configure-ides/codex), [Cursor](https://docs.recallium.ai/guides/configure-ides/cursor), [GitHub Copilot](https://docs.recallium.ai/guides/configure-ides/github-copilot), [VS Code](https://docs.recallium.ai/guides/configure-ides/vs-code) and [Claude Desktop](https://docs.recallium.ai/guides/configure-chat-apps/claude-desktop).

## Steer it from your coding agent (optional)

Capture and recall run on their own. These prompts are for when you want to steer: no command syntax, just plain language to your agent. Send `recallium` by itself when you want the project context loaded again.

| You want to | Say this |
|---|---|
| Reload project context | `recallium` |
| Start a session informed | Summarize the recent work, open follow-ups, and rules I should know. |
| Check before editing a file | What should I know before editing `src/auth/jwt.ts`? |
| Save a decision | Remember we chose Postgres over DynamoDB because the ledger needs strong consistency. Include the alternatives and the files we changed. |
| Find past work | How did we handle expired OAuth tokens, and why did we reject silent refresh? |
| Search uploaded documents | Search my documents for the API spec. |
| Find recurring problems | Why do authentication bugs keep returning? Look across prior fixes. |
| Think through a choice | Help me think through a gradual migration versus a full rewrite. |
| Track a follow-up | Create a task to migrate the remaining endpoints, linked to the token rotation decision. |
| Resume work | Where did we leave off? |
| Wrap up the day | Summarize what we accomplished and save a continuation point. |

![The recallium connector's tools listed in Claude Desktop's connector settings](images/recallium-tools-in-claude-desktop.jpg)
*The same capabilities in every client: here, the `recallium` connector in Claude Desktop.*

The installed guidance covers five moments without prompting: your agent loads the project context when a session starts, saves each piece of work when it lands, checks what the team settled before it edits a file, leaves a continuation point when you stop, and picks it up when you return. Each memory is one decision, root cause, experiment or procedure, with the reason and the files.

Read more: [Prompt cheat sheet](https://docs.recallium.ai/guides/prompt-cheat-sheet) · [Daily workflow](https://docs.recallium.ai/guides/daily-workflow) · [Check context before editing](https://docs.recallium.ai/guides/daily-workflow#check-context-before-editing) · [Search and recall](https://docs.recallium.ai/guides/search-and-recall) · [Search by file](https://docs.recallium.ai/guides/search-and-recall#search-by-file) · [Power-user workflows](https://docs.recallium.ai/guides/power-user-workflows) · [Work across tools and projects](https://docs.recallium.ai/guides/multi-tool-and-project) · [Five rules for effective memory](https://docs.recallium.ai/guides/five-rules).

## Projects and workstreams

| Record | Answers |
|---|---|
| Project | Which product or repository owns this context? |
| Workstream | Which body of work does this context explain? |
| Memory | What did we decide, learn, fix or prove? |
| Task | What action still needs to happen? |

A **project** is the unit of scope and access. It usually maps to a repository; Recallium derives the name from the enclosing Git repository, and a clone can be mapped to an existing project with `git config --local recallium.projectName payments-platform`. Context from one project does not leak into another the user cannot access. Related projects can be linked as siblings or as parent and child while each keeps its own boundary.

A **workstream** is a named effort inside a project, such as `oauth-migration` or `checkout-reliability`. It groups the decisions, designs, fixes and checkpoints that explain one journey, and moves through `planned`, `active`, `shipped` or `abandoned`. Another session loads the workstream and sees its constraints, decisions and latest progress together.

Read more: [Projects and workstreams](https://docs.recallium.ai/concepts/projects-and-workstreams) · [Map a repository to an existing project](https://docs.recallium.ai/concepts/projects-and-workstreams#map-a-repository-to-an-existing-project) · [When to create a workstream](https://docs.recallium.ai/concepts/projects-and-workstreams#when-to-create-a-workstream).

## Teams and roles

A team is the engineers whose agents share memory. A project you connect starts in your personal space, visible only to you. Share it with a team for reading, or for reading and writing, and every teammate's agent in Claude Code, Codex, Cursor or Copilot works from the same memory.

| Role | What it can do |
|---|---|
| Owner | Runs the team: invites and removes members, sets roles, shares projects with the team |
| Co-owner | The same rights as the owner, so a team never depends on one person |
| Member | Their agents read and write the team's shared projects. Invites join as Member |
| Viewer | Their agents read the team's shared projects but write nothing |

Role-based access control (RBAC) decides every read and write on the server, and row-level security in the database backs it. Team sharing is on Starter and Pro, priced per engineer; one engineer can subscribe to either. Cloud Free is one developer with nothing shared.

Read more: [Team memory for coding agents](https://recallium.ai/memory-for-coding-agents#team-access) · [Security and trust](https://recallium.ai/security) · [Access follows the project](https://docs.recallium.ai/concepts/how-recallium-works#access-follows-the-project).

## Memory across the software lifecycle

| Stage | What Recallium keeps | How agents use it |
|---|---|---|
| Plan and design | The approach the team chose and why | An agent proposing a change sees what was already decided and why |
| Build | What the team learned about the code, linked to the files it is about | Before an edit, search by topic and by file path |
| Review | Team rules | Rules load into every agent session, in every connected tool |
| Debug and incidents | The root cause, the fix, and the steps that worked | The next agent that hits the symptom finds the cause on the first search |
| Commit | `Recallium-Memory:` commit trailers | A commit links to the memories that explain it |
| Handoff | Workstreams, working state, session recap, tasks | A new session, agent or teammate resumes where the last one stopped |
| Reference | Uploaded documents | Specs and other files are searched alongside memories |

On Recallium Cloud, insights across a project surface recurring approaches, recurring bugs with their causes and fixes, technical debt, and how an effort moved over time. Teams, projects and role-based access are managed there too.

## Supported coding agents and IDEs

| Client | macOS | Windows | Linux |
|---|:-:|:-:|:-:|
| Claude Code | ✓ | ✓ | ✓ |
| Codex CLI / Codex Work | ✓ | ✓ | ✓ |
| Cursor | ✓ | ✓ | ✓ |
| GitHub Copilot | ✓ | ✓ | ✓ |
| VS Code | ✓ | ✓ | ✓ |
| Claude Desktop | ✓ | ✓ | — |
| Antigravity, OpenCode, Hermes Agent, Devin Desktop, Cline, Zed, DeepSeek dsh, Droid (Factory), Kilo Code, Qwen Code | ✓ | — | ✓ |

Continue.dev connects by manual setup. Any other MCP client can connect to the same endpoint; 60+ MCP clients are supported.

Read more: [Supported clients](https://docs.recallium.ai/guides/supported-clients) · [Configure Recallium in your IDEs](https://docs.recallium.ai/guides/configure-ides) · [Configure Recallium for chat apps](https://docs.recallium.ai/guides/configure-chat-apps).

## Where it helps

- **The incident at 2am.** The root cause and the fix from the last time this symptom appeared are the first search result.
- **Handing off a half-finished migration.** The workstream carries the constraints, the decisions and the working state to whoever picks it up, in whichever tool they use.
- **The decision that was already replaced.** Agents follow the current decision, not the one in a stale comment.
- **Onboarding a new engineer.** Their agent starts from what the team knows about the codebase on day one.
- **When a senior engineer leaves.** What they worked out stays with the project.
- **Three tools, one memory.** Research in Claude Desktop, build in Cursor, review in Claude Code, with one record across all three.
- **Conventions that hold without reminders.** Team rules are loaded into every session, so reviewers stop repeating themselves.
- **The security review.** Every decision has a date, an author, its files and its reasons.

Read more: [Use cases](https://recallium.ai/use-cases) · [How we build Recallium with Recallium](https://recallium.ai/how-we-build-recallium) · [Research in one tool, build in another](https://docs.recallium.ai/guides/multi-tool-and-project#research-in-one-tool-build-in-another) · [Investigate recurring bugs](https://docs.recallium.ai/guides/power-user-workflows#investigate-recurring-bugs).

## Rules files and Recallium

CLAUDE.md, AGENTS.md, Cursor Rules and Copilot instructions hold standing instructions that one tool loads at the start of a session. They are the right place for those. Recallium holds what the team has learned since: the record agents produce while they work, searched on demand and shared across every tool and teammate. Keep both.

## How it compares

Coding-agent memory comes in different shapes. This table sets Recallium beside the tools teams most often weigh it against. Product details were checked in October 2026 against each project's own pages; follow the links for current terms.

| | Built for | How memory is captured | Where it lives | Shared with a team | License |
|---|---|---|---|---|---|
| **Recallium** | Engineering teams and their coding agents | Automatic: the working agent saves decisions, fixes and rules as they land; hooks link them to files and commits | Recallium Cloud, or self-hosted Docker | Yes, by project, with roles (Starter and Pro) | Cloud service; community edition ELv2 |
| [claude-mem](https://github.com/thedotmack/claude-mem) | One developer in Claude Code, also Codex, Gemini, Copilot and OpenCode | Hooks capture each session; an AI model compresses it and injects context later | Your machine (SQLite and Chroma) | No; a team pilot is announced | Apache-2.0 |
| [Basic Memory](https://basicmemory.com/) | People who want memory they can read as Markdown | The agent writes Markdown notes over MCP | Local Markdown files; optional cloud sync | Shared workspaces on its paid Team and Business plans | AGPL-3.0 |
| [Mem0](https://mem0.ai/) | AI apps that remember their end users; plugins for Claude Code, Codex, Cursor and OpenCode | Facts and preferences extracted from conversations | Managed platform, or self-hosted | Its Claude Code plugin keeps one pool per repository | Apache-2.0 |
| [Supermemory](https://supermemory.ai/) | AI apps that remember their users and documents; Claude Code and Cursor plugins | Documents, connector content and conversation memories | Managed service, or MIT open source run locally | Its Claude Code plugin keeps a per-repository container | MIT |

Mem0 and Supermemory are serving memory, built into a product for its users. claude-mem and Basic Memory remember one developer's work well. Recallium is built for the record a whole team's agents share across tools.

Read more: [claude-mem alternatives](https://recallium.ai/vs/claude-mem) · [Mem0 alternatives](https://recallium.ai/vs/mem0) · [Supermemory alternatives](https://recallium.ai/vs/supermemory) · [Nine tools compared](https://recallium.ai/comparisons).

## Retrieval

On LongMemEval-S, all 500 questions including abstention, Recallium finds the right memory for 499 (99.8% hit@10) and returns 98.6% of relevant sessions, from 3.8 results per question on average. Answer accuracy is 98.4% with a Claude Opus 5.5 reader and 90.2% with the official GPT-4o reader, under the official GPT-4o judge. Reader, judge, depth and dates are published at [recallium.ai/benchmarks](https://recallium.ai/benchmarks). Other vendors' reports use different readers, judges and depths, so they are not a controlled head-to-head ranking.

## Privacy and data handling

The client sends two kinds of data to Recallium Cloud. **Memory content** is sent only when your agent explicitly saves a memory on your behalf. **Client telemetry** is edit metadata that links memories to the work in a session: file paths, hashes, edit and activity counts, and Git branch and commit provenance. The sensor does not send source file contents. `npx -y recallium@latest status` shows which server your client uses.

Recallium does not train AI models on customer memories and does not sell customer data. Tenants are isolated by row-level security; data is encrypted in transit and at rest on Google Cloud. Sharing follows the repository: a repository only you connect stays yours. A Data Processing Addendum and an availability policy are published.

Read more: [Privacy and data handling](https://docs.recallium.ai/reference/privacy) · [Client telemetry](https://docs.recallium.ai/reference/privacy#client-telemetry) · [Security and trust](https://recallium.ai/security) · [Privacy policy](https://recallium.ai/privacy) · [DPA](https://recallium.ai/dpa).

## Pricing

| Plan | Price | Memories a month | Team sharing |
|---|---|---|---|
| Community | Free, self-hosted on your own machine | No Cloud allowance; runs on your hardware | No |
| Cloud Free | Free | 250, for one developer | No |
| Starter | $19.99 per engineer a month; founding price $9.99 for the first year after the trial | 1,000 per engineer | Yes |
| Pro | $29.99 per engineer a month; founding price $14.99 for the first year after the trial | 2,500 per engineer | Yes, with optional billing admin |

Starter and Pro start with a three-month free trial, no card required. Searching and reading memory never count against the allowance. Full details: [recallium.ai/pricing](https://recallium.ai/pricing).

## FAQ

### What is Recallium?
Institutional engineering memory for teams and their coding agents: a persistent MCP memory server for Claude Code, Codex, Cursor and GitHub Copilot. Decisions, root causes, fixes, constraints and rules captured in one session, in Claude Code, Codex, Cursor, GitHub Copilot or another MCP client, are recalled by every agent and teammate on the project in the next.

### How do I add memory to Claude Code, Codex or Cursor?
Run `npx -y recallium@latest install`. It detects the agents on your machine, signs you in once and connects each one. Per-client guides are in the [docs](https://docs.recallium.ai/guides/configure-ides).

### Does Recallium capture automatically?
Yes, at the point of creation. The installer adds Recallium's guidance and hooks to each agent, so the agent doing the work saves what matters (the decision, the alternatives it rejected, the root cause, the fix, the rule) as it lands, without you asking. It does not record whole sessions: only what the agent saves is stored, and the hooks send edit metadata so each memory links to its files and commit, never source file contents. Tools such as claude-mem take the other approach and capture whole sessions.

### Can a team using Claude Code and Cursor share one memory?
Yes. On Starter and Pro, share a project with your team and every teammate's agent reads and writes the same memory, in Claude Code, Cursor, Codex, Copilot or any MCP client. Roles (Owner, Co-owner, Member, Viewer) decide who writes and who only reads. See [Teams and roles](#teams-and-roles).

### How is Recallium different from CLAUDE.md or Cursor Rules?
Rules files are instructions one tool loads at the start of a session. Recallium is the record agents produce while they work, searched on demand and shared across tools and teammates. Most teams keep both.

### How is Recallium different from Mem0 or Supermemory?
Mem0 and Supermemory are memory APIs you build into an AI product so it remembers its users; both also ship Claude Code and Cursor plugins. Recallium is memory for the team building the product: it follows how engineering teams work, from design and decisions through debugging and shipping, with workstreams for handoffs, team rules in every session, commits linked to the memories behind them, and teams and role-based access on Starter and Pro. The long form: [Serving Memory vs. Engineering Memory](https://recallium.ai/blog/serving-memory-vs-engineering-memory).

### What is an MCP memory server?
The Model Context Protocol is an open standard for connecting AI agents to tools and data. Recallium is an MCP server for team memory: one endpoint every connected agent reads and writes.

### Can my team see my personal projects?
No. A project you connect starts in your personal space, visible only to you, until you share it with a team. On Cloud Free nothing is shared.

### Why is context missing when I switch tools?
Most missing-context problems across tools are project-scope mismatches. Use the same project name in every connected agent, or [map the clone](https://docs.recallium.ai/concepts/projects-and-workstreams#map-a-repository-to-an-existing-project) to the existing project once.

### Is there a self-hosted version?
Yes. The community edition in [`community/`](community/) runs on Docker on your own machine or network, free under the Elastic License v2, and continues to be supported. See below.

### Is Recallium the same as MiniMe MCP?
Yes. Recallium was called MiniMe MCP (also written MiniMe-MCP) from August 2025 until it was renamed. Existing MiniMe installations are the community edition and continue to be supported.

## Self-hosted community edition (formerly MiniMe MCP)

The self-hosted community edition, which shipped as MiniMe MCP until the rename, **continues to be supported**. It lives in the [`community/`](community/) directory of this repository: a Docker deployment with its [installation guide](community/install/README.md), the [Claude Code skill](community/claude-code-skills/) and the [Claude Desktop extension](community/claude-desktop-extension/). The image is published on [Docker Hub](https://hub.docker.com/r/recalliumai/recallium). It is free under the [Elastic License v2](LICENSE) and runs on your own machine or network, including behind a corporate proxy or air-gapped; see the [community README](community/README.md). Report issues for either edition on [GitHub Issues](https://github.com/recallium-ai/recallium/issues).

Recallium Cloud is the managed service and carries the team features above: shared repositories, teams and role-based access, insights, and nothing to run. Moving your memories across takes one export and one import; see [Migrating from the community edition to Recallium Cloud](#migrating-from-the-community-edition-to-recallium-cloud).

## Migrating from the community edition to Recallium Cloud

Your projects and memories move from a self-hosted instance to Recallium Cloud as one zip file. Nothing is deleted from the self-hosted instance; it keeps running until you stop it.

**1. Open Import/Export in the community dashboard.** In your self-hosted dashboard, go to **Projects** and click **Import/Export** at the top right.

![Community edition dashboard: the Projects page with the Import/Export button at the top right](images/export-step-1.jpg)

**2. Export all projects.** On the **Export** tab, keep the scope at **All Projects** (a complete backup: projects, sessions, thinking sequences, thoughts, memories and project links) and leave the dates empty to export everything. The preview shows the record counts and size. Click **Export** and save the zip. The same export is available from the command line with [`community/install/download-memories.sh`](community/install/download-memories.sh), which fetches it from your instance's `/api/data/export` endpoint.

![Community edition Data Management dialog on the Export tab: scope All Projects, empty date range, a preview of projects, memories and sessions, and the Export button](images/export-step-2.jpg)

**3. Open Import/Export in Recallium Cloud.** Sign in at [app.recallium.ai](https://app.recallium.ai), go to **Projects** and click **Import/Export**.

![Recallium Cloud: the Projects page with the Import/Export button at the top right](images/import-step-3.jpg)

**4. Import the zip.** On the **Import** tab, choose **Select ZIP File to Import**, pick the export from step 2 and click **Import**. Your projects appear under the same names, so the agents you connect next find them by the Git repository as before.

![Recallium Cloud Data Management dialog on the Import tab with the Select ZIP File to Import control](images/import-step-4.jpg)

**5. Point your agents at Recallium Cloud.** Run `npx -y recallium@latest install`. It connects the coding agents on the machine to Cloud and signs you in. If a clone's repository name differs from the imported project name, map it once with `git config --local recallium.projectName <project-name>` ([docs](https://docs.recallium.ai/concepts/projects-and-workstreams#map-a-repository-to-an-existing-project)). Then remove the self-hosted MCP entry from each client, or leave both connected while you compare.

Questions about a migration: [support@recallium.ai](mailto:support@recallium.ai).

## Links

| | |
|---|---|
| Website | [recallium.ai](https://recallium.ai) |
| Why Recallium | [recallium.ai/why-recallium](https://recallium.ai/why-recallium) |
| Team memory for coding agents | [recallium.ai/memory-for-coding-agents](https://recallium.ai/memory-for-coding-agents) |
| Sign up | [app.recallium.ai/sign-up](https://app.recallium.ai/sign-up) |
| Docs | [docs.recallium.ai](https://docs.recallium.ai) · [index for agents](https://docs.recallium.ai/llms.txt) |
| Pricing | [recallium.ai/pricing](https://recallium.ai/pricing) |
| Changelog | [recallium.ai/changelog](https://recallium.ai/changelog) |
| Community | [Discord](https://discord.gg/sbc2SFBfzd) · [r/recallium](https://www.reddit.com/r/recallium/) · [X](https://x.com/recallium) |
| Issues | [GitHub Issues](https://github.com/recallium-ai/recallium/issues) |
| Support | support@recallium.ai |

## License

The community edition in `community/` is licensed under the [Elastic License v2](LICENSE): free to use and self-host; you may not offer it as a hosted service to third parties. Recallium Cloud is provided under its [terms of service](https://recallium.ai/terms).
